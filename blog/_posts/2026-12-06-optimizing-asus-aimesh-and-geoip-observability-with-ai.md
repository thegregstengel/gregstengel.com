---
title: "Auditing My ASUS AiMesh Network With AI (and Building a GeoIP Attack Dashboard)"
date: 2026-12-06 21:30:00 -0500
categories: [Homelab, Security]
tags: [asus, networking, grafana, loki, alloy, geoip, security, homelab]
authors: [stengel, gemini]
description: How I used an AI agent over SSH to audit my three-node ASUS ZenWiFi Pro ET9 AiMesh network, fix a sneaky Ethernet switch bug, and build a 500-series-safe GeoIP firewall and Layer-7 web probe dashboard in Grafana Cloud.
---

When you decide to tighten up a long-running homelab, the best place to start is the front door: the router and Wi-Fi mesh.

My house runs a three-node **ASUS ZenWiFi Pro ET9** AiMesh setup on ASUSWRT `3.0.0.4.388`, shipping RFC 3164 syslogs over UDP `514` to a **Grafana Alloy** container on TrueNAS that forwards everything to Grafana Cloud Loki. Everything *seemed* fine on the surface. Wi-Fi worked, internet speeds were good, and the ASUS web UI showed all green checkmarks.

Then I gave an AI agent SSH access to the primary router and asked it to inspect live NVRAM settings, kernel logs, Ethernet switch counters, and syslog noise. What started as a quick Wi-Fi sanity check turned into a hardware switch bug fix and a full Layer 3/4 + Layer 7 security observability pipeline.

## Part 1: What the router audit uncovered

Querying the live router (`ethtool`, `nvram`, `wl`, `brctl`, and `/tmp/syslog.log`) caught three quiet issues that never show up in the ASUS mobile app:

1. **A sneaky `eth3` hardware cross-switch quirk:** One of my wired AiMesh nodes was plugged into `eth3` on the primary ET9 and tripping a Broadcom cross-switch quirk. Moving that single backhaul cable onto `eth1` immediately locked the link at **1000 Mbps Full Duplex** with `0` RX/TX errors, `0` link flaps, and **0.84 to 1.02 ms** ping latency across the mesh (alongside `eth0` WAN locked cleanly at **2500 Mbps Full**).
2. **Noisy error telemetry (`roamast`):** ASUS's roaming assistant daemon (`roamast`) logs completely routine Wi-Fi client handoffs at syslog severity **`emergency`**. That meant any generic `error|crit|emerg` dashboard counter was permanently red from normal roaming until we explicitly filtered `app!="roamast"`.
3. **Device and hygiene cleanup:** We standardized AiMesh node hostnames, cleaned up ~30 cryptic client labels, added a clean local DNS reservation for TrueNAS (`nas.lan`), confirmed **AdGuard Family DNS over TLS (Strict)** was active with UPnP/Samba/WINS disabled, and verified clean radio channels (`2.4 GHz ch 1`, `5 GHz ch 149/80`, `6 GHz ch 197/160`).

## Part 2: Turning silent WAN drops into a GeoIP attack map

Once the LAN and mesh were spotless, I wanted visibility into what was knocking on my WAN interface (`eth0`). By default, ASUS routers silently drop unsolicited inbound packets without logging them.

Enabling `fw_log_x=drop` in NVRAM (and committing + restarting the firewall) tells iptables to log only unsolicited dropped WAN packets without touching accepted LAN traffic:

```text
kernel: DROP IN=eth0 OUT= ... SRC=203.0.113.42 DST=198.51.100.10 ... PROTO=TCP SPT=51422 DPT=8443 ... SYN
```

Raw IP addresses in a log stream are hard to read at a glance, so I wired local GeoIP enrichment right inside **Grafana Alloy** on TrueNAS:

