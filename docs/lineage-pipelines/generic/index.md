# Generic lineage pipeline

This chapter describes the shared pipeline contract and the boundary between language-specific analysis and language-neutral lineage. The nine-phase lifecycle is implemented in Flowdigger; the Java design described here is an extension proposal, not a claim that every phase already supports it.

## Pipeline contract

Phases 1–5 interpret source-specific evidence. Each profile may use its own parser and observation rules, but should emit validated direct-flow records that can be merged without losing source identity, evidence, or provenance.

| Phase | Name | Responsibility | Contract |
|---|---|---|---|
| 1 | Parse | Parse source text with a language-appropriate parser. | Structured syntax, normally XIR/AST output, retains source locations. |
| 2 | Observe | Extract declarations, references, calls, configuration, and other facts from syntax and supplied models. | Explicit observations with source identity and provenance. |
| 3 | Direct flow | Derive local source-to-target dependencies from observed evidence. | Local flows; do not guess missing relationships. |
| 4 | Validate direct flow | Check phase-3 output against its contract. | Invalid direct flows fail validation or remain explicit diagnostics. |
| 5 | Merge | Combine compatible direct-flow artifacts and build indexes. | A unified, indexed direct-flow set; merge does not invent semantic relations. |

The shared lifecycle continues after merge:

| Phase | Name | Responsibility |
|---|---|---|
| 6 | Stitch | Connect compatible local flows across sources or components using explicit declarations and canonical endpoint identity. |
| 7 | Validate lineage | Validate the integrated lineage result. |
| 8 | Export | Project canonical results into consumer formats. |
| 9 | Publish | Package and distribute generated artifacts. |

This boundary follows [ADR-0007](../../adr/0007-explicit-pipeline-phases.md): phases 1–5 are profile-specific; phases 6–9 are shared. Source adapters remain replaceable ([ADR-0009](../../adr/0009-replaceable-source-adapters.md)), and relations remain evidence-based ([ADR-0008](../../adr/0008-derive-from-evidence-without-inference.md)).

## What “generic” means

Generic does not mean forcing every language into one parser or one set of semantic rules. It means giving each source adapter a stable contract:

- Keep parsing and language-specific observations close to their source grammar.
- Represent direct flows using common concepts such as endpoint, relation kind, evidence, and provenance.
- Keep merge, validation boundaries, stitching, and exports reusable.
- Make framework-specific behavior configurable where it can be expressed as explicit rules.
- Preserve unresolved or unsupported cases as visible diagnostics rather than silently dropping them or fabricating flows.

For Java, the intended design builds per-method summaries in phase 3, then composes them across method calls during phase 5. For PL/SQL, phase 2 observes procedures, calls, views, and table references; later steps derive direct flows and supporting indexes. See [PL/SQL](../plsql/index.md) and [Java](../java/index.md).

## Language-neutral stitching

Language-specific names are not reliable cross-language join keys. The proposed contract adds typed, system-scoped endpoint references to direct flows. The stitch phase can then join only matching canonical references, without interpreting Java or SQL naming conventions itself.

The schema is a draft and is not yet the format emitted by all pipeline stages. It is intended to evolve additively alongside existing attributes. See [Language-neutral stitching schema](stitching-schema.md) and [ADR-0014](../../adr/0014-typed-stitching-references.md).

## Extension checklist

When adding a language or framework:

1. Identify parser output and retain source locations.
2. Define observed entities and the evidence that supports each one.
3. Define local direct-flow rules and how unsupported constructs are reported.
4. Validate the output contract before merge.
5. Add fixtures for expected flows and explicit gaps.
6. Confirm that canonical endpoint identity and provenance survive merge and stitch.

## Related

- [Derivation lifecycle](../../core-concepts/derivation-lifecycle.md)
- [Architecture map](../../lineage/index.md)
- [ADR-0007: Nine pipeline phases](../../adr/0007-explicit-pipeline-phases.md)
- [ADR-0014: Typed stitching references](../../adr/0014-typed-stitching-references.md)
