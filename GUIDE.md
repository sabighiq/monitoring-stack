# Linux Infrastructure Monitoring Stack
### Prometheus + Grafana + Alertmanager — Complete DevOps Guide

---

## Prerequisites

- Docker + Docker Compose installed
- A Linux VM or your local machine (Ubuntu/Debian recommended)
- Ports 3000, 9090, 9093, 9100, 8080, 9113, 9187, 80 free

---

## Project structure

```
monitoring-stack/
├── docker-compose.yml
├── nginx/
│   └── nginx.conf
├── prometheus/
│   ├── prometheus.yml
│   └── rules/
│       └── alerts.yml
├── alertmanager/
│   └── alertmanager.yml
└── grafana/
    └── provisioning/
        ├── datasources/
        │   └── prometheus.yml
        └── dashboards/
            └── dashboards.yml
```

---

## Step 1 — Clone and start the stack

```bash
# Go into the project folder
cd monitoring-stack

# Start everything (first run pulls images — takes ~2 min)
docker compose up -d

# Verify all containers are running
docker compose ps
```

You should see 8 containers all in `running` state:
`nginx`, `nginx-exporter`, `postgres`, `postgres-exporter`,
`node-exporter`, `cadvisor`, `prometheus`, `alertmanager`, `grafana`

---

## Step 2 — Verify Prometheus is scraping

Open `http://localhost:9090` in your browser.

Go to **Status → Targets**. You should see all 5 jobs (`prometheus`,
`node-exporter`, `cadvisor`, `nginx`, `postgres`) with state `UP`.

If any target shows `DOWN`, check:
```bash
docker compose logs <service-name>
```

**Run your first PromQL query** — click on the Graph tab and try:

```promql
# CPU usage % per core
100 - (rate(node_cpu_seconds_total{mode="idle"}[5m]) * 100)

# Available memory in GB
node_memory_MemAvailable_bytes / 1024 / 1024 / 1024

# Disk usage %
(1 - node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"}) * 100

# Number of running containers
count(container_last_seen{name!=""})

# Nginx active connections
nginx_connections_active
```

---

## Step 3 — Explore the data model (key concept)

Every metric in Prometheus has **labels** — key-value pairs that
identify what the metric belongs to. Understanding labels is the most
important PromQL skill.

```promql
# See all labels on a metric
node_cpu_seconds_total

# Filter by label
node_cpu_seconds_total{mode="idle"}
node_cpu_seconds_total{mode="idle", cpu="0"}

# Aggregate across labels with 'by'
avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m]))

# Aggregate and drop labels with 'without'
sum without(cpu) (rate(node_cpu_seconds_total[5m]))
```

---

## Step 4 — Open Grafana and connect

Open `http://localhost:3000`

Login: `admin` / `admin123`

Prometheus is already connected as a datasource (provisioned automatically).
Go to **Connections → Data sources** to verify.

---

## Step 5 — Build Dashboard 1: Host overview

Go to **Dashboards → New → New dashboard → Add visualization**

Select **Prometheus** as the data source. Build these panels:

### Panel 1 — CPU usage gauge
```promql
100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```
- Visualization: **Gauge**
- Unit: **Percent (0-100)**
- Thresholds: 80 = yellow, 90 = red

### Panel 2 — Memory usage time series
```promql
(1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100
```
- Visualization: **Time series**
- Unit: **Percent (0-100)**

### Panel 3 — Disk usage per mount
```promql
(1 - (node_filesystem_avail_bytes / node_filesystem_size_bytes)) * 100
```
- Visualization: **Bar gauge**
- Legend: `{{mountpoint}}`

### Panel 4 — Network traffic
```promql
# Received bytes/sec
rate(node_network_receive_bytes_total{device!="lo"}[5m])

# Transmitted bytes/sec
rate(node_network_transmit_bytes_total{device!="lo"}[5m])
```
- Visualization: **Time series**
- Unit: **bytes/sec (SI)**

### Panel 5 — System load
```promql
node_load1    # 1-minute load average
node_load5    # 5-minute
node_load15   # 15-minute
```

Save as **"Host Overview"**

---

## Step 6 — Build Dashboard 2: Container metrics

New dashboard. Build these panels:

### Panel 1 — CPU per container
```promql
rate(container_cpu_usage_seconds_total{name!=""}[5m]) * 100
```
- Legend: `{{name}}`

### Panel 2 — Memory per container
```promql
container_memory_usage_bytes{name!=""}
```
- Unit: **bytes (SI)**
- Legend: `{{name}}`

### Panel 3 — Container restart count
```promql
increase(container_start_time_seconds{name!=""}[1h])
```

### Panel 4 — Network I/O per container
```promql
rate(container_network_receive_bytes_total{name!=""}[5m])
```

Save as **"Container Stats"**

---

## Step 7 — Build Dashboard 3: Nginx

### Panel 1 — Active connections (stat)
```promql
nginx_connections_active
```

### Panel 2 — Requests per second
```promql
rate(nginx_http_requests_total[5m])
```

### Panel 3 — Connection states (time series)
```promql
nginx_connections_reading
nginx_connections_writing
nginx_connections_waiting
```

Save as **"Nginx Traffic"**

---

## Step 8 — Build Dashboard 4: PostgreSQL

