# MeshRelay Lite (ATAK Plugin)

MeshRelay Lite puts the MeshRelay push-to-talk app's controls inside [ATAK](https://tak.gov). It has no server connection of its own: it controls the MeshRelay app running on the same phone, so one sign-in covers both.

## Features

- Push-to-talk from inside ATAK, including a floating on-screen PTT button
- Channel picker showing the same channels as the MeshRelay app, with the app in the background
- Dual watch: choose the second channel and talk on either
- Status at a glance: connected, who is talking, your callsign, the selected channel
- Volume control
- Radio channels on the map: a radio (LMR) channel bridged by the MeshRelay server can appear in ATAK as a map marker. Tap it and press play in the radial menu to listen in the background; press stop to end. The marker shows "(listening)" and a blue ring pulses around it while audio is coming through. Listen-only.

## Requirements

- ATAK 5.6, 5.7 or 5.8 CIV (official tak.gov / Play Store build)
- The [MeshRelay app](https://github.com/RyanR3/MeshRelay) V4.0.3 or later on the same phone, signed in to a server
- Radio channel markers need a MeshRelay server that publishes them

## Installation

1. Download the APK for your ATAK version from [Releases](https://github.com/RyanR3/MeshRelayLite/releases) (current: 1.2)
   - ATAK 5.6: `ATAK-Plugin-MeshRelayLite-1.2--5.6.0-civ-release.apk`
   - ATAK 5.7: `ATAK-Plugin-MeshRelayLite-1.2--5.7.0-civ-release.apk`
   - ATAK 5.8: `ATAK-Plugin-MeshRelayLite-1.2--5.8.0-civ-release.apk`
2. Install the APK, then load and enable MeshRelay Lite in ATAK (Plugins)
3. Open the MeshRelay app once and sign in; approve the link to ATAK when asked

## Related

- [MeshRelay app](https://github.com/RyanR3/MeshRelay): Android push-to-talk app
- [MeshRelay ATAK Plugin](https://github.com/RyanR3/MeshRelayTAK): the full plugin, with its own server connection
- [MeshRelay Server](https://github.com/RyanR3/MeshRelayServer)
