
# Edu-DefOnto: Education and Learning Pathways Defeasible Ontology

## Overview

**Edu-DefOnto** is a defeasible ontology representing knowledge about education, teaching and learning, assessment, learner characteristics, and educational pathways. It captures general patterns in educational contexts while allowing those patterns to be overridden by more specific circumstances.

In education, general assumptions about learning effectiveness do not always hold. For example, active learning may typically improve student understanding, but this benefit may not materialise when participants lack the necessary foundational knowledge. Similarly, internships may generally improve employability, but an internship consisting primarily of menial tasks may not provide meaningful professional development.

Traditional ontologies represent knowledge through strict axioms that hold whenever their conditions are satisfied. Edu-DefOnto extends this representation by incorporating defeasible axioms, allowing typical conclusions to be withdrawn when relevant exceptions apply.

The ontology was developed as part of the research on **Designing Realistic Defeasible Ontologies** and forms one of three domain-specific resources developed to investigate the representation and reasoning of defaults and exceptions in realistic knowledge domains.

## Objectives

Edu-DefOnto was developed to:

- Represent educational concepts, entities, and relationships across different aspects of teaching and learning.
- Capture typical relationships between pedagogical approaches, assessment practices, learner characteristics, and educational outcomes.
- Represent exceptions to general educational assumptions using defeasible axioms.
- Demonstrate how more specific circumstances can override default conclusions.
- Provide a domain-specific resource for evaluating non-monotonic reasoning in Description Logic ontologies.
- Support the development and evaluation of defeasible ontology engineering methodologies.

## Domain Coverage

The ontology covers nine principal branches of the education and learning domain:

| Top-level branch | Description |
|---|---|
| Assessment | Assessment methods, examinations, and approaches to evaluating learning. |
| Condition | Circumstances and contextual factors that influence learning and educational outcomes. |
| Course | Educational courses and programmes. |
| Feature | Characteristics and features of educational activities, resources, and assessments. |
| LearningActivity | Learning activities and experiences, including internships and collaborative learning. |
| Outcome | Educational outcomes and measures of learner achievement. |
| Pedagogy | Teaching approaches, instructional methods, and learning techniques. |
| Person | Students, researchers, tutors, instructors, and other educational participants. |
| Resource | Learning materials, educational resources, and credentials. |

The ontology contains **136 named classes** and models 20 defeasible use cases across several areas of education.

### Application Areas

The use cases cover the following educational themes:

- **Pedagogical effectiveness:** Active learning, gamified learning, group work, project-based learning, and spaced repetition.
- **Assessment and feedback:** Formative assessment, instructor feedback, open-book examinations, and immediate summative testing.
- **Learner characteristics:** Novice learners, learners with high prior knowledge, students who rely on rote memorisation, and students experiencing socioeconomic or personal challenges.
- **Collaborative learning:** Peer tutoring and group-based learning.
- **Digital and alternative learning:** Online courses and digital credentials.
- **Work-integrated learning:** Internships and employability.
- **Research and doctoral education:** Research supervision, PhD completion, publishing pressure, and doctoral progression.
- **Educational outcomes:** Student understanding, motivation, engagement, retention, mastery, and academic development.

## Defeasible Knowledge Representation

Edu-DefOnto distinguishes between strict knowledge and defeasible knowledge.

### Strict Axioms

Strict axioms represent domain knowledge that holds unconditionally within the ontology. They establish the class hierarchy, relationships, and other structural knowledge required to describe the education and learning domain.

### Defeasible Axioms

Defeasible axioms represent general patterns that normally hold but may be overridden when specific circumstances arise.

Each of the 20 use cases is represented through a two-level defeasible structure:

1. **Default rule (rank 0):** Represents the typical relationship or expected educational outcome.
2. **Exception rule (rank 1):** Represents a more specific circumstance that overrides the default conclusion.

The defeasible axioms are annotated with ranking and eTransform information to support their processing by the Defeasible Inference Platform (DIP).

### Example: Active Learning

A typical educational assumption is that active learning improves student understanding. However, this relationship may not hold when the participating students are unprepared.

The ontology represents this as:

**Default rule**

```text
ActiveLearning SubClassOf increasesUnderstanding some Student
```

**Exception rule**

```text
ActiveLearning and
(hasParticipant some UnpreparedStudents)
SubClassOf not (increasesUnderstanding some Student)
```

The default rule captures the expected benefit of active learning. The exception specifies a circumstance in which that conclusion is overridden.

This example illustrates how Edu-DefOnto represents educational knowledge that is generally valid but sensitive to particular learner and instructional conditions.

## Defeasible Use Cases

The ontology contains 20 defeasible use cases:

