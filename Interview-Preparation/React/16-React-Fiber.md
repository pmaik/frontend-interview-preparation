# React Fiber

## Overview
Fiber is React's internal reconciliation architecture. It represents components and host elements as units of work, allowing React to organize rendering, track state and prioritize updates. With concurrent features, React can pause, resume or abandon rendering work before committing a consistent UI.

## 1. Why Fiber was introduced
Earlier React reconciliation used a largely synchronous recursive traversal. Large updates could occupy the main thread and delay user input. Fiber, introduced in React 16, represents work using linked nodes so React can yield between units of work when appropriate.

## 2. Fiber node structure
A Fiber node conceptually contains information such as component type, key, props, state, pending work and links to child, sibling and parent (return) nodes. It can also reference an alternate Fiber. These are implementation details, not public APIs.

```text
App
 └─ child: Dashboard
     ├─ child: Header
     └─ sibling: Footer (sibling of Header within Dashboard)
```
The child/sibling/return links allow React to traverse work without relying exclusively on recursive JavaScript calls.

## 3. Current and work-in-progress trees
React maintains a current committed tree and builds or reuses work-in-progress Fibers while preparing updates. This is often called double buffering. When a render completes and commits, the finished tree becomes current. An interrupted render need not become visible to the user.

## 4. Render and commit phases
| Render | Commit |
|---|---|
| Calculate next UI and reconcile | Apply changes to host environment |
| Can be interrupted for concurrent work | Synchronous DOM mutation work |
| Must be pure | Refs and layout effects are processed here |

Passive effects are scheduled separately; they do not necessarily run after paint in every case.

## 5. Scheduling and priorities
React internally uses lanes to represent categories of pending work and priorities. Urgent input updates can take precedence over transition work. The exact lane representation is private and can change.

```jsx
function Search({ items }) {
  const [text, setText] = useState('');
  const [query, setQuery] = useState('');
  const [pending, startTransition] = useTransition();
  function handleChange(e) {
    const value = e.target.value;
    setText(value);
    startTransition(() => setQuery(value));
  }
  return <><input value={text} onChange={handleChange} />
    {pending && <span>Updating...</span>}
    <Results items={items} query={query} /></>;
}
```
The input update is urgent; rendering results can be interruptible transition work. startTransition calls its callback immediately; it marks state updates rather than moving code to another thread.

## Important Points to Remember
- Fiber is not the Virtual DOM itself; it is the internal work and identity representation.
- Concurrent rendering is not multithreaded JavaScript execution.
- React cannot interrupt an arbitrary long synchronous function halfway through.
- Render-phase side effects are unsafe because a render can be restarted or discarded.
- Fiber internals should not be used as application APIs.

## Common Follow-up Questions
**Does Fiber make every update asynchronous?** No. Some updates are synchronous or urgent; scheduling depends on the update and root.

**Can React interrupt the commit phase?** The DOM mutation commit is synchronous; interruptible work primarily occurs during rendering.

**What is the difference between Fiber and reconciliation?** Reconciliation is the matching process; Fiber is the architecture that represents and schedules that work.

**Does useTransition make filtering itself faster?** No. It changes scheduling of rendering, not the computational complexity of filtering.