### Panel 1 — Active connections
```promql
pg_stat_activity_count{state="active"}
```

### Panel 2 — Transactions per second
```promql
rate(pg_stat_database_xact_commit{datname="appdb"}[5m])
+
rate(pg_stat_database_xact_rollback{datname="appdb"}[5m])
```

### Panel 3 — Cache hit ratio (should be > 95%)
```promql
pg_stat_database_blks_hit{datname="appdb"}
/
(pg_stat_database_blks_hit{datname="appdb"} + pg_stat_database_blks_read{datname="appdb"})
* 100
```

### Panel 4 — Deadlocks
```promql
rate(pg_stat_database_deadlocks{datname="appdb"}[5m])
```

Save as **"PostgreSQL Health"**

---

## Step 9 — Add a Grafana variable (make dashboards dynamic)

In any dashboard → **Settings → Variables → Add variable**

- Name: `instance`
- Type: **Query**
- Query: `label_values(node_cpu_seconds_total, instance)`

Now use `$instance` in your PromQL queries to filter by host.
This is how you make one dashboard work across many servers.

---

## Step 10 — Set up Alertmanager with Slack

### Get a Slack webhook:
1. Go to `https://api.slack.com/apps`
2. Create a new app → Incoming Webhooks → Activate
3. Add webhook to your workspace, pick a channel
4. Copy the webhook URL

### Update alertmanager.yml:
```yaml
global:
  slack_api_url: "https://hooks.slack.com/services/YOUR/ACTUAL/WEBHOOK"

route:
  receiver: "slack-alerts"   # Change from "blackhole" to enable alerts
```

### Reload Alertmanager (no restart needed):
```bash
curl -X POST http://localhost:9093/-/reload
```

### Check alert rules are loaded in Prometheus:
Go to `http://localhost:9090/alerts` — you should see all your rules.

---

## Step 11 — Test your alerts (most important step)

### Trigger a CPU alert:
```bash
# Install stress tool inside a container
docker run --rm -it debian:bullseye bash
apt-get update && apt-get install -y stress
stress --cpu 4 --timeout 300
```

Watch `http://localhost:9090/alerts` — within 2 minutes `HighCPUUsage`
should turn yellow (PENDING) then red (FIRING).

### Trigger an InstanceDown alert:
```bash
# Stop node-exporter
docker compose stop node-exporter

# Wait 1 minute, then check alerts page
# Restart it
docker compose start node-exporter
```

### Fill disk (careful — use a tmpfs or test path):
```bash
# Watch DiskSpaceLow trigger
fallocate -l 10G /tmp/bigfile
# Clean up
rm /tmp/bigfile
```

---

## Step 12 — Silence an alert (Alertmanager UI)

Open `http://localhost:9093`

During maintenance you can silence alerts:
- Click **Silences → New Silence**
- Match label: `alertname = InstanceDown`
- Set duration: `2h`
- Comment: `Planned maintenance`

This stops notifications without disabling the rule.

---

## Step 13 — Import community dashboards (bonus)

Grafana has thousands of pre-built dashboards at `grafana.com/grafana/dashboards`

Go to **Dashboards → Import** and enter these IDs:

| Dashboard | ID |
|---|---|
| Node Exporter Full | `1860` |
| Docker cAdvisor | `14282` |
| PostgreSQL | `9628` |
| Nginx | `9614` |
| Alertmanager | `9578` |

These are production-quality dashboards used by real companies.
Studying their PromQL queries is one of the best ways to learn.

---

## Common PromQL patterns to memorize

```promql
# Rate of change over time (for counters)
rate(metric[5m])

# Percentage
(value / total) * 100

# Per-instance average
avg by(instance) (metric)

# Top N consumers
topk(5, metric)

# Alert: metric is missing (exporter is down)
absent(up{job="node-exporter"})

# Predict disk full in 4 hours
predict_linear(node_filesystem_avail_bytes[1h], 4 * 3600) < 0
```

---

## Useful commands

```bash
# View all container logs
docker compose logs -f

# View specific service logs
docker compose logs -f prometheus

# Restart a single service
docker compose restart grafana

# Hot-reload Prometheus config (no restart)
curl -X POST http://localhost:9090/-/reload

# Hot-reload Alertmanager config
curl -X POST http://localhost:9093/-/reload

# Check Prometheus config is valid before reloading
docker run --rm -v $(pwd)/prometheus:/etc/prometheus \
  prom/prometheus promtool check config /etc/prometheus/prometheus.yml

# Check alert rules are valid
docker run --rm -v $(pwd)/prometheus:/etc/prometheus \
  prom/prometheus promtool check rules /etc/prometheus/rules/alerts.yml

# Stop everything
docker compose down

# Stop and remove all data volumes (full reset)
docker compose down -v
```

---

## What you've learned by completing this

- How Prometheus scrapes, stores, and evaluates metrics
- The Prometheus data model: metrics, labels, time series
- Writing PromQL: rate(), avg by(), histogram_quantile()
- Configuring exporters for different systems
- Writing alert rules in YAML and routing via Alertmanager
- Building Grafana dashboards with variables and thresholds
- Silencing, grouping, and managing alerts in production
- Hot-reloading configs without downtime

This is the full observability stack used at most companies running Linux infrastructure.
