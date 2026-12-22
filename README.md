# PipSide — Bunny Nexus 10

The repository is prepared for the Bunny Nexus 10 offline source build.

## Build Bunny Nexus 10

1. Upload `Bunny-Nexus-10-Offline-Source.zip` to the repository root.
2. Commit it to `main`.
3. GitHub Actions automatically runs **Bunny Android CI**.
4. The workflow validates and extracts the source archive, runs `testDebugUnitTest` and `assembleDebug`, then uploads the `bunny-debug-apk` artifact.

The previous workflows that attempted to run the missing `scripts/fetch-models.sh` command are disabled. The offline source package does not require model downloads or API keys.

A successful Kotlin-only local smoke test is not the same as a successful Android APK build. Use the GitHub Actions result as the APK build verification.
