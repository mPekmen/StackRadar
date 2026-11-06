# StackRadar roadmap

This is a planning document, **not a list of completed features**. Scope and technology choices may change after a proof of concept.

| Stage | Goal | Exit criteria |
| --- | --- | --- |
| **Discovery** | Validate audience, competitors, threat model, and deployment constraints | Short decision record and agreed MVP |
| **v0.1** | Services, HTTP uptime checks, status history, web UI | Checks are bounded, persisted, testable; UI displays real data |
| **v0.2** | TLS expiry, DNS change tracking, notifications | Distinguish transient errors, emit useful alerts without flooding |
| **v0.3** | GitHub Actions and Cloudflare read-only integrations | Token scopes documented; failures degrade gracefully |
| **v0.4** | Incidents, maintenance windows, trends | Clear history and recovery lifecycle |
| **v1.0** | Secure self-hosted release, docs, deployment and upgrade path | Authentication, backups, observability, tests, installation guide |

## MVP non-goals

- Public SaaS, payments, user organizations, or a mobile application.
- Full infrastructure management or pushing deployments.
- Scanning arbitrary private IP ranges from an internet-facing service.

## Quality gates

Use automated tests, typed interfaces, dependency scanning, and reproducible deployment. Validate rate limits, retry strategy, retention, clock/timezone handling, authentication and secrets management before a public release.

## Next actions

See GitHub Issues for independently actionable discovery and MVP tasks.
