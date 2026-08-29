# EC2 Monitoring with Prometheus, Grafana, Alertmanager, and Node Exporter

A complete monitoring and alerting solution for Linux-based AWS EC2 instances using **Prometheus**, **Grafana**, **Alertmanager**, and **Node Exporter**.

This project collects server metrics such as CPU, memory, disk, filesystem, load average, and network health. Grafana displays the collected metrics through dashboards, while Alertmanager sends notifications when Prometheus detects an unhealthy condition.

## Architecture

```text
                         +-----------------------+
                         |     Grafana :3000     |
                         | Dashboards and graphs |
                         +-----------+-----------+
                                     |
                                     v
+----------------------+     +-----------------------+
| Linux EC2 Instance   |     |   Prometheus :9090    |
|                      | --> | Metrics collection    |
| Node Exporter :9100  |     | and alert evaluation |
+----------------------+     +-----------+-----------+
                                         |
                                         v
                             +-----------------------+
                             | Alertmanager :9093    |
                             | Alert routing         |
                             +-----------+-----------+
                                         |
                                         v
                             +-----------------------+
                             | Email / Notification  |
                             +-----------------------+
```

## Features

- Linux EC2 health monitoring
- CPU utilization monitoring
- Memory utilization monitoring
- Disk space monitoring
- Filesystem prediction alerts
- System load monitoring
- Network error monitoring
- Instance-down detection
- Grafana dashboards
- Prometheus alert rules
- Alertmanager email notifications
- Docker Compose deployment
- Persistent monitoring data
- Automatic container restart

## Technology Stack

- AWS EC2
- Linux / Ubuntu
- Docker
- Docker Compose
- Prometheus
- Grafana
- Alertmanager
- Node Exporter
- PromQL

## Repository Structure

```text
.
├── docker-compose.yml
├── prometheus
│   ├── prometheus.yml
│   └── rules
│       └── node-alerts.yml
├── alertmanager
│   ├── alertmanager.example.yml
│   └── alertmanager.yml          # Local secret file, do not commit
├── grafana
│   └── provisioning
│       └── datasources
│           └── prometheus.yml
├── .env.example
├── .gitignore
└── README.md
```

## Component Ports

| Component | Port | Purpose |
|---|---:|---|
| Grafana | 3000 | Dashboards and visualization |
| Prometheus | 9090 | Metrics, targets, queries, and rules |
| Alertmanager | 9093 | Alert grouping and notification routing |
| Node Exporter | 9100 | Linux host metrics |

> Do not expose Prometheus, Alertmanager, or Node Exporter to the entire internet. Restrict access with AWS Security Groups, private IP addresses, a VPN, or a reverse proxy.

## Prerequisites

- One Linux EC2 instance for the monitoring stack
- One or more Linux EC2 instances to monitor
- Docker and Docker Compose installed on the monitoring server
- Node Exporter installed on every monitored server
- Security Group access between Prometheus and Node Exporter
- SMTP account or another notification receiver for Alertmanager

## AWS Security Group Rules

### Monitoring server

Allow only trusted sources:

- TCP `22` from your public IP or bastion host
- TCP `3000` from your public IP, VPN, or internal load balancer
- TCP `9090` from administrators or the monitoring Security Group
- TCP `9093` from administrators or the monitoring Security Group

### Monitored server

- TCP `9100` from the monitoring server Security Group only

Avoid using `0.0.0.0/0` for ports `9090`, `9093`, and `9100`.

## 1. Install Docker

The following example is for Ubuntu:

```bash
sudo apt update
sudo apt install -y docker.io docker-compose-v2
sudo systemctl enable --now docker
sudo usermod -aG docker "$USER"
newgrp docker
```

Verify the installation:

```bash
docker --version
docker compose version
docker ps
```

## 2. Clone the Repository

```bash
git clone https://github.com/YOUR_GITHUB_USERNAME/YOUR_REPOSITORY_NAME.git
cd YOUR_REPOSITORY_NAME
```

Replace the placeholder values with your GitHub username and repository name.

## 3. Install Node Exporter

Install Node Exporter on each EC2 instance that will be monitored:

```bash
sudo apt update
sudo apt install -y prometheus-node-exporter
sudo systemctl enable --now prometheus-node-exporter
```

Check the service:

```bash
sudo systemctl status prometheus-node-exporter
sudo ss -tulnp | grep 9100
```

Test the metrics endpoint locally:

```bash
curl http://localhost:9100/metrics | head
```

Test it from the monitoring server:

```bash
curl http://MONITORED_EC2_PRIVATE_IP:9100/metrics | head
```

## 4. Configure Prometheus

Update the target in `prometheus/prometheus.yml` with the private IP address of the monitored EC2 instance:

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

rule_files:
  - "/etc/prometheus/rules/*.yml"

alerting:
  alertmanagers:
    - static_configs:
        - targets:
            - "alertmanager:9093"

scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets:
          - "prometheus:9090"

  - job_name: "node-exporter"
    static_configs:
      - targets:
          - "MONITORED_EC2_PRIVATE_IP:9100"
        labels:
          instance_name: "application-server-01"
          environment: "production"
          team: "infrastructure"
```

The `job_name` used here must match the job label used in the alert rules.

## 5. Configure Alert Rules

Alert rules are stored in:

```text
prometheus/rules/node-alerts.yml
```

Example instance-down rule:

```yaml
groups:
  - name: linux-node-health
    rules:
      - alert: InstanceDown
        expr: up{job="node-exporter"} == 0
        for: 2m
        labels:
          severity: critical
          team: infrastructure
        annotations:
          summary: "EC2 instance is unreachable"
          description: "Node Exporter on {{ $labels.instance }} has been unreachable for more than two minutes."
```

Recommended alerts include:

- Instance down
- CPU above 85 percent
- Memory above 85 percent
- Root filesystem above 85 percent
- Disk predicted to fill within 24 hours
- High normalized load average
- Network receive errors
- Network transmit errors
- Recent host reboot

Tune thresholds and `for` durations according to the normal workload of your environment.

## 6. Configure Alertmanager

Copy the example configuration before starting the stack:

```bash
cp alertmanager/alertmanager.example.yml alertmanager/alertmanager.yml
chmod 600 alertmanager/alertmanager.yml
```

Update `alertmanager/alertmanager.yml` with valid SMTP details:

```yaml
global:
  resolve_timeout: 5m
  smtp_smarthost: "smtp.example.com:587"
  smtp_from: "monitoring@example.com"
  smtp_auth_username: "monitoring@example.com"
  smtp_auth_password: "REPLACE_WITH_SMTP_SECRET"
  smtp_require_tls: true

route:
  receiver: "infrastructure-email"
  group_by:
    - alertname
    - instance
    - environment
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h

receivers:
  - name: "infrastructure-email"
    email_configs:
      - to: "infrastructure-team@example.com"
        send_resolved: true
```

> Never commit SMTP passwords, app passwords, webhook URLs, API keys, private keys, or other credentials to GitHub. If a real credential was previously exposed, rotate or revoke it before publishing the repository.

For a production deployment, use AWS Secrets Manager, AWS Systems Manager Parameter Store, Docker secrets, or another approved secret-management solution.

## 7. Configure Grafana Data Source

The Prometheus data source is provisioned through:

```text
grafana/provisioning/datasources/prometheus.yml
```

Example:

```yaml
apiVersion: 1

datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
    editable: false
    jsonData:
      httpMethod: POST
      timeInterval: 15s
```

## 8. Start the Monitoring Stack

Validate the Compose file:

```bash
docker compose config
```

Start the containers:

```bash
docker compose up -d
```

Check container status:

```bash
docker compose ps
```

Check logs:

```bash
docker compose logs --tail 100 prometheus
docker compose logs --tail 100 alertmanager
docker compose logs --tail 100 grafana
```

## 9. Access the Services

Replace `MONITORING_EC2_IP` with the monitoring server address:

```text
Grafana:      http://MONITORING_EC2_IP:3000
Prometheus:   http://MONITORING_EC2_IP:9090
Alertmanager: http://MONITORING_EC2_IP:9093
```

Useful Prometheus pages:

```text
http://MONITORING_EC2_IP:9090/targets
http://MONITORING_EC2_IP:9090/alerts
```

The Node Exporter target should display `UP` on the Prometheus Targets page.

## 10. Import a Grafana Dashboard

1. Open Grafana.
2. Sign in with the configured administrator account.
3. Open **Dashboards**.
4. Select **New** and then **Import**.
5. Import a suitable Node Exporter dashboard.
6. Select the provisioned Prometheus data source.
7. Save the dashboard.

The dashboard should show CPU, memory, disk, network, filesystem, load, and uptime metrics.

## 11. Validate the Configuration

Validate Prometheus configuration:

```bash
docker exec prometheus \
  promtool check config /etc/prometheus/prometheus.yml
```

Validate Prometheus rules:

```bash
docker exec prometheus \
  promtool check rules /etc/prometheus/rules/node-alerts.yml
```

Validate Alertmanager configuration:

```bash
docker exec alertmanager \
  amtool check-config /etc/alertmanager/alertmanager.yml
