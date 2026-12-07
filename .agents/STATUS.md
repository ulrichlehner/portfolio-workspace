# Status

<!-- The agent keeps this file current. One row per workstream. Newest change first.
     State: planned | active | blocked | review | done. Remove "done" rows after one week. -->

Updated: 2026-12-07

## Needs you

- Merge the playbook 0.39.2 update PR (`chore/playbook-0.39.2`).
- Review upstream playbook PR ulrichlehner/agent-playbook#170: until it ships, the `devcontainer` check fails on PRs that change `.devcontainer/` (it expects the user `node`; this workspace uses `root`).
- Rebuild the dev container (Node.js 24, gitleaks).
- In Codex, run `/hooks` once and trust the playbook hooks (session start, after push).

## Workstreams

| Workstream | State | Next step | Blocker |
| --- | --- | --- | --- |
| playbook 0.39.2 | review | merge | none |
| devcontainer-check remoteUser (agent-playbook#170) | review | merge upstream, then update here | none |
| nodejs-24 (#6) | done | none | none |
| pin-jdk-21 (#4) | done | none | none |
| ci-test-tools (#5) | done | none | none |

## FYI

- `test` (workspace tooling tests) is a required check since 2026-12-07. PP's tests stay with upstream CI.
- Dependabot no longer updates the `maven` image: JDK and Maven follow upstream CI by hand. Since 0.39.2, auto-merge also holds Docker updates that change a tag suffix.
- Guides: dev-tooling, maintain, testing adopted; ui-design declined; ci-speed open.
- No open OpenSpec changes. Archived changes are in `openspec/changes/archive/`.
