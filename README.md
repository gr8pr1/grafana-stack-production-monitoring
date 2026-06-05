# Grafana Stack — Production Monitoring

Production-ready observability configs for Docker Compose applications: **Grafana**, **Prometheus**, **Loki**, **Promtail**, and **Alertmanager**. Includes provisioned dashboards, alert rules, log shipping, and example notification routing.

Designed to plug into a parent `docker-compose.yml` that runs your app (`backend`, `frontend`, `nginx`) alongside exporters and the monitoring stack on a shared bridge network.

## Stack overview

| Component | Role |
|-----------|------|
| **Prometheus** | Scrapes metrics every 15s; evaluates alert rules |
| **Loki** | Stores and indexes log streams from Promtail |
| **Promtail** | Tails app log files, host logs, and Docker container stdout |
| **Grafana** | Dashboards and datasources (Prometheus + Loki) |
| **Alertmanager** | Groups, deduplicates, and routes firing alerts |

```mermaid
flowchart TB
  subgraph sources [Log and metric sources]
    BE[Backend API]
    NX[Nginx access/error logs]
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

  subgraph viz [Visualization and alerts]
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
  PR --> PROM

  LOKI --> GF
  PROM --> GF
  PROM -->|firing alerts| AM
  AM --> TG
```

See [docs/PIPELINE.md](docs/PIPELINE.md) for data-path details, health checks, and operational notes.

## Repository layout

| Path | Purpose |
|------|---------|
| `prometheus/` | Scrape targets (`prometheus.yml`) and alert rules (`alerts.yml`) |
| `grafana/dashboards/` | Provisioned dashboard JSON |
| `grafana/provisioning/` | Datasource and dashboard provider configs |
| `loki/` | Log aggregation config and custom image (`Dockerfile` adds `busybox` for health checks) |
| `promtail/` | Log shipping — file tails, JSON parsing, Docker service discovery |
| `alertmanager/` | Example routing config (`alertmanager.yml.example`) |
| `docs/` | Architecture and pipeline documentation |
| `images/` | Dashboard screenshots for README and docs |

## Quick start

These configs mount as read-only volumes in Docker Compose. Adjust paths if you vendor this repo as a submodule or copy it into your project root.

**Before first run:**

```bash
cp alertmanager/alertmanager.yml.example alertmanager/alertmanager.yml
# Edit alertmanager/alertmanager.yml — set TELEGRAM_* or replace receivers
```

`alertmanager/alertmanager.yml` is gitignored so tokens are not committed accidentally.

Attach monitoring services to the same Docker network as your app (`backend`, `nginx`, exporters). If your app already defines a network, mark it external:

```yaml
networks:
  default:
    name: app_net
    external: true
```

