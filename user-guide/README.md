# FlexUMS — User Guide

Welcome to the FlexUMS User Guide. This practical, illustrated walkthrough introduces the University Management System through a connected academic scenario involving all four user roles: Administrator, Teacher, Student, and Secretary.

The guide consists of 15 step-by-step Scribe tutorials recorded in an isolated local installation using synthetic sample data. Follow them in sequence to experience the interaction between academic administration, teaching, student participation, attendance, and absence justification.

## Learning Objectives

- Configure schools, departments, user accounts, courses, and course schedules.
- Organize theory and laboratory lectures, class groups, and class sessions.
- Manage student subscriptions, group memberships, and attendance records.
- Submit, evaluate, and track absence justification applications.
- Explore the interactive Master–Detail interfaces, cascading filters, and responsive layouts.

## Getting Started

### Option A — Access the deployed application

Open [FlexUMS](https://flexums.com/) to access the self-hosted demo.

> [!IMPORTANT]
> **Restricted demo access — Authelia authentication required**
>
> The deployed FlexUMS application is protected by Authelia, an authentication and access control layer. Access to the application requires prior authorization.
>
> If you are a recruiter, developer, or visitor interested in exploring the live demo, please contact me on [LinkedIn](https://www.linkedin.com/in/ioannis-makris-fullstack-dev/) to request access credentials. Authorized demo credentials are provided privately.
>
> Authelia authentication is separate from the FlexUMS application login. The local sample credentials listed in this guide are not valid credentials for accessing the deployed environment.
>
> Alternatively, you can run FlexUMS locally using Docker Compose without requesting access to the hosted demo (see Option B below).

Follow the [Demo Access Guide](../docs/demo-access.md) for further information and use the authorized demo accounts for each role.

The deployed environment is preconfigured. Chapters 01–04 cover local initialization and can be skipped when using the deployed application. From Chapter 05 onward, follow the equivalent workflows using the corresponding available academic records and authorized accounts. Existing records, identifiers, and available actions may differ from the recordings.

### Option B — Run FlexUMS locally

Follow the [Local Installation Guide](../local-installation/README.md) to clone the repository, initialize its submodules, configure the local environment, and start the application with Docker Compose.

Once the services are ready, open [http://localhost:8080](http://localhost:8080) (or your configured frontend port). Start with Chapter 01 and follow all chapters in order. Use an isolated, disposable local environment rather than real university data.

## Sample Data

The following synthetic datasets are provided for the local walkthrough. Download them before starting the relevant chapters.

| File | Purpose | Chapter |
| --- | --- | --- |
| [students_400_updated.xlsx](https://raw.githubusercontent.com/john-makris/university-management-system/main/sample-data/students_400_updated.xlsx) | Bulk registration of 400 sample students | 03 |
| [AM_list.xlsx](https://raw.githubusercontent.com/john-makris/university-management-system/main/sample-data/AM_list.xlsx) | List of 19 student registration numbers for course schedule enrollment | 05 |

See the [Sample Data Guide](../sample-data/README.md) for preparation and import instructions. Preserve the spreadsheet headers and create the required academic structure before importing students.

## Reference Accounts

The following accounts are used in the recorded local scenario. The Administrator is initialized by the application; the other accounts are created or imported during the walkthrough.

| Role | Name | Username | Local sample password |
| --- | --- | --- | --- |
| Administrator | Default administrator | `admin` | `1234567890` |
| Teacher | John Doe | `doe` | `1234567890` |
| Student | James Smith | `it76197` | `1234567890` |
| Student | Patricia Thomas | `it34601` | `1234567890` |
| Secretary | Jane Johnson | `jane_johnson` | `1234567890` |

> **Local use only:** These passwords apply to the isolated sample environment, provided they have not been changed. Do not reuse them for the deployed application or any real system.

## Reference Academic Scenario

| Record | Example |
| --- | --- |
| Department | Informatics and Telematics |
| Course | Operating Systems |
| Theory lecture | `theory_1` — Introduction to Operating Systems |
| Laboratory lecture | `lab_1` — Introduction to Linux |
| Class group | `group_1` (within the selected lecture category) |
| Class session | `session_1` (laboratory) |
| Attendance declaration | James Smith |
| Absence justification | Patricia Thomas |
| Application evaluation | Jane Johnson |

Chapters 07–09 demonstrate class group creation, subscription, and membership management. From Chapter 10 onward, the walkthrough uses a laboratory group containing the relevant reference students. The same general workflow applies to theory groups; select the appropriate lecture category and corresponding records consistently.

## Environment and Time Zone Awareness

The recorded local environment and the deployed server containers use UTC (UTC+00:00). Verify the time zone of your own installation before scheduling time-sensitive activities.

- Choose a class group start time a few minutes ahead of the application environment's current time, allowing enough time to create the session before it starts.
- Choose an appropriate teaching date and ensure the session fits within that date. Dates and times in the screenshots are illustrative.
- Student attendance declaration or withdrawal requires both a **Current** Class Session and an **Opened** Presence Statement. The Teacher opens or closes the Presence Statement during the active session.
- Teacher attendance updates and student absence justification submissions are subject to applicable time limits. Complete the related chapters promptly and follow the application's available actions.

## Interactive Walkthroughs

Each chapter opens an illustrated Scribe guide in a separate website. Follow the chapters in order when reproducing the complete scenario locally.

### Part I — Administration

| Chapter | Role | What you will do |
| --- | --- | --- |
| [01 — Getting Started: Administrator Login](https://scribehow.com/o/LhWRWColSQiJuLkHK6Fcew/viewer/01__Getting_Started_Administrator_Login__-g7rWy12TE2I5rHLW0xViw) | Administrator | Sign in to a freshly initialized local installation. |
| [02 — Initial Academic Environment Setup](https://scribehow.com/o/LhWRWColSQiJuLkHK6Fcew/viewer/02__Initial_Academic_Environment_Setup__diyDhIc4Thy76j4ytHp2Fg) | Administrator | Create schools and departments. |
| [03 — Bulk Student Registration](https://scribehow.com/o/LhWRWColSQiJuLkHK6Fcew/viewer/03__Bulk_Student_Registration__lakSNYVPSPKCX5kDJRhDPg) | Administrator | Import the sample student dataset. |
| [04 — Teacher and Secretary Account Creation](https://scribehow.com/o/LhWRWColSQiJuLkHK6Fcew/viewer/04__Teacher_and_Secretary_Account_Creation__GacfhAjuRayufrvWMDJIlw) | Administrator | Create teaching and administrative accounts. |
| [05 — Course and Course Schedule Creation](https://scribehow.com/o/LhWRWColSQiJuLkHK6Fcew/viewer/05__Course_and_Course_Schedule_Creation__7jTz3co4QLiYcVsIvSt2JA) | Administrator | Create a course schedule, assign teachers, and enroll students. |

### Part II — Teaching and Class Organization

| Chapter | Role | What you will do |
| --- | --- | --- |
| [06 — Lecture Creation](https://scribehow.com/o/LhWRWColSQiJuLkHK6Fcew/viewer/06__Lecture_Creation__0UwS4pX2TeaES3oAfvKbkw) | Teacher | Create theory and laboratory lectures. |
| [07 — Class Group Creation](https://scribehow.com/o/LhWRWColSQiJuLkHK6Fcew/viewer/07__Class_Group_Creation__blu7E_FtTv2GtCqhx27-Iw) | Teacher | Configure groups, capacity, rooms, and times. |

### Part III — Student Enrollment

| Chapter | Role | What you will do |
| --- | --- | --- |
| [08 — Class Group Subscription](https://scribehow.com/o/LhWRWColSQiJuLkHK6Fcew/viewer/08__Class_Group_Subscription__Lhea6EtOSqyQT1BTIFNIBg) | Student | Subscribe to an available class group. |
| [09 — Class Group Membership Management](https://scribehow.com/o/LhWRWColSQiJuLkHK6Fcew/viewer/09__Class_Group_Membership_Management__srqidZdzRNWeC7zbUU9emQ) | Teacher | Manage memberships, capacity, and subscription availability. |

### Part IV — Class Sessions and Attendance

| Chapter | Role | What you will do |
| --- | --- | --- |
| [10 — Class Session Creation](https://scribehow.com/o/LhWRWColSQiJuLkHK6Fcew/viewer/10__Class_Session_Creation__Ia8fpiIPRXiaLV9d_g5McA) | Teacher | Schedule a session and open attendance declaration when current. |
| [11 — Attendance Declaration](https://scribehow.com/o/LhWRWColSQiJuLkHK6Fcew/viewer/11__Attendance_Declaration__mNaOEp1KQhWz2kg7kEYHyg) | Student | Declare attendance for an active session. |
| [12 — Attendance Management](https://scribehow.com/o/LhWRWColSQiJuLkHK6Fcew/viewer/12__Attendance_Management__XeQzOHbaRAehuZlq2D6OIA) | Teacher | Close declarations, review and update attendance records. |

### Part V — Absence Justification

| Chapter | Role | What you will do |
| --- | --- | --- |
| [13 — Absence Justification Application](https://scribehow.com/o/LhWRWColSQiJuLkHK6Fcew/viewer/13__Absence_Justification_Application__CLMbp8XNQ36ibCTUZfam8w) | Student | Submit an application for an eligible absence. |
| [14 — Absence Justification Review](https://scribehow.com/o/LhWRWColSQiJuLkHK6Fcew/viewer/14__Absence_Justification_Review__ZD816dMuQ3y4JFHwI8Kp6A) | Secretary | Review and evaluate the submitted application. |
| [15 — Application Status Tracking](https://scribehow.com/o/LhWRWColSQiJuLkHK6Fcew/viewer/15__Application_Status_Tracking__BxSkeFU-SaW_zIZqDMwytQ) | Student | Verify the decision and review application details. |

## Conclusion

By completing this guide, you will have followed an end-to-end academic workflow across all four roles: from setting up the academic environment to reviewing the outcome of a student's absence justification application.

FlexUMS aims to simplify everyday academic operations through a unified, role-based web application. Its responsive interface is designed to adapt from entire UI modules down to individual form fields across desktops, tablets, and smartphones.

The walkthrough illustrates a practical scenario rather than an exhaustive reference for every feature. Continue exploring the available modules, filters, and academic records in the isolated demo environment.

[Return to the FlexUMS Showcase](../README.md)
