# Error Boundaries

## Overview
An error boundary catches errors thrown by descendant components during rendering and relevant lifecycle work, displays fallback UI and can report the error. It prevents a failing subtree from taking down the entire application.

## 1. Implementation
```jsx
class ErrorBoundary extends React.Component {
  state = { hasError: false };
  static getDerivedStateFromError() {
    return { hasError: true };
  }
  componentDidCatch(error, info) {
    console.error(error, info.componentStack);
  }
  render() {
    return this.state.hasError ? <p>Something went wrong.</p> : this.props.children;
  }
}
```
```jsx
<ErrorBoundary><Dashboard /></ErrorBoundary>
```
getDerivedStateFromError calculates fallback state; componentDidCatch is useful for logging. React has no built-in function-component hook that directly implements an error boundary; libraries can provide convenient wrappers.

## 2. What boundaries do not catch
Ordinary event handler errors, asynchronous timer or promise callback errors, server-side rendering errors and errors in the boundary itself are not caught by that boundary. Handle these at their appropriate source. React 19 Actions and transition error handling have special integration with boundaries.

## 3. Recovery and placement
Place boundaries around meaningful areas such as a route, dashboard widget or editor. A retry can reset boundary state or remount it with a new key. If the underlying failure remains, the fallback will appear again.

## 4. Suspense comparison
| Error boundary | Suspense |
|---|---|
| Handles rendering failures | Handles supported pending resources |
| Error fallback | Loading fallback |
| Recovery may require retry | React retries when resource becomes ready |

## Important Points to Remember
- A try/catch around returned JSX does not catch errors from later child rendering.
- Use try/catch for event handlers and ordinary async requests.
- React 19 root options include onCaughtError, onUncaughtError and onRecoverableError for reporting.
- Avoid exposing sensitive error details to end users.

## Common Follow-up Questions
**Can a boundary catch its own render error?** No; an ancestor boundary may catch it.

**Can one boundary wrap the entire app?** Yes, but smaller boundaries can preserve unaffected UI.
