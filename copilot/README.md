# GitHub Copilot — agents

Shared custom agents for GitHub Copilot (IDE, cloud agent, and Copilot CLI).

```text
copilot/
└── agents/
    ├── senior-full-stack-developer.agent.md
    ├── senior-front-end-developer.agent.md
    └── senior-back-end-developer.agent.md
```

| Agent | Use when |
|-------|----------|
| `senior-full-stack-developer` | End-to-end features spanning UI + API |
| `senior-front-end-developer` | UI, components, a11y, client performance |
| `senior-back-end-developer` | APIs, services, auth, data layer |

---

## Where to paste for active use

Paste (or copy) files from this repo into the discovery paths below. Until they sit in one of these folders **and** (for repo agents) are on the default branch, Copilot will **not** load them.

### Paste destinations

| Scope | Paste destination |
|-------|-------------------|
| **This repository** | `<your-repo>/.github/agents/` |
| **Personal (all repos on this machine)** | `~/.copilot/agents/` (Windows: `%USERPROFILE%\.copilot\agents\`) |
| **Organization-wide** | `agents/` at the root of the org’s `.github` or `.github-private` repository (not under `.github/agents/`) |
| **Enterprise-wide** | `agents/` in the designated enterprise `.github-private` repository |

### Exact targets after paste (repository)

```text
.github/agents/senior-full-stack-developer.agent.md
.github/agents/senior-front-end-developer.agent.md
.github/agents/senior-back-end-developer.agent.md
```

### Source → destination

| From `ai-all` | Paste into project as |
|---------------|------------------------|
| `copilot/agents/senior-full-stack-developer.agent.md` | `.github/agents/senior-full-stack-developer.agent.md` |
| `copilot/agents/senior-front-end-developer.agent.md` | `.github/agents/senior-front-end-developer.agent.md` |
| `copilot/agents/senior-back-end-developer.agent.md` | `.github/agents/senior-back-end-developer.agent.md` |

### Copy commands

```bash
mkdir -p .github/agents
cp /path/to/ai-all/copilot/agents/*.agent.md .github/agents/
```

Windows (PowerShell):

```powershell
New-Item -ItemType Directory -Force -Path .github\agents
Copy-Item -Force path\to\ai-all\copilot\agents\*.agent.md .github\agents\
```

Then **commit and merge to the default branch** so cloud agent / GitHub.com pick them up.

---

## Activate / call

| Surface | How |
|---------|-----|
| **VS Code / IDE** | Agent / chat agent picker → select the custom agent |
| **GitHub.com** ([agents tab](https://github.com/copilot/agents)) | Dropdown in the prompt box → select your agent |
| **Copilot CLI** | `/agent` to list/select, or `--agent senior-front-end-developer` |
| **Issue assignment** | Choose the custom agent from the dropdown when assigning Copilot |

Personal agents in `~/.copilot/agents/` win over a repo agent with the same ID.

---

## File format notes

- Prefer `*.agent.md` (also accepts `*.md`)
- Required: `description` in YAML frontmatter; optional `name`, `tools`, `model`, `target`
- Body below the frontmatter is the agent prompt (max ~30,000 characters)
- Omit `tools` to allow all tools; this pack uses `read`, `search`, `edit`, `execute`

Docs: [Create custom agents](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/create-custom-agents) · [Customization cheat sheet](https://docs.github.com/en/copilot/reference/customization-cheat-sheet) · [VS Code agent locations](https://code.visualstudio.com/docs/agents/reference/custom-agent-file-reference)
