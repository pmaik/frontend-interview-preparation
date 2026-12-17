# useContext

## Overview
useContext reads the value from the nearest matching context provider above a component. It helps share values such as theme, locale or authentication without passing props through every intermediate component.

## 1. Basic usage
```jsx
const ThemeContext = createContext('light');
function App() {
  const [theme, setTheme] = useState('dark');
  return <ThemeContext.Provider value={theme}>
    <button onClick={() => setTheme(t => t === 'dark' ? 'light' : 'dark')}>Toggle</button>
    <Dashboard />
  </ThemeContext.Provider>;
}
function Profile() {
  const theme = useContext(ThemeContext);
  return <p>{theme}</p>;
}
```
React 19 also supports `<ThemeContext value={theme}>`. The default value is used only when there is no matching provider; a provider with undefined supplies undefined.

## 2. Intermediate component re-rendering
```jsx
const Dashboard = memo(function Dashboard() {
  return <LeaderBoard />;
});
function LeaderBoard() { return <Profile />; }
```
Assume App renders Dashboard with unchanged props, only Profile consumes ThemeContext, and there are no other updates. When theme changes:

- App renders because its state changed.
- Dashboard can skip its ordinary parent-driven render because it is memoized.
- LeaderBoard need not render merely because context changed.
- Profile still renders because it subscribes to the changed context. React can reach it through memoized ancestors.

Without memoization, App's ordinary render can also cause Dashboard and LeaderBoard to render. Context propagation and parent-driven rendering are separate mechanisms. memo is an optimization, not a guarantee of an exact render count.

## 3. Provider value identity
```jsx
const value = useMemo(() => ({ theme, setTheme }), [theme]);
return <ThemeContext.Provider value={value}>{children}</ThemeContext.Provider>;
```
React compares provider values with Object.is. An inline object creates a new identity on every provider render. Memoizing the value avoids unnecessary context notifications when its contents have not changed. It does not stop updates when theme actually changes, or ordinary parent-driven renders.

## 4. Splitting contexts
```jsx
const ThemeState = createContext(null);
const ThemeDispatch = createContext(null);
function ThemeProvider({ children }) {
  const [theme, setTheme] = useState('light');
  return <ThemeDispatch.Provider value={setTheme}>
    <ThemeState.Provider value={theme}>{children}</ThemeState.Provider>
  </ThemeDispatch.Provider>;
}
```
A dispatch-only consumer does not receive state context notifications. For frequently changing large stores, selector-based external state management can provide more granular subscriptions.

## 5. Context vs Redux
| Context | Redux Toolkit |
|---|---|
| Dependency/value sharing | External state management |
| Consumers subscribe to whole context value | Selectors can subscribe to specific derived values |
| No built-in middleware | Middleware and DevTools |
| Good for theme, locale, auth dependencies | Useful for complex shared client state |

## Important Points to Remember
- memo cannot block a context update for a component that consumes that context.
- Destructuring one property from context does not create a selective subscription.
- Providers must be above consumers; a provider returned by the same component does not affect that component's own useContext call.
- Context is not a server-state caching solution.

## Common Follow-up Questions
**Do all descendants render when context changes?** Context itself schedules consumers, not every descendant. Ordinary parent renders may still render non-consumers.

**How do you optimize context?** Split values by update frequency, stabilize provider values, colocate state and consider selectors for large stores.

**Can a memoized parent prevent a consumer from updating?** No.
