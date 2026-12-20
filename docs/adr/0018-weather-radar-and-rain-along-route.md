# ADR-0018: Weather radar overlay and rain along the route

- **Status:** Accepted (2026-12-01; verified sources below)
- **Date:** 2026-11-27
- **Deciders:** @balditommaso, @lorenzopieri99
- **Tracking:** aret-app/aret-docs#31 · implementation aret-app/aret-backend#26, aret-app/aret-backend#27,
  aret-app/aret-ios#19

## Context
In the mountains, the weather decides the day. Hikers want to see **where it's raining** and how the rain
has been moving, on the same map as their route. More useful still: **will I meet rain on this route, at
my pace?** For example: "rain likely from km 4, around 14:30".

Sites like meteoeradar.it show exactly this kind of radar map. That one belongs to WetterOnline (the
"Weather & Radar" app) and is served from their own servers: a commercial product, not data we may reuse.

Two pieces of data are needed:
1. **Radar:** observed rain every 5 minutes over the last hours, for the overlay and its animation.
2. **Forecast:** expected rain in short steps (15 min) for the next hours, at the places and times the
   hiker will reach.

## Options considered
**Radar**
1. **Protezione Civile national radar mosaic** (radar.protezionecivile.it): the official Italian product,
   every 5 minutes, from the national radar network.
   - Open data, but its licence and the way to download it legitimately must be confirmed. Its API refuses
     non-browser clients (HTTP 403); the department publishes a downloader that uses an official websocket
     (`pcm-dpc/DPC-Radar-data-downloader`).
2. **RainViewer API:** worldwide radar tiles every 5 minutes, the last 2 hours. Free, no key, credit
   "Weather data by RainViewer" required.
   - Its terms describe it as for "personal, educational, and small-scale community use", with no uptime
     guarantee.
   - Its nowcast frames were empty when checked (2026-11-27).
3. **Commercial providers** (WetterOnline, Meteomatics, Tomorrow.io…): paid. Rejected for now.

**Forecast**
1. **Open-Meteo:** precipitation per point in 15-minute steps.
   - Free for **non-commercial** use under 10,000 calls a day; commercial use needs a paid plan.
   - The model used for Italy, and the credit, are to be confirmed.
2. **Our own nowcast from radar frames** (extrapolating the rain's movement, e.g. with the open-source
   pysteps): good for 30–60 minutes ahead, but real work. Possible later.

## Decision
- **Free sources only for now:**
  - **Radar:** the **Protezione Civile mosaic (Radar-DPC)**, product **SRI** (surface rainfall intensity,
    radar combined with ~3,000 rain gauges), from its public **WMTS tile service**. Its licence and access
    checked out (below); RainViewer is no longer needed.
  - **Forecast:** **Open-Meteo**. Aret is free and open source, so the non-commercial tier fits; if Aret
    ever earns money, revisit this ADR.
- **Fetched by the backend on a schedule, never by each phone**, as in ADR-0017:
  - **weather-svc** pulls radar every 5 minutes and a forecast grid over the region every 15–60 minutes,
    caches them, and serves the app. External services see one fetch per interval, however many users.
