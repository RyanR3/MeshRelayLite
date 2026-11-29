# NOTICE: MeshRelay Lite

Copyright (c) 2025-2026 R3 Systems. MeshRelay Lite is licensed under the terms in [LICENSE](LICENSE).

## TAK Software

MeshRelay Lite is an ATAK plugin, distributed for use with the TAK Software (ATAK-CIV and the TAK SDK), which is licensed by its owners under the TAK Software License Agreement. The plugin does not include ATAK or any part of the TAK SDK libraries; ATAK provides them at run time.

The plugin was started from the plugin template that ships with the TAK SDK. The parts listed below were derived from that template. They remain under the TAK Software License Agreement, and R3 Systems' licence covers only its changes to them. All other parts of the plugin are original work of R3 Systems.

Parts derived from the TAK SDK plugin template (paths in the plugin's source):

| Part | Notes |
|---|---|
| `app/src/main/java/.../plugin/MeshRelayLitePlugin.java` | Plugin entry class, started from the template's `PluginTemplate.java` (plugin lifecycle, toolbar button and pane set-up); the rest of the class is R3 Systems' work |
| `app/src/main/AndroidManifest.xml` | Plugin discovery activity and template manifest entries |
| `app/src/main/assets/plugin.xml` | Plugin descriptor |
| `app/src/main/res/layout/main_layout.xml` | Started from the template's pane layout, since rewritten |
| `app/src/main/res/values/colors.xml`, `strings.xml` | Template resource files (extended) |
| `app/build.gradle`, `build.gradle`, `settings.gradle`, `gradle.properties`, `gradle/versions.gradle`, `gradle/typst.gradle`, `template.local.properties` | Template build files (adapted) |
| `app/proguard-gradle.txt`, `app/proguard-gradle-repackage.txt` | Template ProGuard configuration (adapted) |

The plugin's build uses the Gradle Wrapper (`gradlew`, `gradlew.bat`, `gradle/wrapper/`), which is licensed under the Apache License, Version 2.0, and is not part of the plugin APK.

## Third-party libraries

MeshRelay Lite contains no third-party libraries. See [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt).

## The MeshRelay app inside the plugin

From version 1.3 the plugin carries a copy of the MeshRelay app (`app/src/main/assets/meshrelay-app.apk`), exactly as R3 Systems publishes it, so it can install or update the app. That copy is a separate application, licensed under its own licence (<https://github.com/RyanR3/MeshRelay>). The third-party components inside it, and their licences, are listed in the app's own THIRD_PARTY_LICENSES.txt and in its About screen. The plugin never loads or runs the copy; it only hands it to Android's installer.

## Trademarks

ATAK and TAK are trademarks of the TAK Product Center. MeshRelay is not affiliated with or endorsed by the TAK Product Center or any radio manufacturer.
