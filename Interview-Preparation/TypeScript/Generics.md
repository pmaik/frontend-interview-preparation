# Generics

## Overview
Generics allow functions, interfaces, classes and components to work with different types while preserving type relationships. Unlike any, generics retain information about the input and output, enabling reusable and type-safe code.

## 1. Generic functions and inference
```ts
function identity<T>(value: T): T { return value; }
const text = identity('hello');
const number = identity(42);
function first<T>(items: readonly T[]): T | undefined {
  return items[0];
}
```
The compiler usually infers T from arguments. Explicit type arguments are useful when inference lacks enough information. Returning T | undefined accounts for empty arrays.

## 2. Multiple parameters and constraints
```ts
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}
const user = { id: 1, name: 'Aman' };
const name = getProperty(user, 'name'); // string
// getProperty(user, 'age'); // error
```
`extends` constrains allowed types. `keyof T` represents valid keys; indexed access T[K] preserves the selected property's type.
```ts
function lengthOf<T extends { length: number }>(value: T): number {
  return value.length;
}
```
The constraint guarantees length without requiring a particular concrete type.

## 3. Generic API contracts
```ts
type ApiResponse<T> =
  | { ok: true; data: T }
  | { ok: false; error: string };
async function request<T>(url: string, decode: (value: unknown) => T): Promise<T> {
  const response = await fetch(url);
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  const raw: unknown = await response.json();
  return decode(raw);
}
```
A generic fetch wrapper that simply asserts JSON as T does not validate the response. Passing a decoder preserves type safety at the runtime boundary.

## 4. Generic React component
```tsx
type ListProps<T> = {
  items: readonly T[];
  getKey: (item: T) => string | number;
  renderItem: (item: T) => React.ReactNode;
};
function List<T>({ items, getKey, renderItem }: ListProps<T>) {
  return <ul>{items.map(item => (
    <li key={getKey(item)}>{renderItem(item)}</li>
  ))}</ul>;
}
// T inferred from items; callbacks receive the same type.
```
For generic arrow functions in TSX, use `<T,>` to disambiguate from JSX.

## 5. Default parameters and classes
```ts
interface Page<T = unknown> { items: T[]; total: number }
class Store<T> {
  private items: T[] = [];
  add(item: T) { this.items.push(item); }
  getAll(): readonly T[] { return this.items.slice(); }
}
const store = new Store<string>();
```
Defaults apply when no type argument is supplied or inferred. Generic class type parameters belong to the instance side; static members cannot directly reference them.

## 6. Conditional types and infer
```ts
type ElementOf<T> = T extends readonly (infer U)[] ? U : never;
type Item = ElementOf<string[]>; // string

type ToArray<T> = T extends unknown ? T[] : never;
type A = ToArray<string | number>; // string[] | number[]
type NonDistributive<T> = [T] extends [unknown] ? T[] : never;
type B = NonDistributive<string | number>; // (string | number)[]
```
Conditional types select a type based on assignability. infer extracts a type from a matching pattern. A conditional with a naked type parameter distributes over unions; tuple wrapping prevents distribution.

## 7. Mapped types
```ts
type Nullable<T> = { [K in keyof T]: T[K] | null };
type Flags<T> = { [K in keyof T]: boolean };
```
Mapped types transform properties systematically and form the basis of many utility types.

## Important Points to Remember
- Generics express relationships; avoid type parameters that add no useful relationship.
- A constraint does not mean T is exactly that constraint.
- Type parameters are erased at runtime; `new T()` and `instanceof T` are invalid without a runtime constructor.
- Prefer unknown over any for untrusted input.

## Common Follow-up Questions
**Generic vs any?** Generic preserves the relationship between types; any discards checking.

**Generic vs union?** A union allows alternatives; a generic can preserve which alternative was supplied.

**What does T extends keyof U mean?** T must be a valid key type of U.

**What is infer?** It declares a type variable extracted within a conditional type pattern.

**Can generic types validate JSON?** No. Runtime validation is separate.
