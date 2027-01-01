# Synchronization model

## Deliberate read-through design

The dashboard is not a database replica. It has no background poller, webhook receiver, event stream consumer, incremental cursor, local mirror, or reconciliation worker. The current server contract does not give this dashboard a general-purpose revision cursor or a subscription mechanism that would justify pretending otherwise.

Each data view is populated from the corresponding YantrikDB HTTP request. The most recent successful request is the freshness boundary. Data already rendered in a browser can become stale after the request completes; the dashboard must not label that view as continuously synchronized.

## Source of truth

| Data | Owner |
| --- | --- |
| Memories, namespace tags, conflicts, temporal records, skills, triggers | YantrikDB |
| Replication, cluster topology, health, server version/build | YantrikDB server |
| Layout, selected filters, dashboard-local operator preferences | Dashboard |
| UI summaries derived from returned records | Dashboard presentation only |

Dashboard-derived values are never written back as authoritative database state.

## Health and freshness

- `/healthz`: dashboard process liveness only.
- `/api/health`: live upstream health request.
- Cluster health: reported by the upstream `cluster` object when present.
- Data freshness: time of the most recent successful request for that view, not a background sync timestamp.

The upstream health body does not contain a semantic version. Do not infer version from a configured URL, README, or a successful health response.

## Failure and recovery

The HTTP adapter uses a bounded connect/read timeout and does not automatically retry writes. Redirects are rejected. Network errors and malformed success responses are surfaced as gateway errors; upstream HTTP errors retain their status and structured payload. A later successful request is the recovery signal. No queued changes need replay because the dashboard does not queue writes.

## Future synchronization work

Do not add polling, event streaming, webhooks, or incremental reconciliation until the server exposes a stable supported mechanism with explicit ordering, cursor, replay, and retention semantics. Until then, manual refresh and honest request-level freshness are the reliable model.
