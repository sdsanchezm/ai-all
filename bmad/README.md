# BMad Method

**Breakthrough Method for Agile AI-Driven Development** — turn an idea or change request into working software without giving up the thinking.

Official docs: [docs.bmad-method.org](https://docs.bmad-method.org/) · Repo: [bmad-code-org/BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD)

---

## What is BMad?

BMad is an open, customizable **AI development workflow** that plugs into coding tools that support skills (Cursor, Claude Code, Codex, Copilot CLI, Antigravity, and others).

It adds:

- **Skills** — named commands you invoke in chat (e.g. `/bmad`, `bmad-build`, `bmad-prd`)
- **Agents** — specialist personas (PM, architect, developer, UX, …) that guide decisions
- **Tickets** — a folder tree of initiatives → epics → stories that *preserves* what you decided so every new chat builds from the same spec

You stay in control. AI facilitates; you make the calls. Small changes go straight to build. Larger work scales into PRDs, UX, architecture, and story tickets when needed.

---

## What is it for?

| Use it when you want to… | Skip heavy BMad when… |
|--------------------------|------------------------|
| Turn a vague idea into a clear product plan | Fixing a typo or renaming a label |
| Keep requirements explicit across many AI sessions | One obvious, low-risk one-liner edit |
| Ship features as verifiable stories with acceptance criteria | You only need a quick throwaway experiment (unless you later productize it) |
| Coordinate analysis → PRD → architecture → build → review | — |
| Onboard AI agents to an existing codebase with written decisions | — |

**Scale of planning (guidance, not hard rules):**

| Track | Best for | Typical artifacts |
|-------|----------|-------------------|
| **Quick / small change** | Bug fixes, clear scope (~1–15 stories) | Tech-spec or straight to `bmad-build` |
| **BMad Method** | Products, platforms, complex features | PRD + architecture (+ UX as needed) |
| **Enterprise / high stakes** | Compliance, multi-tenant, regulated | PRD + architecture + security / DevOps depth |

---

## How it works (the four activities)

These are kinds of help, not a mandatory checklist. Start where your inputs are.

| Activity | Question | Ends with | Examples |
|----------|----------|-----------|----------|
| **Clarify** | Why build it? Worth it? | Clear intent, scope, non-goals | Mary (`bmad-agent-analyst`), brainstorming, forge-idea |
| **Plan** | What, how, in what order? | Requirements + stories ready to build | John (PM), Sofia (PO), Sally (UX), Winston (architect) |
| **Build & verify** | Does it work as intended? | Reviewed, tested, committed code | Amelia (dev), `bmad-build`, code review, walkthrough |
| **Learn & adjust** | What should change? | Epic closed or replanned | Retrospective → Sofia validates / closes |

**The ticket is the spec.** Skills read the active initiative/epic/story first so later sessions do not re-invent decisions from chat history.

---

## Prerequisites

- An AI coding tool that supports **skills** (Cursor, Claude Code, Codex, Copilot CLI, …)
- **Node.js 22+**, npm, and **Git**
- **[uv](https://docs.astral.sh/uv/)** — recommended for setup and BMad’s Python helper scripts

---

## Setup (install + initialize)

### 1. Install skills into your project

From the **project root** (or shared workspace root for multi-repo):

```bash
# Interactive — pick modules and coding tools
npx bmad-method

# Headless example
npx bmad-method install -m method -t cursor -y
```

`method` pulls software-delivery agents and workflows. Every install also needs **Core Tools** (includes the `bmad` agent). The installer resolves that for you.

**Or via Skills CLI:**

```bash
npx skills add bmad-code-org/BMAD-METHOD/skills/core-tools --skill '*'
npx skills add bmad-code-org/BMAD-METHOD/skills/method --skill '*'
```

**Or via native plugin marketplaces** (Claude Code, Codex, Copilot CLI, Cursor, Antigravity) — see [Install BMad](https://docs.bmad-method.org/start/install-bmad/). Always install `bmad-core-tools` first, then `bmad-method` (and optional modules).

### 2. Run setup inside your AI tool

Open the project in your coding tool and run:

```text
/bmad setup
```

(or `bmad setup` / “Hey BMad, run setup” — whatever syntax your tool uses)

Setup writes runtime config and helpers under `_bmad/`. Confirm module defaults when prompted.

### 3. Verify

```text
/bmad status
```

Optional but useful:

```text
bmad-project-context
```

Optimizes / creates `AGENTS.md` so agents follow this repo’s conventions.

### What gets created

| Path | Role |
|------|------|
| `_bmad/` | Runtime config, scripts, customizations (`_bmad/custom/` survives updates) |
| `_bmad-output/` | Planning docs and the **ticket tree** (initiatives, epics, stories) |
| Skills in your tool’s skills folder | Invokable agents/workflows (`bmad-*`) |

For **polyrepos**, point a shared output folder (e.g. `../_bmad-output`) so every repo can reach the same tickets — setup can recommend this.

---

## How to use it day to day

### Always start with the BMad Agent

```text
/bmad what should I work on next?
```

```text
Hey BMad, I have a SaaS idea with Stripe billing — where should I start?
```

`bmad` reads **what you installed** and **your project files**, then recommends the smallest next step. Prefer asking it over memorizing skill names.

### Fresh chat per workflow

Start a **new chat** for each major skill/workflow (PRD, architecture, build, …) so context does not drown the agent.

### Common commands

| Goal | Invoke |
|------|--------|
| Setup / help / next step | `/bmad` or `/bmad setup` / `/bmad status` |
| Product requirements | `bmad-prd` (create / update / validate) |
| Architecture | `bmad-agent-architect` → `bmad-create-architecture` |
| Build a change | `bmad-build` (interactive) or `bmad-build-auto` |
| Code review | `bmad-code-review` |
| Project conventions | `bmad-project-context` |
| Challenge a draft | `bmad-advanced-elicitation` |
| Multi-agent discussion | `bmad-party-mode` |

### Specialist agents (Method module)

| Role | Agent skill |
|------|-------------|
| Business analyst | `bmad-agent-analyst` (Mary) |
| Product manager | `bmad-agent-pm` (John) |
| Product owner | `bmad-agent-po` (Sofia) |
| UX designer | `bmad-agent-ux-designer` (Sally) |
| Architect | `bmad-agent-architect` (Winston) |
| Developer | `bmad-agent-dev` (Amelia) |

Talk in plain language; agents suggest the right deeper skills as you go.

### Pick a route by what you have

| You have | Do this |
|----------|---------|
| Tiny, obvious edit | Ask the IDE agent directly — no BMad required |
| One clear change | `/bmad` → usually `bmad-build` |
| Multi-part feature, no plan | Sofia / planning skills → initiative + epics + stories |
| Rough idea / unsure it’s worth it | Clarify first (Mary, brainstorming, forge-idea) |
| Existing code, no written decisions | Change-an-existing-codebase style path via `/bmad` |
| Finished epic | Retrospective → Sofia validates and closes |

---

## Example: Method track (product feature)

1. `/bmad setup` (once per project) → `/bmad status`
2. New chat → `bmad-prd` → produce `prd.md` under `_bmad-output/`
3. New chat → architect / `bmad-create-architecture`
4. New chat → Sofia slices initiative → epics → stories in the ticket tree
5. New chat per story → `bmad-build` (clean Git tree; branch matching the epic when doing parallel epics)
6. Review → mark stories done → retrospective → close epic

For a **small** change, skip to step 5 after asking `/bmad`.

---

## Optional modules

| Module | Adds |
|--------|------|
| **Toolsmith** | Build/evaluate/package your own BMad skills and modules |
| **Founder** | Startup discovery, modeling, fundraising |
| **Creative** | Voice-grounded writing, talks, decks |
| **Test Architect (TEA)** | Risk-based test strategy, automation, release gates |
| **BMad Loop** | CLI/TUI for unattended epic builds (separate `uv` install) |
| **Game Dev Studio** | Game-aware planning (engine-specific docs) |

Install extras with `npx skills add …` or your tool’s plugin marketplace, then run `/bmad setup` again.

---

## Updates

```bash
npx bmad-method update
# then in chat:
/bmad setup
```

Or ask `/bmad setup` and let it update skills when newer versions exist. Back up `_bmad/` and `_bmad-output/` (or keep them in Git) before major upgrades.

---

## Tips

- **You approve “done”** — builds stop at `built`; a person (or an explicitly directed script) marks stories complete.
- **Security scanners** may flag Med/High risk on some skills (they run project scripts and read tickets/PRs by design). Only add customizations you trust under `_bmad/custom/`.
- **Parallel epics** — use separate branches or Git worktrees; builds expect a clean tree.
- **Combine with other skills** — `bmad` can coach BMad + your existing Cursor/Gemini/Copilot skills as one workflow.

---

## Key terms (quick glossary)

| Term | Meaning |
|------|---------|
| **Skill** | Named command in your AI tool |
| **Agent** | Specialist persona that guides a role |
| **Initiative** | Top-level outcome (product / major feature set) |
| **Epic** | One cohesive, shippable capability |
| **Story** | One verifiable user-facing slice |
| **Ticket tree** | Folders under `_bmad-output/` holding those specs |
| **PRD** | Written agreement on what / who / out of scope |

---

## Further reading

- [Build Software with BMad](https://docs.bmad-method.org/)
- [How BMad Works](https://docs.bmad-method.org/start/how-bmad-works/)
- [Install BMad](https://docs.bmad-method.org/start/install-bmad/)
- [The BMad Agent](https://docs.bmad-method.org/start/the-bmad-agent/)
- [Why BMad Works This Way](https://docs.bmad-method.org/start/why-bmad-works-this-way/)

When in doubt: install → `/bmad setup` → ask `/bmad` what to do next.
