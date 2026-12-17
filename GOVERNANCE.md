# GOVERNANCE.md

**DRAFT — OWNER REVIEW REQUIRED.**

## Roles

- **Owner (human):** sole authority over strategy, membership, security, legal, billing, transfers, releases.
- **Maintainers:** assigned repositories and approved scopes only.
- **Contributors:** pull requests, least-privilege access.
- **AI agents:** delegated assistants; no standing owner privileges, no unrestricted secret/production access.

## Least privilege

Minimum owners (initially one human). Teams for scoped access as the org grows. Read access by default for reviewers/automation. Periodic membership review; prompt removal with owner approval and audit record.

## Authentication

Require 2FA for org members where supported. Prefer passkeys/security keys. Recovery codes in a password manager only. Fine-grained short-lived credentials for automation. Never share tokens with agents.

## Repository protections

Protect default branches; require PRs, reviews and CI where team size permits; restrict force-push/deletion; pilot rulesets on a low-risk repo before rollout; avoid rules that block a solo founder.

## Governance records

Maintain records of creation decisions, handle/display-name selection, membership changes, repo lifecycle events, visibility changes, security-policy changes, billing approvals, domain/trademark decisions, release approvals. No secrets in records.