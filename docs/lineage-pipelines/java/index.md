# Java lineage pipeline

Java lineage connects data entering application code to data leaving it, including database columns and other configured sinks. The analysis must keep Java-specific semantics in the Java profile while emitting flows that can be merged with other source languages.

**Maturity:** Java parsing and Java value-flow analysis already exist in the plugin. The broader catalog-driven, system-scoped design on this page is a proposed direction; it is not all implemented today.

## Classes, objects, fields, and methods

- A **class** declares fields and methods. It is not itself a runtime data value.
- An **object** is an instance of a class. A fully object-sensitive analysis would assign separate identities to different allocations.
- An **instance field** stores state on an object. A **method** acts as a transfer function: it receives parameters and a receiver, reads state, and may return or write values.

The proposed v1 model is **type-based, field-sensitive, and object-insensitive**. A field identity is based on its declaring class and field name; different instances of that class share the abstract field. This deliberately merges DTO instances to keep the model tractable. Spring services are commonly singleton-scoped, but the model does not assume every object is a singleton.

Static fields remain distinct from instance fields. Local variables and parameters are method-scoped. The model and its trade-offs are recorded in [ADR-0015](../../adr/0015-type-based-java-object-model.md).

## Dataflow through methods

Within a method, the analysis records evidenced dependencies such as:

- parameter to local variable, field, or return value;
- field read to method result;
- argument to a called method's corresponding parameter;
- called method return to the receiving variable;
- receiver or argument to a configured sink.

For example:

```text
request.name
  -> Controller.create(customer)
  -> Service.save(customer)
  -> Repository.insert(customer.name)
  -> database column customer.name
```

Phase 3 should emit local, per-method summaries. Phase 5 links summaries across known call edges and composes interprocedural flows. Calls into unscanned libraries use catalog summaries; an unknown call remains an explicit coverage gap rather than an invented passthrough. This is consistent with [ADR-0008](../../adr/0008-derive-from-evidence-without-inference.md).

For virtual calls, the proposed profile uses class-hierarchy analysis over configured source sets. Spring `@Primary` and `@Qualifier` information can narrow candidates when evidenced. Unresolved calls remain diagnosable. Dependency JARs are not scanned by this design.

## Expressions and containers

Assignments, returns, argument passing, arithmetic, and string concatenation produce operand-to-result data dependencies. Branch conditions are separate control-flow evidence by default; they do not automatically become value lineage.

Collections are modeled with an abstract content cell: writes such as `add` or `put` flow into content, and reads or iteration flow out. Lambdas and method references contribute call edges to their bodies or targets. Reflection, dynamic proxies, and AOP are outside the proposed v1 scope.

## Entry points and sinks

A configurable flow catalog classifies framework methods and annotations as entries, sources, sinks, pass-through operations, SQL carriers, or procedure calls. The proposed catalog includes built-in rules and allows consumer additions or replacements with validation for duplicate and ambiguous rules. See [ADR-0016](../../adr/0016-catalog-driven-java-flow-rules.md).

Entry-point parameters can be mapped to request, message, or batch input fields using annotations, Jackson names, and record components. If evidence cannot identify the field, retain a coarse parameter-level source. Ordinary literals are supporting evidence rather than business sources; cataloged environment/configuration reads may be sources without capturing secret values.

## Persistence and embedded SQL

The proposed v1 persistence model recognizes JPA `@Entity`, `@Table`, `@Column`, embedded IDs, and basic join-column relationships. It can connect fields to tables/columns where annotations provide evidence; otherwise, report coarser table-level lineage.

Constant SQL carried by configured JDBC or query methods can be extracted and passed through the matching SQL parser profile. Placeholder bindings connect Java arguments to SQL parameters. Non-constant SQL is reported as dynamic SQL; the analysis does not guess the resulting tables or columns.

## Java 21 grammar and analysis coverage

Java 21 grammar support has been tested. Coverage of Java 21-specific constructs can continue to improve. Parser acceptance is not proof that observe and dataflow stages correctly model every construct. Records, sealed types, pattern matching, switch expressions, and other newer syntax need construct-level extraction and flow tests before their semantics can be claimed as covered.

## Current implementation and next steps

The plugin has Java observation and value-flow stylesheets, including `javaflow-extract.xsl`, `java-values-extract.xsl`, `java-values-direct-flow.xsl`, and Java flow merge stages. Existing Java value-flow tests should remain green while the proposed profile, endpoint references, catalog, and cross-language composition are added incrementally.

- [Java observation stylesheet](https://github.com/flowdigger/gradle-lineage-plugin/blob/main/pipeline/2.observe/src/main/xsl/java/javaflow-extract.xsl)
- [Java value observation stylesheet](https://github.com/flowdigger/gradle-lineage-plugin/blob/main/pipeline/2.observe/src/main/xsl/java/java-values-extract.xsl)
- [Java direct-flow stylesheet](https://github.com/flowdigger/gradle-lineage-plugin/blob/main/pipeline/3.direct-flow/src/main/xsl/java-values-direct-flow.xsl)

Implementation status (open pull requests):

| Milestone | Scope | Pull request |
|---|---|---|
| M1 | `systemId` and typed stitching references on SQL and Java flows | [gradle-lineage-plugin#10](https://github.com/flowdigger/gradle-lineage-plugin/pull/10) |
| M2 | Flow catalogs: built-in, profile `catalogs`, components | [gradle-lineage-plugin#11](https://github.com/flowdigger/gradle-lineage-plugin/pull/11) |
| M3 | Semantic observation: types, annotations, receivers, record/Lombok accessors | [gradle-lineage-plugin#12](https://github.com/flowdigger/gradle-lineage-plugin/pull/12) |
| M4 + M6 | Catalog-driven derivation, DML analyzer, diagnostics | [gradle-lineage-plugin#13](https://github.com/flowdigger/gradle-lineage-plugin/pull/13) |
| M5 | Class-hierarchy call resolution, `lineage-reachability.xml` closure | [gradle-lineage-plugin#14](https://github.com/flowdigger/gradle-lineage-plugin/pull/14) |
| M7 | Example: Spring JDBC intake stitched to PL/SQL, golden reachability check | [example-lineage-plsql#40](https://github.com/flowdigger/example-lineage-plsql/pull/40) |
| M8 | Vortex consumer configuration | internal |

## Related

- [Generic lineage pipeline](../generic/index.md)
- [Language-neutral stitching schema](../generic/stitching-schema.md)
- [PL/SQL pipeline](../plsql/index.md)
- [ADR-0015: Type-based Java object model](../../adr/0015-type-based-java-object-model.md)
- [ADR-0016: Catalog-driven Java flow rules](../../adr/0016-catalog-driven-java-flow-rules.md)
