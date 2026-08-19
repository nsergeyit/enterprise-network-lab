# Monitoring

The Enterprise Home Lab uses Uptime Kuma, Prometheus, Node Exporter, and Grafana to provide service availability monitoring and system performance monitoring.

## Uptime Kuma

Uptime Kuma provides availability monitoring for infrastructure devices and web services.

### Deployment

- Host: `rpi01`
- Docker container: `uptime-kuma`
- Web interface: `http://10.0.20.10:3001`
- Managed with Docker Compose
- Compose project: `management`
- Persistent Docker volume configured

### Configured Monitors

| Monitor | Type | Target | Interval |
| :--- | :--- | :--- | :--- |
| fw01 | Ping | 10.0.20.1 | 60 seconds |
| rpi01 | Ping | 10.0.20.10 | 60 seconds |
| Portainer - rpi01 | HTTP(S) | https://10.0.20.10:9443 | 60 seconds |
| Uptime Kuma - rpi01 | HTTP(S) | http://10.0.20.10:3001 | 60 seconds |

Portainer monitoring is configured to accept its current self-signed TLS certificate.

All configured monitors were verified as operational.

### Gmail Notification Configuration

Uptime Kuma notification settings are accessed from:

**Settings → Notifications → Setup Notification**

A new **Email (SMTP)** notification was created with the friendly name `Gmail Alerts`.

| Setting | Value |
| :--- | :--- |
| Notification Type | Email (SMTP) |
| Friendly Name | `Gmail Alerts` |
| SMTP Hostname | `smtp.gmail.com` |
| SMTP Port | `587` |
| Security | STARTTLS |
| Ignore TLS Error | Disabled |
| Username | Monitoring Gmail account |
| Password | Google App Password — not documented |
| From Email | Monitoring Gmail account |
| To Email | Monitoring Gmail account |
| CC | Not configured |
| BCC | Not configured |
| DKIM | Not configured |
| Custom Subject | Not configured |

#### Assigning Notifications to Monitors

Notification settings for each monitor are configured from:

**Dashboard → Select Monitor → Edit → Notifications**

`Gmail Alerts` was enabled for:

- `fw01`
- `rpi01`
- `Portainer - rpi01`
- `Uptime Kuma - rpi01`

After making the change, the monitor configuration was saved.

## Prometheus
* **Purpose:** Metrics collection and time-series storage for infrastructure monitoring.
* **Management URL:** `http://10.0.20.10:9090`
* **Container:** `prometheus`
* **Docker Compose Project:** `monitoring`
* **Persistent Volume:** `monitoring_prometheus_data`
* **Status:** Running
* **Scrape Interval:** 15 seconds
* **Data Retention:** 7 days
* **Storage Limit:** 1 GB

Prometheus collects its own metrics and Linux host metrics from Node Exporter.

The `prometheus` and `rpi01` targets were verified as **UP**.

## Node Exporter
* **Purpose:** Exposes Linux host metrics from `rpi01` to Prometheus.
* **Metrics Port:** `9100`
* **Container:** `node-exporter`
* **Docker Compose Project:** `monitoring`
* **Status:** Running

Node Exporter provides host metrics including CPU, memory, swap, filesystem, network activity, and system uptime.

The container is configured to expose the `rpi01` host filesystem read-only for host-level monitoring.

## Grafana
* **Purpose:** Visualization and dashboard platform for Prometheus metrics.
* **Management URL:** `http://10.0.20.10:3000`
* **Container:** `grafana`
* **Docker Compose Project:** `monitoring`
* **Persistent Volume:** `monitoring_grafana_data`
* **Status:** Running
* **Data Source:** Prometheus (`http://prometheus:9090`)
* **Dashboard:** Node Exporter Full (Dashboard ID `1860`)

Grafana was connected to Prometheus and the data source was successfully tested.

The Node Exporter Full dashboard was imported and verified to display live `rpi01` CPU, memory, swap, filesystem, network, and uptime metrics.

## Resource Verification

After deployment of the monitoring stack, `rpi01` resource usage was verified.

- **Available System RAM:** 905 MiB
- **Swap:** 904 MiB
- **Prometheus Retention:** 7 days
- **Prometheus Storage Limit:** 1 GB
- **System Load:** Low during verification
- **CPU Temperature:** 56.9°C

The monitoring stack was confirmed operational without sustained CPU or swap activity.
