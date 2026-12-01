# ADR-0014: Identify stitchable endpoints with typed, system-scoped references

- **Status:** Proposed
- **Nature:** New decision

## Context

Stitching currently needs to compare endpoints produced by different source profiles. SQL schema and object names, Java symbols, and application channels have different normalization rules. Comparing display names or applying language-specific rules in the shared stitch phase risks accidental joins and prevents reliable cross-language links.

## Decision

Add a canonical typed reference to each direct-flow endpoint. References include endpoint kind and a required, stable system ID. Source adapters construct and normalize references; shared merge and stitch stages compare canonical references. Labels and source-language spellings remain separate metadata.

The proposed form is `urn:fd:<kind>:<system-id>:<namespace>:<path>`. The initial kinds and normalization rules are documented in the [language-neutral stitching schema](../lineage-pipelines/generic/stitching-schema.md). Roll out additively beside existing endpoint attributes, then migrate stitching and consumers before removing legacy attributes.

## Rationale

- Endpoint kind prevents a table from accidentally matching a class or channel with the same label.
- System-scoped identity avoids collisions between applications and remains stable when repositories move.
- Source-specific canonicalization keeps SQL dialect rules and Java case sensitivity out of the shared stitch implementation.
- Explicit equality matches the evidence-first rule in [ADR-0008](0008-derive-from-evidence-without-inference.md).

## Current realization

**Not yet realized end to end.** Current direct-flow artifacts use language-specific attributes and identifiers. SQL direct flows carry schema and endpoint names; Java direct flows carry Java endpoint strings. The stitch stylesheet has language-specific endpoint handling and currently restricts some SQL stitching to matching schemas. Typed `source-ref` / `target-ref` construction, cross-language equality joins, and the migration contract remain proposed.

## Consequences

- Positive: stable cross-language join keys; explicit endpoint types; shared stitch logic can remain language-neutral.
- Negative: all participating adapters must agree on canonicalization; identifiers require a migration and compatibility period.
- Known gap: percent-encoding and delimiter rules need serializer tests, especially for quoted SQL names and unusual Java/package identifiers.

## Alternatives and earlier approaches

- **Join on display names.** Rejected as a design direction because labels are not globally unique or consistently normalized.
- **Keep language-specific comparisons in stitch.** Possible for a small number of adapters, but adds source-language behavior to a shared phase and does not scale cleanly.
- **Use opaque hashes.** Not selected; hashes make diagnostics and manual inspection harder. A stable readable label remains available separately.

## Evidence

- [SQL direct-flow stylesheet](https://github.com/flowdigger/gradle-lineage-plugin/blob/main/pipeline/3.direct-flow/src/main/xsl/direct-flow-sql.xsl)
- [Java direct-flow stylesheet](https://github.com/flowdigger/gradle-lineage-plugin/blob/main/pipeline/3.direct-flow/src/main/xsl/direct-flow-java-merged.xsl)
- [Stitch stylesheet](https://github.com/flowdigger/gradle-lineage-plugin/blob/main/pipeline/6.stitch/src/main/xsl/stitch-lineage.xsl)
- Documentation: [Language-neutral stitching schema](../lineage-pipelines/generic/stitching-schema.md)

## Related decisions

- [ADR-0007](0007-explicit-pipeline-phases.md), [ADR-0008](0008-derive-from-evidence-without-inference.md), [ADR-0009](0009-replaceable-source-adapters.md), [ADR-0012](0012-separate-canonical-knowledge-from-projections.md)
