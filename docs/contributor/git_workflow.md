# Git Workflow Guide

## Introduction

This guide centralizes the contribution rules for developers working on the project.
It combines branch naming, commit conventions, and Git hooks setup in a single place.

## 1. Branch Naming

We use a conventional branching strategy to keep the repository clean and easy to navigate.

Each repository has two long-lived branches:

- `dev`: integration and ongoing development; every pull request targets it
- `master` (library) or `main` (documentation): stable branch, changed only by
  releases and hotfixes (see [Decision Rules](./decision_rules.md))

Name your work branch with one of these prefixes:

- `feat/`: new feature or enhancement
- `fix/`: bug fix
- `hotfix/`: urgent production fix
- `chore/`: maintenance tasks (dependencies, docs, tooling)

Example branch names:

- `feat/post-processing-bloom`
- `fix/framebuffer-resize-crash`
- `chore/update-docs-links`

Reference: [Conventional Branch](https://conventional-branch.github.io)

## 2. Commit Messages

Follow the Conventional Commits format:

```text
<type>(optional scope): <description>
```

Common commit types:

- `feat`: new feature
- `fix`: bug fix
- `build`: build system or dependencies
- `chore`: maintenance work
- `ci`: CI/CD changes
- `docs`: documentation updates
- `style`: formatting/style changes only
- `refactor`: code refactor without behavior change
- `perf`: performance improvement
- `test`: tests added or updated

Examples:

- `feat(renderer): add chromatic aberration effect`
- `fix(opengl): prevent invalid framebuffer bind`
- `docs(devdoc): merge quality contribution guidelines`

Reference: [Conventional Commits](https://www.conventionalcommits.org/)

## 3. Git Hooks With pre-commit

Native Git hooks are local and not versioned. We use **pre-commit** so everyone runs the same checks before each commit.

### Pre-requisites

- Python 3.6+ and pip
- Git
- xmake, to list how each file is compiled
- clang-tidy 23 (see [Code Standards](code_standards.md)). pre-commit installs clang-format by itself.

### Install pre-commit

```bash
pip install pre-commit
pre-commit --version
```

On Windows, if the `pre-commit` command is not found after the install, use `python -m pre_commit` instead.

### Activate hooks

From the repository root:

```bash
pre-commit install
```

### What the hooks check

| Hook | When | What it does |
|---|---|---|
| Validate commit format | On the commit message | Refuses a message that does not follow Conventional Commits (see section 2) |
| Check license headers | On commit | Checks the license header of the files in `src/`, `res/shader/` and `examples/` |
| clang-format | On commit | Formats the files you commit. If it changes one, the commit stops: add the file again and commit |
| clang-tidy | On commit | Analyzes the `.cpp` files you commit |

The hooks only look at the files of the commit, so a commit stays fast.

### Run all checks once

```bash
pre-commit run --all-files
```

This analyzes every file of the repository with clang-tidy and takes several minutes.

### Skip hooks temporarily (not recommended)

```bash
git commit --no-verify -m "Your commit message"
```

The CI runs the same checks, so a skipped hook is still caught on the pull request.

Reference: [pre-commit](https://pre-commit.com/)

## 4. Pull Request Checks

The CI runs on every pull request. It must pass before the pull request is merged, and a reviewer must approve it.

| Check | What it does |
|---|---|
| Build | Builds the library with each host, on Linux and Windows |
| Tests | Runs the unit, integration and functional tests, on Linux and Windows |
| Coverage | Fails when the tests cover less than 80 % of the lines of `src/` |
| License headers | Checks the license header of every source file |
| Lint | Runs clang-format and clang-tidy on the files the pull request changes |

The tests, the coverage target and when a change needs a test are described in the [Testing Policy](testing_policy.md).

## 5. Recommended Contribution Flow

1. Create a branch with the appropriate prefix.
2. Implement your change, with its tests.
3. Run the tests locally: `./run-tests.sh` on Linux, `run-tests.bat` on Windows.
4. Commit with clear Conventional Commit messages. The hooks format and analyze your files.
5. Open your pull request targeting `dev` (a `hotfix/` branch targets the stable
   branch), and fix what the CI reports.

Keeping this workflow consistent helps reviews move faster and keeps project history readable.