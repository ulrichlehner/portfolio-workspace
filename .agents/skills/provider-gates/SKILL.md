---
name: provider-gates
description: Decisions and gates for Portfolio Lens data providers in the PP fork - publication scope, local storage, Eulerpool assumptions, what stays unverified. Use before any work that stores, displays, distributes or publishes provider data.
---

# Portfolio Lens provider gates

Publication-scope update confirmed by the user on 2026-10-25: experimental
source-only pushes to the user's public PP development fork are authorized with
a prominent notice that this is not an official PP release, permissions and data
completeness remain unverified, and users must independently ensure compliance
with applicable provider terms/account entitlements. This is risk acceptance for
the development fork, not verified rights or a legally assured transfer of
responsibility. It supersedes the blanket source-publication gate below only for
that fork. Credentials, private data and provider payloads are never distributed.
Update by the user on 2026-10-28: downloadable personal-use builds of the
development fork (for example GitHub releases with an app version suffix) are
allowed. Each release carries the same notice: unofficial, not supported by the
PP maintainers, provider permissions and data completeness unverified, use at
your own risk.
Formal verification is deferred by the user's decision on 2026-10-26: provider use
is assumed acceptable for the development fork until further notice, with the
residual risk accepted by the user, and that assumption must not block completion.
It is not a verified grant. Official upstream integration and official binary releases still
require explicit sign-off by the user and the maintainers; upstream PR
authorization is separate. Task 1.3 data validation continues independently.

Local storage decision by the user on 2026-10-27: provider data (compositions,
company profiles, revenue regions) shall be stored on disk on the user's own
machine. PP implements this as an explicit per-account confirmation in the
provider settings ("my plan allows local storage"); once confirmed, the
account's policy counts as permitted and the existing opt-out preference
applies. The user accepts the residual risk for their account; this is not a
verified grant and does not cover distributing payloads. It supersedes the
statements below that keep real-data persistence disabled. Public data under an
open license (GLEIF LEI records, CC0) may be stored without such confirmation.

The repository checklist and public Eulerpool permission review are recorded in
`openspec/changes/archive/2026-10-26-automatic-portfolio-xray/provider-gates.md` (2026-10-23).
Free desktop cache retention and distribution of an adapter using individual
keys remain unverified. The user confirmed a development-only assumption of Eulerpool
runtime/display and adapter distribution permission on 2026-10-23. Implementation
and local development may proceed under that assumption; it is not verified
permission. The task 6.3 pre-publish checklist must verify runtime/display,
source/binary distribution, attribution/other obligations and optional retention
before publication. Real-data disk persistence stays disabled until permission
and retention are verified. Persistent caching is an opt-out preference per
provider/account, defaulting on where permitted. Effective disk persistence
requires both user preference and verified provider policy/retention. If disabled,
prohibited or unverified, use permitted session-only analysis with the same
calculations and disclose restart/offline limitations. Remove affected disk data
and prevent pending jobs from recreating it when persistence is withdrawn.
Other providers' modes/settings remain independent. Generic storage contracts,
synthetic providers and calculations can be implemented before permission is
settled; real provider payloads must not be persisted until approved. Session-only
release still requires runtime/display/distribution and data-quality gates.
Provider contact requires explicit user authorization; questions remain unsent.
