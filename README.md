# Visual Explainer

A Claude Code skill that generates a self-contained, interactive HTML dashboard explaining any codebase — its architecture, file structure, primary data flows, and the purpose behind every meaningful file and function.

Point Claude at a repo, ask it to "explain this codebase visually," and you get an onboarding-grade dashboard in `./visual-explainer/index.html`.

## What It Produces

A single `index.html` file with no build step and no local dependencies (only CDN links: Mermaid.js, Tailwind CSS, Inter font). Open it in any browser.

The dashboard has five tabs:

1. **Overview** — project name, description, stack badges, quick stats, one-paragraph summary.
2. **Architecture** — Mermaid diagram of the high-level architecture with labeled layers and data-flow arrows.
3. **File Structure** — interactive collapsible tree where every folder and core file is annotated with *why it exists*, color-coded by category (Core / Config / Infra / Test).
4. **Flows** — 2–3 Mermaid sequence diagrams tracing real end-to-end workflows (e.g. HTTP request → route → controller → service → DB → response), annotated with file names.
5. **Deep Dive** — expandable cards per core file with purpose, key functions, dependencies, and dependents.

Dark theme by default, responsive, print-friendly.

## When to Use

- You want to explain or visualize an unfamiliar codebase.
- You need onboarding documentation for a repo.
- You want architecture diagrams or a code map without writing them by hand.

## When Not to Use

- Single-file explanations (just explain inline).
- Non-code projects (pure docs or assets).
- You only need a plain README.

## How It Works

The skill runs in three phases:

### 1. Analyze
- Walks the file tree, skipping `node_modules`, `.git`, `dist`, `build`, `.next`, `__pycache__`, `.venv`, `target`, `vendor`, lockfiles, etc.
- Detects the stack from config files (`package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `pom.xml`, `docker-compose.yml`, ...).
- Classifies every file as **Core**, **Config**, **Infrastructure**, **Test**, or **Skip**.
- Reads all Core files to understand purpose, exports, and inter-file dependencies.

### 2. Map
Builds a mental model of:
- Architecture pattern (monolith, microservices, MVC, hexagonal, event-driven, ...)
- Entry points (server boot, CLI entry, route registration)
- 2–3 primary request/data flows traced end-to-end
- Layer boundaries
- Non-obvious architectural decisions

### 3. Generate
Writes `./visual-explainer/index.html` — a single file containing all HTML, CSS, and vanilla JS for tab switching, collapsibles, and tree toggling.

## Installation

This repo ships two Claude Code skills as folders under `skills/`. Each must be installed as its own directory inside `~/.claude/skills/`.

```bash
git clone https://github.com/<your-username>/visual-explainer.git
cp -r visual-explainer/skills/visual-explainer       ~/.claude/skills/
cp -r visual-explainer/skills/visual-explainer-diff  ~/.claude/skills/
```

On Windows (PowerShell), the target is `$env:USERPROFILE\.claude\skills\`:

```powershell
git clone https://github.com/<your-username>/visual-explainer.git
Copy-Item -Recurse visual-explainer\skills\visual-explainer       $env:USERPROFILE\.claude\skills\
Copy-Item -Recurse visual-explainer\skills\visual-explainer-diff  $env:USERPROFILE\.claude\skills\
```

Claude Code auto-discovers any folder under `~/.claude/skills/` that contains a `SKILL.md` on session start. Install one or both skills — they are independent.

## Usage

In any project, ask Claude Code:

```
Explain this codebase visually
```

```
Create a visual overview of this project
```

```
I need to onboard someone to this repo
```

Claude will run the full analysis and write `./visual-explainer/index.html`. Open it in a browser.

## Output Layout

```
┌─────────────────────────────────────────────────┐
│  Header: Project Name + Stack Badges            │
├────────────┬────────────────────────────────────┤
│  Sidebar   │   Main Content Area                │
│            │                                    │
│  Overview  │   (switches based on active tab)   │
│  Arch      │                                    │
│  Files     │                                    │
│  Flows     │                                    │
│  Details   │                                    │
├────────────┴────────────────────────────────────┤
│  Footer                                         │
└─────────────────────────────────────────────────┘
```

## Design Conventions

- **Single file output** — everything inline in `index.html`.
- **CDN-only dependencies** — Mermaid.js, Tailwind CSS, Inter font.
- **Dark theme** — background `#0a0a0a`, cards `#141414`, borders `#262626`, text `#e5e5e5`, accent `#3b82f6`.
- **No frameworks** — vanilla JS for all interactivity.
- **Print-friendly** — `@media print` expands all sections and hides the sidebar.

## Quality Bar

Every generated dashboard must pass these checks:

- Every core file has been read and understood.
- The architecture pattern is identified and diagrammed.
- At least 2 real workflows are traced end-to-end.
- File-tree annotations answer *why*, not just *what*.
- Mermaid diagrams use valid syntax.
- No placeholder text.
- A new developer can read it top-to-bottom and understand the project.

## Common Pitfalls (and How the Skill Avoids Them)

| Pitfall | Mitigation |
|---|---|
| Listing files without explaining purpose | Every annotation answers "why does this exist?" |
| Generic descriptions like "handles logic" | Annotations are specific: e.g. "Validates JWT tokens and attaches user to request context" |
| Skipping flow diagrams | Flows are mandatory — they're the most valuable part |
| Including every file | Lockfiles, generated code, and trivial config are skipped |
| Broken Mermaid syntax | Diagrams are mentally validated before write |
| Forgetting to create the output dir | Always `mkdir -p ./visual-explainer` before writing |

## Companion Skill: `visual-explainer-diff`

This repo also ships `visual-explainer-diff/` — a sibling skill that generates a similar dashboard for *changes* between two git refs (a PR, a commit range, `main..feature`). It produces `./visual-explainer/diff.html` with five tabs: Summary, Architecture Delta, Changed Files, Flow Delta, and API Surface, color-coded for added / modified / removed code.

Use `visual-explainer` to understand a codebase at rest and `visual-explainer-diff` to understand a codebase in motion. The diff skill reuses the architecture model from a prior `index.html` if one exists.

Triggers include: "show what changed in this PR", "visualize the diff between main and this branch", "explain what this commit changed architecturally".

Install both into `~/.claude/skills/` as separate folders — they're independent skills.

## Repository Contents

```
visual-explainer/
├── README.md
├── LICENSE
├── .gitignore
└── skills/
    ├── visual-explainer/
    │   └── SKILL.md
    └── visual-explainer-diff/
        └── SKILL.md
```

## License

MIT (or whatever you prefer — adjust before publishing).
