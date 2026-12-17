# Lifecycle

## Overview
A React component mounts when added to the tree, updates when React renders and commits changes for it, and unmounts when removed. Class components expose lifecycle methods; function components use hooks to synchronize with external systems.

## 1. Class lifecycle
| Phase | Common methods |
|---|---|
| Mount | constructor, render, componentDidMount |
| Update | render, componentDidUpdate |
| Unmount | componentWillUnmount |
| Error | getDerivedStateFromError, componentDidCatch |

Other methods include shouldComponentUpdate, static getDerivedStateFromProps and getSnapshotBeforeUpdate. Legacy UNSAFE lifecycle methods should be avoided in new code.

## 2. Class subscription example
```jsx
class Chat extends React.Component {
  componentDidMount() { this.connection = connect(this.props.roomId); }
  componentDidUpdate(prevProps) {
    if (prevProps.roomId !== this.props.roomId) {
      this.connection.disconnect();
      this.connection = connect(this.props.roomId);
    }
  }
  componentWillUnmount() { this.connection.disconnect(); }
  render() { return <p>Chat</p>; }
}
```

## 3. Function component equivalent
```jsx
function Chat({ roomId }) {
  useEffect(() => {
    const connection = connect(roomId);
    return () => connection.disconnect();
  }, [roomId]);
  return <p>Chat</p>;
}
```
The effect describes a synchronization process rather than manually separating mount and update. Cleanup happens when roomId changes and on unmount. Effects are not exact equivalents of class lifecycle methods; timing differs.

## 4. Render and commit phases
Render calculates the next tree and must remain pure. React may restart or abandon rendering. Commit applies changes, updates refs and runs layout effects; passive effects are scheduled separately. Class render-phase methods must not perform side effects.

## 5. State preservation and remounting
Changing component type or key at a position can unmount the old component and mount a new one, resetting its state. Ordinary prop changes do not necessarily remount a component.

## Important Points to Remember
- Development Strict Mode can repeat render and effect work to reveal bugs.
- Class componentDidMount and componentDidUpdate are commit-phase methods; useLayoutEffect is closer for pre-paint measurements.
- Error boundaries still commonly use class lifecycle APIs or a library abstraction.

## Common Follow-up Questions
**Does useEffect with [] exactly equal componentDidMount?** No; timing, cleanup and development checks differ.

**What causes unmounting?** Removing a component or replacing its identity through type/key changes.

**Where should subscriptions be cleaned up?** In effect cleanup or componentWillUnmount, and when the subscription inputs change.
