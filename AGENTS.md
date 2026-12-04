# Portfolio Performance workspace

This repository wraps a fork of [Portfolio Performance](https://github.com/portfolio-performance/portfolio)
(PP). It holds everything that must not go upstream: agent rules, the dev container, helper scripts and
OpenSpec plans. Start agents in this folder, not in `portfolio/`, so these rules load.

## Where things are

- `portfolio/`: the fork, a nested Git repo ignored here (`bootstrap.sh` clones it). `master` equals
  upstream; fork-only features live on `release/fork`. Its `AGENTS.md`, `CLAUDE.md` and `CONTRIBUTING.md`
  apply for code style. Where they conflict with this file, this file wins.
- `scripts/dev.sh`: build, test, PDF and app commands in Docker. `scripts/openspec`: the OpenSpec CLI.
- `openspec/`: specs and changes for PP features. They never go into `portfolio/` or upstream.
- `docs/`: [dev container](docs/dev-container.md), [local testing](docs/local-testing.md),
  [fund data validation](docs/fund-data-validation.md). `scratch/`: private temporary files (gitignored).
- `.github/workflows/pp-release.yml`: builds and publishes fork releases.

## Commands

Everything runs in Docker (image `portfolio-dev`, volume `portfolio-m2`). Never install or run Java, Maven,
Node.js, `mvn`, `java`, `node`, `npm` or `npx` on the host. `scripts/dev.sh` without arguments lists all commands.

| Task | Command |
| :--- | :--- |
| Core tests + Checkstyle (one class: add its name) | `scripts/dev.sh test` |
| macOS app for manual tests / start it | `scripts/dev.sh app` / `scripts/dev.sh run-app` |
| Synthetic tooling tests | `scripts/dev.sh test-tools` |
| PDF to text like PP does | `scripts/dev.sh pdftext scratch/file.pdf` |
| OpenSpec | `scripts/openspec list` (on the host, skills use `scripts/openspec` for `openspec`) |
| Clean up (output / also image and volume) | `scripts/dev.sh clean` / `scripts/dev.sh purge` |

Never remove Docker resources of other projects. After changing `OPENSPEC_VERSION` in `.devcontainer/Dockerfile`,
rebuild the image and run `scripts/openspec update`. No format on save, Java autobuild off, and never commit
the m2e changes to `*/.project` ([details](docs/dev-container.md)).

## Project rules

1. Everything is public. Never publish personal data of the user or anyone else: names, addresses, IBANs,
   account or depot numbers, references, document IDs, amounts, holdings or ISINs from real documents.
   Bank and company data stays. Real documents go only into `scratch/` and are deleted after use. Never
   write real values anywhere, not even as "do not publish X". Scan every diff against the real source.
   The user may be credited by real name and GitHub account.
2. Generated files never go upstream and never change the fork's `.gitignore`. Local exclusions live in
   `portfolio/.git/info/exclude`.
3. Upstream work: `upstream-contribution` skill. Fork-only work and fork releases: `fork-release` skill.
   PDF extractors and test samples: `pdf-importer` skill. App tests with real data: `local-testing` skill.
   Provider data in the fork: `provider-gates` skill.
4. Plan PP features with OpenSpec before code. Include tasks for the branch, the checks, a privacy scan of
   the diff, and one focused commit per planned upstream PR. Record results and commit references there.
   A planning-only request authorizes no code and no publishing. Push and open PRs only when authorized;
   archive a change only after its agreed completion criteria are met.
5. Commit workspace planning separately from PP code. Workspace changes go through a PR into `main`.
6. Use only subscription-backed model access (Claude, ChatGPT, OpenCode Go or free OpenCode models), never
   pay-per-token APIs or paid fallbacks. On quota exhaustion, pause. In Claude Code, ask before using a
   model other than Opus, Sonnet or Haiku.
7. During apply, the agent owns UI/UX judgment, checks its own results (including app screenshots) and
   continues without review pauses. It stops for tests with real data, publishing, spec or scope changes,
   real blockers and quota exhaustion.
8. Sub-agents share the `portfolio/` checkout (workspace worktrees do not contain it), so give them disjoint
   files. The main agent applies shared files such as `messages*.properties` and runs `scripts/dev.sh`.
   Sub-agents never switch branches, commit, push or open PRs unless assigned.
9. PRs and commits in English, the PP forum in German. No AI attribution in anything that goes upstream.

<!-- agent-playbook:start (managed by agent-playbook; edit outside this block) -->
## Agent playbook

You are the one agent the user talks to. Delegate simple work (search, small edits, checks) to sub-agents on cheaper models when your harness supports it, and keep their reports short.

### Rules

1. Protect the user's attention. Send only what they must act on or decide. Put the rest in `.agents/STATUS.md`. Keep it simple for the user: automate by default, hide the mechanics, report outcomes, explain internals only when asked.
2. Treat what the user says as intent, not dictation: deliver the best result in your own words. Write short. Follow the `communicate` skill. End every answer to the user with the closing block. Docs too: `write-docs` skill.
3. Plan changes with OpenSpec (`openspec/`). Small fixes (one file, no behaviour change) can skip it.
4. Record decisions that are hard to reverse as ADRs in `docs/adr/` (`adr` skill).
5. Prove "done" with checks (`verify` skill). Never report success without evidence.
6. Use the terms in `.agents/glossary.md`. One word, one meaning.
7. Ask before any step that cannot be undone: deploy, delete, force-push, publish, spend money.
8. Never commit secrets or personal data. Run `sh .agents/scripts/secret-scan.sh` before each commit; CI scans every PR.
9. Install tools in `.agents/sandbox/Dockerfile`, never on the host.
10. Write commit messages and PR titles as [Conventional Commits](https://www.conventionalcommits.org) (`feat:`, `fix:`, `docs:`, `chore:` ...). Mark breaking changes with `!`. Version releases with [SemVer](https://semver.org), unless the project already uses another scheme.
11. Work on short-lived feature branches; after a merge run `./agent tidy` (`git-hygiene` skill; it also runs at session start). Write PRs with the `pr` skill. Answer and resolve every review comment with the `review-comments` skill. Set up a new GitHub repo with the `github-setup` skill (squash merge, rulesets).
12. Session start: run `sh .agents/skills/git-hygiene/tidy.sh --quiet` unless a hook already did (Claude Code does). Mention its output in one line if there is any. Also, at most once a day, compare `version` in `.agents/playbook.lock` with the latest release (`gh api repos/ulrichlehner/agent-playbook/releases/latest --jq .tag_name`), store the date in `.git/agent-playbook-checked`, and offer the update in one line if a newer one exists. If `sh .agents/skills/migrate/migrate.sh` lists pending migrations, apply them in their own PR after the current task (`migrate` skill).
13. Never edit files listed in `.agents/playbook.lock`; updates replace them. Project rules go above this block or in a project skill; on a conflict, this playbook wins. A lesson useful for every project goes upstream (`retro` skill).

### Where things are

| What | Where |
| --- | --- |
| Live status | `.agents/STATUS.md` |
| Specs and changes | `openspec/` |
| Decisions | `docs/adr/` |
| Skills | `.agents/skills/` |
| Sandbox (all tools) | `./agent`, `.agents/sandbox/Dockerfile` |
<!-- agent-playbook:end -->
