# OOPS! Results – Edu-DefOnto

This report records the pitfalls detected by the Ontology Pitfall Scanner (OOPS!) for **Edu-DefOnto**. Pitfall identifiers, severity levels, counts, and affected entities below reflect the supplied scanner output. The assessment notes distinguish scanner warnings from confirmed modelling errors.

## Summary

| Pitfall | Description | Severity | Reported occurrences |
|---|---|---:|---:|
| P04 | Creating unconnected ontology elements | Minor | 9 |
| P10 | Missing disjointness | Important | Ontology-wide |
| P11 | Missing domain or range in properties | Important | 43 |
| P13 | Inverse relationships not explicitly declared | Minor | 43 |
| P24 | Using recursive definitions | Important | 1 |
| P41 | No license declared | Important | Ontology-wide |

---

## Results for P04: Creating unconnected ontology elements

**Severity:** Minor  
**Reported occurrences:** 9

Ontology elements (classes, object properties and datatype properties) are created in isolation, with no relation to the rest of the ontology.

OOPS! identified:

- [`NotRetainsLongTermKnowledge`](https://w3id.org/defeasible/edu-defonto/#NotRetainsLongTermKnowledge)
- [`Person`](https://w3id.org/defeasible/edu-defonto/#Person)
- [`Condition`](https://w3id.org/defeasible/edu-defonto/#Condition)
- [`LearningActivity`](https://w3id.org/defeasible/edu-defonto/#LearningActivity)
- [`Pedagogy`](https://w3id.org/defeasible/edu-defonto/#Pedagogy)
- [`Resource`](https://w3id.org/defeasible/edu-defonto/#Resource)
- [`Assessment`](https://w3id.org/defeasible/edu-defonto/#Assessment)
- [`Feature`](https://w3id.org/defeasible/edu-defonto/#Feature)
- [`Course`](https://w3id.org/defeasible/edu-defonto/#Course)

### Explanation and assessment

The flagged set includes several high-level domain classes. Check each against the intended class hierarchy and its use in restrictions, axioms, and property domains or ranges. A class may be intentionally general or may participate in relationships that the scanner's connectivity check does not recognise. Treat this as a prompt for structural inspection, not proof that all nine elements are genuinely isolated. In particular, verify the intended placement of `NotRetainsLongTermKnowledge` as a defeasible exception class.

## Results for P10: Missing disjointness

**Severity:** Important  
**Reported occurrences:** Ontology-wide

The ontology lacks disjointness axioms between classes or between properties that should be defined as disjoint. This pitfall applies to the ontology as a whole rather than to specific elements.

### Explanation and assessment

Review whether any classes or properties represent mutually exclusive categories. Not every pair needs to be disjoint: add disjointness only where the domain semantics justify it. In a defeasible ontology, avoid strict disjointness axioms that would unintentionally rule out combinations needed to represent exceptions.

## Results for P11: Missing domain or range in properties

**Severity:** Important  
**Reported occurrences:** 43

Object and/or datatype properties without a domain or range (or without either) are included in the ontology.

OOPS! identified:

- [`hasFunding`](https://w3id.org/defeasible/edu-defonto/#hasFunding)
- [`hasPrerequisite`](https://w3id.org/defeasible/edu-defonto/#hasPrerequisite)
- [`studiedVia`](https://w3id.org/defeasible/edu-defonto/#studiedVia)
- [`participatesIn`](https://w3id.org/defeasible/edu-defonto/#participatesIn)
- [`hasOutcome`](https://w3id.org/defeasible/edu-defonto/#hasOutcome)
- [`increasesUnderstanding`](https://w3id.org/defeasible/edu-defonto/#increasesUnderstanding)
- [`supervises`](https://w3id.org/defeasible/edu-defonto/#supervises)
- [`improvesUnderstanding`](https://w3id.org/defeasible/edu-defonto/#improvesUnderstanding)
- [`increasesEmployability`](https://w3id.org/defeasible/edu-defonto/#increasesEmployability)
- [`hasEffect`](https://w3id.org/defeasible/edu-defonto/#hasEffect)
- [`hasPriorKnowledgeLevel`](https://w3id.org/defeasible/edu-defonto/#hasPriorKnowledgeLevel)
- [`hasSupervisor`](https://w3id.org/defeasible/edu-defonto/#hasSupervisor)
- [`hasHigherProgressLikelihood`](https://w3id.org/defeasible/edu-defonto/#hasHigherProgressLikelihood)
- [`teaches`](https://w3id.org/defeasible/edu-defonto/#teaches)
- [`hasFeature`](https://w3id.org/defeasible/edu-defonto/#hasFeature)
- [`increasesEngagementOf`](https://w3id.org/defeasible/edu-defonto/#increasesEngagementOf)
- [`isHarmedBy`](https://w3id.org/defeasible/edu-defonto/#isHarmedBy)
- [`givesFeedbackTo`](https://w3id.org/defeasible/edu-defonto/#givesFeedbackTo)
- [`improvesRetention`](https://w3id.org/defeasible/edu-defonto/#improvesRetention)
- [`isTaughtVia`](https://w3id.org/defeasible/edu-defonto/#isTaughtVia)
- [`improvesDevelopment`](https://w3id.org/defeasible/edu-defonto/#improvesDevelopment)
- [`revealsMastery`](https://w3id.org/defeasible/edu-defonto/#revealsMastery)
- [`hasHigherAverageOutcome`](https://w3id.org/defeasible/edu-defonto/#hasHigherAverageOutcome)
- [`reducesRoteMemorization`](https://w3id.org/defeasible/edu-defonto/#reducesRoteMemorization)
- [`receivedFeedback`](https://w3id.org/defeasible/edu-defonto/#receivedFeedback)
- [`benefitsFrom`](https://w3id.org/defeasible/edu-defonto/#benefitsFrom)
- [`appliedToTask`](https://w3id.org/defeasible/edu-defonto/#appliedToTask)
- [`hasDelayBecauseOf`](https://w3id.org/defeasible/edu-defonto/#hasDelayBecauseOf)
- [`hasParticipant`](https://w3id.org/defeasible/edu-defonto/#hasParticipant)
- [`learnsEffectively`](https://w3id.org/defeasible/edu-defonto/#learnsEffectively)
- [`hasTutor`](https://w3id.org/defeasible/edu-defonto/#hasTutor)
- [`increasesMotivationOf`](https://w3id.org/defeasible/edu-defonto/#increasesMotivationOf)
- [`isAsEffectiveAs`](https://w3id.org/defeasible/edu-defonto/#isAsEffectiveAs)
- [`collaboratesWith`](https://w3id.org/defeasible/edu-defonto/#collaboratesWith)
- [`hasGraspOf`](https://w3id.org/defeasible/edu-defonto/#hasGraspOf)
- [`hasDuration`](https://w3id.org/defeasible/edu-defonto/#hasDuration)
- [`hasCondition`](https://w3id.org/defeasible/edu-defonto/#hasCondition)
- [`producesOutcome`](https://w3id.org/defeasible/edu-defonto/#producesOutcome)
- [`scoresOn`](https://w3id.org/defeasible/edu-defonto/#scoresOn)
- [`improvesOutcome`](https://w3id.org/defeasible/edu-defonto/#improvesOutcome)
- [`retainsLongTerm`](https://w3id.org/defeasible/edu-defonto/#retainsLongTerm)
- [`studiesWith`](https://w3id.org/defeasible/edu-defonto/#studiesWith)
- [`hasInstructor`](https://w3id.org/defeasible/edu-defonto/#hasInstructor)

OOPS! notes that resolving this pitfall may lead to new results for other pitfalls and suggestions, and recommends rescanning after changes.

### Explanation and assessment

Review each property to determine whether the missing declaration is accidental or intentional. Domain and range axioms document intended usage and can support reasoning, but in OWL they also have logical consequences: they can cause types to be inferred for individuals using a property. Ensure that declarations reflect the property's intended semantics and actual use. This is especially important for properties reused across different educational concepts or modelling branches. Do not add broad or conjunctive domain/range axioms solely to silence the scanner, as they may introduce unintended inferences or modelling problems.

## Results for P13: Inverse relationships not explicitly declared

**Severity:** Minor  
**Reported occurrences:** 43

This pitfall appears when a relationship, except one defined as a symmetric property using `owl:SymmetricProperty`, does not have an inverse relationship (`owl:inverseOf`) declared within the ontology.

OOPS! identified:

- [`hasInstructor`](https://w3id.org/defeasible/edu-defonto/#hasInstructor)
- [`studiesWith`](https://w3id.org/defeasible/edu-defonto/#studiesWith)
- [`retainsLongTerm`](https://w3id.org/defeasible/edu-defonto/#retainsLongTerm)
- [`improvesOutcome`](https://w3id.org/defeasible/edu-defonto/#improvesOutcome)
- [`scoresOn`](https://w3id.org/defeasible/edu-defonto/#scoresOn)
- [`producesOutcome`](https://w3id.org/defeasible/edu-defonto/#producesOutcome)
- [`hasCondition`](https://w3id.org/defeasible/edu-defonto/#hasCondition)
- [`hasDuration`](https://w3id.org/defeasible/edu-defonto/#hasDuration)
- [`hasGraspOf`](https://w3id.org/defeasible/edu-defonto/#hasGraspOf)
- [`collaboratesWith`](https://w3id.org/defeasible/edu-defonto/#collaboratesWith)
- [`isAsEffectiveAs`](https://w3id.org/defeasible/edu-defonto/#isAsEffectiveAs)
- [`increasesMotivationOf`](https://w3id.org/defeasible/edu-defonto/#increasesMotivationOf)
- [`hasTutor`](https://w3id.org/defeasible/edu-defonto/#hasTutor)
- [`learnsEffectively`](https://w3id.org/defeasible/edu-defonto/#learnsEffectively)
- [`hasParticipant`](https://w3id.org/defeasible/edu-defonto/#hasParticipant)
- [`hasDelayBecauseOf`](https://w3id.org/defeasible/edu-defonto/#hasDelayBecauseOf)
- [`appliedToTask`](https://w3id.org/defeasible/edu-defonto/#appliedToTask)
- [`benefitsFrom`](https://w3id.org/defeasible/edu-defonto/#benefitsFrom)
- [`receivedFeedback`](https://w3id.org/defeasible/edu-defonto/#receivedFeedback)
- [`reducesRoteMemorization`](https://w3id.org/defeasible/edu-defonto/#reducesRoteMemorization)
- [`hasHigherAverageOutcome`](https://w3id.org/defeasible/edu-defonto/#hasHigherAverageOutcome)
- [`revealsMastery`](https://w3id.org/defeasible/edu-defonto/#revealsMastery)
- [`improvesDevelopment`](https://w3id.org/defeasible/edu-defonto/#improvesDevelopment)
- [`isTaughtVia`](https://w3id.org/defeasible/edu-defonto/#isTaughtVia)
- [`improvesRetention`](https://w3id.org/defeasible/edu-defonto/#improvesRetention)
- [`givesFeedbackTo`](https://w3id.org/defeasible/edu-defonto/#givesFeedbackTo)
- [`isHarmedBy`](https://w3id.org/defeasible/edu-defonto/#isHarmedBy)
- [`increasesEngagementOf`](https://w3id.org/defeasible/edu-defonto/#increasesEngagementOf)
- [`hasFeature`](https://w3id.org/defeasible/edu-defonto/#hasFeature)
- [`teaches`](https://w3id.org/defeasible/edu-defonto/#teaches)
- [`hasHigherProgressLikelihood`](https://w3id.org/defeasible/edu-defonto/#hasHigherProgressLikelihood)
- [`hasSupervisor`](https://w3id.org/defeasible/edu-defonto/#hasSupervisor)
- [`hasPriorKnowledgeLevel`](https://w3id.org/defeasible/edu-defonto/#hasPriorKnowledgeLevel)
- [`hasEffect`](https://w3id.org/defeasible/edu-defonto/#hasEffect)
- [`increasesEmployability`](https://w3id.org/defeasible/edu-defonto/#increasesEmployability)
- [`improvesUnderstanding`](https://w3id.org/defeasible/edu-defonto/#improvesUnderstanding)
- [`supervises`](https://w3id.org/defeasible/edu-defonto/#supervises)
- [`increasesUnderstanding`](https://w3id.org/defeasible/edu-defonto/#increasesUnderstanding)
- [`hasOutcome`](https://w3id.org/defeasible/edu-defonto/#hasOutcome)
- [`participatesIn`](https://w3id.org/defeasible/edu-defonto/#participatesIn)
- [`studiedVia`](https://w3id.org/defeasible/edu-defonto/#studiedVia)
- [`hasPrerequisite`](https://w3id.org/defeasible/edu-defonto/#hasPrerequisite)
- [`hasFunding`](https://w3id.org/defeasible/edu-defonto/#hasFunding)

### Explanation and assessment

Not every property necessarily requires an inverse. An inverse is useful when the reverse relationship has a meaningful interpretation and is useful for querying or modelling. For example, `hasInstructor` may have a meaningful inverse such as `instructs`. A genuinely reciprocal relationship such as collaboration may instead be modelled as symmetric, if that matches its intended semantics. Add inverse or symmetric-property axioms only where justified; do not create artificial relationships merely to eliminate the warning.

## Results for P24: Using recursive definitions

**Severity:** Important  
**Reported occurrences:** 1

An ontology element is used in its own definition. OOPS! identified:

- [`Knowledge`](https://w3id.org/defeasible/edu-defonto/#Knowledge)

### Explanation and assessment

Inspect the definition of `Knowledge` in the RDF/OWL representation to establish how the class refers to itself and whether the recursion is intentional. Recursive descriptions are not automatically invalid in every modelling context, but an unintended self-reference can make a definition difficult to interpret or lead to unexpected reasoning behaviour. Review the relevant axiom in Protégé against the intended meaning of `Knowledge` before changing it.

## Results for P41: No license declared

**Severity:** Important  
**Reported occurrences:** Ontology-wide

The ontology metadata omits information about the license that applies to the ontology. This pitfall applies to the ontology as a whole.

### Explanation and assessment

Select and declare an appropriate license in the ontology metadata. The declaration should be consistent with the repository's `LICENSE` file and any requirements applying to third-party material included in the ontology. Do not add a license identifier until the licensing choice has been confirmed.

## Overall observations

The scan identified six categories of pitfalls. The most frequent element-level findings concern properties without explicitly declared domains or ranges (P11: 43 cases) and properties without explicitly declared inverse relationships (P13: 43 cases). P04 identified nine potentially unconnected elements, while P24 identified one recursive definition involving `Knowledge`. P10 and P41 apply to the ontology as a whole.

These results are a structural quality-assessment checklist, not a direct count of ontology errors. Each finding requires review against the intended domain semantics and the consequences of adding or changing OWL axioms. In particular, domain, range, disjointness, inverse, and symmetry axioms should be introduced only when they accurately express the intended model.

## Source

OOPS! Ontology Pitfall Scanner results for Edu-DefOnto, supplied for this evaluation.
