# Grafana Loki & Alloy Centralized Logging System

This repository contains the configuration files and deployment manifests for a centralized logging and monitoring architecture. The setup consists of two main parts:
1. **Server-Side Deployment (Loki Stack):** Deployed on the monitoring server, containing Loki (Read, Write, and Backend nodes), Grafana, Prometheus, MinIO (for storage), Nginx (as a gateway), and Uptime Kuma instances.
2. **Client-Side Deployment (Grafana Alloy):** Deployed on target client machines (Linux via Docker/Service, Windows natively) to collect logs/metrics and forward them to the central Loki/Prometheus server.

---

## 🏗️ Architecture Overview

The diagram below visualizes the log collection and monitoring flow from clients to the central server:

```mermaid
graph TD
    subgraph Client Machines [Client Machines]
        A[Linux Client: Grafana Alloy] -->|Pushes Systemd Journal & Log Files| F[Nginx Gateway: Port 3100]
        B[Windows Client: Grafana Alloy] -->|Pushes Windows Event Logs| F
    end

    subgraph Server [Server-Side Monitoring Stack]
        F -->|Routes Log Push requests| G[Loki Write Node: Port 3102]
        G -->|Writes Logs| H[MinIO Object Storage]
        I[Loki Read Node: Port 3101] -->|Reads Logs| H
        J[Loki Backend Node: Port 3103] -->|Compaction & Rules| H
        
        K[Prometheus: Port 9090] -->|Scrapes Metrics| L[Uptime Kuma Services: Port 3001]
        K -->|Scrapes Metrics| M[Uptime Kuma PCs: Port 3002]
        K -->|Scrapes Metrics| I
        K -->|Scrapes Metrics| G
        K -->|Scrapes Metrics| J
        
        N[Grafana: Port 3000] -->|Queries Logs| F
        N -->|Queries Metrics| K
        
        O[Flog Log Generator] -->|Generates JSON Logs| P[Local Grafana Alloy]
        P -->|Pushes Container Logs| F
    end
```

---

## 🔌 Ports Summary

Below is a summary of ports used across the Server-side (Loki stack) and Client-side (Alloy collectors):

| Port | Service | Deployment Location | Component / Purpose |
| :--- | :--- | :--- | :--- |
| **`3000`** | Grafana | Server | Visualization UI (dashboard to view metrics/logs). |
| **`3100`** | Nginx Gateway | Server | Load balancer router for Loki Read (`3101`), Write (`3102`), and Backend (`3103`). |
| **`3101`** | Loki (Read Node) | Server | Processes query logs (internal communication). |
| **`3102`** | Loki (Write Node) | Server | Handles incoming log push streams (internal communication). |
| **`3103`** | Loki (Backend Node)| Server | Oversees index, compactions, and rules (internal communication). |
| **`9090`** | Prometheus | Server | Metric storage, scraping Uptime Kuma and Loki components. |
| **`3001`** | Uptime Kuma | Server | Service-side uptime dashboard and alerting. |
| **`3002`** | Uptime Kuma (PCs)| Server | PC-side uptime dashboard and alerting. |
| **`9000`** | MinIO (Internal)| Server | Object storage engine container port (no host exposure). |
| **`12345`**| Grafana Alloy UI | Client (Linux Container)| Internal Alloy web portal interface (for testing/debug). |
| **`12346`**| Grafana Alloy UI | Client (Linux Host) | Host-exposed web portal for Linux client agent diagnostics. |
| **`12345`**| Grafana Alloy UI | Client (Windows Native) | Native host-level Alloy agent diagnostics page. |

---

## 🖥️ Server-Side Configuration (Loki Stack)

The server components run in a Docker network and manage log ingestion, storage, metrics scraping, and visualization.

### 1. Docker Compose Configuration (`loki/docker-compose.yml`)
This file defines all server-side services. It uses Nginx as a gateway (`http://gateway:3100`) to route read and write requests to the respective Loki target instances.

