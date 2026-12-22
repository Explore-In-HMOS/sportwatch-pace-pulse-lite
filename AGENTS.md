# PacePulseLite

Running tracker for SportWatch. A start page opens the run page with step count, heart rate and distance estimated from the steps; it vibrates when the step count is a multiple of 1,000. A heart rate above 170 BPM is meant to open an alert page that vibrates every 3 seconds until the rate drops. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | SportWatch, `deviceType: ["liteWearable"]` in `entry/src/main/config.json` |
| Language | JavaScript with HML and CSS (lite JS framework, `apiType: faMode`). No ArkTS, no `module.json5` |
| SDK | `compatibleSdkVersion` and `targetSdkVersion` 5.1.0(18) |
| System modules | `@system.sensor` (step counter, heart rate, on-body state), `@system.vibrator`, `@system.router`, `@ohos.router` |
| Permissions | `ohos.permission.READ_HEALTH_DATA`, `ohos.permission.ACTIVITY_MOTION`, `ohos.permission.VIBRATE` |
| Supported devices | GT 4/5/6, GT 4/5 Pro, Fit 3/4, D2, Ultimate (README device list) |

## Layout

Paths are under `entry/src/main/js/MainAbility/` unless they start with `entry/`.

| Path | Role |
|---|---|
| `pages/index/` | Start page |
| `pages/runPage/` | Sensor subscriptions, distance, 1,000-step vibration, jump to the alert |
| `pages/heartAlertPage/` | High heart rate alert; returns to the run page 2 s after the rate is at or below the threshold |
| `common/` | `heart.png`, `run.png`, `step.png` |
| `entry/src/main/resources/base/element/string.json` | Labels and permission reasons |

## How it works, and what to watch for

- Heart rate monitoring starts only after `subscribeOnBodyState` reports that the watch is worn.
- Distance is `steps * 0.75` meters.
- The threshold (170) is a constant in both `runPage.js` and `heartAlertPage.js`; change both.
- `runPage.js` writes `${...}` inside single quotes, so the literal text is shown instead of the values. Use template literals (backticks).
- For the same reason `heartbeatcount` is a string and `heartbeatcount > hrThreshold` is never true. Keep the raw number for comparisons and the route param, and format only for display.
- In the non-arrow sensor callbacks `this` is not the page; use `_this` there, also for the `stepSensorSubscribed` and `isOnBodyState` flags that `unsubscribeSensors()` relies on.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later and let it sync.
2. `signingConfigs` in `build-profile.json5` is empty. For a physical watch, configure signing in DevEco Studio and do not commit the result.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Sensor values need a physical SportWatch worn on the wrist. Device setup: [Run on a SportWatch](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#6-run-on-a-sportwatch).

## Conventions

- Unsubscribe the sensors before leaving a page; both pages subscribe to heart rate.
- Lite JS only: `@system.*` modules and `@ohos.router`; no `@kit.*` imports, no ArkUI components.
- Write "SportWatch" in this repo, not "Lite Wearable". Keep `liteWearable` in `config.json` and `lite_wearable` in the bundle name: they are identifiers.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS".
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
