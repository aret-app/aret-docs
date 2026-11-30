# ADR-0014: First map region — Alpi Apuane + Appennino tosco-emiliano

- **Status:** Accepted, amended 2026-11-30 (Livorno hills)
- **Date:** 2026-11-15
- **Deciders:** @balditommaso, @lorenzopieri99

## Context
The first tile build must be small enough for free storage tiers and fast to iterate on. The prototype's beta is already scoped to **Alpi Apuane** and the **Appennino tosco-emiliano** (two pilot bounding boxes in `ARETDiscoveryRegion.swift`), with 48 suggested summits and 21 sourced route descriptions there.

## Options considered
1. **Apuane + Tuscan-Emilian Apennines** — matches the prototype, the curated content and where we test in the field.
2. **Italian Alps** — larger audience, but a much bigger build and no curated content yet.
3. **Whole Alps** — several GB of tiles; too big for free tiers at this stage.

## Decision
Build the first tiles for **Alpi Apuane + Appennino tosco-emiliano**, from the Geofabrik extracts for **Toscana** and **Emilia-Romagna**, clipped to a bounding box around the two pilot areas.

## Consequences
- Small tile files (expected well under 1 GB), cheap to host and quick to rebuild.
- The bounding box is defined once in `aret-maps` and should match the app's pilot regions.
- Other regions come later, driven by users and field testing.

## Amendment (2026-11-30): the Livorno hills
The team wants to test on the hills behind Livorno (Montenero, Valle Benedetta, Monte Maggiore,
Parco delle Colline Livornesi), the closest to the office. Stretching the box south to reach them
would take in Pisa and the plain too (~3,350 more map tiles plus routes) and, with the new hillshade
tiles, bring Cloudflare Pages to ~19,000 of its 20,000 files (ADR-0005).

**Decision:** keep the box's size and move it south, from 43.79–44.80 N to **43.38–44.45 N**
(longitude unchanged, 9.29–11.38 E), in `aret-maps/config/pilot-region.env`.

- **Gained:** the Livorno hills: 101 routes (e.g. CAI 100 Traversata dei Monti Livornesi), ~140 named peaks.
- **Kept:** the Alpi Apuane and the main Apennine ridge from Monte Orsaro, Marmagna and Lago Santo
  Parmense to Cusna, Cimone and the Corno alle Scale.
- **Lost:** north of 44.45 N: Monte Penna, Aiona, Maggiorasca and the Apennine foothills, ~750 routes.
- **Files:** ~14,700 of 20,000 on Pages with the hillshade (8,935 map, 5,088 route, 626 terrain tiles).
- **App:** the pilot areas in `ARETDiscoveryRegion.swift` must follow (Appennino box up to 44.45 N, plus
  the Livorno hills, lon 10.28–10.62, lat 43.38–43.66).
