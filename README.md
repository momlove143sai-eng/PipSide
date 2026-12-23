# PipSide — Bunny Nexus

## Android build

The GitHub Actions workflows discover the highest-version `Bunny-Nexus-*-Offline*.zip` source archive in the repository root. They validate the ZIP, extract it into a clean temporary directory, run `testDebugUnitTest` and `assembleDebug`, and upload the APK artifact only when the build succeeds.

To build manually, open GitHub Actions and run **Build APK** or **Bunny Android CI**. No version-specific archive name is hard-coded in the workflow.

The current source package is `Bunny-Nexus-11-Forge-Offline.zip`. Offline app features do not require a cloud API key.

A successful archive check or Kotlin smoke test is not the same as a successful Android APK build. Treat the APK as verified only after the Gradle test and assemble steps pass and the APK artifact is present.
