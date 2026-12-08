# XIR 1 Specification

**eXtensible Intermediate Representation**  
**Status:** Draft  
**Version:** 1

This is an independent working draft, not a W3C publication or Recommendation.
The normative sections describe the current XIR 1 core; examples and notes
are informative. Outstanding grammar and interoperability decisions are
identified in this document.

## 1. Purpose

XIR is a compact, deterministic serialization for heterogeneous structured information. XIR preserves vocabulary names and structural distinctions while reducing serialization overhead. XIR supports XML/XDM-oriented processing without requiring domain information to be reduced to one vocabulary or one domain model.

This specification defines XIR syntax and semantics. The streaming representation of XIR values is defined separately by **XIR Events 1**.

The key words **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, and **MAY**
are interpreted as described in [RFC 2119] and [RFC 8174] when capitalized.
Conformance is defined in section 21. A *processor* reads or writes XIR; a
*serialization* is one complete input or output. The terms *item*, *sequence*,
*node*, *map*, and *array* follow [XDM 3.1] where applicable, subject to the
explicit restrictions below.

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

## 3. Data model and scope

XIR 1 is the current XIR language. Its default profile represents an XML-like
document; its XDM Sequence Profile represents a sequence of supported items.
The core supports string values, not the complete XDM type system. The native
event model also permits maps and arrays inside element content; those
constructs are not XML child nodes and are not an XDM element's children.
They cannot be exported as a SAX/XML document without a separate mapping.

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
(?xml-stylesheet href="style.xsl" type="text/xsl")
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

In Document Profile an explicit document-node constructor is invalid.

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
- identifies UTF-8 when `encoding` is absent; the reference byte-stream
  reader supports UTF-8 only;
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

The targets `xir` and `xdm` are reserved and cannot be represented as PI nodes.

## 6. Core constructs

```text
(name ...)       element
name=value       association, interpreted by context
{...}            map
[...]            array
"..."            quoted string
'...'            quoted string
bare              bare string
\X                escaped literal character X
(! ...)          comment
(?target ...)    processing instruction
(.)              explicit document node in XDM mode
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
Attributes and namespace declarations occur in the initial header. Once
content begins, association-looking text is content, not an attribute.

Mixed content order is significant:

```xir
(p "This is "
  (strong important)
  " text.")
