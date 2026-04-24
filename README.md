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

## Install

These skills work with [OpenCode](https://opencode.ai) and any agent that discovers skills from `.agents/skills/*/SKILL.md`.

### Quick install (all skills)

Clone this repo and copy the skill folders into your project:

```bash
git clone https://github.com/fveracoechea/agent-skills.git
cp -r agent-skills/*/ /path/to/your-project/.agents/skills/
```

### Pick individual skills

Use [skills.sh](https://skills.sh/) to install just the skills you need:

```bash
npx skills add mattpocock/skills              # grill-me, tdd, ubiquitous-language, to-prd, to-issues, triage-issue, request-refactor-plan, design-an-interface, improve-codebase-architecture, edit-article, write-a-skill
npx skills add vercel-labs/agent-skills        # vercel-react-best-practices, vercel-composition-patterns
npx skills add better-auth/skills             # better-auth-best-practices
npx skills add better-auth/security           # better-auth-security
npx skills add remix-run/agent-skills         # react-router-framework-mode
npx skills add vercel/turborepo               # turborepo
npx skills add anthropics/skills              # frontend-design
npx skills add vercel-labs/agent-browser       # agent-browser
```

### How discovery works

OpenCode searches these locations for skills, in order:

- `.opencode/skills/<name>/SKILL.md`
- `.agents/skills/<name>/SKILL.md`
- `.claude/skills/<name>/SKILL.md`

It walks up from your current directory to the git root, loading any matching `SKILL.md` files it finds. Global skills are also loaded from `~/.agents/skills/` and `~/.claude/skills/`.

The agent sees a list of available skills with names and descriptions. When you invoke a skill (or the agent decides to use one), it loads the full `SKILL.md` content into context.

For full documentation on skills, see the [OpenCode Agent Skills docs](https://opencode.ai/docs/skills/).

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
| `agent-browser` | Browser automation for AI agents (for JS-heavy sites) |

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

The specs-to-code movement says you can write a spec, have AI turn it into code, and when something breaks just tweak the spec and compile again. If you have tried this, you know what happens: okay code the first run, worse code the second, garbage by the fifth. That is software entropy (*The Pragmatic Programmer*). Every change made without thinking about the whole design makes the codebase a little worse, and the AI accelerates that.

The assumption behind specs-to-code is that **code is cheap**. It is not. Bad code is the most expensive it has ever been, because a codebase that is hard to change locks you out of everything AI can offer. AI in a good codebase does really, really well. Good codebases matter more than ever, which means software fundamentals matter more than ever.

John Ousterhout (*A Philosophy of Software Design*) defines complexity as anything that makes a system hard to understand and modify. A bad codebase is one you cannot change without causing bugs. A good codebase is easy to change. Each skill below addresses a specific failure mode and traces back to an old idea.

**The AI did not do what I wanted.** You and the AI do not share a design concept (Frederick P. Brooks). There is an invisible theory of the thing you are building, and it is not the same in both heads. `grill-me` fixes this by interviewing you relentlessly, resolving each branch of the decision tree one question at a time, until you reach shared understanding.

**The AI is way too verbose.** This is the same language gap you hit working with domain experts. Domain-Driven Design calls the fix a ubiquitous language: everyone uses the same terms derived from the same domain model. `ubiquitous-language` scans your codebase, flags ambiguities, and saves a glossary. Precise terms make the AI think less verbosely and implement more accurately.

**It built the right thing but it does not work.** Feedback loops (types, tests, browser) are the obvious fix, but the AI does not use them well. It does too much at once. *The Pragmatic Programmer* calls this outrunning your headlights: the rate of feedback is your speed limit. `tdd` forces the red-green-refactor loop so the AI takes small, deliberate steps.

**The AI does not understand your code.** Shallow modules (tiny blobs, complex interfaces) make the codebase impossible to navigate. Deep modules hide lots of functionality behind a simple interface. `improve-codebase-architecture` finds related code and wraps it in deep modules. The boundaries become so simple you test at the interface and verify there.

**Your brain cannot keep up.** Deep modules let you treat each one as a gray box: design the interface carefully, let the AI handle the inside, verify from the outside with tests. `design-an-interface` helps by exploring multiple interface designs in parallel (Ousterhout's "Design It Twice") so you pick the best boundary.

This means your modules need to be part of your ubiquitous language and your planning. When you write a PRD, be specific about which modules change and how their interfaces are modified. As Kent Beck says, invest in the design of the system every day. Specs-to-code is divesting from the design. This is investing in it.

Think of the AI as a brilliant sergeant on the ground. Fast, capable, great at executing orders. But it needs someone thinking at the strategic level. That is you. And that requires software fundamentals we have been using for decades. Code is not cheap. Code is important.
