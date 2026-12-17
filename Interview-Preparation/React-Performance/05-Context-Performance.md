# Context Performance

## Overview
Context shares values without passing props through every intermediate component. When a provider value changes according to Object.is, React updates consumers of that context. memo does not block context updates in a consumer.

## 1. Provider identity
```jsx
const ThemeContext = createContext(null);
function ThemeProvider({ children }) {
  const [theme, setTheme] = useState('light');
  const value = useMemo(() => ({ theme, setTheme }), [theme]);
  return <ThemeContext.Provider value={value}>{children}</ThemeContext.Provider>;
}
```
Without useMemo, an unrelated provider render creates a new object and may notify consumers. When theme actually changes, consumers still update.

## 2. Intermediate components
```jsx
const Dashboard = memo(function Dashboard() {
  return <Leaderboard />;
});
function Leaderboard() { return <Profile />; }
function Profile() {
  const { theme } = useContext(ThemeContext);
  return <p>{theme}</p>;
}
```
Assuming stable props and no other updates, Dashboard and Leaderboard can skip their own renders while Profile renders on context change. React can traverse through ancestors without calling their component functions. Without memo, parent-driven rendering can also render intermediate components.

## 3. Split contexts
```jsx
const StateContext = createContext(null);
const DispatchContext = createContext(null);
function StoreProvider({ children }) {
  const [state, dispatch] = useReducer(reducer, initialState);
  return <DispatchContext.Provider value={dispatch}>
    <StateContext.Provider value={state}>{children}</StateContext.Provider>
  </DispatchContext.Provider>;
}
```
Dispatch has stable identity. Components consuming only dispatch are not notified by changes to StateContext, though normal parent-driven renders remain possible.

## 4. Isolate consumers
Read context in a small wrapper and pass only the required primitive to a memoized expensive child. This does not stop the wrapper from rendering, but can protect expensive work.

## 5. Context vs external stores
Context works well for themes, locale and relatively stable shared configuration. For frequently changing large state, selector-based stores can offer more granular subscriptions. Server-state libraries additionally manage caching and request lifecycle.

## Important Points to Remember
- Destructuring one field from useContext does not subscribe only to that field.
- Memoizing a provider value does not prevent all descendant renders.
- Avoid one giant context containing unrelated rapidly changing values.
- React 19 also supports rendering the context itself as a provider.

## Common Follow-up Questions
**Can memo block context propagation?** No.

**Will every descendant render on context change?** Not necessarily; consumers are notified, while other renders depend on normal parent-child behavior.

**Why split state and dispatch?** Dispatch-only consumers need not receive state-change notifications.

**When choose Redux over Context?** When granular subscriptions, complex shared state and debugging tools justify it.