```yaml
---
networks:
  loki:

services:
  read:
    image: grafana/loki:latest
    command: "-config.file=/etc/loki/config.yaml -target=read"
    ports:
      - 3101:3100
      - 7946
      - 9095
    volumes:
      - ./loki-config.yaml:/etc/loki/config.yaml
    depends_on:
      - minio
    healthcheck:
      test: [ "CMD", "/usr/bin/loki", "-health" ]
      start_period: 30s
      interval: 10s
      timeout: 5s
      retries: 5
    networks: &loki-dns
      loki:
        aliases:
          - loki

  write:
    image: grafana/loki:latest
    command: "-config.file=/etc/loki/config.yaml -target=write"
    ports:
      - 3102:3100
      - 7946
      - 9095
    volumes:
      - ./loki-config.yaml:/etc/loki/config.yaml
    healthcheck:
      test: [ "CMD", "/usr/bin/loki", "-health" ]
      start_period: 30s
      interval: 10s
      timeout: 5s
      retries: 5
    depends_on:
      - minio
    networks:
      <<: *loki-dns

  backend:
    image: grafana/loki:latest
    volumes:
      - ./loki-config.yaml:/etc/loki/config.yaml
    ports:
      - "3103:3100"
      - "7947:7946"
    command: "-config.file=/etc/loki/config.yaml -target=backend -legacy-read-mode=false"
    depends_on:
      - minio
    healthcheck:
      test: [ "CMD", "/usr/bin/loki", "-health" ]
      start_period: 30s
      interval: 30s
      timeout: 10s
      retries: 5
    networks:
      - loki

  gateway:
    image: nginx:latest
    depends_on:
      - read
      - write
      - backend
    entrypoint:
      - sh
      - -euc
      - |
        cat <<EOF > /etc/nginx/nginx.conf
        user  nginx;
        worker_processes  5;

        events {
          worker_connections   1000;
        }

        http {
          resolver 127.0.0.11;

          server {
            listen             3100;

            location = / {
              return 200 'OK';
              auth_basic off;
            }

            location = /api/prom/push {
              proxy_pass       http://write:3100\$$request_uri;
            }

            location = /api/prom/tail {
              proxy_pass       http://read:3100\$$request_uri;
              proxy_set_header Upgrade \$$http_upgrade;
              proxy_set_header Connection "upgrade";
            }

            location ~ /api/prom/.* {
              proxy_pass       http://read:3100\$$request_uri;
            }

            location = /loki/api/v1/push {
              proxy_pass       http://write:3100\$$request_uri;
            }

            location = /loki/api/v1/tail {
              proxy_pass       http://read:3100\$$request_uri;
              proxy_set_header Upgrade \$$http_upgrade;
              proxy_set_header Connection "upgrade";
            }

            location ~ /loki/api/v1/rules {
              proxy_pass       http://backend:3100\$$request_uri;
            }

            location ~ /prometheus/api/v1/rules {
              proxy_pass       http://backend:3100\$$request_uri;
            }

            location ~ /loki/api/.* {
              proxy_pass       http://read:3100\$$request_uri;
            }
          }
        }
        EOF
        /docker-entrypoint.sh nginx -g "daemon off;"
    ports:
      - "3100:3100"
    healthcheck:
      test: ["CMD", "service", "nginx", "status"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - loki

  minio:
    image: minio/minio
    entrypoint:
      - sh
      - -euc
      - |
        mkdir -p /data/loki-data && \
        mkdir -p /data/loki-ruler && \
        minio server /data
    environment:
      - MINIO_ROOT_USER=loki
      - MINIO_ROOT_PASSWORD=supersecret
      - MINIO_PROMETHEUS_AUTH_TYPE=public
      - MINIO_UPDATE=off
    ports:
      - 9000
    volumes:
      - ./.data/minio:/data
    healthcheck:
      test: [ "CMD", "curl", "-f", "http://localhost:9000/minio/health/live" ]
      interval: 15s
      timeout: 20s
      retries: 5
    networks:
      - loki

  grafana:
    image: grafana/grafana:latest
    environment:
      - GF_PATHS_PROVISIONING=/etc/grafana/provisioning
      - GF_AUTH_ANONYMOUS_ENABLED=true
      - GF_AUTH_ANONYMOUS_ORG_ROLE=Admin
      - GF_SMTP_ENABLED=true
      - GF_SMTP_HOST=smtp.gmail.com:587
      - GF_SMTP_USER=uptimekumarowa@gmail.com
      - GF_SMTP_PASSWORD=jeqndzppatwpkkmx
      - GF_SMTP_FROM_ADDRESS=uptimekumarowa@gmail.com
      - GF_SMTP_FROM_NAME=Grafana Alerts
    depends_on:
      - gateway
    entrypoint:
      - sh
      - -euc
      - |
        mkdir -p /etc/grafana/provisioning/datasources
        cat <<EOF > /etc/grafana/provisioning/datasources/ds.yaml
        apiVersion: 1
        datasources:
          - name: Loki
            type: loki
            access: proxy
            url: http://gateway:3100
            jsonData:
              httpHeaderName1: "X-Scope-OrgID"
            secureJsonData:
              httpHeaderValue1: "tenant1"
          - name: Prometheus
            type: prometheus
            access: proxy
            url: http://prometheus:9090
        EOF
        /run.sh
    ports:
      - "3000:3000"
    volumes:
      - grafana-data:/var/lib/grafana
    healthcheck:
      test: [ "CMD-SHELL", "wget --no-verbose --tries=1 --spider http://localhost:3000/api/health || exit 1" ]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - loki

  prometheus:
    image: prom/prometheus:latest
    command:
      - --config.file=/etc/prometheus/prometheus.yml
      - --web.enable-remote-write-receiver
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prom-data:/prometheus
    ports:
      - "9090:9090"
    depends_on:
      - gateway
      - uptime-kuma-services
      - uptime-kuma-pcs
    networks:
      - loki

  uptime-kuma-services:
    image: louislam/uptime-kuma:latest
    container_name: uptime-kuma-services
    restart: unless-stopped
    ports:
      - "3001:3001"
    volumes:
      - uptime-kuma-services-data:/app/data
    networks:
      - loki

  uptime-kuma-pcs:
    image: louislam/uptime-kuma:latest
    container_name: uptime-kuma-pcs
    restart: unless-stopped
    ports:
      - "3002:3001"
    volumes:
      - uptime-kuma-pcs-data:/app/data
    networks:
      - loki

  flog:
    image: mingrammer/flog
    command: -f json -d 200ms -l
    networks:
      - loki

volumes:
  grafana-data:
  prom-data:
  uptime-kuma-services-data:
  uptime-kuma-pcs-data:
```

