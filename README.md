# Agent Skills

Skills for building full-stack TypeScript projects with React, alongside an AI coding agent. Code is not cheap. Bad code is the most expensive it has ever been. These skills help you keep the codebase good so the AI stays productive.

Inspired by [It Ain't Broke: Why Software Fundamentals Matter More Than Ever — Matt Pocock](https://www.youtube.com/watch?v=v4F1gFy-hqg)

## Workflow

1. **Get aligned.** `grill-me` interviews you relentlessly until you and the AI share the same mental model of what you are building.
2. **Nail down the words.** `ubiquitous-language` scans your codebase and builds a shared glossary of terms so you and the AI speak the same language.
3. **Write a PRD.** `to-prd` turns the conversation into a structured Product Requirements Document and files it as a GitHub issue.
4. **Break it into issues.** `to-issues` decomposes the PRD into independently grabbable GitHub issues, ordered by dependency.
5. **Implement with TDD.** `tdd` forces the AI to take small steps: write a failing test, make it pass, refactor.
6. **Deepen shallow modules.** `improve-codebase-architecture` finds related code and wraps it in deep modules with simple interfaces.
7. **Design the interface, delegate the implementation.** `design-an-interface` explores multiple interface designs in parallel so you can pick the best one.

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

There is a movement right now called specs-to-code. The idea is that you write a specification about how an application is supposed to work, then you use AI to turn it into code. If something breaks, you go back to the spec, tweak it, and run the compiler again. You never really look at the code. The code manages itself.

If you have tried this, you already know what happens. The first run produces okay code. The second run produces worse code. By the fifth or sixth run, you are staring at garbage. Every iteration makes it worse. The idea that we can just ignore the code and let it manage itself is vibing coding by another name.

This is software entropy, a concept from *The Pragmatic Programmer*. Every time you make a change to a codebase and only think about that change, not the design of the whole system, the codebase gets a little worse. It tends towards disaster, towards collapse. The AI accelerates this because it moves fast and changes a lot at once.

The driving assumption behind specs-to-code is that **code is cheap**. You have probably heard that phrase. But code is not cheap. In fact, bad code is the most expensive it has ever been, because if you have a codebase that is hard to change, you cannot take advantage of anything AI can offer. AI in a good codebase does really, really well. Good codebases matter more than ever, which means software fundamentals matter more than ever.

So what does a good codebase look like? John Ousterhout in *A Philosophy of Software Design* defines complexity as anything related to the structure of a software system that makes it hard to understand and modify. A bad codebase is one you cannot change without causing bugs. A good codebase is easy to change.

Each of these skills addresses a specific failure mode you hit when working with AI, and each one traces back to an old idea from software fundamentals.

**Failure mode: the AI did not do what I wanted.** You had a good idea in your head, and the AI just did something different. As *The Pragmatic Programmer* says, no one knows exactly what they want. There is a communication barrier between you and the AI. Frederick P. Brooks calls this the design concept: when two people design something together, there is an ephemeral idea of the thing floating between them. It is not an asset. You cannot put it in a markdown file. It is the invisible shared theory of what you are building. You and the AI do not share a design concept. That is what `grill-me` fixes. It interviews you relentlessly, walking down each branch of the decision tree, resolving dependencies between decisions one by one, until you reach shared understanding. The conversation that comes out of that becomes the foundation for a PRD or issues.

**Failure mode: the AI is way too verbose.** You and the AI are talking across purposes, using too many words to communicate what should be simple. This is the same problem you hit working with domain experts. If a domain expert wants you to build something about microchips and you have no idea what microchips are, you need to establish a shared language. Domain-Driven Design calls this a ubiquitous language: conversations among developers, expressions in the code, and conversations with domain experts all derive from the same domain model. `ubiquitous-language` scans your codebase, finds the terminology, flags ambiguities, and saves a glossary. Having precise terms makes the AI think less verbosely and implement more accurately. You keep this file open the whole time you work.

**Failure mode: it built the right thing but it does not work.** The obvious fix is feedback loops: static types, automated tests, and giving the AI browser access. But even with feedback loops, the AI does not use them well. It does way too much at once, produces huge amounts of code, and then thinks "maybe I should type check that." *The Pragmatic Programmer* calls this outrunning your headlights. The rate of feedback is your speed limit. You should be testing as you go, taking small deliberate steps. The AI by default is terrible at this. `tdd` fixes it by forcing the red-green-refactor loop: write a failing test first, make it pass, then refactor.

**Failure mode: the AI does not understand your code.** The AI attempts to explore the codebase but gets lost because it is poorly laid out, filled with shallow modules. It does not reach the right module in time, or does not understand all the dependencies. Shallow modules are tiny blobs with not much functionality and complex interfaces. Deep modules are the opposite: lots of functionality hidden behind a simple interface. You can look inside if you want, but you do not need to. `improve-codebase-architecture` finds related code and wraps it in deep modules. The boundaries become so simple that you test at the interface, verify there, and you are done. This is a codebase that rewards TDD.

**Failure mode: your brain cannot keep up.** You are shipping more code than ever but you are exhausted, because a shallow codebase forces you to keep everything in your head. Deep modules change that. You can treat them as gray boxes: design the interface carefully, but do not worry too much about the implementation inside. The AI handles that. You just test from the outside and verify. This has saved people's brains. `design-an-interface` helps by exploring multiple radically different interface designs in parallel, based on Ousterhout's "Design It Twice" principle, so you pick the best boundary and then let the AI fill in the inside.

But this means you need to be aware of your modules all the time. They need to be part of your ubiquitous language. You need to think about them in your planning. When writing a PRD, be specific about the module changes and the interfaces inside those modules and how they are being modified. Think about them all the time. As Kent Beck says, invest in the design of the system every day. That is the core. Specs-to-code is divesting from the design. This is investing in it.

Think of the AI as a really great on-the-ground programmer, a kind of tactical programmer, a sergeant on the ground making code changes. You need someone above that. You need someone thinking on the strategic level. That is you. And that requires software fundamental skills that we have been using for twenty years, for longer. Code is not cheap. That is the message. Code is important.
