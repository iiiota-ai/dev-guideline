# GitHub Collaboration Templates

Languages: [中文](README.zh-CN.md) | [English](README.en.md)

This directory stores collaboration files that GitHub recognizes automatically. They help standardize Issue and Pull Request input, reduce missing context, and make review and triage easier.

## Current structure

```text
.github/
├── CODEOWNERS
├── CONTRIBUTING.md
├── CONTRIBUTING.en.md
├── CONTRIBUTING.zh-CN.md
├── ISSUE_TEMPLATE/
│   ├── bug_report.md
│   ├── config.yml
│   └── feature_request.md
├── PULL_REQUEST_TEMPLATE/
│   └── default.md
├── README.md
├── README.en.md
├── README.zh-CN.md
├── SECURITY.md
├── SECURITY.en.md
├── SECURITY.zh-CN.md
├── dependabot.yml
└── workflows/
    └── ci.yml
```

## Issue templates

Issue templates live in:

```text
.github/ISSUE_TEMPLATE/
```

Current files:

- `bug_report.md`: For reproducible defects.
- `feature_request.md`: For new features or improvements.
- `config.yml`: Controls the Issue template chooser, such as blank issue availability and support links.

When users click `New issue` on GitHub, GitHub reads Markdown files in this directory and shows them as selectable templates.

The YAML front matter at the top of each Issue template controls how it appears:

```yaml
---
name: Bug report
about: Report a reproducible defect
title: "[Bug] "
labels: bug
assignees: ""
---
```

Field meanings:

- `name`: Display name.
- `about`: Template description.
- `title`: Pre-filled Issue title.
- `labels`: Labels added automatically.
- `assignees`: Users assigned automatically; an empty value means no automatic assignment.

### Are file names fixed?

Issue template file names are not fixed. For example, `bug_report.md` can be renamed to `defect.md`.

The important part is the directory:

```text
.github/ISSUE_TEMPLATE/
```

Files usually use the `.md` extension.

## Pull Request template

The Pull Request template lives in:

```text
.github/PULL_REQUEST_TEMPLATE/default.md
```

When users create a Pull Request on GitHub, this content is pre-filled in the PR description.

The current template includes:

- `Summary`: Purpose of the change.
- `Changes`: Main modifications.
- `Verification`: How the change was verified.
- `Risk and rollback`: Risks and rollback plan.
- `Checklist`: Scope, edge cases, security, and documentation reminders.

### Are file names fixed?

GitHub supports several PR template locations.

Recommended single-template form:

```text
.github/pull_request_template.md
```

Or:

```text
.github/PULL_REQUEST_TEMPLATE.md
```

Directory form:

```text
.github/PULL_REQUEST_TEMPLATE/default.md
```

This project uses the directory form. The `PULL_REQUEST_TEMPLATE` directory name is recognized by GitHub, while files inside it can be renamed.

If multiple PR templates are needed later, the directory can become:

```text
.github/PULL_REQUEST_TEMPLATE/
├── feature.md
├── bugfix.md
└── docs.md
```

Multiple PR templates are usually selected through a URL parameter:

```text
?template=feature.md
```

If the team only uses one PR template, `.github/pull_request_template.md` is more direct.

## CODEOWNERS

`CODEOWNERS` defines code ownership.

Current file:

```text
.github/CODEOWNERS
```

When a Pull Request changes matching paths, GitHub automatically requests reviews from the matching users or teams.

Current entries use placeholders:

```text
@OWNER/maintainers
@OWNER/docs
@OWNER/platform
```

Replace `OWNER` and team names with real GitHub users, organizations, or teams before using this in a real repository.

## Contribution guide

`CONTRIBUTING.md` explains the contribution flow, PR expectations, review focus, and commit message suggestions.

GitHub can surface this guide when users create Issues or Pull Requests.

This project provides:

- `CONTRIBUTING.md`: GitHub-recognized entry, Chinese by default.
- `CONTRIBUTING.zh-CN.md`: Chinese version.
- `CONTRIBUTING.en.md`: English version.

