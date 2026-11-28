# MeshRelay Lite (ATAK Plugin)

MeshRelay Lite puts the MeshRelay push-to-talk app's controls inside [ATAK](https://tak.gov). It has no server connection of its own: it controls the MeshRelay app running on the same phone, so one sign-in covers both.

It is part of the MeshRelay family:

- **[MeshRelay app](https://github.com/RyanR3/MeshRelay)**: the Android push-to-talk app. MeshRelay Lite needs it.
- **[MeshRelay Server](https://github.com/RyanR3/MeshRelayServer)**: the server that links phones, dispatch consoles and radio bridges (open source, AGPL-3.0).
- **MeshRelay ATAK Plugin**: the full plugin, a complete MeshRelay client inside ATAK with its own sign-in.
- **MeshRelay Lite** (this repository): a small plugin that remote-controls the MeshRelay app from ATAK.

Use one plugin or the other, not both: see [Known limits](#known-limits).

## Download

**Latest release: [1.2](https://github.com/RyanR3/MeshRelayLite/releases/latest)**, on the [Releases](https://github.com/RyanR3/MeshRelayLite/releases) page. There is one APK per ATAK version. Install the one that matches the ATAK on the phone:

| Plugin APK | ATAK version |
|---|---|
| `ATAK-Plugin-MeshRelayLite-1.2--5.6.0-civ-release.apk` | ATAK-CIV **5.6.x** |
| `ATAK-Plugin-MeshRelayLite-1.2--5.7.0-civ-release.apk` | ATAK-CIV **5.7.x** |
| `ATAK-Plugin-MeshRelayLite-1.2--5.8.0-civ-release.apk` | ATAK-CIV **5.8.x** |

All three are signed release builds from the tak.gov third-party plugin pipeline.

## Requirements

- **Official ATAK-CIV 5.6, 5.7 or 5.8**, from the Google Play Store or tak.gov. The plugin is tak.gov-signed, so it loads only on official ATAK builds. It will not load on a developer (SDK) build of ATAK.
- The **[MeshRelay app](https://github.com/RyanR3/MeshRelay) V4.0.3 or later** on the same phone, signed in to a server. Older Lite versions do not link with MeshRelay V3.16.4 or later.
- Radio-channel markers need a MeshRelay server that publishes them.

## Install

1. Install and sign in to the MeshRelay app first.
2. Download the APK for your ATAK version (see the table above) on the phone and open it to install it. If Android asks, allow your browser or file manager to install unknown apps. Your MDM can also deploy it.
3. In ATAK, open **Plugins** and load **MeshRelay Lite** if it is not loaded automatically. The MeshRelay Lite button appears on the ATAK toolbar.
4. Open MeshRelay Lite from the toolbar. It connects to the MeshRelay app on its own; settings and encryption stay in the app.

**Updating:** install the new APK over the old one. Each ATAK version's build has its own version code, so an MDM such as Samsung Knox accepts it as an update.

## Screenshots

| |
|:---:|
| <img src="docs/screenshots/lite-pane.png" width="400" alt="MeshRelay Lite pane"> |
| MeshRelay Lite pane (shown while it links to the MeshRelay app) |

## Features

- Push-to-talk from inside ATAK, including a floating on-screen PTT button.
- Channel picker showing the same channels as the MeshRelay app, with the app in the background.
- Dual watch: choose the second channel and talk on either.
- Full Duplex switch.
- Status at a glance: connected, who is talking, your callsign, the selected channel.
- Volume control.
- Radio channels on the map: a radio (LMR) channel bridged by the MeshRelay server can appear in ATAK as a map marker. Tap it and press play in the radial menu to listen in the background; press stop to end. The marker shows "(listening)" and a blue ring pulses around it while audio is coming through. Listen-only: the microphone is never opened for it.
- Secure link: MeshRelay Lite checks that the MeshRelay app on the phone is signed by R3 Systems before it sends it anything.

## Known limits

- **Radio-channel markers are not yet checked against the server you are signed in to.** A play button can show on a radio-channel marker that came from a different MeshRelay server.
- **With both MeshRelay plugins loaded, a radio-channel marker shows two play buttons**, one from each plugin. Load only one of the two plugins.
- **Run only one PTT key handler.** Set up hardware PTT buttons in the MeshRelay app only; do not also assign them in the MeshRelay ATAK Plugin.
- Emergencies are raised and shown in the MeshRelay app, not in MeshRelay Lite.
- MeshRelay is not a replacement for calling 911 or for your agency's primary radio system.

## What's new in 1.2

- Radio channels on the map (see above).
- Redesigned, more secure link to the MeshRelay app. Older Lite versions do not link with MeshRelay V3.16.4 or later.
- Needs MeshRelay app V4.0.3 or later (V4.0.3 also fixes the channel picker showing only part of the channel list).

## Licence

MeshRelay Lite is closed source. It is free to use, and you may redistribute unmodified copies of the published APKs (for example in a plugin catalogue or MDM) as long as the licence and notices go with them and no fee is charged for the plugin. See [LICENSE](LICENSE) for the full terms, including the warranty disclaimer. Parts of the plugin derived from the TAK SDK plugin template remain under the TAK Software License Agreement; see [NOTICE.md](NOTICE.md).

## Privacy

MeshRelay Lite has no network access and no permissions of its own, and no analytics, advertising or crash reporting. See [PRIVACY.md](PRIVACY.md).

## Third-party software

MeshRelay Lite contains no third-party libraries. See [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt).

## Support

Report problems and ask questions on the [Issues](https://github.com/RyanR3/MeshRelayLite/issues) page. For accounts, channels or server problems, contact your agency's MeshRelay administrator.

## Trademarks

ATAK and TAK are trademarks of the TAK Product Center. MeshRelay is not affiliated with or endorsed by the TAK Product Center or any radio manufacturer.
