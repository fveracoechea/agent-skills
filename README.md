# Agent Skills

A collection of skills for AI-assisted full-stack TypeScript development with React. Based on the principle that **code is not cheap** — good codebases make AI productive, bad codebases make it worse.

These skills address the core failure modes of AI-assisted development by enforcing software fundamentals: shared understanding, shared language, feedback loops, deep modules, and strategic design.

## Workflow

The skills form a lifecycle. Use them in this order:

### 1. Align on the Design Concept → `grill-me`

Before writing any code, reach a shared understanding with the AI. The `grill-me` skill interviews you relentlessly — walking down each branch of the decision tree, resolving dependencies one question at a time — until you and the AI share the same mental model of what you're building.

> "No one knows exactly what they want." — *The Pragmatic Programmer*

The conversation that comes out of grilling becomes the foundation for everything that follows.

### 2. Build a Shared Language → `ubiquitous-language`

Extract a DDD-style ubiquitous language glossary from your codebase and conversations. Scans your codebase for terminology, flags ambiguities, proposes canonical terms, and saves them to `UBIQUITOUS_LANGUAGE.md`.

This isn't just documentation — it's a shared vocabulary between you, the AI, and domain experts. The AI thinks less verbosely and implements more accurately when terms are nailed down.

### 3. Turn Understanding into a Plan → `to-prd`

Synthesize the grilled conversation and ubiquitous language into a Product Requirements Document. The `to-prd` skill identifies deep modules for testability and produces a structured PRD with problem statement, solution, user stories, and implementation decisions — filed as a GitHub issue.

### 4. Break the Plan into Work → `to-issues`

Decompose the PRD into independently-grabbable GitHub issues using tracer-bullet vertical slices. Each slice is a thin end-to-end path through all integration layers. Issues are classified as **HITL** (requires human interaction) or **AFK** (autonomous) and created in dependency order.

### 5. Implement with TDD → `tdd`

Build each issue using test-driven development. The `tdd` skill enforces the red-green-refactor loop: write a failing test first, make it pass with minimal code, then refactor. This forces the AI to take small, deliberate steps — preventing it from outrunning its headlights.

> "The rate of feedback is your speed limit." — *The Pragmatic Programmer*

### 6. Deepen Shallow Modules → `improve-codebase-architecture`

When the codebase starts to accumulate shallow modules (lots of tiny blobs with complex interfaces), use `improve-codebase-architecture` to find related code, wrap it in deep modules with simple interfaces, and file a refactor RFC. Deep modules hide complexity behind clean boundaries — making the codebase AI-navigable and testable.

### 7. Design Interfaces Deliberately → `design-an-interface`

For each deep module, use `design-an-interface` to explore radically different interface designs in parallel (based on Ousterhout's "Design It Twice"). Each design optimizes for a different constraint, then they're compared and synthesized into the best interface.

> Design the interface. Delegate the implementation.

---

## Planning & Refactoring

| Skill | Purpose |
|---|---|
| `grill-me` | Interview you until shared understanding is reached |
| `ubiquitous-language` | Extract a shared domain glossary |
| `to-prd` | Turn conversation context into a PRD |
| `to-issues` | Break a PRD into grabbable GitHub issues |
| `request-refactor-plan` | Plan a refactor with tiny incremental commits |
| `triage-issue` | Investigate a bug and file an issue with a TDD fix plan |

## Architecture & Design

| Skill | Purpose |
|---|---|
| `improve-codebase-architecture` | Deepen shallow modules for testability |
| `design-an-interface` | Explore multiple interface designs ("design it twice") |
| `vercel-composition-patterns` | React composition patterns that scale |
| `tdd` | Red-green-refactor loop for deliberate implementation |

## React & Frontend

| Skill | Purpose |
|---|---|
| `react-router-framework-mode` | Full-stack React apps with React Router framework mode |
| `vercel-react-best-practices` | React/Next.js performance optimization (70 rules) |
| `frontend-design` | Production-grade UI with high design quality |
| `playwriter` | Browser automation via your existing Chrome |

## Infrastructure

| Skill | Purpose |
|---|---|
| `better-auth-best-practices` | Configure Better Auth (server, client, sessions, plugins) |
| `better-auth-security` | Harden Better Auth (rate limiting, CSRF, encryption, audit logs) |
| `turborepo` | Monorepo build system guidance (pipelines, caching, CI) |

## Meta

| Skill | Purpose |
|---|---|
| `write-a-skill` | Create new agent skills with proper structure |
| `edit-article` | Edit and improve article drafts |

## Philosophy

These skills are built on one idea: **software fundamentals matter more than ever**. The "specs-to-code" movement — write a spec, compile it with AI, fix the spec when it breaks — produces worse code each iteration. That's software entropy.

The alternative is to invest in the design of the system every day:

1. **Reach shared understanding** before building (grill-me)
2. **Speak the same language** as the AI (ubiquitous-language)
3. **Use feedback loops** — types, tests, browser (tdd, playwriter)
4. **Build deep modules** with simple interfaces (improve-codebase-architecture, design-an-interface)
5. **Think strategically** — you're the architect, the AI is the sergeant on the ground

> Code is not cheap. Bad code is the most expensive it's ever been. A codebase that's hard to change prevents you from taking all the bounty AI can offer. Good codebases make AI productive. That's why fundamentals matter.
