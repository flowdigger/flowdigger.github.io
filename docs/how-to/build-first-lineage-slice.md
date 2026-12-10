# Build a customer lineage slice

Follow a customer request from architecture and implementation to derived
lineage and file projections in
[example-lineage-plsql](https://github.com/flowdigger/example-lineage-plsql).

!!! note "Release availability"
    Flowdigger 1.1.2 artifacts must be present in Maven local until they are
    published.

## Prerequisites

Use JDK 21, Git, Python 3, network access, and the Gradle wrapper included in the example.
The architecture export also needs Archi; see the example README for its
runtime requirements. Lineage extraction reads source files and does not
require a running Oracle database. Docker is needed for the Neo4j projection.

Clone the example and run commands from its root:

```shell
git clone https://github.com/flowdigger/example-lineage-plsql.git
cd example-lineage-plsql
bash .github/scripts/checkout-lineage-build-logic.sh
./gradlew generateLineage verifyExampleLineage
```

The bootstrap builds pinned plugin releases into Maven local. Skip that command
once matching releases are available remotely. Maven local takes precedence and
can shadow published artifacts; see the example README for isolation options.
The build reads the current checkout, including local changes; it does not
synchronize `main` for lineage.

## 1. Architecture

Open `1-architecture/src/main/resources/archimate/test-lineage.archimate` in
Archi. The `customer-intake` component accesses the four customer data objects.
Its properties declare the Spring configuration file and key, Java controller,
and Oracle procedure. Embedded XML declares a `dsa` database call and a Java
entrypoint for the lineage pipeline.

These are **architecture declarations**, not observations of runtime
execution. The pipeline converts the ArchiMate Open Exchange export into
`build/lineage-uniform/6.stitch/architecture-conversion/model.xml` and builds
the application view at
`build/lineage-uniform/6.stitch/lineage/app/xml/customer-intake.xml`.

## 2. Implementation

`CustomerIntakeController` accepts `POST /customers`.
`CustomerIntakeService` calls `JdbcRawCustomerRepository`, which inserts into
`raw_customer`; `LineageLoaderRepository` invokes `load_customer_lineage`.
Find these Java classes under `2-application/src/main/java/`.

The Spring property `spring.liquibase.change-log` points to the Liquibase master
file. Its changelogs define the tables and the procedure in
`2-application/src/main/resources/db/changelog/changes/004-procedure.xml`.
The procedure reads `raw_customer` and `customer_reference`, writes
`valid_customer`, then reads it and writes `merged_customer`.

## 3. Derive and inspect lineage

The Gradle lineage plugin parses extracted Oracle DDL and Java, observes
language facts, derives direct flows, validates, merges, stitches and exports
them. The pipeline maps physical schema `DEMO_DSA_OWNER` to logical schema
`dsa`, and assigns `systemId = 'example'` for typed references.

| Checkpoint | Path relative to example root |
|---|---|
| Extracted SQL | `build/projects/application/ddl/` |
| PL/SQL AST | `build/lineage-uniform/1.parse/sql/application/ast/` |
| PL/SQL observations | `build/lineage-uniform/2.observe/sql/application/` |
| Java direct flows and diagnostics | `build/lineage-uniform/3.direct-flow/java/applicationJava/` |
| Cross-language reachability | `build/lineage-uniform/5.merge/lineage-reachability.xml` |
| Stitched lineage | `build/lineage-uniform/6.stitch/stitched-lineage.xml` |

For example, find the procedure's observed reads and writes in XIR:

```shell
grep -R -n 'name=load_customer_lineage' build/lineage-uniform/2.observe/sql/application/
```

In the matching file, `from` records a source table and `to` records a target
table. Compare this with the SQL in the Liquibase procedure. Java direct flows
include evidence locations and resolution status; `APPROXIMATE` and
`UNRESOLVED` are not equivalent to proven runtime behavior.

`verifyExampleLineage` checks that `POST /customers` reaches raw-customer
columns, `dsa.load_customer_lineage`, `dsa.valid_customer`, and
`dsa.merged_customer`. Reachability is a closure, not a claim that every
listed pair is a direct flow.

## 4. Projections

Inspect `build/lineage-uniform/9.publish/artifacts/graphml/lineage.graphml`.
Its customer table edges include:

```text
dsa.raw_customer       -> dsa.valid_customer
dsa.customer_reference -> dsa.valid_customer
dsa.valid_customer     -> dsa.merged_customer
```

The same publication directory contains `rdf/lineage.rdf`,
`json/lineage.json` and per-application projections. Inspect JSON edges:

```shell
python3 -c 'import json; d=json.load(open("build/lineage-uniform/9.publish/artifacts/json/lineage.json")); print("\n".join("{} -> {}".format(e["source"], e["target"]) for e in d["edges"] if e["source"] in ("dsa.raw_customer", "dsa.customer_reference", "dsa.valid_customer")))'
```

Outputs differ in which fields they carry: do not assume every architecture
property or Java flow appears in every format. Evidence
traceability remains incomplete after stitch; see
[ADR-0011](../adr/0011-preserve-provenance.md).

## 5. Query the Neo4j projection

Start a local instance and load the generated artifacts:

```shell
export NEO4J_PASSWORD='<choose-a-local-password>'
docker compose -f 4-knowledge-graph/compose.yaml up -d --wait
./gradlew loadKnowledgeGraph
```

Open `http://localhost:7474`, sign in as `neo4j` using that password, and run:

```cypher
MATCH (source:ExampleLineageNode)-[flow:EXAMPLE_LINEAGE_FLOW]->
      (target:ExampleLineageNode)
WHERE source.id IN ['dsa.raw_customer', 'dsa.customer_reference', 'dsa.valid_customer']
  AND target.id IN ['dsa.valid_customer', 'dsa.merged_customer']
RETURN source.id, flow.kind, flow.resolution, target.id
ORDER BY source.id, target.id;
```

The result includes the three table edges above. Explore entry reachability and
declared architecture bindings separately:

```cypher
MATCH (:ExampleLineageNode {id: 'entry|http|POST /customers'})
      -[reach:EXAMPLE_LINEAGE_REACHES]->(target:ExampleLineageNode)
RETURN target.id, reach.targetRef ORDER BY target.id;

MATCH (component:ExampleLineageNode {kind: 'architecture'})
      -[binding:EXAMPLE_LINEAGE_BINDING]->(target:ExampleLineageNode)
RETURN component.name, binding.kind, binding.status, target.id
ORDER BY binding.kind;
```

Reachability includes `dsa.load_customer_lineage`, `dsa.valid_customer`, and
`dsa.merged_customer`. Bindings include the Java controller, Oracle routine and
`spring.liquibase.change-log` configuration. They are declarations, not direct
flow evidence. The example projection combines published GraphML with
reachability and stitched application metadata because GraphML alone does not
carry all of those facts. The separate metadata API emulator is not involved.

Repeat `./gradlew loadKnowledgeGraph` to refresh this example's projection
without deleting unrelated graph data. Stop and remove the disposable local
instance when finished:

```shell
docker compose -f 4-knowledge-graph/compose.yaml down
```

For automated verification instead, run `./gradlew endToEndTest`. It loads
generated artifacts into a disposable Neo4j Testcontainer and checks expected
flows, reachability and bindings.
