# XIR Events 1 Specification

**Streaming event model for XIR and XDM-compatible processing**  
**Status:** Draft  
**Version:** 1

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

The event model MUST support streaming. Consumers MUST NOT be required to materialize a complete XDM tree or sequence.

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

Nested sequences are not emitted as anonymous event pairs except where the data model requires a sequence boundary, such as an XDM array member in a future/full XDM profile.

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

A language binding SHOULD make it impossible or invalid to emit namespace or attribute events after element child content has started.

### 7.5 `text`

Represents an XDM/XML text-node character sequence within element content.

Adjacent text callbacks MAY occur. Consumers that require normalized text MAY coalesce adjacent callbacks.

### 7.6 `endElement`

Closes the most recently opened element.

## 8. Comment events

```text
comment(character-data)
```

represents a comment node.

Comments preserve character data, not original lexical quoting.

## 9. Processing-instruction events

```text
processingInstruction(target, data)
```

represents one PI node.

PI data is one lexical/string value. XIR Events MUST NOT reinterpret PI data as attributes.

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

A typed-XDM extension MAY extend `XirAtomicValue` to carry:

```text
type name
lexical representation
value representation when safely available
```

A binding MUST NOT require Saxon `XdmAtomicValue` as the public event type.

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

XIR Events 1 core map keys are lexical string atomic values.

A future full-XDM profile MAY permit arbitrary atomic map keys.

### 11.3 Values

The explicit value boundary exists so that a future/full XDM profile can represent a map value that is an arbitrary XDM sequence.

For XIR 1 core maps, one ordinary XIR value is expected inside each map-value boundary.

### 11.4 Duplicate keys

The producer/parser MUST apply duplicate-key rules before or while producing a valid event stream. Consumers MAY also validate them.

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

XIR 1 textual syntax initially uses one XIR value per array member. The event contract deliberately preserves the richer boundary required for later full-XDM support.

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

An s9api adapter is an implementation binding from XIR Events to Saxon XDM objects.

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

A canonical XIR emitter can consume XIR Events and produce XIR 1 syntax.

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

The following is illustrative, not normative Java API syntax:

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

Malformed event ordering MUST result in an error rather than silent recovery in strict mode.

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
