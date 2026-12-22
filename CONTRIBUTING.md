# Contributing to Dream-LMS

Thank you for considering a contribution. Dream-LMS is currently in the **planning / pre-MVP** stage; implementation, interfaces, and branch conventions may evolve.

## Ways to help now

- Validate administrator, teacher, and student workflows.
- Suggest inclusive UX and accessibility improvements.
- Review the [MVP](MVP.md) and [roadmap](ROADMAP.md).
- Contribute English/Arabic terminology, translation review, or documentation.
- Propose architecture decisions with explicit tradeoffs.

## Before you start

1. Check existing issues to avoid duplicate work.
2. Create or comment on an issue describing the problem and desired outcome.
3. For larger changes, discuss the approach before implementing.
4. Keep proposals within MVP scope unless they are explicitly tagged post-MVP.

## Issue guidelines

A useful issue includes:

- **Problem:** Who is affected and what is difficult?
- **Expected behavior:** How should it work?
- **Acceptance criteria:** Observable, testable outcomes.
- **Risks:** Privacy, security, accessibility, localization, or migration concerns.
- **Context:** Screenshots or examples with all personal information removed.

## Pull request process (once implementation starts)

1. Fork the repo and create a topic branch, for example `feat/course-enrollment` or `docs/accessibility`.
2. Keep the change focused and connect it to an issue.
3. Write or update tests for altered behavior; include manual validation steps if automation is not available yet.
4. Update public-facing documentation and translations impacted by your change.
5. Explain the motivation, implementation, risk, and any known limitations in the PR description.
6. Address review feedback. Maintainers may request revisions or defer out-of-scope features.

**Note:** Coding conventions, exact test commands, CI checks, and branch protection settings will be documented after the stack is selected; please do not assume tooling is already configured.

## Quality expectations

- Enforce permissions on the server, not only in the interface.
- Never commit secrets or real learner/educator records.
- Prefer accessible UI semantics, mobile-friendly layouts, and translatable copy.
- Provide clear validation errors and handle empty/error states.
- Avoid unnecessary dependencies and document new ones.
- Do not submit AI-generated changes without personally reviewing and testing them.

## Security and responsible disclosure

Please **do not publish exploit details or sensitive personal data in public issues**. For a potential vulnerability, contact the project maintainer privately through their GitHub profile until a dedicated `SECURITY.md` and reporting channel are published. Never use real school/student data in bug reports.

## Community expectations

Be respectful, constructive, patient with newcomers, and welcoming to contributors of different skill levels and backgrounds. Critique ideas and code, not people. A formal code of conduct may be added as the community grows.

## Licensing

By contributing, you agree that your contributions will be provided under the project's [MIT License](LICENSE). Only contribute content you have the right to license, and disclose relevant third-party attribution.

## Maintainer response times

This is a newly starting project maintained on a best-effort basis. There is no guaranteed response timeline.
