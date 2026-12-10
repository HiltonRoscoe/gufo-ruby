# Clause map

Ruby Annotation, W3C Recommendation 31 May 2001.
Pin: `references/ruby-annotation.html`, the dated recommendation at `https://www.w3.org/TR/2001/REC-ruby-20010531/`.
The same file says markup errors were corrected on 25 June 2008. No separate erratum is pinned.
The citation graph records that recommendation and the documents now reached by its latest-version links.
A latest-version link does not change the cited edition.
There are no grammar productions. Leaf ids are the extractor section ids.
The opening of section 2 is a leaf because that opening says the section is normative.
Definitions in the Turtle are original wording. `ruby:specQuote` is unused.

## Reference rows

These rows are fixed before any axiom. The same rows are in the spine comment.

| Construct | Relation | Where it is written |
|---|---|---|
| gUFO | Import | The spine |
| markup | Import | The spine. Publication, formal language, constraint, violation, amends, and alignsWith stay there |
| XML 1.0 (Second Edition), 6 October 2000 | T2 citation, alignment | `ontology/references.ttl`, `ontology/alignment.ttl`. Not an import of the Fifth Edition ontology. The graph also records the 26 November 2008 recommendation as the latest-version target |
| Modularization of XHTML, 10 April 2001 | T2 citation, alignment | `ontology/references.ttl`, `ontology/alignment.ttl`. Not an import of the 29 July 2010 ontology. The graph also records that 2010 recommendation as the latest-version target |
| XHTML 1.1, 31 May 2001 | T4 citation | `ontology/references.ttl`. No ontology. The graph also records the 23 November 2010 recommendation as the latest-version target. That link is not the cited edition |
| HTML 4.01, 24 December 1999, informative | T2 citation | `ontology/references.ttl`. Not an import of the HTML5 ontology |
| CSS2, 12 May 1998, informative | T2 citation | `ontology/references.ttl`. Not an import of the CSS 2.1 ontology |
| XSLT 1.0, 16 November 1999, informative | T2 citation | `ontology/references.ttl`. Not an import of the XSLT 3.0 ontology |
| XSL, 21 November 2000, informative | T2 citation | `ontology/references.ttl`. Not an import of the XSL 1.1 ontology |
| XML Schema Part 1, 2 May 2001, informative | T2 citation | `ontology/references.ttl`. Not an import of XSD 1.1 Part 1 |
| XML Schema Part 2, latest version, informative | T2 citation | `ontology/references.ttl`. A latest-version link does not select 5 April 2012 |
| CSS3 module: Ruby, 16 February 2001; JIS X 4051-1995; JIS X 4052:2000; the 1997 ruby draft; Modularization of XHTML in XML Schema, 22 March 2001 | T4 citation | `ontology/references.ttl`. No ontology of those documents |

## Phases

| Phase | What it covers |
|---|---|
| P1 | Spine only. No leaves. |
| P2 | Front matter and section 1. |
| P3 | Section 2 and section 4. The normative markup and the conformance claims. |
| P4 | Section 3, the annexes, and the reference lists. |

Recorded leaves are `contents`, `appendices`, and `acknowledgements`. They are a navigation list, an annex heading, and a contributor list.
Every other leaf is encoded. The one requirement sentence, in section 2.4, is the maximum of two ruby text containers.

## Leaves

| Id | Phase | Status | Term |
|---|---|---|---|
| `w3c-recommendation-31-may-2001-markup-errors-corrected-25-june-2008` | P2 | encoded | `RubyAnnotationRecommendation` |
| `abstract` | P2 | encoded | `RubyAnnotationRecommendation` |
| `status-of-this-document` | P2 | encoded | `RubyAnnotationRecommendation` |
| `contents` | P2 | recorded | navigation listing |
| `1-1-what-is-ruby` | P2 | encoded | `RubyText` |
| `1-2-1-simple-ruby-markup` | P2 | encoded | `SimpleRuby` |
| `fig1.5` | P2 | encoded | `Rp` |
| `fig1.8` | P2 | encoded | `ComplexRuby` |
| `fig1.10` | P2 | encoded | `RubyMarkupLanguage` |
| `2-formal-definition-of-ruby-markup` | P3 | encoded | `RubyMarkupLanguage` |
| `2-1-abstract-definition-of-ruby-markup` | P3 | encoded | `RubyAbstractModule` |
| `rp-abstract` | P3 | encoded | `Ruby` |
| `2-3-the-rbc-element` | P3 | encoded | `Rbc` |
| `2-4-the-rtc-element` | P3 | encoded | `Rtc` |
| `2-5-the-rb-element` | P3 | encoded | `Rb` |
| `2-6-the-rt-element` | P3 | encoded | `Rt` |
| `2-7-the-rp-element` | P3 | encoded | `Rp` |
| `3-1-ruby-on-the-web-vs-traditional-typographic-usage` | P4 | encoded | `RenderingConsideration` |
| `3-2-font-size-of-ruby-text` | P4 | encoded | `RenderingConsideration` |
| `3-3-positioning-of-ruby-text` | P4 | encoded | `RenderingConsideration` |
| `fig3.4` | P4 | encoded | `RenderingConsideration` |
| `fig3.6` | P4 | encoded | `RenderingConsideration` |
| `3-6-alternatives-to-the-rp-element` | P4 | encoded | `RenderingConsideration` |
| `fig3.8` | P3 | encoded | `ConformanceClaim` |
| `appendices` | P4 | recorded | annex heading |
| `a-ruby-module-for-xhtml` | P4 | encoded | `RubyDtdModule` |
| `b-notes-on-design-decisions` | P4 | encoded | `DesignNote` |
| `c-notes-on-backwards-compatibility` | P4 | encoded | `CompatibilityNote` |
| `d-glossary` | P4 | encoded | `DefinedTerm` |
| `g-SR` | P4 | encoded | `EditionDelta` |
| `acknowledgements` | P4 | recorded | contributor list |
| `normative-references` | P4 | encoded | `ReferenceList` |
| `xml1` | P4 | encoded | `ReferenceList` |

`rp-abstract`, `fig1.5`, `fig1.8`, `fig1.10`, `fig3.4`, `fig3.6`, `fig3.8`, `g-SR`, and `xml1` are the extractor's section ids. The headings are section 2.2, sections 1.2.2 through 1.2.4, sections 3.4, 3.5, and 4, appendix E, and the informative references.
