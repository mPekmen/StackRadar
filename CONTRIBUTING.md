# Contributing to StackRadar

StackRadar is in the planning stage. The repository currently describes a proposed product rather than a working monitoring service. A software license has not yet been selected; please open a discussion with the maintainer before submitting substantial implementation work.

## Proposing changes

- Check the [roadmap](docs/roadmap.md), [architecture notes](docs/architecture.md), and existing issues before proposing a feature.
- Describe the problem, the proposed behavior, and the acceptance criteria. Distinguish implemented functionality from planned functionality.
- Keep pull requests focused. For documentation changes, verify Markdown links and ensure descriptions match the current project status.
- For implementation proposals, include a test plan and explain handling of timeouts, retries, concurrency limits, and error states where relevant.

## Security and privacy

Monitoring must be authorized. Proposals should account for SSRF, redirects, DNS rebinding, request budgets, and protection of credentials. Use synthetic test data and do not include access tokens, production endpoint credentials, or sensitive network details in public issues or pull requests.

Do not publish exploitable vulnerability details in a public issue. Contact the maintainer privately to coordinate disclosure.
