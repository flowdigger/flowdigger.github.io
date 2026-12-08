# XIR Events 1 Specification

**Streaming event model for XIR and XDM-compatible processing**  
**Status:** Draft  
**Version:** 1

This is an independent working draft, not a W3C publication or Recommendation.
The core event contract and the proposed portable-XDM extension are distinct;
the latter is not implemented by `xir-sax`. Examples and implementation
notes are informative. Capitalized requirement words have the meanings in
[RFC 2119] and [RFC 8174].

## 1. Purpose

XIR Events defines a push-based streaming representation of XIR values. It generalizes the event-processing advantages of SAX beyond XML documents so that XIR can represent document nodes, arbitrary top-level sequences, atomics, maps, and arrays without making SAX or Saxon part of the XIR language model.

XIR Events is conceptually similar to an extended SAX event model, but it is an independent XIR contract. It is not an extension of the SAX standard.

The principal architecture is:

```text
XIR text
   ↕
XIR Events
   ├── SAX adapter
   ├── canonical XIR emitter
   └── XDM/s9api adapter
```

The core event model MUST support streaming. Consumers MUST NOT be required
to materialize a complete tree or sequence. This does not imply constant
memory: a receiver may need to buffer an element's start region or validate
keys and namespace scopes.

## 2. Design principles

1. XIR Events MUST be independent of SAX classes.
2. XIR Events MUST be independent of Saxon/s9api classes.
3. XIR Events MUST preserve XIR item ordering.
4. XIR Events MUST distinguish a sequence from an array.
5. XIR Events MUST distinguish a document node from an element node.
6. XIR Events MUST distinguish namespace bindings from attributes.
7. XIR Events MUST distinguish text-node content from atomic values.
8. Maps and arrays MUST have native event forms and MUST NOT be encoded as fake XML elements.
9. A SAX adapter MUST reject values that cannot be represented losslessly unless the caller explicitly requests a documented normalization operation.
10. A consumer MAY materialize a value, but materialization is not part of the event contract.

The core accepts maps and arrays inside element content as XIR structures.
These are not XML or XDM element child nodes; SAX/XML conversion rejects them.
No claim of full XDM fidelity follows from acceptance by the core validator.

## 3. Event envelope

Every parsed XIR serialization is projected as one outer sequence:

```text
startSequence
  item*
endSequence
```

Document Profile produces a singleton sequence containing one document node.

```xir
(root)
```

therefore projects as:

```text
startSequence
  startDocument
    startElement root
    endElement
  endDocument
endSequence
```

XDM Sequence Profile:

```xir
(?xdm)
(a)
(b)
```

projects as:

```text
startSequence
  startElement a
  endElement
  startElement b
  endElement
endSequence
```

The serialization declarations `(?xir ...)` and `(?xdm)` do not appear as represented events. Implementations MAY expose declaration metadata through parser configuration or a separate metadata callback that is outside the value event stream.

## 4. Event vocabulary

The logical XIR Events vocabulary is:

```text
startSequence
endSequence

startDocument
endDocument

startElement
namespace
attribute
text
endElement

comment
processingInstruction

atomic

startMap
mapKey
mapValueStart
mapValueEnd
endMap

startArray
startMember
endMember
endArray
```

Method names in a programming-language binding MAY differ. Their semantics MUST be equivalent.

## 5. Sequence events

### 5.1 `startSequence`

Begins an XIR/XDM sequence.

### 5.2 `endSequence`

Ends the current sequence.

### 5.3 Sequence nesting

The outer serialization always has an event-sequence envelope.

XDM sequences are flat: a sequence is not an item of another sequence.
Map-value and array-member boundaries identify nested sequence-valued
positions; no anonymous nested sequence envelope is required there.

## 6. Document events

### 6.1 `startDocument`

Begins a document-node item.

### 6.2 `endDocument`

Ends a document-node item.

### 6.3 Valid document content

Between these events, the stream MAY contain:

- comments;
- processing instructions;
- exactly one document element;
- comments or processing instructions after that element.

Text directly under a document node is invalid for the XIR Document Profile.

### 6.4 Implicit document boundary

In XIR Document Profile, the parser supplies `startDocument` and `endDocument` even though XIR 1 text does not contain `(.)`.

## 7. Element events

### 7.1 `startElement`

Starts an element and carries its expanded name or sufficient namespace-aware name information.

