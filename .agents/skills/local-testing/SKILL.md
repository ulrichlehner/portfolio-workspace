---
name: local-testing
description: Manual tests of a local PP build - building and starting the app, the OAuth registration rule, the managed WebDAV copy and private test data. Use before building, launching or testing the app with real data.
---

# Manual testing with a local build

| Task | Command |
| :--- | :--- |
| macOS app with bundled Java | `scripts/dev.sh app` |
| Start that app with its own workspace | `scripts/dev.sh run-app` |
| Refresh and open a private WebDAV copy | `scripts/dev.sh run-app --webdav-copy` |
| Explicitly open retained data offline | `scripts/dev.sh run-app --webdav-copy --offline` |
| Keep / recover a local generation | `scripts/dev.sh keep-data` / `scripts/dev.sh recover-data` |
| Explicitly remove managed private test data | `scripts/dev.sh clean-data` |

1. `scripts/dev.sh app` builds the macOS app with a bundled Java runtime (no Java on the host needed).
2. `scripts/dev.sh run-app` starts it with its own workspace in `scratch/`, so the installed PP and its settings stay untouched.
3. Test only with a copy of the user's portfolio file. Afterwards quit the app and run `scripts/dev.sh clean`.

PP's OAuth client registration (`name/abuchen/portfolio/oauth/impl/config.json`) is
deliberately absent from the source: it is gitignored, and only the signed official
release embeds it (the `pom.xml` checksum check runs only with `jarsigner.skip=false`).
Never commit it, copy it into `portfolio/`, package it into a fork build or publish it.
`scripts/dev.sh oauth-config` extracts a verified copy to `scratch/pp-dev-secrets/`,
and the app reads only its path via `-Dportfolio.oauth.configFile`. The fork release
workflow asserts that no registration is shipped.

The managed WebDAV workflow is documented in `docs/local-testing.md`. Its private
configuration is `scratch/pp-dev-secrets/webdav.json` (mode 600); it requires
confirmed server-side read-only access. Never put its contents in chat or Git.
The downloader runs only in Docker, uses verified HTTPS without redirects and
implements no remote writes. The app receives only a separate local copy.

Build manifests in `scratch/pp-dev-build/` identify the PP revision, dirty state,
source-content fingerprint, architecture and packaged app. A stale or missing
build must be rebuilt. A native kernel lock protects builds, launches, refresh
and cleanup throughout the app's lifetime. Quit the app before those operations.
Managed launches use a private resource-only Eclipse startup bundle and a fresh
development workspace to open the exact local portfolio without PP code changes.

Generations in `scratch/pp-dev-data/` retain an untouched baseline and a writable
development copy with adjacent settings/backups. Successful refresh preserves the
previous generation; `keep-data` prevents older experiments from being pruned.
Ordinary `clean` preserves generations. Use `clean-data` explicitly after private
testing; it removes only managed data and leaves unrelated scratch files and the
private configuration alone. Workspace tooling never goes into upstream PP.
Periodic remote saves by other applications are expected. A coherent local
snapshot is sufficient; later remote changes do not invalidate or replace a
running test copy, and remote downloads need not have equal digests.

The full workflow is in `docs/local-testing.md`.
