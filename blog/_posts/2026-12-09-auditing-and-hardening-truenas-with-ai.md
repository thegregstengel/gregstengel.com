---
title: "Letting AI Audit My TrueNAS Box (And Fixing Everything It Caught)"
date: 2026-12-09 19:30:00 -0500
categories: [Homelab, Security]
tags: [truenas, zfs, ai, security, backups, smb, homelab]
authors: [stengel, gemini]
description: How I gave an AI agent SSH and midclt access to audit my eight-year-old TrueNAS SCALE box, the silent SSD, backup, and SMB guest problems it uncovered, and how we fixed them step by step.
---

My home TrueNAS box has evolved organically since 2018. It started on FreeNAS 11, migrated through TrueNAS SCALE Bluefin, Cobia, Dragonfish, and Electric Eel, and was sitting on **TrueNAS 25.10.1 (Goldeye)** with all pools showing green on the dashboard.

That is the dangerous kind of green. When a homelab NAS runs quietly for years, legacy permissions, stale snapshots, forgotten shares, and aging drives pile up behind the scenes while your mental model of the box drifts out of sync with reality.

So I pointed an AI coding agent at the NAS over SSH with read-only `midclt` commands and asked for an honest review of everything: storage, SMART health, ZFS properties, users, SMB shares, ACLs, apps, backups, and security posture. What came back was humbling, and genuinely saved me from a future pool loss.

## Five uncomfortable truths from the live audit

The value of querying live middleware state (`midclt`, `zpool`, `zfs`, `lsblk`, `docker system df`) instead of relying on my own wiki notes showed up immediately. Five issues stood out right away:

### 1. A ticking time bomb on `app_volume1`
My apps pool (`app_volume1`) ran three 500 GB Samsung 870 EVO SATA SSDs in **RAIDZ1**. I already knew one drive had an active SMART warning (3 uncorrectable errors). What I had not checked was the drive firmware revisions via `lsblk -d -o NAME,MODEL,REV`:

- Two of the three drives in that single-parity RAIDZ1 pool were running firmware **`1B6Q`**, the infamous 2021 Samsung 870 EVO batch known for rapid uncorrectable sector cascades, and their serial numbers were only seven units apart.
- The third drive was a newer **`2B6Q`** revision.
- Worse, I had **zero off-pool backups** of `app_volume1` (my wiki, passkey OIDC identity provider, reverse proxy certs, dashboard configs, and media server databases). If the second `1B6Q` drive threw read errors while resilvering the first, the entire app pool was gone.

### 2. SMB guest access was still wide open
My own homelab notes claimed guest SMB access had been disabled months earlier. Live `midclt call sharing.smb.query` proved otherwise: both my main `nas` share and my primary 18 TB `media_vol1` share still had **`guestok: true`** and **`readonly: false`**, backed by 2018-era `nobody` ownership and `everyone@: FULL_CONTROL` / `MODIFY` ACLs.

Even funnier, running `midclt call smb.status SESSIONS` before changing anything caught my own Windows desktop quietly connecting to both shares as **`nobody`** (guest) because Windows fell back to guest auth before prompting for credentials.

### 3. Irreplaceable personal data had zero snapshots
Digging into directory trees turned up two blind spots in my snapshot coverage:

- Roughly **98 GB of personal video archives** (home movies, GoPro footage, and 360 clips) lived inside the main media dataset alongside terabytes of owned movies and shows. Because the media dataset was intentionally excluded from snapshots, those personal videos had **zero snapshots, zero backups**, and were mounted read-write into media containers.
- My admin home directory (`/mnt/volume1/<user>`), holding scripts, deploy keys, observability configs, and encrypted app secrets, lived directly inside the `volume1` pool root rather than its own ZFS child dataset. My weekly snapshot task only targeted `volume1/dataset_nas`, so my home directory was completely unsnapshotted.

### 4. Roughly 90% of `app_volume1` usage was reclaimable bloat
`app_volume1` showed 288 GiB used at **39% fragmentation**, yet live app data totaled only **~38 GiB**:

| Source on `app_volume1` | Space Consumed |
|---|---|
| Stale app-upgrade ZFS snapshots (June 2024 to Dec 2026) | **~167 GiB** (138 GiB on Plex config alone) |
| Reclaimable Docker bloat (`docker system df`: 202 unused images, 124 unused volumes, build cache) | **70.6 GiB** |
| Abandoned pre-24.10 Kubernetes `ix-applications` dataset | **24.7 GiB** |
| Orphaned dataset from an uninstalled app | **~1 GiB** |

