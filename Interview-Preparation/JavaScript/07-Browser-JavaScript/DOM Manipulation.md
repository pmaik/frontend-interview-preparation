# DOM Manipulation

## Overview
The DOM is a tree of objects representing an HTML document. JavaScript uses DOM APIs to read and modify elements, attributes, styles and content. Changes may trigger style calculation, layout and painting.

## Selecting and updating elements
```js
const list = document.querySelector('#list');
const item = document.createElement('li');
item.textContent = 'New item';
item.classList.add('active');
list.append(item);
item.dataset.id = '42';
```
`querySelector` returns the first match or null. `querySelectorAll` returns a static NodeList. `getElementsByClassName` returns a live HTMLCollection.

## Content and security
| API | Behavior |
|---|---|
| textContent | Reads or writes text without parsing HTML |
| innerText | Rendered text; reading may require layout |
| innerHTML | Parses HTML; unsafe with untrusted input |

## Performance
```js
const fragment = document.createDocumentFragment();
for (const name of names) {
  const li = document.createElement('li');
  li.textContent = name;
  fragment.append(li);
}
list.append(fragment);
```
Batch updates where useful. Avoid alternating layout reads (offsetWidth, getBoundingClientRect) with style writes, which can force synchronous layout. A fragment is useful for building a subtree, but is not a guaranteed performance improvement.

## React use case
Use refs for focus, measurement or integration with imperative libraries. Avoid manually modifying DOM nodes managed by React.

## Important Points to Remember
- Attributes and DOM properties are related but not identical; input.value represents current input state.
- Removing a node does not free it if references remain.
- DOM updates are synchronous; rendering may happen later.

## Common Follow-up Questions
**DOM vs Virtual DOM?** DOM is the browser's document representation; React's virtual representation helps calculate UI updates.

**Reflow vs repaint?** Layout calculates geometry; painting draws visual content. Not every change requires layout.

**How to prevent XSS when inserting text?** Use textContent for untrusted text; sanitize HTML when HTML is required.
