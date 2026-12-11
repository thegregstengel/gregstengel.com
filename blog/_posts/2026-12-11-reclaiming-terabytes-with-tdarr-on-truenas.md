---
title: "Reclaiming Terabytes on TrueNAS With Tdarr (Without Breaking Plex or Atmos)"
date: 2026-12-11 15:30:00 -0500
categories: [Homelab, Storage]
tags: [truenas, tdarr, plex, nvidia, hevc, grafana, prometheus, zfs, homelab]
authors: [stengel, claude]
description: How I deployed Tdarr on TrueNAS with an RTX 3050, built an Atmos-safe NVENC HEVC flow with runtime guardrails, and reclaimed 3.3 TB in five days while proving zero Plex contention in Grafana.
---

My primary media pool on TrueNAS was sitting at 76% full with just under 6 TB left, and I really did not feel like buying another stack of spinning drives if I didn't have to.

Before shopping for disks, I queried my Plex library database to see what was actually eating all that space. Out of roughly 36.8 TB of media, **92% (33.9 TB) was still high-bitrate H.264** averaging 8.5 to 10 Mbps. Meanwhile, existing 1080p HEVC files in the same library averaged 3.0 to 4.4 Mbps and looked just as sharp on the living-room TV.

Every modern client in my house already Direct Plays HEVC. I already had an NVIDIA RTX 3050 sitting in the TrueNAS box for Plex hardware transcoding. Most of the day, that GPU was just idling.

So I deployed **Tdarr** to let the RTX 3050 chew through the library automatically. Five days later, it has already reclaimed **3.32 TB** across **491 completed files**, dropped my primary pool from **76% down to 65% used**, and kept Plex playback smooth even during peak evening streams.

## Auditing playback clients before touching a single file

It is easy to ruin a good media library by blindly throwing files at a transcoder. Before encoding anything, I audited my Tautulli playback history and Plex audio streams to make sure the output format would actually improve Direct Play rather than force Plex to transcode everything back at playback time.

Three things stood out immediately:

- **HEVC Direct Play is universal here:** Our primary living-room TVs and streaming sticks Direct Play both 8-bit and 10-bit HEVC cleanly.
- **Dolby Atmos needed explicit protection:** The library had hundreds of `EAC3 5.1` Dolby Atmos (JOC) streams (supported natively over ARC/eARC on both our smart TVs and streaming sticks) plus `TrueHD` Atmos streams (passed through on the newer streaming sticks). Any audio step that blindly re-encoded surround tracks would wipe out Atmos metadata.
- **Legacy DTS and bloated H.264 were causing most transcodes:** Older `DTS` tracks and 10+ Mbps H.264 files were the top reasons clients had to transcode in the first place.

That gave me clear design goals: keep 4K and HDR masters completely untouched, convert standard 1080p/720p H.264 to clean NVENC HEVC, preserve existing `EAC3` Atmos and `TrueHD` Atmos tracks, and ensure an English `EAC3` track exists for smooth Direct Play everywhere.

## Storage and GPU layout on TrueNAS

One easy trap when running Tdarr on TrueNAS is pointing its `/temp` transcode scratch folder at your main apps SSD pool. My apps pool runs RAIDZ1 SSDs with recursive weekly ZFS snapshots. Writing tens of terabytes of temporary video chunks there would hammer SSD endurance and bloat snapshots for no reason.

Instead, I carved out a dedicated ZFS dataset on a spare 250 GB SSD pool with no snapshot tasks and tuned it specifically for large sequential video scratch I/O:

- `atime=off`
- `compression=off` (video frames are already compressed)
- `recordsize=1M`

The RTX 3050 (8 GB VRAM) is passed through to both Plex and Tdarr concurrently. NVIDIA's modern drivers allow up to 8 simultaneous NVENC sessions and time-slice them cleanly across containers:

```text
+-----------------------------------------------------------------------+
| TrueNAS (Ryzen 9 5900X, 62 GiB RAM, RTX 3050 8 GB)                    |
|                                                                       |
|  +----------------------+          +-------------------------------+  |
|  | Tdarr (2 GPU workers)| -- /temp | Spare SSD ZFS dataset         |  |
|  |  hevc_nvenc (QP 24)  | -------> | (no snapshots, recordsize=1M) |  |
|  +----------+-----------+          +-------------------------------+  |
|             |                                                         |
|             | shared RTX 3050 NVENC + ZFS media pools                 |
|             v                                                         |
|  +----------------------+          +-------------------------------+  |
|  | Plex Media Server    | <------> | Grafana Alloy + 2 sidecars    |  |
|  | + Tautulli           |  metrics |  tdarr-exporter (SQLite RO)   |  |
|  +----------------------+          |  media-gpu-exporter (NVENC +  |  |
|                                    |    live Plex stream stats)    |  |
|                                    +---------------+---------------+  |
+----------------------------------------------------|------------------+
                                                     v
                                              Grafana Cloud
                                   (Space Savings + Contention Monitor)
```

## Designing the flow (and the guardrail that paid off)

I built a custom Tdarr Flow rather than stacking legacy plugins so every branch was explicit and easy to reason about:

