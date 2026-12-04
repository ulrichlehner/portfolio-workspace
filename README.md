# portfolio-workspace

Workspace for contributing to [Portfolio Performance](https://github.com/portfolio-performance/portfolio) from a fork.
It has a Docker-only dev environment and the rules for AI coding agents.
The fork stays free of these files, so none of them can end up in an upstream PR.

## Start

Requirements on the host: git and Docker. No Java or Maven.

```bash
git clone git@github.com:ulrichlehner/portfolio-workspace.git
cd portfolio-workspace
./bootstrap.sh
```

`bootstrap.sh` clones the fork into `portfolio/` and adds the upstream remote.
To use your own fork: `FORK_URL=git@github.com:<you>/portfolio.git ./bootstrap.sh`.

## Use

- Run `scripts/dev.sh` without arguments for the list of commands, for example `scripts/dev.sh test FinTechGroupBankPDFExtractorTest`.
- Or open the folder in VS Code with "Dev Containers: Reopen in Container" ([details](docs/dev-container.md)).
- Plan features with [OpenSpec](https://openspec.dev) in `openspec/`. The CLI runs in Docker: `scripts/openspec list`.
- Start an agent (Claude Code, Codex or OpenCode) in this folder, not in `portfolio/`. Use subscription access only, never pay-per-token API keys.
- `./agent` runs an agent in the playbook sandbox. The sandbox has no Docker access, so `scripts/dev.sh` works only in the dev container or on the host.
- Fork-only features reach the fork's `release/fork` branch through a pull request in the fork.
  A tag `x.y.z-fork.N` here builds a fork release with `.github/workflows/pp-release.yml`.

## More

- [AGENTS.md](AGENTS.md): the rules for agents and contributors.
- [docs/local-testing.md](docs/local-testing.md): manual tests with a local build and private data.
- [docs/fund-data-validation.md](docs/fund-data-validation.md): fund data validation.
- [License](LICENSE)