| ID | Use case | Main reasoning focus |
|---|---|---|
| UC-01 | ActiveLearning | Preparedness of participants |
| UC-02 | DigitalBadge | Recognition of credential issuers |
| UC-03 | FormativeAssessmentCycle | Delayed feedback |
| UC-04 | GamifiedLearning | Intrinsic motivation |
| UC-05 | GoodInstructorFeedback | Inconsistent or ambiguous feedback |
| UC-06 | GroupWork | Severe social anxiety |
| UC-07 | HighPriorKnowledgeLearner / NoviceLearner | Expertise and worked examples |
| UC-08 | HighSESStudent | Extreme non-academic stress |
| UC-09 | ImmediateSummativeTest | High test anxiety |
| UC-10 | Internship | Menial tasks |
| UC-11 | NoviceResearcher | Micromanaging supervision |
| UC-12 | OnlineCourse | Poor interactivity |
| UC-13 | OpenBookExam | Shallow examination questions |
| UC-14 | PeerTutoringSession | Misguided tutoring |
| UC-15 | PhDProgram | Fieldwork delays |
| UC-16 | ProjectBasedLearning | Unscaffolded projects |
| UC-17 | PublishingPhDStudent | Publishing pressure |
| UC-18 | RoteMemorizer | Rote memorisation and conceptual understanding |
| UC-19 | SmallClass | Inexperienced instructors |
| UC-20 | SpacedRepetition | Poor spacing of learning sessions |

All use cases are modelled as two-level defeasible structures, with a rank-0 default and a rank-1 exception. One use case (UC-07) uses a sibling-class contrast rather than a simple linear specialisation structure.

## Ontology Statistics

The following statistics describe the ontology and its accompanying evaluation framework.

| Metric | Value |
|---|---:|
| Named classes | 136 |
| Top-level branches | 9 |
| Defeasible use cases | 20 |
| Default rules (rank 0) | 20 |
| Exception rules (rank 1) | 20 |
| Defeasible chain statements | 40 |
| Maximum defeasible chain depth | 2 levels |

The statistics describe the ontology version analysed in the accompanying Education and Learning Pathways Competency Question Evaluation Framework.

### Reasoning Evaluation

The evaluation framework uses the Defeasible Inference Platform (DIP) with Rational Closure semantics.

The intended evaluation process is:

1. Load the ontology in Protégé with the DIP plugin.
2. Verify the defeasible annotations and ranking information.
3. Execute the default-rule competency question.
4. Introduce the relevant exception condition and execute the corresponding exception question.
5. Compare the reasoner's result with the expected outcome.
6. Record the verdict and investigate any discrepancies.

## Tools and Technologies

Edu-DefOnto was developed and evaluated using:

- **Protégé:** Ontology development and editing.
- **OWL / RDF:** Ontology representation and serialisation.
- **Defeasible Inference Platform (DIP):** Defeasible reasoning and ranked entailment.
- **Rational Closure:** Non-monotonic reasoning semantics used to resolve defaults and exceptions.
- **Manchester OWL Syntax:** Representation of competency-question queries.

## Repository Contents

The repository contains the ontology and supporting documentation for the three defeasible ontology resources.

| Artefact | Description |
|---|---|
| `edu-defonto.rdf` | RDF representation of the Access Control Policy ontology used by the evaluation framework. |
| `EDU_Entity_Descriptions.xlsx` | Spreadsheet containing entity identifiers, labels, parent classes, and descriptions. |
| `DBox - Defeasible Statements.txt` | Document containing the defeasible statements associated with the 20 use cases. |
| `edu-defonto_CQ_Catalogue.xlsx` | Competency-question evaluation framework documenting the use cases, defeasible chains and DL/DIP queries. |

File names and locations may change between repository releases. Please refer to the repository directories for the latest versions.


## Intended Use

Edu-DefOnto is intended to support:

- Research into defeasible ontologies and non-monotonic reasoning.
- Evaluation of reasoning systems that support defaults and exceptions.
- Investigation of how educational knowledge can be represented when general assumptions admit exceptions.
- Development and testing of defeasible ontology engineering methodologies.
- Comparative studies involving domain-specific defeasible ontology resources.

The ontology is not intended to serve as an authoritative model of educational policy or as an empirical claim that every represented default holds universally. Its rules encode typical relationships for the purpose of knowledge representation and reasoning research.

## Related Resources

Edu-DefOnto is part of a collection of three domain-specific defeasible ontologies:

- **ACP-DefOnto:** Access Control and Policy Defeasible Ontology.
- **Movie-DefOnto:** Movie and Film Defeasible Ontology.
- **Edu-DefOnto:** Education and Learning Pathways Defeasible Ontology.

Together, these resources provide different domain contexts and exception structures for investigating defeasible ontology engineering and non-monotonic reasoning.

## Citation

If you use Edu-DefOnto in your research, please cite the associated research publication:

```text
Chama, V. et al. Towards Realistic Defeasible Ontologies: Methodological Foundations and Three Domain-Scale Resources.
[Publication details to be added.]
```

## Maintainer

**Victoria Chama**

GitHub: [VictoriaChama](https://github.com/VictoriaChama)

Repository: [DefeasibleOntologies](https://github.com/VictoriaChama/DefeasibleOntologies)