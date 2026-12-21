# JS Tool (Android app)

A small app that opens the JS Tool page served by the programmer board, so it works like a normal app:
welcome screen -> finds the board -> shows the full interface. Support: 8249923108.

## What it does
- Welcome screen ("Welcome to JS Tool", dark theme, animated logo), then opens the board's page by itself.
- Uses the board's Wi-Fi even though it has no internet (the app binds itself to the Wi-Fi network, so mobile data does not get in the way).
- If the board cannot be reached: a clear screen with **Retry**, **Open Wi-Fi settings** and **Change board address**.
- Saves downloads of the page (IC dumps, backups, repaired files) to `Downloads/JS Tool` on the phone.
- File picker for loading .bin files, confirm/prompt dialogs, full-screen test patterns, screen stays on.

## Before you start
1. Flash the `.ino` to the board.
2. Join the phone to the board's Wi-Fi network `JS_Electronics_Programmer`.
   Android may ask "stay connected, no internet?" -> choose **Stay connected**.
3. Open the app.

## Build the APK (pick one)
**Android Studio:** File > Open this folder, wait for Gradle sync, then Build > Build APK(s).
The file is `app/build/outputs/apk/debug/app-debug.apk`.
(If Studio complains about the Gradle wrapper, set Settings > Build Tools > Gradle > "Use Gradle from: specified location"
or run `gradle wrapper --gradle-version 8.7` once in this folder.)

**GitHub (no PC needed):** make a new repository, upload everything in this folder (keep the `.github` folder),
open the **Actions** tab > "Build APK" > Run workflow. Download `JS-Tool-APK` from the finished run.

**Command line:** `gradle assembleDebug` (Gradle 8.7, JDK 17, Android SDK 34).

Install the debug APK on the phone (allow "install unknown apps" for your file manager).

## Settings
- Board address defaults to `192.168.4.1`. Change it on the error screen with "Change board address".
- Minimum Android version: 8.0.

This project was written but not compiled or run on a device in the authoring environment.
