---
name: fork-release
description: Fork branches, fork pull requests into release/fork, and fork releases with pp-release.yml. Use for any fork-only feature, for merging upstream into release/fork, and before tagging or publishing a fork release.
---

# Fork branches, fork pull requests and fork releases

The fork has two long-lived branches. `master` stays equal to `upstream/master`. `release/fork` is the
integration branch of the development fork and carries everything that exists only there, for example the
look-through view. Upstream contributions keep the flow of the `upstream-contribution` skill.

- Every fork feature, however small, is merged only through a pull request in `ulrichlehner/portfolio` into
  `release/fork`. `release/fork` never receives a direct commit or push, and a feature change is not done
  until that pull request is merged with a green fork CI run and a green `scripts/dev.sh test`.
- Fork-only work branches from `release/fork` and is merged back with a pull request inside the fork:
  `gh pr create --repo ulrichlehner/portfolio --base release/fork --head <branch>`.
  Work that belongs upstream branches from `upstream/master` and gets the PR described in the `upstream-contribution` skill.
  Never open an upstream PR from `release/fork`.
- `release/fork` is never rebased and never force-pushed; it changes only through merged pull requests.
  Upstream changes arrive with a merge of `upstream/master` into `release/fork`. Feature branches are
  rebased on `release/fork` before the PR.
- Pull requests into `release/fork` run the fork CI (`.github/workflows/main.yml`, job "Maven Build").
  Merge only with a green run and a green `scripts/dev.sh test`; CI does not replace the local check.
  An already open pull request does not get a run retroactively, close and reopen it to trigger one.
- The fork mirrors the upstream tags. The CI profile `openapi-compat` compares the REST API against the
  tag `rest-api-v1.0.0`, so a fork without tags fails in `name.abuchen.portfolio.rest`. After a fresh
  clone or a new upstream tag: `git push origin --tags` in `portfolio/`.
- Branch names, Conventional Commits and the rule against AI attribution apply to fork pull requests too.
- A merge into `release/fork` builds and publishes nothing. Fork releases are built and published by
  `.github/workflows/pp-release.yml` in this workspace repository:
  - trigger: a tag `x.y.z-fork.N`, or a manual dispatch with `version` and optional `ref`
    (default `release/fork`; a tag push may name another ref in `release/fork-ref`),
  - the tag must exist first, the workflow creates the release with `--verify-tag`,
  - the version base must equal the project version in `portfolio/portfolio-app/pom.xml`, and `N`
    continues the highest existing `x.y.z-fork.N` tag,
  - the build refuses to ship PP's OAuth registration, packages the Linux archives for `x86_64` and
    `aarch64` with `.sha256` files, and writes the unofficial-build notice into the release notes.
    macOS builds stay local (`scripts/dev.sh app`).
- Order of work: merge into `release/fork`, push the tag in this workspace repository, watch the release
  run, then report the tag. Publishing is an explicit step, so publish only when the user asks for it and
  keep the notice unchanged.
- Deployment is separate from the release. The VM reads `PP_SOURCE` and `PP_VERSION` from `~/stack/.env`
  and `./infra update` rebuilds the image without cache, verifying the `.sha256` file. Changing the pinned
  version is an explicit edit of that file, never an automatic side effect of a release.
- After the merge, delete the feature branch locally and on the fork.
