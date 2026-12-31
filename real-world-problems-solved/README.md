# Real-World Problems Solved by FlexUMS

**From Academic Challenges to Software Engineering Solutions**

*Identifying real needs. Designing meaningful solutions. Simplifying everyday academic workflows.*

FlexUMS was not built simply as an exercise in learning Java, Spring Boot or Angular.

It was inspired by real-world challenges I personally observed during my university years — challenges related to the organization, coordination and management of everyday academic workloads.

My objective was to transform these observations into practical software engineering solutions, simplifying complex academic processes and improving the everyday experience of students, teaching staff and administrative personnel.

Every major engineering decision was guided by a fundamental question:

**How can software make this process simpler, more efficient and more intuitive for the people who use it?**

This document presents the real-world problems that motivated the development of FlexUMS, the engineering solutions I designed and implemented, and the practical value these solutions aim to deliver.

## 1. Cross-cutting design and engineering solutions

### 1.1 Information overload and fragmented navigation

**Real-World Problem:** Managing interconnected academic entities can require navigating extensive menus, multiple screens, and separate windows, making information difficult to locate and maintain.

**Engineering Solution:** FlexUMS applies the **Master–Detail pattern** throughout its interface, keeping related information accessible within a consistent, minimal, interactive UI. Custom cascading filters support multi-level exploration and management of academic data.

The data-management interface combines:

- Server-side lazy loading and pagination.
- Server-side sorting and filtering.
- Custom selection tables and contextual detail dialogs.
- Responsive forms and interactive components.

**Practical Value:** Users can focus on relevant information without navigating unnecessary screens or loading entire datasets into the browser. The interface is designed to remain lightweight and approachable while supporting complex data-management tasks.

### 1.2 Authentication, authorization and session continuity

**Real-World Problem:** Role-specific academic operations require controlled access, while token expiration can interrupt legitimate user activity.

**Engineering Solution:** FlexUMS implements custom JWT-based authentication, access-token refresh handling, and role-based access control (RBAC).

- An authenticated operation, such as a create, read, update, or delete request, can trigger automatic access-token renewal after a five-minute inactivity interval, provided renewal remains permitted.
- When the authentication session can no longer be continued following inactivity, the application automatically logs the user out and displays an informative message.
- Access to role-specific operations is restricted according to the user's role.

**Practical Value:** The mechanism is designed to preserve continuity during eligible requests while providing clear feedback when reauthentication is required.

### 1.3 Context-aware table pagination

**Real-World Problem:** Creating or deleting records in paginated tables can leave users on an irrelevant or empty page, requiring additional navigation.

**Engineering Solution:** FlexUMS automatically adjusts the current table page following relevant mutations:

- When a newly created record exceeds the capacity of the current page, the table navigates to the page displaying the new record.
- When deletion removes the only record on a non-first page, the table returns to the preceding populated page.

**Practical Value:** Users can immediately locate newly created records and avoid unnecessary navigation after deletion.

### 1.4 Fully responsive UI design and cross-device usability

**Real-World Problem:** Academic workflows that depend on desktop-oriented interfaces can restrict users to a computer, making everyday tasks less convenient when they are away from their desks.

**Engineering Solution:** FlexUMS implements a fully responsive UI, from the layout of entire UI modules down to individual fields within forms. Layouts and interactive components adapt to different viewport sizes, supporting use on desktops, tablets, and smartphones.

**Practical Value:** Users can access academic workflows from their preferred devices without having to return to a computer for routine tasks. This design aims to improve flexibility, usability, and convenience across all university roles.

## 2. Academic workflows and problems solved

### 2.1 User Management

**Real-World Problem:** Creating and maintaining university accounts individually increases administrative effort, particularly when onboarding large student cohorts.

**Engineering Solution:** Administrators manage university users and roles, including account activation and deactivation. Student accounts can be registered in bulk through Excel or CSV file uploads. Teachers can register independently, but their accounts require administrator activation.

**Practical Value:** Bulk registration reduces repetitive account creation, while teacher self-registration distributes onboarding work without removing administrative control.

### 2.2 Course Schedules

**Real-World Problem:** Organizing semester-specific courses requires coordinating student rosters, teaching staff, and separate theory and laboratory activities. Locating historical, current, and upcoming schedules can add further complexity.

**Engineering Solution:** FlexUMS provides semester course schedule creation, inspection, and management, including:

- Search and filtering of current, past, and pending course schedules.
- Configuration of theory and laboratory activities.
- File upload containing student registration numbers to associate students with a course schedule.
- A custom teaching-staff selection dialog with multi-selection, server-side lazy loading, pagination, sorting, and filtering.
- A course schedule detail view with a dedicated student-roster dialog, using the same server-side data-management capabilities.

**Practical Value:** Semester planning becomes a structured workflow rather than a collection of separate roster and staff-management tasks. Staff selection and student-roster inspection are integrated into the relevant course schedule context.

### 2.3 Courses and Schools

**Real-World Problem:** Academic reference data becomes difficult to navigate when related entities are scattered across disconnected interfaces.

**Engineering Solution:** Course and School management follow the same Master–Detail approach and custom search/filtering philosophy as the rest of the application.

