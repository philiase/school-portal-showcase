# School Portal

**School management for South African high schools**<br>
An independent product by [Lebuso Tsilo](https://github.com/philiase) · In development

What happens when a teacher corrects a mark after a family has downloaded the report? Which class should a learner appear in after a mid-term transfer? I’m building School Portal around everyday questions like these, from the first attendance register of the day to the final report of the year. The initial release is designed for one school, with school-scoped records and access from the start.

[Product tour](#product-tour) · [Video](#video-introduction) · [Engineering case studies](#engineering-case-studies) · [Architecture](#system-architecture) · [Verification](#verification-and-development-status)

![School Admin dashboard with school totals, attendance, timetable and register shortcuts, and announcements](assets/admin-overview.png)

*School Admin workspace in the running application, using practice school records.*

## Product tour

### From assessment to report card

| Teacher review | School Admin | Guardian |
| :---: | :---: | :---: |
| [![Teacher reviewing saved assessment marks, including zero, exemption and absence](assets/teacher-assessment-review.png)](assets/teacher-assessment-review.png) | [![Report Card Management showing five expected reports, two released and three incomplete](assets/admin-report-workspace.png)](assets/admin-report-workspace.png) | [![Released term report showing subject percentages and achievement levels](assets/guardian-released-report.png)](assets/guardian-released-report.png) |

*Screenshots from the running application, captured on 29 December 2026 using practice school records. Names and learner identifiers are hidden. These views show different classes and stages of the workflow. Select a panel to enlarge it.*

1. **In the classroom.** A teacher captures marks and submits them for review. The reviewer checks the saved marks and exceptions, distinguishing a valid zero from an absence or exemption. Approval alone does not share marks with families.
2. **At the end of term.** The school combines published assessment results using the approved subject policy. The report management workspace identifies incomplete reports and tracks approval and release separately. Here, two reports have been released and three need attention.
3. **At home.** The learner and authorised guardians can open a released report and download a PDF. Each report includes the learner's applicable subjects and achievement levels.

### Four workspaces

| Who | What they can do |
| --- | --- |
| **School Admin** | Manage school access, academic years, enrolments, subject choices and teaching assignments. Plan timetables, oversee report publication and communicate with the school. |
| **Teacher** | Take attendance, share homework and resources, capture formal marks and give practice feedback separately. |
| **Learner** | Check the timetable, attendance and homework, read notices and access published results and reports. |
| **Parent or guardian** | Switch between authorised learners to follow schoolwork, attendance and academic progress. |

<details>
<summary>School setup preview · desktop and mobile</summary>

These design previews use no school records. They show how a school can explore the workspace before signing in.

<p align="center">
  <a href="assets/portal-overview.png"><img width="70%" src="assets/portal-overview.png" alt="Desktop school setup preview"></a>
  <a href="assets/portal-overview-mobile.png"><img width="18%" src="assets/portal-overview-mobile.png" alt="Mobile school setup preview"></a>
</p>

</details>

### School communication

The portal now has a notification bell and a private inbox for school and class announcements. Each workspace has its own read state, with current access checked when a notice is opened. People can manage optional class alerts without losing access to the underlying announcement.

The next communication increment covers notices from homework, documents, attendance exceptions and academic workflows. That work is under review. External email is disabled; real delivery requires separate provider and school acceptance checks.

### Video introduction

https://github.com/user-attachments/assets/c14abfa6-cf9d-4378-ba45-1ad217c46b03

[Short clip](videos/school-portal-intro.mp4) · [Full overview · 12 min 31 sec](videos/school-portal-overview.mp4) · [English subtitles](videos/school-portal-overview.srt)

The narrated tour covers the four roles, attendance and the application architecture. It was recorded in November 2026, before the latest assessment and reporting changes.

## Engineering case studies

### 1. QuickRoll and the daily register

![QuickRoll attendance illustration with a decorative QR pattern](assets/quickroll-banner.svg)

Two teachers can see the same class on the same day. If the first teacher has already marked a learner late, a scan in the next lesson must preserve that decision.

QuickRoll displays a rotating QR code and a count of successful check-ins. The classroom display uses [Node QRCode](https://github.com/soldair/node-qrcode) to draw the code. School Portal verifies the signed-in learner’s eligibility and saves **Present** only if the daily register entry is blank. A missed scan leaves the entry unmarked, and the teacher can still take attendance manually.

**What I tested.** In an isolated browser exercise, all 40 learners checked in using the displayed link. All 40 marks remained after the register was reloaded. Tests also covered expired links, repeat attempts and manual corrections. Physical camera scans and teacher time savings still need classroom testing. QuickRoll is disabled by default pending pre-production verification.

### 2. Correcting a mark after publication

A change to one mark can affect a subject result and an issued report. The school needs to know which version a reviewer approved and which version a family received.

```mermaid
flowchart TD
    A[Capture and review marks] --> B[Publish assessment results]
    B --> C[Calculate and review subject results]
    C --> D[Publish subject results]
    D --> E[Prepare a report for assigned subjects]
    E --> F[Approve the saved version]
    F --> G[Release by learner or class or on schedule]
    G --> H[Learner and guardian access]
    H -->|A published mark needs correction| I[Hide affected results and report]
    I --> A
```

Approval and release are separate decisions. When a correction invalidates a report, the portal blocks further access to that version and keeps its history for staff. A fresh review and release are required. A PDF already downloaded to a device cannot be recalled.

**What I tested.** One 37-learner exercise produced 34 complete subject results and flagged three incomplete ones. In a separate rehearsal, a single confirmation approved 37 report cards, recorded 37 audit events and issued **zero** reports.

### 3. One account with two responsibilities

A teacher can also be a parent. Their teaching assignment gives them access to a class, while their guardian access applies to specific learners. Changing workspaces must preserve that distinction.

I separated sign-in from school membership, teaching assignments and guardian relationships. The portal checks the relevant relationship when someone requests a record or downloads a report. Dates matter too. A transfer can change the current class list without rewriting the register a teacher used last term.

**What I tested.** The access checks cover revoked permissions, changes in enrolment, attempts to read or change another school’s records and requests for another learner’s report.

### 4. Why the annual report list timed out

During a seven-subject rehearsal, the report list and publication progress view exceeded the database’s eight-second request limit. Both relied on the same work to assemble a report. The application repeatedly checked class placements and subject coverage.

I grouped those checks so each report could reuse the work. Learners with multiple placements still went through the full transfer checks. I kept the original request limit and compared the report contents before and after the change.

| Local measurement | Before | After |
| --- | ---: | ---: |
| Assemble one annual report snapshot | 1,802 ms | 102 ms |
| Load publication progress | Timed out | 3.59 s |
| Load the report list | Timed out | 4.84 s |

The measured snapshot took **94% less time**. All eight comparison snapshots matched exactly, including transfer, elective and incomplete cases. These figures describe this local workload. The list and progress views each process more than one report.

### 5. Keeping a new notice unread

A person can open their inbox just as a teacher publishes a notice. If the person then marks everything as read, the new notice must not disappear unread from the bell. Comparing timestamps alone is unsafe: a publication may begin earlier but finish after the inbox was loaded.

I used a school-scoped publication sequence that advances with the transaction creating the notice. The inbox records the latest publication it has actually seen. Marking all as read acknowledges notices only up to that point. A later successful publication remains unread.

**What I tested.** I verified the timing conflict using separate PostgreSQL connections: a notice started earlier but committed after the inbox was loaded. The recipient marked the original notices as read and the later notice remained unread. The tests also cover rollback, repeat acknowledgements, role separation and loss of access. Notification counts and current access are checked independently for each workspace.

## System architecture

The four workspaces share one application. This lets a teacher’s marksheet and a family’s report draw on the same academic history while enforcing different access rules.

```mermaid
flowchart TD
    A[School Admin · Teacher · Learner · Guardian] --> B[School Portal]
    B <--> C[Supabase Auth]
    B --> D[School membership and permissions]
    D --> E[(Academic records and history)]
    D --> F[Private documents and report downloads]
```

| Area | Technology |
| --- | --- |
| Application and interface | Next.js, React, TypeScript, Tailwind CSS, Lucide |
| Identity and data | Supabase Auth, PostgreSQL with row-level security, Supabase Storage |
| Validation and reports | Zod, PDFKit |
| Testing | Vitest, PGlite, Playwright, isolated Docker environments |

## What I built and learned

I work on the product from school workflows and interface design through to database design, permissions, testing and documentation. Three decisions shaped how I built it.

- **Keep the teacher’s fallback simple.** If a learner has no phone, the teacher should be able to use the same register immediately.
- **Keep the evidence behind a decision.** Two different sets of marks can produce the same percentage. The reviewer needs to know which assessments contributed to the result.
- **Check correctness when improving speed.** A faster report is only useful if learners who changed classes still have the right subjects and results.

## Verification and development status

The following results are from development verification on **30 December 2026**, with the browser totals from their stated test runs:

| Verification | Result |
| --- | --- |
| Automated test suite | 1,182 passed across 90 test files |
| Clean-install dependency audit | No reported vulnerabilities at the time of the check |
| ESLint, TypeScript and production build | Passed |
| GitHub Actions | Both CI jobs passed, including Chromium end-to-end checks |
| Isolated interaction browser checks | 143 passed in a separate regression on 30 December |
| Disconnected production browser checks | 6 passed on 28 December |

A separate exercise processed 1,000 subject results across 11 classes. These are development and isolated test results, not evidence of live school deployment. Connected acceptance, representative annual reporting workloads and school confirmation of academic rules remain open.

### Preparing for the first school

Production preparation now includes an operations and recovery guide, data-retention and academic-year rollover procedures, a school onboarding guide, and a consolidated readiness checklist. Before any real school records are introduced, the portal needs a separate production environment, verified backup restoration, reliable account recovery, approved privacy arrangements and school acceptance. QuickRoll and external email remain disabled until their respective pilots are verified.

---

This public showcase contains selected visuals and engineering findings. The School Portal application and its source repository remain private.
