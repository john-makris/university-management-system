# Engineering Overview

[Project overview](../README.md) · [System architecture](architecture.md) · [Academic background](academic-background.md) · [Deployment overview](deployment-overview.md)

## Independent engineering

The Presence Management System (PMS), presented under the University Management System (UMS) portfolio identity, was designed and implemented by Ioannis Makris as an individual undergraduate thesis project in 2022. The original implementation is preserved.

**One developer · Approximately 3,500 hours of engineering effort · No AI-assisted original software development.**

The author's estimate comprises approximately 2,000 backend hours and 1,500 frontend hours, including learning, requirements analysis, modelling, database and application design, implementation, experimentation and debugging. Thesis writing is excluded. These are estimates, not measured time records. The absence of AI-generated application code or AI-assisted development is the author's attestation; subsequent documentation and translation may use AI assistance.

## Backend engineering

The Java 11 and Spring Boot 2.4.5 application uses a layered monolith. REST controllers expose resource operations, services implement domain rules, and Spring Data JPA repositories and custom persistence operations access MySQL through Hibernate. Selected controllers access repositories directly. DTOs coexist with domain entity payloads. JPQL and JPA Specifications support selected queries; explicit lazy association mappings, Spring transaction management and EntityManager-based JPQL bulk updates support persistence; Bean Validation and centralized exception handling support request processing.

## Frontend engineering

The Angular 12.0.5 application uses feature-based NgModules, dedicated domain services, TypeScript interfaces, Reactive Forms and Angular Material. Custom CDK DataSources support API-driven pagination, sorting and filtering. Reusable selection dialogs, custom validators and centralized snackbar notifications support interaction across feature areas. Responsive master-detail layouts use nested routes for detail and edit views. Custom CDK DataSources use RxJS BehaviorSubjects for resource data, pagination metadata and loading state. Both eager imports and lazy route declarations exist; effective lazy loading has not been measured.

## Custom Authentication and Token Handling

Rather than delegating identity management to an external identity provider such as Keycloak, the original application implements an application-specific authentication flow using established libraries. This was an opportunity for the author to learn how authentication and token handling work internally.

| Client | Server |
| --- | --- |
| `AuthService` and `TokenStorageService` | Spring Security and JWT filtering |
| HTTP interceptors and token handling | JJWT 0.9.1 and persistent refresh tokens |
| Route guards and role-aware navigation | Method-level role authorization |
| Session restoration and browser localStorage | BCrypt password hashing |

This is custom application-level integration, not custom cryptography. Selected backend operations combine role authorization with resource ownership checks. Role-aware navigation and user-specific views complement these checks. Client-side restrictions do not replace backend authorization. The original authentication implementation requires security assessment; runtime enforcement and refresh behavior are not established by static inspection.

## Domain modelling and business logic

A course defines an academic subject; a course schedule represents its offering. The domain connects academic organization, teaching activities, attendance and identity.

| Domain | Entities |
| --- | --- |
| Academic organization | `School`, `Department`, `Semester`, `Course`, `CourseSchedule` |
| Teaching organization | `Lecture`, `LectureType`, `Room`, `ClassGroup`, `ClassSession`, `GroupStudent` |
| Attendance | `Presence`, `ExcuseApplication` |
| Identity | `User`, `Role`, `RefreshToken` |

The reviewed implementation includes group membership, attendance declarations and absence justification workflows. Backend logic includes a 48-hour submission window and a 30-day evaluation window for absence justification. The frontend provides interfaces for the relevant workflows; their end-to-end enforcement remains unverified.

### Semester Course Scheduler

Spring Scheduling supports automated course offering status transitions between academic semesters. This descriptive portfolio label does not rename a source identifier or imply timetable optimization. Scheduled execution remains subject to runtime verification.

### Bulk data processing

Apache Commons CSV 1.8 and Apache POI OOXML XSSF 4.1.2 support student account imports and course schedule student assignments. The frontend includes multipart file submission and student upload progress reporting. Complete upload contracts and error handling remain subject to integration testing.

## Engineering scale

| Backend | Count | Frontend | Count |
| --- | ---: | --- | ---: |
| Main Java files | 141 | Non-test TypeScript files | 212 |
| Physical Java lines | 14,199 | Physical non-test TypeScript lines | 17,436 |
| REST controllers | 16 | Angular components | 64 |
| HTTP method mapping annotations | 124 | Module files including routing | 32 |
| JPA entities | 16 | Service files | 30 |
| Documented feature areas | 10 | Interface files | 46 |
| Application context smoke test | 1 | Custom DataSource files | 11 |
| — | — | HTML templates / CSS files | 65 / 65 |
| — | — | Spec files / declared tests | 64 / 66 |

Combined: 353 non-test Java and TypeScript files and 31,635 physical lines, including comments and blank lines. These counts describe the reviewed snapshots, not the entire repository or software quality. Mapping annotations are not verified runtime endpoints. Feature areas are documentation groupings.

## Engineering decisions and trade-offs

| Decision | Context and limitation |
| --- | --- |
| Layered monolith | Clear conceptual responsibilities within one backend; selected direct repository access remains part of the original design. |
| Application-specific authentication | Demonstrates integration of security libraries and token lifecycle mechanisms; does not establish superior security. |
| Feature-based Angular modules | Organizes UI and services around application domains; module loading behavior has not been measured. |
| Historical preservation | Retains the original stack rather than claiming modernization; compatibility and dependency security need assessment. |
| Testing scope | One backend context smoke test and 66 declared frontend tests, predominantly component creation checks; no audit-time execution or coverage measurement. |

## Integration and verification boundaries

The existing Nginx configuration serves the Angular application and forwards `/api/pms/` requests to backend `/pms/` paths. The 2026 containerized deployment is documented separately in the [deployment overview](deployment-overview.md). Functional deployment and external accessibility were reported verified by the deployment workstream; comprehensive authorization, regression and performance testing remain outstanding. The application is an academic implementation, not a production-certified service.

This overview is based on the approved backend and frontend documentation and their static source audits. The Stage 3 targeted source inspection supplements the original static audits; it does not establish runtime performance or security acceptance. Current remote revisions and link accessibility have not been independently checked.

## Explore the implementation

- [Backend repository](https://github.com/john-makris/pms-backend)
- [Frontend repository](https://github.com/john-makris/pms-frontend)
- [System architecture](architecture.md)
- [Academic background and UML references](academic-background.md)
