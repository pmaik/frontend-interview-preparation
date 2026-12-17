# Flexbox and Grid

## Overview
Flexbox is mainly a one-dimensional layout system: it arranges items along a row or column. CSS Grid is a two-dimensional system that controls rows and columns together. Both are responsive and can be combined in the same interface.

## 1. Flexbox axes
```css
.toolbar {
  display: flex;
  flex-direction: row;
  justify-content: space-between;
  align-items: center;
  gap: 12px;
}
```
The main axis follows flex-direction; the cross axis is perpendicular. justify-content distributes available main-axis space, align-items aligns items on the cross axis. With column direction, the main axis normally becomes vertical. Writing mode also affects axes.

## 2. Flex sizing
```css
.sidebar { flex: 0 0 240px; }
.content { flex: 1 1 0; min-width: 0; }
```
`flex: grow shrink basis` controls how free space is distributed. Basis is the initial main-axis size; grow distributes positive free space; shrink distributes negative free space, weighted by basis. Minimum and maximum sizes can constrain the result.

For a 600px container with two 100px bases and grow factors 1 and 2, the remaining 400px is distributed approximately 133px and 267px, giving 233px and 367px (assuming no other constraints).

`flex: 1` typically expands to 1 1 0% in browsers. `flex: auto` means 1 1 auto. `flex: none` means 0 0 auto.

## 3. Wrapping and alignment
```css
.tags { display: flex; flex-wrap: wrap; gap: 8px; }
.action { margin-inline-start: auto; }
```
Each flex line distributes space independently. align-content distributes lines when there is extra cross-axis space in a wrapping container. align-self overrides alignment for an individual item. Auto margins absorb available space before justify-content.

## 4. Grid tracks and placement
```css
.layout {
  display: grid;
  grid-template-columns: 240px minmax(0, 1fr);
  grid-template-rows: auto 1fr auto;
  grid-template-areas: 'header header' 'sidebar main' 'footer footer';
  gap: 16px;
}
.header { grid-area: header; }
.sidebar { grid-area: sidebar; }
.main { grid-area: main; }
.footer { grid-area: footer; }
```
A track is a row or column. Explicit tracks are declared; implicit tracks are created when placement requires them. `fr` distributes available space after other track sizing requirements. `minmax(0, 1fr)` helps prevent content-based minimums from causing overflow.

## 5. Responsive cards without media queries
```css
.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 240px), 1fr));
  gap: 16px;
}
```
Auto-fill creates as many tracks as fit, retaining empty tracks. Auto-fit collapses empty tracks so occupied tracks can expand. min() prevents the minimum card width from exceeding a narrow container.

## 6. Comparison
| Feature | Flexbox | Grid |
|---|---|---|
| Main purpose | Row or column | Rows and columns |
| Sizing | Item-driven flexibility | Track-based sizing |
| Wrapping | Independent lines | Shared tracks |
| Best use | Toolbar, navigation, alignment | Dashboard, card matrix, page layout |

## 7. Practical examples
```css
.center { display: grid; place-items: center; min-height: 200px; }
.card { display: flex; flex-direction: column; }
.card-footer { margin-top: auto; }
.truncate { min-width: 0; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
```
The card footer moves to the bottom when the card has extra height. The truncate pattern addresses the automatic minimum size of flex items.

## Important Points to Remember
- Visual reordering with order or grid placement does not generally change DOM reading or keyboard order.
- gap creates spacing without outer margins.
- Grid items can also be flex containers.
- Grid subgrid allows nested grids to align with parent tracks.

## Common Follow-up Questions
**align-items vs align-content?** Items within their alignment area versus distribution of lines/tracks in available space.

**Why does flex item overflow?** Its automatic minimum size may be content-based; try min-width:0 (or min-height:0 for column layouts).

**Can Flexbox create a two-dimensional layout?** It can wrap, but lines are independent; Grid is better for shared column alignment.

**What is the difference between auto-fit and auto-fill?** Auto-fit collapses empty repeated tracks; auto-fill retains them.
