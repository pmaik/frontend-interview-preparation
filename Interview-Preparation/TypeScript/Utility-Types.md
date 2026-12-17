# TypeScript Utility Types

## Overview
Utility types are built-in generic type transformations. They help derive new types from existing contracts instead of duplicating definitions. They operate at compile time and do not modify runtime values.

## 1. Object transformations
```ts
interface User {
  id: number;
  name: string;
  email?: string;
  password: string;
}
type UpdateUser = Partial<Pick<User, 'name' | 'email'>>;
type PublicUser = Omit<User, 'password'>;
type CompleteUser = Required<User>;
type ImmutableUser = Readonly<User>;
```
| Utility | Purpose |
|---|---|
| Partial<T> | Makes properties optional |
| Required<T> | Makes properties required |
| Readonly<T> | Prevents assignment to properties through this type |
| Pick<T,K> | Selects keys |
| Omit<T,K> | Excludes keys |
| Record<K,V> | Maps keys to a value type |

Partial and Readonly are shallow for ordinary object types. Omit does not remove actual runtime fields, so do not use it as a security filter for sensitive data.

## 2. Record and union transformations
```ts
type Role = 'admin' | 'editor' | 'viewer';
const permissions: Record<Role, boolean> = {
  admin: true, editor: true, viewer: false
};
type Editable = Exclude<Role, 'viewer'>;
type AdminOnly = Extract<Role, 'admin' | 'guest'>;
type Name = NonNullable<string | null | undefined>;
```
Exclude removes union members assignable to the excluded type. Extract keeps matching members. NonNullable removes null and undefined. Record with a finite key union requires all keys; Record<string,V> does not guarantee every possible key exists at runtime.

## 3. Function and async utilities
```ts
function getUser(id: number, active: boolean) {
  return { id, active };
}
type Args = Parameters<typeof getUser>; // [number, boolean]
type Result = ReturnType<typeof getUser>;
async function load() { return getUser(1, true); }
type Loaded = Awaited<ReturnType<typeof load>>;
class Service { constructor(public url: string) {} }
type ServiceArgs = ConstructorParameters<typeof Service>;
type ServiceInstance = InstanceType<typeof Service>;
```
Awaited recursively unwraps promise-like types. Parameters and ReturnType use the last signature of an overloaded function type, not overload resolution for a particular call.

## 4. Implementing common utilities
```ts
type MyPartial<T> = { [K in keyof T]?: T[K] };
type MyRequired<T> = { [K in keyof T]-?: T[K] };
type MyReadonly<T> = { readonly [K in keyof T]: T[K] };
type MyPick<T, K extends keyof T> = { [P in K]: T[P] };
type MyExclude<T, U> = T extends U ? never : T;
type MyOmit<T, K extends PropertyKey> = MyPick<T, MyExclude<keyof T, K>>;
type MyRecord<K extends PropertyKey, V> = { [P in K]: V };
type MyReturnType<T extends (...args: any[]) => any> =
  T extends (...args: any[]) => infer R ? R : never;
```
These demonstrate mapped and conditional types. The any in the function constraint is intentional to allow different parameter signatures; the inferred return type remains precise.

## 5. Deep transformations
```ts
type DeepReadonly<T> = T extends (...args: any[]) => any ? T
  : T extends object ? { readonly [K in keyof T]: DeepReadonly<T[K]> }
  : T;
```
This simplified recursive type is useful for plain objects and arrays. It does not make Map, Set or Date methods immutable and is not a universal production implementation. Runtime immutability requires separate measures.

## 6. Practical React examples
```tsx
type NativeButtonProps = React.ComponentPropsWithoutRef<'button'>;
type AppButtonProps = Omit<NativeButtonProps, 'children'> & {
  label: string;
};
function AppButton({ label, ...props }: AppButtonProps) {
  return <button {...props}>{label}</button>;
}
```
Deriving props from native elements preserves event and accessibility attributes. For React 19 ref-as-prop support, choose ComponentPropsWithRef when the component intentionally accepts a ref.

## 7. Common pitfalls
```ts
type State = { user: { name: string; age: number } };
// Partial<State> makes user optional, not user.name or user.age.
type A = { kind: 'a'; a: number };
type B = { kind: 'b'; b: string };
type DistributiveOmit<T, K extends PropertyKey> =
  T extends unknown ? Omit<T, K> : never;
type Payload = DistributiveOmit<A | B, 'kind'>;
```
Standard Omit over a union may lose variant-specific keys because keyof a union contains common keys. Distribute the transformation when each variant must be preserved.

## Important Points to Remember
- Pick and Omit reduce duplicated contracts but do not sanitize objects.
- Use Partial for patch requests only when every selected field is truly optional.
- Required does not universally remove explicit undefined unions.
- Readonly does not call Object.freeze.
- Combine utilities for precise contracts rather than broad any types.

## Common Follow-up Questions
**Pick vs Omit?** Pick selects desired keys; Omit removes unwanted keys.

**Partial vs Required?** Partial makes properties optional; Required removes optional modifiers.

**Exclude vs Omit?** Exclude transforms union members; Omit transforms object keys.

**How do you get an async function's resolved type?** Awaited<ReturnType<typeof fn>>.

**How would you type a dictionary with fixed keys?** Record<KeyUnion, ValueType>.
