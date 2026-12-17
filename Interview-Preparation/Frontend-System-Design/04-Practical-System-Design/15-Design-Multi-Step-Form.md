# Design Multi Step Form

## 1. Overview

Collect complex data across steps with validation, draft saving and review. In an interview, clarify the scope first and explain the data flow before discussing individual libraries.

## 2. Requirements

**Functional:** Navigate steps, validate inputs, conditional fields, save draft, review and submit; show live estimates if relevant.

**Non-functional:** No lost data, accessible errors, responsive feedback, safe submission.

## 3. Architecture and component hierarchy

WizardPage → Stepper / StepContent / Navigation / Review; form provider and validation schemas.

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

Use React Hook Form or Formik for values; step index in local or URL state; query cache for reference data; server draft with version for long workflows.

## 5. API design

GET /drafts/:id; PATCH /drafts/:id with version; POST /estimates; POST /submissions with idempotency key.

These are proposed API contracts, not existing service endpoints. Return structured errors and validate permissions on the server.

## 6. Implementation example

```ts
async function nextStep() {
  const valid = await trigger(fieldsForStep[currentStep]);
  if (valid) setCurrentStep(s => Math.min(s + 1, steps.length - 1));
}
```

This snippet illustrates one core operation; surrounding imports, state, types and error handling depend on the application.

## 7. Performance and scalability

Validate current step on Next and full schema on submit. Debounce estimate requests, cancel obsolete requests and key results by relevant input. Autosave drafts with version checks; avoid persisting sensitive fields locally.

## 8. Edge cases and reliability

Conditional fields must be cleared or excluded when irrelevant. Handle refresh, back navigation, expired drafts, server field errors and duplicate submissions. Focus first invalid field and announce step changes.

## 9. Design trade-offs

One form provider simplifies cross-step validation; separate forms isolate steps but require shared draft state. Server drafts support cross-device recovery but need conflict handling.

## 10. Common follow-up questions

**How to preserve values across steps?**

Keep form provider mounted and configure unregister behavior deliberately.

**How to avoid stale revenue estimates?**

Cancel outdated requests and accept only results matching current inputs.

## 11. Quick revision

Collect complex data across steps with validation, draft saving and review. Use React Hook Form or Formik for values; step index in local or URL state; query cache for reference data; server draft with version for long workflows. One form provider simplifies cross-step validation; separate forms isolate steps but require shared draft state. Server drafts support cross-device recovery but need conflict handling.
