# ADR-0019: Beta server, map tiles, domain and email at netcup

- **Status:** Accepted, as amended by "Outcome" below (2026-12-20)
- **Date:** 2026-12-01
- **Deciders:** @balditommaso, @lorenzopieri99
- **Tracking:** aret-app/aret-docs#36
- **Related:** ADR-0005 (tile hosting, amended by this ADR), ADR-0012 (EU hosting region),
  spec §9 (deployment) and §10 (GDPR)

## Context
Three things are missing before a public beta:

1. **Tiles beyond the pilot region.** Cloudflare Pages (ADR-0005) allows 20,000 files of at most 25 MB.
   The pilot region uses ~14,700 (basemap, routes and the new hillshade tiles). All of Italy would be
   ~520,000 basemap tiles and **~6–10 GB** in all (basemap 3–4 GB, terrain ~2 GB, routes ~0.5 GB,
   contours later 1–2 GB), estimated from the pilot build. That doesn't fit Pages in any form.
   ADR-0005's fallback, PMTiles on Cloudflare R2, needs a payment card even on the free tier.
   Storage is cheap everywhere; **download traffic is the cost**: on AWS S3, ~$0.09 per GB, so 1,000
   users each downloading a 500 MB offline area would cost ~$45 every month.
2. **A server for the backend** (spec §9, stage 1: one VM running the Compose stack), in the EU for
   GDPR (ADR-0012), including the routing engine for planned routes (Valhalla, ADR-0006).
3. **A domain and email.** The app and the API need an address with TLS; Kratos needs to send
   verification and recovery emails (today they go to Mailpit, locally); the privacy policy needs a
   real contact address (`privacy@…`); the team needs `hello@`/`support@`.

Constraints: **at most €10 a month** in all, **no payment card** (bank transfer or SEPA are fine), EU only.

Measured on the local stack (2026-12-01): the whole backend, Valhalla included, uses **~660 MB** of
memory while serving (Valhalla 128 MB, Postgres 234 MB). What needs a lot of memory is **building**
Valhalla's routing graph, which reads the whole OSM extract: ~550 MB for 2 minutes for the pilot region,
several GB for all of Italy (not measured yet). That happens once a week and doesn't have to happen on
the server.

## Options considered
**Tiles and server**
1. **Cloudflare R2 + PMTiles**: no traffic fees, 10 GB free; needs a card. Tiles only, no server.
2. **AWS S3 (or similar object storage)**: cheap storage, expensive traffic; tiles only.
3. **One netcup VPS** (EU data centre, chosen when ordering): tiles and backend on the same machine,
   traffic included, pay by bank transfer, SEPA or PayPal. Prices incl. VAT, 2026-12-01:
   - **VPS Lite 1 G12.5s: 2 vCore x86, 4 GB RAM, 80 GB SSD, €5.86/month** (6-month term);
   - VPS Lite 2: 4 vCore, 8 GB, 160 GB, €9.50/month (3-month term);
   - VPS 500 ARM G12.5: 2 vCore, 4 GB, 64 GB NVMe, €8.26/month (12-month term);
   - VPS 1000 ARM: 4 vCore, 8 GB, 128 GB, €14.50/month.

   "Lite" plans share CPU more than the regular ones. Block storage up to 4 TB (Lite) at ~€0.012/GB.
   Our images are multi-arch (amd64 + arm64), so x86 and ARM plans both work.
4. **Oracle Cloud Always Free** (EU regions): free, but sign-up asks for a card, and free instances can
   be reclaimed.
5. **Stay on Pages** and split the country over several Pages projects: free, but fragile (many
   deployments, many URLs) and still no server for the backend.

**Domain and email**
1. **netcup Webhosting 1000**: **€2.69/month** (12-month term), **includes one domain** (.com, or .de,
   .eu, .org, .net …), **100 email addresses**, webmail, SPF/DKIM-capable DNS, SMTP sending up to
   **750 emails a day** per domain (250 an hour). Same provider and invoice as the server.
2. **Mail server on our VPS**: free, but deliverability (IP reputation, blocklists) and upkeep are a
   real burden for two people.
3. **Free tiers of transactional email services** (for Kratos only): good deliverability, but another
   account, and mailboxes for people are still needed.
4. **Registrar elsewhere** (e.g. for `.it` or `.app`): possible with any of the above; costs extra per year.

## Decision (proposed)
1. **Keep Cloudflare Pages while the tiles fit** (the pilot region today). It's free and fast.
2. **When we outgrow it, or at the start of the beta, move tiles to a netcup VPS**, the same machine
   that runs the backend (spec §9 stage 1). Tiles become one **PMTiles** file per layer (basemap,
   routes, terrain), served by a small tile server that keeps today's `{z}/{x}/{y}` URLs, so the app
   doesn't change. **Cloudflare's free proxy** sits in front: it caches tiles close to users, keeps most
   traffic off the VPS and hides its address. **Server: VPS Lite 1** (4 GB, 80 GB, €5.86/month), which
   also runs the backend and Valhalla; move to VPS Lite 2 (8 GB) if it gets tight.
