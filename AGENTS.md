# AGENTS.md

Canonical guidance for AI coding agents working on `planning-center-scripts` (public repository). `CLAUDE.md` imports this file.

## What This Repo Is

A legacy collection of standalone Python (`Python/`) and Node.js (`NodeJS/trusted_people/`) scripts for Planning Center Online (PCO). New multi-step CLI workflows belong in `pco_workflows` instead.

## Non-Negotiable Invariants

1. **Public repo hygiene:** Never commit `.env` files, PCO API credentials, personal church data, or CSV exports.
2. **Destructive scripts:** Never execute `delete_all.py`, `delete_birthdays.py`, or `delete_field_example.py` against a live PCO account. Require explicit confirmation before any bulk mutation.
3. **Keep scripts self-contained:** Avoid introducing heavy framework dependencies into standalone utility scripts.

## Docs

- Human documentation index: [docs/README.md](docs/README.md)
- Agent notes: [docs/agents/issue-tracker.md](docs/agents/issue-tracker.md)
