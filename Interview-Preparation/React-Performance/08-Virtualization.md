# Virtualization

## Overview
Virtualization (windowing) renders only the items visible in a scroll viewport plus a small buffer. It reduces DOM nodes, React rendering work, layout and memory costs for large lists and tables.

## 1. How it works
For fixed-height rows, calculate the visible range from scrollTop, viewport height and row height. A spacer represents the full list height, while visible rows are positioned at their actual offsets.

```jsx
function VirtualList({ items }) {
  const height = 300, rowHeight = 30, overscan = 4;
  const [top, setTop] = useState(0);
  const start = Math.max(0, Math.floor(top / rowHeight) - overscan);
  const end = Math.min(items.length,
    Math.ceil((top + height) / rowHeight) + overscan);
  return <div style={{ height, overflow: 'auto' }}
    onScroll={e => setTop(e.currentTarget.scrollTop)}>
    <div style={{ height: items.length * rowHeight, position: 'relative' }}>
      {items.slice(start, end).map((item, i) =>
        <div key={item.id} style={{ position: 'absolute', top: (start+i)*rowHeight,
          height: rowHeight, width: '100%' }}>{item.name}</div>)}
    </div>
  </div>;
}
```
This is a simplified fixed-height example, not a production library. Production implementations handle resizing, scroll correction, keyboard focus and dynamic measurement.

## 2. Overscan and variable heights
Overscan renders extra rows around the viewport to reduce blank flashes during fast scrolling. Too much overscan reduces the benefit. Variable heights require measured or estimated sizes and offset calculations; ResizeObserver can help track size changes.

## 3. Virtualization vs pagination vs infinite scroll
| Technique | Purpose |
|---|---|
| Virtualization | Limit rendered DOM nodes |
| Pagination | Fetch/display data in pages |
| Infinite scroll | Load more data as user scrolls |
These can be combined. Infinite scroll alone can still accumulate thousands of DOM nodes.

## 4. Practical dashboard design
For a 50,000-row analytics table, use server-side filtering and pagination where possible, virtualize visible rows and potentially columns, keep selection state outside unmounted rows, and use stable item IDs. Libraries include TanStack Virtual, react-window and react-virtualized.

## Important Points to Remember
- Virtualization does not reduce the cost of filtering the entire in-memory dataset.
- Rows leaving the window may unmount, so persistent state should live elsewhere.
- Accessibility, focus management, browser find and printing need special consideration.
- Measure before using it for small lists.

## Common Follow-up Questions
**How does scrolling remain correct with few DOM nodes?** A spacer preserves total scroll height and rows are positioned at calculated offsets.

**What is overscan?** Extra rendered items outside the viewport.

**Can virtualization improve memory?** It reduces mounted UI memory, not necessarily the memory of all fetched data.

**How handle dynamic row heights?** Measure rows, cache sizes and update offsets while preserving scroll position.