### 7.2 Namespace declarations

Zero or more `namespace` events MUST occur in the element start region before child content.

A namespace event identifies at least:

```text
prefix
namespace URI
```

### 7.3 Attributes

Zero or more `attribute` events occur in the element start region before child content.

An attribute event identifies at least:

```text
expanded name
lexical value
```

Type annotation is not required by XIR Events 1 core.

### 7.4 Start-region closure

A language binding MUST reject namespace or attribute events after element
child content has started. Expanded attribute names and namespace prefixes
MUST be unique within the start region. Bindings and names MUST agree when
the start region closes. Namespace scope is inherited and may be shadowed.
An unprefixed attribute has no namespace even under a default namespace.

### 7.5 `text`

Represents an XDM/XML text-node character sequence within element content.

Adjacent text callbacks MAY occur. Consumers that require normalized text MAY coalesce adjacent callbacks.
Coalescing concatenates callback values exactly; it MUST NOT insert or remove
whitespace. Callback boundaries do not represent separators.

### 7.6 `endElement`

Closes the most recently opened element.

## 8. Comment events

```text
comment(character-data)
```

represents a comment node.

Comments preserve character data, not original lexical quoting. XIR comment
syntax can represent data that XML comments cannot, including `--` and data
ending in `-`; a receiver targeting XML MUST reject such values rather than
alter them.

## 9. Processing-instruction events

```text
processingInstruction(target, data)
```

represents one PI node.

`target` is an XML `Name`, subject to XIR 1's provisional name-class limits.
PI data is one opaque string value. XIR Events MUST NOT reinterpret PI data
as attributes. Data containing `?>` is representable in XIR Events, but an
XML-targeting receiver MUST reject it rather than alter it.

The reserved XIR declarations are not PI events.

## 10. Atomic events

```text
atomic(value)
```

represents an atomic item rather than a text node.

XIR Events core MUST distinguish at least:

```text
lexical string atomic value
```

A proposed typed-XDM extension would carry:

```text
type name
lexical representation
value representation when safely available
```

A binding MUST NOT require Saxon `XdmAtomicValue` as the public event type.
The Java `XirReceiver.atomic(String)` accepts a string only; it does not
preserve a type name.

## 11. Map events

### 11.1 Structure

A map is streamed as:

```text
startMap
  mapKey
  mapValueStart
    item-or-value events
  mapValueEnd
  ...
endMap
```

### 11.2 Keys

XIR Events 1 core map keys are lexical string atomic values. Keys MUST be
unique by exact string equality. Event map keys may be arbitrary strings;
the XIR 1 textual emitter only accepts keys in its QName-shaped class.

A future full-XDM profile MAY permit arbitrary atomic map keys.

### 11.3 Values

The explicit value boundary exists so that a future/full XDM profile can represent a map value that is an arbitrary XDM sequence.

The event validator permits zero or more items inside each map-value
boundary. XIR 1 text and the reference emitter require exactly one supported
value; the emitter rejects empty or multi-item values.

### 11.4 Duplicate keys

The producer/parser MUST apply duplicate-key rules before or while producing a valid event stream. Consumers MAY also validate them.
Map entry order is not XDM map semantics; consumers MUST NOT infer an ordering
guarantee from event order.

## 12. Array events

### 12.1 Structure

An array is streamed as:

```text
startArray
  startMember
    item*
  endMember
  startMember
    item*
  endMember
endArray
```

### 12.2 Why member boundaries are explicit

An XDM array member can itself be a sequence. Therefore this representation:

```text
startArray
  startMember
    atomic A
    atomic B
  endMember
  startMember
    atomic C
  endMember
endArray
```

is distinct from an array containing three single-item members.

XIR 1 textual syntax uses one XIR value per array member. The reference
validator accepts empty and multi-item member streams, but the XIR 1 emitter
rejects them. The event boundary preserves the richer sequence shape.

## 13. Legal nesting

The following structural rules apply:

- `startSequence` MUST pair with `endSequence`.
- `startDocument` MUST pair with `endDocument`.
- `startElement` MUST pair with `endElement`.
- `startMap` MUST pair with `endMap`.
- every map key MUST be followed by exactly one map-value boundary.
- `startArray` MUST pair with `endArray`.
- every array member MUST have `startMember` and `endMember`.
- namespace and attribute events MUST occur only in an element start region.
- text events MUST NOT occur directly inside a Document Profile document node.
- malformed nesting MUST be rejected.

