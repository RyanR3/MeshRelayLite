# MeshRelay Lite privacy note

This note describes what MeshRelay Lite (plugin version 1.6), an ATAK plugin, does with your data. It is published by R3 Systems, the maker of the plugin.

## In short

- MeshRelay Lite asks for no permissions of its own and sends nothing to R3 Systems. Its only network use is the optional check of GitHub for a newer MeshRelay app, described below, which goes through ATAK's network access and can be switched off.
- No analytics, no advertising, no crash reporting, no tracking.
- It only controls the MeshRelay app on the same phone. Apart from that update check, everything that leaves the phone is sent by the MeshRelay app, and is covered by the [MeshRelay app's privacy note](https://github.com/RyanR3/MeshRelay/blob/main/PRIVACY.md).
- MeshRelay Lite carries a copy of the MeshRelay app and can install or update it on the phone. From version 1.4 it can also download a newer MeshRelay app from the app's public GitHub release. It installs only when you tap Install or Update, using ATAK's permission to install apps, and Android asks you to confirm every install.

## How it works

- MeshRelay Lite runs inside ATAK and talks only to the MeshRelay app (`com.pushtotalk.app`) on the same phone. Before it sends the app anything, it checks that the app is signed with the MeshRelay signing certificate, so another app cannot pose as MeshRelay.
- It sends the app your commands: push-to-talk pressed and released, channel and dual-watch choices, Full Duplex, volume, and play or stop on a radio-channel marker.
- It receives from the app what it shows you: connection state, the channel list, who is talking, your callsign and the selected channel. With MeshRelay app V4.0.5 or later it also receives the public identity key of the server the app is signed in to, only to offer play on that server's radio-channel markers; it does not save or show it.
- If the ATAK on the phone needs your approval in the MeshRelay app (development and agency builds of ATAK do; the official ATAK does not), MeshRelay app V4.0.5 or later tells MeshRelay Lite only that it is waiting for your answer, or that you said no, so the pane can tell you. Until you allow that ATAK, it receives nothing else from the app.
- With MeshRelay app V4.2.0 or later it also sends and receives what Find channels and the shared-channel and area markers need; see "Shared channels and map markers (1.6)" below.
- Your sign-in, channel keys and settings stay in the MeshRelay app. MeshRelay Lite does not store them.
- Pressing PTT in MeshRelay Lite makes the MeshRelay app transmit your voice, exactly as if you pressed PTT in the app.

## Shared channels and map markers (1.6)

- Find channels: the search text you type (sent as you type, after a short pause) and the area you pick are passed to the MeshRelay app, which asks the server it is signed in to. Opening Find channels runs a search straight away, for every channel or for the area you picked. MeshRelay Lite does not contact the server itself. The app sends back, for each channel found, its name, number, area, kind, whether you can talk on it and whether you already keep it. Add and Remove are passed to the app the same way, which makes the change on the server.
- Shared-channel and area markers come to ATAK from the TAK server ATAK is connected to, like any other map item. MeshRelay Lite reads the MeshRelay details on those markers (channel or area, channel number and name, and the key of the MeshRelay server the marker belongs to).
- MeshRelay Lite shows its buttons only on markers that carry a MeshRelay server key, and acts only on a marker whose key matches the server the MeshRelay app is signed in to; a press on any other marker is refused. When you open the menu of a shared-channel marker from that server, it asks the app to look the channel up on that server (number, name, area, whether you can talk, whether you keep it, and its position, used only to warn you when the marker is not where the server says), so that a press a moment later can be answered at once. Nothing else happens until you press a button.
- Listen, Stop and Make my channel are passed to the app, which does them. Listening from a marker is temporary: it ends when you press Stop, and the app also ends it on its own shortly after MeshRelay Lite stops renewing it (for example when ATAK closes). Make my channel asks the app to make that channel your selected channel.
- An area marker's button opens Find channels filtered to that area, which searches it as above.
- MeshRelay Lite keeps the results and lookups only in memory while ATAK runs, and does not save the search text. Which shared channels you keep is stored by the MeshRelay app and the server, not by MeshRelay Lite.

## Installing and updating the MeshRelay app

- The plugin includes the MeshRelay app exactly as R3 Systems publishes it. Its version is shown in MeshRelay Lite's About screen.
- MeshRelay Lite reads which version of the MeshRelay app is installed, and who signed it, to decide whether to offer Install (the app is missing) or Update (the installed app is older than the copy it carries). It never offers to install an older or the same version.
- Before installing, it checks that the copy it carries is the MeshRelay app signed by R3 Systems, and refuses otherwise. The install goes through Android's own installer, using ATAK's permission to install apps; Android asks you to confirm each install, and the first time it may ask you to allow ATAK to install apps.
- For the install, the copy is written briefly to ATAK's temporary storage on the phone and deleted afterwards. Installing the carried copy downloads nothing and sends nothing anywhere.
- When the installed app is older than the copy it carries, MeshRelay Lite shows one ATAK notification for that version. To show it only once, it remembers in ATAK's settings on the phone which version it last announced.

## Checking GitHub for app updates (1.4)

- MeshRelay Lite's Settings has a switch, "Check GitHub for app updates". It is on by default and kept in ATAK's settings on the phone.
- While it is on, opening the MeshRelay Lite pane makes the phone send one request over HTTPS to GitHub (`api.github.com`) for the latest public release of the MeshRelay app, at most once a day. "Check for updates" in Settings asks again on demand.
- The request carries a generic "MeshRelayLite" identifier with the plugin's version number and no account, token, device identifier, location or other information about you. GitHub, like any website, sees the phone's network address; see [GitHub's privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).
- MeshRelay Lite stores on the phone only when it last checked and what it found.
- If a newer MeshRelay app is available, the pane offers "Update MeshRelay". Nothing is downloaded until you tap it. The file then comes over HTTPS from GitHub's servers only, is written briefly to ATAK's temporary storage, and is deleted afterwards.
- The downloaded file is installed only if it is the MeshRelay app signed by R3 Systems, is newer than the installed app, and matches the size and checksum GitHub publishes for it. Android asks you to confirm the install.
- When the switch is off, MeshRelay Lite makes no network connection at all.

## Permissions

MeshRelay Lite declares no Android permissions. Because it runs inside ATAK, what it shows on screen (including the floating PTT button and the update notification) is shown by ATAK, installing the MeshRelay app uses ATAK's permission to install apps, and the GitHub update check uses ATAK's network access. The microphone, network and other permissions used for talking belong to the MeshRelay app.

## Contact

- For your account, recordings or transcripts held on a server: contact the operator of that server: your agency's administrator, or R3 Systems where it hosts the server for your agency.
- For the plugin itself: open an issue at <https://github.com/RyanR3/MeshRelayLite/issues>.
