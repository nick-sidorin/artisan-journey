# Artisan Journey — project context and handoff

**Checkpoint: December 15, 2026.** Read the [Product Vision](docs/PRODUCT_VISION.md) as the initial product source of truth and [AGENTS.md](AGENTS.md) before working. Verify live GitHub state on each handoff; this is a compact checkpoint, not a transcript.

## Product baseline

Artisan Journey is a personal Forever journal for profession progression, recipe collection, personal goals and trade, with planned data exchange with ChatGPT and possible longer-term broader adventures. The initial vision already contains the roadmap, scope, risks, proposed first engineering iteration and acceptance scenarios. Preserve it; do not create competing requirements. Initial scope excludes public release and automated gameplay. See the vision for the complete product direction. No API/provider, trade tracking or catalog completeness has been established by this bootstrap.

## Team and workflow

Owner = CEO and final product authority; ChatGPT = PM and critical product partner, independently maintains product docs and reviews engineering; Codex = Software Engineer, owns implementation and technical docs. Discuss in Russian; repository in English. Discuss → document agreed decisions → prepare Russian Codex prompt → owner sends → implementation PR and applicable local checks → PM review → owner tests actual client → authorized squash merge and verify main → separately authorized release. New UI follows native-first, localization, evidence and shared-component principles. See root instructions and pinned standards for gates. Private ChatGPT working memory is separate from GitHub.

## Current status and next action

The existing Product Vision is preserved unchanged; the workflow imports the same pinned shared standards as Names in Red (0.1.2). On December 15, 2026 the owner deferred CI, required Checks and related setup until a later decision, explicitly authorized merging the documentation bootstrap without CI, and confirmed the first prototype prompt was sent to Codex. Apply local checks where available, exact-head review, owner live acceptance and authorized squash merges; disclose missing CI. No settings/protection changes or public distribution are authorized.

## Active engineering task — 0.1.0 technical prototype

The sent task matches Product Vision section 14: investigate native Forever profession APIs (including C_TradeSkillUI.GetRecipeInfo/GetRecipeSchematic, enumeration and learned/update events) without unnecessary native filter changes; investigate LibProfessionDB first and foreverdb.net/developers, wago.tools and ExcEssIv3/profit as alternatives, verify coverage and licenses, keep a replaceable catalog provider. Use stable profession and recipe spell IDs; localized name/icon/category/skill/reagents, learned status distinct from availability, sources and provenance/confidence; distinguish unknown from unlearned. Version SavedVariables, separate catalog from character progress, support multiple characters and full names. Minimal /aj diagnostic window: detected professions, catalog totals and learned/unlearned/unknown counts, Enchanting list, rescan, JSON export. Architecture must allow other professions. No fabricated data, final UI, personal roadmap, trade, game journal or addon integrations. Report research, implementation and precise live-client test scenarios. No API/provider or implementation is yet verified; review the resulting PR and test in Forever before runtime acceptance. No second engineering assignment or release authorized.
