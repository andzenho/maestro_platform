# Contributing to maestro_platform

Thank you for your interest in contributing! Please follow these guidelines.

## Development Setup

```bash
git clone https://github.com/andzenho/maestro_platform.git
cd maestro_platform
npm install
cp .env.example .env
```

## Branching Strategy

- `main` — stable production branch, protected
- `develop` — integration branch for features
- `feature/*` — new features
- `fix/*` — bug fixes
- `chore/*` — maintenance tasks

## Commit Message Format

We follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <short description>

[optional body]

[optional footer]
```

**Types:** `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `ci`

**Examples:**
```
feat(auth): add JWT authentication
fix(api): handle null response from upstream
docs: update README setup instructions
```

## Pull Request Process

1. Fork the repository and create your branch from `develop`
2. Make your changes with tests
3. Ensure all checks pass: `npm run lint && npm test && npm run build`
4. Open a PR against `develop` and fill in the PR template
5. A maintainer will review and merge

## Code Style

- Run `npm run lint` before committing
- TypeScript strict mode is enabled
- All public functions should have JSDoc comments
- Test coverage must not decrease

## Reporting Issues

Use the issue templates provided in GitHub Issues.
