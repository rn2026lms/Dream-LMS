# Dream-LMS: Six-Month Development Roadmap

**Status:** Proposed plan, starting when development begins. Milestones are targets and may change based on testing and contributor capacity.

## Success definition

At the end of six months, aim to publish a self-hostable **MVP** with documented setup, tested role-based permissions, and one complete workflow from course enrollment to assignment feedback. No users or adoption are assumed.

| Month | Focus | Planned deliverables | Exit criteria |
| --- | --- | --- | --- |
| **1** | Discovery and foundations | User journeys, MVP scope, architecture decision record, initial UI wireframes, repository conventions, CI baseline, privacy threat inventory | Scope approved; local app scaffold and automated checks start successfully |
| **2** | Identity and course setup | Authentication, administrator/teacher/student roles, account and course CRUD, enrollment | Role-based authorization integration tests pass; users can log in and access allowed courses |
| **3** | Learning content | Course detail pages, lessons, resource links/uploads with limits, basic navigation and localization infrastructure | Teacher publishes content; enrolled student can access it; unauthorized access is blocked |
| **4** | Assessments | Assignments, submissions, teacher grades and feedback, status tracking | End-to-end assignment-to-feedback flow passes acceptance tests |
| **5** | Attendance and usability | Attendance, student progress summary, Arabic/English UI coverage, accessibility review, audit logging for sensitive actions | Critical workflows usable on mobile and keyboard; priority defects triaged |
| **6** | Hardening and public MVP | Security and privacy review, test improvements, install guide, sample/demo data, release notes, contributor onboarding | Reproducible self-hosted deployment; documented limitations; tagged MVP release candidate |

## Ongoing work in every month

- Open issues for new work and connect PRs to acceptance criteria.
- Add automated tests and review permissions for each protected endpoint.
- Apply dependency and secret scanning; never commit credentials or student records.
- Review accessibility, performance, usability, and translations continuously.
- Maintain changelog, architecture decisions, and transparent progress updates.

## Suggested public milestones

- **M0: Specification approved** (end of Month 1)
- **M1: Admin and course foundation** (end of Month 2)
- **M2: Learning content flow** (end of Month 3)
- **M3: Assessment flow** (end of Month 4)
- **M4: Pilot-ready feature set** (end of Month 5)
- **M5: MVP release candidate** (end of Month 6)

## MVP release gates

- All role permissions explicitly tested; no cross-user data access.
- Core user journeys pass automated or reproducible manual tests.
- Accessible forms, keyboard navigation, and critical interface labels verified.
- Documentation covers deployment, administration, backups, and known limitations.
- Privacy and data retention defaults documented; no real learner data used in demos.
- Unresolved high-severity security findings block release.

## Risks and mitigations

| Risk | Mitigation |
| --- | --- |
| Scope grows beyond six-month capacity | Protect the [MVP scope](MVP.md); defer extras to post-MVP |
| Sensitive education records | Use fictional seed data, permissions testing, minimal collection, and security review |
| AI-generated code errors | Require human review, tests, and maintainers' approval |
| Limited contributor participation | Keep issues small, maintain setup guides, and publish transparent progress |
| Unselected technology stack | Decide early via written criteria; avoid promising specific frameworks |

## Future (not in the initial MVP)

Advanced analytics, parent portals, live classes, built-in AI tutoring, payment systems, institutional integrations, and native mobile apps may be considered after validating the MVP.
