# Controlled vs Uncontrolled Components

## Overview
A controlled input receives its current value from React state and reports changes through an event handler. An uncontrolled input stores its current value in the DOM; React can read it through a ref or form submission.

## 1. Controlled input
```jsx
function Search() {
  const [query, setQuery] = useState('');
  return <input value={query} onChange={e => setQuery(e.target.value)} />;
}
```
React state is the source of truth. This makes live validation, dependent fields and conditional UI straightforward.

## 2. Uncontrolled input
```jsx
function Form() {
  const inputRef = useRef(null);
  return <form onSubmit={e => {
    e.preventDefault();
    console.log(inputRef.current.value);
  }}><input ref={inputRef} defaultValue="Guest" /><button>Save</button></form>;
}
```
defaultValue initializes the field but does not control subsequent edits.

## 3. FormData alternative
```jsx
function handleSubmit(e) {
  e.preventDefault();
  const data = new FormData(e.currentTarget);
  console.log(data.get('email'));
}
```
Give the input a name attribute. This works without keeping every field in React state.

## Comparison
| Controlled | Uncontrolled |
|---|---|
| value / checked | defaultValue / defaultChecked |
| React state owns value | DOM owns value |
| Convenient live validation | Convenient native forms |
| State updates can render components | No state update needed per keystroke |

## Important Points to Remember
- Do not switch an input between controlled and uncontrolled during its lifetime.
- Initialize controlled text values to an empty string rather than undefined.
- Controlled checkboxes use checked and e.target.checked.
- File inputs are uncontrolled; read selected files from the DOM.
- Controlled inputs are not inherently slow. Colocate state and measure performance.

## Common Follow-up Questions
**Why is my controlled input read-only?** A value without a suitable onChange handler cannot update normally.

**Which approach does React Hook Form use?** It commonly uses uncontrolled native inputs and subscriptions, with Controller for controlled integrations.

**Can custom components be controlled?** Yes, a parent can own their value and pass an onChange callback.
