---
title: "Building Off-Box Homelab Observability With Grafana Alloy, TrueNAS, and Grafana Cloud"
date: 2026-12-05 18:00:00 -0500
categories: [Homelab, Observability]
tags: [grafana, alloy, prometheus, loki, truenas, zfs, docker, homelab]
authors: [stengel, gemini]
description: How I replaced local-only NAS monitoring with a zero-SSD-wear Grafana Alloy stack on TrueNAS SCALE feeding Grafana Cloud Free Tier, five cross-linked dashboards, and off-box alerts under 1,500 active metric series.
---

For years, my homelab monitoring strategy boiled down to local Netdata on TrueNAS and checking the Web UI when something felt slow. That works fine until the exact moment you actually need monitoring: when the NAS hangs, a ZFS pool degrades overnight, or a container quietly crash-loops for three days without anybody noticing.

Local-only monitoring has a built-in blind spot. If the server goes down, the monitor goes down with it.

At the same time, I did not want to run a heavy local Prometheus and Loki stack on my TrueNAS apps pool (`app_volume1`). Two of the 500 GB SATA SSDs in that pool were already showing their age, and hammering them 24/7 with time-series WAL flushes and log chunks was the last thing they needed.

The sweet spot turned out to be **Grafana Alloy** deployed as a lightweight TrueNAS Custom App, pushing metrics and logs off-box to **Grafana Cloud Free Tier** (10,000 active Prometheus series, 50 GB/month of Loki logs, 14-day retention) with an in-memory `tmpfs` WAL so Alloy writes zero continuous data to the SSDs.

## The architecture

Instead of juggling separate `node_exporter`, `cAdvisor`, `promtail`, and syslog forwarder containers, Grafana Alloy handles all five telemetry streams from a single container and a single configuration file:

```text
+-------------------------------------------------------------------------+
| TrueNAS SCALE 25.10 (Goldeye)                                           |
|                                                                         |
|  Host kernel / hwmon / ZFS ----+                                        |
|  Docker cgroups (/sys/fs/...) -+--> +-------------------------------+   |
|  Docker logs (docker.sock ro) -+    | grafana-alloy (Custom App)    |   |
|  TrueNAS syslog (127.0.0.1:1514) -> |  - 512 MiB RAM limit          |   |
|  ASUS routers (UDP 514) ----------> |  - 128 MiB tmpfs WAL (0 SSD)  |   |
|                                     |  - 127.0.0.1:12345 /-/reload  |   |
|                                     +---------------+---------------+   |
+-----------------------------------------------------|-------------------+
                                                      | HTTPS push
                              +-----------------------+-----------------------+
                              v                                               v
                 Grafana Cloud Prometheus                        Grafana Cloud Loki
                 (~1,446 / 10,000 series)                      (50 GB/mo free budget)
                              \                                               /
                               +---------> 5 Cross-Linked Dashboards <-------+
                                           + 3 Off-Box Alert Rules
```

Every piece of persistent Alloy config lives on my spinning-disk pool (`/mnt/volume1/<user>/alloy/config.alloy` and a `chmod 600` `.env` file for the Grafana Cloud token), while `/var/lib/alloy/data` is mounted as a `128M` `tmpfs`. If Alloy restarts, it drops a few seconds of in-memory WAL state and keeps my aging SATA SSDs completely untouched.

## The five Alloy pipelines

All 18 Alloy components run in one container with `network_mode: host`, `pid: host`, and `cgroup: host`:

