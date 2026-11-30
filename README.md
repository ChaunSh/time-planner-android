# Time Planner Android

Android build of Course Planner, built with Tauri 2, React 19, TypeScript and Rust.

## Requirements

- Node.js + npm
- Rust toolchain with the Android target
- Android SDK / NDK and Java 17
- Tauri Android project under `src-tauri/gen/android`

## Development

```powershell
npm install
npm run dev
```

## Build

```powershell
npm run tauri android build -- --debug --apk --target aarch64
```

The Android platform entry point is fixed to `src/platform/android.tsx`. Windows
mail, desktop-widget and Windows-only project files live in the separate PC
repository.