The core validator restricts document nodes to one element plus comments and
PIs, requires document nodes to occur in an outer sequence, map value or array
member, and permits text callbacks only inside elements. These are XIR core
restrictions, not a complete account of all XDM node constructions.

## 14. SAX adapter

### 14.1 Scope

The SAX adapter projects a Document Profile event sequence onto SAX.

### 14.2 Mapping

```text
XIR Events                    SAX
------------------------------------------------
startSequence                 no event
startDocument                 startDocument
namespace                     startPrefixMapping
startElement                  startElement
attribute                     included in startElement attributes
text                          characters
processingInstruction         processingInstruction
comment                       LexicalHandler.comment when available
endElement                    endElement
namespace scope end           endPrefixMapping
endDocument                   endDocument
endSequence                   no event
```

The SAX adapter MUST reject comment data containing `--` or ending in `-`,
and PI data containing `?>`, because those values cannot be serialized as
well-formed XML. It MUST NOT silently rewrite XIR character data.
XML character restrictions also apply. A lossless projection containing comments
requires a `LexicalHandler`; without one, the current `XirSaxReceiver`
omits comment callbacks. Applications requiring comment preservation MUST
supply that handler. This implementation behavior is a known limitation of
the lossless consumer requirement in section 21.

Because SAX supplies attributes with `startElement`, an implementation MAY buffer namespace and attribute events only until the element start call can be assembled. This bounded buffering does not require materializing the element subtree.

### 14.3 Unsupported shapes

The SAX adapter MUST reject, unless the caller requests a separate explicit normalization operation:

- top-level sequences containing more than one item;
- top-level atomic values;
- top-level maps;
- top-level arrays;
- maps or arrays where the receiving SAX/XML model has no lossless mapping;
- function items;
- multiple document nodes.

### 14.4 No silent wrapping

A SAX adapter MUST NOT silently create a synthetic XML element to encode an XDM sequence.

## 15. s9api/XDM adapter

### 15.1 Scope

An s9api adapter would be an implementation binding from XIR Events to Saxon
XDM objects. It is not implemented by `xir-sax`.

The XIR Events contract itself has no Saxon dependency.

### 15.2 Expected mapping

Conceptually:

```text
XIR Events                 s9api/XDM
------------------------------------------------
outer sequence             XdmValue
startDocument...           XdmNode DOCUMENT
startElement...            XdmNode ELEMENT
text                       XdmNode TEXT where applicable
comment                    XdmNode COMMENT
PI                         XdmNode PROCESSING_INSTRUCTION
atomic                     XdmAtomicValue
map                        XdmMap
array                      XdmArray
```

The exact Java construction strategy is implementation-specific.

### 15.3 Saxon edition

HE/PE/EE selection is outside XIR Events. The adapter SHOULD depend only on s9api capabilities required by the selected XIR/XDM profile.

## 16. Canonical XIR emitter

An XIR emitter can consume representable XIR Events and produce XIR 1 syntax.
The current emitter rejects unsupported event shapes. No unique byte-level
canonicalization is defined by XIR 1.

Document sequence:

```text
startSequence
  startDocument
    startElement root
    endElement
  endDocument
endSequence
```

emits:

```xir
(root)
```

It MUST NOT emit `(.)` in Document Profile.

A sequence without a document wrapper:

```text
startSequence
  startElement a
  endElement
  startElement b
  endElement
endSequence
```

emits:

```xir
(?xdm)
(a)
(b)
```

## 17. Suggested Java binding

The following is illustrative, not the current Java API. The current binding
uses `String` for both `atomic` and `mapKey` and declares `IOException`:

```java
interface XirReceiver {
    void startSequence();
    void endSequence();

    void startDocument();
    void endDocument();

    void startElement(XirName name);
    void namespace(String prefix, String uri);
    void attribute(XirName name, String value);
    void text(String value);
    void endElement();

    void comment(String value);
    void processingInstruction(String target, String data);

    void atomic(XirAtomicValue value);

    void startMap();
    void mapKey(XirAtomicValue key);
    void startMapValue();
    void endMapValue();
    void endMap();

    void startArray();
    void startArrayMember();
    void endArrayMember();
    void endArray();
}
```

