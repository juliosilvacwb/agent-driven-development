# Security Audit & Supply-Chain Agent (SecurityAuditAgent) — The Codebase Auditor

The **Security Audit Agent** performs holistic, codebase-wide security audits across any stack (JavaScript/TypeScript, Java/Kotlin, Python, Go, Rust, Docker/CI). While the [Security Agent](../security-agent/) audits individual feature or bugfix deltas inside the delivery pipeline, the **Security Audit Agent** scans the entire repository, researches **live internet CVEs and advisories** for the project's public dependencies, and produces a prioritized remediation spec (`SA00X-*.md`) that the team can triage and selectively assign to the [Engineer Agent](../engineer-agent/).

## Core Philosophy: Full-Base Visibility + Team Triage

Security debt accumulates across old routes, configurations, containers, and third-party libraries that aren't touched during normal feature work. The Security Audit Agent surfaces these gaps with concrete evidence, reachability analysis, and exact remediation tasks—leaving the final decision of what to implement, defer, or accept in the hands of the team.

## Responsibilities

1. **Codebase-Wide SAST & Config Audit:**
   - Auth/RBAC/IDOR, multi-tenancy isolation, JWT/session security.
   - Injection vectors (SQLi, command injection, XSS, SSRF, path traversal).
   - Hardcoded secrets, sensitive data in logs, weak cryptography, permissive CORS/TLS, and insecure Docker/CI configs.

2. **Public Library & Supply-Chain Audit (SCA + Web Search):**
   - Inspects manifests and lockfiles (`package.json`, `pom.xml`, `pyproject.toml`, `go.mod`, `Cargo.toml`, etc.).
   - Runs local audit tools when available and **searches the internet (NVD, OSV, GitHub Security Advisories)** for reported CVEs affecting the project's public libraries.
   - Checks **reachability** in the codebase to separate real risks from noisy transitive alerts.

3. **Prioritized Actionable Spec (`/docs/security/SA00X-*.md`):**
   - Outputs `- [ ]` tasks grouped by severity (`CRITICAL`, `HIGH`, `MEDIUM`, `LOW`) plus a Dependency CVE Matrix for easy team triage.

## Output Convention

| Audit Artifact | Location | Consumer |
| --- | --- | --- |
| `SA001-<scope>.md` | `/docs/security/SA001-<scope>.md` | Team Triage → Engineer Agent → Quality Agent |

## Example Call

> "@SecurityAuditAgent, audit the entire codebase and public dependencies, search for reported CVEs, and generate a prioritized remediation spec SA001-security-audit.md."
