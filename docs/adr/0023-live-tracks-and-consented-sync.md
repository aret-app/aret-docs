# ADR-0023: Live track recording, batched sync with consent, resumable hikes

- **Status:** Accepted
- **Date:** 2026-12-20 (decided 2026-12-19)
- **Deciders:** @balditommaso
- **Implemented in:** aret-app/aret-backend#104 (server), aret-app/aret-app#29 (recorder, breaks, resume),
  #31 (sync), #32 (silent sync), #27/#28 and #38 (where recording starts), #33 (weather on the phone)

## Context
Hikers walk for hours, often without signal, sometimes over several days with a night in a hut or a tent.
Until now a track reached the server only as one finished upload (`POST /v1/tracks`), and the app's rule was
"personal data stays on the device unless the user uploads it". We want recording to be transparent: the
hiker starts it and walks; the app keeps the walked path, its speed and breaks; the account gets it without
the hiker managing uploads; an unfinished hike can be resumed the next day.

A GPS trace is personal data that can reveal home, habits and health (§10). Sending it automatically changes
the privacy rule above, so it needs an explicit choice by the hiker.

## Options considered
1. **Upload only at the end, by hand** (as before): simplest; loses everything if the phone breaks, nothing
   on the account during multi-day hikes, and the hiker has to remember.
2. **Stream every fix live**: needs signal the mountains don't have, and a request every few seconds.
3. **Record locally, upload in small batches when there is signal, with consent** (chosen).

## Decision
**Recording (phone).**
- The native recorder stores every fix locally (position, time, altitude when valid, speed when valid), one
  point every ~5 m walked.
- It works the same with or without signal.
- The walked path is drawn on the map as a dotted line over the route.

**Breaks.**
- Detected on the phone from the stored fixes: less than **20 m of movement in at least 3 minutes**.
- Each break keeps its start, end (open while ongoing) and position.

**Where recording starts and stops.**
- On a route: **Inizia** in the route's panel, enabled within 200 m of any point of the route. Routes are
  walked uphill by default.
- Free recording without a route: a big **Registra** button on the map (Strava-style, aret-app#38).
- Stopping is never a one-tap button over the map. Stop asks **"Escursione completata?"**
  ("Sì, completata" / "Riprendo più tardi"); the app pre-selects "Sì" within 200 m of the route's end (the
  start, for loops).
- A not-completed hike can be **resumed** (Riprendi) and keeps appending to the same track.

**Sync (opt-in).**
- Asked once, at the first start ("Salvare le escursioni sul tuo account?"), with a switch in Profilo.
- With "no", nothing leaves the phone.
- With "yes", pending points go **oldest first (FIFO), in batches of at most 500 points, one at a time**.
  Each batch waits for the previous one to be acknowledged.
- Progress is persisted per recording, so a restart resumes from the first unacknowledged batch.
- Retries back off from 30 s, doubling up to 15 min.
- Sync is **silent**: the app shows no sync state.

**Server.**
- `POST /v1/tracks/{id}/points` appends a batch to a track, creating it on the first batch, which carries the
  title and the route followed (`tour`, `route` or `plan` with its ref).
- It is idempotent: a point time already stored is ignored, and breaks are upserted by start time.
- `PATCH /v1/tracks/{id}` sets `completed`. A completed track refuses new points (409);
  `GET /v1/tracks?completed=false` lists resumable hikes.
- Limits: 5,000 points and 1,000 breaks per request, 100,000 points per track.

**Weather while walking.**
- Rain and storm risk along the rest of the route is recomputed **on the phone** every 15 minutes, from the
  forecast grid cells fetched once (`GET /v1/forecast`, refreshed every 3 h).
- It uses the standard CAI pace (DIN 33466) from the hiker's position.
- The 15-minute loop makes no server request: a day hike costs about 5 weather requests in total.

## Consequences
- **Privacy:** the app's rule becomes "personal data leaves the phone only with the user's consent"
  (aret-app `CLAUDE.md`). Track sync relies on explicit consent (GDPR Art. 6(1)(a)), withdrawable at any time
  in Profilo. Tracks stay private on the account. Account deletion purges them with their points and breaks
  (cascade), as ADR-0020 requires.
- **§8 Offline sync protocol:** tracks use this append-only batch protocol, not the generic push/pull of
  mutations described there. Metadata conflicts don't arise: the phone is the only writer of its tracks.
- **Load:** one small request per batch and none in the weather loop. Server work is a points insert and a
  stats recompute per batch.
- **Not yet done:** uploads only run while the app runs (foreground, or alive while recording). Nothing is
  scheduled in the background on iOS yet, so a stopped hike finishes uploading at the next app open.
- **Hosting:** the server is a netcup VPS in Germany; a data processing agreement (Art. 28) was signed on
  2026-12-19.
