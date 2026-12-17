# CORS

## Overview
Cross-Origin Resource Sharing (CORS) is a browser-enforced mechanism that allows a server to grant a web page permission to read responses from another origin. An origin consists of scheme, host and port. CORS relaxes the same-origin policy; it is not authentication.

## Simple requests and preflight
A cross-origin GET or a qualifying POST using safelisted headers and content types may be sent directly. Other requests, such as JSON POST with Authorization, generally require an OPTIONS preflight.
```http
OPTIONS /api/users
Origin: https://app.example.com
Access-Control-Request-Method: POST
Access-Control-Request-Headers: authorization,content-type
```
Server response:
```http
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Methods: POST
Access-Control-Allow-Headers: Authorization, Content-Type
Vary: Origin
```
The actual response also needs appropriate CORS headers. Access-Control-Max-Age can cache preflight permission within browser limits.

## Credentials
```js
fetch('https://api.example.com/users', { credentials: 'include' });
```
The server must return an explicit allowed origin and Access-Control-Allow-Credentials: true for credentialed access. Wildcard origin is not valid for credentialed response sharing.

## Debugging
Check the browser Network panel for OPTIONS status, allowed origin, methods and headers. Check actual response headers too, including error responses. Configure the API or a legitimate same-origin backend proxy; frontend code cannot grant itself permission.

## Important Points
- Some cross-origin requests reach the server even when the browser blocks reading the response.
- CORS is not CSRF protection and does not restrict non-browser clients.
- Postman working does not prove browser CORS is configured.
- no-cors is not a fix for reading JSON.

## Follow-up Questions
**Different ports on localhost: same origin?** No.

**Why does JSON POST trigger preflight?** application/json is not a CORS-safelisted Content-Type.

**Can CORS be fixed by adding Access-Control-Allow-Origin to fetch headers?** No, it is a response header set by the server.
