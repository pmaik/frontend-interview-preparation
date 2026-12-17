# Design Systems

## Overview
A design system is a shared set of design tokens, components, interaction guidelines and documentation. It helps teams build consistent, accessible interfaces. A component library is one part of a design system, not the whole system.

## 1. Layers
```mermaid
flowchart TD
  T[Design tokens] --> P[UI primitives]
  P --> C[Composite components]
  C --> F[Product features]
```
Tokens define colors, spacing, typography and other visual decisions. Primitives include Button and Input. Composite components include Dialog and DatePicker. Product features use these building blocks.

## 2. Example tokens
```css
:root {
  --color-action: #2456c4;
  --space-2: 8px;
  --radius-control: 6px;
}
.button {
  background: var(--color-action);
  padding: var(--space-2);
  border-radius: var(--radius-control);
}
```
Prefer semantic tokens such as action or surface over hard-coded colors. Themes can override tokens. Verify contrast and focus visibility for each theme.

## 3. Governance and delivery
Use Storybook or equivalent documentation to show variants, interaction states and usage. Publish versioned packages, document breaking changes and provide migration guidance. Test keyboard behavior, accessibility and visual regressions. Assign ownership and a contribution process.

## 4. Build vs adopt
| Option | Benefit | Cost |
|---|---|---|
| Adopt MUI or similar | Faster delivery | Customization constraints |
| Headless primitives | Styling flexibility | More design work |
| Build internally | Full control | Ongoing maintenance |

## Common follow-up questions
**How do you ensure consistency across teams?** Shared tokens and components, documentation, versioning and review processes.

**How do you handle breaking changes?** Deprecate old APIs, provide migration examples and release major versions when needed.

**How do you measure success?** Adoption, reduced duplicate implementations, accessibility defects and delivery time, rather than component count alone.
