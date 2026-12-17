# Design File Upload System

## 1. Overview

In an interview, clarify the scope first. Design the frontend and its API contracts, not the entire backend. Explain the simplest workable solution before adding scale optimizations.

## 2. Requirements

**Functional:** Select files, validate, show progress, cancel, retry and display uploaded files.

**Non-functional:** Large files, bounded concurrency, secure access, reliable resume.

Ask about expected data volume, supported devices, latency targets, offline requirements and permissions before choosing the architecture.

## 3. High-level architecture

UploadPage → Dropzone + UploadQueue + ProgressRow; upload manager → backend session API → object storage.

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

Local queue holds File objects, progress, status and abort handles; server owns upload sessions and completed metadata.

Avoid copying server data into unrelated global stores. Derive display values when possible.

## 5. API design

POST /uploads creates session and signed URL; PUT to storage; POST /uploads/:id/complete verifies uploaded object. Multipart API returns part URLs and accepts part ETags.

Use explicit loading, success, empty and error states. Validate inputs on the server and return consistent error responses.

## 6. Implementation example

```js
function uploadFile(file, url, onProgress) {
  const xhr = new XMLHttpRequest();
  xhr.open('PUT', url);
  xhr.upload.onprogress = e => {
    if (e.lengthComputable) onProgress(e.loaded / e.total);
  };
  const done = new Promise((resolve, reject) => {
    xhr.onload = () => xhr.status >= 200 && xhr.status < 300
      ? resolve() : reject(new Error('Upload failed'));
    xhr.onerror = xhr.onabort = () => reject(new Error('Upload interrupted'));
  });
  xhr.send(file);
  return {done, cancel: () => xhr.abort()};
}
```

This is a focused illustrative snippet, not a complete application. Feature-specific helpers and imports are omitted.

## 7. Performance and scalability

Upload directly to storage with short-lived signed URLs; multipart for large files; retry individual parts; limit parallel uploads; throttle progress updates.

Measure before optimizing: use network waterfalls, React Profiler and browser performance traces to identify the actual bottleneck.

## 8. Edge cases and reliability

Expired URL, offline, cancellation, duplicate file, storage CORS, invalid MIME, abandoned multipart sessions. Server checks size, ownership and actual content; scan before publishing.

Test the happy path, slow network, failures and repeated interactions. Include keyboard and accessibility checks.

## 9. Design trade-offs

Single PUT is simple but retries entire file; multipart supports resume with more coordination. Browser validation improves UX but is not security.

## 10. Common interview follow-ups

Why XHR? It exposes upload progress broadly. How to resume? Persist session and completed parts, reacquire file access and verify file identity before continuing.

## 11. Quick revision

Start with requirements → component hierarchy → state ownership → API contracts → performance → failure handling → trade-offs. Explain why each choice fits the expected scale rather than naming libraries without justification.