**Practical Value:** A consistent interaction model simplifies locating, inspecting, and maintaining academic information.

### 2.4 Lectures

**Real-World Problem:** Managing theory and laboratory lectures separately can introduce unnecessary navigation and repeated configuration.

**Engineering Solution:** The lecture interface defaults to the theory filter and allows users to switch to laboratories. The selected lecture type determines whether the Add action creates a theory or laboratory lecture.

**Practical Value:** Context-aware creation reduces redundant choices and keeps lecture management aligned with the user's current selection.

### 2.5 Class Groups

**Real-World Problem:** Fixed enrollment windows, overlapping room bookings, and limited room capacity complicate the organization of theory and laboratory groups.

**Engineering Solution:** Teachers can create theory and laboratory groups and dynamically open or close student subscriptions. Existing groups can be reopened when late enrollment is needed, without deleting and recreating them.

A room-overlap protection algorithm prevents conflicting use of the same room during overlapping time ranges and accounts for room capacity. The same theory or laboratory activity can be organized concurrently across different rooms.

**Practical Value:** Teachers gain flexibility in managing enrollment, while room allocation rules help prevent scheduling conflicts and support the use of multiple rooms when space is limited.

### 2.6 Students of Groups

**Real-World Problem:** Managing group subscriptions through emails and separate Word or Excel files fragments information and makes membership changes cumbersome.

**Engineering Solution:** Teachers can inspect group membership and dynamically add or remove students directly within FlexUMS.

**Practical Value:** Group rosters are maintained within the application, reducing reliance on separate documents and email-based coordination.

### 2.7 Class Sessions

**Real-World Problem:** Conducting academic sessions and maintaining accessible records of their participants and history requires coordinated information management.

**Engineering Solution:** FlexUMS supports live class sessions associated with specific courses and theory or laboratory lectures. Students can record attendance during running sessions, while search filters and session history support subsequent inspection. A dedicated preview dialog displays the students participating in a session.

**Practical Value:** Session information, participant lists, and attendance workflows are connected in a single academic context.

### 2.8 Presences — Digital Attendance Management

**Real-World Problem:** Paper-based or loosely organized attendance records consume teaching time and make attendance correction and historical record management difficult.

**Engineering Solution:** Students can declare their attendance within a defined time window, for one running class session at a time. Teachers can monitor attendance and correct presence or absence records even after the student attendance window closes, subject to the applicable attendance-editing time limit, including after the class session ends.

**Practical Value:** The workflow replaces paper-based attendance recording with a structured digital process, balances student self-service with teacher oversight, and limits subsequent changes through attendance-editing rules.

### 2.9 Excuse Applications — Absence Justification

**Real-World Problem:** Physical absence-justification requests can require paperwork, in-person queues, repeated visits, and manual coordination with university secretariats.

**Engineering Solution:** Students can search, monitor, and submit absence-justification applications within the applicable time limit defined by the attendance-related business rules for theory and laboratory activities. Secretaries can review and approve or reject applications digitally.

**Practical Value:** The workflow reduces reliance on physical paperwork and in-person visits while making application status accessible to students and supporting structured administrative decisions.

## 3. Value across university roles

| Role | Intended benefits |
| --- | --- |
| Administrator | Less repetitive account creation; organized academic entities, semester schedules, and staff assignments. |
| Teacher | Flexible group enrollment, integrated student rosters, room-conflict protection, class session management, and attendance oversight. |
| Student | Self-service group enrollment, digital attendance declaration, and absence-justification submission and tracking. |
| Secretary | Digital review and decision-making for absence-justification applications, reducing reliance on physical paperwork. |

Across all four roles, the responsive interface supports convenient access to academic workflows on desktops, tablets, and smartphones.

## 4. Core engineering highlights

| Engineering decision | Problem addressed |
| --- | --- |
| Master–Detail UI and cascading filters | Information overload and fragmented navigation |
| Server-side lazy loading, pagination, sorting, and filtering | Managing large datasets without loading all records at once |
| Fully responsive UI, from modules to individual form fields | Dependence on desktop-oriented interfaces |
| Context-aware pagination | Unnecessary navigation after record creation or deletion |
| Custom JWT authentication and token refresh | Controlled access and authentication continuity |
| Role-based access control | Separation of role-specific responsibilities |
| Bulk file-based registration and roster association | Repetitive data entry |
| Multi-selection dialogs | Complex staff selection and academic assignments |
| Room-overlap and capacity rules | Conflicting room usage and limited space |
| Time-bound attendance and application rules | Uncontrolled or late submissions |
| Time limits on teacher attendance corrections | Integrity of finalized attendance records |

## 5. Overall academic impact

FlexUMS is designed to reduce repetitive work, simplify academic coordination, and make everyday university procedures more accessible to all participating roles. Its contribution combines digital workflows with custom interface components and domain-specific business rules.

By adapting the interface from module layouts to individual form fields, FlexUMS aims to make academic workflows convenient across device types and reduce dependence on desktop computers.

The central objective is not merely to digitize individual tasks, but to organize the relationships between academic data, users, and processes in a coherent system.

The benefits described here are intended qualitative outcomes, not measured productivity gains or evidence of institutional adoption.
