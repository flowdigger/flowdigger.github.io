# XIR 1 Specification

**eXtensible Intermediate Representation**  
**Status:** Draft  
**Version:** 1

## 1. Purpose

XIR is a compact, deterministic serialization for heterogeneous structured information. XIR preserves vocabulary names and structural distinctions while reducing serialization overhead. XIR supports XML/XDM-oriented processing without requiring domain information to be reduced to one vocabulary or one domain model.

This specification defines XIR syntax and semantics. The streaming representation of XIR values is defined separately by **XIR Events 1**.

## 2. Design principles

1. Every syntax construct MUST represent information or delimit represented information.
2. Redundant serialization syntax SHOULD be omitted.
3. Vocabulary names MUST remain visible.
4. A syntax construct MUST have one stable structural meaning.
5. Parsing and canonical emission MUST be deterministic.
6. XIR core syntax MUST remain vocabulary-neutral.
7. XIR MUST NOT infer semantic facts solely from lexical appearance.
8. XIR MUST remain independent of SAX, Saxon, Gradle, and application-specific APIs.
9. XML lexical devices such as entity references are not XIR syntax.
10. Compactness MUST NOT depend on shortening domain names into opaque codes.

## 3. XIR 0 and XIR 1

Earlier experimental XIR syntax is designated **XIR 0**. XIR 1 is the first intended stable syntax.

A compatible XIR 1 processor MAY read XIR 0. A canonical XIR 1 emitter MUST emit XIR 1 syntax.

Example XIR 0:

```xir
(.
  (statement
    {id "S" type "insert"}
    (reads {ref "POSITION"})
    (writes {ref "RWA"})))
```

Equivalent XIR 1:

```xir
(statement id=S type=insert
  (reads ref=POSITION)
  (writes ref=RWA))
```

## 4. Profiles

### 4.1 Document Profile

Document Profile is the default. Without `(?xdm)`, the serialization represents one implicit document node.

A valid document contains:

- optional XIR serialization declaration;
- zero or more document-level comments or processing instructions;
- exactly one document element;
- zero or more document-level comments or processing instructions;
- no document-level text.

Example:

```xir
(?xir version=1)
(?xml-stylesheet "href=\"style.xsl\" type=\"text/xsl\"")
(root id=A)
(! finished)
```

The serialization boundary represents the document-node boundary. XIR 1 canonical Document Profile output does not emit `(.)`.

### 4.2 XDM Sequence Profile

`(?xdm)` declares that following represented values form an XDM sequence. No implicit document node is created.

```xir
(?xdm)
(a)
(b)
```

This represents a sequence containing two element nodes.

```xir
(?xdm)
```

represents the empty sequence.

XIR 1 initially defines an XDM-compatible subset. Full XDM fidelity, including function items, arbitrary typed atomic values, full atomic map keys, and array members containing arbitrary sequences, is reserved for later profile definition.

### 4.3 Explicit document node in XDM mode

`(.)` is normative only as an explicit document-node constructor in the XDM Sequence Profile:

```xir
(?xdm)
(.
  (root))
```

In Document Profile, `(.)` MAY be accepted only as XIR 0 compatibility input and MUST NOT be emitted canonically.

## 5. Serialization declarations

### 5.1 XIR declaration

```xir
(?xir version=1 encoding=UTF-8)
```

The declaration:

- is optional;
- MUST be first when present;
- MUST occur at most once;
- is serialization metadata, not a processing-instruction node;
- defaults to UTF-8 when `encoding` is absent;
- identifies XIR version 1 when present.

### 5.2 XDM declaration

```xir
(?xdm)
```

The declaration:

- MUST follow `(?xir ...)` when both occur;
- MUST precede represented items;
- MUST occur at most once;
- contains no data in XIR 1;
- is serialization metadata, not a PI node.

The targets `xir` and `xdm` are reserved in declaration position.

## 6. Core constructs

```text
(name ...)       element
name=value       association, interpreted by context
{...}            map
[...]            array
"..."            quoted string
bare              bare string
\X                escaped literal character X
(! ...)          comment
(?target ...)    processing instruction
(.)              explicit document node in XDM mode; legacy wrapper in compatibility mode
```