### 2. Loki Configuration (`loki/loki-config.yaml`)
Configures storage (TSDB schema and MinIO object store), replication factors, and compaction rules.

```yaml
---
server:
  http_listen_address: 0.0.0.0
  http_listen_port: 3100

memberlist:
  join_members: ["read", "write", "backend"]
  dead_node_reclaim_time: 30s
  gossip_to_dead_nodes_time: 15s
  left_ingesters_timeout: 30s
  bind_addr: 
    - 0.0.0.0
  bind_port: 7946
  gossip_interval: 2s

schema_config:
  configs:
    - from: 2023-01-01
      store: tsdb
      object_store: s3
      schema: v13
      index:
        prefix: index_
        period: 24h
common:
  path_prefix: /loki
  replication_factor: 1
  compactor_address: http://backend:3100
  storage:
    s3:
      endpoint: minio:9000
      insecure: true
      bucketnames: loki-data
      access_key_id: loki
      secret_access_key: supersecret
      s3forcepathstyle: true
  ring:
    kvstore:
      store: memberlist
ruler:
  storage:
    s3:
      bucketnames: loki-ruler

compactor:
  working_directory: /tmp/compactor
```

### 3. Prometheus Configuration (`loki/prometheus.yml`)
Configures Prometheus targets to scrape metrics from the Loki nodes and the two Uptime Kuma instances. It uses the API keys set under `basic_auth` to authenticate and pull metrics securely from Uptime Kuma.

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets: ["localhost:9090"]

  - job_name: loki
    metrics_path: /metrics
    static_configs:
      - targets:
          - "read:3100"
          - "write:3100"
          - "backend:3100"

  - job_name: uptime-kuma-services
    metrics_path: /metrics
    basic_auth:
      username: ""
      password: "uk1_6vAiuFJhFNaH92QKew6ZmcrloOfv5gkF5GvnwYRH"
    static_configs:
      - targets: ["uptime-kuma-services:3001"]

  - job_name: uptime-kuma-pcs
    metrics_path: /metrics
    basic_auth:
      username: ""
      password: "uk1_G8rWQhvZ2qY_IEgVd2Xr-gTvH0pCJx0ivxMCe-Z_"
    static_configs:
      - targets: ["uptime-kuma-pcs:3001"]
```

### 4. Local Grafana Alloy Configuration (`loki/alloy-local-config.yaml`)
Used locally on the server to scrape Docker container logs (like the `flog` output) via the local Docker socket and push them directly to the Loki gateway.

```alloy
discovery.docker "flog_scrape" {
	host             = "unix:///var/run/docker.sock"
	refresh_interval = "5s"
}

