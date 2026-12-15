# Artisan Journey — engineering best practices

Mandatory living local conventions, adapted from the reusable experience of Names in Red. Apply with [root instructions](../AGENTS.md), [shared standards](standards/AGENTS.md), [field notes](standards/FIELD_NOTES.md), [product vision](PRODUCT_VISION.md) and [validation](forever-validation.md). No Artisan Journey implementation or native-client findings have been validated yet.

## Native-first design
Inspect the matching Forever client source/API before implementing any Blizzard-like UI or behavior. Trace templates, inheritance, mixins, handlers, permissions, native cache/pool effects, loading context, authored dimensions, anchors, typography, atlases, masks, draw layers, input states, tooltips, sounds and lifecycle. Record exact source/version/symbol and compare actual UI in client. Prefer direct safe reuse, then minimal addon-owned native-art fallback. Template registration or a successful pcall does not prove permission or taint safety. Do not copy PvP-specific designs or pretend mock rendering is client validation. Reuse shared components and canonical data projections, parameterize true differences, search for duplicates before creating new helpers; avoid speculative frameworks or unrelated refactors.

## Evidence, data and localization
Separate source/API evidence, mocks, observed live behavior and assumptions; record build, reproduction and limitations in validation notes. Treat absent, unknown, restricted and verified zero distinctly. Capability-check APIs, protected frames and secret values/tables before reading, comparing, iterating or serializing; no bypasses or invented data. Preserve provenance, IDs and user records; test migrations, reload, duplicate/out-of-order events, missing data and ambiguous transactions. Separate canonical storage from derived presentation. Use scoped events and cleanup rather than perpetual polling. Keep private captures out of GitHub; use minimal anonymized fixtures after review. Localize every visible string in the same PR, cover shared-standard locales, verify keys/placeholders, expansion and real-client appearance as applicable.

## Tests, previews and releases
Build behavioral and negative regression tests, not only code-shape snapshots. Cover the exact observed failure and adjacent cases, idempotency, disabled/unknown paths and upgrade preservation. Run applicable local Lua 5.1 syntax, manifest, localization, regression and package checks; report what ran and what could not run. Under the owner-approved temporary CI deferral in root AGENTS.md, CI/required Checks setup is not a prototype delivery or merge prerequisite. Do not claim absent CI passed; retain existing protections and local review/testing. Preview the actual PR head with an identifiable revision in the package, no nested ZIP and no debug/example data mixed into personal records. Verify exact artifact/head provenance; report check results and real-client limitations separately. Stable release only by explicit owner authorization; version/tag/ZIP integrity and publication verification are distinct from merge. Public distribution is out of initial scope.

## Required pre-PR and pre-merge review
- Read applicable product/technical docs and pinned standards; compare the actual diff with agreed scope and acceptance criteria.
- Verify native source/reference, safe reuse or documented fallback; inspect geometry, localization, input ownership and all affected consumers.
- Review data provenance, persistence, lifecycle, errors, deduplication, privacy and negative cases; run applicable tests and package checks.
- Report exact revision, CI status (including not configured), preview links or manual install instructions, local test results, client evidence and outstanding risks; distinguish mock/source/live verification.
- Reconcile durable engineering corrections and evidence in the same PR, or state no new convention. Escalate product changes to CEO/PM; do not rewrite product docs.
- Repeat on final head, confirm owner acceptance/authorization as applicable, and verify squash merge reached main. Do not substitute green CI for client acceptance.

Project-specific conventions will be added from verified implementation and owner corrections, not imported blindly from another addon.
