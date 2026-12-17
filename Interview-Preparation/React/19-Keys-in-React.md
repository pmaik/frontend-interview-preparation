# Keys in React

## Overview
Keys help React identify sibling elements across renders. Stable keys allow React to preserve the correct component state when list items are added, removed or reordered.

## 1. Correct usage
```jsx
users.map(user => <UserRow key={user.id} user={user} />);
```
Choose a stable ID from the data, not a value generated during rendering.

## 2. Why index keys can cause bugs
```jsx
items.map((item, index) => <Row key={index} item={item} />);
```
Suppose Row contains an uncontrolled input. If a new item is inserted at the beginning, the old key 0 now represents a different item. React may reuse the input and its previous value for the wrong row. Stable IDs avoid this identity mismatch.

Index keys can be acceptable for a truly static list whose items never reorder, insert or delete and whose identity is positional.

## 3. Resetting state intentionally
```jsx
<ProfileForm key={user.id} user={user} />
```
Switching users remounts the form, resetting its state and running cleanup for the old instance.

## 4. Fragments
```jsx
items.map(item => <Fragment key={item.id}>
  <dt>{item.name}</dt><dd>{item.value}</dd>
</Fragment>);
```
The shorthand fragment syntax cannot accept a key.

## Important Points to Remember
- Keys must be unique among siblings, not across the entire application.
- key is a special React field, not a normal prop.
- Math.random() during render creates unstable identity.
- useId is for accessibility relationships, not list keys.
- Keys do not by themselves prevent re-rendering.

## Common Follow-up Questions
**Can the same key be used in different lists?** Yes.

**Why does changing a key reset state?** React treats the element as a different identity.

**Should we use an index for a sortable table?** No, use stable row IDs.