discovery.relabel "flog_scrape" {
	targets = []

	rule {
		source_labels = ["__meta_docker_container_name"]
		regex         = "/(.*)"
		target_label  = "container"
	}
}

loki.source.docker "flog_scrape" {
	host             = "unix:///var/run/docker.sock"
	targets          = discovery.docker.flog_scrape.targets
	forward_to       = [loki.write.default.receiver]
	relabel_rules    = discovery.relabel.flog_scrape.rules
	refresh_interval = "5s"
}

loki.write "default" {
	endpoint {
		url       = "http://gateway:3100/loki/api/v1/push"
		tenant_id = "tenant1"
	}
	external_labels = {}
}
```

---

## 💻 Client-Side Configuration (Grafana Alloy)

Grafana Alloy is deployed on client nodes (agents) to collect local OS-level logs and ship them to the centralized Loki instance.

### 1. Docker Compose Configuration (`alloy/docker-compose.yml`)
Deploys Alloy in a Docker environment, mounting log paths (such as `/var/log` and the systemd journal) as read-only volumes.

```yaml
services:
  alloy:
    image: grafana/alloy:latest
    command:
      - run
      - --server.http.listen-addr=0.0.0.0:12345
      - --storage.path=/var/lib/alloy/data
      - /etc/alloy/config.alloy
    volumes:
      - ./config.alloy:/etc/alloy/config.alloy
      - /var/log:/var/log:ro
      - /var/log/journal:/var/log/journal:ro
      - /run/log/journal:/run/log/journal:ro
      - /etc/machine-id:/etc/machine-id:ro
    ports:
      - "12346:12345"
    restart: unless-stopped