The binding SHOULD also define:

```text
XirName
XirAtomicValue
XirException
XirLocation
```

without importing SAX or s9api types into the core interfaces.

## 18. Error and location reporting

A parser SHOULD associate events and errors with source locations when available.

At minimum:

```text
system identifier
line
column
```

A receiver MAY ignore location metadata.

Malformed event ordering MUST result in an error rather than silent recovery.
Streaming failures can occur after earlier events have already been delivered;
the contract does not promise rollback.

## 19. Backpressure and pull APIs

XIR Events 1 defines semantic event order, not concurrency or backpressure.

The primary model is push-based, like SAX.

An implementation MAY provide a pull/iterator facade over the same event vocabulary. Such a facade MUST preserve the same event ordering and information.

Reactive-streams semantics are outside XIR Events 1.

## 20. Thread safety

Receivers are not assumed to be thread-safe. One logical event stream SHOULD be delivered serially unless a binding explicitly specifies stronger guarantees.

## 21. Conformance requirements

A conforming producer MUST:

- emit structurally balanced events;
- preserve item and content order;
- distinguish namespaces, attributes, text, and atomic values;
- preserve map and array boundaries;
- emit exactly one outer sequence envelope per parsed XIR serialization.

A conforming consumer MUST:

- reject event forms it cannot represent losslessly, or explicitly document a requested normalization;
- not silently change XIR/XDM value semantics;
- preserve ordered content where its target model supports it.

An implementation MUST identify supported profiles and limitations. The
reference SAX bridge's optional comment handler is the exception documented
in section 14.2; omitting it is not lossless comment preservation.

## 22. Required tests

A reference event implementation SHOULD test:

1. empty XDM sequence;
2. singleton Document Profile sequence;
3. comments and PIs surrounding document element;
4. namespace and attribute start-region ordering;
5. mixed text and element content;
6. multiple XDM top-level elements;
7. atomic top-level item;
8. nested map;
9. nested array;
10. array member with multiple events in the richer event model;
11. explicit document node inside XDM sequence;
12. malformed nesting rejection;
13. XIR → events → canonical XIR;
14. XML/SAX → events → XIR → events → SAX equivalence for Document Profile;
15. s9api XdmValue round trips for implemented XDM item kinds.

## 23. Implementation placement

XIR Events is a specification boundary, not an artifact boundary.

The initial implementation MAY remain entirely in the existing `xir-sax` artifact:

```text
xir-sax
  org.flowdigger.xir
      parser
      serializer
      event model

  org.flowdigger.xir.sax
      SAX adapter

  future integration
      XDM/s9api adapter
```

The artifact MAY later be renamed or split when an actual dependency boundary requires it. XIR Events does not require such a split.

## 24. Proposed portable-XDM extension

This section is an **unimplemented design**, not a conformance claim for
`xir-sax` or a definition of new XIR 1 text syntax. Its purpose is to make
information and boundary requirements explicit before a future binding is
standardized. Exact payload types, all XDM node properties, type-system
integration, and error codes remain open.

### 24.1 Sequence and container values

A sequence contains zero or more items in order; an item is not itself a
sequence. A map is one item whose entries associate atomic keys with sequences;
an array is one item whose ordered members are sequences. Therefore an empty
sequence, an array with no members, and an array with one empty member are
different values. A future binding needs explicit map-value and array-member
boundaries around zero or more item events:

```text
startArray
  startMember
  endMember                    # one empty sequence
  startMember
    atomic(xs:string, "A")
    atomic(xs:string, "B")     # one member with two items
  endMember
endArray
```

The outer sequence still has one `startSequence`/`endSequence` envelope.
An event consumer targeting XIR 1 text must reject this array rather than
flatten or split its members.

### 24.2 Atomic values and map keys

A typed atomic event needs an expanded type name and enough information to
preserve the XDM value, not just an unqualified lexical string. QName-valued
atomics, for example, require namespace-aware value information. A
language-specific typed value object may be used, but the public contract
must not depend on a particular XDM library. Unsupported types must be
reported rather than silently converted to strings.

A typed map-key event carries an atomic value. Duplicate key handling must
follow XDM map key equality rather than string comparison; the precise
binding and representation of all atomic types are open. Map entry event
order does not confer semantic order.

### 24.3 Nodes and properties

