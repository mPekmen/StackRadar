# StackRadar

**Developer operations, in one clear view.**

StackRadar is a planned, self-hostable, open-source developer operations hub for monitoring websites, APIs, and deployment pipelines. It aims to connect **uptime, HTTP response times, TLS certificate status, DNS changes, CI/CD status, and incident history** without requiring a heavyweight observability stack.

> **Status: planning / pre-development.** This repository currently contains a roadmap and design tasks, not a working monitoring product.

## Who it's for

Independent developers and small teams managing multiple websites or services and wanting one practical place to see what changed, what broke, and what needs attention.

## Proposed early releases

**v0.1 — core monitoring**

- Register and organize services and HTTP(S) endpoints.
- Periodically check endpoint health and latency, with timeout handling.
- Store a limited history of checks and display recent status in a small accessible dashboard.

**v0.2 — monitoring and alerting extensions**

- Track TLS certificate expiry and DNS changes.
- Send configurable notifications with cooldown and recovery events, including alerts before certificate expiration.

Self-hosting and installation documentation remain project goals. See the roadmap for subsequent milestones, including the secure self-hosted v1.0 release. The MVP scope remains provisional pending discovery.

**Not in the MVP:** full log aggregation, APM, synthetic browser monitoring, multi-tenant SaaS billing, or unlimited external probing.

## Principles

- Self-hostable and open by design; no hidden dependence on pekmen.net.
- No invented monitoring statistics or uptime guarantees.
- Health checks must use safe network policies (avoid SSRF and internal-network abuse).
- Minimize stored personal data; protect credentials and integration tokens.
- Build a reliable small release before adding GitHub Actions, Cloudflare, or broader observability integrations.

## Project planning

See [the roadmap](docs/roadmap.md), [initial architecture notes](docs/architecture.md), and [GitHub Issues](../../issues).

Before proposing changes, read the [contribution guidelines](CONTRIBUTING.md).

## License

A license has **not been selected yet**. Public source visibility does not by itself grant a right to reuse the code when implementation begins.

---

Maintained by Mert Pekmen. Not affiliated with existing products with similar names.
