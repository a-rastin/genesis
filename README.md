# Genesis

**Genesis** is a lightweight, OpenCode-native agentic coding framework (v1.0) that structures software development from initial requirements to tested, documented commits using specialized slash commands, reusable skills, and fresh-context subagents.

Instead of letting an AI coding agent jump straight from a vague prompt into unverified code, Genesis enforces a disciplined pipeline: **domain modeling → system architecture → system design → specifications → vertical-slice tickets → red/green TDD → rationale capture → progress docs**.

---

## Features

- **Structured planning via one primary agent** (`software-engineer`) that guides you through interactive decision trees and multiple-choice trade-offs before any code is written.
- **Fresh-context subagent orchestration** for implementation and bug fixing, keeping each step (red tests, green code, rationale capture, docs, and git commits) isolated from prior noise.
- **Deep-module design vocabulary** (`codebase-design`) and a **YAGNI-first minimalism discipline** (`ponytail`) baked directly into agent workflows.
- **Vertical-slice TDD enforcement** (`tdd`) requiring failing seam-level tests before implementation begins.
- **Institutional memory** via a ubiquitous glossary (`dev/glossary.md`), selective ADRs (`dev/ADR/`), and `keep-the-why` rationale records (`dev/why/`).
- **Safe, scoped git commits** (`commit`) using conventional commit messages, diff verification, and user confirmation guardrails.
- **Zero runtime dependencies** — pure Markdown instructions, templates, and conventions ready to drop into any repository using OpenCode.

---

## Workflow Pipeline

```mermaid
flowchart TD
    A["dev/user-requirements.md"] --> B["/define-domain-model"]
    B --> B1["dev/glossary.md & dev/ADR/"]
    B1 --> C["/define-system-architecture"]
    C --> C1["dev/system-architecture.md"]
    C1 --> D["/define-system-design"]
    D --> D1["dev/system-design.md"]
    D1 --> E["/define-project-specifications"]
    E --> E1["dev/specs/spec-XX.md"]
    E1 --> F["/spec-to-ticket"]
    F --> F1["dev/tickets/spec-XX/ticket-XX.md"]
    F1 --> G["/implement-next-ticket"]
    G --> G1["1. Red TDD tests (tests/tdd/)"]
    G1 --> G2["2. Green implementation"]
    G2 --> G3["3. Rationale capture (dev/why/)"]
    G3 --> G4["4. Progress note & CHANGELOG"]
    H["dev/code-review/"] --> I["/fix-this-bug"]
    I --> G3
```

---

## Quick Start

### Prerequisites

- **OpenCode** installed and configured with your preferred LLM provider.
- **Git** initialized in your project repository.

### Setup

1. Clone this repository or copy `.opencode/`, `AGENTS.md`, `dev/`, and `tests/` into your project root.
2. Open your project in OpenCode.
3. Write your initial project goals and constraints in `dev/user-requirements.md`.
4. Start the planning pipeline:

   ```text
   /define-domain-model
   /define-system-architecture
   /define-system-design
   /define-project-specifications
   /spec-to-ticket
   ```

5. Implement tickets one at a time:

   ```text
   /implement-next-ticket
   ```

6. After a code review document is saved to `dev/code-review/`, fix reported bugs with:

   ```text
   /fix-this-bug
   ```

> **Tip:** Planning commands interview you when trade-offs exist (with pros, cons, and a recommended option). Execution commands orchestrate isolated subagents and ask for confirmation before running git commits.

---

## Slash Commands Reference

| Command | Mode | Skills Used | Primary Outputs |
| :--- | :--- | :--- | :--- |
| `/define-domain-model` | `software-engineer` | `domain-modeling`, `commit` | Updates `dev/glossary.md`, adds `dev/ADR/ADR-NNN.md` when warranted |
| `/define-system-architecture` | `software-engineer` | `codebase-design`, `documentation`, `commit` | `dev/system-architecture.md` (10-section template) |
| `/define-system-design` | `software-engineer` | `codebase-design`, `documentation`, `commit` | `dev/system-design.md` (11-section template) |
| `/define-project-specifications` | `software-engineer` | `to-spec`, `documentation`, `commit` | `dev/specs/spec-XX.md` |
| `/spec-to-ticket` | `software-engineer` | `to-ticket`, `documentation`, `commit` | `dev/tickets/spec-XX/ticket-XX.md` |
| `/implement-next-ticket` | Subagent orchestrator | `tdd`, `ponytail`, `keep-the-why`, `documentation`, `commit` | Red tests in `tests/tdd/`, implementation, `dev/why/` updates, `dev/progress-tracker/spec-XX-ticket-XX.md`, `dev/CHANGELOG.md` |
| `/fix-this-bug` | Subagent orchestrator | `tdd`, `ponytail`, `keep-the-why`, `documentation`, `commit` | Root-cause fix for latest `dev/code-review/` doc, `dev/why/` updates, progress note, `dev/CHANGELOG.md` |

