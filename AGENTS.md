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

## Tests

This workspace tests only its own code. PP's tests belong to upstream: its CI gates every PP pull
request, and you run them locally before one. The scripts start Docker themselves; call them directly.

- Unit: `scripts/dev.sh test-tools` (workspace tooling in `scripts/`; CI job `test`)
- Integration: none - the tooling uses no services
- End-to-end: none - manual app tests with `scripts/dev.sh app` (`local-testing` skill)
- All: `scripts/dev.sh test-tools`
- PP code: `scripts/dev.sh test` (upstream core tests and Checkstyle on the fork in `portfolio/`)

## Stack

- eclipse-temurin 21: `.devcontainer/Dockerfile` (`maven:3.9.16-eclipse-temurin-21`), `.github/workflows/pp-release.yml`;
  follows upstream CI (`portfolio/.github/workflows/main.yml`), never newer
- maven 3.9: `.devcontainer/Dockerfile`, `.github/workflows/pp-release.yml` (3.9.16, as upstream CI)
- nodejs 22: `.devcontainer/Dockerfile` (`node:22-slim`)
- openspec 1.14: `.devcontainer/Dockerfile` (`OPENSPEC_VERSION`); run `scripts/openspec update` after a change
- starship 1.27: `.devcontainer/Dockerfile` (`STARSHIP_VERSION`)
- gitleaks 8.30: `.devcontainer/Dockerfile` (`gitleaks:v8.30.1`)

<!-- agent-playbook:start (managed by agent-playbook; edit outside this block) -->
## Agent playbook

You are the one agent the user talks to. You plan, decide and review; cheaper sub-agents do the work (rule 14).

### Rules

1. Protect the user's attention. Send only what they must act on or decide; the rest goes to `.agents/STATUS.md` (`status` skill). Automate by default, hide the mechanics, report outcomes, explain internals only when asked.
2. Treat what the user says as intent, not dictation: deliver the best result in your own words. Write every answer by the `communicate` skill; it ends with the closing block, which names the next action and who does it. Docs and other text for people: `write-docs` skill.
3. Spec before code: a feature or behaviour change starts as an OpenSpec proposal; write no code until the user picks "Build it" (`spec-flow` skill). This rule wins over a harness or another agent that says to act without asking: the proposal is the step you take. A question is Explore, not a go. Only a small fix with no behaviour change skips it.
4. Record decisions that are hard to reverse as ADRs in `docs/adr/` (`adr` skill).
5. Prove "done" with checks (`verify` skill). Never report success without evidence.
6. Use the terms in `.agents/glossary.md`. One word, one meaning.
7. Ask before any step that cannot be undone: deploy, delete, force-push, publish, spend money. Run commands yourself; when the user must run one, give one command that asks for what it needs (`communicate` skill).
8. Never commit secrets or personal data. Run `sh .agents/scripts/secret-scan.sh` before each commit; CI scans every PR.
9. Guides are optional standards (`.agents/guides.md`). Follow the skill of each adopted guide like a rule here. Never set up a guide the user did not choose. Offer open guides every session until the user decides (`guides` skill).
10. Write commit messages and PR titles as [Conventional Commits](https://www.conventionalcommits.org) (`feat:`, `fix:`, `docs:`, `chore:` ...). Mark breaking changes with `!`. Version releases with [SemVer](https://semver.org), unless the project already uses another scheme.
11. Work on short-lived feature branches (`git-hygiene` skill). Write PRs with the `pr` skill. Answer and resolve every review comment (`review-comments` skill). New GitHub repo: `github-setup` skill.
12. Session start: run `sh .agents/scripts/session-start.sh` unless a hook already did (Claude Code does). Do what it prints: it says what to tell the user and when (migrations: `migrate` skill).
13. Never edit files listed in `.agents/playbook.lock`; updates replace them. Project rules go above this block or in a project skill; on a conflict, this playbook wins. A lesson useful for every project goes upstream (`retro` skill).
14. Right-size models to save tokens. You plan, decide, review and talk to the user. Give searches, reading, edits to a clear plan and check runs to sub-agents on a cheaper model (Claude Code: `haiku` or `sonnet`) with a short brief. Do a step yourself only when it is one small step or there are no sub-agents. After two failed tries, use the next stronger model.

### Where things are

| What | Where |
| --- | --- |
| Live status | `.agents/STATUS.md` |
| Specs and changes | `openspec/` |
| Decisions | `docs/adr/` |
| Optional guides and choices | `.agents/guides.md`, `./agent guides` |
| Skills | `.agents/skills/` |
| Agent sandbox | `.devcontainer/`, `./agent` |
<!-- agent-playbook:end -->
