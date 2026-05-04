# 📊 Real-Time Server Monitoring Dashboard
### Grafana + Prometheus + Node Exporter on AWS EC2 (Ubuntu)

![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![AWS](https://img.shields.io/badge/AWS_EC2-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)

> Built this in **one day** as a hands-on project to learn Grafana from scratch.  
> No Docker. No cloud shortcuts. Everything runs natively on a single Ubuntu EC2 instance.

---

## 📸 Dashboard Preview

![Dashboard Screenshot](dashboard.png)

**6 live panels — all updating every 30 seconds automatically:**
| Panel | Type | What it shows |
|---|---|---|
| CPU Usage % | Time series | Real-time CPU load trend |
| Memory Usage % | Gauge | RAM used vs available |
| Disk Usage % | Stat | Root partition usage |
| Network Traffic (In & Out) | Time series | Bytes in/out per second |
| 1-min Load Average | Stat | System load (compare to CPU count) |
| Server Uptime | Stat | Time since last reboot |

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────┐
│              AWS EC2 (Ubuntu 22.04)             │
│                                                 │
│  ┌─────────────┐    ┌─────────────┐            │
│  │ Node        │    │ Prometheus  │            │
│  │ Exporter    │───▶│             │            │
│  │ :9100       │    │ :9090       │            │
│  └─────────────┘    └──────┬──────┘            │
│   Reads server              │ stores metrics    │
│   metrics every sec         │                  │
│                      ┌──────▼──────┐            │
│                      │  Grafana    │            │
│                      │  :3000      │            │
│                      └─────────────┘            │
│                       Queries & displays        │
└─────────────────────────────────────────────────┘
```

**How data flows:**
1. **Node Exporter** reads your server's CPU, memory, disk, network stats every second and exposes them at `localhost:9100/metrics`
2. **Prometheus** visits Node Exporter every 15 seconds, grabs those metrics, and stores them in its time-series database
3. **Grafana** connects to Prometheus, queries it using PromQL, and renders everything as live charts

---

## 🚀 Setup Guide (Step by Step)

### Prerequisites
- AWS EC2 instance running Ubuntu 22.04
- Port 3000 open in your EC2 security group (for Grafana)
- Basic Linux terminal knowledge

---

### Step 1 — Install Prometheus

```bash
# Create a dedicated system user for security
sudo useradd --no-create-home --shell /bin/false prometheus

# Create required directories
sudo mkdir /etc/prometheus
sudo mkdir /var/lib/prometheus

# Download Prometheus
cd /tmp
wget https://github.com/prometheus/prometheus/releases/download/v2.51.0/prometheus-2.51.0.linux-amd64.tar.gz

# Extract the files
tar xvf prometheus-2.51.0.linux-amd64.tar.gz
cd prometheus-2.51.0.linux-amd64

# Copy binaries to system path
sudo cp prometheus /usr/local/bin/
sudo cp promtool /usr/local/bin/

# Copy config files
sudo cp -r consoles /etc/prometheus
sudo cp -r console_libraries /etc/prometheus

# Set correct ownership
sudo chown prometheus:prometheus /usr/local/bin/prometheus
sudo chown prometheus:prometheus /usr/local/bin/promtool
sudo chown -R prometheus:prometheus /etc/prometheus
sudo chown -R prometheus:prometheus /var/lib/prometheus
```

---

### Step 2 — Configure Prometheus

Copy the config file from this repo:
```bash
sudo cp prometheus.yml /etc/prometheus/prometheus.yml
sudo chown prometheus:prometheus /etc/prometheus/prometheus.yml
```

Or create it manually:
```bash
sudo nano /etc/prometheus/prometheus.yml
# Paste the contents from prometheus.yml in this repo
```

---

### Step 3 — Run Prometheus as a System Service

```bash
sudo cp prometheus.service /etc/systemd/system/prometheus.service

sudo systemctl daemon-reload
sudo systemctl start prometheus
sudo systemctl enable prometheus

# Verify it's running
sudo systemctl status prometheus
```

✅ Prometheus is now running on port **9090**

---

### Step 4 — Install Node Exporter

```bash
# Create system user
sudo useradd --no-create-home --shell /bin/false node_exporter

# Download Node Exporter
cd /tmp
wget https://github.com/prometheus/node_exporter/releases/download/v1.7.0/node_exporter-1.7.0.linux-amd64.tar.gz

# Extract and install
tar xvf node_exporter-1.7.0.linux-amd64.tar.gz
sudo cp node_exporter-1.7.0.linux-amd64/node_exporter /usr/local/bin/
sudo chown node_exporter:node_exporter /usr/local/bin/node_exporter
```

---

### Step 5 — Run Node Exporter as a System Service

```bash
sudo cp node_exporter.service /etc/systemd/system/node_exporter.service

sudo systemctl daemon-reload
sudo systemctl start node_exporter
sudo systemctl enable node_exporter

# Verify it's running
sudo systemctl status node_exporter
```

✅ Node Exporter is now running on port **9100**

---

### Step 6 — Install Grafana

```bash
sudo apt-get install -y apt-transport-https software-properties-common wget
wget -q -O - https://packages.grafana.com/gpg.key | sudo apt-key add -
echo "deb https://packages.grafana.com/oss/deb stable main" | sudo tee /etc/apt/sources.list.d/grafana.list

sudo apt-get update
sudo apt-get install grafana -y

sudo systemctl start grafana-server
sudo systemctl enable grafana-server
```

✅ Grafana is now running on port **3000**

---

### Step 7 — Connect Prometheus to Grafana

1. Open browser → `http://YOUR_EC2_PUBLIC_IP:3000`
2. Login: `admin / admin` (change password on first login)
3. Go to **Connections → Data sources → Add data source**
4. Choose **Prometheus**
5. URL: `http://localhost:9090`
6. Click **Save & Test** → should show ✅

---

### Step 8 — Import the Dashboard

1. Go to **Dashboards → Import**
2. Upload `dashboard.json` from this repo
3. Select your Prometheus data source
4. Click **Import**

Your dashboard will appear with all 6 panels instantly! 🎉

---

## 📈 PromQL Queries Used

Here are all the queries used in this dashboard — copy and paste these into any Grafana panel:

### CPU Usage %
```promql
100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```
> Calculates how busy the CPU is by subtracting idle time from 100%

### Memory Usage %
```promql
(1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100
```
> Available memory divided by total memory, subtracted from 100

### Disk Usage %
```promql
(1 - (node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"})) * 100
```
> Free disk space on root partition as a percentage

### Network Traffic — Inbound (bits/sec)
```promql
rate(node_network_receive_bytes_total{device!="lo"}[5m]) * 8
```
> Bytes received per second × 8 = bits per second (excluding loopback)

### Network Traffic — Outbound (bits/sec)
```promql
rate(node_network_transmit_bytes_total{device!="lo"}[5m]) * 8
```
> Bytes transmitted per second × 8 = bits per second

### 1-min Load Average
```promql
node_load1
```
> System load average over last 1 minute. Values above your CPU core count = overloaded

### Server Uptime
```promql
node_time_seconds - node_boot_time_seconds
```
> Current time minus boot time = seconds since last reboot (Grafana auto-formats to days/hours)

---

## 🔍 Verify Everything is Working

```bash
# Check Prometheus health
curl http://localhost:9090/-/healthy

# Check Node Exporter is exposing metrics
curl http://localhost:9100/metrics | head -20

# Check Prometheus is scraping Node Exporter (look for "health":"up")
curl http://localhost:9090/api/v1/targets

# Check all 3 services status in one command
systemctl status prometheus node_exporter grafana-server
```

---

## 🐛 Troubleshooting

```bash
# View live logs for any service
sudo journalctl -u prometheus -f
sudo journalctl -u node_exporter -f
sudo journalctl -u grafana-server -f

# Restart a service
sudo systemctl restart prometheus
sudo systemctl restart node_exporter
sudo systemctl restart grafana-server
```

**Common issues:**
| Problem | Fix |
|---|---|
| Grafana shows "No data" | Check Prometheus data source URL is `http://localhost:9090` |
| Prometheus not scraping | Run `curl http://localhost:9100/metrics` — if it fails, Node Exporter isn't running |
| Can't access Grafana in browser | Check port 3000 is open in EC2 security group |
| Service won't start | Run `sudo journalctl -u <service-name> -f` to see the error |

---

## 📁 Files in This Repo

| File | Purpose |
|---|---|
| `README.md` | This guide |
| `prometheus.yml` | Prometheus configuration — tells it what to scrape |
| `prometheus.service` | systemd service file for Prometheus |
| `node_exporter.service` | systemd service file for Node Exporter |
| `dashboard.png` | Screenshot of the final dashboard |

---

## 🧠 What I Learned

- How Grafana works as a **pure visualization layer** — it stores nothing, only reads
- How **Prometheus scrapes metrics** from Node Exporter every 15 seconds
- Writing **PromQL queries** to calculate CPU%, memory%, disk%, network rates
- Creating **systemd services** so everything auto-starts on reboot
- Setting up **EC2 security groups** to expose only necessary ports
- Building and organizing **Grafana dashboards** with rows, panels, and thresholds

---

## 🔗 Connect With Me

If this helped you, feel free to connect on LinkedIn!  
Next project: **ELK Stack** (Elasticsearch + Logstash + Kibana) for log monitoring 🚀

---

⭐ **Star this repo if it helped you!**
