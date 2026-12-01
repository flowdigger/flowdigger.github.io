# ADR-0015: Use a type-based, field-sensitive, object-insensitive Java model

- **Status:** Proposed
- **Nature:** New decision

## Context

Java object identity can make dataflow analysis expensive. Allocation-site or context-sensitive models distinguish many instances and call contexts, but require more resolution and can grow rapidly. A class-only model is cheaper but loses state distinctions between fields.

## Decision

For the proposed Java lineage profile, use a type-based, field-sensitive, object-insensitive model. An instance field is identified by its declaring type and field name; distinct objects of that type share the abstract field. Keep static fields distinct, and model methods as transfer functions over parameters, receiver state, return values, and calls.

This is a deliberate over-approximation, not a claim that all runtime instances share state. Mark merged precision in provenance where supported. Do not silently interpret an unresolved call as a passthrough.

## Rationale

- Field sensitivity preserves distinctions such as `Customer.name` versus `Customer.address`.
- Object insensitivity controls graph size and gives stable identities across source files.
- The approximation is explicit and compatible with the evidence-first policy: it merges known field identities but does not invent unknown method behavior.
- Per-method summaries can be composed across call edges without requiring allocation-site identities.

## Current realization

**Proposed; not yet consistently realized.** Existing Java stylesheets extract class, field, local-variable, call, and value-flow facts. Some receiver-field references retain receiver-specific information. Moving to a common type-based field identity changes that precision and requires updated fixtures and provenance. It must be implemented incrementally without regressing current Java value-flow tests.

## Consequences

- Positive: bounded graph growth, deterministic field identities, and practical cross-method composition.
- Negative: two instances of the same type can be conflated, producing coarse or over-approximated paths.
- Known gap: precision labels and the exact boundary between static, instance, collection-content, and unresolved fields need validation tests.

## Alternatives and earlier approaches

- **Allocation-site-sensitive objects.** More precise for multiple DTO instances, but increases state space and requires reliable allocation/call resolution. Not selected for v1.
- **Declared-type-only objects and fields.** Simpler, but would merge distinct fields and lose useful state distinctions. Not selected.
- **Context-sensitive call strings.** Could refine selected paths but adds complexity; not part of the initial model.

## Evidence

- [Java value observation stylesheet](https://github.com/flowdigger/gradle-lineage-plugin/blob/main/pipeline/2.observe/src/main/xsl/java/java-values-extract.xsl)
- [Java direct-flow stylesheet](https://github.com/flowdigger/gradle-lineage-plugin/blob/main/pipeline/3.direct-flow/src/main/xsl/java-values-direct-flow.xsl)
- [Java lineage tests](https://github.com/flowdigger/gradle-lineage-plugin/tree/main/src/test/groovy/org/flowdigger/gradle/lineage)
- Documentation: [Java lineage pipeline](../lineage-pipelines/java/index.md)

## Related decisions

- [ADR-0008](0008-derive-from-evidence-without-inference.md), [ADR-0009](0009-replaceable-source-adapters.md), [ADR-0011](0011-preserve-provenance.md), [ADR-0014](0014-typed-stitching-references.md)
