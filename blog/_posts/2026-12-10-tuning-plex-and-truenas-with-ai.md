---
title: "Deep-Tuning Plex on TrueNAS With AI: RAM Transcoding, SQLite Surgery, and TCP BBR"
date: 2026-12-10 22:30:00 -0500
categories: [Homelab, AI]
tags: [plex, truenas, zfs, nvidia, sqlite, networking, bbr, homelab]
authors: [stengel, gemini]
description: How an AI-assisted deep dive into Plex Preferences.xml, SQLite WAL bloat, TrueNAS container mounts, ZFS recordsize, and Linux TCP BBR turned an eight-year-old Plex install into a zero-SSD-wear streaming server.
---

Right after finishing a full audit and hardening pass on my TrueNAS box, I wanted to go one layer deeper and put Plex itself under the microscope.

Like most long-running homelab installs, my Plex server had been upgraded in place since 2018 (its `OldestPreviousVersion` still read `1.13.6`). It worked fine, hardware transcoding on my NVIDIA RTX 3050 was already wired up, and nothing was obviously broken. Still, I asked my AI agent to inspect the live stack from top to bottom: `Preferences.xml` (redacting tokens), SQLite database sizes, TrueNAS app container limits, ZFS dataset properties, GPU load, and Linux network sysctls.

Instead of generic checklist advice, inspecting live state turned up real bottlenecks and two sneaky misconfigurations I would never have noticed from the Plex dashboard alone.

## What the live inspection uncovered

### 1. SQLite cache starvation and 780 MB of WAL bloat
Looking inside `Plug-in Support/Databases/` explained why large library views and home-screen loads occasionally felt sluggish:

- `com.plexapp.plugins.library.db` was **311 MB**, sitting next to a **316 MB `-wal`** file.
- `com.plexapp.plugins.library.blobs.db` was **452 MB**, sitting next to a **463 MB `-wal`** file.
- In `Preferences.xml`, **`DatabaseCacheSize` was unset**, meaning Plex was running on its tiny **40 MB default SQLite page cache** for ~760 MB of databases that had accumulated eight years of schema migrations.

### 2. SSD-burning transcode storage and tight container caps
The TrueNAS Plex app configuration had three quiet resource constraints:

- **`storage.transcode`** pointed at an `ix_volume` on my SSD apps pool (`app_volume1`). Every active video or audio transcode was continuously writing and deleting HLS segments on SSDs I was already preparing to replace.
- **`resources.limits`** capped Plex at **2 CPUs** (on a 12-core / 24-thread Ryzen 9 5900X) and **4 GB RAM** (on a 64 GB host). Even with an RTX 3050 handling video decode and encode, Plex still relies on CPU for audio transcoding, subtitle burn-in, intro and credits detection, and library scans.
- **`network.host_network`** was set to `false` (Docker bridge NAT), adding unnecessary NAT overhead on high-bitrate streams and masking the host's real LAN IP.

### 3. Three sneaky `Preferences.xml` landmines
Reading the live XML attributes caught three settings that had either aged poorly or created real risk:

1. **`autoEmptyTrash = 1`:** On a NAS or Docker host, automatic trash emptying is a trap. If a storage pool ever mounts a few seconds late after a reboot, Plex scans an empty folder and wipes watched states, collections, and custom posters across terabytes of owned media.
2. **`allowedNetworks = 172.16.0.0/12, 10.0.0.0/8, 192.168.0.0/16`:** This is Plex's unauthenticated admin bypass list (separate from `LanNetworksBandwidth`). Including `172.16.0.0/12` (Docker bridge networks, where a reverse proxy runs) and `192.168.0.0/16` lets traffic from those subnets hit Plex as server admin with no login.
3. **`WanTotalMaxUploadRate = 40000` (40 Mbps):** A leftover cap from an older internet plan. Back-to-back speed tests showed **191 to 200+ Mbps** of real upload bandwidth, meaning Plex had been artificially throttling remote streams into transcoding at 40 Mbps. On top of that, `TranscoderQuality = 3` ("Make my CPU hurt") was forcing the heaviest CPU preset.

### 4. Host-level storage and TCP defaults
Two TrueNAS host knobs were leaving performance on the table:

