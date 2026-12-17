# CSS Layouts

## Overview
CSS layout determines the size and position of elements. Normal flow is the default; Flexbox, Grid and positioning provide additional control. Choose the layout mechanism based on the relationship between elements rather than using absolute positioning for everything.

## 1. Box model
Every box has content, padding, border and margin. With content-box, declared width excludes padding and border. With border-box, width includes them.
```css
*, *::before, *::after { box-sizing: border-box; }
.card { width: 300px; padding: 20px; border: 2px solid; }
```
The border-box width is 300px; content width is 256px. Margins are outside the declared width.

## 2. Display and normal flow
| Display | Behavior |
|---|---|
| block | Usually starts a new line and fills available inline space |
| inline | Flows within text; ordinary non-replaced inline boxes ignore width/height |
| inline-block | Inline-level box with configurable dimensions |
| flex | One-dimensional flexible layout |
| grid | Two-dimensional track layout |
| none | Removes element from layout |

Vertical margins of normal-flow block boxes may collapse under certain conditions. Flex and grid item margins do not collapse with each other.

## 3. Positioning
| Position | Behavior |
|---|---|
| static | Normal flow; offsets do not apply |
| relative | Keeps flow space; offsets visual position |
| absolute | Removed from flow; positioned relative to containing block |
| fixed | Removed from flow; usually relative to viewport |
| sticky | In flow; sticks at an inset within its scroll container and containing block |
```css
.card { position: relative; }
.badge { position: absolute; top: 8px; right: 8px; }
.toolbar { position: sticky; top: 0; z-index: 2; }
```
Transforms and certain other properties can establish containing blocks for absolute/fixed descendants. Sticky needs an inset and sufficient scroll space; ancestor overflow can change the relevant scroll container.

## 4. Stacking contexts
z-index compares boxes within a stacking context. A child with z-index: 9999 cannot escape a lower parent stacking context. Positioned elements with non-auto z-index, opacity below 1, transforms and isolation:isolate are common creators. Fixed and sticky elements also create stacking contexts.
```css
.sidebar { position: relative; z-index: 1; }
.sidebar .popup { position: absolute; z-index: 9999; }
.header { position: relative; z-index: 2; }
```
The header can still appear above the popup. React portals can move overlays outside problematic ancestor contexts; native modal dialogs enter the top layer.

## 5. Responsive layout
```css
.dashboard { display: grid; grid-template-columns: 240px minmax(0, 1fr); gap: 16px; }
@media (max-width: 768px) {
  .dashboard { grid-template-columns: 1fr; }
}
```
Media queries respond to viewport conditions. Container queries respond to a container's size, useful for reusable components.
```css
.panel { container-type: inline-size; }
@container (min-width: 500px) {
  .panel-content { display: grid; grid-template-columns: 1fr 1fr; }
}
```
Use relative units, fluid sizes and content-driven breakpoints. `rem` refers to root font size; `em` generally refers to element font size (parent font size when setting font-size). `dvh` follows dynamic viewport height.

## 6. Overflow and rendering
`overflow: auto` creates a scroll container when needed; hidden clips and permits programmatic scrolling; clip clips without creating a scroll container. `display: none` removes layout space, while `visibility: hidden` preserves it. Opacity zero preserves layout and may still allow interaction.
Layout calculates geometry, paint draws pixels, and compositing combines layers. Changing width can trigger layout; transform/opacity animations often avoid layout and may be composited. Avoid alternating layout reads and writes in loops.

## Important Points to Remember
- Use Grid for page structure, Flexbox for alignment within components.
- Percentage sizes depend on the relevant containing block and property.
- Use min-width: 0 on flex/grid items when long content prevents shrinking.
- A large z-index is not a universal solution to overlay bugs.

## Common Follow-up Questions
**Why is sticky not working?** Check inset, ancestor overflow, available scroll distance and container height.

**How center an element?** Grid place-items:center or flex justify-content:center and align-items:center, with available space.

**What is a containing block?** The reference rectangle used to resolve certain sizes and positions.

**Reflow vs repaint?** Layout recalculates geometry; paint updates visual pixels. Layout changes often require painting too.
