# NOC GPT V4.0 — Unified Intelligence Edition (release candidate)

This package merges the uploaded V3.1 workspace and operations modules with the V3.0 saved-target query engine, under the V3.1 Bridge protocol. The application is static and does not require Node.js, Python, or a server on the operator's computer. Tests use Node.js only in a development environment.

## Package

- `index.html`, `vendor/`: application and existing offline PDF/OCR assets.
- `.github/workflows/static.yml`: existing GitHub Pages deployment workflow; only the application and vendor assets are staged for Pages. Deployment was not tested against GitHub.
- `extension/`, `NOC_Ultimate_Bridge_V4.0.zip`: matching unpacked Chrome extension source and installable archive.
- `tests/`: reproducible mock integration and app logic tests.
- `SHA256SUMS.txt`: integrity manifest for packaged files (excluding the manifest itself).
- Original V3.1 documentation is kept under `docs/v3.1/` for context, not as V4 instructions.

## Existing repository and data

Keep the existing approved GitHub Pages origin and repository. Back up the workspace (encrypted export recommended) and extension folder before replacing files. V4 uses the same `noc-intelligence` IndexedDB and preferences keys as the provided V3.0 and V3.1 HTML. V4 validates the V3.0 schema with a missing operations array and supports its larger document body limit; actual migration of an existing encrypted production vault has not been exercised. Once V4 writes operation records, reverting to V3.0 may require the old backup. Do not upload private runbooks, incident logs, backups, secrets, or company identifiers to a public repository. Use an organization-approved deployment.

In the same repository, publish the root `index.html`, complete `vendor/`, and `.github/workflows/static.yml` (GitHub Pages source: GitHub Actions). The full package may be kept in an approved private repository. Do not mix old extension files with V4. Extract the new Bridge to a clean directory, or back up and replace the contents of the existing unpacked directory and reload the extension. The extension ID can change on a different install path; check the ID in the app settings. V4 preserves V3.1 config schema but cannot guarantee migration of V3.0 session configuration and credentials. Re-enter authorized session tokens locally when required. Revoke the previously exposed Grafana token.

## Bridge configuration

The V4 options page has a connection setup form and an editable JSON configuration, an automatic metric policy, an exact saved-target review UI, and sanitized diagnostic export. The previous repository URL is prefilled as an editable draft only; confirm it is your approved app. Save only company-approved host, folder, datasource and PagerDuty service identifiers. No actual company configuration, tokens, or runbooks are included. Every Grafana connection requires an explicit folder allowlist; every PagerDuty connection requires approved services. Tokens stay in extension session storage. Configure the Gemini/Groq keys and model permissions locally in the web app and explicitly authorize external AI use; nothing in this release grants AI-provider permissions automatically.

Static CloudWatch and Prometheus metrics can be automatically executed only with explicit opt-in, an approved folder/datasource and bounded time/rate limits. AMP and resolved dynamic targets require exact saved target review. A resolved variable alone is not proof that a metric executed. For SQL, review the exact allowed aggregate query, confirm a genuinely read-only datasource, then authorize one execution (5-minute grant; consumed on attempt). SQL automatic baselines are blocked. Redis supports bounded, selected INFO fields and current snapshots only. Changed query fingerprints require re-review. The application does not support arbitrary SQL, DDL/DML, raw rows, log export, arbitrary host access, or access-policy bypass. Full mixed-datasource joins, Dashboard datasource dependencies, all Grafana transformations, arbitrary variable query types, and unsupported plugins remain out of scope. Raw query results may differ from transformed Grafana panels. The source registry, impact/baseline/recovery logic, local archive, browser source inspector, OCR/PDF, encrypted vault and existing Operations Center are retained from V3.1; some require operator-configured service bindings or source pages. Background health checks are not guaranteed continuous during browser suspension, shutdown, device sleep or VPN loss.

## Tests and known limitations

Executed: 7 integration test groups and 3 application logic test groups, all passing in a mocked HTTP/Chrome or Node VM environment. All extension JS and inline script syntax checked; inline CSP digest checked. Browser navigation to the test app was blocked by environment administration (`ERR_BLOCKED_BY_ADMINISTRATOR`), so the real browser, Extension loading in the operator's Chrome, local vault migrations, actual GitHub Pages publishing, real AMP and company Grafana/PagerDuty authentication are not certified. Production acceptance must compare numeric results with Grafana in the same time window, verify authorized sources and verify no leakage. This is a complete distributable release candidate, not a certified production build. No external writes or Jira automatic posting are enabled.
