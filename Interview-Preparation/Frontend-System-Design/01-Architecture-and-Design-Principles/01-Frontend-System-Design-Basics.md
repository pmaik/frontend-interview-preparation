# Frontend System Design Basics

## Overview
Frontend system design is the process of deciding how a user-facing application is organized, how data flows, and how it meets requirements such as speed, accessibility, reliability and maintainability. It is not just drawing components or choosing React. A good design explains why each decision fits the problem.

## 1. Start with requirements
For an analytics dashboard, clarify who uses it, how many rows it displays, whether data is live, which filters are needed and whether users have different permissions. Functional requirements describe what users can do; non-functional requirements describe how well the system must work.

## 2. High-level architecture
```mermaid
flowchart TD
  U[User] --> P[Page and layout]
  P --> F[Feature components]
  F --> H[Hooks and state]
  H --> A[API client and cache]
  A --> B[Backend API]
  B --> D[Database]
```
The frontend owns presentation, interaction and client-side coordination. The backend owns trusted authorization, business invariants and persistent data.

## 3. Design workflow
1. Clarify scope and constraints.
2. Identify pages, components and user flows.
3. Define data models and API contracts.
4. Decide where state lives and how it is cached.
5. Discuss loading, empty, error and permission states.
6. Address performance, accessibility, security and testing.
7. Explain trade-offs and how the design evolves.

## 4. Example: dashboard API contract
```ts
type ReportQuery = { from: string; to: string; cursor?: string };
type ReportPage = {
  rows: { id: string; revenue: number }[];
  nextCursor: string | null;
};
```
Keep filters in the URL when users need shareable reports. Keep transient dropdown state local. Use a server-state cache for report results. Request only the necessary rows, and virtualize visible rows if rendering becomes expensive. These choices solve different problems.

## 5. Trade-offs
| Decision | Benefit | Cost |
|---|---|---|
| Client rendering | Rich interaction | Initial JS cost |
| Server rendering | Early HTML | Server work and hydration |
| Shared cache | Fewer repeated requests | Invalidation complexity |
| Modular monolith | Simple deployment | Requires module discipline |

## Common follow-up questions
**How do you start a system design interview?** Clarify requirements before selecting libraries. State assumptions and describe a minimal design first.

**How do you make a design scalable?** Separate features, define stable interfaces, measure bottlenecks and optimize data transfer and rendering independently.

**Should every application use microfrontends?** No. Independent team ownership and deployment must justify the operational cost.

## Remember
A design is successful when it meets requirements with manageable complexity. Do not invent traffic numbers or promise performance without measurement.
