# Artafac

**A portable, agent-first format for artworks and their associated media, context, and provenance.**

Artafac treats an artwork as a portable artifact: a stable identity with structured metadata and references to one or more media resources. An artifact can be minimal or richly documented, while remaining usable by people, software, and independent AI agents.

## Project goals

- Keep artwork records portable and independent of any website, platform, or model provider.
- Support progressive enrichment, from a simple image and date to richer media and contextual material.
- Preserve original media and artist-authored content.
- Distinguish artist-authored material from agent-generated suggestions and annotations.
- Make validation, exchange, and round-trip behavior deterministic.
- Keep capture and review friction low.

## Repositories

- **artafac** — the open specification, schemas, reference implementation, documentation, and conformance tests.
- **artafac-ast** — companion repository. Its precise scope and naming will be documented here once confirmed; no artwork or private source media should be added until its visibility and rights are reviewed.

## Current status

Early development. The initial milestone is to audit the existing design decisions, formalize the artifact identity and Level 0–2 model, and establish fixtures and deterministic validation.

Nothing in this repository should be treated as a stable release until a versioned specification and conformance suite are published.

## Design principles

1. **Portable by default.** No mandatory service, database, hosting provider, or AI vendor.
2. **Progressive complexity.** A minimal artifact remains valid; richer features are additive.
3. **Preserve provenance.** Never silently replace source media or artist-authored content with generated material.
4. **Human authority.** Agent output is clearly identified and reviewable.
5. **Interoperability over convenience.** Independent implementations should produce compatible results.
6. **Capture before curation.** Ingestion should be fast; sorting and enrichment can happen progressively.

## Development

The initial implementation is being designed around JSON metadata, JSON Schema, a Python reference validator, and automated conformance tests. These are implementation choices, not requirements that every consumer use Python or JSON internally.

## License

License selection is pending. Do not assume that repository visibility grants rights to reuse any artwork, media, or contributed material.