- **TCP congestion control** defaulted to `cubic` with `fq_codel`, even though TrueNAS 25.10 already ships `tcp_bbr.ko` in the kernel. Over WAN or cellular connections with occasional packet loss, `cubic` halves throughput on a dropped packet while **TCP BBR** models bottleneck bandwidth and keeps remote streams smooth.
- **ZFS `recordsize`** on `app_volume1/ix-apps/app_mounts/truenas-plex/config` was still the default **`128K`**, causing heavy write amplification whenever SQLite modified 4 KB or 8 KB database pages.

## Applying the full-stack tune (and two gotchas we caught live)

```text
+-----------------------------------------------------------------------+
| Tuned Plex Stack on TrueNAS 25.10 (Ryzen 9 5900X, 64 GB, RTX 3050)    |
|                                                                       |
|  Clients (LAN + Remote)                                               |
|     |  Host Networking (:32400) + Linux TCP BBR (fq + bbr)            |
|     v                                                                 |
|  +-----------------------------------------------------------------+  |
|  | Plex Container (8 CPUs, 16 GiB RAM, RTX 3050 NVENC + HDR TM)    |  |
|  |  - /transcode  -> 10 GiB RAM tmpfs (0 B/s SSD writes)           |  |
|  |  - SQLite DBs  -> 1 GiB RAM cache, vacuumed via Plex SQLite     |  |
|  |  - Config ZFS  -> recordsize=16K, autotrim=on                   |  |
|  |  - Media ZFS   -> recordsize=1M, atime=off, NFSv4 ACLs          |  |
|  +-----------------------------------------------------------------+  |
+-----------------------------------------------------------------------+
```

### Step 1: Persistent TCP BBR on TrueNAS
Adding two TrueNAS `SYSCTL` tunables enabled BBR cleanly and persisted it across reboots (TrueNAS automatically loads `tcp_bbr.ko` when the tunable runs):

```bash
midclt call tunable.create '{"var":"net.core.default_qdisc","value":"fq","type":"SYSCTL","enabled":true}'
midclt call tunable.create '{"var":"net.ipv4.tcp_congestion_control","value":"bbr","type":"SYSCTL","enabled":true}'
```

### Step 2: Safe SQLite surgery with Plex's own binary
Before touching the database or `Preferences.xml`, we took a ZFS snapshot of the Plex config dataset, stopped the Plex app, and backed up `Preferences.xml`.

One critical detail for anyone compacting Plex databases: **do not run standard system `sqlite3` `VACUUM` on `com.plexapp.plugins.library.db`**. Plex uses custom SQLite collations (like `naturalsort`) that stock `sqlite3` does not recognize. Instead, we ran Plex's own built-in **`/usr/lib/plexmediaserver/Plex SQLite`** binary inside a one-shot `--rm --user 568:568` container using the exact same Plex image:

```bash
"/usr/lib/plexmediaserver/Plex SQLite" \
  "/config/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db" \
  "PRAGMA wal_checkpoint(TRUNCATE); VACUUM; PRAGMA optimize; PRAGMA integrity_check;"
```

Running that against both `library.db` and `blobs.db` took under a minute, returned `ok` on both integrity checks, and eliminated **~780 MB of stale WAL bloat**.

While Plex was stopped, we updated `Preferences.xml`:

| Key | Before | After | Why |
|---|---|---|---|
| `DatabaseCacheSize` | Unset (40 MB) | `1024` | Holds both hot DBs in RAM |
| `WanTotalMaxUploadRate` | `40000` (40 Mbps) | `160000` (160 Mbps) | ~80% of 191 to 200+ Mbps real upload |
| `TranscoderQuality` | `3` | `0` (Automatic) | Fastest stream start, lower CPU penalty |
| `TranscoderThrottleBuffer` | Unset (60 s) | `240` (4 min) | Lets RTX 3050 burst-transcode into RAM and idle |
| `autoEmptyTrash` | `1` | `0` | Protects metadata if a pool mounts late |
| `allowedNetworks` | RFC1918 + Docker | Cleared | Removes unauthenticated admin bypass (kept `LanNetworksBandwidth`) |

