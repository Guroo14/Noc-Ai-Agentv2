# V4.0 actual local test results

Mock HTTP / Chrome APIs and Node VM, no company endpoints:
```
PASS scope, stable synthetic IDs, hidden and unsafe target rejection, external no query preview
PASS CloudWatch PROP and SEARCH, static Prometheus automatic execution
PASS PostgreSQL and ClickHouse exact approval, one-time SQL execution, no second execution
PASS Redis INFO bounded fields, snapshot label, sensitive field exclusion
PASS AMP resource labels, exact approval, resolved expression, changed fingerprint denial
PASS PagerDuty service isolation, historical incident status, sanitized diagnostics
PASS global request rate limit
7/7 integration groups PASS (mock HTTP and Chrome APIs only)
PASS RAG platform isolation, explicit dashboard/panel plan, time range, numeric evidence guard, CSP digest
PASS bounded chat-to-Bridge investigation, approved panel execution, explicit blocked coverage
PASS preserved operations correlation, customer signal evaluation, recovery coverage logic
3/3 application logic groups PASS (Node VM; no live browser or company endpoints)
```

All extension JS and inline script passed node --check. Browser smoke was blocked by ERR_BLOCKED_BY_ADMINISTRATOR when opening localhost. No live Grafana, PagerDuty, AMP, Chrome integration, GitHub deployment, or production vault migration was certified.