```

Element content preserves whitespace in bare text. One whitespace separator
(with CRLF treated as one line break) after the element name or final attribute
separates the header from content;
additional whitespace starts content and is significant:

```xir
(el two  spaces)
(el end spaces  )
(el  start space)
(el one
two
three)
```

These represent text `two  spaces`, `end spaces  `, ` start space`, and
`one\ntwo\nthree`, respectively. Bare text preserves repeated, leading,
trailing, and multiline whitespace. In bare text, escaped delimiters are
decoded as usual:

```xir
(el one\(two\)three)
```

This represents `one(two)three`.

Whitespace immediately outside a quoted text scalar is syntax and is ignored;
whitespace inside the quotes is exact:

```xir
(el "one " (bold "two") " three")
(el "one "(bold "two")" three")
```

Both represent text `one `, child `bold` with text `two`, then text ` three`.
Whitespace around unquoted child forms belongs to adjacent bare text:

```xir
(el one (bold two) three)
```

This represents text `one `, child `bold` with text `two`, then text ` three`.
Canonical output SHOULD quote text around child forms to make those boundaries
clear.

When an element spans multiple lines, continuation-line indentation matching
the exact whitespace prefix before its opening `(` is formatting and is
removed from bare text. Additional indentation is retained. Quoted strings are
never dedented. Quote text whose leading whitespace must match the opening
indentation prefix exactly.

This rule makes moving an indented element block horizontally preserve its
text, while retaining line breaks and relative indentation.

The reference parser also offers an opt-in AST formatting mode that discards
line-break whitespace before structural items and closing parentheses. It is
not the default; readers of AST-formatted output must select the same mode and
quote significant whitespace. Default parsing does not apply that rule.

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

In the reference implementation, an element name, attribute name, namespace
prefix, or map key is an ASCII QName: each part starts with an ASCII letter or
underscore and continues with ASCII letters, digits, underscores, hyphens, or
periods; at most one colon separates two nonempty parts. This is narrower than
the XML QName production. PI targets use a different, provisional XML-Name-like
Unicode class. Exact Unicode alignment remains open.

The `xml` prefix is bound to `http://www.w3.org/XML/1998/namespace`; it and
that URI are reserved for each other. `xmlns` and the XMLNS namespace URI
cannot be bound as ordinary namespaces. A nonempty prefix cannot be bound to
an empty URI. The default namespace may be cleared with `xmlns=""`. A prefix
may be declared at most once in one element's header.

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

XIR 1 core map keys are lexical strings restricted to the ASCII QName class
in section 8; a colon in a map key does not resolve a namespace. Each map
value is one element, map, array, or string atomic. This is a subset of the
full XDM map model. A future profile may define arbitrary atomic map keys and
sequence-valued entries.

Duplicate map keys are invalid under XIR 1 core lexical code-point equality.

## 10. Arrays

Arrays use brackets:

```xir
[A B C]
```

Member order is significant. Commas are not separators.

An XIR array is one value and MUST NOT be confused with an XDM sequence.

Each XIR 1 core array member is one element, map, array, or string atomic.
Comments, PIs and document nodes are not supported as direct map values or
array members. Full XDM array semantics, where each member can itself be an
arbitrary sequence, are deferred.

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

A bare scalar in an attribute, map, array, or XDM sequence terminates at
unescaped whitespace, `(`, `)`, `{`, `}`, `[`, `]`, `"`, or end of input.
A single quote at the start of a scalar starts a quoted string; an apostrophe
later in a bare scalar is literal. Bare element text is a text run instead: it includes
whitespace and ends at an unescaped structural delimiter, quote boundary, or
the containing element's closing `)`.

### 11.2 Escaping

Backslash removes the lexical significance of the immediately following character and represents that character literally.

```xir
name=Jurgen\ Hildebrand
value=a\)b
path=a\\b
```

Backslash does not introduce C, JSON, Java, or XML named escapes. `\n`
therefore represents `n`, not a line feed. Outside element text, line breaks
SHOULD be represented using quoted multiline strings. Bare element text may
contain literal line breaks.

### 11.3 Quoted strings

Single- and double-quoted strings permit whitespace and multiline values. Both
quote styles represent the same string values; quote choice has no semantic
meaning. A quote starts a quoted string only at the beginning of a scalar, so
an apostrophe inside a bare value remains literal:

```xir
name="Jurgen Hildebrand"
name='Jurgen Hildebrand'
name=don't
empty=""
text="line one
line two"
```

Within either quoted form, backslash escapes the following character
literally. Escape the quote that delimits the value and escape a backslash
itself:

```xir
double="a quote: \""
single='an apostrophe: \''
path='a\\b'
```

Attribute quote styles are equivalent too:

```xir
(a b=c)
(a b="c")
(a b='c')
```

Each form has attribute value `c`. A bare value ends before whitespace or an
unescaped structural delimiter; use quotes when the value contains spaces.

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

In element content, whitespace outside quotes is preserved in bare text runs,
except for the one header/content separator and whitespace adjacent to quoted
text. Whitespace inside quoted text is always preserved exactly. Quoted text
and adjacent bare text runs contribute their characters in source order.

At XDM sequence level, scalar representation is reserved for atomic values under the selected XDM profile. XIR 1 does not infer XSD atomic type solely from lexical appearance.

Thus:

```xir
(root count=42 enabled=true)
```

does not by itself assert `xs:integer` or `xs:boolean` typing.

Explicit typed atomic-value serialization is deferred to a future typed-XDM profile.

## 13. Comments

```xir
(!comment)
(! comment with spaces)
(!  leading body space)
(! this is a \(comment\) )
(!this is a "comment")
(!a--b)
(!ending-)
```

Comments represent comment nodes. The body is opaque character data; quote
characters have no special meaning. One optional whitespace character
immediately after `(!` is syntax separation and is not part of the body.
Additional whitespace is body data. An unescaped `(` is not allowed in a body;
write `\(` for a literal opening parenthesis. Write `\)` for a literal closing
parenthesis and `\\` for a literal backslash. An unescaped `)` closes the
comment.

The examples represent `comment`, `comment with spaces`, ` leading body space`,
`this is a (comment) `, and `this is a "comment"`. The last two examples show
comment values that cannot be emitted as well-formed XML.
XIR preserves comment data containing `--` or ending with `-`. Such data is
not a legal XML comment: an XML output adapter MUST reject it rather than
rewrite the value.

## 14. Processing instructions

A processing instruction preserves the XML/XDM PI model: an XML `Name` target
plus an optional data string. The target follows `?` immediately. If data is
present, one whitespace character separates it from the target. Further
whitespace is part of the data. The data body is opaque; quote characters are
literal, `\(` and `\)` represent parentheses, `\\` represents a backslash,
and an unescaped `)` closes the PI.

```xir
(?process)
(?process a=b)
(?process ab)
(?process \(ab\))
(?xml-stylesheet href="style.xsl" type="text/xsl")
(?process ?>)
```

`(?process)` and `(?process )` both have an empty data string; the event
model does not distinguish them.
`(?process  leading)` has data ` leading`. XIR MUST NOT reinterpret PI data as
structured attributes. Structured PI-looking data remains PI data unless an
application vocabulary defines another construct.

The final example has data `?>`; it is valid XIR PI data but cannot be
emitted as a well-formed XML processing instruction.

`(?xir ...)` and `(?xdm)` are reserved declarations and are not represented PI nodes.
XIR preserves PI data containing `?>`. An XML output adapter MUST reject such
data rather than rewrite it.

## 15. XML and XML Schema integration

For XML documents within the supported name and character repertoire, XIR
preserves represented tree structure rather than XML lexical spelling. XML
entity references, CDATA boundaries, quoting choice, and equivalent lexical
forms need not survive XML parsing.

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

An XIR 1 emitter MUST:

- omit `(.)` for Document Profile;
- emit element attributes directly as `name=value`;
- emit maps using `{key=value}` associations;
- preserve content order;
- preserve element text exactly, coalescing adjacent text callbacks without
  inserting or removing whitespace;
- avoid pretty-print whitespace inside element content unless it is represented
  as text;
- preserve namespace bindings and expanded names;
- emit a bare string when unambiguous and appropriate outside element text;
- otherwise emit a double-quoted string;
- escape comment and PI body parentheses and backslashes so emitted data
  parses back to the same character data.

The reference emitter sorts namespace bindings by prefix and preserves
encountered attribute order. Semantic comparison MUST treat XML attribute
order as insignificant. A unique byte-level canonicalization algorithm is not
yet specified; "canonical" does not imply identical bytes for all equivalent
inputs.

For example, adjacent text callbacks `one ` and ` three` around a child emit
without added separators:

```xir
(el "one "(bold "two")" three")
```

## 18. Serialization boundaries

The Document Profile contains one document node; its serialization does not
write an explicit document wrapper. The XDM Sequence Profile can contain zero
or more supported items and requires `(?xdm)`. A serializer MUST reject an
event stream it cannot represent in the selected profile rather than silently
discarding items.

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

## 20. Syntax summary

The following EBNF is an informative structural sketch, not a complete
standalone grammar. Sections 4–14 define the current processing rules. In
particular, context-sensitive element headers, whitespace, escapes, PI and
comment bodies, and token boundaries require those rules. A complete formal
grammar remains an open stabilization item.

```ebnf
serialization   ::= xir-declaration? (document-content | xdm-declaration item*) ;
document-content ::= misc* element misc* ;
item            ::= document-node | element | misc | map | array | scalar ;
document-node   ::= "(." document-content ")" ; (* XDM profile only *)
element         ::= "(" name header* content* ")" ;
header          ::= name "=" scalar ;           (* includes namespace bindings *)
content         ::= text | element | misc | map | array ;
map             ::= "{" (name "=" value)* "}" ;
array           ::= "[" value* "]" ;
value           ::= element | map | array | scalar ;
misc            ::= comment | processing-instruction ;
```

The reference implementation uses Java `Character.isWhitespace` for
separators. The exact cross-platform whitespace and Unicode character
repertoire remains open; consumers requiring interoperability should use
ordinary XML whitespace and valid XML characters.

## 21. Conformance and error handling

A conforming core parser MUST apply the selected profile and the rules in
sections 4–14, and MUST reject at least:

- unsupported XIR version;
- malformed or duplicate declaration;
- `(?xdm)` after represented content;
- unclosed element, map, array, or quoted string;
- trailing escape character;
- unescaped `(` in a comment or PI body;
- duplicate expanded attribute name;
- duplicate map key;
- unbound namespace prefix;
- more than one document element in Document Profile;
- document-level text in Document Profile;
- unsupported XDM item kind when its profile is selected.

Diagnostics SHOULD provide source line and column.
An emitter MUST preserve represented information within its supported
profile or report an error. Processors MAY support additional, separately
identified profiles; such support does not change core conformance.

## 22. Conformance tests

A reference test suite SHOULD cover:

- bare URI characters including `/ : ? & = # % @`;
- escaped spaces and delimiters;
- literal backslashes;
- multiline quoted strings;
- equivalent bare, single-quoted, and double-quoted scalar values;
- apostrophes inside bare values and quote escapes inside quoted values;
- repeated, leading, and trailing bare-text whitespace;
- multiline bare text with and without opening-line indentation;
- whitespace around quoted text ignored outside the quotes and preserved inside;
- whitespace preserved in bare text around child elements;
- escaped parentheses in bare text;
- empty PI data, opaque PI data, and escaped parentheses in comments/PIs;
- comment data containing `--` and PI data containing `?>` in XIR round trips;
- rejection of XML export for comments/PIs that violate XML lexical constraints;
- comments and PIs before, inside, and after the root;
- namespace scope and shadowing;
- maps and arrays;
- empty XDM sequence;
- multiple XDM top-level items;
- explicit document node in XDM mode;
- XML → XIR → equivalent XML/XDM;
- XIR → events → canonical XIR;
- SAX event round trips for Document Profile.

## 23. Deferred XIR 1 stabilization items

Before XIR 1 is declared stable, the specification MUST settle:

1. exact Unicode name and character grammar;
2. complete namespace canonicalization rules;
3. exact bare-token terminator table by grammar context;
4. quoted-string and escape edge cases;
5. supported XDM atomic-value subset;
6. XDM array member-sequence representation;
7. full XDM map-key representation;
8. typed atomic-value syntax, if included in XIR 1 rather than a later profile;
9. base URI and document URI preservation policy;
10. complete, unambiguous formal grammar and byte-level canonicalization.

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

## References

- [XML]: [Extensible Markup Language (XML) 1.0, Fifth Edition](https://www.w3.org/TR/xml/).
- [Namespaces]: [Namespaces in XML 1.0, Third Edition](https://www.w3.org/TR/xml-names/).
- [XDM 3.1]: [XQuery and XPath Data Model 3.1](https://www.w3.org/TR/xpath-datamodel-31/).
- [RFC 2119]: [Key words for use in RFCs to Indicate Requirement Levels](https://www.rfc-editor.org/rfc/rfc2119).
- [RFC 8174]: [Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words](https://www.rfc-editor.org/rfc/rfc8174).
- [XIR Events 1](XIR-Events-1-Specification.md), independent draft.
