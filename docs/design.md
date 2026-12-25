# Aret design

The decisions that shape Aret, each with its reason. Details live in the code and the repositories'
READMEs; git history keeps the old spec and ADRs.

## 1. Purpose and principles
- **A hiking app for Italy:** maps, tours, route planning, rain along the way, recording.
- **Privacy first:** personal data leaves the phone only with consent; no ads or trackers; no hiker's
  position or identity reaches a third party.
- **Works offline in the mountains:** recording needs no signal; losing signal never signs the hiker out.
- **Numbers and data only:** cards show measured values, never generated text; nothing we can't vouch for.
- **Open data and open source:** OpenStreetMap and public datasets; MPL-2.0 app, AGPL-3.0 backend.
- **Two-person team, cheap to run:** one small server, builds on free GitHub runners.

## 2. System
- **Client:** one Flutter app for iOS, Android and the web: one codebase for a small team. MapLibre
  maps; Italian and English.
- **Services:** four Rust services in one Cargo workspace, one binary and container each: identity
  (adapter for Kratos, account deletion, usernames), tracks (recorded hikes), places (search, tours,
  planning, map tiles), weather (radar, forecast, alerts). Split by data ownership, no finer.
- **Gateway:** Caddy with `caddy-ratelimit` is the only entrance. Per address and minute: account forms
  10, planning 60, other API 300, map tiles 3,000, radar tiles 1,200.
- **Accounts:** self-hosted Ory Kratos. A 30-day session buys 10-minute JWTs, which services verify
  locally, never calling Kratos per request.
- **Data:** Postgres 18 with PostGIS, one role per service, so none reads another's data.
- **Events:** each service writes events to an outbox table in the same transaction as its change; a
  relay publishes them to NATS JetStream. Events carry ids only. `user.deleted` makes every service
  purge that user and answer `purge.completed`. No event is lost.
- **Routing:** Valhalla over every path, track and road, for planning and map matching.
- **Contract:** OpenAPI generated from the Rust handlers (utoipa; a test fails on drift); the app's
  client is generated from a copy (swagger_parser), never edited by hand.

## 3. Data
- **Sources:** OpenStreetMap (basemap, trails, places), TINITALY 1.1 (relief and elevation: a ground
  model, not treetops), Radar-DPC (rain radar), Open-Meteo (hourly forecast), Protezione Civile (alert
  bulletin). Their credits stay reachable in the app.
- **Built on GitHub, never on the server:** aret-maps workflows publish GitHub Releases with
  `SHA256SUMS`: `italy-*` monthly (basemap PMTiles, Valhalla graph), `routes-*` weekly (route PMTiles,
  route and place catalogue; not published if routes drop over 10 %), `terrain-*` by hand.
- **The server pulls them** nightly and restarts only what reads them.
- **Weather:** radar and alerts are fetched on a schedule for the whole area. Forecasts only for the
  7 km cells hikers' routes cross (every place within 5 km of its cell's centre, the only thing
  Open-Meteo sees), kept 3 hours and refreshed while asked for, under hard caps per day, hour and
  minute counted before sending: the free tier can never be exceeded.

## 4. Product decisions
- **An account is required** for everything, tiles included; each service checks the JWT itself.
- **Weather wording is a safety rule:** "rain likely", "storm risk"; never a promise of dry weather;
  an unavailable or outdated forecast says so, never "no rain".
  Arrival times use the standard CAI pace (DIN 33466 times), never a personal one. Departure
  suggestions are experimental, dev builds only (`ARET_WEATHER_ADVICE`), and always say they are only
  a suggestion (aret-app `lib/features/weather/WEATHER_POLICY.md`).
- **No springs or drinking water:** we can't vouch that a source exists or is safe.
- **Tours never bridge gaps:** routes join only at shared OpenStreetMap nodes; difficulty comes only from
  tags. For a place no tour reaches, the app offers the tours that come closest, with the distance left.
- **Search shows each place's comune, province and region**, and `near` ranks same-named places by
  distance from the map: homonyms are told apart.

## 5. Recording and privacy
- **Recording works offline** (iOS today), kept on the phone; finish as completed or resume later; rename.
- **Sync only with consent:** asked once at the first start, switch in the profile. Then it runs silently
  in the background, oldest first, in idempotent 500-point batches; its state shows only on the
  end-of-hike summary.
- **Delete** removes a hike from the phone and the account; a tombstone answers later writes with 410 for
  90 days, so an offline phone can't bring it back.
- **Ripeti** reopens the tour or route, or replans a free hike along its trace (map matching).
- **Tracks are private:** each belongs to its owner; anyone else's id answers 404.
- **Account deletion:** disabled at once, erased with all its data after a 30-day grace period.
- **Hosting in the EU** with a signed data processing agreement; **encrypted backups** (age, key kept
  offline), 3 nights on the server and 14 off-site, so a deleted account leaves the backups in 14 days.

## 6. Interface
- **Ossidiana Minimal**, by Lorenzo: his merged layout wins; real problems are raised, not reverted.
- **Phones are portrait-only;** tablets and the web rotate.
- **One breakpoint** (800 px): below it a bottom bar and panels in a sheet over the map, above it a side
  rail and panels beside the map.

## 7. Operations
- **One netcup VPS** (2 vCPU, 4 GB, 80 GB, Debian 13) runs the whole stack behind a **Cloudflare Tunnel**:
  no open port but SSH, and the address stays hidden.
- **Nothing is compiled on the server;** `harden.sh` sets it up once, then timers run it: deploys pulled
  every 15 minutes (GitHub holds no key to the server), new maps and encrypted backups nightly, a weekly
  refresh of the server-built images and a Trivy scan. A failed deploy or a scan finding opens an issue.
- **CI hardening:** the organisation allows only GitHub's actions and a short list, pinned to full commit
  SHAs; zizmor checks the workflows; tokens only on the steps that call `gh`.
- **Repository settings:** squash merge only; secret scanning with push protection; `main` protected
  (pull requests only, no force-push); required checks in aret-app, aret-backend and aret-maps.
- **The Android signing key** lives in the `android-release` environment, usable only by runs on `main`.

## 8. Open items and known limits
- No Android recorder yet: recording is iOS code only.
- Email isn't set up, so sign-up is closed: the team creates testers' accounts.
- The Apple Watch app is in progress (aret-app#62).
- The off-site backup puller is not set up yet.
- Community sharing of hikes is an idea, not a decision; tracks stay private.
- A delete queued offline, then an account switch before any signal: the hike stays on the old account.
- Deleting an id the server never saw leaves no tombstone, so a late upload recreates it (on purpose:
  ids can't be probed).

## 9. Where things are
- [aret-app](https://github.com/aret-app/aret-app): the Flutter client and its rules (`CLAUDE.md`).
- [aret-backend](https://github.com/aret-app/aret-backend): the Rust services, Compose stack, OpenAPI.
- [aret-maps](https://github.com/aret-app/aret-maps): map data builds and releases.
- [aret-infra](https://github.com/aret-app/aret-infra): shared CI workflows and the server scripts.
- [aret-ios](https://github.com/aret-app/aret-ios): Lorenzo's native prototype, not the main client.
- [aret-docs](https://github.com/aret-app/aret-docs): this document.
