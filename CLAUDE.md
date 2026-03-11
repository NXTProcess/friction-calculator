# CLAUDE.md — Friction Calculator

## Project Overview

**Friction Calculator** is a project for calculating friction-related physics quantities (e.g., coefficients of friction, normal force, frictional force). The repository is hosted at `NXTProcess/friction-calculator`.

## Repository Status

This project is in its initial setup phase. The codebase is being bootstrapped — no source code, build system, or tests have been committed yet. Contributors should establish foundational structure before adding features.

## Development Guidelines

### General Conventions

- Keep code simple and focused; avoid over-engineering.
- Write clear, self-documenting code. Add comments only where logic is non-obvious.
- Follow the single-responsibility principle for modules and functions.
- Validate inputs at system boundaries (user input, external APIs), not internally.

### Git Workflow

- Develop on feature branches prefixed with `claude/`.
- Write concise, descriptive commit messages explaining **why**, not just **what**.
- Do not force-push or amend published commits.
- Do not commit secrets, credentials, or `.env` files.

### Code Quality

- All new code should include corresponding tests.
- Run the full test suite before pushing.
- Fix linter/formatter warnings before committing.

### Project Setup Checklist (for bootstrapping)

When initializing this project, establish:

1. **Language & framework** — choose and document the primary stack.
2. **Package management** — add dependency manifest (`package.json`, `requirements.txt`, etc.).
3. **Source structure** — create `src/` (or equivalent) with clear module boundaries.
4. **Tests** — set up a test runner and add a `tests/` directory.
5. **Linting & formatting** — configure code style enforcement.
6. **CI/CD** — add automated checks for tests and linting.
7. **README.md** — document purpose, setup, and usage instructions.

## Key Commands

_To be populated once the build system is established._ Expected pattern:

```
# Install dependencies
<package-manager> install

# Run tests
<package-manager> test

# Lint / format
<package-manager> lint
```

## Architecture

_To be documented as the codebase grows._ The project should expose functionality for:

- Computing static and kinetic friction forces (`F = μN`)
- Handling various surface material coefficients
- Input validation for physical quantities (e.g., non-negative force values)
