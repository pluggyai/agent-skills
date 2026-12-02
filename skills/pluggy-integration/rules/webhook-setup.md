---
title: Configure Webhooks for Real-Time Updates
impact: CRITICAL
impactDescription: Webhooks are the primary mechanism for data synchronization
tags: webhook, events, real-time, sync
---

## Configure Webhooks for Real-Time Updates

**Webhooks are essential for proper Pluggy integration.** Pluggy automatically syncs Items (connections) on a schedule. When a sync completes, Pluggy notifies you via webhook—this is when you should fetch and store data.

**Key Principle:** Connection sync is handled by Pluggy. Data sync to your database is triggered by webhooks.

**Incorrect (polling for updates):**

```typescript
// Wrong: Inefficient polling wastes resources
async function checkForUpdates(itemId: string) {
  while (true) {
    const item = await client.fetchItem(itemId);
    if (item.status === 'UPDATED') {
      await syncData(itemId);
      break;
    }
    await sleep(5000); // Wasteful
  }
}
```

**Correct (webhook-based updates):**

```typescript
// 1. Register webhook via webhookUrl in connect token (recommended)
const connectToken = await client.createConnectToken({
  webhookUrl: 'https://your-app.com/api/webhooks/pluggy',
  clientUserId: userId,
});

// Or register via API for all events
const webhook = await client.createWebhook({
  event: 'all',
  url: 'https://your-app.com/api/webhooks/pluggy',
});
```

```typescript
// 2. Handle webhook in your backend
// pages/api/webhooks/pluggy.ts (Next.js example)
import { createHmac, timingSafeEqual } from 'crypto';

// The signature is computed over the raw body, so disable the JSON body parser
export const config = { api: { bodyParser: false } };

// Disabling the parser also drops its 1 MB limit: cap the unauthenticated body yourself
const MAX_BODY_BYTES = 1024 * 1024;

async function readRawBody(req): Promise<Buffer | null> {
  const chunks: Buffer[] = [];
  let size = 0;
  for await (const chunk of req) {
    size += chunk.length;
    if (size > MAX_BODY_BYTES) {
      req.destroy(); // stop reading; nothing past the limit is buffered
      return null;
    }
    chunks.push(chunk);
  }
  return Buffer.concat(chunks);
}

// X-Pluggy-Signature: t=<unix seconds>,v1=<hex HMAC-SHA256 of "<t>.<raw body>">
// The signing secret is generated in the Dashboard (Webhooks section).
function verifyPluggySignature(rawBody: Buffer, header?: string): boolean {
  if (!header) return false;
  const parts = Object.fromEntries(header.split(',').map((p) => p.split('=')));
  const t = Number(parts.t);
  if (!t || Math.abs(Date.now() / 1000 - t) > 300) return false; // reject replays

  const expected = createHmac('sha256', process.env.PLUGGY_WEBHOOK_SECRET)
    .update(`${t}.${rawBody}`)
    .digest();
  const received = Buffer.from(parts.v1 ?? '', 'hex');
  return received.length === expected.length && timingSafeEqual(received, expected);
}

export default async function handler(req, res) {
  if (req.method !== 'POST') {
    return res.status(405).json({ error: 'Method not allowed' });
  }

  // Authenticate the sender BEFORE acknowledging or queuing anything
  const rawBody = await readRawBody(req);
  if (!rawBody) {
    return res.status(413).json({ error: 'Payload too large' });
  }
  if (!verifyPluggySignature(rawBody, req.headers['x-pluggy-signature'])) {
    return res.status(401).json({ error: 'Invalid signature' });
  }

  // The body is only a hint: never trust its data, re-fetch from the Pluggy API
  const { event, eventId, itemId, accountId, transactionIds, createdTransactionsLink } =
    JSON.parse(rawBody.toString());

  // Respond quickly (within 5 seconds) - process async
  res.status(200).json({ received: true });

  // Only process Items you created and stored for one of your users
  const item = await db.items.findUnique({ where: { pluggyItemId: itemId } });
  if (!item) return;

  // Queue for background processing
  await webhookQueue.add({
    event,
    eventId,
    item: { id: item.pluggyItemId, userId: item.userId },
    accountId,
    transactionIds,
    createdTransactionsLink, // validated before use, see syncNewTransactions
  });
}

// Background worker
async function processWebhook(data: WebhookJob) {
  const { event, item, accountId, transactionIds, createdTransactionsLink } = data;

  switch (event) {
    // Item events - re-fetch the Item and its data from the API
    case 'item/created':
    case 'item/updated':
      await syncEntityData(item);
      break;

    case 'item/error':
      // Read the error from GET /items/{id}, not from the webhook body
      await handleItemError(await client.fetchItem(item.id));
      break;

    case 'item/waiting_user_input':
      await notifyUserMFARequired(item);
      break;

    case 'item/deleted':
      await cleanupLocalData(item);
      break;

    // Transaction events - handle separately from item events
    case 'transactions/created':
      await syncNewTransactions(item, accountId, createdTransactionsLink);
      break;

    case 'transactions/updated':
      // Refetch specific transactions that were modified
      await updateTransactions(item, transactionIds);
      break;

    case 'transactions/deleted':
      // Delete specific transactions, scoped to this Item and its owner
      await deleteTransactions(item, transactionIds);
      break;
  }
}

const PLUGGY_API_ORIGIN = 'https://api.pluggy.ai';

// Fetch new transactions using the webhook-provided link
async function syncNewTransactions(item: StoredItem, accountId: string, createdTransactionsLink: string) {
  // Never send the API key to a URL you have not checked
  const url = new URL(createdTransactionsLink);
  if (url.protocol !== 'https:' || url.origin !== PLUGGY_API_ORIGIN) {
    throw new Error('Untrusted createdTransactionsLink');
  }

  const response = await fetch(url, {
    headers: { 'X-API-KEY': process.env.PLUGGY_API_KEY },
    redirect: 'error', // a redirect would forward the API key elsewhere
  });
  const { results } = await response.json();
  await db.transactions.createMany(
    results
      .filter((t) => t.accountId === accountId)
      .map((t) => ({ ...t, itemId: item.id, userId: item.userId }))
  );
}

// Refetch and update specific transactions
async function updateTransactions(item: StoredItem, transactionIds: string[]) {
  for (const id of transactionIds) {
    const transaction = await client.fetchTransaction(id);
    await db.transactions.updateMany({
      where: { id, itemId: item.id, userId: item.userId },
      data: transaction,
    });
  }
}

// Delete specific transactions - never by id alone
async function deleteTransactions(item: StoredItem, transactionIds: string[]) {
  await db.transactions.deleteMany({
    where: { id: { in: transactionIds }, itemId: item.id, userId: item.userId },
  });
}
```

