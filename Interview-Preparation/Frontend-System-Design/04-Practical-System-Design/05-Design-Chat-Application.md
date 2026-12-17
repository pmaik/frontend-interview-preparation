# Design Chat Application

## 1. Overview

In an interview, clarify the scope first. Design the frontend and its API contracts, not the entire backend. Explain the simplest workable solution before adding scale optimizations.

## 2. Requirements

**Functional:** Conversation list, message history, send messages, delivery status and unread counts.

**Non-functional:** Low latency, reliable reconnect, ordered messages, access control.

Ask about expected data volume, supported devices, latency targets, offline requirements and permissions before choosing the architecture.

## 3. High-level architecture

ChatShell → ConversationList + MessageList + Composer; history via REST, live events via WebSocket.

```mermaid
flowchart TD
  A[User interaction] --> B[Feature components]
  B --> C[Feature hooks and state]
  C --> D[API client and query cache]
  D --> E[Backend services]
  E --> D
  D --> C
  C --> B
```

Keep rendering components separate from network logic. The feature hook coordinates requests and exposes data, status and actions. The backend remains authoritative for permissions and persisted data.

## 4. State management

Query cache stores history; local draft and connection state; pending messages keyed by client-generated ID.

Avoid copying server data into unrelated global stores. Derive display values when possible.

## 5. API design

GET /conversations/:id/messages?before=cursor; POST /messages with clientMessageId; WebSocket event {type,message,sequence}.

Use explicit loading, success, empty and error states. Validate inputs on the server and return consistent error responses.

## 6. Implementation example

```js
function sendMessage(text) {
  const clientMessageId = crypto.randomUUID();
  addPending({clientMessageId, text, status: 'sending'});
  sendMutation.mutate({conversationId, text, clientMessageId}, {
    onSuccess: message => reconcile(clientMessageId, message),
    onError: () => markFailed(clientMessageId)
  });
}
```

This is a focused illustrative snippet, not a complete application. Feature-specific helpers and imports are omitted.

## 7. Performance and scalability

Virtualize history, batch incoming events, lazy-load attachments, reconnect with backoff. Preserve scroll anchor on older-page loads; auto-scroll only near bottom.

Measure before optimizing: use network waterfalls, React Profiler and browser performance traces to identify the actual bottleneck.

## 8. Edge cases and reliability

Duplicate events, out-of-order delivery, offline sends, reconnect gaps, failed messages, multiple tabs. Server authorizes every conversation and validates message content.

Test the happy path, slow network, failures and repeated interactions. Include keyboard and accessibility checks.

## 9. Design trade-offs

WebSocket supports bidirectional events; SSE plus POST is simpler for server-to-client streaming. Optimistic send feels fast but requires reconciliation.

## 10. Common interview follow-ups

How to avoid duplicate messages? Idempotency key plus server ID reconciliation. How to recover after disconnect? Fetch events after last acknowledged sequence or refetch history.

## 11. Quick revision

Start with requirements → component hierarchy → state ownership → API contracts → performance → failure handling → trade-offs. Explain why each choice fits the expected scale rather than naming libraries without justification.
