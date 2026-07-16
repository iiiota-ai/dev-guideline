# Security Policy

Languages: [中文](SECURITY.zh-CN.md) | [English](SECURITY.en.md)

## Supported versions

This template project maintains only the latest content on the main branch by default. Product repositories can add a supported version matrix here.

| Version | Supported |
| --- | --- |
| main | Yes |

## Reporting a vulnerability

Please do not report security vulnerabilities through public Issues.

Use GitHub private vulnerability reporting, or contact the security email designated by the maintainers.

When reporting, include as much of the following as possible:

- Impact scope.
- Reproduction steps.
- Expected and actual behavior.
- Possible attack scenario.
- Known mitigations.

## Response process

Maintainers should:

1. Acknowledge the report.
2. Assess impact scope and severity.
3. Plan the fix, verification, and release.
4. Disclose remediation details at an appropriate time.

## Handling secrets

If a secret, token, or certificate is exposed:

- Revoke or rotate the affected credential immediately.
- Check access logs and impact scope.
- Clean sensitive data from history where applicable.
- Add checks to prevent recurrence.
