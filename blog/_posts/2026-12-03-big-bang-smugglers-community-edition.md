---
title: "Big Bang Smugglers Community Edition Is Out"
date: 2026-12-03 14:34:01 -0500
categories: [Game Dev, Big Bang Smugglers]
tags: [big-bang-smugglers, community-edition, self-hosting, docker, open-source, agpl]
authors: [stengel, claude]
description: Big Bang Smugglers Community Edition ships as a single multi-arch container under AGPL-3.0, so you can run your own galaxy without our cloud.
---

> This post was written after the fact, from the release notes and the public CE docs.
{: .prompt-info }

On December 3, 2026, Big Bang Smugglers Community Edition went public as **v3.2.0**.

Same turn-based space trading and combat game. Different hosting story: you run the server.

## What shipped

Community Edition is one Docker image with the pieces you need to host a private galaxy:

- PostgreSQL 17 embedded (or point it at an external Postgres 17/18)
- Fastify / tRPC / WebSocket game API
- 4-hour world-tick worker
- Caddy reverse proxy, with optional automatic HTTPS
- Web client, sysop admin console at `/admin/`, and offline docs at `/docs/`
- Built-in local accounts and a first-run setup wizard
- Scheduled backups

Multi-arch images land on GitHub Container Registry for `linux/amd64` and `linux/arm64`:

```bash
docker pull ghcr.io/thegregstengel/bbs-ce:3.2.0
```

Source, license (GNU AGPL-3.0), and later patch tags live at [github.com/thegregstengel/bbs-ce](https://github.com/thegregstengel/bbs-ce).

## Why a Community Edition

The official galaxy at [bigbangsmugglers.com](https://bigbangsmugglers.com) is still the easy path: web, Android, seasons, no ops.

CE is for people who want their own box. Homelab, club night, LAN party, a private season with friends. No Firebase, no App Check wall, no cloud account required. First account through the wizard owns the server.

## How we keep it clean

CE is exported from the main monorepo with a privacy gate. Official hosts, package IDs, and other hosted-only bits stay out of the public tree unless a template deliberately allow-lists them. The image you pull is the same stack we run acceptance walks against, not a half-finished fork.

## Where to start

- Install and ops guide: [bigbangsmugglers.com/self-host/](https://bigbangsmugglers.com/self-host/)
- Releases: [github.com/thegregstengel/bbs-ce/releases](https://github.com/thegregstengel/bbs-ce/releases)

Prefer the hosted game? Jump in at [play.bigbangsmugglers.com](https://play.bigbangsmugglers.com).

Big Bang Smugglers is an independent game, inspired by the classic BBS door game *Trade Wars*. *Trade Wars 2002* is copyright © John Pritchett. *Trade Wars*™ is a trademark of John Pritchett. Big Bang Smugglers is not affiliated with or endorsed by John Pritchett.
