# HKUST Scheduler (Time Planner Android)

Android build of HKUST Scheduler, built with Tauri 2, React 19, TypeScript, Rust, and Kotlin.

## Features

- Calendar (Day / Week / Compact Month / Events), Courses with per-course Exams, Activities (one-time & weekly / odd / even recurring), and To Do (Canvas ICS feed + personal tasks)
- LAN sync with Windows PC authority via QR code scan-to-pair or mDNS discovery
- Native Android system event start notifications with multiple configurable lead times and a lightweight persistent push service
- Native Material 3 Expressive home-screen AppWidget and Material You / wallpaper dynamic theming

## Requirements

- Node.js + npm
- Rust toolchain with `aarch64-linux-android` target
- Android SDK / NDK and Java 17
- Tauri Android project under `src-tauri/gen/android`

## Development

```powershell
npm install
npm run dev
```

## Build Release APK

Configure `src-tauri/gen/android/key.properties` with your signing keystore, then run:

```powershell
npx tauri android build --apk --target aarch64
```

The Android platform entry point is fixed to `src/platform/android.tsx`. Windows mail, AI execution, desktop-widget, and Windows-only project files live in the separate PC repository (`ChaunSh/time-planner-pc`).
