# Smartwatch OS History — Android Companion (2013–2026)

## Google Wear OS (formerly Android Wear) — ✅ Active

**WheelLog:** Dedicated `/wearos/` module. Real-time data sync via Google Play Services Wearable API, configurable watch pages (Main, PWM, Temperature, Current, Voltage, Power, Distance), two-way commands (horn, lights), vibration alerts on alarms.

- **2014** — Android Wear 1.0 (Android 4.4W) — DEAD
- **2015** — Android Wear 1.x (Android 5.1.1) — DEAD
- **2017** — Android Wear 2.0 (Android 7.1.1) — DEAD, standalone apps introduced
- **2018** — Wear OS 1.0 (Android 9) — DEAD, rebranded from Android Wear
- **2020** — Wear OS 2.x (Android 11) — DEAD
- **2021** — Wear OS 3.0 (Android 11) — EOL, Samsung partnership begins
- **2022** — Wear OS 3.5 (Android 11) — EOL, Pixel Watch launches
- **2023** — Wear OS 4.0 (Android 13) — Supported
- **2024** — Wear OS 5.0 (Android 14) — Supported
- **2025** — Wear OS 6.0 (Android 15) — Current
- **2026** — Wear OS 6.1 (Android 15) — Latest

## Samsung Tizen — ⚠️ Legacy (in codebase)

**WheelLog:** Samsung Accessory Protocol (SAP) integration via `GearService.java`. JSON-based data transfer including GPS data, bundled Samsung SDK JARs in `/libs/`.

- **2014** — Tizen 2.3 (Gear 2 / Gear S) — DEAD
- **2016** — Tizen 3.0 (Gear S3) — DEAD
- **2018** — Tizen 4.0 (Galaxy Watch) — DEAD, support ended Sept 2025
- **2020** — Tizen 5.5 (Galaxy Watch 3) — DEAD, support ended Sept 2025
- **2021** — Samsung switches to Wear OS (Galaxy Watch 4)
- **2025** — All Tizen watch support officially ended

## Garmin Connect IQ — ✅ Re-enabled

**WheelLog:** ConnectIQ SDK 2.4.0 integration via `GarminConnectIQ.kt`. Local HTTP web server (NanoHTTPD) for data delivery, supports stable and beta watch apps, endpoints for metrics, alarms, and actions (horn, lights). Was disabled during API 34 migration (Sept 2023), re-enabled April 2026.

- **2015** — CIQ 1.x — Legacy
- **2016** — CIQ 2.x — Legacy
- **2018** — CIQ 3.0 — Still running on older devices
- **2022** — CIQ 4.x — Current on most devices
- **2025** — CIQ 5.0 / System 7 — Latest

No formal EOL policy. Garmin devices receive updates until hardware end-of-life. Long support cycles.

## Amazfit Zepp OS — ❌ Not supported

- **2021** — Zepp OS 1.0 (GTR 3 / GTS 3) — Legacy
- **2022** — Zepp OS 2.0 (T-Rex Ultra) — Legacy
- **2023** — Zepp OS 3.0 (GTR 4 / GTS 4) — Legacy
- **2024** — Zepp OS 3.5 (+ Zepp Flow AI) — Supported
- **2024** — Zepp OS 4.0 (Balance) — Supported
- **2025** — Zepp OS 5.0 (Balance 2) — Latest

## Huawei HarmonyOS (Watches) — ❌ Not supported

- **2019** — LiteOS (Watch GT / GT 2) — Proprietary, legacy
- **2021** — HarmonyOS 2.0 (Watch 3) — Legacy
- **2022** — HarmonyOS 3.0 (Watch GT 3 Pro) — Legacy
- **2023** — HarmonyOS 4.0 (Watch GT 4) — Supported
- **2025** — HarmonyOS 5.0 (Watch GT 5) — Supported
- **2025** — HarmonyOS 6.0 — Latest

## Fitbit OS — ❌ Not supported (absorbed into Pixel Watch / Wear OS)

- **2017** — Fitbit OS 1.0 (Ionic) — DEAD, device recalled
- **2018** — Fitbit OS 2.0 (Versa) — DEAD
- **2019** — Fitbit OS 3.0 (Versa 2) — DEAD
- **2020** — Fitbit OS 4.0 (Sense) — DEAD
- **2020** — Fitbit OS 5.x (Sense 2 / Versa 4) — DEAD, last version
- **2019** — Google acquires Fitbit
- **2022** — Pixel Watch replaces Fitbit smartwatches

## Pebble OS — ⚠️ Legacy (in codebase)

**WheelLog:** PebbleKit 4.0.1 integration via `PebbleService.java`. Two-screen display (GUI + details), differential updates with message throttling, vibration alerts.

- **2013** — Pebble OS 1.x (Original Pebble) — DEAD
- **2015** — Pebble OS 3.x (Pebble Time) — DEAD
- **2016** — Pebble OS 4.x (Pebble 2) — DEAD
- **2016** — Fitbit acquires Pebble
- **2018** — Pebble servers shut down

## Still Alive in 2026

- **Wear OS** — ✅ Dominant Android smartwatch platform, native notification bridging
- **Garmin Connect IQ** — ✅ Proprietary, notifications via Garmin Connect app (re-enabled April 2026)
- **Zepp OS** — ❌ Proprietary, notifications via Zepp app (not supported by WheelLog)
- **HarmonyOS** — ❌ Proprietary, notifications via Huawei Health app (not supported by WheelLog)
