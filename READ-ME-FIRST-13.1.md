Update 1.2: lihat CHANGES-1.2.md (Shizuku/Setelan terbatas, Island, anti patah-patah, workflow GitHub).

# Rezky Launcher 13.1 — corresponding source

This archive is supplied separately from the APK-only website.
Main license GPL-3.0-or-later; preserve upstream notices and LICENSE.
Modifications: Rezky. Upstream: Hoisly / Muhammadkarrel, repository https://github.com/karelavanza82-eng/infooo commit 7f88aae3baa70f60f041d58791e684919bf9bc0a.
Application code commit 6a161623eefe01600341f855d634b1825cba374d.
REZKY-CHANGES.md is the historical alpha adaptation note; the current 13.1 change notes are supplied alongside this archive. In 13.1 a four-stream in-launcher volume activity IS implemented.

## Build
Install Java 17 and Android SDK 37 with compatible Build Tools. Set JAVA_HOME and ANDROID_HOME and accept Android SDK licenses.
Run: bash gradlew --no-daemon --max-workers=1 :app:assembleDebug :app:testDebugUnitTest
In a 2 GB build host, first run :app:compileDebugKotlin, then assemble/tests in a fresh process using a 512 MiB Gradle heap (see gradle.properties).
Gradle wrapper and dependencies require network on a fresh machine.
No private signing key is included. Your debug APK uses your own debug certificate and cannot update an installed APK signed with another key.

## Validation
323 JVM tests passed; assembled debug APK signature and packaged manifest checked. No physical-device, emulator, FPS, battery or runtime RAM validation; full lint not completed.
Mode nyaman defaults on and can be reversed in General. This source retains the full app baseline; data/hotspot, biometric, lockscreen, overlay and gesture behavior still depends on Android and OEM.
