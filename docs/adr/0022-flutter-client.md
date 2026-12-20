# ADR-0022: Flutter for every client app

- **Status:** Accepted
- **Date:** 2026-12-01
- **Deciders:** @balditommaso (to discuss with @lorenzopieri99: the future of `aret-ios`)
- **Repository:** [aret-app/aret-app](https://github.com/aret-app/aret-app) (MPL-2.0, as decided for apps in ADR-0011)

## Context
Aret has one client so far: the native SwiftUI prototype in `aret-ios`, with an Apple Watch app and a Live
Activity. We want Aret on **iOS, Android, watches (Apple Watch, Wear OS) and the web**, built and maintained
by a very small team. One native codebase per platform (Swift, Kotlin, a web app) would triple the work on
every feature and every API change.

The client also serves as our **test bench** for the backend, so it needs a development build that talks to
the local stack or the beta server, next to the production build.

## Options considered
1. **Native per platform** (SwiftUI, Kotlin/Compose, a web app): best platform fit, three codebases.
2. **Kotlin Multiplatform / Compose Multiplatform**: shared logic, but iOS and web UIs are less mature.
3. **React Native**: one codebase, but the web is a separate target (react-native-web), and maps are weaker
   offline.
4. **Flutter**: one Dart codebase for iOS, Android and the web (compiled to WebAssembly), Wear OS supported;
   MapLibre has an official Flutter plugin.

## Decision
**Flutter is Aret's main client**, in `aret-app/aret-app`. `aret-ios` stays for now; whether to keep or
archive it is to be decided with Lorenzo.

| Area | Choice | Notes |
|---|---|---|
| Builds | **Two flavours: `dev` and `prod`**, installable side by side | `dev`: app name "Aret Dev", talks to the local stack or the beta server (address changeable in the app), shows developer tools (e.g. backend demo weather, `WEATHER_DEMO`). `prod`: "Aret", the production API. |
| App ids | `app.aret` / `app.aret.dev` (**provisional**) | Fixed once the domain is chosen (aret-app/aret-infra#5), **before the first store upload**: store ids can't change afterwards. |
| Web | `flutter build web --wasm` | WebAssembly where the browser supports it (WasmGC), JavaScript otherwise. Packages must avoid `dart:html` (use `package:web`). |
| Maps | **`maplibre_gl`** (MapLibre's official Flutter plugin) | MapLibre Native on iOS/Android (ADR-0004's choice, now through Flutter), MapLibre GL JS on the web (WebAssembly-ready since 0.26). **Offline regions on phones only**; the web is online. |
| API client | **Generated from `openapi/aret.json`** (OpenAPI 3.1) | No hand-written DTOs, as the spec requires. Generator chosen in the first app PR by trying it on our spec: `swagger_parser` (Dio + Retrofit) or `tonik` (pure Dart), both support 3.1. |
| Local storage | **drift** (SQLite) | Replaces GRDB (ADR-0007) with the same model: SQL migrations, SQLite on phones, SQLite compiled to WebAssembly on the web. |
| State, navigation | **Riverpod**, **go_router** | Common, well-maintained, testable. |
| Login | Ory Kratos **native (API) flows** on phones, **browser flows** on the web (ADR-0008) | Session token in Keychain/Keystore (`flutter_secure_storage`); session JWT for our services. |
| Recording in the background | **Open-source plugins only**; spike first | Must survive the app being killed (the prototype's P0 bug, aret-app/aret-ios#4). The well-known `flutter_background_geolocation` needs a paid licence, so it's out. Candidates: `geolocator` with an Android foreground service, Tracelet (Apache-2.0). |
| Wear OS | Flutter | Runs Flutter directly. |
| Apple Watch | **[flutter-watchos](https://flutterwatch.dev)**, after a spike on a real watch | An independent project (BSD-3, not by Google or Apple) that runs the Flutter engine on the watch. Early (v0.2.0); needs Apple Watch Series 9+ / Ultra 2+ / SE 3 on watchOS 26; device builds need a flutterwatch.dev account and download its prebuilt engine. **Not documented: HealthKit, workout sessions, background GPS**, which a hiking watch app needs. **Fallback:** a small native SwiftUI watch app talking to the Flutter phone app (WatchConnectivity), possibly from `aret-ios`'s watch code. |
| iOS extras | Native Swift extensions inside the Flutter iOS project | Live Activities and widgets can't be written in Flutter. |

## Consequences
- **One codebase** for phones and the web; every backend change is one client change.
- The phone and web apps are written in Dart; Swift is still needed for iOS extensions and maybe the
  Apple Watch, and a little Kotlin for Android services.
- **Supersedes** the iOS-only parts of:
  - ADR-0004: MapLibre stays, now through `maplibre_gl`.
  - ADR-0007: drift instead of GRDB, same SQL-first model.
  - ADR-0013: minimum versions to revisit for Flutter's own floor.
  - Spec §4 describes the SwiftUI prototype until it is rewritten for the Flutter app.
- **Risks to retire early:**
  - background recording that survives being killed;
  - offline map regions;
  - the Apple Watch spike;
  - App Store review of a Flutter app with background location.
- **Follow-ups in aret-app:** skeleton with flavours, generated API client, map with our tiles, then screens
  following the test console's features (search, tours, planner, weather, login, tracks).