On top of that, **`autotrim` was `off`** on all three SSD pools (`app_volume1`, `vm_volume1`, and `boot-pool`), and 14 old boot environments going back to `22.12.0` were eating 40 GiB of `boot-pool`.

### 5. Security and scheduling paper cuts
- **SSH** still had `passwordauth: true` and `"weak_ciphers": ["AES128-CBC", "NONE"]` enabled (`NONE` permits unencrypted SSH sessions).
- **Web UI** had `ui_httpsredirect: false`, leaving plain HTTP open even though a valid ACME wildcard certificate was configured.
- **Alerting** had an enabled legacy `SNMP Trap` target pointed at `localhost:162` while the SNMP service was stopped.
- **Maintenance collisions:** All four pool scrubs plus the weekly Short SMART cron job fired at the exact same minute (**Sunday `00:00`**), hammering the SAS HBA and PSU simultaneously, and there was **no Long SMART test** scheduled at all.
- **OS updates:** TrueNAS `25.10.8` (patching 1,600+ upstream Linux kernel CVEs) was already 100% downloaded and sitting unapplied.

## Fix order: backup first, touch risky hardware last

Rather than blindly applying changes, we broke the remediation into three deliberate waves and verified every step live.

```text
+-----------------------------------------------------------------------+
| Cross-Pool Local Backup Layout (volume2/backups, ZSTD, no SMB share)  |
|                                                                       |
|  app_volume1 (apps/configs) ----[Repl Task #1, 8w]--> backups/app_vol1|
|  volume1/dataset_nas        --\                                       |
|  volume1/dataset_personal   ---+[Repl Task #2, 8w]--> backups/volume1 |
|  volume1/<user> (dataset)   --/                                       |
|  Postgres + SQLite + Config ----[Logical Dumps]-----> backups/logical |
+-----------------------------------------------------------------------+
```

### Wave 0: A proper backup for `app_volume1`
Before touching a single drive or OS update, we created a dedicated `volume2/backups` dataset (`compression=zstd`, `atime=off`, not shared over SMB) on my coolest, newest pool (4x 12 TB Exos RAIDZ1 with 16+ TB free):