```

Check service health:

```bash
curl http://localhost:9090/-/healthy
curl http://localhost:9093/-/ready
curl http://localhost:3000/api/health
```

## 12. Test an Alert

Stop Node Exporter on a monitored server:

```bash
sudo systemctl stop prometheus-node-exporter
```

Confirm the sequence:

1. The target becomes `DOWN` in Prometheus.
2. The `InstanceDown` alert becomes `Pending`.
3. After the configured `for` duration, the alert becomes `Firing`.
4. Alertmanager displays the alert group.
5. The configured receiver gets a notification.

Restore Node Exporter:

```bash
sudo systemctl start prometheus-node-exporter
```

After Prometheus detects recovery, Alertmanager should send a resolved notification when `send_resolved` is enabled.

## 13. Useful PromQL Queries

### Node availability

```promql
up{job="node-exporter"}
```

### CPU usage percentage

```promql
100 - (
  avg by(instance) (
    rate(node_cpu_seconds_total{job="node-exporter", mode="idle"}[5m])
  ) * 100
)
```

### Memory usage percentage

```promql
(
  1 -
  node_memory_MemAvailable_bytes{job="node-exporter"}
  /
  node_memory_MemTotal_bytes{job="node-exporter"}
) * 100
```

### Root filesystem usage percentage

```promql
(
  1 -
  node_filesystem_avail_bytes{job="node-exporter", mountpoint="/", fstype!~"tmpfs|overlay"}
  /
  node_filesystem_size_bytes{job="node-exporter", mountpoint="/", fstype!~"tmpfs|overlay"}
) * 100
```

### System uptime

```promql
time() - node_boot_time_seconds{job="node-exporter"}
```

## 14. Troubleshooting

### Node Exporter target is down

Check the service on the monitored server:

```bash
sudo systemctl status prometheus-node-exporter
sudo ss -tulnp | grep 9100
```

Test connectivity from the monitoring server:

```bash
nc -zv MONITORED_EC2_PRIVATE_IP 9100
curl http://MONITORED_EC2_PRIVATE_IP:9100/metrics | head
```

Check the EC2 Security Group and confirm that TCP port `9100` is allowed from the monitoring server Security Group.

### No alerts appear in Alertmanager

Alertmanager displays only active alerts received from Prometheus. It does not display every configured rule.

Check Prometheus alerts:

```text
http://MONITORING_EC2_IP:9090/alerts
```

Check Prometheus logs:

```bash
docker compose logs --tail 100 prometheus
```

Check Alertmanager connectivity from Prometheus:

```bash
docker exec prometheus \
  wget -qO- http://alertmanager:9093/-/ready
```

### Grafana shows no data

1. Confirm that the Prometheus target is `UP`.
2. Confirm that the Grafana data source URL is `http://prometheus:9090`.
3. Run `up` in Prometheus and Grafana Explore.
4. Check the Grafana logs.

```bash
docker compose logs --tail 100 grafana
```

### Reload Prometheus

If lifecycle reload is enabled:

```bash
curl -X POST http://localhost:9090/-/reload
```

Otherwise restart Prometheus:

```bash
docker compose restart prometheus
```

## 15. Production Recommendations

For an enterprise environment:

- Pin container images to tested versions instead of using `latest`.
- Place monitoring components in private subnets.
- Restrict ports with Security Group references.
- Put Grafana behind an HTTPS-enabled reverse proxy or Application Load Balancer.
- Integrate Grafana with enterprise SSO.
- Store secrets outside the Git repository.
- Use a dedicated EBS volume for Prometheus data.
- Back up dashboards, configuration, and monitoring data.
- Use two Prometheus servers for high availability.
- Use an Alertmanager cluster across Availability Zones.
- Use Thanos, Grafana Mimir, or another remote system for long-term metrics storage.
- Add environment, application, region, team, and severity labels.
- Include runbook links in critical alerts.
- Manage infrastructure through Terraform and configuration through Ansible or CI/CD.
- Test alert delivery regularly.

## Screenshots

Add project screenshots to a `screenshots` directory and update these links:

```markdown
![Grafana dashboard](screenshots/grafana-dashboard.png)
![Prometheus targets](screenshots/prometheus-targets.png)
![Prometheus alerts](screenshots/prometheus-alerts.png)
![Alertmanager alert](screenshots/alertmanager-alert.png)
```

Before uploading screenshots, hide or blur:

- Public IP addresses
- Email addresses
- Usernames
- Tokens and passwords
- Internal hostnames
- Company information

## Future Improvements

- EC2 service discovery using IAM roles and instance tags
- Slack or Microsoft Teams notifications
- Blackbox Exporter for HTTP and TCP endpoint monitoring
- cAdvisor for container-level metrics
- Loki for centralized log aggregation
- HTTPS and authentication for monitoring endpoints
- Automated deployment using Terraform and Ansible
- High-availability Prometheus and Alertmanager
- Long-term storage through Thanos or Grafana Mimir

## Learning Outcomes

This project demonstrates:

- Linux service management
- Docker and Docker Compose
- Prometheus target configuration
- PromQL alert creation
- Grafana data-source provisioning
- Alertmanager routing
- AWS Security Group configuration
- EC2 health monitoring
- Monitoring troubleshooting
- Production monitoring design concepts

## Author

**Mohit Dutt**

- Role: Analyst
- Project: AWS EC2 Monitoring and Alerting
- Created: 29 August 2026

## License

This project is intended for learning and demonstration purposes. Add an appropriate open-source license before distributing or reusing the project publicly.

