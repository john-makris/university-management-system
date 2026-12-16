# Academic Background

[Project overview](../README.md) · [Engineering overview](engineering-overview.md) · [System architecture](architecture.md) · [Deployment overview](deployment-overview.md)

## Thesis identity

| Property | Details |
| --- | --- |
| Author | Ioannis Makris |
| Institution | Harokopio University |
| School | School of Digital Technology |
| Department | Department of Informatics and Telematics |
| Supervisor | Anargyros Tsadimas |
| Year | 2022 |
| Original English title (thesis p. 2) | Presence Management System |
| Original Greek title (thesis p. 1) | Σύστημα Διαχείρισης Παρουσιών – Ηλεκτρονικό Παρουσιολόγιο |
| Portfolio identity | University Management System (UMS) |
| Development model | Individual undergraduate thesis |

UMS is the portfolio identity for the original PMS implementation, not a claim that the project covers every university administration process.

## Problem and academic objectives

The original thesis identifies time-consuming attendance recording, absence justification and administrative procedures as problems affecting students, teaching staff and secretarial staff. It proposes a web application for Harokopio University to automate and simplify attendance management for theoretical and laboratory lectures. Reduced administrative effort, transparency, reliability and systematic recording of attendance data are stated objectives, not measured outcomes (original thesis, pp. 10, 17–19).

## Requirements and intended workflows

| Actor | Intended responsibility |
| --- | --- |
| Administrator | Organize course offerings, student assignments and teaching staff. |
| Teacher | Organize lectures, groups and sessions and manage attendance. |
| Student | Join groups, declare attendance and submit eligible absence justification requests. |
| Secretary | Evaluate absence justification requests. |

The thesis describes a 48-hour absence justification submission window and a 30-day evaluation window (p. 18). The approved backend documentation records corresponding source-level logic. This does not establish runtime enforcement. The role descriptions summarize intended workflows rather than tested permissions.

## Academic design and modelling

Chapter 2 of the original thesis documents requirements analysis, system design and modelling. Its table of contents identifies the following design materials:

| Model or analysis | Starting page in original thesis |
| --- | ---: |
| Requirements analysis | 21 |
| Use Case Diagram | 27 |
| Class Diagram | 37 |
| Activity Diagrams | 51 |
| Sequence Diagrams | 73 |
| State Machine Diagrams | 85 |
| Entity Relationship Diagram | 88 |
| Functional and non-functional requirements | 89 |

The [Greek UML and ERD](https://github.com/john-makris/pms-uml-diagrams/tree/main) and [English UML and ERD](https://github.com/john-makris/pms-uml-diagrams/tree/english) branches are companion references for academic modelling. The [full-stack architecture overview](architecture.md) is a later portfolio document based on the reviewed implementation, not a replacement for the original UML models.

## Reading the thesis

| Chapter | Subject | Starting page |
| --- | --- | ---: |
| 1 | Introduction and application objectives | 17 |
| 2 | System analysis and design | 20 |
| 3 | Implementation technologies | 92 |
| 4 | Installation instructions | 163 |
| 5 | Usage scenarios by role | 165 |
| 6 | Conclusions and future development | 263 |
| 7 | Epilogue | 266 |

Page references use the printed pagination of the original Greek thesis. The original installation instructions and screenshots document the historical project; they are not current deployment or acceptance-test evidence.

## Individual learning and contribution

The author estimates approximately 3,500 hours of individual engineering effort across backend and frontend, excluding thesis writing. This includes learning the technologies, analysing requirements, modelling, design, implementation, experimentation and debugging. The author attests that the original software was developed without AI-generated application code or AI-assisted development. Later portfolio documentation and translation may use AI assistance.

The project provided an opportunity to study application mechanisms internally, including application-specific authentication and token handling using established security libraries. See the [engineering overview](engineering-overview.md) for implementation details.

## Engineering timeline

The original 2022 thesis covers requirements, modelling, database design and application implementation. The 2026 portfolio documentation, architecture visualizations and self-hosted deployment are subsequent work, described in the [deployment overview](deployment-overview.md).

## Academic acknowledgements

The author acknowledges the academic supervision of Anargyros Tsadimas and the educational support received during his studies at Harokopio University. The original thesis includes its own acknowledgements. Educational resources and content creators also contributed to the author's learning journey; individual tutorial and creator credits will be maintained in the central README once the author supplies the references.

## Academic references and publication boundaries

- [Original Greek thesis — ESTIA institutional repository](https://estia.hua.gr/entities/publication/bf2f541a-8769-47b6-bfca-577a2e667701)
- [Greek UML and ERD](https://github.com/john-makris/pms-uml-diagrams/tree/main)
- [English UML and ERD](https://github.com/john-makris/pms-uml-diagrams/tree/english)
- [Backend implementation](https://github.com/john-makris/pms-backend)
- [Frontend implementation](https://github.com/john-makris/pms-frontend)

The original Greek thesis is the primary academic reference. The English translation is a secondary terminology aid; no final translated PDF or restored UML asset is included here. Academic descriptions are distinguished from source-level implementation findings and runtime results. The supplied repository and thesis references have not been independently checked for current accessibility. Thesis publication permissions do not establish an open-source software license.
