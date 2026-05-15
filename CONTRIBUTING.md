# Contributing to JigsawFlux

Thank you for your interest in contributing. JigsawFlux builds open-source tools for health, crisis management, and humanitarian causes — and we welcome contributions from everyone, not just software engineers.

## Table of Contents

- [Who Can Contribute](#who-can-contribute)
- [Getting Started](#getting-started)
- [Development Workflow](#development-workflow)
- [Pull Request Guidelines](#pull-request-guidelines)
- [Non-Code Contributions](#non-code-contributions)
- [Community Standards](#community-standards)

---

## Who Can Contribute

We actively seek:

- **Developers** — web, backend, mobile, data, at any skill level
- **Healthcare professionals** — nurses, doctors, public health workers, medical informatics specialists
- **Crisis responders** — emergency managers, first responders, disaster relief coordinators
- **Documenters** — technical writers, translators
- **Testers** — anyone who can use software and articulate what's confusing or broken
- **Domain experts** — anyone with field experience relevant to our projects

If your background isn't listed here, you're probably still welcome. Open a discussion and say hello.

---

## Getting Started

### Find something to work on

1. Browse our [repositories](https://github.com/orgs/JigsawFlux/repositories)
2. Look for issues labelled `good first issue` or `help wanted`
3. Comment on the issue to let others know you're picking it up

If you have an idea not captured in an existing issue, [open one](https://github.com/JigsawFlux) before starting — a short discussion can save a lot of wasted effort.

### Set up your environment

Each repository has its own setup instructions in its `README.md`. Follow those for the specific project you're contributing to.

---

## Development Workflow

### 1. Fork and clone

Fork the repository to your GitHub account, then clone it locally:

```bash
git clone https://github.com/YOUR-USERNAME/REPO-NAME.git
cd REPO-NAME
```

### 2. Create a branch

Never commit directly to `main`. Create a descriptive branch:

```bash
git checkout -b fix/describe-the-fix
git checkout -b feat/describe-the-feature
git checkout -b docs/describe-the-update
```

| Type | Pattern | Example |
|------|---------|---------|
| Bug fix | `fix/short-description` | `fix/login-crash-on-empty-email` |
| Feature | `feat/short-description` | `feat/offline-data-sync` |
| Documentation | `docs/short-description` | `docs/deployment-guide` |
| Refactor | `refactor/short-description` | `refactor/extract-auth-module` |

### 3. Make your changes

Keep commits focused and atomic. Write clear, present-tense commit messages:

```
Fix null pointer in patient lookup
Add offline sync for incident reports
Update README with Docker setup steps
```

Avoid vague messages like `fix stuff`, `WIP`, or `changes`.

### 4. Test

Run the existing test suite and make sure nothing is broken. Add tests for new behaviour where appropriate.

### 5. Push and open a PR

Push your branch to your fork and open a pull request against the original repository's `main` branch. Fill in the PR template completely.

---

## Pull Request Guidelines

- Link the PR to a relevant issue: `Closes #123`
- Fill in the PR template — it's short, and it helps reviewers
- Keep PRs focused: one concern per PR is easier to review than a mixed bag
- Don't force-push after a review has started
- Respond to review comments; if you disagree, explain why

PRs are reviewed by maintainers within a few days. We aim for constructive, specific feedback. If a PR stalls, comment to bump it.

---

## Non-Code Contributions

### Documentation

Open a PR with your changes to `README.md`, guides, or inline comments. You can edit files directly on GitHub without cloning anything.

### Bug reports

Use the [bug report template](ISSUE_TEMPLATE/bug_report.yml). Clear reproduction steps make the biggest difference.

### Feature requests

Use the [feature request template](ISSUE_TEMPLATE/feature_request.yml). Real-world use cases are more useful than technical specifications — describe the problem, not just the solution.

### Domain expertise

Open a [GitHub Discussion](https://github.com/orgs/JigsawFlux/discussions) or comment on relevant issues. Your field experience shapes what we build.

### Translations

If you'd like to translate documentation or UI strings into another language, open an issue to coordinate — we want to avoid duplicate effort.

---

## Community Standards

All contributors are expected to follow our [Code of Conduct](CODE_OF_CONDUCT.md). We are committed to a welcoming, inclusive community that spans disciplines, skill levels, and backgrounds.

If you experience or witness behaviour that violates the Code of Conduct, please report it by contacting a maintainer directly through GitHub.

---

*Thank you for helping build technology that serves people who need it most.*