Startup order: `promtail` depends on Loki; Grafana should wait for Prometheus to be healthy. See [docs/PIPELINE.md](docs/PIPELINE.md#compose-wiring-reference).

The `app_logs` volume in the Promtail service must match the named volume where your backend writes JSON logs (for example `/logs/backend/*.log`).

```yaml
services:
  prometheus:
    image: prom/prometheus:v2.55.1
    volumes:
      - ./grafana-stack-production-monitoring/prometheus/prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - ./grafana-stack-production-monitoring/prometheus/alerts.yml:/etc/prometheus/alerts.yml:ro
      - prometheus_data:/prometheus

  grafana:
    image: grafana/grafana:11.4.0
    volumes:
      - ./grafana-stack-production-monitoring/grafana/provisioning:/etc/grafana/provisioning:ro
      - ./grafana-stack-production-monitoring/grafana/dashboards:/var/lib/grafana/dashboards:ro
      - grafana_data:/var/lib/grafana

  loki:
    build: ./grafana-stack-production-monitoring/loki
    volumes:
      - ./grafana-stack-production-monitoring/loki/loki.yml:/etc/loki/loki.yml:ro
      - loki_data:/loki

  promtail:
    image: grafana/promtail:3.6.4
    volumes:
      - ./grafana-stack-production-monitoring/promtail/promtail.yml:/etc/promtail/promtail.yml:ro
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - /var/log:/var/log:ro
      # Shared volume where backend writes JSON logs:
      - app_logs:/logs/backend:ro

  alertmanager:
    image: prom/alertmanager:v0.28.0
    volumes:
      - ./grafana-stack-production-monitoring/alertmanager/alertmanager.yml:/etc/alertmanager/alertmanager.yml:ro
      - alertmanager_data:/alertmanager
```

### Environment variables

| Variable | Purpose |
|----------|---------|
| `TELEGRAM_BOT_TOKEN` | Alertmanager Telegram bot token (never commit real values) |
| `TELEGRAM_CHAT_ID` | Alertmanager Telegram chat ID |

### Container name prefix (Promtail)

Promtail relabel rules in `promtail/promtail.yml` are **hardcoded** to match Docker container names like `/app-backend`, `/app-nginx`, and `/app-frontend`. If your Compose project uses a different prefix, edit the regex patterns in that file — there is no runtime env var for this.

### Prometheus scrape targets

| Job | Target | Metrics |
|-----|--------|---------|
| `backend` | `backend:3000/metrics` | HTTP counters, histograms, Node.js runtime |
| `node-exporter` | `node-exporter:9100` | CPU, memory, disk, network |
| `postgres` | `postgres-exporter:9187` | Connection and cache stats |
| `redis` | `redis-exporter:9121` | Memory and command rates |

Update `prometheus/prometheus.yml` if your service hostnames differ.

### Health checks

| Service | Endpoint |
|---------|----------|
| Loki | `http://loki:3100/ready` |
| Prometheus | `http://prometheus:9090/-/healthy` |
| Grafana | `http://grafana:3000/api/health` |
| Alertmanager | `http://alertmanager:9093/-/healthy` |

## Grafana dashboards

Dashboards are auto-provisioned from `grafana/dashboards/`. Loki is the default datasource; Prometheus panels reference `uid: prometheus`.

| Dashboard | Config | Screenshot |
|-----------|--------|------------|
| Default Dashboard | `grafana/dashboards/default-dashboard/default-home.json` | [images/default-dashboard.png](images/default-dashboard.png) |
| System Overview | `grafana/dashboards/system-overview.json` | [images/system-overview.png](images/system-overview.png) |
| Application Performance | `grafana/dashboards/application-performance.json` | [images/application-performance.png](images/application-performance.png) |
| Database & Cache | `grafana/dashboards/database-cache.json` | [images/database-cache.png](images/database-cache.png) |
| Security & Access | `grafana/dashboards/security-access.json` | [images/security-access.png](images/security-access.png) |
| Application Logs | `grafana/dashboards/application-logs.json` | [images/application-logs.png](images/application-logs.png) |

### Default Dashboard (`default-dashboard/default-home.json`)

Home overview with links to detail dashboards.

![Default Dashboard — service health, host resources, API metrics, and security summary](images/default-dashboard.png)

| Panel | Source | Measures |
|-------|--------|----------|
| Backend API / PostgreSQL / Redis / Host Agent | Prometheus `up` | Scrape target reachability |
| CPU / Memory / Disk (root) | node-exporter | Host resource gauges |
| System Uptime / Load avg (5m) | node-exporter | Host stability |
| Request Rate / Error Rate / p95 Latency / Requests In Flight | Prometheus HTTP metrics | API throughput and health |
| Failed Logins (1h) | Loki `type=security` | `LOGIN_FAILED` / `AUTH_FAILED` events |
| 401 / 403 / 5xx (1h) | Prometheus `http_requests_total` | Access-control and server errors |
| HTTP Traffic by Status | Prometheus | Request rates per status class |
| CPU & Memory | node-exporter | Host trends alongside app traffic |
| Login Activity | Loki | Successful vs failed login trends |

### System Overview (`system-overview.json`)

Host metrics: uptime, load average, file descriptors, swap, CPU modes, memory and disk utilization, disk I/O, network throughput.

![System Overview — CPU, memory, disk, network, and load metrics](images/system-overview.png)

### Application Performance (`application-performance.json`)

Request rate, 5xx error rate, p95 latency, in-flight requests, status breakdown, latency percentiles (p50/p95/p99), Node.js heap/RSS, event loop lag.

![Application Performance — HTTP throughput, latency percentiles, and Node.js runtime](images/application-performance.png)

### Database & Cache (`database-cache.json`)

PostgreSQL active connections, cache hit ratio, transactions/s, deadlocks; Redis memory, keyspace hit ratio, commands/s, evictions. Set `datname` in panel queries to match your database name.

![Database & Cache — PostgreSQL connections and Redis memory / hit rates](images/database-cache.png)

### Security & Access (`security-access.json`)

| Panel | Source | Measures |
|-------|--------|----------|
| Failed / successful logins (by window) | Loki | Rolling counts for 10m / 1h / 10h / 24h |
| Failed login ratio | Loki | Brute-force signal |
| Failed logins by IP | Loki | Top offending IPs |
| 403 / 401 responses | Prometheus | Forbidden and unauthorized rates |
| Rate Limit Events | Loki | Rate-limiter hits from app logs |
| Active Sessions Estimate | Derived | Approximate concurrent sessions |

![Security & Access — login attempts, HTTP 401/403, and rate-limit events](images/security-access.png)

### Application Logs (`application-logs.json`)

Structured log browser (timestamp, level, service, type, message, correlation ID), error rate over time, auth event timeline, top error messages, nginx HTTP status distribution, request latency from completion log lines.

![Application Logs — structured log stream, error trends, and HTTP status breakdown](images/application-logs.png)

## Prometheus alerts

Rules in `prometheus/alerts.yml`:

| Alert | Severity | Trigger |
|-------|----------|---------|
| HighCPUUsage | warning | CPU > 80% for 5m |
| HighMemoryUsage | warning | Memory > 85% for 5m |
| DiskSpaceLow | critical | Root disk < 15% free |
| BackendDown | critical | `up{job="backend"} == 0` for 1m |
| HighErrorRate | warning | 5xx rate > 5% for 5m |
| SlowResponseTime | warning | p95 latency > 2s for 5m |
| PostgreSQLDown | critical | Postgres exporter down |
| TooManyConnections | warning | > 80 DB connections |

Firing alerts route to Alertmanager. See [alertmanager/README.md](alertmanager/README.md) and `alertmanager/alertmanager.yml.example` for Telegram routing. Replace `${TELEGRAM_BOT_TOKEN}` and `${TELEGRAM_CHAT_ID}` at deploy time — never commit real tokens.

## Security notes

- Promtail requires Docker socket access for `docker_sd_configs`. Use a socket proxy in hardened environments.
- Loki runs with `auth_enabled: false` — restrict network access to the monitoring bridge.
- Grafana datasource provisioning uses in-cluster URLs (`http://prometheus:9090`, `http://loki:3100`).

## License

[MIT](LICENSE) — configs are provided as-is for reference and reuse. Adapt to your project's security and compliance requirements.
