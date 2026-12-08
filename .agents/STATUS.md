# Status

<!-- The agent keeps this file current. One row per workstream. Newest change first.
     State: planned | active | blocked | review | done. Remove "done" rows after one week. -->

Updated: 2026-12-07

## Needs you

- Merge the playbook 0.39.4 update PR (#8).
- Rebuild the dev container (Node.js 24, gitleaks).
- In Codex, run `/hooks` once and trust the playbook hooks (session start, after push).
- Run the playbook installer once by hand to update the skipped workflow files.
- In Codex, run /hooks once and trust the playbook hooks, so session start and after-push run.

## Workstreams

| Workstream | State | Next step | Blocker |
| --- | --- | --- | --- |
| playbook 0.39.4 (#8) | review | merge | none |
| nodejs-24 (#6) | done | none | none |
| pin-jdk-21 (#4) | done | none | none |
| ci-test-tools (#5) | done | none | none |

## FYI

- `test` (workspace tooling tests) is a required check since 2026-12-07. PP's tests stay with upstream CI.
- Dependabot no longer updates the `maven` image: JDK and Maven follow upstream CI by hand. Since 0.39.2, auto-merge also holds Docker updates that change a tag suffix.
- Guides: dev-tooling, maintain, testing adopted; ui-design declined; ci-speed open.
- No open OpenSpec changes. Archived changes are in `openspec/changes/archive/`.
