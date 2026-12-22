# Dream-LMS

**An open-source vision for simpler, more accessible educational management.**

> **Project status: Planning / pre-MVP.** Dream-LMS is not yet a production-ready application. Features below are proposed, not implemented. We plan to begin development using Claude and Claude Code as AI-assisted engineering tools, with human review of all changes.

## Why Dream-LMS?

Educational institutions often work across disconnected systems for courses, enrollment, attendance, and assessment. Dream-LMS aims to bring core workflows into a coherent experience that is straightforward for administrators, teachers, and students.

## Mission

Build a modular, accessible, multilingual learning management system that reduces administrative friction and makes open educational technology easier for institutions to adopt and adapt.

## Principles

- **People first:** Simple, task-focused interfaces and clear navigation.
- **Accessible by design:** Keyboard operation, meaningful labels, responsive layouts, and WCAG-informed practices.
- **Privacy and security:** Role-scoped access, data minimization, responsible handling of student records, and secure defaults.
- **Open collaboration:** Public decisions, documented contributions, and transparent project status.
- **Start small:** Validate the smallest useful end-to-end learning workflow before expanding.
- **Localization:** Plan for English and Arabic, including right-to-left interface support.

## Intended users

| User | Initial needs |
| --- | --- |
| Administrator | Create accounts, manage users and courses, oversee enrollments |
| Teacher | Organize courses, publish lesson materials, record attendance and grades |
| Student | View enrolled courses, access materials, complete assignments, view feedback |

## Proposed MVP

1. Account sign-in and clear role-based access for administrator, teacher, and student.
2. Course creation, enrollment, and basic course pages.
3. Lesson/resource publishing.
4. Assignment submission and teacher grading with feedback.
5. Attendance recording and student progress overview.
6. Basic multilingual interface foundations (English/Arabic) and accessible navigation.

Details, acceptance criteria, and explicit exclusions: [MVP.md](MVP.md).

## Project plan

See the [six-month roadmap](ROADMAP.md). The roadmap is a **target plan**, not a promise of release dates or completed functionality.

## Architecture and technology

The stack and architecture have **not yet been finalized**. Our selection criteria will include maintainability, ease of self-hosting, contributor experience, security, and internationalization. Architectural decisions will be recorded before implementation.

## Getting started

There is no runnable application yet. To participate now:

1. Read [MVP.md](MVP.md) and [ROADMAP.md](ROADMAP.md).
2. Review [CONTRIBUTING.md](CONTRIBUTING.md).
3. Open an issue proposing a clearly scoped user need, design improvement, documentation addition, or technical decision.
4. Once a development environment exists, setup and test instructions will be added here.

## Current development stage

- [x] Initial vision and project scope documented
- [x] Draft six-month roadmap created
- [x] Proposed open-source license included
- [ ] Architecture and implementation stack selected
- [ ] Repository workflow and CI configured
- [ ] First usable MVP released
- [ ] Community activity and adoption measured

No download figures, user numbers, or external contributors are claimed at this stage.

## Responsible AI-assisted development

Claude/Claude Code may assist with planning, coding, tests, and documentation. Maintainers remain responsible for correctness, license compliance, security reviews, and avoiding disclosure of secrets or personal student information to AI tools.

## Contributing

Feedback, documentation, design, testing, and code contributions will be welcome. Follow [CONTRIBUTING.md](CONTRIBUTING.md) and start with an issue before building large features.

## License

This repository is intended to be distributed under the [MIT License](LICENSE). See the copyright-holder note in the license file before publishing.

## Disclaimer

Dream-LMS is an early-stage educational technology project. It is not approved, certified, or suitable for storing real student data until appropriate security, privacy, and operational reviews are completed.
