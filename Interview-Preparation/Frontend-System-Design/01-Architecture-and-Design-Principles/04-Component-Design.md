# Component Design

## Overview
Good component design creates understandable, reusable and accessible building blocks with clear inputs, outputs and ownership. Reusability is useful only when the abstraction fits real use cases.

## 1. Composition and responsibility
A data table can be split into toolbar, header, rows, pagination and empty/error states. Keep domain-specific fetching outside generic table primitives. Prefer composition over a large component with dozens of boolean props.

```tsx
type ButtonProps = React.ComponentPropsWithoutRef<'button'> & {
  variant?: 'primary' | 'secondary';
};
function Button({ variant = 'primary', children, ...props }: ButtonProps) {
  return <button className={`button-${variant}`} {...props}>{children}</button>;
}
```
Native button semantics support keyboard interaction. In production, merge className deliberately rather than allowing an accidental override. Define disabled, loading and focus behavior consistently.

## 2. Controlled vs uncontrolled
```tsx
type SearchProps = { value: string; onChange: (value: string) => void };
function SearchInput({ value, onChange }: SearchProps) {
  return <input aria-label="Search" value={value}
    onChange={e => onChange(e.target.value)} />;
}
```
A controlled component lets the parent own state, useful for URL filters and form coordination. An uncontrolled component owns its internal state, useful for simple isolated interactions. Avoid switching between modes during its lifetime.

## 3. Generic component APIs
```tsx
type Column<T> = { key: string; title: string; render: (row: T) => React.ReactNode };
type TableProps<T> = { rows: T[]; columns: Column<T>[]; getKey: (row: T) => string };
```
A generic table accepts data and rendering callbacks instead of knowing about revenue or customer objects. Stable row identity matters for updates and selection. Use native table semantics where possible; interactive grids need additional keyboard behavior.

## 4. Design decisions
| Approach | Benefit | Cost |
|---|---|---|
| Composition | Flexible combinations | More coordination |
| Configuration props | Easy standard cases | Can grow into complex API |
| Headless component | Custom appearance | Consumer owns styling |
| Controlled state | Predictable coordination | Parent manages updates |

## 5. Practical checklist
Define component responsibilities, accessible labels, keyboard support, error/empty states, TypeScript contracts and tests. Optimize rendering after measuring; do not memoize every component by default.

## Common follow-up questions
**How do you design a reusable table?** Separate data fetching from presentation; support typed columns, stable keys, sorting callbacks and accessible markup. Add virtualization only when needed.

**When should you split a component?** When responsibilities, change frequency or reuse justify a boundary, not merely because a file is long.

**How do you avoid prop drilling?** Prefer composition first; use context for genuinely shared state and external stores when appropriate.
