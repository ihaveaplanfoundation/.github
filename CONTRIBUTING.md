# Contributing to I Have A Plan Foundation

Thank you for contributing! We follow a clean, consistent workflow across all organization repositories.

## Branching & Pull Requests

1. Branch off the repository's default branch (`main`):
   - Features: `feat/<short-description>`
   - Fixes: `fix/<short-description>`
   - Docs/Chores: `docs/<short-description>` or `chore/<short-description>`
2. Keep commits focused and follow [Conventional Commits](https://www.conventionalcommits.org/):
   - `feat: ...`, `fix: ...`, `docs: ...`, `refactor: ...`, `chore: ...`
3. Open a **Pull Request** against the default branch. Direct pushes and force pushes are disabled.
4. Make sure tests, linters, and builds pass before requesting review.

## Code Hygiene

- Never commit `.env` files, credentials, API keys, or local database dumps.
- Never commit `node_modules/`, `vendor/`, or generated debug folders (`storage/inertia-devtools/`, `storage/debugbar/`).
- Keep changes minimal, reusable, and aligned with existing project conventions.
