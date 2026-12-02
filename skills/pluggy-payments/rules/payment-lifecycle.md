---
title: Handle Payment Lifecycle States
impact: HIGH
impactDescription: Proper state handling prevents duplicate payments and ensures reliability
tags: payments, lifecycle, status, webhooks
---

## Handle Payment Lifecycle States

Payments go through multiple states. Handle each appropriately to ensure reliability.

**Payment Status Flow:**

```
CREATED → PENDING → PROCESSING → COMPLETED
                              ↘ FAILED
                              ↘ CANCELLED
```

**Incorrect (ignoring status):**

```typescript
// Wrong: Assuming payment succeeded immediately
const payment = await client.createPaymentIntent(request);
await db.orders.update({
  where: { id: orderId },
  data: { status: 'PAID' }, // Payment might still be pending!
});
```

**Correct (track payment status):**

```typescript
// Store payment with initial status
async function createPayment(orderId: string, amount: number) {
  const paymentRequest = await client.createPaymentRequest({
    recipientId: recipientId,
    amount,
  });

  await db.payments.create({
    data: {
      orderId,
      paymentRequestId: paymentRequest.id,
      recipientId,
      amount,
      status: 'CREATED',
    },
  });

  return paymentRequest;
}

// Handle status updates via webhook.
// Verify X-Pluggy-Signature first (see the pluggy-integration webhook-setup rule).
app.post('/webhooks/pluggy/payments', verifyPluggyWebhook, async (req, res) => {
  res.status(200).json({ received: true });

  // The body is only a hint: look up OUR payment row, then re-fetch from the API
  const payment = await db.payments.findUnique({
    where: { paymentRequestId: req.body.paymentRequestId },
  });
  if (!payment) return;

  const paymentRequest = await client.fetchPaymentRequest(payment.paymentRequestId);

  switch (paymentRequest.status) {
    case 'COMPLETED':
      await handlePaymentCompleted(payment, paymentRequest);
      break;
    case 'ERROR':
    case 'CANCELED':
      await handlePaymentFailed(payment, paymentRequest);
      break;
  }
});

async function handlePaymentCompleted(payment: StoredPayment, paymentRequest: PaymentRequest) {
  // Check what was actually paid against what we asked for
  if (
    paymentRequest.amount !== payment.amount ||
    paymentRequest.recipientId !== payment.recipientId
  ) {
    await flagForReview(payment, paymentRequest);
    return;
  }

  await db.$transaction([
    db.payments.update({
      where: { id: payment.id },
      data: { status: 'COMPLETED', completedAt: new Date() },
    }),
    // orderId comes from the stored payment row, never from the webhook body
    db.orders.updateMany({
      where: { id: payment.orderId, status: { not: 'PAID' } },
      data: { status: 'PAID' },
    }),
  ]);

  // Notify customer
  await sendPaymentConfirmation(payment);
}

async function handlePaymentFailed(payment: StoredPayment, paymentRequest: PaymentRequest) {
  await db.payments.update({
    where: { id: payment.id },
    data: {
      status: 'FAILED',
      failureReason: paymentRequest.status,
    },
  });

  // Notify customer to retry
  await sendPaymentFailedNotification(payment);
}
```

**Idempotency for retries:**

```typescript
// Use idempotency keys to prevent duplicate payments
async function createPaymentIdempotent(orderId: string, amount: number) {
  const idempotencyKey = `payment-${orderId}`;

  // Check if payment already exists
  const existing = await db.payments.findUnique({
    where: { idempotencyKey },
  });

  if (existing) {
    // Return existing payment instead of creating duplicate
    return existing;
  }

  const paymentRequest = await client.createPaymentRequest({
    recipientId,
    amount,
    idempotencyKey, // Pass to Pluggy API
  });

  return db.payments.create({
    data: {
      orderId,
      paymentRequestId: paymentRequest.id,
      idempotencyKey,
      amount,
      status: 'CREATED',
    },
  });
}
```

### Payment Statuses

| Status       | Meaning                          | Action                  |
| ------------ | -------------------------------- | ----------------------- |
| `CREATED`    | Payment request created          | Wait for authorization  |
| `PENDING`    | User authorized, processing      | Wait for completion     |
| `PROCESSING` | Being processed by bank          | Wait                    |
| `COMPLETED`  | Payment successful               | Fulfill order           |
| `FAILED`     | Payment failed                   | Notify user, allow retry|
| `CANCELLED`  | User cancelled                   | Handle cancellation     |

Reference: [Payment Intent Lifecycle](https://docs.pluggy.ai/docs/payment-intent-lifecycle-and-errors)
