---
name: upstream-contribution
description: How to contribute to upstream Portfolio Performance from the fork - branches, one focused commit, commit format, tests, PR flow, after merge. Use for any work that goes to portfolio-performance/portfolio.
---

# Contributing upstream

- Remotes in `portfolio/`: `origin` is the fork, `upstream` is portfolio-performance/portfolio.
  Keep the fork's `master` equal to upstream. Work on one branch per focused change, created from `upstream/master`.
- Name branches `<type>/<openspec-change-name>`, using generic types such as `feature/`, `fix/` or `refactor/`.
  Example: `feature/automatic-portfolio-xray`. Do not include chatbot or agent names in branch names.
  For changes without OpenSpec, use a descriptive kebab-case name after the type. If one OpenSpec change needs
  multiple focused PRs, append a descriptive scope suffix to its branch names.
- One focused commit per PR, rebased on `upstream/master`. Never merge `master` into a branch.
- Use Conventional Commits in both this workspace and the PP fork: `<type>(<optional-scope>): <description>`.
  Use types such as `feat`, `fix`, `docs`, `refactor`, `test`, `build`, `ci` or `chore` according to the change.
  Mark breaking changes with `!` before the colon and explain them in a `BREAKING CHANGE:` footer.
  Example for planning artifacts: `docs(openspec): plan automatic portfolio xray`.
- Commit message: subject at most 50 characters including type and scope, body wrapped at 72, explain what and why.
  Link forum threads with `Issue: <url>` and GitHub issues with `Closes #<n>`.
- No AI attribution in commits or PRs that go upstream (no `Co-Authored-By` for an AI, no "Generated with" footer).
  The maintainer removes them ("the code is mostly generated, but reviewed and signed off by a human", PR #5866).
- Tests: add a focused test for every importer change. Run `scripts/dev.sh test` before pushing and check that the
  new test fails without the fix.
- The PR is opened from the fork branch into `upstream/master`, never on the fork.
  First-time contributors need a maintainer to approve the CI run.
- CodeRabbit comments automatically. Its "Docstring coverage" warning does not apply (the project does not use Javadoc
  on importer methods), do not let it push fixes.
- The maintainer often merges by hand, so a merged PR may show as "Closed". He adds new contributors to
  `about.contributors.txt` himself.
- A contribution may be folded into another contributor's PR (PR #6116 went into #5998). The commit then has the
  other author; credit comes from "Includes the work by @<user> done in #<pr>" in the commit message and the
  contributor list. Before closing such a PR, check that the test and sample arrived intact.
- After merge: delete the branch, update `master` from upstream, delete the local branch with `git branch -D`.