The existing element, text, comment and PI events provide a useful starting
point but do not cover every XDM node position or property. A complete
portable node profile needs events or equivalent payloads for standalone
attribute, namespace and text nodes, and for document nodes whose children
are not restricted to the core document profile. Element and attribute
names need expanded names; namespace nodes and in-scope bindings require
distinct treatment from serialized namespace declarations.

The proposed abstraction assigns each node a stream-local identity and
provides a node definition plus a reference to that identity wherever the
node occurs as an item. Definitions are sideband metadata, not sequence
items; the serialization still has one outer sequence envelope. A definition
includes its kind and all XDM
accessor properties applicable to that kind, including:

- expanded name and prefix where applicable, string value and typed value;
- type annotation, nilled state, and ID/IDREF properties where applicable;
- base URI and document URI where applicable;
- parent identity; ordered child identities; attribute and namespace node
  identities; and in-scope namespaces where applicable.

Property absence must be distinguishable from an empty string, empty
sequence, or a false value. Definitions and references may be delivered
incrementally, including forward references; by the end of the stream every
reference needed to reconstruct the represented node graph must resolve.
Repeated references to one identity denote one node, not copies. The graph
must include nodes needed to preserve represented parent and sibling
relationships even when they are not themselves top-level sequence items.
Child order is preserved; attribute and namespace order is not promoted to
XDM semantics.

For illustration, the following abstract events represent one standalone
attribute node; `nodeDefinition` and `nodeReference` are proposed names,
not methods in the current API:

```text
nodeDefinition(id=1, kind=attribute, name=Q{}id,
               stringValue="A", typedValue=(xs:untypedAtomic("A")),
               parent=absent, otherProperties=...)
startSequence
  nodeReference(1)
endSequence
```

The ellipsis denotes the remaining applicable properties, not an actual
wire encoding. A binding must define their representation, type-system
dependencies, reference resolution and errors before claiming the profile.
The abstraction can be produced incrementally; it does not require the
producer to materialize the complete graph, although validation or a
consumer may need to retain definitions and references. Node identity is
scoped to one stream; identity across separate serializations is not implied.
This graph model is a proposal, not a fully specified transport or an
implemented promise of full fidelity.

### 24.4 Function items and portability

Maps and arrays are XDM function items with explicitly modeled contents.
General function items, including closures and implementation-defined
functions, have no generally portable event representation here. They are
unsupported or an open extension issue; no receiver may claim full coverage
of arbitrary XDM function items on the basis of this proposal.

### 24.5 Implementation boundaries

The current Java validator permits sequence-valued map entries and array
members at the event level, but uses string atomics and string keys. The
current XIR 1 parser and emitter use one value per entry or member. Neither a
typed event binding nor an s9api adapter is implemented. An XML/SAX target
cannot directly carry arbitrary XDM sequences, maps or arrays.

## Appendix A. Mental model

XIR Events can be understood as:

> SAX-style streaming generalized to the XIR/XDM information model.

That analogy is informative but non-normative. XIR Events is not part of the SAX standard.

## Appendix B. Example

XIR:

```xir
(?xdm)
{source=A targets=[B C]}
(root id=R)
```

Logical event stream:

```text
startSequence
  startMap
    mapKey source
    startMapValue
      atomic A
    endMapValue
    mapKey targets
    startMapValue
      startArray
        startMember
          atomic B
        endMember
        startMember
          atomic C
        endMember
      endArray
    endMapValue
  endMap

  startElement root
    attribute id R
  endElement
endSequence
```

## References

- [XDM 3.1]: [XQuery and XPath Data Model 3.1](https://www.w3.org/TR/xpath-datamodel-31/).
- [XPath Functions 3.1]: [XPath and XQuery Functions and Operators 3.1](https://www.w3.org/TR/xpath-functions-31/).
- [XML]: [Extensible Markup Language (XML) 1.0, Fifth Edition](https://www.w3.org/TR/xml/).
- [Namespaces]: [Namespaces in XML 1.0, Third Edition](https://www.w3.org/TR/xml-names/).
- [RFC 2119]: [Key words for use in RFCs to Indicate Requirement Levels](https://www.rfc-editor.org/rfc/rfc2119).
- [RFC 8174]: [Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words](https://www.rfc-editor.org/rfc/rfc8174).
- [XIR 1](XIR-1-Specification.md), independent draft.
