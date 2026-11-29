# MeshRelay Lite privacy note

This note describes what MeshRelay Lite (plugin version 1.3), an ATAK plugin, does with your data. It is published by R3 Systems, the maker of the plugin.

## In short

- MeshRelay Lite has no network access of its own and asks for no permissions of its own. It sends nothing to R3 Systems or to anyone else.
- No analytics, no advertising, no crash reporting, no tracking.
- It only controls the MeshRelay app on the same phone. Everything that leaves the phone is sent by the MeshRelay app, and is covered by the [MeshRelay app's privacy note](https://github.com/RyanR3/MeshRelay/blob/main/PRIVACY.md).
- MeshRelay Lite carries a copy of the MeshRelay app and can install or update it on the phone. It does so only when you tap Install or Update, using ATAK's permission to install apps, and Android asks you to confirm every install.

## How it works

- MeshRelay Lite runs inside ATAK and talks only to the MeshRelay app (`com.pushtotalk.app`) on the same phone. Before it sends the app anything, it checks that the app is signed with the MeshRelay signing certificate, so another app cannot pose as MeshRelay.
- It sends the app your commands: push-to-talk pressed and released, channel and dual-watch choices, Full Duplex, volume, and play or stop on a radio-channel marker.
- It receives from the app what it shows you: connection state, the channel list, who is talking, your callsign and the selected channel. With MeshRelay app V4.0.5 or later it also receives the public identity key of the server the app is signed in to, only to offer play on that server's radio-channel markers; it does not save or show it.
- If the ATAK on the phone needs your approval in the MeshRelay app (development and agency builds of ATAK do; the official ATAK does not), MeshRelay app V4.0.5 or later tells MeshRelay Lite only that it is waiting for your answer, or that you said no, so the pane can tell you. Until you allow that ATAK, it receives nothing else from the app.
- Your sign-in, channel keys and settings stay in the MeshRelay app. MeshRelay Lite does not store them.
- Pressing PTT in MeshRelay Lite makes the MeshRelay app transmit your voice, exactly as if you pressed PTT in the app.

## Installing and updating the MeshRelay app

- The plugin includes the MeshRelay app exactly as R3 Systems publishes it. Its version is shown in MeshRelay Lite's About screen.
- MeshRelay Lite reads which version of the MeshRelay app is installed, and who signed it, to decide whether to offer Install (the app is missing) or Update (the installed app is older than the copy it carries). It never offers to install an older or the same version.
- Before installing, it checks that the copy it carries is the MeshRelay app signed by R3 Systems, and refuses otherwise. The install goes through Android's own installer, using ATAK's permission to install apps; Android asks you to confirm each install, and the first time it may ask you to allow ATAK to install apps.
- For the install, the copy is written briefly to ATAK's temporary storage on the phone and deleted afterwards. Nothing is downloaded and nothing is sent anywhere.
- When the installed app is older than the copy it carries, MeshRelay Lite shows one ATAK notification for that version. To show it only once, it remembers in ATAK's settings on the phone which version it last announced.

## Permissions

MeshRelay Lite declares no Android permissions. Because it runs inside ATAK, what it shows on screen (including the floating PTT button and the update notification) is shown by ATAK, and installing the MeshRelay app uses ATAK's permission to install apps. The microphone, network and other permissions used for talking belong to the MeshRelay app.

## Contact

- For your account, recordings or transcripts held on a server: contact the operator of that server: your agency's administrator, or R3 Systems where it hosts the server for your agency.
- For the plugin itself: open an issue at <https://github.com/RyanR3/MeshRelayLite/issues>.
