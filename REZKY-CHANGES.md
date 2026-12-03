# Rezky Launcher — Hoisly edition alpha01

Based on Hoisly commit `7f88aae3baa70f60f041d58791e684919bf9bc0a`.
Upstream repository: https://github.com/karelavanza82-eng/infooo
Upstream About credit: Muhammadkarrel. Modifications: Rezky.
Main code license: GPL-3.0-or-later. Upstream copyright and license notices remain applicable.

## Adaptation
- Separate application id `com.rezky.hoisly`, version13.0.0-alpha01 / code13001; original v12 project is untouched.
- Home, widget gallery, App Library and Control Center foundation retained from Hoisly, rather than the rejected v12 UI.
- Cooler ink/cyan palette, quieter glass rim/chromatic aberration, higher secondary-text opacity, compact Settings dimensions.
- Music-first default Control Center preset named Rezky Flow; additional presets remain available.
- Rezky icon and About; upstream source and repository-account links. Repository account is not asserted to be the author's personal account.
- Restricted/unknown font binaries removed; former resource names are aliases to OFL Inter. Full Inter OFL included in assets and License UI.
- Unverified bundled iOS icon artwork removed. Installed applications retain their own icons. Abstract lockscreen wallpaper and three small glyphs are newly authored replacements.
- Additional `com.akira.island` fork, its assets/AIDL and updater removed; original Hoisly Island implementation retained. Source navigation points back to its original settings screen. No misleading upstream auto-installer for the new package.
- Removed call-log, contacts, answer-calls, activity-recognition, APK-install and exact-alarm permissions associated with the excluded subsystem. This does not mean the app has no sensitive permissions: accessibility, notification access, wallpaper/all-files access, phone state and optional Shizuku still require explanation and consent.
- Strict navigation trapping/bouncing removed, including its idle-whitelisting behavior. Android remains the security boundary.
- Locked-camera path uses only the secure camera intent. No ordinary camera fallback while locked.
- Generic lock icon, not a claimed in-display fingerprint sensor. Android selects available PIN/pattern/biometric methods.
- Compressed DEX packaging reduces alpha download size; not a runtime performance claim.

## Scope and limits
This is an early debug test build, not a stable release. No physical TECNO Spark10 / HiOS or emulator validation has occurred. No FPS, battery or runtime RAM measurements. Successful compilation and JVM tests are not proof of gesture, camera-return, authentication, widget or overlay correctness on a device.

Standalone multi-stream volume matching the supplied video is NOT implemented in this alpha. Mobile data/hotspot seamless switching is NOT guaranteed without supported privileged access. Android's secure keyguard can still appear. Lockscreen customization remains off by default and should not be mistaken for an independent secure keyguard.

## Building
Java17 and Android SDK37 are required, as pinned by upstream; Gradle wrapper9.8.1, AGP9.4.1, Kotlin2.4.21. Dependencies resolve from the configured repositories. Configure ANDROID_HOME or an untracked local.properties. No signing key is distributed: debug builds generate/use the builder's own debug certificate.

Normal: `bash gradlew --no-daemon --max-workers=1 :app:assembleDebug :app:testDebugUnitTest`

In a 2GB build environment, a cold compile and packaging in one process can exceed memory. Compile first with the checked-in low-memory settings, then run packaging in a fresh process with a smaller heap if necessary. This is a build-host limit, not a statement about 4GB Android runtime behavior.

## Distribution
The APK-only website is not modified or supplied with a source ZIP. When distributing this GPL-derived APK, provide the accompanying complete corresponding-source archive through a separate compliant channel, with LICENSE and build instructions intact. This local workspace delivery supplies source separately; no public source repository has been created or uploaded.
