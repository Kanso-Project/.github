# Security Policy

## Reporting a Vulnerability (Private Disclosure Only)

If you discover a real security vulnerability (such as credential leakage, authentication bypass, unsafe deserialization, SSRF, or arbitrary file write) in any **Kanso-Project** repository:

1. **Do NOT open a public issue** (including public `type: Security` issues) with exploit details, proof-of-concept payloads, or exposed API keys/tokens/cookies.
2. Report it privately using GitHub's **Private Vulnerability Reporting** (Security Advisories) on the affected repository:
   `https://github.com/Kanso-Project/<repo>/security/advisories/new`
3. If Private Vulnerability Reporting is unavailable on a repository, open a minimal contact issue requesting a private channel without disclosing technical details.

> **Note on Public `Security` Issues:** The native `Security` Issue Type on [Kanso-Project Management (Project #2)](https://github.com/orgs/Kanso-Project/projects/2) is reserved strictly for **non-sensitive security hardening** (e.g., GitHub Actions `permissions:` tightening, `env:` expression hardening, secret-scanning hygiene, and dependency bumps).

## Supported Channels

- `repository.kanso` `v2.x` (`repo/`, `omega/`, `piers/` — SHA-256 verified)
- Active Kodi 21 (`omega`) and Kodi 22 (`piers`) add-on releases
- Active `gatecrasher-webext` Firefox & Chrome releases
