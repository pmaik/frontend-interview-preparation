# Optimistic Updates

## Overview
An optimistic update changes the UI before the server confirms a mutation. It makes interactions feel instant but requires reconciliation when the server rejects or changes the result.

```mermaid
flowchart TD
 A[User action] --> B[Update local cache]
 B --> C[Send mutation]
 C --> D{Success?}
 D -->|Yes| E[Reconcile server response]
 D -->|No| F[Rollback or show failed state]
 E --> G[Refresh affected data]
 F --> G
```

## Example: toggle a task
```tsx
const key = ['tasks'];
const mutation = useMutation({
  mutationFn: toggleTask,
  onMutate: async ({ id, done }) => {
    await queryClient.cancelQueries({ queryKey: key });
    const previous = queryClient.getQueryData<Task[]>(key);
    queryClient.setQueryData<Task[]>(key, old =>
      old?.map(t => t.id === id ? { ...t, done } : t));
    return { previous };
  },
  onError: (_error, _variables, context) => {
    if (context?.previous) queryClient.setQueryData(key, context.previous);
  },
  onSettled: () => queryClient.invalidateQueries({ queryKey: key }),
});
```
This simple snapshot rollback assumes no overlapping mutations on the same cache. In production, serialize conflicting edits or use per-operation patches and version-aware reconciliation so a failed mutation cannot erase a later successful one.

## When to use
Good for likes, task toggles and reversible edits. Prefer confirmed updates for payments, permissions, destructive operations and actions with unpredictable server validation. For new records use temporary IDs and replace them with server IDs after success.

## Follow-up questions
- **Optimistic vs pessimistic?** Optimistic updates immediately; pessimistic waits for confirmation.
- **What if the network fails?** Roll back or mark the operation failed, explain the error and offer retry.
- **How do you handle conflicts?** Use server versions, operation IDs and authoritative responses.
- **Can retries duplicate mutations?** Yes; use backend-supported idempotency keys for operations that require safe replay.