---

## Built-in Skills

All skills live in `.opencode/skills/` and can be invoked directly or through Genesis commands.

| Skill | Purpose | Included Files | License |
| :--- | :--- | :--- | :--- |
| `codebase-design` | Shared vocabulary for deep modules, seams, adapters, leverage, and locality | `SKILL.md`, `deepening.md`, `design-it-twice.md` | Apache-2.0 (repo) |
| `commit` | Safe, scoped conventional git commits with diff checks and guardrails | `SKILL.md` | MIT |
| `documentation` | Principles and templates for README, API docs, runbooks, architecture docs, onboarding guides, and changelogs | `SKILL.md` | Apache-2.0 (repo) |
| `domain-modeling` | Design-tree interviewing in rounds, glossary formatting, and selective ADR creation | `SKILL.md`, `ADR-format.md`, `glossary-format.md` | Apache-2.0 (repo) |
| `keep-the-why` | Preserves rationale, rejected alternatives, workarounds, incidents, and constraints in `dev/why/` | `SKILL.md` | MIT |
| `ponytail` | Enforces minimal, YAGNI-first solutions and root-cause bug fixes on every coding task | `SKILL.md` | MIT |
| `tdd` | Vertical-slice red→green TDD loop, public-seam testing, and boundary-only mocking | `SKILL.md`, `mocking.md`, `tests.md` | Apache-2.0 (repo) |
| `to-spec` | Synthesizes conversation context and codebase state into a 7-section spec without interviewing | `SKILL.md` | Apache-2.0 (repo) |
| `to-ticket` | Breaks a spec into single-context vertical tracer-bullet tickets with blocking edges | `SKILL.md` | Apache-2.0 (repo) |

---

## Repository Structure

```text
genesis/
├── AGENTS.md                         # Operational rules and conventions for AI agents
├── README.md                         # Project overview and usage guide
├── LICENSE                           # Apache License 2.0
├── NOTICE                            # Copyright 2026 Amirali Hatami
├── .opencode/
│   ├── agents/
│   │   └── software-engineer.md      # Primary planning agent definition
│   ├── commands/                     # 7 OpenCode slash commands
│   │   ├── define-domain-model.md
│   │   ├── define-system-architecture.md
│   │   ├── define-system-design.md
│   │   ├── define-project-specifications.md
│   │   ├── spec-to-ticket.md
│   │   ├── implement-next-ticket.md
│   │   └── fix-this-bug.md
│   └── skills/                       # 9 reusable agent skills
│       ├── codebase-design/
│       ├── commit/
│       ├── documentation/
│       ├── domain-modeling/
│       ├── keep-the-why/
│       ├── ponytail/
│       ├── tdd/
│       ├── to-spec/
│       └── to-ticket/
├── dev/                              # Project artifacts & living documentation
│   ├── user-requirements.md
│   ├── glossary.md
│   ├── system-architecture.md
│   ├── system-design.md
│   ├── CHANGELOG.md
│   ├── ADR/                          # Architecture Decision Records (ADR-NNN.md)
│   ├── specs/                        # Specifications (spec-XX.md)
│   ├── tickets/spec-XX/              # Tracer-bullet tickets (ticket-XX.md)
│   ├── code-review/                  # Code review docs for /fix-this-bug
│   ├── progress-tracker/             # Per-ticket completion notes
│   └── why/                          # Rationale topic files & lean index.md
└── tests/
    ├── tdd/                          # Red-to-green TDD tests
    └── characterization/             # Characterization tests
```

---

## Configuration & Customization

- **Agent instructions**: Edit `AGENTS.md` to set repository-specific rules, test runners, build commands, or source-of-truth overrides as your project grows.
- **Rationale capture confirmation**: The `keep-the-why` skill supports `capture-confirmation` values of `automatic`, `confirm-when-unsure`, and `confirm-always`. Genesis sets `confirm-when-unsure` as the documented default in `AGENTS.md`.
- **Glossary localization**: `.opencode/skills/domain-modeling/glossary-format.md` includes an optional bilingual pattern (`_Persian equivalent term_`) if your team maintains domain terms in both English and Persian.
- **Architecture & design templates**: Customize the 10-section architecture template and 11-section system design template directly inside `.opencode/agents/software-engineer.md`.
- **IDE metadata**: `.openidea/` contains local project spelling settings (`opencode`).

---

## Contributing

1. Keep changes minimal, scoped, and aligned with `AGENTS.md`.
2. Update corresponding documentation when modifying any agent, command, or skill.
3. Use conventional commit messages (`feat`, `fix`, `docs`, `test`, `refactor`) and confirm staged diffs before committing.

---

## License

Genesis is licensed under the **Apache License 2.0** (see `LICENSE` and `NOTICE`).
Copyright 2026 Amirali Hatami.

Bundled skills `commit`, `keep-the-why`, and `ponytail` declare `license: MIT` in their respective `SKILL.md` frontmatter.
