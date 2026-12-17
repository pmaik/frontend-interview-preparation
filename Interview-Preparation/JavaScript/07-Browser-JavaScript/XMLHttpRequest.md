# XMLHttpRequest

## Overview
XMLHttpRequest (XHR) is an older browser API for HTTP requests. It supports asynchronous requests, events and progress reporting.
```js
const xhr = new XMLHttpRequest();
xhr.open('GET', '/api/users');
xhr.responseType = 'json';
xhr.onload = () => {
  if (xhr.status >= 200 && xhr.status < 300) console.log(xhr.response);
};
xhr.onerror = () => console.error('Network error');
xhr.timeout = 5000;
xhr.ontimeout = () => console.error('Timeout');
xhr.send();
```
## readyState
0 UNSENT, 1 OPENED, 2 HEADERS_RECEIVED, 3 LOADING, 4 DONE. DONE does not guarantee success.

## Comparison
Fetch uses promises and streams; XHR uses events and has convenient upload progress via xhr.upload.onprogress. Both enforce browser CORS rules. XHR supports abort(). Avoid synchronous XHR on the main thread.

## Follow-up Questions
**Why still use XHR?** Upload progress and legacy integrations.

**Does onload mean HTTP success?** No, check status.
