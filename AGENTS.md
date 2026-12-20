# How To Build Native Media Player

HarmonyOS smart watch codelab for ArkWeb native media player takeover. A `Web` component loads `rawfile/video.html` with `enableNativeMediaPlayer`; on page start the app registers `onCreateNativeMediaPlayer`, and ArkWeb hands the page's `<video>` to a native `AVPlayer` that renders into an `XComponent` hosted by a `BuilderNode` on the ArkWeb surface. Page commands (play, pause, seek, volume, mute, rate, rect, fullscreen, release) arrive through a `NativeMediaPlayerBridge`, and status, time and duration go back through `NativeMediaPlayerHandler`. A status panel shows the media source, playback state and the command log; the page also demonstrates app-driven fullscreen (`FullScreenExitHandler`) and a grant/deny `ScreenCaptureHandler` handshake. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page (`pages/VideoLesson`) |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`) |
| Kits | ArkWeb (`webview`), Media Kit (`media.AVPlayer`, `createMediaSourceWithUrl`), ArkUI (`BuilderNode`, `NodeController`, `display`), Basic Services Kit |
| Permissions | `ohos.permission.INTERNET`, `ohos.permission.MICROPHONE` (declared with `inuse` scene; no runtime request in code) |
| Third-party packages | None |
| Tested on | Huawei Watch 5, DevEco Studio wearable simulator |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/VideoLesson.ets` | Single `@Entry` page: `Web` with takeover registration, fullscreen enter/exit, screen capture request/grant/deny |
| `entry/src/main/ets/player/VideoBridge.ets` | `NativeMediaPlayerBridge` implementation; forwards ArkWeb commands to the player and reports status back through the handler |
| `entry/src/main/ets/player/VideoTakeoverPlayer.ets` | `AVPlayer` wrapper; queues commands until prepared, prepares only after the surface ID arrives |
| `entry/src/main/ets/player/VideoSurfaceController.ets` | `NodeController` + `BuilderNode` (`RENDER_TYPE_TEXTURE`) hosting the `XComponent` surface |
| `entry/src/main/ets/player/PlayerState.ets` | `@Observed` shared state and command/status logs |
| `entry/src/main/ets/components/StatusPanel.ets` | Live observability panel |
| `entry/src/main/resources/rawfile/video.html` | Web page with the `<video>` element, play/pause and fullscreen buttons |
| `entry/src/main/ets/entryability/EntryAbility.ets` | Loads the page and stores the window `UIContext` in `AppStorage` (`UIContext` key) |

## Before it runs

- The video source is a public HTTPS MP4 hard-coded in `video.html` (`https://www.w3schools.com/html/mov_bbb.mp4`); the watch needs internet access.
- Screen capture on the emulator is handshake only; real frame capture needs a device.

## How the takeover works

- `registerTakeover` runs in `onPageBegin`, so the factory exists before the `<video>` element is created.
- `VideoSurfaceController` reads the `UIContext` from `AppStorage`; `EntryAbility` must set it before the page builds a surface.
- `AVPlayer.prepare()` is deferred until both the `initialized` state and the `XComponent` surface ID are available; commands before that are queued.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the wearable emulator: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
