---
title: Delete Items When Users Revoke Consent
impact: HIGH
impactDescription: Failing to delete Items violates user consent and data regulations
tags: item, delete, consent, gdpr, lgpd
---

## Delete Items When Users Revoke Consent

When users disconnect their accounts or revoke consent, delete the corresponding Item to comply with data protection regulations (LGPD, GDPR).

**Incorrect (keeping Item after user requests deletion):**

```typescript
// Wrong: Just marking as "disconnected" in your database
await db.items.update({
  where: { itemId },
  data: { status: 'disconnected' },
});
// Item still exists in Pluggy, data still accessible
```

**Correct (delete Item from Pluggy):**

```typescript
app.delete('/api/connections/:itemId', async (req, res) => {
  const { itemId } = req.params;
  const userId = req.user.id;

  try {
    // 1. Verify ownership
    const connection = await db.connections.findFirst({
      where: { itemId, userId },
    });

    if (!connection) {
      return res.status(404).json({ error: 'Connection not found' });
    }

    // 2. Delete from Pluggy (removes all associated data)
    await client.deleteItem(itemId);

    // 3. Remove from your database
    await db.connections.delete({
      where: { id: connection.id },
    });

    res.json({ message: 'Connection deleted successfully' });
  } catch (error) {
    console.error('Failed to delete connection:', error);
    res.status(500).json({ error: 'Failed to delete connection' });
  }
});
```

**Handling deletion in bulk (user account deletion):**

Only drop a local Item mapping once Pluggy confirmed its deletion. If you discard the Item ID after a failed `DELETE` (expired credentials, network error, 5xx), the Item keeps existing and auto-syncing in Pluggy, and you no longer know which user it belongs to or how to delete it.

**Incorrect (dropping every mapping regardless of the result):**

```typescript
// Wrong: errors are swallowed and all mappings are deleted anyway
await Promise.all(
  connections.map((conn) =>
    client.deleteItem(conn.itemId).catch((error) => console.error(error))
  )
);
await db.connections.deleteMany({ where: { userId } });
// Any Item whose DELETE failed is now orphaned in Pluggy
```

**Correct (remove each mapping only after its deletion succeeds):**

```typescript
function isNotFound(error: unknown): boolean {
  // The SDK rejects with the API error body, e.g. { code: 404, message: '...' }
  return (error as { code?: number })?.code === 404;
}

async function deleteUserData(userId: string) {
  const connections = await db.connections.findMany({
    where: { userId },
  });

  const results = await Promise.allSettled(
    connections.map(async (conn) => {
      try {
        await client.deleteItem(conn.itemId);
      } catch (error) {
        // 404: the Item is already gone, safe to drop the mapping
        if (!isNotFound(error)) throw error;
      }
      // Deletion confirmed: now it is safe to forget this Item
      await db.connections.delete({ where: { id: conn.id } });
    })
  );

  const failed = connections.filter((_, i) => results[i].status === 'rejected');

  if (failed.length > 0) {
    // Keep these mappings and retry later (e.g. a scheduled job or queue)
    await db.connections.updateMany({
      where: { id: { in: failed.map((conn) => conn.id) } },
      data: { pendingDeletion: true },
    });
    throw new Error(
      `Deleted ${connections.length - failed.length}/${connections.length} Items; ` +
        `${failed.length} pending retry`
    );
  }
}
```

Retry the mappings flagged `pendingDeletion` until each `DELETE` succeeds or returns 404, and only then complete the user's account deletion.

### What Gets Deleted

When you delete an Item, Pluggy removes:

- All account data
- All transaction history
- All investment data
- All identity information
- All loan data
- The connection itself

Reference: [Deleting Items](https://docs.pluggy.ai/docs/item)
