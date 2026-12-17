# Frontend Design Patterns

## Overview
Design patterns are reusable approaches to recurring design problems. They are not mandatory templates. In React, patterns help separate behavior, compose UI and isolate dependencies.

## 1. Container and presentational pattern
A container fetches data and coordinates behavior; a presentational component receives props and renders. Modern hooks often replace dedicated container components.

```tsx
function UsersPage() {
  const users = useUsers();
  return <UsersList users={users.data ?? []} />;
}
```
This makes UsersList easy to test with static data. Do not create a container for every trivial component.

## 2. Custom hook pattern
```tsx
function useToggle(initial = false) {
  const [open, setOpen] = useState(initial);
  return { open, toggle: () => setOpen(v => !v) };
}
```
Hooks reuse stateful logic, not shared state itself. Each invocation has its own state unless it reads a shared store or context.

## 3. Compound components
Tabs, menus and accordions can expose cooperating components such as Tabs.List and Tabs.Panel. A context can coordinate selection. This gives consumers flexible layout but requires careful accessibility and validation of component relationships.

## 4. Adapter pattern
```ts
type ApiUser = { user_id: string; full_name: string };
const toUser = (u: ApiUser) => ({ id: u.user_id, name: u.full_name });
```
Adapters isolate backend response formats from UI models. They are especially useful during API migrations.

## 5. Strategy pattern
```ts
const formatters = {
  count: (n: number) => String(n),
  percent: (n: number) => `${(n * 100).toFixed(1)}%`,
};
function format(value: number, kind: keyof typeof formatters) {
  return formatters[kind](value);
}
```
Select interchangeable behavior without spreading conditional logic throughout components. Useful for chart formats and validation policies.

## 6. Other patterns
| Pattern | Use case | Caveat |
|---|---|---|
| Provider | Theme or shared dependencies | Context updates consumers |
| Observer | Store subscriptions | Unsubscribe correctly |
| HOC | Wrap a component with behavior | Wrapper and prop complexity |
| Render props | Consumer controls rendering | Nested callbacks |
| Facade | Simple interface over complex services | Avoid hiding important errors |
| Factory | Create configured objects | Avoid needless indirection |

## Common follow-up questions
**HOC vs custom hook?** HOC wraps a component; a hook reuses logic within a function component. Hooks are usually simpler for new React code.

**When is an adapter useful?** When external data or APIs change independently of the UI.

**Should we use patterns everywhere?** No. Use them to solve concrete problems; unnecessary abstraction increases maintenance cost.
