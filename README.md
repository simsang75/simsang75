# Hi, I'm Seema 👋

Software Engineer in London. 8 years at Idio, later Optimizely, working on
Content Recommendations: a multi-tenant SaaS platform that personalises content
on enterprise websites.

Most of that work lives in private company repos, so the green squares are all
you'll see of it here. This is what's behind them.

## Back end, platform and SDK (2025 – 2026)

- **JavaScript SDK.** Started and wrote most of a TypeScript SDK to replace two
  legacy browser scripts with one CSP-safe bundle, served the same to every
  region. Proved it was a drop-in replacement with parity tests against the
  production scripts in jsdom and three browsers (Playwright). Spec-driven
  with OpenSpec.
- **Content sync from Optimizely's data platform.** Changes across the PHP API,
  the background jobs and a Kotlin/Spring sync service, so customer content
  could flow in without scraping.
- **Security.** Closed every path that let read-only users change data, and
  fixed session cookie and login issues in the dashboard.
- **Reliability.** Fixed large and long-running feed imports, found the root
  cause of a regional outage and wrote the RCA, and fixed data disks unmounting
  at random in our Chef setup.
- **Scraping service (Python).** Custom scrapers, including login-protected
  sites, and a language detection fix.
- **CI and tooling.** Moved CI for four PHP repos to MySQL 8.4 (approved, not yet
  merged), set up linting and CI for the SDK,
  and built AI developer skills the team uses day to day.
- **Support.** Around 50 escalated customer cases, traced through
  Elasticsearch, MySQL and server logs.

## Front end (2018 – 2024)

- Customer-facing recommendation widgets: carousels, fly-ins, filters,
  dataLayer and conversion tracking, for a wide range of enterprise sites.
- Moved the widget library to Mustache so it runs under strict
  Content Security Policy.

## Tech

TypeScript · JavaScript · PHP · Python · Kotlin · MySQL · Elasticsearch ·
Redis · Docker · Azure · Chef · GitHub Actions · Datadog · Playwright · Vitest

📫 [LinkedIn](https://linkedin.com/in/seema-sangwan)