3. **Builds stay on GitHub Actions** (free) and copy the finished files to the VPS, so the server only
   serves and never needs build memory:
   - the map tiles and catalogue, weekly, as today;
   - **Valhalla's routing graph**, weekly, built in the runner from the same OSM extract (all of Italy's
     build memory to be measured on the first run; a free runner has 16 GB);
   - the **terrain tiles** once (TINITALY for Italy is ~18 GB, more than a runner's disk), on a laptop,
     and only again when the elevation model changes.
4. **Keep Valhalla lean on the server:** no Valhalla elevation data (301 MB for the pilot region, a few
   GB for Italy): we compute elevation from TINITALY ourselves, so Valhalla only loses its hill weighting
   when choosing between routes. Cap its tile cache at a few hundred MB.
5. **Domain and email: netcup Webhosting 1000** for the domain and the mailboxes (`hello@`,
   `support@`, `privacy@`, `noreply@`). Kratos sends verification and recovery emails through its SMTP,
   with SPF, DKIM and DMARC set up. If we approach 750 emails a day, move only the transactional emails
   to an EU provider. DNS is managed at Cloudflare (free) so the proxy works.
6. **The name** is chosen in this PR's discussion: candidates `aret.app`, `aret.it`, `aretapp.com`,
   `getaret.com` (check availability and that no hiking/outdoor brand already uses "Aret" first).

**This amends ADR-0005:** "PMTiles on R2 when we outgrow Pages" becomes "PMTiles on our netcup server
behind Cloudflare's free proxy". **It also answers ADR-0012**: hosting in the EU (pick an EU data centre when
ordering, and sign netcup's data processing agreement).

## Outcome (2026-12-20)
What was built differs from the proposal on tiles and deploys. Where they disagree, this section wins.

- **Server:** one netcup VPS, 2 vCPU, 4 GB, 80 GB, Debian 13, in the EU. netcup's data processing
  agreement was signed on 2026-12-19. It runs the whole Compose stack, including Valhalla (profile
  `routing`). Setup and hardening: aret-infra `server/harden.sh`. Firewall: only SSH is open, with keys
  only.
- **Network:** a **Cloudflare Tunnel** (`aret-production`, Zero Trust free). `api.aret.dev` → the
  gateway; `status.aret.dev` → Beszel behind Cloudflare Access. The server has no open HTTP port, so it
  needs no Caddy TLS on the internet.
- **Tiles and data: Cloudflare Pages is no longer used.** Basemap, routes, relief, the catalogue and
  Valhalla's graph for all of Italy are built on GitHub Actions in aret-maps, as **GitHub Releases**.
  The server pulls them with aret-infra `server/fetch-maps.sh`, which checks their SHA-256. The tiles
  are served by our API, signed in like every other call (aret-app `CLAUDE.md`).
  **No PMTiles tile server**, and **no SSH deploy key on GitHub**: the server pulls everything itself.
- **Deploys:** pull-based every 15 minutes (aret-infra `server/auto-deploy.sh`). Images are built on
  GitHub and published to GHCR; a failed deploy opens a GitHub issue.
- **Backups:** age-encrypted every night on the server. Another machine pulls them and keeps 14
  nights; the private key is kept offline (aret-infra README, "Backups"). There are no netcup snapshots.
- **Monitoring:** Beszel on the server. A watcher outside the server is still to do.
- **Domain:** `aret.dev`, with its DNS at Cloudflare.
- **Email: not done yet** (aret-infra#5). Sign-up is closed (`ARET_SIGNUP_OPEN=false`) until Kratos can
  send verification and recovery emails.

## Consequences
- **Cost: €8.55/month** (VPS Lite 1 €5.86 + Webhosting 1000 €2.69), within the €10 budget; paid by
  bank transfer or SEPA, no card. VPS Lite 2 instead would be €12.19/month.
- **All of Italy fits:** 80 GB of disk for ~6–10 GB of map tiles, a few GB of routing graph, and the
  database. 4 GB of memory is plenty to serve (~660 MB measured today).
- **Shared CPU:** a Lite plan can be slower at busy times; fine for a beta, and the plan can be upgraded
  without moving.
- **We run a server:** OS updates, TLS (Caddy, automatic), backups (netcup snapshots plus nightly
  off-site database dumps, spec §9), and monitoring. Uptime Kuma should run **somewhere else**
  than the VPS it watches.
- **One machine is a single point of failure** for the beta; Cloudflare's cache softens it for tiles.
- **Traffic:** netcup says "traffic included"; check the plan's fair-use terms before relying on it for
  large offline downloads.
- **Follow-up work:**
  - choose the name and register it (with Webhosting 1000);
  - create the mailboxes, and SPF, DKIM and DMARC;
  - configure Kratos's courier;
  - order the VPS and set up Compose, Caddy and Cloudflare DNS (aret-infra);
  - build Valhalla's graph in GitHub Actions and copy it to the VPS (SSH deploy key as a secret);
    measure the memory all of Italy needs;
  - switch the tile URLs when tiles move (aret-maps, aret-ios);
  - accept ADR-0012;
  - add the account holder and billing to the team's shared notes.
