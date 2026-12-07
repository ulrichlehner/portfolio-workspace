# Status

<!-- The agent keeps this file current. One row per workstream. Newest change first.
     State: planned | active | blocked | review | done. Remove "done" rows after one week. -->

Updated: 2026-12-07

## Needs you

- Merge #6 (dev image on Node.js 24), then rebuild the dev container.
- Review upstream playbook PR ulrichlehner/agent-playbook#165 (testing guide scope).
- In Codex, run `/hooks` once and trust the playbook hooks (session start, after push).

## Workstreams

| Workstream | State | Next step | Blocker |
| --- | --- | --- | --- |
| nodejs-24 (#6) | review | merge, rebuild dev container | none |
| playbook testing scope (agent-playbook#165) | review | merge upstream | none |
| pin-jdk-21 (#4) | done | none | none |
| ci-test-tools (#5) | done | none | none |

## FYI

- `test` (workspace tooling tests) is a required check since 2026-12-07. PP's tests stay with upstream CI.
- Dependabot no longer updates the `maven` image: JDK and Maven follow upstream CI by hand.
- Guides: dev-tooling, maintain, testing adopted; ui-design declined; ci-speed open.
- No open OpenSpec changes. Archived changes are in `openspec/changes/archive/`.
