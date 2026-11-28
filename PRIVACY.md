# MeshRelay Lite privacy note

This note describes what MeshRelay Lite (plugin version 1.2), an ATAK plugin, does with your data. It is published by R3 Systems, the maker of the plugin.

## In short

- MeshRelay Lite has no network access of its own and asks for no permissions of its own. It sends nothing to R3 Systems or to anyone else.
- No analytics, no advertising, no crash reporting, no tracking.
- It only controls the MeshRelay app on the same phone. Everything that leaves the phone is sent by the MeshRelay app, and is covered by the [MeshRelay app's privacy note](https://github.com/RyanR3/MeshRelay/blob/main/PRIVACY.md).

## How it works

- MeshRelay Lite runs inside ATAK and talks only to the MeshRelay app (`com.pushtotalk.app`) on the same phone. Before it sends the app anything, it checks that the app is signed with the MeshRelay signing certificate, so another app cannot pose as MeshRelay.
- It sends the app your commands: push-to-talk pressed and released, channel and dual-watch choices, Full Duplex, volume, and play or stop on a radio-channel marker.
- It receives from the app what it shows you: connection state, the channel list, who is talking, your callsign and the selected channel.
- Your sign-in, channel keys and settings stay in the MeshRelay app. MeshRelay Lite does not store them.
- Pressing PTT in MeshRelay Lite makes the MeshRelay app transmit your voice, exactly as if you pressed PTT in the app.

## Permissions

MeshRelay Lite declares no Android permissions. Because it runs inside ATAK, what it shows on screen (including the floating PTT button) is shown by ATAK. The microphone, network and other permissions used for talking belong to the MeshRelay app.

## Contact

- For your account, recordings or transcripts held on a server: contact the operator of that server: your agency's administrator, or R3 Systems where it hosts the server for your agency.
- For the plugin itself: open an issue at <https://github.com/RyanR3/MeshRelayLite/issues>.