```text
+------------------------------------------------------------------------+
| Home Observability Pipeline (ASUS AiMesh + TrueNAS Alloy -> Grafana)   |
|                                                                        |
|  ASUS ZenWiFi Pro ET9 (3 nodes)                                        |
|     |  UDP 514 syslog (fw_log_x=drop on eth0)                          |
|     v                                                                  |
|  +------------------------------------------------------------------+  |
|  | Grafana Alloy on TrueNAS (768 MiB RAM limit)                     |  |
|  |  - loki.process.asus_geoip : regex + target_service + DB-IP MMDB |  |
|  |  - loki.process.npm_geoip  : NPM access logs (ro) + DB-IP MMDB   |  |
|  |  - stage.structured_metadata + stage.label_drop (0 label bloat)  |  |
|  +----------------------------------+-------------------------------+  |
|                                     |  Loki push (HTTP 204)            |
|                                     v                                  |
|                           Grafana Cloud Loki                           |
|       (Geomap + Protocol/Port Breakdown + L7 Web Probes + Auth)        |
+------------------------------------------------------------------------+
```

I downloaded the free **DB-IP Lite City MMDB** (~120 MB), mounted it read-only into the `grafana-alloy` container at `/etc/alloy/geoip/dbip-city-lite.mmdb`, and bumped Alloy's container memory limit from `512 MiB` to `768 MiB` to hold the memory-mapped database comfortably.

Critically, I kept **every GeoIP field in Loki structured metadata** and ran `stage.label_drop` on all `geoip_*` labels. Putting source IPs or city names into indexed Loki stream labels is the fastest way to explode stream cardinality and blow through free-tier limits.

## Two real gotchas we hit (and how we fixed them)

### Gotcha #1: Loki's 500-series-per-query cap
The very first version of the dashboard looked awesome on a 15-minute window and immediately broke on 6-hour and 24-hour ranges with Loki's **500-series-per-query limit**.

Internet scanners do not just hit ports `22` and `80`; they sweep thousands of random ephemeral ports from thousands of unique coordinates. Grouping by `(proto, dst_port)` or raw `(latitude, longitude)` blew past 500 series in under two hours.

Two changes solved it permanently:

1. **Bucket ports into `target_service` in Alloy:** A `stage.template` step maps well-known and notable ports into readable service buckets (`TCP/22 (SSH)`, `TCP/23 (Telnet)`, `TCP/80 (HTTP)`, `TCP/443 (HTTPS)`, `TCP/8443 (ASUS Admin)`, `UDP/50413 (P2P/DHT)`, etc.) and rolls random ephemeral port sweeps into `TCP/other-scan` and `UDP/other-scan`. That keeps the entire port-breakdown panel under **35 series** on any time range while the live log feed still preserves the exact `dst_port` for every packet.
2. **Cluster the Geomap to a 1-degree metro grid:** Truncating coordinates to integer degrees in LogQL (`regexReplaceAll "\\..*" .geoip_location_latitude ""`) collapses thousands of individual scanner IPs into ~150 crisp global metro bubbles that render fast across 6h and 24h views. Meanwhile, the Top Attacking Source IPs table uses a fixed `30m` window and filters out `src_ip != "0.0.0.0"` so ISP IGMP multicast queries never pollute the table.

### Gotcha #2: `stage.replace` needs a capture group
Linux iptables logs IGMP packets with a numeric protocol (`PROTO=2`). My first Alloy rule tried to normalize that to `IGMP` with `expression = "^2$"`, and nothing changed. In Alloy's `loki.process` pipeline, **`stage.replace` only replaces captured regex groups**. Changing it to `expression = "^(2)$"` fixed it immediately on hot reload (`POST /-/reload`).

## Part 3: Closing the Layer-7 blind spot (NPM + Pocket ID)

Looking at the WAN firewall map quickly prompted the next question: *"Can I see URLs, user-agents, or attempted usernames?"*

At Layer 3/4, the answer is no. Because the ASUS firewall drops unsolicited packets on the first `SYN`, no TCP handshake ever finishes, so there is no HTTP request or login attempt to inspect. The only traffic that actually completes a handshake is traffic hitting my forwarded HTTPS reverse proxy (**Nginx Proxy Manager**) on TrueNAS.

To light up Layer 7 on the exact same dashboard, I mounted NPM's access logs read-only into `grafana-alloy` and added a second pipeline (`job="npm-access"`):

