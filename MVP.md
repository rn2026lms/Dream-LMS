# Dream-LMS: Minimum Viable Product (MVP)

**Stage:** Proposal only; no MVP is implemented yet. This document defines the planned first usable release, not an existing feature list.

## Product objective

Enable a small educational organization to manage students, teachers, courses, learning content, assignments, feedback, and attendance from one accessible web interface.

## Primary personas

1. **Administrator:** Provisions accounts, creates courses, assigns teachers, manages enrollment.
2. **Teacher:** Publishes lessons, creates assignments, reviews submissions, records attendance.
3. **Student:** Views assigned courses, reads materials, submits assignments, sees grades and feedback.

## Must-have functionality

| Area | Must-have behavior | Acceptance criteria |
| --- | --- | --- |
| Identity | Sign in/out and role-based accounts | Users only access authorized screens and records; protected API routes enforce roles |
| Administration | Manage basic student and teacher profiles | Admin can create, edit, disable, and list accounts with validation |
| Courses | Create/edit courses, assign teacher, enroll students | Enrolled students see their courses; others cannot access private materials |
| Lessons | Teacher publishes course content/resources | Enrolled student can view current content; draft content remains private |
| Assignments | Create tasks with due dates; students submit text/file | Submission is tied to authorized learner and course; status is visible |
| Feedback | Teacher grades submissions and adds comments | Only authorized teacher grades; student sees own results |
| Attendance | Teacher marks attendance per course session | Student and teacher views are role-appropriate; edits are attributable |
| Progress | Basic course status and assignment overview | Student can track submitted/pending work without exposing peers' records |
| Localization | English and Arabic foundations, RTL layouts | Core navigation and forms usable in both languages |
| Accessibility | Keyboard access, labels, errors, contrast checks | Core workflows can be completed without a mouse |
| Operations | Self-hosted setup, environment config, seed demo data | New contributor can install and run using documented steps |

## Core end-to-end scenarios

### Scenario A: Set up teaching

Admin signs in -> creates teacher and student accounts -> creates course -> assigns teacher -> enrolls student -> student finds course.

### Scenario B: Complete learning activity

Teacher publishes lesson and assignment -> student views lesson -> submits assignment -> teacher grades and comments -> student reviews feedback.

### Scenario C: Track a session

Teacher records attendance for a course session -> attendance is saved with authorized attribution -> student sees own attendance status.

## Quality and safety requirements

- **Security:** Server-side authorization, secure authentication/session handling, validation, and rate-limiting where appropriate.
- **Privacy:** Minimal personal information, clear retention policy, and fictional demonstration data. Assess applicable education/privacy laws before real-world adoption.
- **Reliability:** Tests for role boundaries and core flows; meaningful error handling and backups guidance.
- **Usability:** Responsive, task-oriented UI; empty/loading/error states; user-friendly terminology.
- **Maintainability:** Documented architecture, migrations, automated checks, and developer setup.

## Explicitly out of scope for MVP

- Live video classrooms and real-time chat
- Payment, billing, and marketplace features
- Native Android/iOS apps
- Full parent/guardian portal
- AI tutor or automated learner profiling
- Advanced analytics, predictive scoring, or proctoring
- SIS/SAML/SSO integrations and multi-tenant enterprise administration
- Regulatory certification or guarantees of compliance

## Open decisions before coding

- Framework, API approach, database, hosting and deployment model
- File storage and upload limits
- Account provisioning and password reset workflow
- Grading model and attendance feedback behavior
- Multilingual content strategy, not just interface translation
- Backup, access logs, retention, and deletion policies

## Definition of done for first MVP

- All three core scenarios work using fictional demo accounts.
- Authorization boundary tests and basic automated smoke tests pass.
- User setup and self-hosted deployment instructions are reproducible.
- Critical accessibility/localization errors are resolved or explicitly documented.
- Known limitations and a changelog accompany the release.
- Maintainer has reviewed generated code, third-party dependencies, and data handling.

For the proposed timeline, see [ROADMAP.md](ROADMAP.md).