### Step 3: Container upgrades (and Gotcha #1: `temporary` vs `tmpfs`)
Next, we updated `truenas-plex` via `midclt call -j app.update` to give it **8 CPUs**, **16 GiB RAM** (plenty of room for Plex, a 1 GiB DB cache, and RAM transcode buffers without OOM risk), and **`host_network: true`**. I kept the owned media mounts read-write since I occasionally delete watched items directly from the Plex UI.

Here is where verifying inside the live container paid off immediately. I initially switched `storage.transcode` to TrueNAS's `"type": "temporary"`, assuming it meant RAM. Running `df -h /transcode` inside the container right after startup caught the mistake:

```text
Filesystem                  Size  Used Avail Use% Mounted on
app_volume1/ix-apps/docker  661G   57G  604G   9% /transcode
```

In TrueNAS SCALE's app chart, **`temporary` creates an anonymous disk-backed Docker volume**, while **`tmpfs`** creates the actual RAM filesystem. Checking the chart schema confirmed `tmpfs_config.size` takes MiB, so we updated `storage.transcode` to `{"type": "tmpfs", "tmpfs_config": {"size": 10240}}` (10 GiB) and re-verified:

```text
Filesystem             Size  Used Avail Use% Mounted on
tmpfs                   10G     0   10G   0% /transcode
```

### Step 4: Gotcha #2 (TLS Required vs local HTTP bookmarks)
During the first pass, we also flipped `secureConnections` from `1` (Preferred) to `0` (Required). Ten minutes later, my local `http://plex.example.lan:32400/web` dashboard bookmark stopped loading because Plex refused plain HTTP on port `32400`. Flipping `secureConnections` back to `1` (Preferred) restored local HTTP access immediately while keeping HTTPS working for remote and modern clients.

Finally, in TrueNAS System Shell (since `pool.dataset.update` intentionally hides internal `ix-apps` datasets), I set `zfs set recordsize=16K` on `app_volume1/ix-apps/app_mounts/truenas-plex/config` and my other database-heavy app datasets, and double-checked in the Plex UI that **Hardware video encoding** and **HDR tone mapping** were enabled.

## Stress-testing the tuned stack

With everything back online, I spun up multiple concurrent Plex streams (including **2 simultaneous hardware transcodes**) while **2 Tdarr NVENC GPU workers** were already running on the same RTX 3050, and pulled live host telemetry:

| Metric | Live Result Under Load |
|---|---|
| Active Plex transcode sessions | **2** buffered in RAM (`1.5 GiB / 10 GiB` `tmpfs`) |
| `app_volume1` SSD I/O (`zpool iostat`) | **`0 B/s` read / `0 B/s` write** |
| Plex container CPU & RAM | **20.1%** (of 8 CPUs), **1.68 GiB / 16 GiB** RAM |
| Host load average | **1.02** across 24 threads |
| RTX 3050 GPU (Plex + 2x Tdarr) | **63 C**, **53 W**, **808 MiB / 8 GiB** VRAM (`Plex Transcoder` 163 MiB + 2x `tdarr-ffmpeg` 312 MiB) |
| Active TCP congestion control (`ss -ti`) | **`bbr`** on every LAN and remote stream (1.02 Gbps pacing on wired LAN, 0 retransmits) |

## What actually mattered most

Three lessons stood out from this pass:

1. **Always verify inside the container.** Checking `df -h /transcode` caught the TrueNAS `temporary` vs `tmpfs` trap in ten seconds, and `ss -ti` confirmed BBR was actually active on live sockets.
2. **Treat Plex as a full stack, not one settings screen.** The biggest real-world jump came from combining all four layers: 1 GiB SQLite cache + vacuumed WALs for instant UI browsing, 10 GiB RAM `tmpfs` + 8 CPUs for zero-SSD-wear transcoding, 160 Mbps WAN upload + TCP BBR for remote Direct Play, and `16K` ZFS blocks underneath.
3. **Never skip pre-change snapshots.** Taking a quick ZFS snapshot and backing up `Preferences.xml` made stopping Plex, running `Plex SQLite`, and rolling back the one `secureConnections` tweak completely stress-free.
