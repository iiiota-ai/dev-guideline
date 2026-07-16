# Contributing

Languages: [中文](CONTRIBUTING.zh-CN.md) | [English](CONTRIBUTING.en.md)

Thank you for helping improve this project. This guide describes the basic expectations before submitting changes.

## Before you start

- Make sure the Issue, requirement, or task context is clear.
- For larger changes, provide a design note or ADR first.
- Avoid putting unrelated goals into one Pull Request.

## Development flow

1. Create a working branch from the default branch.
2. Update documentation, templates, and tests as needed.
3. Complete necessary local verification.
4. Open a Pull Request and fill in the PR template.
5. Address review feedback.

## Pull Request expectations

A PR should explain:

- Why the change is needed.
- What changed.
- How it was verified.
- Risks and rollback plan.

## Review expectations

Reviewers should focus on:

- Whether the behavior matches the requirement.
- Whether edge cases and error paths are covered.
- Whether tests match the main risks.
- Whether documentation and templates were updated.
- Whether the change introduces security, compatibility, or maintenance risks.

## Commit style

Prefer clear action-oriented messages:

```text
Add release checklist template
Update review guideline
Fix issue template labels
```

No strict commit format is required, but commit messages should make the intent clear to maintainers.