- **Rain along the route** (aret-app/aret-backend#27):
  - Arrival time at points along the route comes from the route's walking time (aret-app/aret-maps#5),
    scaled by the hiker's **pace factor**.
  - The pace factor is computed **on the phone** from the user's own tracks, so the API only sees the
    factor, never the tracks.
- **Wording is a safety rule:** "rain likely", "storm risk", with the forecast's time; **never "you'll stay
  dry"**. Summer storms in the Apennines form within minutes, and no forecast can rule them out.
- **Credit** to every source, shown wherever its data appears.
- **Radar colours (2026-12-01):** one blue scale, light blue for drizzle to deep blue for downpours and violet
  above 100 mm/h. weather-svc reads the rain rate back from Radar-DPC's colours and repaints the tiles
  ("colours adapted by Aret", allowed by CC BY-SA); the legend is in the API answer (aret-app/aret-backend#47).
- **No lightning layer (decided 2026-12-01):** there is no free source we may use.
  - Radar-DPC's lightning map (Aeronautica Militare, LAMPINET) is not in its public services.
  - Blitzortung prohibits commercial use, gives data only to station operators, and says its data is not
    for protecting life.
  - EUMETSAT's Lightning Imager (MTG) is not free for us.
  - Commercial providers cost money.
  Thunderstorms stay covered by the forecast (`storm_risk_from`, WMO codes 95–99). Revisit if a free source
  appears.

## Verified (2026-12-01, aret-app/aret-backend#26)
- **Radar-DPC** (documentation: https://dpc-radar.readthedocs.io):
  - **Licence:** CC BY-SA. Copying, changing and **commercial use** allowed, crediting "Radar-DPC" and
    sharing derived works alike. Our tiles are passed on unchanged with the credit.
  - **Access:** the public WMTS (`radar-geowebcache.protezionecivile.it/service/wmts`, layers `radar:sri`,
    `radar:vmi`, …, Web Mercator `EPSG:900913`, 256-pixel PNG, rows from the north like any web map)
    answers plain requests with an honest user agent. It serves **only the latest picture** (no time
    parameter), so weather-svc keeps the history itself.
  - The raw GeoTIFFs (mm/h values, exact product times) come from a REST API plus a websocket that
    announces new products. Its documentation asks every request to carry `origin:
    https://radar.protezionecivile.it`, which reads as the web app's own key. We don't use it for now:
    the overlay doesn't need raw values. If we do later (e.g. our own nowcast), ask the Department first.
  - Fetch cost: 12 tiles (zoom 5–8 over the pilot region, ~2–3 KB each) every 5 minutes.
- **RainViewer:** not used. Since 1 January 2026 its free tier stops at zoom 7, has one colour scheme and no
  nowcast, and is for "personal, educational and small-scale community use".
- **Open-Meteo:** data **CC BY 4.0** ("Weather data by Open-Meteo.com", with a link); the API is free for
  non-commercial use under 10,000 calls a day (5,000 an hour, 600 a minute). A multi-point request counts one
  call per point.
  - The models covering Italy (ItaliaMeteo ICON-2I, ICON-D2, AROME) compute **hourly** values, so answers are
    hourly: 15-minute steps would only be interpolation. ICON-2I runs twice a day, the others every 3 hours.
  - Our use: a 0.1° grid (~300 points) every 3 hours = ~2,400 calls a day.
  - `precipitation_probability` comes from ensemble models (~25 km), so it's a regional chance, not a
    point one.

## Still open
- **Radar quality over the Apuane and Garfagnana** on rainy days: ridges block radar beams. SRI blends rain
  gauges, which helps; compare with the gauges on a few rainy days.
- **Frame times:** the WMTS doesn't say when the shown picture was taken, so frames carry the time we
  fetched them (on the 5-minute step); the radar runs a few minutes behind.

## Consequences
- A new backend service, **weather-svc** (aret-app/aret-backend#26, #27): fetchers on a schedule and an
  in-memory cache, no database. `GET /v1/radar` (frames of the last 2 h as map tiles), `GET /v1/forecast`
  (hourly rain at a place), `POST /v1/route` (arrival every 500 m at the hiker's pace, the forecast there,
  `rain_likely_from` at a chance of 50 % or more, `storm_risk_from` from WMO codes 95–99; times and distances
  scaled to the route card's when sent). No field ever says "dry".
- The app gets a radar overlay and a route rain warning (aret-app/aret-ios#19).
- No cost for the alpha. A cost appears only if Aret becomes commercial (Open-Meteo's paid plan) or if we
  need an uptime guarantee.
- Weather is real-time data, so unlike routes and places (ADR-0017) it can't be built weekly. The cache
  must be fresh, and the app must show how old the data is.
