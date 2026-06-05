# Observability pipeline

How logs and metrics flow through the stack. All services run on a shared Docker bridge network.

## Architecture diagram

```mermaid
flowchart TB
  subgraph sources [Log & metric sources]
    BE[Backend API<br/>Winston JSON files]
    NX[Edge + frontend nginx<br/>access/error logs]
    HOST[Host /var/log]
    DOCKER[Docker container stdout]
  end

  subgraph collectors [Collectors]
    PT[Promtail]
    PR[Prometheus]
    NE[node-exporter]
    PGE[postgres-exporter]
    RE[redis-exporter]
  end

  subgraph storage [Storage]
    LOKI[(Loki)]
    PROM[(Prometheus TSDB)]
  end

  subgraph viz [Visualization & alerts]
    GF[Grafana]
    AM[Alertmanager]
    TG[Telegram / pager]
  end

  BE --> PT
  NX --> PT
  HOST --> PT
  DOCKER --> PT
  PT -->|POST /loki/api/v1/push| LOKI

  BE -->|GET /metrics| PR
  NE --> PR
  PGE --> PR
  RE --> PR
  PR -->|scrape 15s| PROM

  LOKI --> GF
  PROM --> GF
  PROM -->|firing alerts| AM
  AM --> TG
```

## Data paths

### Logs: Promtail → Loki → Grafana

1. **Backend** writes structured JSON to a shared volume (`/logs/backend/*.log`).
2. **Promtail** tails those files, parses JSON, and promotes `level`, `type`, `service` to Loki labels.
3. **Docker service discovery** collects nginx container logs; relabel rules set `job=nginx`, `component=edge|frontend`, and HTTP `status` from access lines.
4. Promtail pushes to **`http://loki:3100/loki/api/v1/push`** (not `/api/v1/push`).
5. **Grafana** queries Loki for the Application Logs and Security dashboards.

### Metrics: Prometheus → Grafana (+ Alertmanager)

1. **Prometheus** scrapes every 15s:
   - `backend:3000/metrics` — HTTP counters, histograms, Node.js runtime
   - `node-exporter:9100` — CPU, memory, disk, network
   - `postgres-exporter:9187` — connection and cache stats
   - `redis-exporter:9121` — memory and command rates
2. **Rule evaluation** runs `prometheus/alerts.yml` (CPU, disk, 5xx rate, DB down, etc.).
3. Firing alerts go to **Alertmanager**, which groups, deduplicates, and routes by severity.
4. **Grafana** uses Prometheus for performance, database, and security time-series panels; Loki panels handle sparse auth events.

### Why both Loki and Prometheus for security?

| Signal | Store | Reason |
|--------|-------|--------|
| `LOGIN_FAILED` events | Loki | Structured security logs with IP and correlation ID |
| 401 / 403 rates | Prometheus | Continuous time series from `http_requests_total` |
| Rate-limit hits | Loki | Emitted as security log lines |

## Compose wiring (reference)

Typical service dependencies:

```
promtail → depends_on: loki
grafana  → depends_on: prometheus (healthy)
nginx    → depends_on: grafana, prometheus (healthy)  # optional ordering for admin proxies
```

Persistent volumes: `prometheus_data`, `loki_data`, `grafana_data`, `alertmanager_data`.

## Health checks

- **Loki** — `wget` on `:3100/ready`
- **Prometheus** — `/-/healthy`
- **Grafana** — `/api/health`
- **Alertmanager** — `/-/healthy`

## Operational notes

- Promtail needs Docker socket access for `docker_sd_configs` — consider a socket proxy in hardened environments.
- Set `COMPOSE_CONTAINER_PREFIX` consistently so Promtail drop/relabel regexes match your container names.
- Grafana datasource provisioning points Prometheus at `http://prometheus:9090` and Loki at `http://loki:3100`.
