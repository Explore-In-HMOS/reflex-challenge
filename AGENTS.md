# Reflex Challenge

Reflex game: after a 3 second countdown the watch vibrates in a random pattern and the player punches the air or taps the screen. The accelerometer detects the punch, the score depends on speed and hit count, and the high score is saved. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page |
| SDK | HarmonyOS target 5.1.1(19), compatible 5.0.5(17) (`build-profile.json5`) |
| APIs | `@ohos.sensor` (accelerometer), `@ohos.vibrator`, `@ohos.multimedia.audio` (`AudioRenderer`), `@ohos.data.preferences`; Ability Kit, Basic Services Kit |
| Permissions | `ohos.permission.ACCELEROMETER`, `ohos.permission.VIBRATE`, `ohos.permission.INTERNET` (declared, no code uses it) |
| Tested on | Huawei Watch 5 |

## Layout

Sources are under `entry/src/main/`.

| Path | Role |
|---|---|
| `ets/pages/Index.ets` | States `idle`, `waiting`, `active`, `result`; accelerometer subscription and punch detection |
| `ets/GameLogic.ets` | Round timing, vibration pattern, scoring |
| `ets/utils/VibrationUtil.ets` | Vibration helpers |
| `ets/utils/SoundManager.ets` | `AudioManager`: generates tones for an `AudioRenderer` |
| `ets/utils/PreferencesManager.ets` | Key-value store `myPrefs`; initialized in `EntryAbility.onCreate` |

## Before it runs

- Use a physical watch to test punches and vibration.

## How a round works

1. `startGame()` counts down 3 seconds, then `GameLogic.startRound()` sets the start time and the state becomes `active`.
2. The vibration pattern plays after a further 1 to 10 seconds.
3. A total acceleration above 15 (`detectShake`) or a touch calls `registerTap()`.
4. Score = max(0, 1000 - ms since round start) x min(1, taps / expected taps). The expected count is 1 to 28.
5. When the expected count is reached the round ends 500 ms later.

- The clock starts at step 1, not at the vibration, so a reaction after the vibration scores 0. Fix this in `GameLogic` before tuning scores.
- One punch can count several times, because every sensor sample over the threshold is a hit.
- "Random" values come from `Date.now() % 10`.
- `stopAccelerometer()` depends on `sensorId`, which is never set, so the listener stays on after a round.
- The `interval` of `sensor.on` is in nanoseconds.

## Build and run

1. Open the repository root in DevEco Studio 5.1.1 or later and let it sync.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a physical watch. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).
5. Tests: `entry/src/test` and `entry/src/ohosTest` hold only the DevEco template tests.

## Conventions

- Unsubscribe the accelerometer when a round ends and when the page closes.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The catalog index note stays at the top of `README.md`, above the title.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
