# Language-neutral stitching schema

**Status: draft proposal.** Existing pipeline output still uses language-specific endpoint attributes in places. This page describes the proposed common identity contract; it does not imply that typed references have already been implemented end to end.

## Purpose

Stitching connects independently derived flows when they share an evidenced endpoint. Source-specific spellings differ: a Java field, an Oracle column, and a message channel do not have a safe common identity merely because their names look alike.

The proposed contract gives each endpoint a typed, system-scoped reference. Source adapters normalize identifiers before merge; the stitch phase compares canonical references rather than reimplementing each language's naming rules.

## Endpoint reference

Proposed shape:

```text
urn:fd:<kind>:<system-id>:<namespace>:<path>
```

`system-id` is required, stable across repository moves, and shared by source sets that describe one system. It is a validated lowercase URN-safe slug. A display name, if needed, is separate metadata. Each typed reference also carries a human-readable label independently.

Initial kinds:

| Kind | Example |
|---|---|
| `table` | `urn:fd:table:orders:dsa:customer` |
| `view` | `urn:fd:view:orders:dsa:v_customer` |
| `column` | `urn:fd:column:orders:dsa:customer.name` |
| `routine` | `urn:fd:routine:orders:dsa:pkg_cust.load` |
| `routine-param` | `urn:fd:routine-param:orders:dsa:pkg_cust.load#p_name` |
| `class` | `urn:fd:class:orders:java:com.example.Customer` |
| `field` | `urn:fd:field:orders:java:com.example.Customer.name` |
| `method` | `urn:fd:method:orders:java:com.x.Svc.save(com.example.Customer)` |
| `param` | `urn:fd:param:orders:java:com.x.Svc.save(com.example.Customer)#0` |
| `return` | `urn:fd:return:orders:java:com.x.Svc.find(java.lang.Long)` |
| `entry` | `urn:fd:entry:orders:http:POST /customers` |
| `channel` | `urn:fd:channel:orders:jms:queue.customer` |

The vocabulary is intentionally small and versionable. A new endpoint kind needs a defined identity and normalization rule; it should not be introduced as an arbitrary consumer-specific string.

## Flow representation

A direct flow identifies endpoints and states what kind of relation it represents. Illustrative target shape:

```xml
<direct-flow
    id="..."
    kind="dataflow"
    source-ref="urn:fd:param:orders:java:com.x.Svc.save(com.example.Customer)#0"
    target-ref="urn:fd:column:orders:dsa:customer.name">
  <evidence source="CustomerRepository.java" line="42"/>
</direct-flow>
```

The exact element and attribute names remain subject to implementation. Relation kinds initially distinguish:

- `dataflow`: a value or data dependency; eligible for lineage stitching.
- `call`: a call-graph relationship; supporting evidence, not a dataflow join by itself.
- `controlflow`: a control dependency; kept distinct from value lineage by default.

Stitching composes `dataflow` relations when canonical endpoint references match. It must not infer that differently typed endpoints are equivalent from their labels alone.

## Canonicalization rules

Canonicalization happens in the source adapter before phase 5 merge:

- **SQL identifiers:** apply configured dialect folding to unquoted names (for example, Oracle folds unquoted identifiers to uppercase, then canonical form uses lowercase). Preserve exact case and content for quoted identifiers. Resolve configured schema aliases before serialization.
- **Java identifiers:** preserve case. Identify methods by fully qualified owner, method name, and erased parameter types. Identify constructors as `<init>`.
- **System identity:** use the configured global `lineagePipeline.systemId`; do not derive it from a repository URL or source-set name.
- **Encoding:** a canonical serializer percent-encodes UTF-8 component content while preserving structural delimiters. Consumers compare serialized references, not hand-built strings.
- **Labels:** keep display labels separate from canonical references; labels do not participate in identity.

## Views and database objects

A view is a distinct endpoint, not an alias for its underlying tables. Procedure-to-view flows remain visible. If a view definition is observed, derive separate view-to-base-table flows from that definition. This preserves both the dependency on the view and evidence about its implementation.

## Migration

Migration is additive:

1. Add typed source and target references beside existing endpoint attributes.
2. Validate reference construction and normalization at source boundaries.
3. Update stitching to join on typed references, including cross-language joins.
4. Retain legacy attributes until consumers and exports have migrated.

This is a proposed contract; compatibility and serialized syntax must be tested before implementation is considered complete.

## Related

- [Generic lineage pipeline](index.md)
- [PL/SQL pipeline](../plsql/index.md)
- [Java pipeline](../java/index.md)
- [ADR-0014: Typed stitching references](../../adr/0014-typed-stitching-references.md)
