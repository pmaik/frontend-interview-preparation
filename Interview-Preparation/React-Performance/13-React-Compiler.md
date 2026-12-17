# React Compiler

## Overview
React Compiler is a build-time optimization tool that analyzes React code and automatically memoizes many values, functions and component rendering opportunities. It reduces the need for manual memoization when correctly configured. It is not automatically enabled just because an application uses React 19.

## 1. Why it helps
```jsx
function ProductList({ products, query }) {
  const visible = products.filter(p => p.name.includes(query));
  return <Table rows={visible} />;
}
```
Without compiler optimization, the filtered array is recreated on each render. With the compiler enabled, eligible calculations and JSX can be reused based on inferred dependencies. The exact optimization depends on analysis; do not assume every calculation is cached.

## 2. Rules and adoption
The compiler relies on React's rules: pure rendering, immutable props/state and correct hook usage. Configure it in the supported build pipeline, check compiler-aware ESLint diagnostics, and adopt incrementally if needed. React Compiler supports React 19 and can target older supported React versions with the appropriate runtime configuration.

## 3. Manual memoization
Existing useMemo, useCallback and memo may still be appropriate, especially for explicit reference stability or code not optimized by the compiler. Do not remove them blindly; test behavior and measure performance. Compiler directives such as 'use memo' and 'use no memo' can control compilation in supported configurations.

## Important Points to Remember
- Compiler optimization is build-time; React still renders and reconciles at runtime.
- It cannot fix inefficient algorithms, network latency or large DOM trees by itself.
- Correctness must not depend on memoization caches.
- Exact integration depends on framework and compiler version; this note is conceptual, not a version-specific installation guide.

## Common Follow-up Questions
**Is React Compiler the same as React Fiber?** No, Compiler optimizes source code; Fiber is runtime rendering architecture.

**Does React 19 automatically enable it?** No.

**Will it replace all manual memoization?** No; it reduces many common needs, but measure and retain explicit optimizations where useful.
