
# Movie-DefOnto: A Defeasible Movie and Film Ontology

## Overview

**Movie-DefOnto** is a domain-scale defeasible ontology designed to represent knowledge about movies and the film industry, including general expectations, exceptions, and relationships between cinematic concepts.

In conventional ontologies, knowledge is typically represented through statements that are treated as universally applicable. However, many concepts in the film domain are better described through general expectations that may have exceptions. For example, comedy films are generally expected to have a light-hearted tone, but dark comedies do not necessarily follow this convention. Similarly, animated films are commonly associated with children as their target audience, although adult animation provides an exception.

Movie-DefOnto represents these types of domain-specific expectations using defeasible knowledge representation. It combines a classical ontology structure with defeasible statements, allowing general rules to be overridden when more specific circumstances apply.

The ontology is developed as part of the research on **Designing Realistic Defeasible Ontologies** and serves as one of three domain resources for investigating the development, representation, and evaluation of defeasible knowledge.

## Objectives

Movie-DefOnto has two main objectives:

1. **Domain representation:** To provide a structured representation of cinematic knowledge, covering movies, genres, production, narrative characteristics, techniques, audiences, and critical and commercial reception.

2. **Defeasible reasoning evaluation:** To provide a domain-scale resource for investigating how defeasible reasoning systems represent general expectations and handle exceptions of increasing specificity.


## Domain Coverage

Movie-DefOnto represents several aspects of the movie and film domain.

| Domain area | Description |
|---|---|
| Movies | Movie classifications, including origin, budget categories, reception, franchise position, and target audience. |
| Genres | Primary genres, hybrid genres, and subgenres, including comedy, drama, horror, musical, thriller, and science fiction. |
| Production | Studios, budgets, people, actors, directors, and other production-related roles. |
| Narrative structure | Movie endings, tones, settings, conflicts, and other narrative characteristics. |
| Film techniques | Animation techniques, including traditional hand-drawn animation and computer-generated imagery (CGI). |
| Reception and recognition | Movie quality, reviews, ratings, awards, and critical or audience reception. |
| Marketing | Movie trailers, including their accuracy and potential to misrepresent a film. |
| Audience | Audience classifications, including children and adults. |

### Scope and Limitations

The ontology focuses on conceptual and relational knowledge about movies and filmmaking. The following areas are outside its current scope:

- Film distribution and exhibition logistics.
- Box-office performance time series.
- Film rights and licensing.
- Numeric threshold semantics for budget categories. Budget classifications are represented through qualitative classes rather than numeric intervals.

## Knowledge Representation

Movie-DefOnto combines **strict axioms** and **defeasible axioms**.

### Strict Knowledge

Strict axioms represent relationships and classifications that are intended to hold unconditionally within the ontology. These include class hierarchies and other structural relationships between domain concepts.

### Defeasible Knowledge

Defeasible axioms represent general expectations that normally hold but may be overridden by more specific information.

For example, the ontology represents the expectation that comedy films generally have a light-hearted tone. However, a dark comedy is an exception to this expectation.

Illustrative representation:

```text
Comedy SubClassOf hasTone some Lighthearted

DarkComedy SubClassOf Comedy

DarkComedy and (hasTheme some MorallyAmbiguous) SubClassOf not (hasTone some Lighthearted)
```

Another example concerns animated films and their expected target audience:

```text
Animation SubClassOf hasTargetAudience some Children

AdultAnimation SubClassOf not (hasTargetAudience some Children)
```

These examples illustrate how the ontology represents a general expectation and a more specific exception.

### Multi-level Exceptions

An important feature of Movie-DefOnto is its representation of exception chains, in which an exception to a general expectation may itself have a more specific exception.

One example is the musical genre chain:

1. **Musical:** Normally has a light-hearted tone.
2. **DarkMusical:** An exception to the expectation of a light-hearted tone.
3. **SatiricalDarkMusical:** A more specific category associated with an ironic ending.
4. **CultSatiricalDarkMusical:** A further exception to the expectation of an ironic ending.

This type of modelling provides a basis for investigating how defeasible reasoning systems handle increasingly specific exceptions.

## Ontology Statistics

The following statistics are reported for the Movie/Film Ontology (MFO) version 1.0.0 analysed in the accompanying competency-question evaluation framework.

| Metric | Count |
|---|---:|
| Named classes | 250 |
| Object properties | 43 |
| Data properties | 15 |
| Individuals | 96 |
| Annotated axioms | 402 |
| Strict axioms | 313 |
| Defeasible axioms | 89 |
| Substantive defeasible axioms | 120 |
| Defeasible ranks | 0–3 |


