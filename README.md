# Genesis

**Genesis** is a lightweight, agentic coding framework (v1.0).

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
│   ├── changelog.md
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

---

## Contributing

1. Keep changes minimal, scoped, and aligned with `AGENTS.md`.
2. Update corresponding documentation when modifying any agent, command, or skill.
3. Use conventional commit messages (`feat`, `fix`, `docs`, `test`, `refactor`) and confirm staged diffs before committing.

---

## License

Genesis is licensed under the **Apache License 2.0** (see `LICENSE` and `NOTICE`).
Copyright 2026 Amirali Hatami.
