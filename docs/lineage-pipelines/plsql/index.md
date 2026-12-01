# PL/SQL lineage pipeline

PL/SQL analysis turns parsed procedure and view definitions into local flows, call relationships, and indexes. This chapter explains how those products fit together; it does not treat an index as a substitute for evidence in the source.

## From statements to direct flows

The observe phase extracts procedure and view definitions, calls, and table references from parsed SQL/PL/SQL syntax. Statement-level observations can identify operations such as reads and writes and, where the syntax supports it, source and target columns. Domain normalization resolves schema context and configured aliases before the flow artifacts are consumed downstream.

The direct-flow phase converts observations into source-to-target relations. A direct flow remains tied to its source artifact and evidence; missing or ambiguous names should remain visible rather than being guessed.

Relevant implementation:

- [SQL extraction](https://github.com/flowdigger/gradle-lineage-plugin/blob/main/pipeline/2.observe/src/main/xsl/sql/extract.xsl)
- [Domain normalization](https://github.com/flowdigger/gradle-lineage-plugin/blob/main/pipeline/2.observe/src/main/xsl/sql/normalize-domain.xsl)
- [SQL direct flows](https://github.com/flowdigger/gradle-lineage-plugin/blob/main/pipeline/3.direct-flow/src/main/xsl/direct-flow-sql.xsl)

## Call trees

The procedure call tree indexes which procedures call which other procedures and which procedures are reachable from a selected starting point. It gives reviewers execution context: a table write inside a nested routine can be understood in relation to the calling procedure.

The call tree is supporting structure. It does not by itself prove a dataflow from one table or column to another. Dataflow remains represented by direct-flow evidence; call edges show invocation relationships.

The current call-tree stylesheet computes called procedures and reachability from the observed procedure definitions: [call-tree-indexer.xsl](https://github.com/flowdigger/gradle-lineage-plugin/blob/main/pipeline/2.observe/src/main/xsl/sql/call-tree-indexer.xsl).

## Procedure/table maps

Two complementary indexes answer different questions:

- **Procedure-to-table map:** for a procedure, which tables or views does it read or write?
- **Table-to-procedure map:** for a table, which procedures read or write it?

The inverse map is useful for impact analysis, while the procedure-oriented map supports tracing an operation from its entry procedure. They are derived indexes over observations and flows, not new evidence that a relationship exists.

The shared table-flow rules and inverse index are implemented in [table-flow-common.xsl](https://github.com/flowdigger/gradle-lineage-plugin/blob/main/pipeline/2.observe/src/main/xsl/sql/table-flow-common.xsl) and [table-procedure-indexer.xsl](https://github.com/flowdigger/gradle-lineage-plugin/blob/main/pipeline/2.observe/src/main/xsl/sql/table-procedure-indexer.xsl).

## Views in place of tables

A procedure can read from or write to a view, so maps must preserve the view as the referenced object rather than silently replacing it with a base table. View definitions provide a second relationship: a view can depend on one or more base tables. When those definitions are observed, record view-to-base-table lineage separately.

This separates two questions:

1. Which database object does the procedure reference?
2. Which underlying objects contribute to the view?

The view index and shared table-flow logic are in [index-views.xsl](https://github.com/flowdigger/gradle-lineage-plugin/blob/main/pipeline/2.observe/src/main/xsl/sql/index-views.xsl) and [table-flow-common.xsl](https://github.com/flowdigger/gradle-lineage-plugin/blob/main/pipeline/2.observe/src/main/xsl/sql/table-flow-common.xsl).

## Cross-language stitching

The PL/SQL path currently normalizes SQL identities using schema context and aliases. The proposed language-neutral design adds typed, system-scoped references so Java and PL/SQL flows can meet at the same database endpoint. That schema and its migration are described in [Language-neutral stitching schema](../generic/stitching-schema.md); typed references are not yet a claim about all current PL/SQL outputs.

## Related

- [Generic lineage pipeline](../generic/index.md)
- [Java pipeline](../java/index.md)
- [ADR-0007: Nine pipeline phases](../../adr/0007-explicit-pipeline-phases.md)
- [ADR-0008: Evidence without inference](../../adr/0008-derive-from-evidence-without-inference.md)