1. **Automated ZFS Replication (Task #1):** Tied directly to the weekly `app_volume1` snapshot task (`replicate: false` so it skips the 167 GiB of stale 2024 upgrade snapshots, excludes dead `ix-applications` and Docker image cache, and retains 8 weeks on `volume2`). Critically, we excluded `mountpoint` and overrode `canmount=off` with `readonly=SET` so replicated `ix-apps` datasets can never accidentally mount over `/mnt/.ix-apps` on reboot. All 181 snapshots (**48.1 GiB**) replicated in 4m30s with **0 ZFS read/write/checksum errors**.
2. **Application-consistent logical dumps:** ZFS snapshots are crash-consistent, which is good, but for databases I wanted belt-and-suspenders safety. We took a custom-format `pg_dump` of my wiki's Postgres database (verified with `pg_restore --list`), extracted clean SQLite copies of my OIDC provider (replaying a 12 MB WAL file) and reverse proxy from an atomic ZFS snapshot with `PRAGMA integrity_check = ok`, and exported the TrueNAS config tarball including `pwenc_secret`.
3. **Ordered enterprise replacements:** While that backup ran, I ordered three used **Intel D3-S4610 960 GB** enterprise SATA SSDs (hardware Power-Loss Protection + ~6,000 TBW mixed-use endurance). Because my 6-bay **ICY DOCK MB326SP-B** hot-swap cage has open bays, we will be able to SMART-check and replace the `1B6Q` drives in-place with zero degraded window, then reclaim the ~260 GiB of bloat once both drives are resilvered.

### Wave 1: Security hardening, one step at a time
We walked through hardening individually so nothing locked me out:

1. **Disabled SMB guest access (`guestok: false`)** across all shares. After clearing the stale Windows guest session and authenticating explicitly with `truenas\<user>` (avoiding Windows silently prepending a Microsoft Account domain), SMB reconnected cleanly.
2. **Hardened SSH:** Set `passwordauth: false` and `weak_ciphers: []`, then immediately tested a fresh Ed25519 SSH connection.
3. **Forced Web UI HTTPS:** Enabled `ui_httpsredirect: true` and verified `:81` returned a `302` to `:8443` over TLS 1.2/1.3.
4. **Verified observability container mounts:** A quick summary check flagged Grafana Alloy's host root mount, but reading the real compose definition confirmed it was already `/:/host/root:ro,rslave`. Good reminder to verify raw configs before changing things.
5. **Cleaned and tested alerts:** Disabled the dead `SNMP Trap` service and ran `midclt call alertservice.test` on the Email service, confirming Gmail OAuth alert delivery still worked (`True`).

### Wave 2: Isolating personal data and fixing 2018 permissions
First, we compared an old, possibly deprecated `dataset_shared` documents dataset (565 files) against my cloud-synced documents folder. **556 of 565** files were exact byte-for-byte matches, while **9 unique files** were missing from cloud storage. We copied all 9 over, verified every single SHA-256 hash, kept a safety copy in `volume2/backups/logical/`, and only then retired the `shared` SMB share and dataset.

Next, we cleaned up the rest of `volume1` and `volume2`:

- Created `volume1/dataset_personal` (`atime=off`, `recordsize=1M`, NFSv4 `restricted`, owned by `<user>`), exposed as a modern `DEFAULT_SHARE` SMB share, and moved all **764 personal video files (104.9 GB)** out of `dataset_media` with `rsync` plus a full Python file-count and byte-total verification before deleting the old copies.
- Converted `/mnt/volume1/<user>` from a plain folder in the pool root into a real child ZFS dataset using a small one-shot script run from TrueNAS System Shell (pausing the two apps that mount it for ~15 seconds, swapping via `zfs rename`, and resetting `/mnt/volume1` pool root back to clean `root:root 755`).
- Added weekly snapshot tasks for `dataset_personal` and `<user>` and wired them plus `dataset_nas` into **Replication Task #2** (`volume2/backups/volume1`, 109 GiB, 8-week retention, `readonly=on`, `canmount=off`).
- Enabled **SMB Recycle Bin** on `nas`, tightened `dataset_nas` to single-user NFSv4 `restricted` (removing `nobody:root` and `everyone@`), and standardized both `volume1/dataset_media` and `volume2/dataset_media` to matching **NFSv4 `restricted`** ACLs (`apps:apps` + admin Full Control, verified with live container read/write checks).

### Wave 3: ZFS tuning, staggered schedules, and `25.10.8`
With backups and permissions sorted, the final maintenance pass took just a few minutes:

- **Staggered scrubs & SMART:** Moved Short SMART to Monday `03:00`, added a monthly Long SMART cron on the 15th at `03:00`, and spread the four pool scrubs across Tuesday (`app_volume1`, `vm_volume1`), Wednesday (`volume1`), and Friday (`volume2`), completely clear of Sunday `02:00` snapshots and replication.
- **ZFS tuning:** Enabled `autotrim=on` on all three SSD pools (`app_volume1`, `vm_volume1`, and `boot-pool`), turned `atime=off` across all of `volume1`, set `recordsize=1M` on both media datasets, and confirmed via `zdb -C volume1 | grep ashift` that my 2018 pool had properly initialized at `ashift: 12`.
- **Boot environment cleanup:** Destroyed 14 legacy boot environments (`22.12.0` through `25.04.0`), dropping `boot-pool` usage from **48.2 GiB (10%) down to 8.82 GiB (1%)**.
- **Applied TrueNAS `25.10.8`:** Upgraded cleanly from `25.10.1` with a quick post-reboot check confirming all 5 pools `ONLINE`, all 17 active apps `RUNNING`, and zero new alerts.

## Before and after

| Area | Before Audit | After Remediation |
|---|---|---|
| `app_volume1` risk | Dual `1B6Q` SSDs, 0 backups | Automated 8-week ZFS replica on `volume2` + logical DB dumps; 3x Intel S4610 ordered |
| Personal videos (~98 GB) | Mixed in RW media dataset, 0 snapshots | Isolated `dataset_personal`, weekly snapshots + `volume2` replication |
| SMB & SSH | `guestok: true`, `nobody`/`777`, SSH `NONE` cipher + password auth | `guestok: false`, clean NFSv4 ACLs, Recycle Bin ON, SSH key-only + strong ciphers |
| Scrubs & SMART | All 4 scrubs + SMART colliding Sun `00:00`, no Long SMART | Staggered Mon/Tue/Wed/Fri + monthly Long SMART |
| SSD & boot hygiene | `autotrim=off`, 17 boot envs (`48.2 GiB`) | `autotrim=on` on all 3 SSD pools, 3 boot envs (`8.82 GiB`) |
| TrueNAS OS | `25.10.1` | `25.10.8` |

Two longer-term gaps are still on my wishlist: a USB UPS wired into NUT and an encrypted offsite Cloud Sync target (like Backblaze B2) for the ~160 GB of irreplaceable personal and app data so I have true 3-2-1 coverage.

Even without buying a single piece of hardware yet, letting an AI agent interrogate live TrueNAS state and walk through fixes one verified step at a time cleared out seven years of accumulated homelab cruft in a single evening. Next up, I turned the exact same microscope on Plex itself.
