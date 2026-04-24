# Agent Skills

Skills for building full-stack TypeScript projects with React, alongside an AI coding agent.

The big idea here is that **code is not cheap**. There is a movement right now that says you can write a spec, hand it to an AI, and get working code back. When something breaks, you go back to the spec, tweak it, and compile again. The code is supposed to take care of itself.

If you have tried this, you already know what happens. The first run gives you okay code. The second run gives you worse code. By the fifth or sixth run, you are looking at garbage. That is software entropy. Every change you make without thinking about the design of the whole system makes the codebase a little worse, and the AI accelerates that process because it moves fast and changes a lot at once.

Bad code is the most expensive it has ever been, because a codebase that is hard to change locks you out of everything AI can do for you. Good codebases, on the other hand, make AI incredibly productive. So software fundamentals matter more now, not less.

These skills are built on that premise. They address the specific failure modes you hit when working with AI: misaligned intent, verbose miscommunication, no feedback loops, shallow modules that the AI cannot navigate, and the cognitive overload of trying to review everything the AI produces.

## Workflow

The skills form a lifecycle. You do not need all of them every time, but they are ordered for a reason.

### 1. Reach shared understanding with `grill-me`

Before you write a single line of code, you and the AI need to agree on what you are building. The `grill-me` skill interviews you relentlessly, walking down each branch of the decision tree and resolving dependencies one question at a time, until you share the same mental model. It can ask 40, 60, even 100 questions before it is satisfied.

> "No one knows exactly what they want." - *The Pragmatic Programmer*

What comes out of this grilling session is the design concept, the shared invisible theory of the thing you are building. That becomes the foundation for everything that follows.

### 2. Build a shared language with `ubiquitous-language`

Once you know what you are building, you need to agree on the words. The `ubiquitous-language` skill scans your codebase for terminology, flags ambiguities, proposes canonical terms, and saves a glossary to `UBIQUITOUS_LANGUAGE.md`.

This is not just documentation. It is a shared vocabulary between you, the AI, and any domain experts. When you read the AI's thinking traces, you notice that having precise terms makes the AI think less verbosely and implement more accurately. You keep this file open the whole time you are working.

### 3. Write a PRD with `to-prd`

Take the grilled conversation and the ubiquitous language and turn them into a Product Requirements Document. The `to-prd` skill synthesizes what you have discussed, identifies the deep modules you will need for testability, and produces a structured PRD with a problem statement, solution, user stories, and implementation decisions. It gets filed as a GitHub issue.

### 4. Break it into issues with `to-issues`

Decompose the PRD into independently grabbable GitHub issues using tracer-bullet vertical slices. Each slice is a thin end-to-end path through all the integration layers. Issues are classified as either **HITL** (needs a human in the loop) or **AFK** (the agent can do it autonomously), and they are created in dependency order so your AFK agent can pick them up one by one.

### 5. Implement with TDD using `tdd`

For each issue, use test-driven development. The `tdd` skill enforces the red-green-refactor loop: write a failing test, make it pass with the smallest change possible, then refactor. This is critical because the AI's default behavior is to write huge chunks of code and then maybe check if it works. TDD forces small, deliberate steps.

> "The rate of feedback is your speed limit." - *The Pragmatic Programmer*

If you outrun your headlights by doing too much at once, you get bugs you cannot trace back. TDD prevents that.

### 6. Deepen shallow modules with `improve-codebase-architecture`

Over time, the AI will naturally create lots of small shallow modules. They look like a tangled web of tiny blobs that the AI struggles to navigate, and that makes tests flaky and changes risky. The `improve-codebase-architecture` skill finds related code and wraps it in deep modules with simple interfaces. Deep modules hide complexity behind clean boundaries. You test at the interface, verify there, and you are done. This makes the codebase both AI-navigable and testable.

### 7. Design interfaces deliberately with `design-an-interface`

For each deep module, use `design-an-interface` to explore radically different interface designs in parallel, based on Ousterhout's "Design It Twice" principle. Each sub-agent optimizes for a different constraint: minimize methods, maximize flexibility, optimize the common case. Then you compare and synthesize the best one.

The payoff here is that you can design the interface carefully and then delegate the implementation to the AI. You do not need to review every line inside the module. You just test from the outside and verify. That saves your brain.

