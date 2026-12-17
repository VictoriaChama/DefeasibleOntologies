# OOPS! Evaluation Results — Movie-DefOnto

## Overview

This document records the pitfalls detected by the OntOlogy Pitfall Scanner! (OOPS!) for **Movie-DefOnto**. It preserves the scanner's reported pitfall codes, severity levels, counts, and affected ontology elements.

OOPS! findings are potential modelling or documentation issues. They should be reviewed in the context of the ontology's intended semantics; a detected pitfall does not automatically mean that the ontology is incorrect.

**Ontology IRI namespace:** `https://w3id.org/defeasible/movie-defonto#`

## Summary of detected pitfalls

| Pitfall | Description | Severity | Scanner result |
|---|---|---:|---:|
| P04 | Creating unconnected ontology elements | Minor | 3 cases |
| P08 | Missing annotations | Minor | 14 cases |
| P10 | Missing disjointness | Important | Ontology-wide |
| P13 | Inverse relationships not explicitly declared | Minor | 33 cases |
| P22 | Using different naming conventions in the ontology | Minor | Ontology-wide |
| P41 | No license declared | Important | Ontology-wide |

---

## P04: Creating unconnected ontology elements

**Severity:** Minor  
**Number of cases:** 3

OOPS! reports ontology elements that are isolated, with no relation to the rest of the ontology.

### Affected elements

