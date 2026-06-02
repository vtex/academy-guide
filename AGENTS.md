# AGENTS.md

Guidance for AI agents working in this repository.

## Repository overview

This is **vtex/academy-guide**: the VTEX Academy Owner’s Manual (`README.md` only). It documents how to organize the VTEX Academy internship program. There is no application source, package manager, Docker stack, or automated test suite in this repo.

## Cursor Cloud specific instructions

### Services

No local services need to run. There is no dev server, database, or API.

### Dependencies

Nothing to install for day-to-day work. The VM update script is a no-op (`true`).

### Lint / test / build

| Task | Command | Notes |
|------|---------|--------|
| Lint (optional) | `npx --yes markdownlint-cli README.md` | Not configured in-repo; use only if you need markdown checks |
| Test | — | No tests defined |
| Build | — | No build step |
| Run | — | No runnable application |

### Hello-world verification

Confirm the guide is present and readable:

```bash
test -f README.md && wc -l README.md && head -20 README.md
```

### Git

Default branch is `master`. Changes are typically edits to `README.md` only.
