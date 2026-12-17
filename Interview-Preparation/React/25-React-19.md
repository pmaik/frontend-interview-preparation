# React 19

## Overview
React 19 introduced Actions, hooks for asynchronous mutations and optimistic UI, the use API, ref as a prop for function components and improvements to forms, hydration and document resources. These features reduce common boilerplate while preserving React's declarative model. This note focuses on the React 19.0 baseline rather than assuming every later minor-version feature.

## 1. Actions and useActionState
Actions are functions used in transitions, commonly for asynchronous mutations. useActionState tracks the result and pending status of an action.

```jsx
import { useActionState } from 'react';
async function save(previousState, formData) {
  const name = String(formData.get('name') ?? '').trim();
  if (!name) return { error: 'Name is required' };
  try {
    await saveUser(name);
    return { error: null };
  } catch {
    return { error: 'Could not save' };
  }
}
function ProfileForm() {
  const [state, action, pending] = useActionState(save, { error: null });
  return <form action={action}>
    <input name="name" />
    <button disabled={pending}>Save</button>
    {state.error && <p>{state.error}</p>}
  </form>;
}
```
The action receives previous state and the submitted payload. Function-valued form actions integrate with transitions. Successful form actions reset uncontrolled fields; design validation behavior accordingly. Server Functions require framework support; not every Action runs on the server.

## 2. useFormStatus
```jsx
import { useFormStatus } from 'react-dom';
function SubmitButton() {
  const { pending } = useFormStatus();
  return <button disabled={pending}>{pending ? 'Saving...' : 'Save'}</button>;
}
```
Render SubmitButton inside the form it observes. It cannot read the status of a form created in the same component that calls the hook.

## 3. useOptimistic
```jsx
function MessageList({ messages, send }) {
  const [optimistic, addOptimistic] = useOptimistic(messages,
    (current, text) => [...current, { text, pending: true }]);
  async function action(formData) {
    const text = String(formData.get('message'));
    addOptimistic(text);
    await send(text); // parent updates authoritative messages on success
  }
  return <><ul>{optimistic.map((m, i) => <li key={i}>{m.text}{m.pending && ' (sending)'}</li>)}</ul>
    <form action={action}><input name="message" /><button>Send</button></form></>;
}
```
Optimistic state is temporary during the Action. When it finishes, React returns to the authoritative state. Handle failures explicitly and use stable message IDs in production lists.

## 4. use API
```jsx
function Profile({ userPromise }) {
  const user = use(userPromise);
  return <p>{user.name}</p>;
}
```
use can read a promise or context. Unlike ordinary hooks, it may be called in conditions and loops, but must be called inside a component or hook. Do not wrap use in try/catch; use Suspense and error boundaries for promise resources.

## 5. ref as a prop
```jsx
function Input({ ref, ...props }) {
  return <input ref={ref} {...props} />;
}
```
React 19 function components can receive ref directly, so forwardRef is no longer necessary for new components targeting React 19. Existing forwardRef code remains supported. Class component refs still refer to instances.

## 6. Other improvements
- Context can be rendered as `<ThemeContext value={theme}>` instead of `<ThemeContext.Provider>`.
- Ref callbacks can return cleanup functions.
- Document metadata such as title and meta can be rendered from components and placed in the document head by React.
- Resource APIs such as preload and preinit help coordinate resource loading.
- Hydration mismatch diagnostics are improved.
- React Compiler is a separate build-time tool, not automatically enabled by installing React 19.

## 7. Migration considerations
Use the modern JSX transform, check dependency compatibility, update React and React DOM together, and review removed legacy APIs such as ReactDOM.render and legacy context. Run tests and measure real application behavior. For TypeScript, update React type packages and review ref callback return types.

## Important Points to Remember
- Actions simplify mutation state but do not replace all server-state caching libraries.
- Optimistic UI must reconcile with authoritative server data and handle errors.
- use is not a replacement for useEffect; they solve different problems.
- Server Components and Server Functions need compatible framework/build integration.

## Common Follow-up Questions
**useActionState vs useState?** useActionState manages action results and pending status; useState manages general local state.

**useOptimistic vs useTransition?** useOptimistic displays temporary expected state; useTransition marks updates as non-urgent and tracks pending work.

**Does React 19 remove forwardRef?** No, it makes it unnecessary for new function components targeting React 19.

**Does React 19 automatically memoize all components?** No. React Compiler is separately configured.
