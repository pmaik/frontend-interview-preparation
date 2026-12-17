# Design AI Chat Interface

## 1. Overview

Build a chat UI that streams AI answers and shows document citations. In an interview, clarify the scope first and explain the data flow before discussing individual libraries.

## 2. Requirements

**Functional:** Send prompts, stream answer, stop generation, retry, history, citations and feedback.

**Non-functional:** Responsive streaming, safe rendering, reliable cancellation, access-controlled documents.

## 3. Architecture and component hierarchy

ChatPage → ConversationList / MessageList / Composer / CitationPanel; stream parser and conversation API.

```mermaid
flowchart TD
  U[User interaction] --> V[Feature components]
  V --> S[Local UI state]
  V --> Q[Query or mutation layer]
  Q --> A[Backend API]
  A --> D[(Persistent storage)]
  A --> Q
  Q --> V
```

Keep presentation separate from data fetching and domain transformations. The backend enforces permissions and validates writes.

## 4. State management

Server owns persisted conversations; local state holds draft and active generation; accumulate chunks by message ID; query cache holds history.

## 5. API design

POST /conversations/:id/messages returns streamed events with messageId, delta, citation, done or error; POST /generations/:id/cancel.

These are proposed API contracts, not existing service endpoints. Return structured errors and validate permissions on the server.

## 6. Implementation example

```ts
const response = await fetch("/api/chat", {
  method: "POST", headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ prompt }), signal: controller.signal
});
if (!response.ok || !response.body) throw new Error("Stream failed");
const reader = response.body.pipeThrough(new TextDecoderStream()).getReader();
// Feed each decoded chunk into a buffered SSE parser; chunks are not event boundaries.
while (true) {
  const { done, value } = await reader.read();
  if (done) break;
  parser.feed(value);
}
```

This snippet illustrates one core operation; surrounding imports, state, types and error handling depend on the application.

## 7. Performance and scalability

Batch text updates instead of rendering each token; virtualize older messages if necessary. Auto-scroll only when near bottom. Render markdown safely; disable raw HTML or sanitize. Citations should link to authorized document sections returned by backend.

## 8. Edge cases and reliability

Handle interrupted streams, duplicate submissions and partial answers. AbortController stops client reading; explicit server cancellation stops generation where supported. Treat model output as untrusted; never expose secrets or rely on client document authorization.

## 9. Design trade-offs

Streaming improves perceived latency but complicates parsing and cancellation. SSE over fetch supports POST; WebSocket useful for bidirectional events. Persist final answer and status on server.

## 10. Common follow-up questions

**How to show citations?**

Structured document IDs, page/section and source spans from retrieval backend.

**How to handle split chunks?**

Streaming decoder and buffered protocol parser.

## 11. Quick revision

Build a chat UI that streams AI answers and shows document citations. Server owns persisted conversations; local state holds draft and active generation; accumulate chunks by message ID; query cache holds history. Streaming improves perceived latency but complicates parsing and cancellation. SSE over fetch supports POST; WebSocket useful for bidirectional events. Persist final answer and status on server.