1. **Host and ZFS metrics (`job="integrations/unix"`, 60s scrape):** Uses Alloy's built-in `prometheus.exporter.unix` with `cpu`, `diskstats`, `filesystem`, `hwmon`, `loadavg`, `meminfo`, `netdev`, `nvme`, `pressure`, `stat`, `time`, `uname`, and `zfs` collectors. That gives me Ryzen 9 5900X CPU thermals (`k10temp`), NVMe and SATA `drivetemp` sensors, ARC memory breakdown, disk throughput, NIC traffic, and `node_zfs_zpool_state` across all five ZFS pools.
2. **Per-app container metrics (`job="truenas-cadvisor"`, 60s scrape):** Uses Alloy's built-in `prometheus.exporter.cadvisor` (`docker_only = true`) relabeled to attach `app` (stripping the TrueNAS `ix-` compose prefix), `service`, and `container` labels so metric labels match log labels one-to-one.
3. **TrueNAS host syslog (`job="truenas-syslog"`):** Listens for RFC 5424 syslog on `127.0.0.1:1514` (TCP and UDP). Pointing TrueNAS's own syslog forwarder at loopback (`[{"host": "127.0.0.1:1514", "transport": "TCP"}]` via `midclt`) ships middleware, kernel, systemd, and `sshd` logs off-box without opening another LAN port.
4. **Docker container logs (`job="truenas-docker"`):** Discovers and tails all TrueNAS app containers read-only via `/var/run/docker.sock`, excluding Alloy itself so it never creates a feedback loop.
5. **Router remote syslog (`job="asus-router"`):** Listens for RFC 3164 syslog on `0.0.0.0:514/udp`, attaching the sender IP as `router_ip` (falling back to the sender IP as `host` when a node omits its hostname).

Exposing Alloy's admin API on loopback only (`127.0.0.1:12345`) also makes config iteration painless: edit `config.alloy`, run `curl -X POST http://127.0.0.1:12345/-/reload`, and new relabeling rules take effect without restarting the container.

## Three TrueNAS and Free-Tier gotchas we hit

### Gotcha #1: cAdvisor on TrueNAS 25.10 sees zero other containers by default
The first time I enabled `prometheus.exporter.cadvisor`, it started cleanly and reported metrics for **only one container**: Alloy itself.

TrueNAS 25.10 (Goldeye) has two container layout quirks that trip up default cAdvisor setups:

1. **cgroup v2 namespace isolation:** Without `cgroup: host` in the Custom App compose file, Alloy only sees its own cgroup subtree under `/sys/fs/cgroup`.
2. **Non-standard Docker data root:** TrueNAS stores Docker's root at `/mnt/.ix-apps/docker`, not `/var/lib/docker`. Mounting `/mnt/.ix-apps/docker:/var/lib/docker:ro` fails because cAdvisor looks up overlay2 layer metadata at the exact host path reported by the daemon (`/mnt/.ix-apps/docker/image/overlay2/layerdb/mounts/<id>/mount-id`).

Setting `cgroup: host` and mounting `/mnt/.ix-apps/docker:/mnt/.ix-apps/docker:ro` (alongside `/sys/fs/cgroup:ro`, `/dev/disk:ro`, and `/:/host/root:ro,rslave`) immediately lit up all 16 apps.

### Gotcha #2: Taming cardinality to stay far under 10,000 series
Out of the box, `node_exporter` and `cAdvisor` will happily blow past Grafana Cloud's 10,000-series Free-tier cap on a single ZFS NAS with 16 Docker apps.

Two strict allow/drop passes in `config.alloy` brought the entire box down to **1,446 active Prometheus series** (less than 15% of the free limit):

- **Host metrics (`integrations/unix`):** Dropped noisy per-CPU mode counters, per-dataset ZFS stats (`node_zfs_zpool_dataset_*`), internal ZFS debug kstats, and legacy Kubernetes `ix-applications` mount points while keeping pool health, ARC stats, temperatures, disks, and live dataset capacity.
- **Container metrics (`truenas-cadvisor`):** Instead of scraping 100+ cAdvisor metrics per container, I kept an explicit allowlist of 11 metrics:

```hcl
rule {
  source_labels = ["__name__"]
  regex         = "container_(last_seen|start_time_seconds|cpu_usage_seconds_total|memory_working_set_bytes|memory_usage_bytes|spec_memory_limit_bytes|network_receive_bytes_total|network_transmit_bytes_total|fs_reads_bytes_total|fs_writes_bytes_total|oom_events_total)"
  action        = "keep"
}
```

That gives complete CPU, memory working set, memory limit, OOM kill, network RX/TX, disk read/write, and container uptime visibility across every app without wasting a single series on unused kernel counters.

### Gotcha #3: Preventing log replay storms on container restarts
Because `/var/lib/alloy/data` runs on `tmpfs`, Alloy does not persist Docker log byte offsets across restarts. Without a guard, restarting Alloy would re-tail megabytes of old container history into Loki every time.

Adding `stage.drop { older_than = "6h" }` (plus dropping blank lines) inside the Docker `loki.process` stage ensures restarts stay cheap, never replay ancient logs, and keep monthly Loki ingest tiny.

