<p align="center"><picture>
  <source media="(max-width: 600px)" srcset="docs/header-phone.svg">
  <img src="docs/header.svg" width="960" alt="CAMINFO. A phone shows temperature, humidity and gas, and the values change as new readings come in.">
</picture></p>

I'm not working on this anymore. The code is here as I left it.

# CAMINFO

The Android app (CamInfo) for [CAM](https://github.com/desmonub/CAM). It listens to `Temperature`, `Humidity` and `Gas` in a Firebase Realtime Database and shows a value for each. The screen also carries the name Anemosphere. The car from the same build is in [CED](https://github.com/desmonub/CED).

## Requirements

- Android Studio with JDK 11, Gradle 7.4, Android Gradle Plugin 7.3.1
- A phone or emulator on Android 8.1 (API 27) or later
- A Firebase project with a Realtime Database

## Setup

1. In the Firebase console, add an Android app with the package name `com.example.camifno`.
2. Download its `google-services.json` and replace `app/google-services.json`, which only holds placeholders. Don't commit yours.
3. Open the folder in Android Studio and run it.

The app does not sign in, so the database rules have to allow reading those three paths without authentication.

## Known problems

- The value shown is not reliably the latest one. The app splits the text form of the whole node and picks a fixed position, and Firebase does not promise the order of that map.
- If one of the three nodes is empty, the app will crash.
- The build setup dates from 2022. I have not rebuilt it recently.
