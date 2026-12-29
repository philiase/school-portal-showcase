# School Portal

**A school management product for South African high schools**

I am building School Portal to bring academic administration, classroom work, attendance, assessments and reporting into one connected system. The goal is to reduce repetitive administrative work for school staff while giving learners and families a reliable place to access their academic information.

This repository is a public technical case study of my independent product development work. It contains selected visuals, design decisions and engineering evidence. The application and its underlying source repository remain private.

**Developer:** [Lebuso Tsilo](https://github.com/philiase) · **Status:** In development; pre-production verification

[Product tour](#product-tour) · [Architecture](#system-architecture) · [Engineering case studies](#engineering-case-studies) · [Verification](#verification-and-development-status)

## Product tour

<div align="center">
  <img src="assets/portal-overview.png" alt="School Portal overview, disconnected product preview" width="900">
</div>

*The desktop design preview, captured from the application without a connection to school records. [View the mobile version](assets/portal-overview-mobile.png). The preview illustrates the interface; it is not evidence that every displayed feature is implemented.*

### Admin overview

<img width="900" alt="Full School Admin dashboard showing school totals, quick actions, announcements and daily operations" src="assets/admin-overview.png" />

*The running Admin workspace, captured on 29 December 2026 using development-school records.*

### One system, four workspaces

| School Admin | Teacher | Learner | Parent / Guardian |
| --- | --- | --- | --- |
| Academic structure, people and access, enrolments, timetables, reports and publication | Assigned classes, timetable, attendance, homework, assessments, marks and practice feedback | Timetable, attendance, homework, documents, published results and report cards | Authorised learner selection, school information, academic results and report cards |

### Core product capabilities

- **Academic administration:** academic years, terms, classes, subjects, dated learner enrolments, subject choices and teaching assignments.
- **Daily school operations:** class and teacher timetables, clash checks, attendance registers, homework, notices and private PDF documents.
- **Classroom assessment:** assessment programmes, marksheets, informal practice feedback, absences, exemptions and authorised rewrites.
- **Results and reporting:** configurable grading policies, term and annual calculations, controlled review and publication, corrections, and protected report card downloads.

### Video introduction

https://github.com/user-attachments/assets/c14abfa6-cf9d-4378-ba45-1ad217c46b03

[Watch or download the School Portal overview (12 min 31 sec)](videos/school-portal-overview.mp4) · [English subtitles](videos/school-portal-overview.srt)

This narrated introduction explains the product, its roles, the system architecture and the attendance workflow. It reflects the November 2026 implementation, so the current product includes additional assessment and reporting functionality.

## System architecture

I chose a single application with a school-aware data model rather than separate applications for each role. The school owns its academic records; identity, membership, assigned roles and dated academic relationships determine access. This allows the product to focus on the first school without redesigning how records are separated when additional schools are introduced.

```mermaid
flowchart TD
    A[School Admin] --> UI[Role-specific web workspaces]
    T[Teacher] --> UI
    L[Learner] --> UI
    G[Parent or Guardian] --> UI
    UI <--> APP[Next.js application and server actions]
    APP <--> AUTH[Supabase Auth]
    APP --> ACCESS[Verified identity and scoped permissions]
    ACCESS <--> DB[(PostgreSQL)]
    ACCESS <--> FILES[Private file storage]
    DB --> HISTORY[Record history and audit events]
```

### Technology stack

| Layer | Technology |
| --- | --- |
| Web application | Next.js App Router, React, TypeScript |
| Interface | Tailwind CSS, shared components, Lucide icons |
| Backend | PostgreSQL, Supabase Auth, Supabase Storage |
| Data validation and reporting | Zod, database constraints, PDFKit |
| Quality assurance | ESLint, TypeScript, Vitest, PGlite, Playwright and isolated Docker environments |

Next.js handles the application interface and server-side operations. Supabase provides the database, authentication and file storage. Access is checked beyond the interface so that changing a workspace or request does not grant permission to another school or learner.

## Engineering case studies

### 1. QuickRoll: reducing time spent on attendance

![QuickRoll: one class, one daily register. Decorative QR illustration, not a working code.](assets/quickroll-banner.svg)

Taking attendance is repeated every school day. The aim of QuickRoll is to reduce the teacher's workload without introducing another register or creating a second source of attendance records.

```mermaid
flowchart LR
    START[Teacher opens daily register] --> QR[Rotating classroom QR]
    QR --> CONFIRM[Learner signs in and confirms]
    CONFIRM --> CHECK{Eligible and unmarked?}
    CHECK -->|Yes| PRESENT[Record Present]
    CHECK -->|No| KEEP[No attendance change]
    PRESENT --> REGISTER[Existing daily register]
    KEEP --> REGISTER
    REGISTER --> EXCEPTIONS[Teacher handles exceptions]
```

The rotating QR code provides a short-lived check-in link. The portal, not the QR display, verifies the learner and writes to the existing attendance register. A learner who is eligible and has no attendance mark is recorded as present automatically. Repeated requests do not create duplicate marks, and existing marks are not silently overwritten. Manual attendance remains available for learners without a phone or when a scan fails.

**Verification:** In an isolated 40-learner browser exercise, all 40 unique check-ins were saved as Present and remained present after reloading the register. Expired links, repeated requests and manual corrections were also exercised. Physical phone scans and real classroom timing have not yet been measured, so I do not claim a measured time saving. QuickRoll is currently disabled on the shared portal.

### 2. Assessment and report-card integrity

School reporting is more than calculating an average. Learners take different subjects, schools use different assessment programmes, and marks can change after review. An incomplete or outdated result must not be treated as an approved official report.

```mermaid
flowchart TD
    POLICY[Approved assessment programme and policy] --> MARKS[Capture assessment marks]
    MARKS --> CALC[Prepare subject results]
    CALC --> REVIEW[Review exact saved results]
    REVIEW --> PUB[Publish reviewed results]
    PUB --> REPORT[Prepare report from applicable subjects]
    REPORT --> APPROVE[Approve saved report]
    APPROVE --> ISSUE[Release report]
    ISSUE --> FAMILY[Learner and authorised guardian]
    PUB -->|Correction| CORRECT[Hide affected release and review again]
    CORRECT --> CALC
```

The reporting workflow keeps captured marks, calculations and published records separate. Replaceable draft work does not silently overwrite an issued report. Corrections are recorded with their reasons and require a fresh review and publication. Incomplete subject evidence can block a report, while other eligible learners can continue through the process.

**Verification:** A connected local scenario covered seven subjects, term and annual calculations, different subject choices, released report PDFs and learner/guardian access. A separate 37-learner scenario prepared 34 complete results and left three incomplete results outstanding. A 1,000-subject-result workload was also exercised across 11 classes; this was a subject-result workload, not a full annual report for 1,000 learners.

### 3. School-level data isolation and access control

The application serves four roles, including people who hold more than one. A teacher may also be a guardian, but a teaching role must not grant access to all learners' family records.

I designed identity and school membership separately from the school registers and academic relationships. Each protected operation checks the relevant authority. Database row-level security and school-matching relationships provide an additional boundary. Expected record versions prevent outdated forms from overwriting newer changes, and private PDF access is checked on each download.

The verification suite includes denied access and writes, changes in assignments and enrolment, revoked access, stale forms and publication corrections. Local checks are not a substitute for independent hosted and production security verification.

## Verification and development status

The following is recorded from the local regression on **28 December 2026**:

| Verification | Result |
| --- | --- |
| Automated test suite | 1,156 passed across 90 test files |
| Isolated interaction browser checks | 132 passed |
| Disconnected production browser checks | 6 passed |
| ESLint, TypeScript and production build | Passed |

The product is still under development. Hosted acceptance, dependency security review and school-approved assessment/reporting rules remain necessary before production use. These test results are engineering evidence, not claims of live school adoption, commercial performance or production certification.

## My contribution

This is an independent software product that I am developing end to end. My work encompasses product requirements and UI decisions, systems architecture, relational data design, authentication and permissions, application workflows, testing, debugging, and technical documentation. I have worked on the entire system, from the school registration experience through to a learner's report card.

The next focus is completing the remaining acceptance checks and preparing the product for a controlled first-school rollout. This showcase will evolve as the product matures.

---

This repository contains only selected public showcase material. No application source code, live school records, credentials or deployment configuration are included.
