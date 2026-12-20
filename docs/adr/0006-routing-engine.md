# ADR-0006: Routing engine — Valhalla

- **Status:** Accepted (2026-12-01)
- **Date:** 2026-12-01
- **Deciders:** @balditommaso, @lorenzopieri99
- **Tracking:** aret-app/aret-docs#7

## Context
Hikers want to **plan their own route**: a start, waypoints in order, a destination or back to the start.
The ready-made tours (ADR-0017) only use the network of marked trails in OSM route relations; planning
must work on **every path, track and road**, so a hiker can start from any car park, cross to a valley
without a marked trail, or follow a path that isn't in a relation yet.

Requirements:
- open source;
- runs in our Docker stack on ARM (Apple Silicon laptops, ARM servers, ADR-0019);
- a cap on mountain difficulty per request (OSM `sac_scale`), so nobody is sent up a T5 ridge unasked;
- the grade of each stretch of the answer, for the elevation chart;
- fast enough for interactive planning.

We don't write a routing engine ourselves (spec §5.2).

## Options considered
1. **Valhalla** (MIT, C++): pedestrian costing with `max_hiking_difficulty` (SAC T1–T6) **per request**,
   `trace_attributes` gives each stretch's `sac_scale`, path type and OSM way; official multi-arch
   images (`ghcr.io/valhalla/valhalla-scripted`, amd64 + arm64) that build their graph from an OSM file;
   can later run on the device for offline routing.
2. **GraphHopper** (Apache-2.0, Java): good hiking profiles and custom models (per request too, with
   the slower flexible mode); JVM memory footprint.
3. **BRouter** (MIT, Java): excellent hiking profiles, proven offline on Android; smaller community,
   profiles as scripts rather than request options.
4. **OSRM** (BSD-2, C++): very fast, but built for cars; one graph per profile and no per-request
   difficulty limit.

## Decision
**Valhalla 3.9.3**, as the `routing` service of the backend stack, built from aret-maps' cut of the
pilot region (`scripts/build-routing.sh`, every path, track and road; ~144 MB). Its graph builds on first
start in ~2 minutes for the pilot region.

- **Planning lives in places-svc for now** (`POST /v1/plan`, `/v1/plan/gpx`), not a separate
  `planner-svc` (spec §3), because it reuses places-svc's landmarks, terrain tiles and the tour detail card.
  Split it into `planner-svc` when saved tours arrive.
- **Difficulty:** **no limit by default** (amended 2026-12-01, Tommaso): like tolls in a car
  navigator, the hiker may choose to avoid paths harder than a SAC grade (`max_sac` 1–5); the answer
  always gives the hardest grade met. Stretches without a grade are shown as `road`, `track` or
  `path`, never assumed easy.
- **Elevation and times:** our TINITALY terrain tiles and DIN 33466, as for the catalogue and the tours,
  not Valhalla's own 30 m model or its walking times, so the numbers match.
- **Round trip:** the way back is Valhalla's alternative sharing the least of the way out.

## Consequences
- **Memory:** a new container. The pilot region builds in Colima's 4 GB VM. All of Italy needs more
  memory to build, which is one reason ADR-0019 should start with VPS 1000 (8 GB).
- **Freshness:** the graph must be rebuilt when OSM changes. Weekly with the maps, on the beta
  server (aret-infra).
- **Implementation:** aret-app/aret-maps (routing extract) and aret-app/aret-backend (routing service,
  plan API, console planner) PRs of 2026-12-01.
- **On the device (open):** Valhalla can route offline on the phone from the same graph, but it's
  heavier to embed on iOS than on a server. The team accepts the engine and will work out how to run
  it smoothly on the device (graph size per region, memory, battery) when offline planning is built.
- **Later:**
  - iOS planner (aret-ios);
  - offline routing on the device with Valhalla's tiles;
  - saved planned routes (`planner-svc`).
