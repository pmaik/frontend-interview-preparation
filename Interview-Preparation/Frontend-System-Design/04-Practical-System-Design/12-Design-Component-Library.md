# Design Component Library

## 1. Overview

Build reusable, accessible UI primitives shared by multiple products. In an interview, clarify the scope first and explain the data flow before discussing individual libraries.

## 2. Requirements

**Functional:** Buttons, inputs, dialogs, tables, themes, documentation and versioned releases.

**Non-functional:** Consistent APIs, accessibility, tree-shakable builds, backwards compatibility.

## 3. Architecture and component hierarchy

Tokens → Primitives → Composed components → Product applications; Storybook documents usage.

```mermaid
flowchart TD
  U[User interaction] --> V[Feature components]
  V --> S[Local UI state]
  V --> Q[Query or mutation layer]
  Q --> A[Backend API]
  A --> D[(Persistent storage)]
  A --> Q
  Q --> V
```

Keep presentation separate from data fetching and domain transformations. The backend enforces permissions and validates writes.

## 4. State management

Prefer controlled props for externally owned state and default props for uncontrolled usage; context for compound components and theme.

## 5. API design

Public TypeScript props are the API contract; publish package exports and peer dependencies for React.

These are proposed API contracts, not existing service endpoints. Return structured errors and validate permissions on the server.

## 6. Implementation example

```tsx
type ButtonProps = React.ComponentPropsWithoutRef<"button"> & {
  variant?: "primary" | "secondary";
};
function Button({ variant = "primary", type = "button", ...props }: ButtonProps) {
  return <button {...props} type={type} className={`btn-${variant} ${props.className ?? ""}`} />;
}
```

This snippet illustrates one core operation; surrounding imports, state, types and error handling depend on the application.

## 7. Performance and scalability

Use CSS variables for semantic tokens, ESM exports and accurate sideEffects metadata (preserve CSS imports). Test keyboard navigation, focus, screen readers and visual regressions. Document variants and examples.

## 8. Edge cases and reliability

Dialogs need focus trapping, Escape and focus restoration. Avoid breaking prop changes; use deprecation periods, semantic versioning and migration guides. Test SSR compatibility.

## 9. Design trade-offs

Headless primitives allow custom styling but require more integration. Styled components provide consistency but may limit customization. Avoid a giant component with dozens of boolean props.

## 10. Common follow-up questions

**How to avoid duplicate React?**

Declare React as peer dependency and externalize it in library build.

**How to make components accessible?**

Native semantics first, then appropriate ARIA and keyboard behavior.

## 11. Quick revision

Build reusable, accessible UI primitives shared by multiple products. Prefer controlled props for externally owned state and default props for uncontrolled usage; context for compound components and theme. Headless primitives allow custom styling but require more integration. Styled components provide consistency but may limit customization. Avoid a giant component with dozens of boolean props.
