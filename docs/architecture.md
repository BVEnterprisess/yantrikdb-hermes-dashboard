# Architecture

## Runtime shape

Hermes Dashboard is a FastAPI web application with a static HTML/CSS/JavaScript client. It is a standalone HTTP client of a separately operated YantrikDB server. It does not embed the YantrikDB engine, open its storage files, or keep a second memory database.

```mermaid
flowchart LR
  Browser[Browser UI] -->|Supabase session cookie| App[FastAPI dashboard]
  App -->|Bearer token, server-side only| API[YantrikDB HTTP API]
  API --> Store[(YantrikDB authoritative stores)]
  App --> Prefs[(Dashboard-local settings)]
```

## Responsibilities

- **Browser:** renders returned data and submits user actions to dashboard routes. It never receives `YANTRIKDB_TOKEN`.
- **FastAPI:** authenticates dashboard sessions, enforces Admin Mode for supported mutations, validates/normalizes requests, proxies supported operations, and maps upstream errors.
- **YantrikDB server:** owns database records, namespace tags, conflict decisions, triggers, skills, replication and operational state.
- **Dashboard settings:** hold presentation and operator preferences only; they are not database state.

## Health boundaries

- `GET /healthz` is process liveness. It does not contact YantrikDB.
- `GET /api/health` performs a live `GET /v1/health` through the HTTP adapter.
- YantrikDB may report a cluster object and a status such as `ok` or `quarantined`. The dashboard must not collapse process liveness and upstream/cluster health into one status.
- The current upstream health response does not include a semantic server version. The dashboard cannot claim to identify the running version from health alone.

## Authentication boundary

Supabase access tokens are verified server-side. The browser-safe Supabase publishable key may be used by the browser SDK; the YantrikDB bearer token is read only by the Python process. See [security](security.md) and [Supabase setup](supabase-auth.md).
