# project10-AUTOMATED-MONITORING-ALERT-STACK
# Automated Monitoring & Alert Stack

This project focuses on monitoring the CPU, RAM, disk, and network usage of target nodes using Prometheus and Grafana. If the usage exceeds predefined thresholds, alerts are sent via Slack notifications to a designated channel.

## Overview

The entire stack, including Prometheus, Grafana, Alertmanager, Node Exporter, and cAdvisor, is deployed using lightweight Docker containers. Pre-built images are utilized for these components, and Docker Compose is used to manage the deployment.

### Project Flow

1. **Developer / You**
   - Write Dockerfiles, Compose files, and configuration files.

2. **Control Machine**
   - **Tools**: Ansible, Docker, Monitoring Stack
   - **Tasks**:
     - Run Ansible playbooks to install Docker on all target VMs.
     - Copy Dockerfiles, `docker-compose.yml`, and configuration files to target VMs.
     - Optionally run Prometheus, Grafana, and Alertmanager locally.

   - **Prometheus Configs**:
     - `prometheus.yml` (scrape configs)
     - `alert-rules.yml` (alert rules)

   - **Grafana Configs**:
     - `provisioning/datasources/datasource.yml`
     - `provisioning/dashboards/*.json`

   - **Alertmanager Config**:
     - `alertmanager.yml` (Slack webhook config)

3. **Target Nodes (VMs)**
   - **Setup**: Installed via Ansible
   - **Components**: Docker, Node Exporter, cAdvisor
   - **Function**: Export metrics to Prometheus

4. **Prometheus**
   - Scrapes Node Exporter (system metrics)
   - Scrapes cAdvisor (container metrics)
   - Stores metrics in local TSDB

5. **Alertmanager**
   - Receives alerts from Prometheus
   - Sends notifications to Slack

6. **Grafana**
   - Reads metrics from Prometheus
   - Displays dashboards (CPU, RAM, Disk, Container usage)
   - Visualizes alerts

## Infrastructure Requirements

### Control Machine

- **Recommended Specs**: t2.large, 100GB volume
- **Inbound Rules**:
  - Port 22 from my IP
  - Port 9090 from my IP
  - Port 3000 from my IP
  - Port 9093 from my IP
  - Port 9115 from anywhere (IPv4)

### Target Nodes

- **Specs**: t2.small, 10GB volume
- **Inbound Rules**:
  - Port 22 from my IP
  - Port 22 from control machine security group
  - Port 9100 from control machine public IP
  - Port 8080 from control machine public IP
  - Port 9115 from control machine public IP

## Setup Instructions

1. **Create Directories on Control Machine**:
   - `mkdir -p /etc/grafana/provisioning/datasource/`

2. **Configure Grafana**:
   - Paste the necessary content into `/etc/grafana/provisioning/datasource/datasource.yml`.

3. **Deployment**:
   - If Ansible playbook fails to copy Docker files, manually run `docker compose build` and `docker compose up -d` on each node for Node Exporter and cAdvisor.

This setup ensures efficient monitoring and alerting for your infrastructure, leveraging the power of Docker, Prometheus, and Grafana.
