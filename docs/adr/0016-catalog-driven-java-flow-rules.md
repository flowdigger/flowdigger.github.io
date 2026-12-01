# ADR-0016: Parameterize Java framework flow rules with a mergeable catalog

- **Status:** Proposed
- **Nature:** New decision

## Context

Java frameworks expose sources, sinks, SQL carriers, and pass-through operations through many APIs and annotations. Embedding every framework signature in shared transformation logic makes the Java profile difficult to adapt and forces project-specific behavior into generic code.

## Decision

Provide a built-in flow catalog for common Java APIs and allow consumers to add or replace rules through catalog files. Catalog rules classify methods or annotations and describe their roles, relevant arguments, and endpoint behavior. Catalog input is validated before analysis.

Rule IDs are unique keys. A consumer rule with the same ID replaces its built-in counterpart; duplicate IDs within one catalog fail validation. If multiple rules match a method, equal-priority ambiguity fails validation; explicit priority is required for intentional overlaps. The selected rule ID is retained as provenance.

## Rationale

- Generic framework knowledge can ship once while consumers can describe local APIs.
- Explicit rules keep source/sink classification reviewable and reproducible.
- Duplicate and ambiguous matches should fail clearly rather than depend on document order.
- A catalog provides a replaceable extension point without forking shared XSLT.

## Current realization

**Proposed; not yet implemented as a Java flow catalog.** The lineage plugin has profile and source-set configuration, Java observation/direct-flow stylesheets, and task-level override points. A catalog schema, built-in Java catalog, consumer merge behavior, and configuration DSL are not yet part of the established contract.

## Consequences

- Positive: framework rules can be extended without changing generic analysis; selected rules can be audited through provenance.
- Negative: catalog schema and matching semantics become a versioned API; poor rules can still produce incorrect flows and need fixtures.
- Known gap: exact XML schema, method-pattern syntax, argument binding syntax, and DSL property names remain implementation decisions.

## Alternatives and earlier approaches

- **Hard-code all signatures in XSLT.** Initially simple, but couples framework growth to shared transformations.
- **Consumer stylesheet overrides only.** Flexible, but requires transformation expertise and can duplicate generic behavior.
- **Groovy-only DSL rules.** Possible, but XML is easier to validate, distribute, and review as data.

## Evidence

- [Java observation stylesheet](https://github.com/flowdigger/gradle-lineage-plugin/blob/main/pipeline/2.observe/src/main/xsl/java/javaflow-extract.xsl)
- [Java value observation stylesheet](https://github.com/flowdigger/gradle-lineage-plugin/blob/main/pipeline/2.observe/src/main/xsl/java/java-values-extract.xsl)
- [Lineage pipeline extension](https://github.com/flowdigger/gradle-lineage-plugin/blob/main/src/main/groovy/org/flowdigger/gradle/lineage/LineagePipelineExtension.groovy)
- Documentation: [Java lineage pipeline](../lineage-pipelines/java/index.md)

## Related decisions

- [ADR-0008](0008-derive-from-evidence-without-inference.md), [ADR-0009](0009-replaceable-source-adapters.md), [ADR-0014](0014-typed-stitching-references.md), [ADR-0015](0015-type-based-java-object-model.md)
