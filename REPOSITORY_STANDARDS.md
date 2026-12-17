# REPOSITORY_STANDARDS.md

**DRAFT — OWNER REVIEW REQUIRED.** (Spec §6)

## Naming

Lowercase kebab-case. Clear product/purpose names. No `phronesis-` prefix (the namespace supplies context). Keep established project names. No generic names (`misc`, `test2`).

## Baseline files (only what is relevant per project)

`README.md`, `LICENSE`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `CHANGELOG.md`, `.gitignore`, `.editorconfig`, `.github/` (issue templates, PR template, workflows), `docs/`.

Licence: OSI-approved only after owner confirms the licensing/IP position. Never replace an existing licence without approval.

## README minimum

What it is · problem addressed · status/maturity · capabilities (implemented vs planned, never conflated) · install/config · usage · architecture · testing · security reporting · licence/contribution · maintainer contact if approved.

## Git hygiene

No history rewrites, force-pushes, branch/tag deletions or destructive cleanups without explicit owner approval. Inspect `git status`, remotes, branches, tags before any operation. Preserve authorship. No secrets, caches, build artefacts or large media committed unintentionally.