# WePlay · Dual-screen CarPlay for the WM EX5

[简体中文](README.md) · English

WePlay displays CarPlay on the center screen and a navigation map on the instrument cluster of the **2019 WM Motor EX5**. It targets the Android 6.0.1 (API 23) head unit and uses its TI hardware decoder for H.264 video.

**[Download WePlay perf46 APK](https://github.com/naojiren/diplay-wm/releases/download/v0.2.17-wm-perf44/WePlay-perf46-update-tls-armv7.apk)** · [Latest release](https://github.com/naojiren/diplay-wm/releases/latest) · [All releases](https://github.com/naojiren/diplay-wm/releases) · [Report an issue](https://github.com/naojiren/diplay-wm/issues)

Install the APK on the **head unit**. The ARMv7 package is about 12.3 MiB, with version code `90` and package ID `com.shihab.diplay.wmex5`. The release retains the tag `v0.2.17-wm-perf44` and now serves the **perf46** APK. The instructions below describe that APK.

## First connection

1. Install and open WePlay on the head unit. Enable Bluetooth and Wi-Fi on the iPhone and pair it with the car.
2. Select your paired iPhone in WePlay, tap **Connect phone**, and allow CarPlay on the iPhone when prompted.
3. Select **Bluetooth** as the source in the car’s original music app. Start navigation in an app that supports a second map display.

| Connection | Setup |
| --- | --- |
| Wi-Fi Direct (default) | The head unit disconnects from regular Wi-Fi to create a direct network. The default is 5 GHz channel 44. Channels 36 and 157 on 5 GHz and 1 and 6 on 2.4 GHz are also available. |
| Existing Wi-Fi / Same LAN | Connect both devices to the same Wi-Fi network. WePlay reads the current network without asking for its password. The router selects the channel. |
| USB | Use a data-capable port and cable. Complete pairing and Android VPN authorization. If the firmware lacks the VPN approval screen, use wireless mode. |

For automatic connection, open **Settings → Connection → Automatic connection**, enable both launch at startup and connect on open, then choose Wireless and Wi-Fi Direct. Startup depends on the Android boot-completed broadcast, which may not run when the car wakes from sleep.

## Displays

| Setting | Fresh installation of perf46 |
| --- | --- |
| Center display | Large CarPlay size, 60% resolution, 30 fps |
| Instrument map | Enabled, 100% resolution, 18 fps |
| Cluster margins | 29% on each side, 0% at the top and bottom |

Close any other app projecting to the cluster. Open **Settings → Advanced → CarPlay map on dashboard (experimental)**.

- **Size** — Set each margin from 0% to 30% in 1% steps and tap **Save**. WePlay scales the map to the full panel and crops the center to the selected area. Reduce the side margins for a wider map.
- **Position** — Drag the blue box under **Move projection area**. Releasing it saves the position. The map content center defaults to 30 pixels lower within the frame. The navigation app determines the final marker position.
- **Preview** — Disconnect CarPlay and run the 15-second instrument test pattern. **Reset instrument display area** restores the default margins and position. Reconnect CarPlay to apply changes.

## Audio, Siri and media keys

These options are under **Settings → Advanced**. Reconnect CarPlay after changing them.

| Option | Default | Behavior |
| --- | --- | --- |
| Play audio through car Bluetooth | On | The iPhone and car handle audio routing. Turn this off to use CarPlay audio. |
| Disable head-unit microphone | On | WePlay stops recording. Bluetooth hands-free input remains available, and the iPhone and car select the microphone. |
| CarPlay hardware media keys | Off | The launcher handles media keys by default. Turn this on for WePlay to handle previous, next and play/pause. |

## Online updates

With internet access on the head unit, open **Settings → About → Online update**. The newest APK is selected by default. Choose a version and tap **Download and install**. WePlay shows downloaded bytes, total size and percentage, then verifies the package before Android asks for confirmation.

Updates with the same package ID and signing certificate can be installed over an older version. Existing settings may differ from the defaults above. The updater blocks downgrades to a lower version code.

If an older build lists releases but fails to download them, install perf46 manually using the link above. It bundles additional root certificates for Android 6 and validates HTTPS at every GitHub download redirect.

## Troubleshooting

| Symptom | What to try |
| --- | --- |
| Same LAN keeps retrying | Check that both devices use the same Wi-Fi network. Unlock the iPhone, toggle Wi-Fi in Settings and rejoin the network. |
| Video works but sound is missing | Check the car’s Bluetooth connection and music source. If needed, turn off Bluetooth audio in WePlay and reconnect. |
| Siri or ChatGPT cannot hear you | Switch to CarPlay audio, turn off **Disable head-unit microphone**, grant microphone access and reconnect. |
| No instrument map | Check the selected display and run the test pattern with CarPlay disconnected. If it appears, check the navigation app’s display settings. |

When [reporting an issue](https://github.com/naojiren/diplay-wm/issues), include the head-unit model, Android, iOS and WePlay versions, connection mode and steps to reproduce. Remove personal information from logs before sharing.

## Public source and build

The application source on `main` corresponds to **perf30**. Later releases updated the APK only. The source targets Android 4.4 (API 19) and newer. Compatibility with other vehicles and firmware varies.

See [build instructions](docs/BUILD.md). Public source excludes runtime identity inputs, APK signing keys and user pairing data. A source-only ARMv7 build is available with `./gradlew :mobile:assembleDebug`; a standalone build requires explicit authentication input. Add `-PwmUniversalAbis=true` for a four-architecture build or x86 emulator instrumentation.

## Credits and licensing

Based on [DiPlay Legacy Android](https://github.com/programmerguohuajing/DiPlay-Legacy-Android), [DiPlay](https://github.com/shihabal3amri/DiPlay) and [xcertplay](https://github.com/shilapi/xcertplay). GPL-3.0 receiver and AGPL-3.0-derived UI notices, as well as separate dependency/asset terms, are preserved in [LICENSE](LICENSE) and [third-party notices](docs/THIRD_PARTY_NOTICES.md).

This is not an Apple-certified product. The APK contains the existing experimental accessory identity described in [SECURITY.md](SECURITY.md); it is extractable and future acceptance is not guaranteed. The APK signing private key is not included. The initial public snapshot came from local commit `55e651c1bf987acde4c5fa6a8034146830689156`; later versions add audio and control-queue fixes while preserving WM display and latency adaptations. Software Opus provenance is recorded in [WM_EX5_OPUS_SOURCE.json](docs/WM_EX5_OPUS_SOURCE.json).
