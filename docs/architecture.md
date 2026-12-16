# Full-Stack Application Architecture

This document describes the original Presence Management System (PMS), presented as the University Management System (UMS). It is based on the approved backend and frontend static audit documentation, and describes the original application rather than the separate 2026 deployment. See [Deployment overview](deployment-overview.md).

![Full-stack architecture](../assets/diagrams/full-stack-architecture.svg)

## 1. Architectural overview

The Angular single-page application communicates with a layered Spring Boot monolith backed by MySQL. The diagram combines conceptual dependencies and configured HTTP request paths; it is not a sequence diagram. The browser executes the Angular application. Nginx serves its compiled assets and forwards API requests.

## 2. Client-side architecture

Feature-based NgModules organize components and domain services. Angular Router and AuthGuard support navigation and role-aware interfaces. Reactive Forms, custom validators, Angular Material dialogs and tables support user interactions. Custom CDK DataSources support API-driven pagination, sorting and filtering through domain services. HttpClient and interceptors handle API communication. SnackbarService provides centralized notifications. Responsive master-detail layouts combine resource lists with nested routed detail and edit views. Custom CDK DataSources use reactive state for data, pagination metadata and loading. Both lazy-loaded route declarations and eager module imports exist; effective lazy loading has not been measured.

### Custom Authentication and Token Handling

The original application implements its own authentication flow using established frameworks and libraries rather than delegating identity management to an external identity provider. On the client, `AuthService` and `TokenStorageService`, route guards and HTTP interceptors support authentication, token handling and session restoration. Browser localStorage stores session data. On the server, Spring Security, JWT (JJWT), BCrypt and persistent refresh tokens support the application-specific authentication mechanism. This is custom application integration, not custom cryptography. Client-side role restrictions are not a security boundary; backend authorization is authoritative. Security and refresh behavior remain subject to verification.

## 3. Web serving and API routing

The original Nginx configuration provides static hosting and SPA fallback. The frontend uses relative `/api/pms/` paths. Nginx forwards `/api/` requests to the backend, removing the `/api/` prefix. For example, `/api/pms/auth/signin` maps to `/pms/auth/signin`. This is a configuration-derived mapping, not a tested integration result.

## 4. Server-side architecture

Spring Security and JWT filtering precede protected REST operations. REST controllers expose resource operations, services implement domain logic, and repositories handle persistence. Selected controllers access repositories directly, represented by a dashed arrow. Request and response DTOs coexist with domain entity payloads. CSV and XLSX processing supports bulk student registration and course enrollment. Validation and centralized exception handling support request processing.

### Semester Course Scheduler

Spring Scheduling supports semester-based course offering status transitions. The name Semester Course Scheduler is a descriptive portfolio label, not a renamed source identifier or a timetable optimization engine. Scheduled updates are independent of browser requests; the diagram shows their conceptual relationship to business logic, not an exact method call graph.

## 5. Persistence and domain model

Spring Data JPA, Hibernate, JPQL and JPA Specifications support persistence and query operations against MySQL. Selected associations explicitly use lazy fetching. Custom EntityManager-based JPQL bulk updates and Spring transaction management support persistence operations.

| Domain | Entities |
| --- | --- |
| Academic organization | `School`, `Department`, `Semester`, `Course`, `CourseSchedule` |
| Teaching organization | `Lecture`, `LectureType`, `Room`, `ClassGroup`, `ClassSession`, `GroupStudent` |
| Attendance | `Presence`, `ExcuseApplication` |
| Identity | `User`, `Role`, `RefreshToken` |

## 6. Architecture versus deployment

The diagram describes the original application, not the 2026 hosting topology. The [deployment overview](deployment-overview.md) documents the separate containerized demonstration environment. Functional deployment and external accessibility were reported verified by the deployment workstream; comprehensive integration, authorization and scheduler testing remain outstanding. No production readiness or complete security assurance is claimed.

## 7. Diagram sources

- [Mermaid source](../assets/diagrams/full-stack-architecture.mmd)
- [Graphviz source](../assets/diagrams/full-stack-architecture.dot) — used to render the SVG.
- [SVG diagram](../assets/diagrams/full-stack-architecture.svg)

Both editable sources represent the same conceptual nodes and edges. The SVG uses an explicit light background for readability on light and dark pages. GitHub rendering has not been independently checked.

## 8. Source repositories

- [Backend](https://github.com/john-makris/pms-backend)
- [Frontend](https://github.com/john-makris/pms-frontend)
- [Greek UML and ERD](https://github.com/john-makris/pms-uml-diagrams/tree/main)
- [English UML and ERD](https://github.com/john-makris/pms-uml-diagrams/tree/english)

The approved repository references are retained; current remote revisions and link accessibility have not been independently verified.
