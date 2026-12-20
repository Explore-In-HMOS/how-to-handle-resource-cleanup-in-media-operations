# How To Handle Resource Cleanup In Media Operations

HarmonyOS smart watch codelab that releases media resources correctly on the success path and in every error path. An `ArcList` home screen lists six scenarios (clean playback, missing file, corrupt file, double release, record and play, failed recording); each scenario screen shows live counters for open players, recorders, raw fds and file fds, a STEP/CLEAN/ERROR log, and a green result only when every counter is back to 0. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with `NavPathStack`, `ArcList`/`ArcListItem` for the round screen |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`) |
| Kits | Media Kit (`AVPlayer`, `AVRecorder`), Audio Kit (interrupt and output device change types), Core File Kit (`fileIo`), resource manager (`getRawFd`/`closeRawFd`), Ability Kit (`abilityAccessCtrl`, `bundleManager`) |
| Permissions | `ohos.permission.MICROPHONE` (user grant, requested before scenarios 5 and 6) |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Navigation host and scenario list |
| `entry/src/main/ets/components/ScenarioDetail.ets` | Scenario screen: description, counters, Run, result, log; releases sessions in `aboutToDisappear` |
| `entry/src/main/ets/service/ScenarioRunner.ets` | `try`/`catch`/`finally` for each scenario, error hints |
| `entry/src/main/ets/service/PlaybackSession.ets` | `AVPlayer` + raw fd, listeners, idempotent ordered release (player first, then fd) |
| `entry/src/main/ets/service/RecordingSession.ets` | `AVRecorder` + file fd + output file; deletes incomplete files |
| `entry/src/main/ets/model/ResourceTracker.ets` | Counts open players, recorders and fds |
| `entry/src/main/ets/model/CleanupLog.ets`, `CleanupError.ets` | Log from `string.json` mirrored to hilog; app error codes and `Releasable` |
| `entry/src/main/ets/common/Constants.ets` | Rawfile names, timings, recording profile, system and app error codes, state enums |

## Before it runs

- The playback scenarios read `sample_tone.wav` and `corrupt_audio.mp3` (`RAW_VALID_AUDIO`, `RAW_CORRUPT_AUDIO`) from `entry/src/main/resources/rawfile/`, but that folder is not in the repository. Add both files before running scenarios 1, 3 and 4. `not_in_package.mp3` must stay absent (scenario 2).

## Cleanup rules the code follows

- Per-resource flags record what was actually acquired; `finally` releases only those (never `closeRawFd` for an fd that was never opened).
- Release the player before closing its raw fd: the player reads from the fd until release.
- Release is idempotent per session: concurrent release calls share one run; the `error` state's own release is reused.
- Release the recorder and close its fd before opening the recorded file for playback.
- Expected codes: `9001005` missing rawfile, `5400106` unsupported format (may vary by firmware), `5400102` operation not allowed (double release).

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later with the API 21+ SDK; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch (recording needs a real microphone). Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
