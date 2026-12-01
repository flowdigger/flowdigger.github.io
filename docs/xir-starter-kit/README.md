# XIR Starter Kit

!!! note "Recommended syntax: XIR 1"
    Use [XIR 1](spec/XIR-1-Specification.md) for new documents and
    implementations. Its specification and [XIR Events 1](spec/XIR-Events-1-Specification.md)
    are drafts. XIR 0 is legacy syntax slated for obsolescence; the XIR 0
    quick reference, language definition, and any XIR 0 examples are retained
    only for interpreting or migrating legacy material.

XIR (eXtensible Intermediate Representation) is a compact, deterministic serialization for heterogeneous structured information.

This package provides one canonical entry point for people and agents. Copy the complete directory into a repository, SharePoint library, or knowledge collection. Keep the specification canonical. Link to it instead of duplicating it.

## Start here

1. Read the [XIR 1 specification](spec/XIR-1-Specification.md).
2. Read [XIR Events 1](spec/XIR-Events-1-Specification.md) when working with streaming.
3. Use the [XIR 0 quick reference](spec/XIR-QUICK-REFERENCE.md) and [XIR 0 language definition](spec/XIR-LANGUAGE.md) only to interpret or migrate legacy syntax.
4. Check that examples identify their syntax version; prefer XIR 1 for new examples.
5. Provide coding-agent guidance that matches your repository policy and skill metadata when supported.

## Core notation

```xir
(?xir version=1)
(customer id=123
  (name Jurgen)
  (roles [architect developer]))
```

## Design boundary

XIR is a representation foundation. Observation, lineage, governance, architecture, modernization, and knowledge-management models are applications or vocabularies built on top of XIR. They are not part of the XIR core.

## Canonical-files rule

- [spec/XIR-1-Specification.md](spec/XIR-1-Specification.md) defines preferred XIR 1 syntax.
- [spec/XIR-Events-1-Specification.md](spec/XIR-Events-1-Specification.md) defines its streaming event model.
- [spec/XIR-LANGUAGE.md](spec/XIR-LANGUAGE.md) and
  [spec/XIR-QUICK-REFERENCE.md](spec/XIR-QUICK-REFERENCE.md) describe legacy
  XIR 0 syntax for migration and compatibility reference only.
- New examples should use XIR 1 and identify another syntax version when showing legacy material.
- Other locations should link to canonical specifications instead of copying their content.

## License

Prepared for use with the MIT-licensed XIR project. Add the canonical project `LICENSE` file when publishing this package.
