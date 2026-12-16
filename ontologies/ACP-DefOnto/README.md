
# ACP-DefOnto: A Defeasible Access Control and Policy Ontology

## Overview

**ACP-DefOnto** is a domain-scale defeasible ontology designed to represent access control policies, permissions, restrictions, and contextual exceptions across a range of organisational and operational domains.

Traditional access control systems commonly rely on predefined rules that determine whether a user, role, or system is permitted to perform an action on a resource. However, real-world access control policies are rarely governed by simple, unconditional rules. Permissions may depend on contextual circumstances, organisational roles, security clearance, authorisation, operational status, and exceptional situations.

For example, an employee may normally be permitted to access an internal resource, but that permission may be restricted when the employee is under investigation. Conversely, an emergency situation or an explicit override from an authorised person may reinstate access that would otherwise be denied.

ACP-DefOnto represents these situations through defeasible knowledge representation. It combines a classical ontology structure with defeasible statements, allowing general access policies to be overridden by more specific conditions.

The ontology is developed as part of the research on **Designing Realistic Defeasible Ontologies** and serves as a domain resource for investigating how defeasible reasoning systems represent and resolve interacting permissions, restrictions, and exceptions.

## Objectives

ACP-DefOnto has two main objectives:

1. **Domain representation:** To provide a structured representation of access control and policy knowledge, including users, roles, resources, permissions, restrictions, authorisations, security conditions, and operational contexts.

2. **Defeasible reasoning evaluation:** To provide a realistic and challenging resource for investigating how defeasible reasoning systems handle policy exceptions, contextual overrides, and increasingly specific permission and denial conditions.


## Domain Coverage

ACP-DefOnto represents access control and policy knowledge across multiple application domains. Its use cases extend beyond conventional organisational access control to include operational technology, healthcare, government, cybersecurity, finance, and other contexts.

| Domain area | Description |
|---|---|
| Users and roles | Employees, administrators, contractors, doctors, analysts, drivers, and other role-based entities. |
| Resources | Documents, patient records, audit logs, system configurations, network services, physical premises, and other protected resources. |
| Permissions and restrictions | Access permissions, command execution, system operations, resource access, and explicit denial conditions. |
| Authorisation and approval | Approval from supervisors, managers, judges, dispatchers, administrators, and other authorised authorities. |
| Security and clearance | Security clearance levels, confidentiality classifications, need-to-know requirements, credentials, and security restrictions. |
| Operational contexts | Emergency situations, maintenance windows, investigations, production freezes, network conditions, and other contextual factors. |
| System and infrastructure security | Access to development tools, production environments, network segments, industrial control systems, and critical infrastructure. |
| Compliance and auditing | Audit requirements, data protection, investigations, financial controls, and compliance-related restrictions. |
| Physical and emergency access | Access to buildings, restricted lanes, emergency facilities, and other physical resources. |
| Government and national security | Classified documents, intelligence resources, national security restrictions, and judicial or presidential authorisations. |

### Application Domains

The competency-question evaluation framework identifies 14 broad application domains represented through 31 use cases. These include:

- Energy and power grid operations.
- Autonomous vehicles.
- Aviation.
- Legal and judiciary.
- Compliance and auditing.
- Customer service and finance.
- DevOps and software engineering.
- IT operations and patching.
- Network security.
- Healthcare.
- Emergency services.
- Human resources.
- Physical security.
- Government and intelligence.
- HR and data protection.
- IT administration.
- Fleet management.
- IT security and legacy systems.
- E-commerce.
- System administration.
- Operational technology and industrial security.
- Education.
- Cybersecurity.
- Finance and segregation of duties.
- Software engineering and quality assurance.
- Audit and accounting.
- Government and classified access.
- E-commerce and online marketplaces.

The framework groups these scenarios into 14 application domains, with several domains containing more than one use case.

## Knowledge Representation

ACP-DefOnto combines **strict axioms** and **defeasible axioms**.

### Strict Knowledge

Strict axioms represent structural and domain relationships that are intended to hold unconditionally within the ontology.

These include:

- Class hierarchies for users, roles, resources, and permissions.
- Relationships between users and their assigned roles.
- Relationships between resources and their security classifications.
- Relationships between permissions, actions, and protected resources.
- Relationships between authorisation authorities and approval conditions.
- Relationships between entities and their operational contexts.

### Defeasible Knowledge

Defeasible axioms represent access control policies that normally apply but may be overridden when more specific circumstances arise.

These statements allow the ontology to represent both permissions and denials, depending on the conditions associated with a particular user, resource, or operational context.

For example, a general policy may permit an authorised grid operator to issue grid control commands. However, a peak overload risk may result in denial. Further conditions, such as supervisor approval, a high failure risk prediction, or the status of an AI fail-safe system, may subsequently change the expected outcome.

Illustrative representation:

```text
AuthorizedGridOperator SubClassOf
    canIssueCommand some GridControlCommand

AuthorizedGridOperator and
(isInContextOf some PeakOverloadRiskContext)
SubClassOf
    not (canIssueCommand some GridControlCommand)
```

The first statement represents the general permission, while the second represents a more specific denial condition.

Another example concerns access to a system configuration resource:

```text
NewAdmin and
(hasStatus some ProbationPeriod)
SubClassOf
    not (canAccess some SystemConfiguration)
```

This represents a restriction on newly appointed administrators who are still within their probation period.

### Multi-level Exceptions and Policy Overrides

A central feature of ACP-DefOnto is its representation of multi-level defeasible chains. These chains model situations in which a general permission or denial is successively modified by increasingly specific circumstances.

The ontology includes chains in which conclusions alternate between **PERMIT** and **DENY** as additional conditions are introduced.

For example, the Energy / Power Grid use case (UC-01) illustrates a six-level reasoning chain:

