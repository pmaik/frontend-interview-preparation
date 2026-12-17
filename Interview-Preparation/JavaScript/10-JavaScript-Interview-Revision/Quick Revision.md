# Quick Revision

## 1. Core rules
| Concept | Recall |
|---|---|
| var | Function scope; initialized to undefined |
| let/const | Block scope; TDZ |
| Closure | Retains lexical bindings |
| Arrow | Lexical this; no own arguments |
| Prototype | Delegated property lookup |
| Spread | Shallow copy |
| === | Strict equality; NaN differs from itself |
| Object.is | NaN equals NaN; signed zeros differ |
| Map/Set | SameValueZero equality |

## 2. Async rules
- Promise executor is synchronous; reactions are microtasks.
- After a browser task, microtasks drain before the next task.
- await suspends the async function, not the thread.
- all preserves input order and rejects early; any fulfills early; race settles early; allSettled collects outcomes.
- Empty all/allSettled fulfill; empty any rejects; empty race stays pending.
- Return promises from then handlers; catch can recover; finally usually preserves outcome.

## 3. Arrays and objects
| Mutating | Non-mutating |
|---|---|
| push, pop, splice | slice, concat, map |
| sort, reverse | toSorted, toReversed |
| fill, copyWithin | filter, flat, toSpliced |

freeze is shallow; seal prevents deletion/addition; preventExtensions prevents new own properties. Descriptor flags control writable, enumerable and configurable behavior.

## 4. Browser and performance
- DOM: avoid unsafe innerHTML and layout thrashing.
- Events: capture → target → bubble; preventDefault is separate from propagation.
- Fetch: check response.ok; use AbortController.
- CORS: configure server response headers, not frontend request headers.
- Storage: synchronous, string values; cookies have security attributes.
- Workers: offload CPU work; service workers manage offline/network behavior.
- Debounce for search; throttle for frequent scroll updates; rAF for visual updates.

## 5. Last-hour revision plan
| Time | Focus |
|---|---|
| 15 min | Closures, scope, this, prototypes |
| 15 min | Event loop, promises, async/await |
| 10 min | Array and Promise polyfills |
| 10 min | Browser events, CORS, storage |
| 10 min | Speak answers and solve output questions |

Use this as a recall sheet, not a substitute for the detailed topic notes.
