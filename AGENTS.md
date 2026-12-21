# AGENTS.md

Operational contract for AI coding agents working in a **Genesis** repository (v1.0, OpenCode-native agentic coding framework).

Read this file before starting any task. When modifying framework artifacts or building software with Genesis, follow the workflow, vocabulary, skill contracts, and git guardrails below.

---

## 1. Source-of-Truth Hierarchy

When project documents disagree, resolve conflicts in this order (highest authority first):

1. Explicit user instructions in the current session.
2. Accepted Architecture Decision Records in `dev/ADR/ADR-NNN.md`.
3. `dev/glossary.md` (canonical domain terminology).
4. `dev/system-architecture.md` and `dev/system-design.md`.
5. Active specifications (`dev/specs/spec-XX.md`) and tickets (`dev/tickets/spec-XX/ticket-XX.md`).
6. Existing tests in `tests/tdd/` and `tests/characterization/`.
7. Rationale records in `dev/why/` (explain *why* decisions were made; do not override newer accepted ADRs).

---

## 2. Repository Map & Artifact Conventions

Always use repository-relative paths (avoid leading slashes like `/dev/...` or `/test/tdd`).

| Path | Purpose | Naming Pattern |
| :--- | :--- | :--- |
| `.opencode/agents/software-engineer.md` | Primary planning agent (`mode: all`) | Single file |
| `.opencode/commands/*.md` | Slash commands driving planning & execution | `<command-name>.md` |
| `.opencode/skills/<name>/SKILL.md` | Reusable agent skills & reference guides | `<skill-name>/SKILL.md` |
| `dev/user-requirements.md` | Initial problem statement & user requirements | Single file |
| `dev/glossary.md` | Ubiquitous domain vocabulary (no implementation details) | Single file |
| `dev/ADR/` | Hard-to-reverse architectural decision records | `ADR-001.md`, `ADR-002.md`, ... |
| `dev/system-architecture.md` | High-level system architecture (10-section template) | Single file |
| `dev/system-design.md` | Detailed technical system design (11-section template) | Single file |
| `dev/specs/` | Feature & project specifications | `spec-01.md`, `spec-02.md`, ... |
| `dev/tickets/spec-XX/` | Vertical tracer-bullet tickets for a spec | `ticket-01.md`, `ticket-02.md`, ... |
| `dev/code-review/` | Code review findings and bug reports | `spec-XX-ticket-XX.md` |
| `dev/progress-tracker/` | Per-ticket completion & fix progress notes | `spec-XX-ticket-XX.md` |
| `dev/why/` | Rationale, rejected alternatives, workarounds, constraints | `<topic>.md` + `index.md` |
| `dev/CHANGELOG.md` | Record of *what* changed since the previous commit | Single file |
| `tests/tdd/` | Red-to-green vertical-slice TDD tests | `spec-XX-ticket-XX-test-XX` |
| `tests/characterization/` | Characterization tests for existing behavior | Project convention |

---

## 3. Workflow & Slash Commands

Genesis separates work into two phases: **interactive planning** (run by `.opencode/agents/software-engineer.md`) and **orchestrated execution** (run by sequential subagents with isolated context windows).

### Phase 1: Planning (`agent: software-engineer`)

Execute in order. Every planning command ends by spawning a fresh-context subagent to commit the resulting documents using `.opencode/skills/commit/SKILL.md`.

1. **`/define-domain-model`** — Reads `dev/user-requirements.md`; runs `domain-modeling` to interview the user in design-tree rounds; updates `dev/glossary.md` inline; creates `dev/ADR/` entries only when warranted.
2. **`/define-system-architecture`** — Reads requirements, glossary, and all ADRs; uses `codebase-design` and `documentation`; asks MCQs (with pros, cons, and a recommendation) for multi-option decisions; writes `dev/system-architecture.md`.
3. **`/define-system-design`** — Reads requirements, glossary, ADRs, and system architecture; uses `codebase-design` and `documentation`; asks MCQs for multi-option decisions; writes `dev/system-design.md`.
4. **`/define-project-specifications`** — Reads all upstream `dev/` docs; uses `to-spec` and `documentation`; synthesizes (no interview) specifications into `dev/specs/spec-XX.md`.
5. **`/spec-to-ticket`** — Finds the **frontier spec** (earliest spec with no tickets in `dev/tickets/`); reads upstream `dev/` docs; uses `to-ticket` and `documentation`; writes vertical tracer-bullet tickets to `dev/tickets/spec-XX/ticket-XX.md`.