- [`Satire`](https://w3id.org/defeasible/movie-defonto#Satire)
- [`MovieQuality`](https://w3id.org/defeasible/movie-defonto#MovieQuality)
- [`MovieElements`](https://w3id.org/defeasible/movie-defonto#MovieElements)

### Assessment

These elements should be checked against the intended class hierarchy and property structure. In particular, determine whether each class is expected to have a superclass, subclass, or relevant property relationship. A class may be intentionally broad or used as a classification category, but it should still be connected to the ontology where the domain model requires such a connection. The scanner result alone does not establish whether any of the three elements is incorrectly modelled.

---

## P08: Missing annotations

**Severity:** Minor  
**Number of cases:** 14

OOPS! reports ontology elements that have no human-readable annotation such as `rdfs:label`, `rdfs:comment`, or `skos:definition`.

### Affected elements

- [`EndTragically`](https://w3id.org/defeasible/movie-defonto#EndTragically)
- [`LightheartedTone`](https://w3id.org/defeasible/movie-defonto#LightheartedTone)
- [`NotHighBudgetProductionMovie`](https://w3id.org/defeasible/movie-defonto#NotHighBudgetProductionMovie)
- [`BoxOfficeHit`](https://w3id.org/defeasible/movie-defonto#BoxOfficeHit)
- [`NotLightHeartedTone`](https://w3id.org/defeasible/movie-defonto#NotLightHeartedTone)
- [`TargetedTowadsAdultAudience`](https://w3id.org/defeasible/movie-defonto#TargetedTowadsAdultAudience)
- [`HighBudgetProductionMovie`](https://w3id.org/defeasible/movie-defonto#HighBudgetProductionMovie)
- [`Satire`](https://w3id.org/defeasible/movie-defonto#Satire)
- [`NotTargetedTowadsChildrenAudience`](https://w3id.org/defeasible/movie-defonto#NotTargetedTowadsChildrenAudience)
- [`FemaleProtagonist`](https://w3id.org/defeasible/movie-defonto#FemaleProtagonist)
- [`NotTragicEnding`](https://w3id.org/defeasible/movie-defonto#NotTragicEnding)
- [`MaleProtagonist`](https://w3id.org/defeasible/movie-defonto#MaleProtagonist)
- [`TargetedTowadsChildrenAudience`](https://w3id.org/defeasible/movie-defonto#TargetedTowadsChildrenAudience)
- [`NotBoxOfficeHit`](https://w3id.org/defeasible/movie-defonto#NotBoxOfficeHit)

### Assessment

Add suitable labels and concise descriptions to the affected elements so that their intended meanings are clear to ontology users. This is particularly useful for defeasible concepts and exception classes, where the distinction between a default category and its exception should be understandable without relying only on the class identifier. The scanner identifies missing annotations; it does not assess whether the underlying class definitions are logically correct.

---

## P10: Missing disjointness

**Severity:** Important  
**Scope:** Ontology-wide

OOPS! reports that the ontology lacks disjointness axioms between classes or between properties that should be defined as disjoint.

### Assessment

Review the class and property model to identify pairs or groups that are intended to be mutually exclusive. Add disjointness axioms only where this exclusivity is part of the domain semantics. In Movie-DefOnto, this review should take particular care with classes used to represent defaults and exceptions: an exception class is not necessarily disjoint from its more general class, and adding disjointness indiscriminately could introduce unintended consequences for the intended hierarchy and reasoning behaviour.

The ontology-wide scanner result does not identify which particular classes or properties should be disjoint.

---

## P13: Inverse relationships not explicitly declared

**Severity:** Minor  
**Number of cases:** 33

OOPS! reports object properties that do not have an explicitly declared inverse relationship using `owl:inverseOf`. The pitfall excludes properties declared as symmetric.

### Affected properties

- [`hasCinematographer`](https://w3id.org/defeasible/movie-defonto#hasCinematographer)
- [`hasRating`](https://w3id.org/defeasible/movie-defonto#hasRating)
- [`hasActor`](https://w3id.org/defeasible/movie-defonto#hasActor)
- [`hasBudget`](https://w3id.org/defeasible/movie-defonto#hasBudget)
- [`hasTheme`](https://w3id.org/defeasible/movie-defonto#hasTheme)
- [`hasCharacter`](https://w3id.org/defeasible/movie-defonto#hasCharacter)
- [`hasReception`](https://w3id.org/defeasible/movie-defonto#hasReception)
- [`hasDirector`](https://w3id.org/defeasible/movie-defonto#hasDirector)
- [`isBasedOn`](https://w3id.org/defeasible/movie-defonto#isBasedOn)
- [`hasProductionCompany`](https://w3id.org/defeasible/movie-defonto#hasProductionCompany)
- [`hasScreenwriter`](https://w3id.org/defeasible/movie-defonto#hasScreenwriter)
- [`hasEditor`](https://w3id.org/defeasible/movie-defonto#hasEditor)
- [`hasCountryOfOrigin`](https://w3id.org/defeasible/movie-defonto#hasCountryOfOrigin)
- [`isSpinOffOf`](https://w3id.org/defeasible/movie-defonto#isSpinOffOf)
- [`hasGenre`](https://w3id.org/defeasible/movie-defonto#hasGenre)
- [`hasSoundtrack`](https://w3id.org/defeasible/movie-defonto#hasSoundtrack)
- [`undergoes`](https://w3id.org/defeasible/movie-defonto#undergoes)
- [`hasLanguage`](https://w3id.org/defeasible/movie-defonto#hasLanguage)
- [`producedBy`](https://w3id.org/defeasible/movie-defonto#producedBy)
- [`hasAward`](https://w3id.org/defeasible/movie-defonto#hasAward)
- [`usesTechnique`](https://w3id.org/defeasible/movie-defonto#usesTechnique)
- [`hasReview`](https://w3id.org/defeasible/movie-defonto#hasReview)
- [`hasTargetAudience`](https://w3id.org/defeasible/movie-defonto#hasTargetAudience)
- [`hasComposer`](https://w3id.org/defeasible/movie-defonto#hasComposer)
- [`represents`](https://w3id.org/defeasible/movie-defonto#represents)
- [`hasPlot`](https://w3id.org/defeasible/movie-defonto#hasPlot)
- [`hasReleaseDate`](https://w3id.org/defeasible/movie-defonto#hasReleaseDate)
- [`hasStyle`](https://w3id.org/defeasible/movie-defonto#hasStyle)
- [`hasSubGenre`](https://w3id.org/defeasible/movie-defonto#hasSubGenre)
- [`hasEnding`](https://w3id.org/defeasible/movie-defonto#hasEnding)
- [`hasTone`](https://w3id.org/defeasible/movie-defonto#hasTone)
- [`hasBoxOffice`](https://w3id.org/defeasible/movie-defonto#hasBoxOffice)
- [`hasSetting`](https://w3id.org/defeasible/movie-defonto#hasSetting)

### Assessment

Consider declaring inverse properties where the reverse relationship is meaningful and useful for querying or inference. For example, a property relating a movie to its director may have a corresponding property relating a director to movies directed. However, an inverse should not be created solely to eliminate a scanner warning: some relations may not need an explicitly represented reverse direction, and the appropriate inverse name and semantics must be established from the domain model.

---

## P22: Using different naming conventions in the ontology

**Severity:** Minor  
**Scope:** Ontology-wide

OOPS! reports that ontology elements do not consistently follow one naming convention, such as CamelCase or the use of delimiters such as hyphens or underscores.

### Assessment

Review the naming of classes, object properties, and datatype properties and adopt a consistent convention. The review should also consider existing identifiers used in competency questions, annotations, RDF files, and documentation. If identifiers are changed, update dependent artefacts and references consistently. The scanner reports an ontology-wide naming inconsistency but does not identify the specific elements responsible.

---

## P41: No license declared

**Severity:** Important  
**Scope:** Ontology-wide

OOPS! reports that the ontology metadata does not declare the license under which the ontology is made available.

### Assessment

Add an explicit license declaration to the ontology metadata, using the license selected for the project and ensuring that it is consistent with the repository's `LICENSE` file and any applicable third-party content. The scanner result does not specify which license should be selected.

---

## Overall assessment

The OOPS! scan reports six distinct pitfalls for Movie-DefOnto: four with element-level counts (P04, P08, and P13) and two ontology-wide modelling or metadata findings (P10, P22, and P41). The reported findings cover connectivity, annotation completeness, disjointness, inverse-property declarations, naming consistency, and license metadata.

The findings should be treated as a review checklist rather than automatic instructions to modify the ontology. Any proposed changes should preserve the intended domain semantics and, in particular, the structure of defeasible defaults and their exceptions. After making changes, rerun OOPS! and record the new scanner output separately so that the effect of each revision can be assessed.
