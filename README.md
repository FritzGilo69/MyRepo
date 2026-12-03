# Android Emulator Regression Harness

This repository runs an isolated Android 15 (API 35) emulator regression against a pinned commit of `FritzGilo69/android_video_downloader`. It checks the build and JVM unit-test task, installs the APK on a Pixel 2 virtual device, verifies cold launch and Android `ACTION_SEND` / `ACTION_VIEW` URL handoff, scans recent logcat for fatal crashes, and uploads the APK plus emulator evidence.

Run manually from **Actions → Android Emulator Regression → Run workflow**. Update the pinned source commit in `.github/workflows/android-emulator-regression.yml` whenever the downloader changes.