## Use Cases

The ontology's defeasible knowledge is organised around use cases that capture general expectations and their exceptions.

The competency-question evaluation framework specifies 26 use cases:

| ID | Use case |
|---|---|
| UC-01 | High budget does not guarantee critical acclaim |
| UC-02 | Musical tone and ending — four-level defeasible chain |
| UC-03 | Comedy tone and its dark exception |
| UC-04 | Romantic comedy endings |
| UC-05 | Animation target audience |
| UC-06 | Animation technique — hand-drawn, CGI, and hybrids |
| UC-07 | Thriller tone and the psychological exception |
| UC-08 | Action protagonists and female-led action |
| UC-09 | Horror tone and psychological horror |
| UC-10 | Drama endings and ambiguity |
| UC-11 | Family films and mature family films |
| UC-12 | Documentary objectivity and bias |
| UC-13 | Science fiction settings |
| UC-14 | Sequels and genre continuity |
| UC-15 | Sequel quality relative to the original |
| UC-16 | Remake quality |
| UC-17 | Director-specific budget expectations (Nolan) |
| UC-18 | Major studio films and box-office reception |
| UC-19 | Major studio blockbuster performance — three-level chain |
| UC-20 | Star power and commercial success |
| UC-21 | Biopic historical accuracy — three-level chain |
| UC-22 | Independent film budgets — three-level chain |
| UC-23 | Trailer accuracy — three-level chain |
| UC-24 | Protagonist survival |
| UC-25 | Character development |
| UC-26 | Western moral clarity — specified but not implemented |



### DIP Evaluation Protocol

The documented evaluation procedure involves:

1. Loading the ACP ontology into Protégé with the DIP plugin enabled.
2. Checking that the defeasible annotations, ranking information, and eTransform annotations are recognised.
3. Entering the corresponding DL/DIP query.
4. Selecting Rational Closure as the reasoning semantics.
5. Executing the query.
6. Examining the returned typical superclasses and instances.
7. Recording whether the observed result matches the expected outcome.


## Development and Evaluation Tools

The following tools and technologies are associated with the development and evaluation of Movie-DefOnto:

| Tool / Technology | Purpose |
|---|---|
| Protégé | Ontology development and editing. |
| OWL / RDF | Ontology representation and serialisation. |
| Defeasible Inference Platform (DIP) | Defeasible reasoning and evaluation under Rational Closure. |
| Description Logic queries | Querying and testing ontology knowledge. |
| OOPS! | Structural evaluation and identification of ontology pitfalls. |

## Repository Contents

The repository contains the ontology and its supporting documentation and evaluation artefacts.

The principal artefacts associated with Movie-DefOnto include:

| Artefact | Description |
|---|---|
| `movie-defonto.rdf` | RDF representation of the Movie/Film Ontology. |
| `MFO_Entity_Descriptions_v1.xlsx` | Spreadsheet containing entity identifiers, labels, parent classes, and descriptions. |
| `DBox - Defeasible Statements.txt` | Document containing the defeasible statements used to specify general expectations and exceptions. |
| `movie-defonto_CQ_Catalogue.xlsx` | Companion competency-question catalogue. |

File names and locations may change between repository releases. Please refer to the repository directories for the latest versions.

## Intended Use

Movie-DefOnto is intended to support:

- Research into defeasible ontology engineering.
- Investigation of how general expectations and exceptions can be represented in ontologies.
- Evaluation and comparison of defeasible reasoning approaches.
- Testing of reasoning behaviour across multiple levels of exceptions.
- Further research into realistic, reusable ontology resources for non-monotonic reasoning.

The ontology is provided as a research resource and may be extended to cover additional concepts, relationships, and exception patterns in the movie and film domain.

## Related Resources

Movie-DefOnto is one of three domain-scale defeasible ontologies developed as part of the research on designing realistic defeasible ontologies.

The other resources are:

- **ACP-DefOnto:** Access Control and Policy ontology.
- **Edu-DefOnto:** Education and Learning Pathways ontology.

Together, these resources cover different domains and provide a basis for investigating the development and evaluation of defeasible ontologies.

## Citation

If you use Movie-DefOnto in your research, please cite the associated research publication:

```text
Chama, V. et al. Towards Realistic Defeasible Ontologies: Methodological Foundations and Three Domain-Scale Resources.
[Publication details to be added.]
```

## Maintainer

**Victoria Chama**

GitHub: [VictoriaChama](https://github.com/VictoriaChama)

Email: vchama@cs.uct.ac.za