---

## Planning and Refactoring

| Skill | What it does |
|---|---|
| `grill-me` | Interviews you until you and the AI share a design concept |
| `ubiquitous-language` | Extracts a shared domain glossary into `UBIQUITOUS_LANGUAGE.md` |
| `to-prd` | Turns conversation context into a PRD and files it as a GitHub issue |
| `to-issues` | Breaks a PRD into grabbable GitHub issues in dependency order |
| `request-refactor-plan` | Plans a refactor as a series of tiny incremental commits |
| `triage-issue` | Investigates a bug, finds the root cause, and files a TDD fix plan |

## Architecture and Design

| Skill | What it does |
|---|---|
| `improve-codebase-architecture` | Deepens shallow modules so the codebase is testable and AI-navigable |
| `design-an-interface` | Explores multiple interface designs in parallel ("design it twice") |
| `vercel-composition-patterns` | React composition patterns that scale (compound components, context providers) |
| `tdd` | Red-green-refactor loop for deliberate, small-step implementation |

## React and Frontend

| Skill | What it does |
|---|---|
| `react-router-framework-mode` | Full-stack React apps with React Router framework mode (loaders, actions, forms) |
| `vercel-react-best-practices` | React/Next.js performance optimization (70 rules, 8 categories) |
| `frontend-design` | Production-grade UI design that avoids generic AI aesthetics |
| `playwriter` | Browser automation via your existing Chrome (for JS-heavy sites) |

## Infrastructure

| Skill | What it does |
|---|---|
| `better-auth-best-practices` | Configure Better Auth (server, client, sessions, plugins) |
| `better-auth-security` | Harden Better Auth (rate limiting, CSRF, encryption, audit logs) |
| `turborepo` | Monorepo build system guidance (pipelines, caching, CI, package boundaries) |

## Meta

| Skill | What it does |
|---|---|
| `write-a-skill` | Create new agent skills with proper structure and progressive disclosure |
| `edit-article` | Edit and improve article drafts |

## Philosophy

The thinking behind these skills comes from a simple observation: the specs-to-code movement does not work. The idea that you can write a spec, compile it with AI, and then go back to the spec when things break assumes that code is cheap and that the AI can manage the codebase on its own. But code is not cheap. Bad code is the most expensive thing in your project, and AI will make it worse faster than you ever could on your own.

This is software entropy, as described in *The Pragmatic Programmer*. Every change you make without thinking about the design of the whole system makes the codebase a little harder to modify. Over time, small changes cause bugs you did not expect. The system becomes brittle. The AI, left to its own devices, accelerates this process because it makes lots of changes quickly and does not naturally step back to consider the bigger picture.

John Ousterhout defines complexity as anything related to the structure of a software system that makes it hard to understand and modify. A bad codebase is one you cannot change without causing bugs. A good codebase is easy to change. That distinction matters more now than ever, because a good codebase lets the AI do really impressive work, while a bad one turns every AI session into a mess.

The way out is to invest in the design of the system every day. Not by divesting from it and hoping the AI figures it out, but by actively shaping it:

1. **Reach shared understanding before building.** You and the AI do not start with the same idea of what you are making. Grill each other until you do.
2. **Speak the same language.** Nail down your terms. When you and the AI use the same words to mean the same things, everything gets sharper: the planning, the implementation, the reviews.
3. **Use real feedback loops.** Static types, automated tests, and browser access give the AI actual signal instead of letting it guess. TDD forces small steps. The rate of feedback is your speed limit.
4. **Build deep modules.** Few large modules with simple interfaces, not lots of tiny ones with complex surfaces. Deep modules hide complexity behind boundaries you can test from the outside. Shallow modules force the AI to navigate a tangled web of dependencies it cannot see the end of.
5. **Design the interface, delegate the implementation.** You think strategically about what each module should do and what its boundary looks like. The AI handles the tactical work inside. You verify from the outside with tests.

Think of the AI as a brilliant sergeant on the ground. It is fast, it is capable, and it can execute orders better than anything you have ever worked with. But it needs someone thinking at the strategic level. That is you. And that requires exactly the software fundamentals we have been practicing for decades: shared understanding, shared language, feedback loops, deep modules, and deliberate design.
