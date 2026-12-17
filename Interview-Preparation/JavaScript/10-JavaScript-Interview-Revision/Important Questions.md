# Important Questions

## Core JavaScript
**What is an execution context?** The environment in which code executes, including bindings and execution state.

**What is hoisting?** Declarations are processed before execution; var initializes to undefined, functions to function values, and lexical declarations remain uninitialized until evaluated.

**What is a closure?** A function together with access to its lexical environment, even after the outer function returns.

**How does this work?** Ordinary functions use call-site rules; arrows capture lexical this.

**What is prototypal inheritance?** Property lookup follows an object's prototype chain until found or null is reached.

**Is JavaScript pass by reference?** Arguments are passed by value; object values are references to objects, so mutation is visible to callers but reassignment is not.

**Shallow vs deep copy?** Shallow copies share nested references; deep copies duplicate supported nested data.

## Async JavaScript
**Explain the event loop.** Execute a task, drain microtasks, allow rendering when appropriate, then process more tasks.

**Promise vs async/await?** Async/await is syntax for consuming promises with sequential-looking control flow.

**all vs allSettled vs race vs any?** All successes, all outcomes, first settlement, first success respectively.

**How do you prevent stale API results?** Abort obsolete requests and guard against outdated responses.

## Functions and performance
**Debounce vs throttle?** Debounce waits for quiet; throttle limits execution frequency.

**What is a higher-order function?** Accepts or returns functions.

**What is currying?** Converts a multi-argument function into unary stages.

**Why pure functions?** Predictable behavior, easier testing and safer rendering.

**How do you find memory leaks?** Reproduce repeated actions, compare heap snapshots, inspect retaining paths and clean up subscriptions or caches.

## Browser
**What is CORS?** Server-granted permission for browser scripts to read cross-origin responses.

**What is event delegation?** Handle descendant events using an ancestor listener.

**Storage vs cookies?** Web Storage is script-accessible and not automatically sent; cookies can accompany matching requests.

**Web worker vs service worker?** Computation offload vs event-driven network/offline handling.

**What is tree shaking?** Build-time removal of unused code that can safely be eliminated.

## Practice method
Speak each answer in 30–60 seconds, then provide one example and one limitation. Prioritize closures, this, promises, event loop, polyfills, browser events and performance.
