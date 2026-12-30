# Git Workflow & Rules

This repository follows the [Conventional Commits v1.0.0](https://www.conventionalcommits.org/) specification.

## 1. Branch Naming

`main` is the single source of truth and must always remain in a deployable, "Done" state.

### Standard Work Branches

Create short-lived branches from `main` using `<type>/<short-description>`:

- `feat/<name>` — New feature (e.g., `feat/user-authentication`)
- `fix/<name>` — Bug fix (e.g., `fix/login-redirect-loop`)
- `docs/<name>` — Documentation changes only (e.g., `docs/update-glossary`)
- `refactor/<name>` — Code restructuring without changing behavior (e.g., `refactor/payment-service`)
- `test/<name>` — Adding or updating tests (e.g., `test/checkout-edge-cases`)
- `chore/<name>` — Tooling, dependencies, or CI config (e.g., `chore/upgrade-vite`)

**Rules:**
- Use lowercase and hyphens only (`kebab-case`).
- Never commit directly to `main`.
- **Delete after merge:** Branches are temporary; remove them once merged into `main`.

---

## 2. Commit Message Format

Every commit message must follow this structure:

```text
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

---

## 3. Tagging Commands & Rules
Always use **annotated tags** (`-a`) so Git records who created the release, when, and why

---

## 4. Release Branch Lifecycle (`release/vX.Y.Z`)

Use a temporary release branch (e.g., `release/v1.2.0`) branched from `main` when a release candidate requires final QA validation or stabilization before going live.

```text
main:      ●───────────────●───────────────────────● (tag: v1.2.0)
                            \                     /
release:                     ●───●───●───────────● (MR to main)
                                  \ /
fix/test:                          ● (fix/release-bug or test/e2e-check)
```

---

## 5. Repository Protection & Merge Rules

- **No force push:** Never force-push (`git push --force` or `--force-with-lease`) to `main` or any shared/release branch.
- **No direct commits to `main`:** All changes must go through a Pull Request / Merge Request from a work branch.
- **Merge with commit (`--no-ff`):** Always merge into `main` using a merge commit (no fast-forward) so the branch history and integration point remain visible.