## Five cross-linked dashboards and three off-box alerts

With clean metrics and matching `app` labels flowing into Grafana Cloud, I built a `Homelab` folder with five cross-linked dashboards:

| Dashboard | Focus | Key Telemetry |
|---|---|---|
| **TrueNAS Host & ZFS Overview** | Bare-metal health | Uptime, CPU, RAM/ARC, 5900X + NVMe + SATA `drivetemp` thermals, ZFS `ONLINE` state for all 5 pools, dataset capacity, disk & NIC throughput |
| **TrueNAS Apps Overview** | Fleet-wide view | Side-by-side table of all 16 apps (clickable drill-down), CPU, memory working set, network, and log volume |
| **TrueNAS Per-App Deep Dive** | Single-app triage | `$app` + `$search` variables, running container count, uptime, OOM kills, per-service charts, error stream, and live logs |
| **ASUS Routers & Network Overview** | Edge & Wi-Fi mesh | Multi-router `$router` + `$daemon` filters, WAN/link errors, AiMesh roaming, DHCP/DNS, and firewall syslog |
| **Homelab Logs Explorer** | Cross-source search | Unified log volume and stream search across TrueNAS host, Docker apps, and routers |

For alerting, I configured three off-box Grafana Cloud alert rules in a `TrueNAS Health` group (wired to email) so I hear about failures even if the NAS itself dies:

1. **TrueNAS Down / Stopped Reporting (`critical`):** Dead-man switch on `up{instance="truenas", job="integrations/unix"}` with `no_data_state: Alerting` (`for: 5m`).
2. **TrueNAS ZFS Pool Not Online (`critical`):** Fires if any of the five ZFS pools leaves the `ONLINE` state for `2m`.
3. **TrueNAS High CPU or Drive Temperature (`warning`):** Fires if CPU `Tctl` exceeds `85 C` or any SATA drive `drivetemp` exceeds `55 C` for `5m`.

## Immediate payoff: what the very first log audit caught

The best validation of a new observability stack is whether it pays for itself on day one. Running a single cross-app LogQL audit across all containers, host syslog, and router logs immediately surfaced four real issues I had zero idea were happening:

1. **A silent QUIC UDP buffer warning on Pocket ID:** Every startup logged `failed to sufficiently increase receive buffer size (was: 208 kiB, wanted: 7168 kiB, got: 416 kiB)`. Adding two persistent TrueNAS `SYSCTL` tunables (`net.core.rmem_max = 7500000` and `net.core.wmem_max = 7500000`) via `midclt` and restarting the app cleared it permanently.
2. **A silently crash-looping v9 app upgrade:** One background automation app had upgraded to a new major version with breaking YAML schema changes and was quietly restarting in a loop without any visible alert in the TrueNAS UI. Seeing the exact stack trace in Loki let me back up the configs, migrate the schema, and bring it back to `RUNNING` with zero errors.
3. **A subtle `sshd` host key mismatch on TrueNAS:** Host syslog showed `Public key for /etc/ssh/ssh_host_*_key does not match private key` on every SSH login, something completely invisible unless you actually read `sshd` logs.
4. **A dropped Wi-Fi mesh node:** When I pointed my three-node ASUS AiMesh setup at Alloy's UDP `514` listener, only two nodes showed up. Searching the router syslog immediately revealed a WPA group key handshake timeout and WDS backhaul deauth (`entered disabled state`) that had knocked the third node offline.

## Steady-state footprint

| Item | Result |
|---|---|
| Alloy container memory limit | **512 MiB** (with `128 MiB` `tmpfs` WAL) |
| Continuous SSD writes on `app_volume1` | **0 bytes/sec** |
| Active Prometheus series | **1,446 / 10,000** (~14.5% of Free tier) |
| Healthy Alloy components | **18 / 18** |
| Off-box dashboards & alerts | **5 dashboards**, **3 alert rules** (`normal`) |

Having host metrics, container metrics, Docker logs, TrueNAS syslog, and router syslog in one off-box Grafana Cloud stack completely changed how I operate the lab. Instead of SSHing around guessing which container or cable misbehaved, every answer is two clicks away, and this exact Alloy pipeline became the foundation for adding GeoIP firewall maps, Layer-7 reverse-proxy logs, and GPU contention dashboards next.
