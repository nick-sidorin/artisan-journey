# Artisan Journey — project context and handoff

**Checkpoint: December 15, 2026.** Read the [Product Vision](docs/PRODUCT_VISION.md) as the initial product source of truth and [AGENTS.md](AGENTS.md) before working. Verify live GitHub state on each handoff; this is a compact checkpoint, not a transcript.

## Product baseline

Artisan Journey is a personal Forever journal for profession progression, recipe collection, personal goals and trade, with planned data exchange with ChatGPT and possible longer-term broader adventures. The initial vision already contains the roadmap, scope, risks, proposed first engineering iteration and acceptance scenarios. Preserve it; do not create competing requirements. Initial scope excludes public release and automated gameplay. See the vision for the complete product direction. No API/provider, trade tracking or catalog completeness has been established by this bootstrap.

## Team and workflow

Owner = CEO and final product authority; ChatGPT = PM and critical product partner, independently maintains product docs and reviews engineering; Codex = Software Engineer, owns implementation and technical docs. Discuss in Russian; repository in English. Discuss → document agreed decisions → prepare Russian Codex prompt → owner sends → implementation PR and checks → PM review → owner tests actual client → authorized squash merge and verify main → separately authorized release. New UI follows native-first, localization, evidence and shared-component principles. See root instructions and pinned standards for gates. Private ChatGPT working memory is separate from GitHub.

## Current status and next action

Existing Product Vision is preserved unchanged. This bootstrap establishes workflow documentation and imports the same pinned shared standards as Names in Red (0.1.2). No runtime, CI, branch-settings changes, release, or Codex assignment is part of this bootstrap. The intended engineering gates (scripts/check.sh, Checks, exact-head preview, squash-only settings and protected main) require setup/verification; do not describe them as active yet. Next: CEO/PM continue discussion of the existing vision and agree the first engineering task, including necessary repository infrastructure, before sending Codex a prompt. No new product scope is approved here.
