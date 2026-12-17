# SECURITY_POLICY.md

**DRAFT — OWNER REVIEW REQUIRED.** (Spec §5.5)

- Enable Dependabot alerts, secret scanning and push protection where the chosen plan supports them.
- Code scanning where appropriate.
- Private vulnerability-reporting route; root `SECURITY.md` per repository with supported versions and reporting instructions.
- No sensitive vulnerability details published before a coordinated fix.
- No secrets, API keys, credentials, private datasets or personal information committed.
- GitHub Actions: explicit least-privilege `permissions:` per workflow; pin third-party Actions to full commit SHAs for high-assurance workflows with a documented update process.
- Review workflow changes carefully (CI can access repo data and secrets).
- Environment protection and required reviewers for any future deployment environments.
- Credentials in Keychain/password manager only; never in this workspace, repos, issues or logs.