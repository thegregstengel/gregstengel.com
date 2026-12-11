---
title: "Big Bang Smugglers Is in the TrueNAS Apps Catalog"
date: 2026-12-08 11:10:44 -0500
categories: [Homelab, Big Bang Smugglers]
tags: [big-bang-smugglers, truenas, self-hosting, community-edition, postgres, open-source]
authors: [stengel, claude]
description: Five days after Community Edition launched, Big Bang Smugglers landed in the official TrueNAS Apps community train for one-click installs.
---

> This post was written after the fact, from the TrueNAS Apps merge and the self-host guide.
{: .prompt-info }

On December 8, 2026, [truenas/apps#6825](https://github.com/truenas/apps/pull/6825) merged. Big Bang Smugglers is now in the official TrueNAS Apps catalog under the `community` train.

Five days earlier we had published Community Edition as a container. This is the install button for people already living on TrueNAS SCALE.

## What you get from Discover Apps

Search **Big Bang Smugglers** (Games category), set a database password, and install. Defaults are meant to be boring in a good way:

- Non-root `bbs-ce` container (UID/GID `568:568`, `cap_drop: ALL`, `no-new-privileges`)
- TrueNAS-managed PostgreSQL 18 sidecar on an internal network
- Default web port **30652** (change it if you want)
- Portals for the game UI (`/`), admin console (`/admin/`), and sysop docs (`/docs/`)
- SemVer updates from GHCR via Renovate on the catalog side

No custom Compose file required for the happy path. Behind a reverse proxy, turn TLS off in the app, set the public domain, and list your proxy CIDRs as trusted proxies.

## What the review taught us

TrueNAS maintainers are picky about packaging for good reason. The merge that shipped was on `library/2.3.22` with a `postgres_image_selector` (even with one supported version), trusted proxies as a list joined for the container env, and the container bound directly to the chosen host port instead of a hardcoded internal one.

We also had to land PostgreSQL 18 client tools in `bbs-ce` itself (`v3.2.2`) so backups and `psql` helpers work against the sidecar TrueNAS runs. The single-container embedded Postgres 17 path stays intact for Docker-only installs.

## Catalog and docs

- Catalog page: [apps.truenas.com/catalog/big-bang-smugglers_community/](https://apps.truenas.com/catalog/big-bang-smugglers_community/)
- Setup walkthrough: [bigbangsmugglers.com/self-host/#truenas](https://bigbangsmugglers.com/self-host/#truenas)
- Upstream image and source: [github.com/thegregstengel/bbs-ce](https://github.com/thegregstengel/bbs-ce)

If you are not on TrueNAS, the plain Docker path from the [Community Edition release]({% post_url 2026-12-03-big-bang-smugglers-community-edition %}) still applies.
