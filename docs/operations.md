# Operations and troubleshooting

## Configuration

Copy `.env.example` to a private `.env` file and set the YantrikDB server URL/token and Supabase settings. Restrict the file permissions (for example, `chmod 600 .env`). Keep `YANTRIKDB_DASHBOARD_HOST=127.0.0.1` unless a trusted HTTPS reverse proxy and network controls are configured.

Remote YantrikDB endpoints require HTTPS. The explicit `YANTRIKDB_ALLOW_INSECURE_HTTP=true` exception is intended only for trusted isolated networks.

## Health checks

| Check | Meaning |
| --- | --- |
| `GET /healthz` | Dashboard process is responding; no upstream probe is performed |
| `GET /api/health` | Authenticated live request to YantrikDB `GET /v1/health` |
| `cluster.healthy` | Upstream cluster health when supplied |
| `status=quarantined` | Upstream process may be reachable while data service is not healthy |

Do not use `/healthz` as a database availability check.

## Request behavior

The HTTP adapter uses a 3-second connect timeout and 15-second read timeout. It rejects redirects and does not automatically retry operations. Upstream HTTP errors retain their status and JSON error body. Network failures, redirects, and invalid JSON success responses are surfaced as gateway errors.

## Recovery

1. Check dashboard process liveness.
2. Check the authenticated upstream health endpoint.
3. Verify server URL, TLS certificate, network path, and token permissions without exposing the token in logs.
4. Retry a read-only operation after restoring service.
5. Enable Admin Mode only when the operator intentionally needs a supported mutation.

There is no dashboard write queue or background synchronization job to replay after a restart.

## Validation boundary

The repository's mocked tests do not validate a real deployment's Supabase project, YantrikDB token, TLS chain, firewall, cluster quorum, or data. Run read-only smoke checks against the target deployment before enabling mutations. Treat a live destructive-operation test as inappropriate for production data.