## 7. Elements

An element has the form:

```text
(name namespace-binding* attribute* content*)
```

Examples:

```xir
(root)
(statement id=S type=insert)
(person id=P1
  (name "Jurgen Hildebrand"))
```

Element attributes use direct `name=value` syntax. XIR 1 does not use an attribute map wrapper.

Duplicate attributes with the same expanded name are invalid.

Mixed content order is significant:

```xir
(p "This is "
  (strong important)
  " text.")
```

## 8. Namespaces and qualified names

XIR preserves XML namespace semantics.

```xir
(root
  xmlns=http://example.org/default
  xmlns:xsi=http://www.w3.org/2001/XMLSchema-instance
  xsi:noNamespaceSchemaLocation=example.xsd)
```

`xmlns` and `xmlns:prefix` use `name=value` lexical form but represent namespace bindings, not ordinary attributes.

A prefix used in an element or attribute name MUST be bound in scope. The default namespace applies to unprefixed element names and does not apply to unprefixed attribute names.

The final grammar MUST define the exact Unicode name production. XIR 1 SHOULD align names with the selected XML Names version unless a narrower XIR name class is deliberately specified.

## 9. Maps

Maps use braces and explicit associations:

```xir
{a=A b=B}
```

Nested example:

```xir
{
  id=POSITION
  metadata={owner=Risk system=Vortex}
  tags=[financial sensitive]
}
```

Map entries are distinct from element attributes.

XIR 1 core map keys are lexical strings. This is an explicitly defined subset of the full XDM map model. A future typed-XDM profile MAY define arbitrary atomic map keys.

Duplicate map keys are invalid under XIR 1 core lexical code-point equality.

## 10. Arrays

Arrays use brackets:

```xir
[A B C]
```

Member order is significant. Commas are not separators.

An XIR array is one value and MUST NOT be confused with an XDM sequence.

XIR 1 core arrays contain value members. Full XDM array semantics, where each array member can itself be an arbitrary XDM sequence, are deferred to a later XDM profile.

## 11. Strings

### 11.1 Bare strings

Bare strings are delimiter-based, not identifier-based.

Typical bare values include:

```xir
id=LOAD_POSITIONS
amount=-123.45
ratio=1.23E+10
date=2026-11-28
dateTime=2026-11-28T12:34:56+01:00
duration=P1Y2M3DT4H5M6S
qname=ex:customer
uri=https://example.org/a/b?x=1&y=2
path=/risk/position/amount
```

When parsing `name=value`, the first unescaped `=` separates the name from the value. Subsequent `=` characters before the value terminator belong to the value.

A bare value terminates at unescaped whitespace, an unescaped closing delimiter applicable to its context, or end of input.

### 11.2 Escaping

Backslash removes the lexical significance of the immediately following character and represents that character literally.

```xir
name=Jurgen\ Hildebrand
value=a\)b
path=a\\b
```

Backslash does not introduce C, JSON, Java, or XML named escapes. `\n` therefore represents `n`, not a line feed. Line breaks SHOULD be represented using quoted multiline strings.

### 11.3 Quoted strings

Quoted strings permit whitespace and multiline values:

```xir
name="Jurgen Hildebrand"
empty=""
text="line one
line two"
```

Within a quoted string, backslash escapes the following character literally. A literal backslash before a non-structural character therefore requires escaping when loss would otherwise occur.

### 11.4 XML entity syntax

XIR does not interpret XML entities or character references.

```xir
(text &amp;)
```

represents the literal string `&amp;`.

## 12. Text and atomic values

Inside element content, a scalar lexical value represents text.

```xir
(name Jurgen)
```

At XDM sequence level, scalar representation is reserved for atomic values under the selected XDM profile. XIR 1 does not infer XSD atomic type solely from lexical appearance.

Thus:

```xir
(root count=42 enabled=true)
```

does not by itself assert `xs:integer` or `xs:boolean` typing.

