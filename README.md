# gUFO-Ruby Annotation

A gUFO specification ontology. Namespace `https://hiltonroscoe.com/ns/gufo/ruby#`. Turtle prefix `ruby`.

The gate is `com.hiltonroscoe.gufo:gufo-harness`. This repository does not vendor gUFO or the gUFO shapes. `Bundled.gufoOntology()` and `Bundled.gufoShapes()` supply them. Manifest and registry terms are `https://hiltonroscoe.com/ns/gufo/coverage#`, prefix `cov`, from `com.hiltonroscoe.gufo:gufo-coverage`. Clause and coverage individuals stay in this namespace. The spine declares `cov:clauseNumber` and does not import the vocabulary.

The ontology is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/legalcode).

## Edition

Ruby Annotation, W3C Recommendation 31 May 2001. Pin: `references/ruby-annotation.html`, from `https://www.w3.org/TR/2001/REC-ruby-20010531/`. The same file says markup errors were corrected on 25 June 2008. No separate erratum is pinned. The clause map is `docs/clause-map.md`.

Normative references recorded for this edition:

- XHTML 1.1, 31 May 2001, and the latest-version target of 23 November 2010
- Modularization of XHTML, 10 April 2001, and the latest-version target of 29 July 2010
- XML 1.0 (Second Edition), 6 October 2000, and the latest-version target of 26 November 2008

A latest-version link does not make the cited edition that later document. The spine imports gUFO and markup only. XML and XHTML modularization are citations. Element, attribute, document, and the ruby module align in `ontology/alignment.ttl` and are not subclasses.

The gate re-extracts each `.html`, `.htm`, `.xhtml`, `.xml`, and `.txt` file in `references/` and compares it with `ontology/extracted-manifest.txt` and `ontology/provisions.tsv`.

## Gate

```powershell
.\ci\gate.ps1
```

The gate is the OWL 2 DL profile, HermiT consistency and coherence, gUFO SHACL, the competency catalog, and a coverage entry for every leaf. `cq/foundational-cq.ttl` checks the spine. `cq/modules-cq.ttl` checks the domain modules. A negative is an inconsistency probe or an asserted `owl:disjointWith`.

Definitions in the Turtle are original wording. `ruby:specQuote` is declared and unused.

When the gate fails, use `skills/ontology-inconsistency-triage/`. Fix a modeling error. Stop when the specification text does not force the reading.

## Layout

```
references/                    pinned recommendation
ontology/foundational.ttl      spine. Imports gUFO and markup. No domain class
ontology/elements.ttl          language, elements, attributes, content models
ontology/conformance.ttl       markup, documents, modules, generators, interpreters
ontology/notes.ttl             rendering notes, annexes, glossary, reference list
ontology/alignment.ttl         alignsWith. No import of XML or XHTML modularization
ontology/references.ttl        citation records. Not loaded by the reasoned gate
ontology/examples-abox.ttl     one simple ruby and one complex ruby
ontology/clauses.ttl           one leaf per childless section, plus the opening of section 2
ontology/coverage.ttl          one Coverage- entry per leaf
eventb/                        Camille machines for the rtc limit and the interpreter
docs/clause-map.md             edition, reference rows, and leaves
```

Event-B source is the Camille text under `eventb/`. Each directory is one context, one abstract machine, and one concrete machine. `eventb/ruby-behavior-coverage.ttl` is the registry. It imports the Event-B coverage vocabulary and does not import the spine. Rodin XML is generated in CI and is not committed.

The spine declares no domain class. For each construct that also exists in another ontology, the reference row is in the spine comment and in `docs/clause-map.md` before the axiom.
