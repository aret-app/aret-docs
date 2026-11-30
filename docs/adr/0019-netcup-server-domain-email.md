# ADR-0019: Beta server, map tiles, domain and email at netcup

- **Status:** Proposed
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
   GDPR (ADR-0012).
3. **A domain and email.** The app and the API need an address with TLS; Kratos needs to send
   verification and recovery emails (today they go to Mailpit, locally); the privacy policy needs a
   real contact address (`privacy@…`); the team needs `hello@`/`support@`.

Constraints: as cheap as possible, **no payment card** (bank transfer or SEPA are fine), EU only.

## Options considered
**Tiles and server**
1. **Cloudflare R2 + PMTiles**: no traffic fees, 10 GB free; needs a card. Tiles only, no server.
2. **AWS S3 (or similar object storage)**: cheap storage, expensive traffic; tiles only.
3. **One netcup VPS** (EU data centre, chosen when ordering): tiles and backend on the same machine, traffic included,
   pay by bank transfer, SEPA or PayPal. VPS 500 ARM G12.5: 2 vCPU, 4 GB RAM, 64 GB NVMe, **€8.26/month**
   (12-month term, incl. VAT); VPS 1000 ARM: 4 vCPU, 8 GB, 128 GB, **€14.50/month**. Block storage up to
   8 TB at ~€0.012/GB. Our images are already multi-arch (amd64 + arm64).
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
   traffic off the VPS and hides its address. Start with **VPS 500 ARM**, move to VPS 1000 if the
   backend needs more memory.
3. **Builds stay on GitHub Actions** (free) and copy the files to the VPS. The terrain tiles are built
   once (TINITALY for Italy is ~18 GB, more than a runner's disk) on the VPS or a laptop, and only
   rebuilt when the elevation model changes.
4. **Domain and email: netcup Webhosting 1000** for the domain and the mailboxes (`hello@`,
   `support@`, `privacy@`, `noreply@`). Kratos sends verification and recovery emails through its SMTP,
   with SPF, DKIM and DMARC set up. If we approach 750 emails a day, move only the transactional emails
   to an EU provider. DNS is managed at Cloudflare (free) so the proxy works.
5. **The name** is chosen in this PR's discussion: candidates `aret.app`, `aret.it`, `aretapp.com`,
   `getaret.com` (check availability and that no hiking/outdoor brand already uses "Aret" first).

**This amends ADR-0005:** "PMTiles on R2 when we outgrow Pages" becomes "PMTiles on our netcup server
behind Cloudflare's free proxy". **It also answers ADR-0012**: hosting in the EU (pick an EU data centre when
ordering, and sign netcup's data processing agreement).

## Consequences
- **Cost:** about **€11/month** (VPS 500 ARM + Webhosting 1000), **€17/month** with VPS 1000; paid by
  bank transfer or SEPA, no card. 12-month terms; monthly terms cost ~15% more.
- **All of Italy fits** (and more): 64 GB of disk for ~10 GB of tiles plus the backend.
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
  - switch the tile URLs when tiles move (aret-maps, aret-ios);
  - accept ADR-0012;
  - add the account holder and billing to the team's shared notes.
