# Dev container

The dev container is optional. It is for working in VS Code.
Choose "Dev Containers: Reopen in Container" to build `.devcontainer/`.
It installs the extensions there: Java, Eclipse PDE, Maven, XML, YAML, GitLens, GitHub, Claude Code, Codex and others.

## What it gives you

- The workspace is mounted at its host path, and the host's Docker socket is shared.
  So `scripts/dev.sh` works inside the container too.
- `mvn` and `openspec` also run directly in its terminal.
- `scripts/dev.sh run-app` works only on the host, because it starts the macOS app.
- Shell: zsh with Oh My Zsh and a Starship prompt (git status, Java version, command duration).
  History survives rebuilds. Suggestions, syntax highlighting, fzf and completions for git, gh, docker, mvn and openspec are included.
- gh, Claude Code and Codex keep their logins in shared volumes:
  `devcontainer-gh-config`, `devcontainer-claude-config` and `devcontainer-codex-config`.

## Rules

- Never enable format on save. Upstream formats with the Eclipse settings in each bundle's `.settings/`.
  PDF extractors are aligned by hand (see `.vscode/settings.json`).
- Java autobuild stays off (`java.autobuild.enabled` in `.vscode/settings.json`).
  The Java language server imports the fork through m2e and uses each bundle's `target/classes` as output folder.
  Its background build deletes those classes while `scripts/dev.sh` compiles into them.
  That produced incomplete bundles and jars without any error message.
  So building is an explicit action. Editing and navigation still work.
- The same import adds the m2e builder, nature and language server filters to the tracked `*/.project` files.
  These changes are tooling artifacts. Never commit them.
  If they reappear, restore them in `portfolio/` before a commit: `git checkout -- '**/.project'`.