### Phase 2: Execution (Subagent Orchestrators)

Each step runs sequentially in a dedicated subagent so context stays focused.

- **`/implement-next-ticket`** — Implements exactly **one** frontier ticket:
  1. **Red**: Read the frontier ticket and relevant `dev/` docs. Apply `tdd` and `ponytail` to write failing tests in `tests/tdd/` (`spec-XX-ticket-XX-test-XX`). Run them and confirm they fail. Commit via `commit`.
  2. **Green**: Apply `tdd` and `ponytail` to implement the minimum code needed to make the TDD tests pass. Commit the implementation via `commit`.
  3. **Why**: Run `keep-the-why` to capture non-obvious decisions, rejected alternatives, or constraints. Commit via `commit` if changes were made.
  4. **Docs**: Apply `documentation` to write `dev/progress-tracker/spec-XX-ticket-XX.md` and update `dev/CHANGELOG.md`. Commit via `commit`.
- **`/fix-this-bug`** — Resolves bugs listed in the latest `dev/code-review/` document:
  1. **Fix**: Read the latest `dev/code-review/` document and relevant `dev/` docs. Apply `tdd` and `ponytail` to fix the root cause (not just the symptom). Commit via `commit`.
  2. **Why**: Run `keep-the-why`. Commit via `commit` if changes were made.
  3. **Docs**: Apply `documentation` to write `dev/progress-tracker/spec-XX-ticket-XX.md` and update `dev/CHANGELOG.md`. Commit via `commit`.

---

## 4. Skills Reference

Load the matching `SKILL.md` before executing its workflow. Do not improvise around skill rules.

| Skill | Path | When to Use & Core Mandate |
| :--- | :--- | :--- |
| `domain-modeling` | `.opencode/skills/domain-modeling/SKILL.md` | Interviewing in rounds (`Q1`, `Q2` with `➡️` recommendation phrased so "yes" accepts); updating `dev/glossary.md` inline; sparing ADRs. |
| `codebase-design` | `.opencode/skills/codebase-design/SKILL.md` | Designing or reviewing module interfaces; includes `deepening.md` (dependency categories & seam discipline) and `design-it-twice.md` (3+ parallel subagent interface designs). |
| `to-spec` | `.opencode/skills/to-spec/SKILL.md` | Synthesizing conversation + repo state into `dev/specs/spec-XX.md` using the 7-section template without interviewing. |
| `to-ticket` | `.opencode/skills/to-ticket/SKILL.md` | Slicing a spec into vertical tracer-bullet tickets with blocking edges and `Status: ready-for-agent`. |
| `tdd` | `.opencode/skills/tdd/SKILL.md` | Vertical-slice red→green loop; includes `tests.md` (behavior over internals) and `mocking.md` (boundary-only mocking). |
| `ponytail` | `.opencode/skills/ponytail/SKILL.md` | Active on **every coding task**. Enforce YAGNI, reuse, stdlib, existing dependencies, and minimal root-cause diffs. |
| `keep-the-why` | `.opencode/skills/keep-the-why/SKILL.md` | Recording decisions, rejected alternatives, workarounds, incidents, and constraints in `dev/why/`. |
| `documentation` | `.opencode/skills/documentation/SKILL.md` | Authoring README, API docs, runbooks, architecture docs, onboarding guides, progress notes, and `CHANGELOG.md`. |
| `commit` | `.opencode/skills/commit/SKILL.md` | Safe, scoped conventional commits with explicit user confirmation before committing. |

---

## 5. Engineering & Design Rules

### Deep Modules (`codebase-design`)

Use these exact terms—do not substitute "component", "service", "API", or "boundary":

- **Module**: anything with an interface and an implementation.
- **Interface**: everything a caller must know (types, invariants, ordering, error modes, configuration, performance).
- **Implementation**: the code inside the module.
- **Depth**: leverage at the interface (substantial behavior behind a small surface).
- **Seam**: the location where a module's interface lives and behavior can be altered without editing in place.
- **Adapter**: a concrete fulfillment of an interface at a seam.

Guiding principles:
- One adapter means a hypothetical seam; two adapters (typically production + test) mean a real one.
- Accept dependencies rather than constructing them internally; return results rather than mutating side effects.
- Callers and tests cross the same seam. Replace shallow module tests when a deepened module's interface tests exist.

