# XIR Starter Kit

XIR (eXtensible Intermediate Representation) is a compact syntax for
namespace-aware structured information. XIR 1 is the current language.
It can represent XML-compatible documents and a subset of XDM-style
sequences, maps and arrays without binding the language to a particular API.

The documents in this kit are independent working drafts, not W3C
publications or Recommendations.

## Documents

1. [XIR 1 Primer](spec/XIR-1-Primer.md) introduces the language with
   XML comparisons, namespace examples, and XDM and JSON context.
2. [XIR 1 Specification](spec/XIR-1-Specification.md) defines syntax,
   profiles, processing and conformance.
3. [XIR Events 1 Specification](spec/XIR-Events-1-Specification.md)
   defines the streaming core and describes a proposed portable-XDM extension.

This README and those three documents are the complete starter kit. The
[xir-sax implementation](https://github.com/flowdigger/xir-sax) provides
a streaming parser, emitter and SAX adapters. Its current feature set is
narrower than full XDM; the specifications identify supported and proposed
features separately.

## At a glance

```xir
(?xir version=1)
(customer id=123 (name Jurgen))
```

By default this represents a document containing one `customer` element.
`(?xdm)` instead selects the sequence profile. Whitespace, namespaces, and
the distinction between text and atomic values matter; consult the primer
and specification before processing XIR.

XIR supplies representation, not application semantics. Lineage, governance,
architecture, and other domain models may define vocabularies on top of it.

## License

MIT License

Copyright (c) 2026 flowdigger

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