1. **Default permission:** An authorised grid operator can normally issue grid control commands.
2. **First exception:** A peak overload risk results in denial.
3. **Second exception:** Supervisor approval reinstates the permission.
4. **Third exception:** A high failure risk prediction results in denial again.
5. **Fourth exception:** An active AI fail-safe system reinstates the permission.
6. **Fifth exception:** An outdated and unverified fail-safe status results in denial.

This chain demonstrates how access control decisions can depend on several interacting conditions, rather than a single permission or restriction.

Other use cases explore:

- Emergency access to patient records.
- Access to classified government documents.
- Restrictions on administrators during probation.
- Access to audit logs during investigations.
- Permissions for emergency vehicles.
- Remote access to operational technology systems.
- Software deployment restrictions during production freezes.
- Financial transaction controls and segregation of duties.

These scenarios provide a basis for evaluating how defeasible reasoning systems resolve conflicting and increasingly specific policy conditions.

## Ontology Statistics

The accompanying ACP competency-question evaluation framework reports the following statistics for the analysed ontology and evaluation artefacts.

| Metric | Count |
|---|---:|
| Named classes | 342 |
| Defeasible use cases | 31 |
| Application domains | 14 |
| Defeasible chain statements | 106 |
| Maximum defeasible chain depth | 5 levels |

The 106 defeasible chain statements are organised into 31 use cases. The chains vary in depth:

| Chain depth | Number of use cases |
|---|---:|
| 1-level chains | 10 |
| 2-level chains | 8 |
| 3-level chains | 5 |
| 4-level chains | 6 |
| 5-level chains | 2 |
| **Total** | **31** |

## Use Cases

ACP-DefOnto is organised around 31 use cases that represent access control decisions across different application domains.

| ID | Application domain / use case |
|---|---|
| UC-01 | Energy / Power Grid |
| UC-02 | Autonomous Vehicles |
| UC-03 | Aviation |
| UC-04 | Legal / Judiciary |
| UC-05 | Compliance / Audit |
| UC-06 | Customer Service / Finance |
| UC-07 | DevOps / Software Engineering |
| UC-08 | IT Operations / Patching |
| UC-09 | Network Security |
| UC-10 | Healthcare |
| UC-11 | Emergency Services |
| UC-12 | Human Resources |
| UC-13 | Physical Security |
| UC-14 | Government / Intelligence |
| UC-15 | HR / Data Protection |
| UC-16 | IT Administration |
| UC-17 | Fleet Management |
| UC-18 | IT Security / Legacy Systems |
| UC-19 | E-Commerce |
| UC-20 | System Administration |
| UC-21 | Network Security (Traffic) |
| UC-22 | Healthcare / Psychiatry |
| UC-23 | OT / Industrial Security |
| UC-24 | Education |
| UC-25 | Intelligence / National Security |
| UC-26 | Cybersecurity |
| UC-27 | Finance / Segregation of Duties |
| UC-28 | Software Engineering / QA |
| UC-29 | Audit / Accounting |
| UC-30 | Government / Classified Access |
| UC-31 | E-Commerce / Marketplace |

Each use case contains one or more defeasible statements that describe how a general permission or restriction changes under more specific circumstances.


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

The following tools and technologies are associated with the development and evaluation of ACP-DefOnto:

| Tool / Technology | Purpose |
|---|---|
| Protégé | Ontology development and editing. |
| OWL / RDF | Ontology representation and serialisation. |
| Defeasible Inference Platform (DIP) | Defeasible reasoning and evaluation under Rational Closure. |
| Description Logic queries | Querying and testing access control knowledge. |
| OOPS! | Structural evaluation and identification of ontology pitfalls. |

## Repository Contents

The repository contains the ontology and its supporting documentation and evaluation artefacts.

The principal artefacts associated with ACP-DefOnto include:

| Artefact | Description |
|---|---|
| `acp-defonto.rdf` | RDF representation of the Access Control Policy ontology used by the evaluation framework. |
| `DBox - Defeasible Statements.txt` | Document containing the defeasible statements associated with the 31 use cases. |
| `CQ_Evaluation_Framework.pdf` | Competency-question evaluation framework documenting the use cases, defeasible chains, DL/DIP queries, expected outcomes, and evaluation protocol. |

File names and locations may change between repository releases. Please refer to the repository directories for the latest versions.

## Intended Use

ACP-DefOnto is intended to support:

- Research into defeasible ontology engineering.
- Representation of access control policies involving exceptions and contextual conditions.
- Investigation of permission and denial conflicts.
- Evaluation of reasoning systems that support defeasible knowledge.
- Testing of multi-level exception chains and policy overrides.
- Competency-question-based evaluation of defeasible ontologies.
- Research into non-monotonic reasoning in security, organisational, and operational domains.
- Development and comparison of approaches for representing complex access control policies.

The ontology is provided as a research resource and may be extended to represent additional access control scenarios, policy conditions, and exception patterns.

## Related Resources

ACP-DefOnto is one of three domain-scale defeasible ontologies developed as part of the research on designing realistic defeasible ontologies.

The other resources are:

- **Movie-DefOnto:** Movie and Film ontology.
- **Edu-DefOnto:** Education and Learning Pathways ontology.

Together, these resources cover different domains and provide a basis for investigating the development and evaluation of defeasible ontologies.

## Citation

If you use ACP-DefOnto in your research, please cite the associated research publication:

```text
Chama, V. et al. Towards Realistic Defeasible Ontologies: Methodological Foundations and Three Domain-Scale Resources.
[Publication details to be added.]
```


## Maintainer

**Victoria Chama**

GitHub: [VictoriaChama](https://github.com/VictoriaChama)

Email: vchama@cs.uct.ac.za