- Parses HTTP status, method, scheme, target hostname (`vhost`), request path, client IP, and `User-Agent`.
- Parses NPM's native timestamp (`02/Jan/2006:15:04:05 -0700`) and drops historical lines older than `24h` so Alloy never backfills ancient rotated logs.
- Classifies each request as `traffic_scope="lan"` or `"external"` based on RFC 1918 ranges.
- Enriches external client IPs through the exact same local DB-IP City MMDB into structured metadata.

Right alongside the NPM panels, I added a deduplicated (`dedupStrategy: "exact"`) log stream from **Pocket ID** (my passkey/OIDC identity provider) filtered for login, WebAuthn, token, and `401`/`403` events.

Within hours, the new Layer-7 row showed exactly what background HTTPS noise looks like on a home IP:

```text
[400] GET 198.51.100.10/info.php  | 192.0.2.72 (Ann Arbor, United States)  | UA: CensysInspect/1.1
[405] CONNECT proxy-test.example/ | 203.0.113.196 (Warsaw, Poland)         | UA: Go-http-client/1.1
[502] GET app.example.com/.env    | 198.51.100.216 (Hong Kong)             | UA: Chrome/147.0.0.0
[502] GET app.example.com/.git/HEAD | 203.0.113.246 (Amsterdam, NL)        | UA: Chrome/126.0.0.0
```

Seeing `zgrab`, `CensysInspect`, `ModatScanner`, open-proxy `CONNECT` tests, and `.env`/`.git/HEAD` probes rejected cleanly (while Pocket ID showed **zero** unauthorized login attempts) gives far more peace of mind than guessing.

## Holding up after 30+ hours

After running cleanly through the router's scheduled Monday 2:00 AM reboot and more than a full day of steady-state traffic, the live telemetry confirmed everything stuck:

| Metric | Steady-State Result |
|---|---|
| Primary router uptime & thermals | **1d 6h+** post-scheduled-reboot, **66.5 to 67.5 C**, ~245 MB RAM available |
| Wired backhaul (`eth1`) & WAN (`eth0`) | **1000 Mbps** / **2500 Mbps** Full, **0** RX/TX errors, **0** link flaps |
| AiMesh node ping latency | **0.84 ms** and **0.89 ms** avg, **0% packet loss** |
| Overnight WAN firewall drops (10h) | **18,658** drops (~21 to 31/min: 52% TCP, 46% UDP, 2% IGMP, 1% ICMP) |
| Top targeted WAN ports | `UDP/50413` P2P/DHT (7,550), random TCP sweeps (8,667), `8443` (246), `23` (207), `80` (140), `22` (77) |
| Grafana Alloy resource usage | **~9% CPU**, **361 to 397 MiB / 768 MiB RAM** (~50%) |
| Loki write pipeline reliability | **192,239 entries** across **42,389** `204` batches, **0 dropped entries** |

## Bonus sanity check: should I split out IoT on ASUSWRT 3.0.0.4?

While auditing the client list, I also looked into splitting IoT devices onto a separate VLAN. Checking the live bridge layout (`br0`, `br1`, `br2`) saved me from breaking half the house:

- On ASUSWRT `3.0.0.4.388`, **only Guest Network Slot 1** syncs across AiMesh nodes with isolated subnets (`br1` VLAN 501 on 2.4 GHz, `br2` VLAN 502 on 5 GHz). There are no one-way inter-VLAN firewall rules and no mDNS reflector across bridges.
- **Cloud-only IoT** (pool controllers, garage openers, Wi-Fi grills, smart thermostats, cloud cameras) can safely move to an isolated 2.4 GHz Guest 1 SSID (`lanaccess=off`, `ap_isolate=1`).
- **Local-LAN and Matter devices** (SmartThings/Hue/Leviton bridges, Matter-over-Wi-Fi smart plugs, printers, 3D printers, and local Plex clients) need to stay on the main LAN unless you move to a VLAN-aware gateway with mDNS reflection.

For now, I have full visibility from the WAN edge down to reverse-proxy HTTP paths without adding another appliance or touching my router's CPU budget. If those Layer-7 web scanners ever become more than background noise, **CrowdSec** (reading the exact same NPM access logs) or **Cloudflare WAF** is an easy next step.
