# Real-Time Communication

## Overview
Real-time frontend systems receive updates without requiring the user to refresh. Choose the transport based on update frequency, direction, reliability and infrastructure cost.

| Technique | Direction | Use case |
|---|---|---|
| Polling | Repeated client requests | Low-frequency status updates |
| Long polling | Server holds request until update | Compatibility fallback |
| SSE | Server to client | Notifications, streaming status |
| WebSocket | Bidirectional | Chat, collaborative editing |

## Architecture
```mermaid
flowchart LR
 API[Initial REST snapshot] --> Cache[Client state or query cache]
 Events[Event stream] --> Handler[Validate and reconcile]
 Handler --> Cache
 Cache --> UI[Widgets]
```

## Example: SSE in React
```tsx
useEffect(() => {
  const source = new EventSource('/api/events');
  source.onmessage = event => {
    try {
      const update = JSON.parse(event.data);
      applyValidatedUpdate(update);
    } catch {
      // Record malformed event without exposing sensitive payloads.
    }
  };
  source.onerror = () => setConnectionStatus('reconnecting');
  source.onopen = () => setConnectionStatus('connected');
  return () => source.close();
}, [applyValidatedUpdate]);
```
Keep the handler reference stable. EventSource reconnects automatically in normal recoverable failures; the server must support event IDs and replay if missed events matter. Native EventSource does not support arbitrary request headers. WebSocket requires application-level reconnect and resubscription logic.

## Reliability decisions
Use event IDs or sequence numbers to deduplicate and detect gaps. Obtain an initial snapshot with a sequence marker and replay subsequent events to avoid the snapshot/subscription race. Re-fetch on gaps if replay is unavailable. Batch high-frequency updates before rendering charts; bound memory and show connection status. Authorize subscriptions on the server.

## Follow-up questions
- **SSE vs WebSocket?** SSE is one-way over HTTP; WebSocket supports two-way messages.
- **How do you handle disconnects?** Reconnect with backoff and jitter, resubscribe and reconcile missed data.
- **How do you avoid rendering on every event?** Buffer or aggregate events and publish at a suitable UI refresh rate.
- **What would you use for monitoring graphs?** Polling for slow metrics, SSE for frequent one-way updates, WebSocket if bidirectional communication is needed.
