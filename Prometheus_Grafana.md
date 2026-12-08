# 📈 Prometheus, Grafana & Observability — Complete DevOps Notes

> GitHub-ready training notes: concepts, architecture, commands, YAML, PromQL, alerting, logs, dashboards and production practices.

![Prometheus](https://img.shields.io/badge/Prometheus-Monitoring-E6522C?logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-Dashboards-F46800?logo=grafana&logoColor=white)
![DevOps](https://img.shields.io/badge/Focus-DevOps-0A66C2)

## 📚 Table of Contents

- [1. Monitoring Architecture](#1-monitoring-architecture)
- [2. Prometheus](#2-prometheus)
- [3. Grafana](#3-grafana)
- [4. Node Exporter](#4-node-exporter)
- [5. Install and Configure the Monitoring Stack](#5-install-and-configure-the-monitoring-stack)
- [6. PromQL](#6-promql)
- [7. Grafana Data Source and Dashboards](#7-grafana-data-source-and-dashboards)
- [8. Load Testing](#8-load-testing)
- [9. Service Discovery](#9-service-discovery)
- [10. Alertmanager and Alert Rules](#10-alertmanager-and-alert-rules)
- [11. Slack Notifications](#11-slack-notifications)
- [12. Server-Down Alert](#12-server-down-alert)
- [13. Silences](#13-silences)
- [14. Pushgateway](#14-pushgateway)
- [15. Grafana RBAC](#15-grafana-rbac)
- [16. Loki and Log Collection](#16-loki-and-log-collection)
- [17. Prometheus Storage](#17-prometheus-storage)
- [18. Thanos](#18-thanos)
- [19. Build Grafana Dashboards with JSON/API](#19-build-grafana-dashboards-with-jsonapi)
- [20. Monitoring vs Observability vs Telemetry](#20-monitoring-vs-observability-vs-telemetry)
- [21. Production Best Practices](#21-production-best-practices)

---

## 1. Monitoring Architecture

A typical Prometheus monitoring stack contains:

| Component | Responsibility |
|---|---|
| Node Exporter | Exposes Linux host metrics |
| Prometheus | Scrapes, stores and queries metrics |
| Grafana | Creates dashboards and visualizes data |
| Alertmanager | Groups, routes, deduplicates and sends alerts |
| Loki | Stores and queries logs |
| Promtail / Grafana Alloy | Collects and ships logs to Loki |

```text
Linux Worker / Web Server
        |
        | Node Exporter :9100
        v
Prometheus :9090 ------> Alertmanager :9093 ------> Slack / Email
        |
        | PromQL
        v
Grafana :3000
        |
        +---- Prometheus (metrics)
        |
        +---- Loki :3100 (logs)
```

**Important:** Prometheus normally pulls metrics by scraping exporter endpoints. Node Exporter does not normally push metrics to Prometheus.

## 2. Prometheus

**Definition:** Prometheus is a free, open-source monitoring and alerting toolkit widely used for cloud-native applications and infrastructure.

| Attribute | Description |
|---|---|
| Type | Free and open source |
| Purpose | Monitor servers, applications and services |
| Data | Metrics such as CPU, RAM, disk, network and request counts |
| Storage | Built-in TSDB (Time Series Database) |
| Query language | PromQL (Prometheus Query Language) |
| Alert integration | Alertmanager |
| Default UI port | `9090` |

### What is a metric?

A metric is a numerical measurement collected over time, such as CPU seconds, memory bytes, request totals or disk I/O.

### What is TSDB?

TSDB means Time Series Database. Prometheus stores time-stamped samples identified by metric names and labels.

## 3. Grafana

**Definition:** Grafana is an open-source analytics and visualization platform used to build dashboards from metrics, logs, traces and other data sources.

| Attribute | Description |
|---|---|
| Type | Free and open-source core |
| Purpose | Create monitoring dashboards |
| Default UI port | `3000` |
| Data sources | Prometheus, Loki and many others |
| Alerting | Grafana Alerting is available; Prometheus alerts can also use Alertmanager |

Initial lab credentials:

```text
Username: admin
Password: admin
```

Grafana commonly asks you to change the default password at first login. Never keep default credentials in production.

## 4. Node Exporter

**Definition:** Node Exporter exposes hardware and operating-system metrics from Linux/Unix hosts in a format Prometheus can scrape.

| Attribute | Description |
|---|---|
| Type | Prometheus exporter |
| Purpose | Expose host metrics |
| Default port | `9100` |
| Metrics | CPU, memory, filesystem, disk, network and system information |

Metrics endpoint:

```text
http://WORKER_PRIVATE_IP:9100/metrics
```

**Remember:** Node Exporter exposes metrics; Prometheus scrapes them. The default port is `9100` (not `9100a`).

## 5. Install and Configure the Monitoring Stack

### Lab design

- Worker/Web server: install Node Exporter.
- Monitoring server: install Prometheus and Grafana.
- Prometheus must reach worker nodes on TCP `9100`.
- Prometheus UI: `9090`; Grafana UI: `3000`.

The original class notes reference scripts in [RAHAMSHAIK007/all-setups](https://github.com/RAHAMSHAIK007/all-setups), including an `ubuntu-pegion` script. Inspect scripts and verify their contents before running them with elevated privileges.

### Step 1 — Install Node Exporter on the worker

Example manual binary installation (version shown for illustration; use a currently supported release):

```bash
VERSION="1.8.2"
ARCH="linux-amd64"

wget "https://github.com/prometheus/node_exporter/releases/download/v${VERSION}/node_exporter-${VERSION}.${ARCH}.tar.gz"
tar -xzf "node_exporter-${VERSION}.${ARCH}.tar.gz"

sudo useradd --system --no-create-home --shell /usr/sbin/nologin node_exporter
sudo install -o node_exporter -g node_exporter \
  "node_exporter-${VERSION}.${ARCH}/node_exporter" \
  /usr/local/bin/node_exporter
```

Create `/etc/systemd/system/node_exporter.service`:

```ini
[Unit]
Description=Prometheus Node Exporter
After=network-online.target
Wants=network-online.target

[Service]
User=node_exporter
Group=node_exporter
Type=simple
ExecStart=/usr/local/bin/node_exporter

[Install]
WantedBy=multi-user.target
```

Enable and start:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now node_exporter
sudo systemctl status node_exporter
```

### Step 2 — Install Prometheus and Grafana on the monitoring server

Use the official installation instructions for your Linux distribution and architecture. The source notes use a setup script; validate its version and commands before executing it.

Check services and ports:

```bash
sudo systemctl status prometheus
sudo systemctl status grafana-server
sudo ss -lntp | grep -E '9090|3000'
```

### Step 3 — Configure Prometheus scrape targets

Edit:

```bash
sudo vim /etc/prometheus/prometheus.yml
```

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: "node-exporter"
    static_configs:
      - targets:
          - "WORKER_1_PRIVATE_IP:9100"
          - "WORKER_2_PRIVATE_IP:9100"
          - "WORKER_3_PRIVATE_IP:9100"
```

Replace example addresses with worker private IPs or resolvable DNS names.

Validate and restart:

```bash
promtool check config /etc/prometheus/prometheus.yml
sudo systemctl restart prometheus
sudo systemctl status prometheus
```

Open `http://MONITORING_SERVER_IP:9090`, then check **Status → Targets**. Targets should show `UP`.

### Network and security group checklist

| Source | Destination port | Purpose |
|---|---:|---|
| Monitoring server | Worker TCP `9100` | Scrape Node Exporter |
| Administrator | Monitoring TCP `9090` | Prometheus UI |
| Administrator | Monitoring TCP `3000` | Grafana UI |
| Prometheus | Alertmanager TCP `9093` | Send alerts |
| Log collector / Grafana | Loki TCP `3100` | Send/query logs |

Restrict these ports to trusted networks. Do not expose exporter or administrative ports publicly.

## 6. PromQL

PromQL is the query language used to select, filter, aggregate and calculate values from Prometheus time series.

### Basic queries

| Requirement | Query | Meaning |
|---|---|---|
| Target status | `up` | `1` = scrape succeeded; `0` = scrape failed |
| Healthy target count | `sum(up)` | Number of currently healthy scrape targets |
| Request metric example | `promhttp_metric_handler_requests_total` | Cumulative metrics-handler requests, if exported |
| Active memory | `node_memory_Active_bytes` | Active memory reported by Linux |
| CPU counters | `node_cpu_seconds_total` | Cumulative CPU time by CPU and mode |
| Disk information | `node_disk_info` | Disk device information, if available |

### Range selector, rate and increase

A range selector such as `[1m]` returns samples over a one-minute range; it does not calculate a rate by itself.

```promql
promhttp_metric_handler_requests_total[1m]
```

Average per-second rate over one minute:

```promql
rate(promhttp_metric_handler_requests_total[1m])
```

Estimated increase over one minute:

```promql
increase(promhttp_metric_handler_requests_total[1m])
```

### CPU utilization percentage

```promql
100 * (1 - avg by (instance) (
  rate(node_cpu_seconds_total{mode="idle"}[5m])
))
```

### Memory utilization percentage

```promql
100 * (
  1 -
  node_memory_MemAvailable_bytes
  /
  node_memory_MemTotal_bytes
)
```

### Filesystem utilization percentage

```promql
100 * (
  1 -
  node_filesystem_avail_bytes{fstype!~"tmpfs|overlay"}
  /
  node_filesystem_size_bytes{fstype!~"tmpfs|overlay"}
)
```

### Network receive throughput

```promql
rate(node_network_receive_bytes_total[5m])
```

### Target counts

```promql
count(up)
sum(up)
```

Metric names depend on the exporter/application. Check its `/metrics` endpoint before using a metric.

## 7. Grafana Data Source and Dashboards

### Add Prometheus as a data source

1. Login to `http://GRAFANA_SERVER_IP:3000`.
2. Go to **Connections → Data sources** (menu wording can vary).
3. Select **Add data source → Prometheus**.
4. Enter the Prometheus URL:

```text
http://PROMETHEUS_PRIVATE_IP:9090
```

5. Click **Save & test**.

Use an address reachable from the Grafana server. `localhost:9090` is appropriate only if Prometheus is reachable in Grafana's own host/network namespace.

### Import a dashboard

1. Go to **Dashboards → New → Import**.
2. Enter dashboard ID `1860`.
3. Select **Load**.
4. Choose the Prometheus data source.
5. Click **Import**.

Dashboard IDs in the original notes:

```text
1860
10180
14731
11074
8919
```

Dashboard availability and compatibility may change. Check the dashboard's description and data-source requirements before importing.

## 8. Load Testing

The class lab uses `stress` to generate CPU load.

```bash
sudo apt update
sudo apt install -y stress

# Start 10 CPU workers
stress --cpu 10
```

Stop with `Ctrl+C`.

Observe CPU utilization:

```promql
100 * (1 - avg by (instance) (
  rate(node_cpu_seconds_total{mode="idle"}[5m])
))
```

**Caution:** Run stress tests only on approved lab/test instances. High CPU load can affect application availability and cloud costs.

## 9. Service Discovery

Service discovery lets Prometheus find scrape targets dynamically instead of requiring every target to be manually listed.

### 9.1 File-based service discovery

Prometheus configuration:

```yaml
scrape_configs:
  - job_name: "file-sd"
    file_sd_configs:
      - files:
          - "targets/*.json"
        refresh_interval: 30s
```

Example file `targets/web-servers.json`:

```json
[
  {
    "targets": [
      "web-01:9100",
      "web-02:9100",
      "web-03:9100"
    ],
    "labels": {
      "env": "production",
      "service": "frontend",
      "team": "platform"
    }
  }
]
```

The file path is resolved relative to Prometheus's working directory/configuration. Use an absolute path when appropriate.

Validate and reload:

```bash
promtool check config /etc/prometheus/prometheus.yml
sudo systemctl restart prometheus
```

### 9.2 AWS EC2-based service discovery

Prometheus can discover EC2 instances using the AWS EC2 API.

**Step 1 — IAM role:** Attach an EC2 instance role to the Prometheus server. Grant only the read permissions required for discovery, such as describing instances and relevant metadata. Do not put access keys in `prometheus.yml`.

**Step 2 — Install Node Exporter:** Install Node Exporter on target instances. For Auto Scaling Groups, automate installation using a launch template/user data or a prebuilt AMI.

**Step 3 — Configure EC2 discovery:**

```yaml
scrape_configs:
  - job_name: "ec2-discovery"
    ec2_sd_configs:
      - region: us-east-1
        port: 9100

    relabel_configs:
      - source_labels: [__meta_ec2_private_ip]
        target_label: instance

      - source_labels: [__meta_ec2_tag_Name]
        target_label: name
```

Use the correct AWS region. Add filters/relabeling to select only intended instances.

**Step 4 — Validate and restart:**

```bash
promtool check config /etc/prometheus/prometheus.yml
sudo systemctl restart prometheus
```

`systemctl daemon-reload` is required after changing systemd unit files, not merely after editing Prometheus YAML.

**Step 5 — Verify:** In Prometheus, check **Status → Service Discovery** and **Status → Targets**.

## 10. Alertmanager and Alert Rules

### What is Alertmanager?

Alertmanager receives alerts from Prometheus and handles grouping, deduplication, routing, silencing and notifications to systems such as Slack, email and PagerDuty.

```text
Metrics → Prometheus scrape → Alert rule evaluation
                               |
                               v
                          Alertmanager
                               |
                     +---------+---------+
                     |         |         |
                   Slack     Email    PagerDuty
```

### Step 1 — Install components

Install Prometheus, Alertmanager and Node Exporter on the appropriate lab servers. Ensure services are running and network paths are allowed.

Alertmanager default port:

```text
9093
```

### Step 2 — Create CPU alert rule

```bash
sudo mkdir -p /etc/prometheus/rules
sudo vim /etc/prometheus/rules/cpu_alert.yml
```

```yaml
groups:
  - name: cpu-alerts
    rules:
      - alert: HighCPUUsage
        expr: |
          100 - (
            avg by (instance) (
              rate(node_cpu_seconds_total{mode="idle"}[5m])
            ) * 100
          ) > 50
        for: 1m
        labels:
          severity: warning
        annotations:
          summary: "High CPU on {{ $labels.instance }}"
          description: "CPU usage has been above 50% for more than 1 minute on {{ $labels.instance }}."
```

The classroom example uses a one-minute rate range. A five-minute range is often less noisy; tune the window and threshold to the workload.

### Step 3 — Add rule_files to prometheus.yml

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

rule_files:
  - "rules/cpu_alert.yml"

scrape_configs:
  - job_name: "node-exporter"
    static_configs:
      - targets:
          - "WORKER_PRIVATE_IP:9100"
```

### Step 4 — Add Alertmanager configuration

Add this at the **top level** of `prometheus.yml`, not inside `scrape_configs`:

```yaml
alerting:
  alertmanagers:
    - static_configs:
        - targets:
            - "localhost:9093"
```

`localhost` means the same host/network namespace as Prometheus. If Alertmanager runs elsewhere, use its reachable hostname/IP.

### Complete example prometheus.yml

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

rule_files:
  - "rules/cpu_alert.yml"
  - "rules/vmdown.yml"

alerting:
  alertmanagers:
    - static_configs:
        - targets:
            - "localhost:9093"

scrape_configs:
  - job_name: "node-exporter"
    static_configs:
      - targets:
          - "WORKER_PRIVATE_IP:9100"
```

Validate and restart:

```bash
promtool check config /etc/prometheus/prometheus.yml
promtool check rules /etc/prometheus/rules/cpu_alert.yml

sudo systemctl restart prometheus
sudo systemctl restart alertmanager
```

## 11. Slack Notifications

### Create a Slack incoming webhook

1. Open [Slack API Apps](https://api.slack.com/apps).
2. Create an app from scratch.
3. Enable **Incoming Webhooks**.
4. Add a webhook to the required channel.
5. Copy the generated webhook URL and store it securely.

**Credential warning:** The original notes included a Slack webhook URL that appears to contain a credential. It is deliberately not reproduced here. If it was real, revoke/rotate it in Slack and create a new webhook. Never commit webhook URLs to GitHub.

### Configure Alertmanager

Edit:

```bash
sudo vim /etc/alertmanager/alertmanager.yml
```

```yaml
global:
  resolve_timeout: 5m

route:
  receiver: "slack-notifications"
  group_by:
    - alertname
    - instance
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h

receivers:
  - name: "slack-notifications"
    slack_configs:
      - api_url: "SLACK_WEBHOOK_URL_FROM_SECRET_STORE"
        channel: "#prod-incidents"
        send_resolved: true
        title: "{{ .CommonAnnotations.summary }}"
        text: |
          {{ .CommonAnnotations.description }}
```

For production, inject the webhook through a protected secret-management mechanism. Restrict access to the Alertmanager config file and use the supported secret-file mechanism for your installed version where possible.

Validate and restart:

```bash
amtool check-config /etc/alertmanager/alertmanager.yml
sudo systemctl restart alertmanager
sudo systemctl restart prometheus
```

## 12. Server-Down Alert

Create the rule:

```bash
sudo vim /etc/prometheus/rules/vmdown.yml
```

```yaml
groups:
  - name: server-down
    rules:
      - alert: ServerDown
        expr: up == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Server {{ $labels.instance }} is down"
          description: "Target {{ $labels.instance }} for job {{ $labels.job }} has been unavailable for more than 1 minute."
```

Ensure the rule file is referenced:

```yaml
rule_files:
  - "rules/cpu_alert.yml"
  - "rules/vmdown.yml"
```

Validate and restart:

```bash
promtool check rules /etc/prometheus/rules/vmdown.yml
promtool check config /etc/prometheus/prometheus.yml
sudo systemctl restart prometheus
```

**Important:** `up == 0` means Prometheus failed to scrape the target. It does not prove the whole server is powered off; exporter failure, firewall, network or service issues can also cause it.

## 13. Silences

A silence temporarily suppresses notifications for alerts matching selected label matchers.

### Use cases

- Planned patching
- Maintenance windows
- Approved deployments
- Investigation of a known issue

### Create a silence

1. Open the Alertmanager UI (commonly port `9093`).
2. Open **Silences**.
3. Create a silence and specify label matchers, such as `instance="worker-01:9100"`.
4. Add a comment/reason.
5. Set start and expiry times.
6. Submit and verify it is active.

A silence does not stop metric collection or remove an alert rule; it suppresses matching notifications for its duration.

## 14. Pushgateway

### What is Pushgateway?

Pushgateway allows short-lived or batch jobs to expose metrics to Prometheus when Prometheus cannot scrape the job directly while it is running.

Example: a backup script runs briefly, measures its duration and pushes the metric to Pushgateway. Prometheus then scrapes Pushgateway.

> Pushgateway is mainly intended for short-lived/batch jobs, not as a replacement for exporters monitoring continuously running services.

### Step 1 — Run Pushgateway

```bash
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable --now docker

docker run -d \
  --name pushgateway \
  --restart unless-stopped \
  -p 9091:9091 \
  prom/pushgateway
```

Pushgateway default port: `9091`.

### Step 2 — Configure Prometheus to scrape it

```yaml
scrape_configs:
  - job_name: "pushgateway"
    static_configs:
      - targets:
          - "PUSHGATEWAY_HOST:9091"
```

Use `localhost:9091` only when Pushgateway is reachable in the same host/network namespace.

```bash
promtool check config /etc/prometheus/prometheus.yml
sudo systemctl restart prometheus
```

### Step 3 — Create a backup script

```bash
sudo vim /usr/local/bin/backup-metric.sh
```

```bash
#!/usr/bin/env bash
set -euo pipefail

START=$(date +%s)

# Replace with the actual backup command.
sleep 10

END=$(date +%s)
DURATION=$((END - START))

printf 'backup_duration_seconds %s\n' "$DURATION" \
  | curl --fail --silent --show-error \
      --data-binary @- \
      http://PUSHGATEWAY_HOST:9091/metrics/job/backup_job
```

Make executable and run:

```bash
sudo chmod +x /usr/local/bin/backup-metric.sh
/usr/local/bin/backup-metric.sh
```

Check:

```text
http://PUSHGATEWAY_HOST:9091/metrics
```

Example output:

```text
backup_duration_seconds 10
```

Production considerations: publish success/failure metrics, handle failed backups, clean up stale groups and avoid high-cardinality grouping labels such as unique timestamps.

## 15. Grafana RBAC

RBAC means **Role-Based Access Control**. It controls what users and teams can view or modify.

### Lab workflow

1. Open Grafana user management and create users.
2. Open **Teams** and create a team.
3. Open or create a dashboard folder.
4. Open folder permissions.
5. Add the team.
6. Assign the required permission.

Common permission concepts:

| Role | Typical capability |
|---|---|
| Viewer | View dashboards |
| Editor | Create and edit dashboards |
| Admin | Manage broader resources and settings |

Exact permissions depend on Grafana version, organization and edition. Follow least privilege.

## 16. Loki and Log Collection

### What is Loki?

Loki is a log aggregation system from Grafana Labs. It indexes labels/metadata associated with log streams rather than indexing every word in the log content. Log content is stored in chunks.

### What is Promtail?

Promtail was the agent used in the original lab to tail log files and send them to Loki.

**Lifecycle note:** Promtail reached end of life in March 2026. For new deployments, use Grafana Alloy or another supported log collector. Promtail is included here to explain the original classroom architecture.

| Component | Responsibility |
|---|---|
| Promtail (legacy) | Tails log files and sends them to Loki |
| Loki | Stores and queries logs |
| Grafana | Visualizes logs and metrics |

```text
Application/System Logs
        |
        v
Promtail (legacy) / Grafana Alloy
        |
        v
Loki :3100
        |
        v
Grafana Explore
```

### Original lab version

The notes use Loki and Promtail `2.8.0`. These are historical lab versions, not a recommended current production deployment.

The original config download examples:

```bash
# Historical lab only — old version, not recommended for new deployments
wget https://raw.githubusercontent.com/grafana/loki/v2.8.0/cmd/loki/loki-local-config.yaml \
  -O loki-config.yaml

wget https://raw.githubusercontent.com/grafana/loki/v2.8.0/clients/cmd/promtail/promtail-docker-config.yaml \
  -O promtail-config.yaml
```

The original Docker commands did not mount the downloaded Loki config at the expected container path. A volume mount and config path must match. For a current installation, follow official Loki and Grafana Alloy documentation instead of copying legacy commands into production.

### Add Loki as a Grafana data source

1. Open Grafana.
2. Go to **Connections → Data sources**.
3. Select **Add data source → Loki**.
4. Set the URL:

```text
http://LOKI_PRIVATE_IP:3100
```

5. Select **Save & test**.
6. Open **Explore**, select Loki and query available streams.

### Example LogQL queries

```logql
{job="varlogs"}
```

Filter for errors:

```logql
{job="varlogs"} |= "error"
```

Case-insensitive error search:

```logql
{job="varlogs"} |~ "(?i)error"
```

Labels depend on your Loki/Alloy configuration.

## 17. Prometheus Storage

Prometheus uses a local time-series database (TSDB).

| Term | Meaning |
|---|---|
| Head block | Recent data held in memory and associated on-disk structures where new samples are ingested |
| WAL | Write-Ahead Log records incoming changes to support recovery |
| Persisted blocks | Immutable TSDB blocks containing older samples |
| Chunks | Compressed storage of time-series samples |
| Index | Maps metric names and labels to series/chunks |

The source notes mention `512 MB` storage and a default of `30 GB`. These are not universal Prometheus defaults. Disk usage depends on scrape interval, series count, label cardinality, retention and workload.

Example retention flags:

```bash
--storage.tsdb.path=/var/lib/prometheus/
--storage.tsdb.retention.time=15d
--storage.tsdb.retention.size=30GB
```

Set retention based on capacity and operational requirements. Keep free disk space for WAL, compaction and temporary files.

## 18. Thanos

### What is Thanos?

Thanos extends Prometheus with capabilities such as long-term metric storage in object storage, global querying across Prometheus instances and high-availability patterns.

Object storage systems mentioned in the notes include:

- Amazon S3
- Google Cloud Storage
- Azure Storage
- OpenStack Swift
- Tencent COS

### Why use Thanos?

- Long-term retention in object storage.
- Query metrics across multiple Prometheus servers.
- Support highly available monitoring architectures.
- Keep Prometheus local for scraping while storing older metrics in object storage.

“Unlimited time” is conceptual, not literally unlimited. Object storage has cost, retention and capacity considerations. Thanos requires additional components and configuration.

## 19. Build Grafana Dashboards with JSON/API

The source notes demonstrate two approaches:

1. Export an existing dashboard JSON, modify it and import it.
2. Create/update dashboards using the Grafana HTTP API.

### Method 1 — Modify an existing dashboard

1. Open Grafana.
2. Select a dashboard (the original notes use ID `10242` as an example).
3. Export/download its JSON.
4. Modify title, panels, queries and data-source references.
5. Import the updated JSON.

### Method 2 — Create dashboards through the API

Create a Grafana service account/token with only the permissions needed to create/update dashboards. Store the token securely.

Save this as `all-dashboards.json`:

```json
[
  {
    "dashboard": {
      "id": null,
      "title": "RAHAM CPU Dashboard",
      "schemaVersion": 38,
      "panels": [
        {
          "id": 1,
          "type": "timeseries",
          "title": "Target Status",
          "datasource": {
            "type": "prometheus",
            "uid": "PROM_UID"
          },
          "gridPos": {
            "h": 8,
            "w": 12,
            "x": 0,
            "y": 0
          },
          "targets": [
            {
              "expr": "up",
              "refId": "A"
            }
          ]
        }
      ]
    },
    "overwrite": true
  },
  {
    "dashboard": {
      "id": null,
      "title": "RAHAM Memory Dashboard",
      "schemaVersion": 38,
      "panels": [
        {
          "id": 2,
          "type": "timeseries",
          "title": "Available Memory",
          "datasource": {
            "type": "prometheus",
            "uid": "PROM_UID"
          },
          "gridPos": {
            "h": 8,
            "w": 12,
            "x": 0,
            "y": 0
          },
          "targets": [
            {
              "expr": "node_memory_MemAvailable_bytes",
              "refId": "A"
            }
          ]
        }
      ]
    },
    "overwrite": true
  }
]
```

Replace `PROM_UID` with the actual Prometheus data source UID in Grafana.

Create `import-dashboards.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

GRAFANA_URL="http://GRAFANA_SERVER:3000"
API_KEY="${GRAFANA_API_TOKEN:?Set GRAFANA_API_TOKEN first}"

jq -c '.[]' all-dashboards.json | while IFS= read -r dashboard; do
  curl --fail --silent --show-error \
    -X POST "${GRAFANA_URL}/api/dashboards/db" \
    -H "Authorization: Bearer ${API_KEY}" \
    -H "Content-Type: application/json" \
    -d "${dashboard}"
done
```

Execute:

```bash
chmod +x import-dashboards.sh
export GRAFANA_API_TOKEN="YOUR_SERVICE_ACCOUNT_TOKEN"
./import-dashboards.sh
```

Do not hardcode real API tokens in scripts committed to GitHub. Use a secret manager or protected CI/CD secret. Grafana API behavior and permissions depend on version.

## 20. Monitoring vs Observability vs Telemetry

### One-line definitions

| Term | Simple meaning |
|---|---|
| Telemetry | Data emitted by a system |
| Monitoring | Watching known signals to detect whether a system is healthy |
| Observability | Understanding why a system behaves a certain way by analyzing its outputs |

### Simple example: Food delivery application

Imagine a food delivery application.

**Telemetry — Collecting evidence**

The application emits:
- Metrics: CPU, memory, request count and latency.
- Logs: “Payment failed”, “Order created” and error messages.
- Traces: The path of one order request through API Gateway, order service and payment service.

**Monitoring — Detecting the problem**

A dashboard and alert show:
- Payment API error rate is above 5%.
- API latency is above 2 seconds.
- CPU usage is above the configured threshold.

Monitoring tells the team: **Something is wrong.**

**Observability — Finding the reason**

The engineer follows a trace for a failed order, checks correlated logs and examines metrics. They discover the payment service is timing out because its database connection pool is exhausted.

Observability helps explain: **Why is it wrong?**

### Relationship diagram

```text
                 OBSERVABILITY
                (Understand WHY)
                       |
         +-------------+-------------+
         |             |             |
       METRICS        LOGS         TRACES
         |             |             |
         +-------------+-------------+
                       |
                   TELEMETRY
                 (Data generated)
                       |
                   MONITORING
                (Detect known issues)
```

**Easy memory trick:**

- Telemetry = Data
- Monitoring = Detection
- Observability = Investigation

Telemetry is an input to monitoring and observability. Monitoring and observability are related, but they are not interchangeable.

## 21. Production Best Practices

- Prometheus scrapes Node Exporter; Node Exporter does not normally push metrics to Prometheus.
- Default ports: Node Exporter `9100`, Prometheus `9090`, Grafana `3000`, Alertmanager `9093`, Pushgateway `9091`, Loki commonly `3100`.
- `up == 0` means a scrape failed; it does not prove the whole server is powered off.
- A range selector such as `[1m]` returns a range vector. Use `rate()` or `increase()` to calculate rates/increases.
- Keep `rule_files`, `alerting` and `scrape_configs` at the top level of `prometheus.yml`.
- Run `promtool check config` and `promtool check rules` before restarting Prometheus.
- `systemctl daemon-reload` is needed after systemd unit changes, not ordinary Prometheus YAML edits.
- Restrict access to monitoring/exporter ports using private networking and firewall/security-group rules.
- Never commit Slack webhooks, Grafana API tokens, passwords or cloud credentials. Rotate secrets that have been exposed.
- Change Grafana's default password.
- Avoid high-cardinality Prometheus labels such as unique request IDs or user IDs.
- Use Pushgateway mainly for short-lived/batch jobs.
- Promtail reached end of life in March 2026; use Grafana Alloy or another supported collector for new deployments.
- Prometheus retention is configurable; `30 GB` is not a universal default.
- Thanos extends Prometheus but does not make storage literally unlimited or free.
- Validate dashboard JSON and API permissions against your Grafana version.

## 🔗 Official References

- [Prometheus documentation](https://prometheus.io/docs/)
- [PromQL basics](https://prometheus.io/docs/prometheus/latest/querying/basics/)
- [Prometheus configuration](https://prometheus.io/docs/prometheus/latest/configuration/configuration/)
- [Prometheus alerting rules](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/)
- [Alertmanager configuration](https://prometheus.io/docs/alerting/latest/configuration/)
- [Grafana documentation](https://grafana.com/docs/grafana/latest/)
- [Node Exporter](https://github.com/prometheus/node_exporter)
- [Loki documentation](https://grafana.com/docs/loki/latest/)
- [Grafana Alloy](https://grafana.com/docs/alloy/latest/)
- [Thanos documentation](https://thanos.io/)
- [Grafana Dashboard API](https://grafana.com/docs/grafana/latest/developer-resources/api-reference/http-api/dashboard/)

## 🤝 Contributing

Found an error or want to add a lab? Open an issue or submit a pull request with the concept, tested commands/configuration, OS and tool versions, expected output and troubleshooting notes.

## ⚠️ Lab Safety

- Use private IP addresses for internal scraping wherever possible.
- Review scripts before executing them with `sudo`.
- Rotate any credential that has been exposed.
- Run stress tests only in approved lab environments.
- Back up Prometheus, Grafana and Loki configuration before major changes.
- Review firewall rules and cloud costs before exposing or scaling services.

## 📄 License

Add a repository license before redistributing these notes publicly.