```

### 2. Linux Client Alloy Configuration (`alloy/config.alloy`)
Collects general system logs from `/var/log/*.log` and systemd journal logs, applies a noise-drop rule (filtering authenticating root SSH noise), and pushes logs to the server.

```alloy
local.file_match "local_files" {
  path_targets = [{"__path__" = "/var/log/*.log"}]
  sync_period = "5s"
}

loki.source.file "log_scrape" {
  targets       = local.file_match.local_files.targets
  forward_to    = [loki.process.filter_logs.receiver]
  tail_from_end = true
}

loki.process "filter_logs" {
  stage.drop {
    source              = ""
    expression          = ".*Connection closed by authenticating user root"
    drop_counter_reason = "noisy"
  }
  forward_to = [loki.write.grafana_loki.receiver]
}

loki.relabel "journal" {
  forward_to = []
  rule {
    source_labels = ["__journal__systemd_unit"]
    target_label  = "unit"
  }
}

loki.source.journal "read" {
  forward_to    = [loki.write.grafana_loki.receiver]
  relabel_rules = loki.relabel.journal.rules
  labels = {
    job  = "systemd-journal",
    host = "client-192-168-20-177",
  }
}

loki.write "grafana_loki" {
  endpoint {
    url       = "http://192.168.20.177:3100/loki/api/v1/push"
    tenant_id = "tenant1"
  }
}
```

---

## 🪟 Windows Client Alloy Configuration

For Windows clients, you can configure Grafana Alloy to scrape Windows Event Logs (Application, System, Security, and OpenSSH) and push them to the central server. 

Create a configuration file (e.g., `config.alloy`) on the Windows client containing:

```alloy
loki.source.windowsevent "application" {
  eventlog_name = "Application"
  forward_to    = [loki.write.grafana_loki.receiver]
  labels = {
    job  = "windows-eventlog",
    host = sys.env("COMPUTERNAME"),
  }
}

loki.source.windowsevent "system" {
  eventlog_name = "System"
  forward_to    = [loki.write.grafana_loki.receiver]
  labels = {
    job  = "windows-eventlog",
    host = sys.env("COMPUTERNAME"),
  }
}

loki.source.windowsevent "security" {
  eventlog_name = "Security"
  forward_to    = [loki.write.grafana_loki.receiver]
  labels = {
    job  = "windows-security",
    host = sys.env("COMPUTERNAME"),
  }
}

loki.source.windowsevent "openssh" {
  eventlog_name = "OpenSSH/Operational"
  forward_to    = [loki.write.grafana_loki.receiver]
  labels = {
    job  = "windows-openssh",
    host = sys.env("COMPUTERNAME"),
  }
}

loki.write "grafana_loki" {
  endpoint {
    url       = "http://192.168.20.177:3100/loki/api/v1/push"
    tenant_id = "tenant1"
  }
}
```

### Key Windows Configuration Settings:
* **`eventlog_name`**: Specifies the name of the log channel to read from (e.g., `Application`, `System`, `Security`, and `OpenSSH/Operational`).
* **`sys.env("COMPUTERNAME")`**: Automatically resolves to the computer name environment variable of the Windows machine, ensuring the logs are labeled with the correct host name in Grafana.
* **`endpoint.url`**: Pushes the logs to the Loki Nginx Gateway IP (`192.168.20.177`) on port `3100` under `tenant1`.

---

## 🚀 Installation & Setup Guides

### 1. Server-Side Installation (Linux via Docker Compose)
Following official Grafana Loki documentation practices, Docker Compose is used to pull, deploy, and link the components.

#### Prerequisites
* Install Docker Engine and Docker Compose on the host machine.
* Open required ports (`3000`, `3100`, `9090`, `3001`, `3002`) in your firewall:
  ```bash
  sudo ufw allow 3000,3100,9090,3001,3002/tcp
  ```

#### Deploying the Stack
1. Create a directory called `loki` and make it your current working directory:
   ```bash
   mkdir loki
   cd loki
   ```
2. Download the `loki-local-config.yaml` to your `loki` directory using `wget` (updating the Loki version number to match your deployment if necessary):
   ```bash
   wget https://raw.githubusercontent.com/grafana/loki/v3.7.0/cmd/loki/loki-local-config.yaml -O loki-config.yaml
   ```
3. Place your custom `prometheus.yml` and `docker-compose.yml` configurations into the `loki` directory.
4. Run the Docker Compose stack in detached mode, rebuilding if necessary:
   ```bash
   docker compose up -d --build
   ```
5. Check status to ensure all services (`read`, `write`, `backend`, `gateway`, `minio`, `prometheus`, `grafana`, `uptime-kuma`) are healthy:
   ```bash
   docker compose ps
   ```

#### Verifying logs in Grafana
* Access the UI: `http://<server-ip>:3000`
* Go to **Explore** (compass icon on the sidebar), choose the **Loki** data source.
* Under log browser, run queries on `container` or custom jobs to confirm logging activity.

---

### 2. Client-Side Installation (Linux via Docker Compose)
To collect system logs on another Linux client using Docker:
1. Move the `alloy/docker-compose.yml` and `alloy/config.alloy` files to the target Linux machine.
2. Edit the endpoint target in `config.alloy` to point to the server gateway IP:
   ```alloy
   loki.write "grafana_loki" {
     endpoint {
       url       = "http://<SERVER-IP>:3100/loki/api/v1/push"
       tenant_id = "tenant1"
     }
   }
   ```
3. Start the Alloy agent container:
   ```bash
   docker compose -f alloy/docker-compose.yml up -d
   ```

---

### 3. Client-Side Installation (Windows Native)
For Windows client machines, Grafana Alloy must be installed **natively** to capture local Event Logs and environmental system variables directly.

#### Step-by-Step Native Windows Deployment
1. **Download the installer:**
   Visit the [Grafana Alloy Releases](https://github.com/grafana/alloy/releases) page and download the official Windows MSI installer (`alloy-windows-amd64.msi`).

2. **Execute Installation:**
   * Run the `.msi` file.
   * Proceed through the installer wizard. It will register Grafana Alloy as a native Windows service named `Grafana Alloy`.
   * The default installation path is `C:\Program Files\Grafana Labs\Alloy`.

3. **Configure Custom Alloy Settings:**
   * Open a text editor (such as Notepad) with **Administrator privileges** ("Run as Administrator").
   * Open the config file located at `C:\Program Files\Grafana Labs\Alloy\config.alloy`.
   * Replace the default contents of the file with the **Windows Client Alloy Configuration** code block (replacing `<SERVER-IP>` in the URL with `192.168.20.177` or the actual IP of the Loki server).
   * Save the file.

4. **Service Operations (PowerShell / CMD as Administrator):**
   To reload the configuration and start/restart the service, run:
   * **PowerShell:**
     ```powershell
     # Restart the service to apply changes
     Restart-Service -Name "Grafana Alloy"
     
     # Check the running status of the service
     Get-Service -Name "Grafana Alloy"
     ```
   * **Command Prompt:**
     ```cmd
     net stop "Grafana Alloy"
     net start "Grafana Alloy"
     ```

5. **Local Validation:**
   Open a browser on the Windows client and navigate to `http://localhost:12345`. This opens the native Alloy diagnostics UI where you can inspect active components, targets, and verify log shipments to Loki.
