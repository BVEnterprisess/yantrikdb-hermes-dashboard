# Security model

## Secrets and transport

- `YANTRIKDB_TOKEN` is read by the FastAPI process and is never returned in browser configuration or JavaScript.
- Upstream redirects are not followed, and the adapter redacts the bearer token from upstream error payloads.
- Requests use a bounded connect/read timeout.
- Non-loopback YantrikDB URLs must use HTTPS by default. `YANTRIKDB_ALLOW_INSECURE_HTTP=true` is an explicit exception for trusted isolated networks only. Loopback HTTP is permitted for local development.
- Do not put credentials, query strings, or fragments in `YANTRIKDB_SERVER_URL`.

## Dashboard authentication

When Supabase Auth is enabled, FastAPI verifies the access token against Supabase for protected requests and fails closed if verification is unavailable or invalid. The access token is stored in an `HttpOnly`, `SameSite=Lax` cookie, with `Secure` set when the request scheme is HTTPS. The browser uses only the Supabase publishable key. Never configure a service-role or secret key.

The application also retains legacy dashboard-password support for configurations where Supabase Auth is not enabled. Do not expose a dashboard without an effective authentication mechanism.

## Authorization and destructive operations

Dashboard Admin Mode is a second gate for supported write operations, not a replacement for YantrikDB server-side authorization. Keep it off unless needed and use a least-privilege YantrikDB token.

**Forget is irreversible.** Since server v0.25.0, the server permanently erases forgotten memory content from its active replicated copies. Operation identifiers and record identifiers remain for replication/idempotency; the memory text does not remain as an audit record. Independent backups, preserved quarantine state copies, and nodes that are offline are outside the immediate erasure boundary. Back up data before destructive operations and follow the server's upgrade/backup guidance.

## Browser and deployment

Bind to loopback by default. For remote access, place the dashboard behind a trusted HTTPS reverse proxy and configure forwarded scheme handling correctly so secure cookies are set. Restrict access at the network layer. Do not log tokens, session cookies, or memory payloads.

The current application uses `SameSite=Lax` cookies but does not implement a separate synchronizer CSRF-token mechanism. Keep the dashboard same-origin, do not enable permissive cross-origin credentialed access, and review CSRF protections before broad public exposure.
