# TypeScript Types

## Overview
TypeScript adds static type checking to JavaScript. It catches many mistakes before runtime, improves editor tooling and documents contracts between components and APIs. Types are erased during compilation, so they do not validate external data at runtime.

## 1. Basic types and inference
```ts
let count: number = 0;
const title = 'Dashboard'; // inferred literal type
let names: string[] = ['Aman'];
let pair: [string, number] = ['id', 1];
const active: boolean = true;
```
Prefer inference for obvious local variables and explicit types for public contracts. Tuples describe positions and lengths more precisely than ordinary arrays.

## 2. any, unknown, never and void
| Type | Meaning |
|---|---|
| any | Disables most type checking for the value |
| unknown | Any value, but must narrow before use |
| never | No possible value; unreachable result |
| void | Return value is not intended to be used |
```ts
function parse(value: unknown): string {
  if (typeof value === 'string') return value.trim();
  throw new Error('Expected string');
}
function fail(message: string): never { throw new Error(message); }
```
A function typed as () => void can accept an implementation that returns a value; the caller is not supposed to use it. With strictNullChecks, null and undefined are distinct types and require explicit handling.

## 3. Interfaces and type aliases
```ts
interface User { id: number; name: string; email?: string }
interface Admin extends User { permissions: string[] }
type Status = 'idle' | 'loading' | 'success' | 'error';
type Employee = User & { department: string };
```
Both can describe object shapes. Interfaces support declaration merging and extends; aliases can express unions, primitives, tuples and mapped types. Intersections require satisfying both types; conflicting properties may become never.

## 4. Structural typing
```ts
function show(user: { name: string }) { return user.name; }
const employee = { name: 'Aman', id: 1 };
show(employee); // valid
// show({ name: 'Aman', id: 1 }); // excess property check
```
Compatibility is based largely on structure, not declared names. Fresh object literals receive excess property checks; assigning through a variable can behave differently.

## 5. Unions and narrowing
```ts
type Result =
  | { status: 'success'; data: string[] }
  | { status: 'error'; error: string }
  | { status: 'loading' };
function render(result: Result): string {
  switch (result.status) {
    case 'success': return result.data.join(', ');
    case 'error': return result.error;
    case 'loading': return 'Loading';
    default: { const exhaustive: never = result; return exhaustive; }
  }
}
```
Discriminated unions model mutually exclusive states and avoid invalid combinations. Narrow using typeof, instanceof, in, equality checks and user-defined type guards.
```ts
function isUser(value: unknown): value is User {
  return typeof value === 'object' && value !== null &&
    'id' in value && typeof value.id === 'number' &&
    'name' in value && typeof value.name === 'string' &&
    (!('email' in value) || typeof value.email === 'string');
}
```
A type predicate is a promise to the compiler; its implementation must actually validate the claimed shape.

## 6. keyof, typeof and indexed access
```ts
const config = { theme: 'dark', pageSize: 20 };
type Config = typeof config;
type ConfigKey = keyof Config; // 'theme' | 'pageSize'
type PageSize = Config['pageSize']; // number
const routes = ['home', 'settings'] as const;
type Route = typeof routes[number];
```
`as const` preserves literal types and makes literal object properties/tuple positions readonly at type level. It does not freeze objects at runtime.

## 7. Assertions vs satisfies
```ts
type Theme = 'light' | 'dark';
const settings = { theme: 'dark' } satisfies { theme: Theme };
const node = document.querySelector('input');
if (node) node.focus();
```
An assertion (`as User`) tells the compiler to treat a value as a type without runtime validation. `satisfies` checks compatibility while retaining a more specific inferred type. Avoid non-null assertions (!) unless the invariant is genuinely guaranteed.

## 8. Practical React props
```tsx
type ButtonProps =
  | { variant: 'link'; href: string; onClick?: never }
  | { variant: 'action'; onClick: () => void; href?: never };
function Button(props: ButtonProps) {
  return props.variant === 'link'
    ? <a href={props.href}>Open</a>
    : <button onClick={props.onClick}>Open</button>;
}
```
The union prevents incompatible props and gives safe narrowing.

## Important Points to Remember
- Enable strict mode; consider noUncheckedIndexedAccess and exactOptionalPropertyTypes.
- Optional properties and required properties containing undefined are not identical.
- readonly is compile-time and shallow by default.
- Validate API data at runtime with guards or a schema library.
- Avoid unnecessary any and unsafe assertions.

## Common Follow-up Questions
**Type vs interface?** Both describe shapes; aliases also express unions and other type expressions, interfaces support merging.

**unknown vs any?** unknown requires narrowing; any bypasses checks.

**What is never used for?** Exhaustiveness checking, impossible states and functions that never return normally.

**Does TypeScript prevent runtime errors?** No; it checks static contracts, not all runtime behavior.

**What is literal widening?** Inference may broaden a literal to string or number when mutation is expected.