## Security policy

`SECURITY.md` explains vulnerability reporting, supported versions, and response process.

GitHub shows this policy on the repository Security page.

This project provides:

- `SECURITY.md`: GitHub-recognized entry, Chinese by default.
- `SECURITY.zh-CN.md`: Chinese version.
- `SECURITY.en.md`: English version.

## Dependabot

`dependabot.yml` configures GitHub Dependabot.

The current setup only enables updates for GitHub Actions:

```text
package-ecosystem: "github-actions"
```

This allows GitHub to open PRs for action version updates.

After adopting this template in a product repository, add ecosystems such as npm, Maven, NuGet, Cargo, or Docker as needed.

## Workflows

GitHub Actions workflows live in:

```text
.github/workflows/
```

Current workflow:

```text
.github/workflows/ci.yml
```

This is a lightweight CI workflow that only checks whether the repository entrypoint `README.md` exists. It does not build application code or install dependencies.

After adopting this template in a concrete project, replace or extend it with real test, build, or release workflows.

### ci.yml configuration rules

Current workflow:

```yaml
name: CI

on:
  pull_request:
  push:
    branches:
      - main
      - master

permissions:
  contents: read
```

Meaning:

- `name`: Workflow name shown on the Actions page.
- `on.pull_request`: Runs when a Pull Request is created or updated.
- `on.push.branches`: Runs when changes are pushed to `main` or `master`.
- `permissions.contents: read`: Grants read-only repository access, suitable for lightweight checks.

Current job:

```yaml
jobs:
  repository-check:
    name: Repository check
    runs-on: ubuntu-latest
```

Meaning:

- `repository-check`: Internal job id. Prefer lowercase words with hyphens.
- `name`: Job name shown in GitHub UI.
- `runs-on`: Runner environment. Prefer `ubuntu-latest` for general checks.

Current steps:

```yaml
steps:
  - name: Checkout
    uses: actions/checkout@v4

  - name: Check repository entrypoint
    shell: bash
    run: |
      test -f README.md
```

Meaning:

- `actions/checkout@v4`: Checks out repository content so later steps can read files.
- `shell: bash`: Runs the check command with bash.
- `test -f README.md`: Checks whether the repository entrypoint exists.

Extension rules:

- Prefer adding steps before splitting into multiple workflows.
- Workflow, job, and step names should describe intent.
- Keep permissions minimal and add more only when required.
- Product repositories can add test, build, and release steps.
- Dependency installation and build commands should match the concrete technology stack, so they are not assumed in this generic template.

## How these files take effect

These files take effect after they are committed to the repository default branch, usually `main` or `master`.

No extra plugin is required.

Where they appear:

- `Issues` -> `New issue`: Shows Issue templates.
- `Pull requests` -> `New pull request`: Pre-fills the PR description template.
- `Pull requests`: Requests reviews based on `CODEOWNERS`.
- `Actions`: Runs automation from `.github/workflows/*.yml`.
- `Security`: Shows the policy from `SECURITY.md`.
- `Dependabot`: Opens dependency update PRs based on `dependabot.yml`.

## Multilingual strategy

GitHub does not provide automatic language switching for most `.github` files.

This project uses:

- Standard file names as GitHub-recognized entries, such as `README.md`, `CONTRIBUTING.md`, and `SECURITY.md`.
- Language-specific files with suffixes, such as `.zh-CN.md` and `.en.md`.
- Language switch links in entry files.
- A single version for machine-read files, such as `CODEOWNERS`, `dependabot.yml`, and `workflows/*.yml`.

## Maintenance rules

- Keep templates concise.
- Add a new template only when it represents a different workflow.
- Keep label names aligned with repository labels.
- Replace `CODEOWNERS` placeholders with real users or teams.
- Keep only dependency ecosystems that the project actually uses in `dependabot.yml`.
- Start workflows small, then extend them based on the project technology stack.
- Update this guide when template behavior changes.
- Remove Issue or PR templates if the project does not use GitHub Issues or Pull Requests.
