# Status

<!-- The agent keeps this file current. One row per workstream. Newest change first.
     State: planned | active | blocked | review | done. Remove "done" rows after one week. -->

Updated: 2026-12-07

## Needs you

- Review and merge the playbook update PR (`chore/adopt-agent-playbook`, playbook 0.39.1).
- Node.js 22 reaches end of life on 2027-04-30 (`maintain` guide). Pick when to upgrade the dev image to Node.js 24.
- Decide on a CI `test` job: `scripts/dev.sh test-tools` can run on PRs without the fork; core tests need the fork and a full Maven build.
- In Codex, run `/hooks` once and trust the playbook hooks (session start, after push).

## Workstreams

| Workstream | State | Next step | Blocker |
| --- | --- | --- | --- |
| update-agent-playbook | review | merge the PR | none |

## FYI

- GitHub settings applied 2026-12-07: squash-only, ruleset on `main`, required checks dependencies, playbook-files, secrets, pr-text; Dependabot alerts, secret scanning, CodeQL.
- Guides: dev-tooling, maintain, testing adopted; ui-design declined; ci-speed open.
- No open OpenSpec changes. Archived changes are in `openspec/changes/archive/`.