1. **Protect 4K and HDR:** Separate 4K library folders are excluded from Tdarr completely. As a second layer of defense, every Tdarr library skips `4KUHD`, and the flow itself exits immediately on HDR / Dolby Vision content (`checkHdr`).
2. **Non-HEVC video encode:** Transcode with `hevc_nvenc` (`-hwaccel cuda`, `-qp 24`, `-preset p6`).
3. **Atmos-safe audio and cleanup:** Ensure an English `EAC3` stream (up to 6 channels without upmixing stereo, and without touching existing `EAC3` Atmos or `TrueHD` Atmos tracks), trim extraneous non-English subtitle tracks (which also prevents a known smart-TV quirk where MKVs with dozens of subtitle tracks trigger unnecessary remuxes), reorder audio streams cleanly, and remux to `.mkv`.
4. **Already-HEVC branch:** Skip video encoding completely and run only the audio, subtitle, and container cleanup.
5. **Queue order:** Sort libraries with priority enabled and **`sortSizeLargest`** (largest files first). Front-loading the heaviest files recovers terabytes in the first few days instead of spending weeks grinding through tiny files first.

### Why file-size ratio alone is not enough

Initially, I guarded `Replace Original File` with a `15% - 98%` file-size ratio check (`compareFileSizeRatio`). On the very first night, one clean 91-minute high-bitrate file with lossless stereo audio legitimately compressed down to 1.90 GB, which was `12.0%` of its original size. The guardrail rejected a completely healthy encode.

Thinking through it, a file-size percentage by itself is a blunt instrument:

- It throws false alarms on huge source files that legitimately shrink by 88%.
- Worse, if an encode somehow truncated halfway through and landed at 45% of the original size, a `15%` size floor would happily replace your original with half a movie.

The real fix was adding Tdarr's **`compareFileDurationRatio`** plugin right before `Replace Original File`, requiring the output runtime to stay within **`98% - 102%`** of the original, paired with a **`8% - 98%`** size check.

Within 48 hours, that duration guardrail proved its worth. A file with a quirky container header encoded with FFmpeg exit code `0` and passed the size check, but its output runtime came out to `84.1%` of what the source container reported. Tdarr aborted immediately and left the original untouched.

## Skipping the paywall: DIY Grafana analytics and contention monitoring

Tdarr's built-in analytics charts live behind Tdarr Pro. More importantly, I didn't want to guess whether running **2 parallel GPU workers 24/7** would cause buffering during evening Plex prime time. I wanted hard telemetry.

Because I already run Grafana Alloy on TrueNAS as a custom compose app, I added two tiny read-only Python Prometheus exporter sidecars (~128 MB RAM limit each):

- **`tdarr-exporter`**: Opens Tdarr's SQLite database strictly read-only (`mode=ro`, `PRAGMA query_only = ON`) and exposes total and per-library space saved, queue depths, active worker counts, job outcomes, and codec/container/resolution breakdowns.
- **`media-gpu-exporter`**: Runs `nvidia-smi` and `nvidia-smi pmon` (with `pid: host` so it can attribute GPU sessions to `tdarr` vs `plex`), alongside live Tautulli session counts, Direct Play vs Transcode splits, buffering state, and **minimum active Plex transcode speed**.

From those ~50 total Prometheus series, I built two dashboards in Grafana Cloud:

1. **Tdarr Transcoding & Space Savings:** Tracks cumulative space reclaimed, hourly savings rate, library completion, codec migration progress, and ZFS pool free space.
2. **Plex & Tdarr Contention Monitor:** Overlays live Plex streams, hardware transcode count, buffering state, and minimum Plex transcode speed (`< 1.0x` means Plex is falling behind real time) right on top of per-app RTX 3050 NVENC/NVDEC share, GPU temperature, CPU I/O wait, and host disk throughput.

## Five days in: real numbers

Here is where the pipeline stands after its first **4.8 days (116 hours)** of running 24/7 with 2 parallel NVENC GPU workers:

| Metric | Result |
|---|---|
| Elapsed runtime | 4.8 days (116 hours) |
| Completed files | 491 |
| Total space reclaimed | **3.32 TB** (`3,321 GB`) |
| Average saved per file | **6.76 GB** (largest single file: **13.71 GB**) |
| Primary ZFS pool usage | **76% -> 65%** (`5.99 TB` -> **`9.3 TB` free**) |
| Scratch SSD cache usage | **1%** (`1.3 GB / 223 GB`) |
| RTX 3050 thermals & power | **61 to 63 C**, **~50 W**, ~640 MiB / 8 GiB VRAM |
| Host CPU usage during encode | **~1.2%** of Ryzen 9 5900X (98% idle, 0% I/O wait) |
| Active errored files | **0** |

The contention dashboard also caught a real evening stress test: **3 concurrent Plex streams (including 2 simultaneous hardware transcodes)** running right alongside **both Tdarr GPU workers** (4 concurrent NVENC sessions on the RTX 3050). During that overlap, Plex transcode speed averaged **`2.59x` real-time**, never dipped below **`1.0x`**, and the GPU peaked at just **63 C**.

Even a TrueNAS OS and NVIDIA driver upgrade mid-week went smoothly: Tdarr came back up, passed its NVENC self-tests on the new driver, and picked up right where it left off.

## Where it goes from here

Sorting largest-first means the steepest space gains happen up front, and based on total remaining non-HEVC runtime across movies and TV libraries, the full backlog should finish quietly over the next five to six weeks. Once the backlog clears, hourly folder scans will catch new additions automatically.

For zero new hardware cost and about 50 watts on a GPU that was mostly sitting idle anyway, getting 3.3 TB back in under five days (with full visibility into Plex playback health the entire time) has been one of the highest-return upgrades I have made to the NAS.