> **Webhook authentication:** generate a signing secret in the Dashboard and verify `X-Pluggy-Signature` on every request, as above. If you register webhooks via the API, you can also configure custom `headers` (e.g. a shared secret in `Authorization`) and check them, but those are not sent for a `webhookUrl` set on an Item or Connect Token. Pluggy's source IP and the payload's `clientId` are useful filters, not authentication.

### Data Events

| Event | Triggered When |
| ----- | -------------- |
| `item/created` | Item successfully connected |
| `item/updated` | Item synced successfully |
| `item/deleted` | Item removed |
| `item/error` | Execution errors encountered |
| `item/waiting_user_input` | Awaiting user action (MFA) |
| `item/login_succeeded` | Provider login completed |
| `connector/status_updated` | Connector status changed (ONLINE/UNSTABLE/OFFLINE) |
| `transactions/deleted` | Transactions removed after merge |
| `transactions/created` | New transactions available |
| `transactions/updated` | Transactions modified after merge |

### Payment Events

| Event | Triggered When |
| ----- | -------------- |
| `payment_intent/created` | Payment intent initiated |
| `payment_intent/completed` | Payment completed successfully |
| `payment_intent/error` | Payment flow error |
| `scheduled_payment/created` | Scheduled payment authorized |
| `scheduled_payment/completed` | Single payment executed |
| `scheduled_payment/error` | Payment failed |
| `smart_transfer_preauthorization/completed` | Preauthorization approved |
| `smart_transfer_payment/completed` | Transfer completed |

### Webhook Payload Structure

```typescript
// Item events payload
interface ItemWebhookPayload {
  event: string;
  eventId: string;
  itemId: string;
  triggeredBy: 'USER' | 'CLIENT' | 'SYNC' | 'INTERNAL';
  clientUserId?: string;
  error?: {
    code: string;
    message: string;
    parameter?: string;
  };
}

// Transaction events payload
interface TransactionWebhookPayload {
  event: string;
  eventId: string;
  itemId: string;
  accountId: string;
  transactionIds?: string[];
  transactionsCreatedAtFrom?: string;
  createdTransactionsLink?: string;
}
```

### Retry Policy

Pluggy retries failed webhook deliveries:
- **Initial**: 3 consecutive attempts
- **After 1 hour**: 3 more attempts
- **After 2 hours**: 3 final attempts
- **Total**: Up to 9 delivery attempts

A delivery is considered failed if:
- Response status is not 2XX
- Response takes longer than 5 seconds

### Best Practices

1. **Authenticate the sender**: Verify `X-Pluggy-Signature` before acknowledging or queuing, and answer `401` otherwise
2. **Respond quickly**: Return 200 within 5 seconds
3. **Process async**: Queue heavy work for background processing
4. **Idempotency**: Use `eventId` to handle duplicate deliveries
5. **Treat the body as a hint**: Re-fetch the Item and transactions from the API (`GET /items/{id}`) for the Item you stored for that user
6. **Scope writes**: Update or delete local rows by Item and owner, never by a transaction ID alone
7. **Protect the API key**: Only send `X-API-KEY` to `https://api.pluggy.ai`; check `createdTransactionsLink` and fetch it with `redirect: 'error'`

### Important: Do NOT Poll or Batch Update

Pluggy auto-syncs Items every 24/12/8 hours. You should:

- ✅ Wait for `item/updated` webhook to sync data
- ✅ Show `nextAutoSyncAt` to users for transparency
- ❌ Do NOT poll Items for status changes
- ❌ Do NOT implement batch updates for Items
- ❌ Do NOT trigger `updateItem` on a schedule

Reference: [Webhooks](https://docs.pluggy.ai/docs/webhooks)
