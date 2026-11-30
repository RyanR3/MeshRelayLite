# MeshRelay Lite (ATAK Plugin)

MeshRelay Lite puts the MeshRelay push-to-talk app's controls inside [ATAK](https://tak.gov). It has no server connection of its own: it controls the MeshRelay app running on the same phone, so one sign-in covers both.

It is part of the MeshRelay family:

- **[MeshRelay app](https://github.com/RyanR3/MeshRelay)**: the Android push-to-talk app. MeshRelay Lite needs it.
- **[MeshRelay Server](https://github.com/RyanR3/MeshRelayServer)**: the server that links phones, dispatch consoles and radio bridges (open source, AGPL-3.0).
- **[MeshRelay ATAK Plugin](https://github.com/RyanR3/MeshRelayTAK)**: the full plugin, a complete MeshRelay client inside ATAK with its own sign-in.
- **MeshRelay Lite** (this repository): a small plugin that remote-controls the MeshRelay app from ATAK.

Use one plugin or the other, not both: see [Known limits](#known-limits).

## Download

**Latest release: [1.6](https://github.com/RyanR3/MeshRelayLite/releases/latest)**, on the [Releases](https://github.com/RyanR3/MeshRelayLite/releases) page. There is one APK per ATAK version. Install the one that matches the ATAK on the phone:

| Plugin APK | ATAK version |
|---|---|
| `ATAK-Plugin-MeshRelayLite-1.6--5.6.0-civ-release.apk` | ATAK-CIV **5.6.x** |
| `ATAK-Plugin-MeshRelayLite-1.6--5.7.0-civ-release.apk` | ATAK-CIV **5.7.x** |
| `ATAK-Plugin-MeshRelayLite-1.6--5.8.0-civ-release.apk` | ATAK-CIV **5.8.x** |

All three are signed release builds from the tak.gov third-party plugin pipeline. MeshRelay Lite 1.6 carries MeshRelay V4.2.0 and can fetch a newer MeshRelay app from its GitHub release.

## Requirements

- **Official ATAK-CIV 5.6, 5.7 or 5.8**, from the Google Play Store or tak.gov. The plugin is tak.gov-signed, so it loads only on official ATAK builds. It will not load on a developer (SDK) build of ATAK.
- The **[MeshRelay app](https://github.com/RyanR3/MeshRelay) V4.0.3 or later** on the same phone, signed in to a server. Older Lite versions do not link with MeshRelay V3.16.4 or later. From version 1.3, MeshRelay Lite carries the app and can install or update it for you (Android 8.0 or later).
- Radio-channel markers need a MeshRelay server that publishes them.
- Find channels (1.6) needs MeshRelay app V4.2.0 or later (carried by MeshRelay Lite 1.6) and a MeshRelay server v4.12.0 or later with shared channels. Shared-channel and area markers need server v4.13.0 or later, published to the TAK server ATAK is connected to.

## Install

1. Install and sign in to the MeshRelay app first. (With MeshRelay Lite 1.3 or later you can instead install the app from MeshRelay Lite's pane: see step 4.)
2. Download the APK for your ATAK version (see the table above) on the phone and open it to install it. If Android asks, allow your browser or file manager to install unknown apps. Your MDM can also deploy it.
3. In ATAK, open **Plugins** and load **MeshRelay Lite** if it is not loaded automatically. The MeshRelay Lite button appears on the ATAK toolbar.
4. Open MeshRelay Lite from the toolbar. It connects to the MeshRelay app on its own; settings and encryption stay in the app. From 1.3, if the app is missing, the pane explains this and shows **Install MeshRelay**; Android asks you to confirm, and the first time it may ask you to allow ATAK to install apps. Then open MeshRelay once to sign in.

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
- Find channels (1.6): search the server's shared channels from ATAK, by name or by area, and add or remove them, without opening the MeshRelay app. Results show the channel number, area and whether it is listen only.
- Shared-channel and area markers (1.6): a shared channel on the map gets **Listen** / **Stop** and **Make my channel** in its radial menu; an area marker gets a button that opens Find channels for that area. The buttons act only on markers from the server the MeshRelay app is signed in to. Listening from a marker is temporary.
- Secure link: MeshRelay Lite checks that the MeshRelay app on the phone is signed by R3 Systems before it sends it anything.
- Install and update the MeshRelay app from ATAK (1.3): MeshRelay Lite carries a copy of the app, offers Install when it is missing and Update when the installed app is older than its copy, and posts one ATAK notification per new version. It never installs an older or the same version.
- App updates from GitHub (1.4): MeshRelay Lite can check the MeshRelay app's public GitHub release for a newer version and offer **Update MeshRelay** in the pane. Nothing is downloaded until you tap it, and the download is installed only if it is the MeshRelay app signed by R3 Systems. The check is a switch in the pane's **Settings**, on by default.

## Known limits

- **With MeshRelay app V4.0.4 or older, radio-channel markers are not checked against the server you are signed in to.** Those app versions do not tell MeshRelay Lite which server they are signed in to, so a play button can show on a radio-channel marker that came from a different MeshRelay server. Update the app to V4.0.5 or later (MeshRelay Lite 1.3 or later can do it from its pane): play then shows only on markers from the server the app is signed in to.
- **With both MeshRelay plugins loaded, a radio-channel marker shows two play buttons**, one from each plugin. Load only one of the two plugins.
- **Run only one PTT key handler.** Set up hardware PTT buttons in the MeshRelay app only; do not also assign them in the MeshRelay ATAK Plugin.
- Emergencies are raised and shown in the MeshRelay app, not in MeshRelay Lite.
- MeshRelay is not a replacement for calling 911 or for your agency's primary radio system.

## What's new in 1.6

- **Find channels**: a new button in the pane searches the shared channels of the server the MeshRelay app is signed in to, with an area filter and "Load more". **Add** keeps a channel in your channel list, **Remove** drops it. The search goes through the MeshRelay app; MeshRelay Lite still has no server connection of its own.
- **Shared-channel markers**: **Listen** and **Stop** in the radial menu play a shared channel in the background without changing your selected channel; **Make my channel** selects it in the MeshRelay app. The marker shows "(listening)" and the audio ring while it plays. Listening from a marker is temporary: it ends when you press Stop or when MeshRelay Lite stops.
- **Area markers**: one button opens Find channels filtered to that area.
- Buttons appear only on markers that carry a MeshRelay server key, and a press is refused unless the marker belongs to the server the app is signed in to. MeshRelay Lite warns when a marker is more than 1 km from where the server says the channel is.
- Carries MeshRelay app V4.2.0, which Find channels and the marker buttons need. With an older app, Find channels and the marker buttons ask you to update it.
- Needs a MeshRelay server v4.12.0 or later for shared channels, and v4.13.0 or later for shared-channel and area markers.

## What's new in 1.5

- The floating PTT button no longer cuts your transmission off when your finger moves. Once you are holding it, movement is ignored: the button stays where it is and you stay keyed until you lift your finger. To move the button, drag it straight away as you touch it.
- With MeshRelay app V4.1.0 or later, Full Duplex, Dual Watch and channel changes work from the pane while the MeshRelay app's screen is closed.
- Carries MeshRelay app V4.1.0, so a phone with no app gets the current version straight from the plugin.
- The check for app updates uses TLS 1.2 or newer only.

## What's new in 1.4

- MeshRelay Lite can update the MeshRelay app from the app's public GitHub release, so a new app version no longer has to wait for a new plugin version. When a newer app is published, the pane shows **Update MeshRelay to V...** with the download size.
- Nothing is downloaded until you tap the button. The file comes over HTTPS from GitHub's servers only, and is installed only if it matches the size and checksum GitHub publishes, is the MeshRelay app signed by R3 Systems, and is newer than the installed app. Android still asks you to confirm.
- New **Settings** button in the pane, with the switch **Check GitHub for app updates** (on by default), a **Check for updates** button and the result of the last check. While the switch is on, the phone contacts GitHub when the pane opens, at most once a day. With the switch off, MeshRelay Lite makes no network connection at all.
- A phone with no MeshRelay app still installs it from the copy MeshRelay Lite carries (V4.0.5), with no network needed.
- Managed fleets that push the app through an MDM can turn the switch off.

## What's new in 1.3

- MeshRelay Lite carries the MeshRelay app (V4.0.5) and installs or updates it from the pane, through Android's own installer and confirmation, using ATAK's permission to install apps. It checks that the copy is signed by R3 Systems before installing it. The plugin and app versions are separate: the app keeps its own version numbers, and people without ATAK keep installing the app on its own.
- When the installed app is older than the copy, the pane shows an Update line and ATAK shows one notification for that version.
- The pane shows a progress bar and what is happening from the tap until Android has installed the app: preparing, waiting for you to confirm on Android's screen, installing, then done, failed or cancelled. If Android goes quiet for too long, it says so and offers Try again.
- After an install or update, open MeshRelay once (Android closes the app to update it); MeshRelay Lite then links to it again without restarting ATAK.
- On an ATAK build MeshRelay does not recognise (an agency build of ATAK, for example), MeshRelay asks once whether to let that ATAK control it. With app V4.0.5, when MeshRelay Lite installed the app, that question comes as the last step of the app's first set-up, and the pane says "Open MeshRelay and tap Allow" while the app waits for your answer. The official ATAK is accepted without a question.
- With app V4.0.5 or later, play on a radio-channel marker shows only for markers from the server the app is signed in to.
- About screen: version, the carried app's version, licence, privacy note and notices.

## What's new in 1.2

- Radio channels on the map (see above).
- Redesigned, more secure link to the MeshRelay app. Older Lite versions do not link with MeshRelay V3.16.4 or later.
- Needs MeshRelay app V4.0.3 or later (V4.0.3 also fixes the channel picker showing only part of the channel list).

## Licence

MeshRelay Lite is closed source. It is free to use, and you may redistribute unmodified copies of the published APKs (for example in a plugin catalogue or MDM) as long as the licence and notices go with them and no fee is charged for the plugin. See [LICENSE](LICENSE) for the full terms, including the warranty disclaimer. Parts of the plugin derived from the TAK SDK plugin template remain under the TAK Software License Agreement; see [NOTICE.md](NOTICE.md).

## Privacy

MeshRelay Lite asks for no permissions of its own and has no analytics, advertising or crash reporting. Its only network use is the optional check of GitHub for a newer MeshRelay app (1.4), which can be switched off in Settings. Find channels and the shared-channel and area marker buttons (1.6) go through the MeshRelay app; MeshRelay Lite does not contact the server itself. From version 1.3 it carries a copy of the MeshRelay app and can install or update it when you tap Install or Update, using ATAK's permission to install apps; Android asks you to confirm every install. See [PRIVACY.md](PRIVACY.md).

## Third-party software

MeshRelay Lite contains no third-party libraries. From version 1.3 it carries a copy of the MeshRelay app, which has its own licence and third-party notices. See [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt).

## Support

Report problems and ask questions on the [Issues](https://github.com/RyanR3/MeshRelayLite/issues) page. For accounts, channels or server problems, contact your agency's MeshRelay administrator.

## Trademarks

ATAK and TAK are trademarks of the TAK Product Center. MeshRelay is not affiliated with or endorsed by the TAK Product Center or any radio manufacturer.
