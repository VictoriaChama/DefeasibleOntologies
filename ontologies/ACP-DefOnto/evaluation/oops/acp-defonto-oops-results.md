# OOPS! Results — ACP-DefOnto

This document reports the pitfalls detected by the **Ontology Pitfall Scanner (OOPS!)** for **ACP-DefOnto**. The findings below are transcribed from the scanner results supplied for this ontology.

## Summary

| Pitfall | Description | Severity | Occurrences |
|---|---|---:|---:|
| P02 | Creating synonyms as classes | Minor | 3 |
| P08 | Missing annotations | Minor | 1 |
| P10 | Missing disjointness | Important | Ontology-wide |
| P11 | Missing domain or range in properties | Important | 3 |
| P13 | Inverse relationships not explicitly declared | Minor | 88 |
| P41 | No license declared | Important | Ontology-wide |

---

## Results for P02: Creating synonyms as classes (3 cases)

Several classes whose identifiers are synonyms are created and defined as equivalent (`owl:equivalentClass`) in the same namespace. OOPS! identifies this as a potential modelling issue because synonyms for the same concept generally do not need to be represented as separate classes.

**Affected elements:**

- [`OperatesAutonomously`](https://w3id.org/defeasible/acp-defonto#OperatesAutonomously)
- [`Doctor`](https://w3id.org/defeasible/acp-defonto#Doctor)
- [`InstallSoftware`](https://w3id.org/defeasible/acp-defonto#InstallSoftware)

**Interpretation:** Review whether these pairs of equivalent classes represent genuinely distinct concepts or merely alternative names for the same concept. If they are synonyms, consider representing the alternative terms using annotation properties such as `rdfs:label`, `skos:altLabel`, or another appropriate vocabulary rather than maintaining separate equivalent classes. The appropriate treatment depends on the intended modelling semantics.

## Results for P08: Missing annotations (1 case)

This pitfall occurs when an ontology element lacks human-readable annotations that label or describe it. OOPS! checks for annotations such as `rdfs:label`, `rdfs:comment`, `skos:definition`, or equivalent descriptive metadata.

**Affected element:**

- [`UsesHospitalID`](https://w3id.org/defeasible/acp-defonto#UsesHospitalID)

The scanner reports that this element has neither an `rdfs:label` nor an `rdfs:comment` (nor a `skos:definition`).

**Interpretation:** Add a concise human-readable label and a definition or comment explaining the meaning and intended use of `UsesHospitalID`, consistent with the annotation convention used for the other ontology entities.

## Results for P10: Missing disjointness (ontology-wide)

OOPS! reports that the ontology lacks disjointness axioms between classes or between properties that should be defined as disjoint. This is an ontology-level finding and is not associated with a particular element in the scanner output.

**Interpretation:** Review the class and property model to identify concepts that are intended to be mutually exclusive. Where the domain semantics require that two classes cannot share instances, consider declaring them disjoint using appropriate OWL axioms. Disjointness should only be added where it is justified by the domain; it should not be introduced indiscriminately, since it can affect consistency and entailments.

## Results for P11: Missing domain or range in properties (3 cases)

OOPS! reports object and/or datatype properties for which a domain or range, or both, have not been specified.

**Affected properties:**

- [`uses`](https://w3id.org/defeasible/acp-defonto#uses)
- [`canViewRecord`](https://w3id.org/defeasible/acp-defonto#canViewRecord)
- [`canIssueCommand`](https://w3id.org/defeasible/acp-defonto#canIssueCommand)

**Interpretation:** Check whether the domain and range of each property are intentionally left open or whether their omission is an oversight. If the property has a clearly defined subject and object type in ACP-DefOnto, add the corresponding domain and range axioms. If it is intentionally generic, document that modelling decision. In OWL, multiple domain or range axioms are interpreted conjunctively, so adding them requires care to avoid unintentionally narrowing the classes that can participate in a relationship.

## Results for P13: Inverse relationships not explicitly declared (88 cases)

OOPS! reports relationships that do not have an explicitly declared inverse relationship (`owl:inverseOf`). The scanner excludes properties declared as symmetric. The absence of an inverse is not necessarily an error: an inverse property is useful when the reverse relationship has a meaningful interpretation or is needed for querying and navigation.

**Affected properties:**

1. [`canPerformActionOn`](https://w3id.org/defeasible/acp-defonto#canPerformActionOn)
2. [`hasTemporaryOverride`](https://w3id.org/defeasible/acp-defonto#hasTemporaryOverride)
3. [`isPerformingAction`](https://w3id.org/defeasible/acp-defonto#isPerformingAction)
4. [`orderType`](https://w3id.org/defeasible/acp-defonto#orderType)
5. [`isOverriddenBy`](https://w3id.org/defeasible/acp-defonto#isOverriddenBy)
6. [`canRestart`](https://w3id.org/defeasible/acp-defonto#canRestart)
7. [`isInContext`](https://w3id.org/defeasible/acp-defonto#isInContext)
8. [`hasStatus`](https://w3id.org/defeasible/acp-defonto#hasStatus)
9. [`originatesFrom`](https://w3id.org/defeasible/acp-defonto#originatesFrom)
10. [`isInAuditEventContext`](https://w3id.org/defeasible/acp-defonto#isInAuditEventContext)
11. [`hasFeeStatus`](https://w3id.org/defeasible/acp-defonto#hasFeeStatus)
12. [`requires`](https://w3id.org/defeasible/acp-defonto#requires)
13. [`hasPermissionToOperate`](https://w3id.org/defeasible/acp-defonto#hasPermissionToOperate)
14. [`hasAcademicStanding`](https://w3id.org/defeasible/acp-defonto#hasAcademicStanding)
15. [`hasInjunctionAgainstAccess`](https://w3id.org/defeasible/acp-defonto#hasInjunctionAgainstAccess)
16. [`relatesToDocument`](https://w3id.org/defeasible/acp-defonto#relatesToDocument)
17. [`hasDirectAccessTo`](https://w3id.org/defeasible/acp-defonto#hasDirectAccessTo)
18. [`receivesPatch`](https://w3id.org/defeasible/acp-defonto#receivesPatch)
19. [`isAllowed`](https://w3id.org/defeasible/acp-defonto#isAllowed)
20. [`hasValidCoupon`](https://w3id.org/defeasible/acp-defonto#hasValidCoupon)
21. [`hasPresidentialWaiver`](https://w3id.org/defeasible/acp-defonto#hasPresidentialWaiver)
22. [`hasAuthorizationFrom`](https://w3id.org/defeasible/acp-defonto#hasAuthorizationFrom)
23. [`possessesCredential`](https://w3id.org/defeasible/acp-defonto#possessesCredential)
24. [`hasActiveFailSafe`](https://w3id.org/defeasible/acp-defonto#hasActiveFailSafe)
25. [`hasRole`](https://w3id.org/defeasible/acp-defonto#hasRole)
26. [`isInContextOf`](https://w3id.org/defeasible/acp-defonto#isInContextOf)
27. [`isGranted`](https://w3id.org/defeasible/acp-defonto#isGranted)
28. [`hasSoleControlOver`](https://w3id.org/defeasible/acp-defonto#hasSoleControlOver)
29. [`hasCapability`](https://w3id.org/defeasible/acp-defonto#hasCapability)
30. [`isAuthorizedForStandby`](https://w3id.org/defeasible/acp-defonto#isAuthorizedForStandby)
31. [`hasSecurityPatchingPolicy`](https://w3id.org/defeasible/acp-defonto#hasSecurityPatchingPolicy)
32. [`usesAuthentication`](https://w3id.org/defeasible/acp-defonto#usesAuthentication)
33. [`isOnActiveCall`](https://w3id.org/defeasible/acp-defonto#isOnActiveCall)
34. [`canLaunchListing`](https://w3id.org/defeasible/acp-defonto#canLaunchListing)
35. [`hasUpgrade`](https://w3id.org/defeasible/acp-defonto#hasUpgrade)
36. [`hasNeedToKnowForDocument`](https://w3id.org/defeasible/acp-defonto#hasNeedToKnowForDocument)
37. [`hasSecurityClearance`](https://w3id.org/defeasible/acp-defonto#hasSecurityClearance)
38. [`waivesCIRestrictionForAccess`](https://w3id.org/defeasible/acp-defonto#waivesCIRestrictionForAccess)
39. [`hasConfidentialityFlag`](https://w3id.org/defeasible/acp-defonto#hasConfidentialityFlag)
40. [`appliesToAnalyst`](https://w3id.org/defeasible/acp-defonto#appliesToAnalyst)
41. [`canIssueCommand`](https://w3id.org/defeasible/acp-defonto#canIssueCommand)
42. [`hasPersistentComplaints`](https://w3id.org/defeasible/acp-defonto#hasPersistentComplaints)
43. [`isClearedBy`](https://w3id.org/defeasible/acp-defonto#isClearedBy)
44. [`hasTemporaryAccessGrant`](https://w3id.org/defeasible/acp-defonto#hasTemporaryAccessGrant)
45. [`isDuring`](https://w3id.org/defeasible/acp-defonto#isDuring)
46. [`isAccessAuthorizedBy`](https://w3id.org/defeasible/acp-defonto#isAccessAuthorizedBy)
47. [`canAccess`](https://w3id.org/defeasible/acp-defonto#canAccess)
48. [`hasOrderFrom`](https://w3id.org/defeasible/acp-defonto#hasOrderFrom)
49. [`hasTransactionStatus`](https://w3id.org/defeasible/acp-defonto#hasTransactionStatus)
50. [`canViewRecord`](https://w3id.org/defeasible/acp-defonto#canViewRecord)
51. [`hasSubcontractor`](https://w3id.org/defeasible/acp-defonto#hasSubcontractor)
52. [`isConnectedToNetworkType`](https://w3id.org/defeasible/acp-defonto#isConnectedToNetworkType)
53. [`hasTarget`](https://w3id.org/defeasible/acp-defonto#hasTarget)
54. [`canPrescribe`](https://w3id.org/defeasible/acp-defonto#canPrescribe)
55. [`hasTime`](https://w3id.org/defeasible/acp-defonto#hasTime)
56. [`isApprovedBy`](https://w3id.org/defeasible/acp-defonto#isApprovedBy)
57. [`isUnder`](https://w3id.org/defeasible/acp-defonto#isUnder)
58. [`deploysArtefact`](https://w3id.org/defeasible/acp-defonto#deploysArtefact)
59. [`canApplyCouponToOrder`](https://w3id.org/defeasible/acp-defonto#canApplyCouponToOrder)
60. [`isAuditRequestSignedBy`](https://w3id.org/defeasible/acp-defonto#isAuditRequestSignedBy)
61. [`hasSensorStatus`](https://w3id.org/defeasible/acp-defonto#hasSensorStatus)
62. [`hasOverrideFrom`](https://w3id.org/defeasible/acp-defonto#hasOverrideFrom)
63. [`hasClearanceStatus`](https://w3id.org/defeasible/acp-defonto#hasClearanceStatus)
64. [`isDeployedTo`](https://w3id.org/defeasible/acp-defonto#isDeployedTo)
65. [`hasDestination`](https://w3id.org/defeasible/acp-defonto#hasDestination)
66. [`appliesToDocument`](https://w3id.org/defeasible/acp-defonto#appliesToDocument)
67. [`isUnderReviewFor`](https://w3id.org/defeasible/acp-defonto#isUnderReviewFor)
68. [`hasManagerReview`](https://w3id.org/defeasible/acp-defonto#hasManagerReview)
69. [`isWhitelistedBy`](https://w3id.org/defeasible/acp-defonto#isWhitelistedBy)
70. [`accesses`](https://w3id.org/defeasible/acp-defonto#accesses)
71. [`hasClearanceLevel`](https://w3id.org/defeasible/acp-defonto#hasClearanceLevel)
72. [`hasApprovalFrom`](https://w3id.org/defeasible/acp-defonto#hasApprovalFrom)
73. [`canOverride`](https://w3id.org/defeasible/acp-defonto#canOverride)
74. [`hasPatient`](https://w3id.org/defeasible/acp-defonto#hasPatient)
75. [`hasVerificationStatus`](https://w3id.org/defeasible/acp-defonto#hasVerificationStatus)
76. [`uses`](https://w3id.org/defeasible/acp-defonto#uses)
77. [`controls`](https://w3id.org/defeasible/acp-defonto#controls)
78. [`hasCustomerAuthorization`](https://w3id.org/defeasible/acp-defonto#hasCustomerAuthorization)
79. [`hasAccessTo`](https://w3id.org/defeasible/acp-defonto#hasAccessTo)
80. [`hasNeedToKnow`](https://w3id.org/defeasible/acp-defonto#hasNeedToKnow)
81. [`hasRiskPrediction`](https://w3id.org/defeasible/acp-defonto#hasRiskPrediction)
82. [`isInGlobalContext`](https://w3id.org/defeasible/acp-defonto#isInGlobalContext)
83. [`hasFlag`](https://w3id.org/defeasible/acp-defonto#hasFlag)
84. [`isPendingApproval`](https://w3id.org/defeasible/acp-defonto#isPendingApproval)
85. [`placesOrder`](https://w3id.org/defeasible/acp-defonto#placesOrder)
86. [`hasJudicialReview`](https://w3id.org/defeasible/acp-defonto#hasJudicialReview)
87. [`isLoggedFor`](https://w3id.org/defeasible/acp-defonto#isLoggedFor)
88. [`canEnterPremises`](https://w3id.org/defeasible/acp-defonto#canEnterPremises)

**Interpretation:** Review each property to determine whether a meaningful inverse relation exists and would improve the ontology's expressiveness or queryability. Where appropriate, declare the inverse using `owl:inverseOf`. Do not add inverse properties solely to eliminate the warning: some relationships are naturally one-directional, and an inverse may be unnecessary or misleading.

## Results for P41: No license declared (ontology-wide)

OOPS! reports that the ontology metadata does not declare the licence under which the ontology is made available.

**Interpretation:** If ACP-DefOnto is intended for public reuse, select and declare an appropriate licence in the ontology metadata and include the corresponding licence information in the repository. The licence should reflect the rights and permissions you intend to grant; it should not be assumed or added without that decision.

---

## Notes on interpreting the results

- These are the findings reported by OOPS! in the supplied scan results. They are not, by themselves, proof that every flagged modelling choice is incorrect.
- P10 and P41 are ontology-level findings; OOPS! did not identify individual entities for these cases.
- P13 identifies missing explicitly declared inverse relationships. Whether an inverse is appropriate must be assessed property by property.
- P11 should be assessed carefully because OWL domain and range axioms can have inference consequences, particularly when multiple domains or ranges are specified.
- This report records the scanner output and provides suggested review considerations. It does not claim that the listed issues have already been corrected.
