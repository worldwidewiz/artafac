# Artafac

**The system and UI template for portable, agent-first artwork artifacts.**

Artafac defines the artifact model, user-facing presentation patterns, schemas, reference tooling, and conformance expectations. It is designed to work independently of any particular website, model provider, hosting company, or database.

## Repository roles

- **[artafac](https://github.com/worldwidewiz/artafac)** — the system and UI template: specification, schemas, reference implementation, validation, documentation, and reusable presentation.
- **[artafac-ast](https://github.com/worldwidewiz/artafac-ast)** — general placeholder assets (AST) used only as needed to design, build, and test the UI. These are fixtures, not the artist's real content or a canonical media library.
- **artafac-tja** — planned private TJArt working repository, forked from the template as the starting point for real content. Its artifact records will reference media by links/locations; the repository is not intended to become a media-binary store.

The public repositories provide reusable system and UI-building material. The private fork is where the artist can develop the actual collection without exposing unpublished work.

## Core principles

1. **Portable by default.** No mandatory service, database, hosting provider, or AI vendor.
2. **Progressive complexity.** A minimal artifact remains valid; richer media and context can be added progressively.
3. **Preserve originals.** Source media and artist-authored content are never silently replaced by generated material.
4. **Clear provenance.** Artist-authored, imported, and agent-generated content must be distinguishable.
5. **Human authority.** Agent suggestions remain reviewable and do not become artist intent without approval.
6. **Interoperability.** Independent implementations should validate and exchange artifacts consistently.
7. **Capture before curation.** Ingestion should be fast; sorting and enrichment can happen progressively.
8. **Separate structure from storage.** Artifact records reference media locations; media storage can change without changing the artifact's identity.
9. **Mobile-data-first (MDF™).** Responsive web design is assumed. MDF governs how much data is transferred, when, and to which device. It is a delivery and resource-management requirement, not a layout rule. See the [Mobile Data First project](https://github.com/worldwidewiz/mobile-data-first).

## Mobile-data-first (MDF™)

Artafac must account for people opening the same artwork across multiple devices and network conditions, often on metered or limited mobile data.

- **Progressive perception.** Show useful visual feedback early. Progressive JPEG is encouraged where appropriate; modern formats and media-specific alternatives are welcome when they improve delivery.
- **Right-sized variants.** Provide appropriately sized previews and renditions. Do not send original-resolution media to a small screen by default.
- **Intentional escalation.** Load thumbnails/previews first. Defer large images, video, audio, and downloadable originals until needed or explicitly requested.
- **No surprise transfers.** Avoid autoplay, eager prefetching, and background downloads of large assets. Make expensive actions clear to the user.
- **Cross-device awareness.** A phone, tablet, and desktop may request different renditions of the same asset. Device-specific delivery must not create different artifact identities or duplicate canonical content.
- **Cache and resume intelligently.** Use standard HTTP caching and validators, support resumable delivery where practical, and avoid downloading unchanged resources again.
- **Respect constrained connections.** Adapt to available network signals and user preferences where possible, while remaining functional when those signals are missing or unreliable.
- **Preserve access to originals.** Efficient previews must not replace or degrade the canonical source. Full-resolution access remains available when requested.

MDF acceptance testing should record transfer size and request behavior, not merely whether a page looks responsive. Test first visits and repeat visits across phone/tablet/desktop profiles, constrained connections, interrupted transfers, and explicit full-resolution requests.

## Initial development priorities

- Formalize the Level 0–2 artifact model.
- Define stable IDs, versioning, media references, provenance, rights, and annotations.
- Publish JSON Schemas and deterministic validation rules.
- Build a Python reference validator and conformance fixtures.
- Define the reusable UI template and independent consumer behavior.
- Test capture, review, export, and round-trip workflows, including incomplete and ambiguous inputs.
- Define MDF media renditions, delivery budgets, cache behavior, and multi-device acceptance tests.

## Status

Early development. Repository contents are not a stable release until a versioned specification and conformance suite are published.

## Licensing and rights

License selection is pending. Public repository visibility does not grant rights to reuse any artwork or media. Artwork and media rights must be explicit and independently recorded.
