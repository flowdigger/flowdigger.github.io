# XIR 1 Primer

**Status:** Informative working draft

**Version:** 1

This primer introduces XIR (eXtensible Intermediate Representation). It is
not a W3C publication. The [XIR 1 specification](XIR-1-Specification.md)
defines the language; [XIR Events 1](XIR-Events-1-Specification.md) describes
its streaming interface.

## 1. Why XIR?

XML is widely supported and carries structured, namespace-aware information.
Its start and end tags, quoted attributes, and entity syntax are useful and
well established, but can make intermediate data verbose. XIR uses
parenthesized forms and direct associations to make structure and vocabulary
names visible with less repeated markup.

XIR is not XML, a replacement for XML standards, or a domain vocabulary.
Names such as `customer`, `math`, and `Description` retain the meaning assigned
by their respective vocabularies. XML and XIR can represent equivalent
XML-compatible trees without preserving the same source spelling.

Examples below use the default document profile unless marked `(?xdm)`. In
paired examples, compare represented names, attributes, and character data,
not source indentation or quote style. Each XIR code block is a complete
serialization unless its caption says otherwise.

## 2. Declarations and a document

XML:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<customer id="123"><name>Jurgen</name></customer>
```

XIR:

```xir
(?xir version=1 encoding=UTF-8)
(customer id=123 (name Jurgen))
```

Both have a document node containing `customer`, its `id` attribute, and a
`name` child. The declarations describe their respective serializations, not
processing-instruction nodes; XML version `1.0` and XIR version `1` are
different version identifiers. The XIR declaration is optional. The
reference byte-stream reader supports UTF-8.

There is no repeated closing element name in XIR. In an element header,
`id=123` is an attribute. After content begins, text that looks like an
association is text, not a new attribute.

## 3. Text and mixed content

XML:

```xml
<p>Hello, <em>reader</em>!</p>
```

XIR:

```xir
(p "Hello, "(em reader)"!")
```

Both contain text `Hello, `, an `em` element containing `reader`, and text
`!`, in that order. Quotes make significant spaces visible. Adjacent text
callbacks may be coalesced without adding or removing characters.

XML entities and CDATA are XML lexical devices, not XIR syntax. For example,
XML `<p>A &amp; B</p>` and XIR `(p "A & B")` represent the same characters.
XIR `(p &amp;)` instead represents the literal characters `&amp;`.

## 4. Bare and quoted strings

These are three complete, equivalent XIR documents:

```xir
(item code=abc)
```

```xir
(item code="abc")
```

```xir
(item code='abc')
```

All represent XML `<item code="abc"/>`. Bare values work well for simple
words, identifiers and many URIs. Quotes allow spaces and delimiters; either
quote style may be used. An apostrophe inside a bare word, as in
`(item label=don't)`, is literal. Text inside an element can be bare:
`(title The book)` represents `<title>The book</title>`.

## 5. Escapes and whitespace

Backslash escapes the next character literally; it does not introduce JSON,
Java, or C escapes. Thus `\n` means the character `n`, not a newline.

XML:

```xml
<path label="a b">one(two) C:\temp</path>
```

XIR:

```xir
(path label=a\ b one\(two\) C:\\temp)
```

The attribute contains `a b`; the text contains literal parentheses and one
backslash. Inside quoted strings, escape the delimiting quote and backslash:
`(item label="say \"yes\"")` represents `<item label='say "yes"'/>`.

One whitespace separator after the element name or final attribute separates
the header from content. Additional whitespace in bare element text is data:

| XIR document | Element text |
|---|---|
| `(p two  spaces)` | `two  spaces` |
| `(p  leading)` | ` leading` |
| `(p trailing  )` | `trailing  ` |
| `(p "  exact  ")` | `  exact  ` |

Whitespace immediately outside a quoted text value is syntax; whitespace
inside quotes is preserved. Whitespace around a child in a bare text run is
data: `(p one (b two) three)` has text `one ` before `b` and ` three` after
it. Literal line breaks in bare text are data. Continuation indentation
matching the whitespace before an element's opening parenthesis is removed;
additional relative indentation remains. Quoted text is not dedented.

The optional AST formatting mode treats certain structural line-break
whitespace as formatting instead. It must be selected by both producer and
consumer; quote whitespace that must survive. It is not the default.

## 6. Namespaces and mixed vocabularies

As in XML, a namespace URI and local name identify an expanded name. Prefixes
are scoped aliases. The default namespace applies to unprefixed element names,
not unprefixed attributes. Namespace declarations are written in the XIR
element header.

XML:

```xml
<h:div xmlns:h="http://www.w3.org/1999/xhtml" 
       xmlns:m="http://www.w3.org/1998/Math/MathML" 
       xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#">
    <h:p>Area</h:p>
    <m:math><m:mi>x</m:mi></m:math>
    <rdf:Description rdf:about="urn:example:area"/>
</h:div>
```

XIR:

```xir
(h:div xmlns:html=http://www.w3.org/1999/xhtml 
       xmlns:m=http://www.w3.org/1998/Math/MathML 
       xmlns:rdf=http://www.w3.org/1999/02/22-rdf-syntax-ns# 
 (h:p Area)
 (m:math (m:mi x))
 (rdf:Description rdf:about=urn:example:area)
)
```

These contain names from XHTML, MathML and RDF namespaces. No formatting
whitespace is inserted between children in either example. Namespace
preservation alone does not assert that the enclosing document is valid
HTML, MathML, or RDF, or define how a vocabulary is interpreted.

## 7. Comments and processing instructions

XML:

```xml
<?process a=b?><root><!--note--></root>
```

XIR:

```xir
(?process a=b)
(root (!note))
```

PI data is one opaque string, not an attribute list. XIR also allows comment
and PI data that XML cannot serialize; for example `(!a--b)` and
`(?process ?>)`. An XML-targeting adapter rejects those values. XML entity
spelling, CDATA boundaries, and source quote choices are not preserved.

## 8. Sequences, maps, arrays and JSON

SAX models one XML document as callbacks; it has no native map, array, atomic
item, or arbitrary sequence events. XIR Events adds these structures without
inventing XML wrapper elements. `(?xdm)` selects the sequence profile:

```xir
(?xdm)
{source=A targets=[B C]}
(result id=R)
```

This is a two-item sequence: a map and an element. The map contains a string
`A` and an array with two string members `B` and `C`. The array is one item,
not a sequence of two top-level items. `(?xdm)` by itself represents the
empty sequence.

JSON represents a similar map and array:

```json
{"source":"A","targets":["B","C"]}
```

JSON is not interchangeable with XIR 1: JSON numbers, booleans and `null`
are not inferred from XIR bare words, and JSON keys need not satisfy the
XIR 1 map-key syntax. XIR can also represent nodes and mixed content; JSON
has no direct XML-node equivalent. A mapping must define type, null and
key handling explicitly.

XDM supports more than the current text syntax: typed atomic values, atomic
map keys, and map values or array members that are sequences. XIR Events
has explicit boundaries for those sequences, but current `xir-sax` uses
string atomics and its XIR 1 emitter requires one value per map entry or
array member. Typed XDM events and general function items are not implemented.
The [event specification](XIR-Events-1-Specification.md) separates the
current contract from proposed extensions.
