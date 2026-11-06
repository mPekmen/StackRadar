# Architecture decisions to validate

No implementation stack has been locked.

## Proposed components

1. **Web UI / API:** service configuration, status views, authenticated settings.
2. **Scheduler / checker:** bounded periodic HTTP(S) checks with deadlines and concurrency controls.
3. **Persistence:** services, check samples, incident transitions and retention.
4. **Notification dispatcher:** opt-in notifications, deduplication and cooldown.
5. **Read-only integrations (later):** GitHub Actions and Cloudflare deployment status.

## Safety and reliability requirements

- Prevent SSRF: restrict disallowed targets, validate DNS resolution and redirects, and document private-network policy.
- Protect secrets in storage and logs; avoid exposing tokens to the browser.
- Make failures and unavailable integrations explicit rather than showing fake green statuses.
- Record latency using defined methods; avoid claiming global availability from a single probe.
- Plan for process restarts, retries, exponential backoff and storage retention.
- Define auth boundaries, data backup, migrations, and a minimal deployment method before release.

Architecture is provisional until discovery issues are closed.