Explicit typed atomic-value serialization is deferred to a future typed-XDM profile.

## 13. Comments

```xir
(! comment)
(! "comment with spaces")
```

Comments represent comment nodes. They can occur where permitted by the selected profile.

## 14. Processing instructions

A processing instruction preserves the XML/XDM PI model: target plus data string.

```xir
(?xml-stylesheet "href=\"style.xsl\" type=\"text/xsl\"")
```

XIR MUST NOT reinterpret PI data as structured attributes. Structured PI-looking data remains PI data unless an application vocabulary defines another construct.

`(?xir ...)` and `(?xdm)` are reserved declarations and are not represented PI nodes.

## 15. XML and XML Schema integration

XIR preserves XML tree structure rather than XML lexical spelling. XML entity references, CDATA boundaries, quoting choice, and equivalent lexical forms need not survive XML parsing.

Schema association follows established XML Schema instance semantics:

```xir
(root
  xmlns:xsi=http://www.w3.org/2001/XMLSchema-instance
  xsi:noNamespaceSchemaLocation=example.xsd)
```

`xsi:schemaLocation` and `xsi:noNamespaceSchemaLocation` remain schema-location hints with XML Schema semantics. XIR does not define an independent `(?xsd)` schema-location mechanism.

Schema-aware processors MAY associate type information after validation. Base XIR parsing MUST NOT manufacture type annotations from lexical appearance.

## 16. Information intentionally not guaranteed by core XIR 1

Unless an extension profile states otherwise, core XIR 1 does not guarantee preservation of:

- original XML entity-reference spelling;
- CDATA section boundaries;
- source attribute ordering as semantic information;
- DTD declaration structure;
- unparsed entity declarations;
- notation declarations;
- schema-derived type annotations;
- `nilled` annotations;
- arbitrary XDM function items;
- object/node identity between separately serialized occurrences;
- all XDM implementation metadata such as document URI or base URI unless represented explicitly.

## 17. Canonical emission

A canonical XIR 1 emitter MUST:

- omit `(.)` for Document Profile;
- emit element attributes directly as `name=value`;
- emit maps using `{key=value}` associations;
- preserve content order;
- emit namespace bindings deterministically;
- emit a bare string when unambiguous and appropriate;
- otherwise emit a quoted string;
- never emit XIR 0 alternating map entries.

Canonical emission SHOULD preserve encountered attribute order when available. Semantic comparison MUST treat XML attribute order as insignificant. Implementations that require a stronger canonical comparison profile MAY define deterministic expanded-name sorting separately.

## 18. XIR 0 compatibility

A compatible parser MAY accept:

```xir
(.
  (root
    {id "A"}))
```

and normalize it to:

```xir
(root id=A)
```

Recommended parser modes:

- `STRICT`: XIR 1 only;
- `COMPATIBLE`: XIR 1 plus defined XIR 0 forms;
- `LEGACY`: XIR 0 only when needed for migration testing.

Strictness is processor policy, not serialization metadata.

## 19. Streaming processing model

XIR values MAY be processed as an ordered stream without materializing a complete tree or XDM value.

The normative streaming contract is defined by **XIR Events 1**.

The relationship is:

```text
XIR serialization
      ↓ parse
XIR information model
      ↓ streaming projection
XIR Events
      ├── SAX adapter
      └── XDM/s9api adapter
```

The XIR syntax specification does not depend on these APIs.

## 20. Formal grammar

The grammar is normative in structure. Exact Unicode name classes remain to be finalized.

