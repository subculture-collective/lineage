# Agent Instructions

This repository is an Arkhiv consumer with a React/TypeScript frontend, the
published `@subcult/archive-viewer` kit, a shared Arkhiv Go engine image and
PostgreSQL. It contains no independent Go backend, catalog schema or metadata worker.

## Boundaries

Backend changes belong in `subculture-collective/arkhiv`. This consumer uses the
versioned HTTP API and immutable engine pin in `deploy/archive-core.env`; the
matching receipt is `deploy/core-release.json`. Viewer dependencies and receipt
remain independent. Register both lanes in Arkhiv's consumer registry so its
release workflow proposes upgrades alongside siblings. Do not use floating tags
for releases or copy backend source into this repository.

Metadata is always imported into the engine's database. Source snapshots,
normalization provenance and editorial corrections remain independent. Re-imports
must preserve corrections. Media acquisition is a separate operator workflow;
metadata workers never fetch audio. Playback uses engine-resolved, reviewed files.

Core 0.4.11 supplies source-catalog module 1, source-discovery module 1,
source-artist-photos module 1, source-artist-media module 1, batch playback
reviews and nested source audio. Viewer 0.4.13 validates the resulting URLs. Use the pinned engine for
normal development. `docker-compose.core-dev.yml` optionally builds the actual
core from a canonical Arkhiv checkout for shared-engine changes. The frontend
and dependency checks require compatible module versions.

The frontend owns its composition and design. The product is Lineage and its
J-Card design system is documented in `docs/reference/brand.md` (ADR 0002). Use
its tokens in `web/src/styles.css` and copy constants in `web/src/brand.ts`
rather than literal colors or strings. Use the kit for shared behavior rather
than copying its hooks or controls. Curated artist image references belong in
`web/src/artist-images.ts`, with source and rights provenance; keep them independent
of recording source metadata. Recording artwork uses the retained inventory and
excludes private files and generated audio visualizations.

## Priorities

1. Keep the consumer runnable and minimal.
2. Preserve Open Pilot issue and PR templates.
3. Keep caches, credentials, snapshots, audio and runtime data out of Git.
4. Update this file and README when conventions change.

## Verification

Run `make verify`. It checks the consumer's dependencies, types, lint, tests,
build, Compose configuration, issue templates and dependency pin consistency.
Run the shared engine's required gates in its own repository for backend changes.
Passing consumer checks does not prove a published engine contains an unreleased
module or that every source recording is playable.

Draft issue forms do not approve pickup. Apply `ready-for-agent` and `agent:queued`
only after reviewing scope and verification, or use the reviewed ready-for-pickup
form. Treat `ready-for-agent` alone and assignment to `open-pilot` as pickup approval
when enabled. `make typecheck` does not emit application files.

Artist/date discovery requires the adopted `source_discovery` module-1 capability.
Preserve the published pins and the runtime capability guard. Artist enrichment sources stay independent of recording metadata, and all
date/artist views must honor source-catalog exclusions.

## Frontend delivery

The GitHub Actions `Deploy` workflow deploys the frontend from main; pull requests
are verified by `PR CI`. The Gitea `template-check` workflow only verifies.
Use docs/automatic-frontend-deployment.md for its scoped production-server profile and rollback.
Shared-engine deployments use a separate receiver key and a validated long-running
backup before migration. See docs/core-deployment.md. Metadata workers, media
review and acquisition remain separate operator workflows.

Keep the Grateful Dead's statement and the removal contact visible. Link to subcult.tv,
never to Patreon or the support page: the statement rules out commercial gain. The
Internet Archive donation link is fine, because none of that money goes to SUBCULT.
