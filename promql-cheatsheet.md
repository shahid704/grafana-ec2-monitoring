# PromQL Cheat Sheet — Grafana + Node Exporter
# Copy any of these queries directly into your Grafana panel query editor

# ─────────────────────────────────────────
# CPU
# ─────────────────────────────────────────

# Overall CPU usage % (all cores averaged)
100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# CPU usage per core
100 - (avg by (cpu) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# CPU usage broken down by mode (user, system, iowait, etc.)
avg by (mode) (rate(node_cpu_seconds_total[5m])) * 100

# ─────────────────────────────────────────
# MEMORY
# ─────────────────────────────────────────

# Memory usage % 
(1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100

# Memory used in GB
(node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes) / 1024 / 1024 / 1024

# Total memory in GB
node_memory_MemTotal_bytes / 1024 / 1024 / 1024

# Available memory in GB
node_memory_MemAvailable_bytes / 1024 / 1024 / 1024

# ─────────────────────────────────────────
# DISK
# ─────────────────────────────────────────

# Disk usage % on root partition
(1 - (node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"})) * 100

# Disk usage % on all partitions
(1 - (node_filesystem_avail_bytes / node_filesystem_size_bytes)) * 100

# Disk available in GB on root
node_filesystem_avail_bytes{mountpoint="/"} / 1024 / 1024 / 1024

# Disk total size in GB on root
node_filesystem_size_bytes{mountpoint="/"} / 1024 / 1024 / 1024

# ─────────────────────────────────────────
# NETWORK
# ─────────────────────────────────────────

# Network traffic inbound in bits/sec (excluding loopback)
rate(node_network_receive_bytes_total{device!="lo"}[5m]) * 8

# Network traffic outbound in bits/sec (excluding loopback)
rate(node_network_transmit_bytes_total{device!="lo"}[5m]) * 8

# Network traffic inbound in MB/sec
rate(node_network_receive_bytes_total{device!="lo"}[5m]) / 1024 / 1024

# Network traffic outbound in MB/sec
rate(node_network_transmit_bytes_total{device!="lo"}[5m]) / 1024 / 1024

# Total bytes received since boot
node_network_receive_bytes_total{device!="lo"}

# Total bytes transmitted since boot
node_network_transmit_bytes_total{device!="lo"}

# ─────────────────────────────────────────
# SYSTEM LOAD
# ─────────────────────────────────────────

# 1-minute load average
node_load1

# 5-minute load average
node_load5

# 15-minute load average
node_load15

# Number of CPU cores (useful to compare against load average)
count(node_cpu_seconds_total{mode="idle"})

# ─────────────────────────────────────────
# UPTIME
# ─────────────────────────────────────────

# Server uptime in seconds (Grafana shows as days/hours automatically with Duration unit)
node_time_seconds - node_boot_time_seconds

# ─────────────────────────────────────────
# PROCESSES
# ─────────────────────────────────────────

# Total number of running processes
node_procs_running

# Total number of processes (all states)
node_procs_blocked + node_procs_running

# ─────────────────────────────────────────
# TIPS FOR USING PROMQL
# ─────────────────────────────────────────

# rate() → calculates per-second average rate of increase over a time range
# Example: rate(metric[5m]) = avg rate over last 5 minutes

# avg() → averages across all labels
# Example: avg(rate(node_cpu_seconds_total[5m]))

# avg by (label) → averages but keeps one label for grouping
# Example: avg by (cpu) (rate(node_cpu_seconds_total[5m]))

# {label="value"} → filter by label
# Example: node_filesystem_avail_bytes{mountpoint="/"}

# {label!="value"} → exclude by label
# Example: node_network_receive_bytes_total{device!="lo"}

# / 1024 / 1024 / 1024 → convert bytes to GB
# * 8 → convert bytes to bits
# * 100 → convert decimal to percentage