```ebnf
serialization       ::= document-serialization | xdm-serialization ;

document-serialization
                    ::= xir-declaration? document-content EOF ;

xdm-serialization   ::= xir-declaration? xdm-declaration xdm-content EOF ;

xir-declaration     ::= "(?xir" ws declaration-attribute+ ws* ")" ws* ;
xdm-declaration     ::= "(?xdm" ws* ")" ws* ;
declaration-attribute
                    ::= name "=" scalar ;

document-content   ::= misc* element misc* ;
xdm-content         ::= item* ;
misc                ::= comment | processing-instruction ;

item                ::= document-node
                      | element
                      | comment
                      | processing-instruction
                      | map
                      | array
                      | scalar ;

document-node       ::= "(." ws* document-content ws* ")" ;

element             ::= "(" name element-part* ws* ")" ;
element-part        ::= ws namespace-binding
                      | ws attribute
                      | ws content-item ;

namespace-binding   ::= namespace-name "=" scalar ;
attribute           ::= name "=" value ;

content-item        ::= element
                      | comment
                      | processing-instruction
                      | map
                      | array
                      | scalar ;

map                 ::= "{" ws* map-entry* "}" ;
map-entry           ::= name "=" value ws* ;

array               ::= "[" ws* value* "]" ;

value               ::= element | map | array | scalar ;

comment             ::= "(!" (ws scalar)? ws* ")" ;
processing-instruction
                    ::= "(?" pi-target (ws scalar)? ws* ")" ;

scalar              ::= quoted-string | bare-string ;
quoted-string       ::= '"' quoted-character* '"' ;
quoted-character    ::= escaped-character | non-quote-character ;

bare-string         ::= bare-character+ ;
bare-character      ::= escaped-character | context-allowed-character ;
escaped-character   ::= "\\" any-character ;

name                ::= unqualified-name | prefixed-name ;
prefixed-name       ::= unqualified-name ":" unqualified-name ;

ws                  ::= whitespace-character+ ;
```

The parser MUST distinguish an attribute association from scalar element content by recognizing a valid name immediately followed by an unescaped association `=` in attribute position. Once value scanning begins after that separator, later non-terminating `=` characters belong to the value.

## 21. Conformance and error handling

A strict processor MUST reject at least:

- unsupported XIR version;
- malformed or duplicate declaration;
- `(?xdm)` after represented content;
- unclosed element, map, array, or quoted string;
- trailing escape character;
- duplicate expanded attribute name;
- duplicate map key;
- unbound namespace prefix;
- more than one document element in Document Profile;
- document-level text in Document Profile;
- unsupported XDM item kind when its profile is selected.

Diagnostics SHOULD provide source line and column.

## 22. Conformance tests

A reference test suite SHOULD cover:

- bare URI characters including `/ : ? & = # % @`;
- escaped spaces and delimiters;
- literal backslashes;
- multiline quoted strings;
- comments and PIs before, inside, and after the root;
- namespace scope and shadowing;
- maps and arrays;
- empty XDM sequence;
- multiple XDM top-level items;
- explicit document node in XDM mode;
- XIR 0 to XIR 1 normalization;
- XML → XIR → equivalent XML/XDM;
- XIR → events → canonical XIR;
- SAX event round trips for Document Profile.

## 23. Deferred XIR 1 stabilization items

Before XIR 1 is declared stable, the specification MUST settle:

1. exact Unicode name grammar;
2. complete namespace canonicalization rules;
3. exact bare-token terminator table by grammar context;
4. quoted-string and escape edge cases;
5. supported XDM atomic-value subset;
6. XDM array member-sequence representation;
7. full XDM map-key representation;
8. typed atomic-value syntax, if included in XIR 1 rather than a later profile;
9. base URI and document URI preservation policy;
10. complete XIR 0 compatibility fixture set.

## Appendix A. Compact example

```xir
(?xir version=1)

(system id=VORTEX type=application
  (procedure id=LOAD_RISK language=PLSQL
    (reads ref=POSITION_STAGE)
    (reads ref=PRODUCT)
    (writes ref=POSITION)))
```

## Appendix B. Compositional vocabularies

XIR can combine vocabularies without converting them to one semantic model:

```xir
(root
  xmlns:rdf=http://www.w3.org/1999/02/22-rdf-syntax-ns#
  xmlns:m=http://www.w3.org/1998/Math/MathML

  (rdf:Description rdf:about=urn:formula:rwa)

  (m:math
    (m:apply
      (m:times)
      (m:ci exposure)
      (m:ci riskWeight))))
```

The vocabulary semantics belong to the vocabularies. XIR supplies the common structural representation.
