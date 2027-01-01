# YantrikDB integration

## Contract reference

The adapter is source-reviewed against `BVEnterprisess/yantrikdb-server` **v0.25.1**, whose package version is declared in `crates/yantrikdb-server/Cargo.toml` and whose release notes are in `CHANGELOG.md` (December 26, 2026). This is not a live deployment compatibility test. The server's `GET /v1/health` response does not provide a semantic version field, so the dashboard cannot automatically prove the version of a running server.

## Request path

1. Browser sends a request to a protected FastAPI `/api/*` route with its dashboard session cookie.
2. Middleware validates the Supabase access token server-side when Supabase Auth is enabled.
3. Mutating routes also enforce dashboard Admin Mode; YantrikDB independently enforces its own token permissions.
4. `HTTPBackend` sends a bounded request to the configured server with a server-side bearer token, does not follow redirects, and redacts the token from returned error payloads.
5. Upstream status and JSON error envelopes are preserved. Network failures, redirects, and malformed successful JSON responses become gateway errors. Unsupported operations return explicit `501` responses.

## Implemented route families

The dashboard adapter maps health, stats, identity-scope reads, memory list/detail, recall, conflict list/resolution, forget, think, temporal reads, trigger list/history/actions, and skill search/detail/outcome operations to their corresponding `/v1/*` endpoints. The authoritative mapping is implemented in `backend.py`; route-level authorization and dashboard response behavior are in `app.py`.

The server source and changelog establish several important limits:

- `/v1/stats` is database-wide, not filtered by row namespace.
- `/v1/health` may report cluster health and quarantine status, but does not report a semantic server version.
- `think` is a server-wide/node-local maintenance operation rather than a namespace-scoped read.
- Trigger history and trigger actions have node-local operational scope.
- Some operations are not exposed or not safely replicated by the server; the dashboard must return an explicit unsupported response rather than simulate them.
- The current server's `/v1/forget` permanently erases forgotten content from active server/replicated copies. It does not erase independent backups, preserved quarantine copies, or offline nodes until they return.

## Namespace semantics

The dashboard's `__all__` selector is an internal UI sentinel and is omitted from upstream parameters. Every other namespace value is an opaque row tag passed through unchanged. The selector is not a tenant/database identity selector.

## Verification boundary

Automated tests with mocked HTTP responses can prove URL/method/header/body construction, timeout and redirect settings, error mapping, token redaction, and namespace handling. They cannot prove the deployment's network route, token permissions, TLS certificate, running server version, or live cluster state. A deployment operator must validate the actual server with read-only health and data requests before enabling writes.