### Minimal Implementation (`ponytail`)

Stop at the first rung that holds after fully reading the problem and tracing every caller:

1. Does this need to exist at all? (YAGNI)
2. Already in this codebase? Reuse it.
3. Standard library handles it? Use it.
4. Already-installed dependency handles it? Use it.
5. Can it be one line? Write one line.
6. Only then: write the minimum code that works.

Never simplify away trust-boundary input validation, data-loss error handling, security measures, accessibility basics, or explicitly requested behavior. For bug fixes, grep callers and fix the root cause once.

### Test-Driven Development (`tdd`)

- **Red before green**: Write the failing test first, verify failure, then write only enough code to pass it.
- **One vertical slice at a time**: Avoid horizontal slicing (writing all tests before any implementation).
- **Test observable behavior at seams**: Avoid mocking internal collaborators, testing private methods, or writing tautological assertions. Expected values must come from an independent source of truth (literals, worked examples, or specs).
- **Mock at system boundaries only**: External APIs, databases (prefer local test DB when available), time/randomness, and optionally the filesystem.
- **No refactoring during red→green**: Keep refactoring for the review stage.
- **Name tests using `dev/glossary.md` vocabulary.**

---

## 6. Documentation & Rationale Rules

- **Glossary (`dev/glossary.md`)**: Keep definitions to 1–2 sentences covering what a concept *is* (not what it does), list rejected synonyms under `_Avoid_`, and exclude general programming concepts and implementation details. See `.opencode/skills/domain-modeling/glossary-format.md` (supports optional bilingual `_Persian equivalent term_` entries when a project requires them).
- **ADRs (`dev/ADR/ADR-NNN.md`)**: Scan for the highest existing number and increment. Create an ADR **only** when all three are true: (1) hard to reverse, (2) surprising without context, and (3) a real trade-off with rejected alternatives.
- **Keep the Why (`dev/why/`)**:
  - Maintain `capture-confirmation: confirm-when-unsure` (configurable to `automatic` or `confirm-always`).
  - Never invent rationale; classify **Evidence** (`confirmed` | `inferred` | `unknown`) and **Status** (`active` | `superseded` | `open` | `needs-review` | `pending-confirmation`) separately.
  - Record lowercase UUID `Id`, `Type` (`decision` | `workaround` | `incident` | `constraint` — one line per tag), and `Source` without personal names, handles, emails, or secrets.
  - Keep `dev/why/index.md` lean (one line per topic file) under the fixed `## 0`–`## 9`, `## A`–`## Z` heading skeleton.
  - Do not record routine edits, style changes, or bug-fix corrections in `dev/why/` (corrections belong in `dev/CHANGELOG.md`).
- **Specifications & Tickets**:
  - Avoid hardcoded file paths or full demos in `dev/specs/spec-XX.md` (prototype snippets encoding state machines, schemas, or type shapes are allowed when trimmed to decision-rich parts).
  - Size every ticket in `dev/tickets/spec-XX/ticket-XX.md` to fit in a single fresh context window, declare `Blocked by:`, set `Status: ready-for-agent`, and list verifiable acceptance criteria.

---

## 7. Git & Commit Guardrails

All commits follow `.opencode/skills/commit/SKILL.md`:

1. Inspect `git status --short --branch`, `git diff --stat`, and `git diff`.
2. Stage **only** files belonging to the current task; leave unrelated edits, IDE state (`.openidea/`), and caches untouched.
3. Verify staged changes with `git diff --cached --stat`, `git diff --cached`, and `git status --short`.
4. Format messages as `<type>(optional-scope): <summary>` (`feat`, `fix`, `docs`, `test`, `refactor`), imperative, under ~72 characters.
5. **Confirm the commit message and file list with the user** before committing.
6. Never commit secrets, credentials, `.env` files, logs, or generated artifacts unless explicitly required.
7. Never amend, rebase, force-push, reset, or delete branches unless explicitly asked.
8. Report the resulting commit SHA, final status, and any unstaged/untracked files left behind.

---

## 8. Notes on Current Framework Files

- `tests/tdd/` is the canonical test directory (note that `.opencode/commands/implement-next-ticket.md` contains a path typo `/test/tdd` and says "commit tdd tests" in Step 2 where it means committing the implementation).
- Some existing links inside `.opencode/agents/` and `.opencode/commands/` use leading slashes (e.g., `/dev/ADR/`); interpret them relative to the repository root.
