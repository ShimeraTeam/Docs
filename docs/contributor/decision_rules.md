# Decision Rules

This page sets who decides what in Shimera: who approves a contribution, how a
disagreement is settled, and what triggers a new release. The rules apply to
both repositories, the library
([ShimeraTeam/Shimera](https://github.com/ShimeraTeam/Shimera)) and this
documentation ([ShimeraTeam/Docs](https://github.com/ShimeraTeam/Docs)).

For how long you wait for an answer on an issue or a pull request, see the
[Response Times](https://github.com/ShimeraTeam/Shimera/blob/master/CONTRIBUTING.md#response-times)
section of the library's CONTRIBUTING.md.

## Branches

Each repository has two long-lived branches:

| Branch | Library | Documentation | Role |
|--------|---------|---------------|------|
| Integration | `dev` | `dev` | Receives every contribution. |
| Stable | `master` | `main` | Changes only through a release, a publication of the documentation, or a hotfix. |

Nobody pushes directly to these branches: every change goes through a pull
request. Branch names, commit messages and pull request titles follow the
[Git Workflow](./git_workflow.md).

```mermaid
flowchart LR
    W["feat/, fix/, chore/ branch"] -->|"pull request, 1 or 2 approvals"| D["dev"]
    D -->|"release pull request, 2 approvals"| M["master"]
    M -->|"tag vX.Y.Z"| R["GitHub release"]
    H["hotfix/ branch"] -->|"pull request, 1 approval"| M
    M -->|"merge back"| D
```

## Approving a contribution

The maintainers approve contributions. They are the people listed in the
**Maintainers** section of
[AUTHORS.md](https://github.com/ShimeraTeam/Shimera/blob/master/AUTHORS.md).

A pull request can be merged when:

1. It targets `dev` (or the stable branch, for a release or a hotfix).
2. The CI checks pass.
3. It has the approvals its type requires, from maintainers other than its
   author. A maintainer never approves their own pull request.

| Change | Approvals |
|--------|-----------|
| Bug fix, new effect or material, example, test, documentation | 1 |
| Breaking change to the public API | 2 |
| Architecture change | 2 |
| New backend | 2 |
| License or licensing terms | 2 |
| CI/CD workflows | 2 |
| Release (`dev` -> stable branch) | 2 |
| Hotfix | 1 |
| These decision rules | All maintainers |

Once the pull request is approved, its author merges it when they are a
maintainer; otherwise a maintainer who approved it merges it. Pull requests are
merged with a merge commit.

## Settling a disagreement

1. **Discuss** in the issue or the pull request. Everyone can take part:
   contributors bring their arguments, maintainers decide.
2. **Vote** when there is no agreement after 7 days: any maintainer opens a vote
   in the issue or the pull request. Only maintainers vote, and the vote stays
   open 7 days. The simple majority of the votes cast decides. A maintainer who
   does not vote does not block the decision. On a tie, the proposal is not
   adopted.
3. **Record** the decision: the maintainer who closes the vote writes the
   outcome and its reason in the issue or the pull request.

## Releasing a new version

### Version numbers

Shimera follows [Semantic Versioning](https://semver.org/) (`MAJOR.MINOR.PATCH`)
and is still in `0.x`:

- A **patch** (`0.6.0` -> `0.6.1`) contains bug fixes only. It never breaks your
  code.
- A **minor** (`0.6.x` -> `0.7.0`) adds features. It removes or renames a public
  API only after a deprecation: the API is marked `[[deprecated]]` in one minor
  and removed in the next minor at the earliest.
- The move to `1.0.0` is decided by a vote of the maintainers.

### What triggers a release

- A **patch** is released when a fix that matters to users is merged into `dev`.
- A **minor** is released when a milestone of the [Roadmap](./roadmap.md) is
  ready in `dev`.

Any maintainer can propose a release by opening its pull request.

### Release steps

1. Open a pull request from `dev` to `master`, titled `release: vX.Y.Z`.
2. Get 2 approvals.
3. Merge it, then tag the merge commit on `master` with `vX.Y.Z`. The maintainer
   who merges tags.
4. The CD workflow builds every backend and platform, then publishes the GitHub
   release with notes generated from the merged pull requests. If the CD fails,
   the workflow deletes the tag: fix the cause, then tag again.
5. When the release removes a deprecated API or changes a behavior, add a
   **Breaking changes** section at the top of the release notes.

### Pre-releases

A pre-release is optional: the maintainer who proposes the release decides. Tag
`dev` with `vX.Y.Z-rc.N` (for example `v0.7.0-rc.1`). A tag that contains a `-`
is published as a pre-release, so users can test it before the final release. A
pre-release needs no approval of its own.

### Hotfixes

A hotfix repairs a severe bug in a released version while `dev` holds work that
is not ready. A bug is severe when it crashes the user's application, prevents a
build, or breaks a whole backend.

1. Create a `hotfix/<issue>-<description>` branch from `master`.
2. Open a pull request to `master` and get 1 approval.
3. Merge it and tag the new patch version.
4. Merge `master` back into `dev`, so the fix is not lost.

### Documentation and releases

The documentation site describes the latest released version of the library. A
documentation pull request for a new feature stays open, approved, until the
release that ships the feature is tagged; then it is merged. Other
documentation changes, such as fixes and clarifications, follow the usual
rules. Merging the documentation's `dev` into `main` publishes the site; it
needs 1 approval.

## Maintainers

The maintainers are the people listed in the **Maintainers** section of
[AUTHORS.md](https://github.com/ShimeraTeam/Shimera/blob/master/AUTHORS.md).
They approve and merge pull requests, vote on disagreements, and release new
versions.

## Changing these rules

These rules change through a pull request on this page, in both languages,
approved by all maintainers.
