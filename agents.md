# agents.md

Project map for developers and AI coding assistants.

## Project Overview

**sliding_up_panel_custom** — Flutter package (pure Dart UI widget) that provides a draggable Material-style sliding-up panel for Android and iOS.

- Fork of [akshathjain/sliding_up_panel](https://github.com/akshathjain/sliding_up_panel) with extra features (see README Differences)
- No native plugins — only Flutter/Dart; Android/iOS folders live under `example/` for the demo app
- Target Flutter **3.47.9** (Dart 3.13.7) · package version in root `pubspec.yaml`
- UI via **`package:material_ui`** (not deprecated `package:flutter/material.dart`)

### Fork extras vs upstream

- `PanelController` notify listener
- Changeable panel max height (`PanelController` / animate APIs)
- `onAttached` callback
- `onPanelMaxHeightUpdated` callback

## Setup & Build

```bash
# from repo root
flutter pub get

# run the example (demo app)
cd example
flutter pub get
flutter run
```

Analyze:

```bash
flutter analyze
cd example && flutter analyze
```

No git submodules. No Firebase / flavors. Example uses path dependency on the package (`sliding_up_panel_custom: path: ../`).

## Repository Layout

| Path | Role |
|------|------|
| `lib/sliding_up_panel_custom.dart` | Public library barrel (`export 'src/panel.dart'`) |
| `lib/src/panel.dart` | `SlidingUpPanel`, `PanelController`, `SlidingUpPanelOptions`, enums |
| `example/` | Demo Flutter app (map + panel UI) |
| `example/lib/main.dart` | Example entry — `SlidingUpPanelExample` / `HomePage` |
| `example/android/`, `example/ios/` | Native hosts for the example only |
| `README.md`, `CHANGELOG.md` | Package docs and release notes |

## Key Entry Points

| File | Purpose |
|------|---------|
| `lib/src/panel.dart` | Core widget API consumers import via the barrel |
| `example/lib/main.dart` | Runnable demo (`flutter_map`, `cached_network_image`) |

## Architecture

- **Type:** publishable Flutter package — UI-only, no platform channels
- **API surface:** `SlidingUpPanel` + optional `PanelController` + `SlidingUpPanelOptions`
- **State:** internal `StatefulWidget` animation/gesture logic; consumers drive open/close via `PanelController`
- **Example deps:** `flutter_map`, `latlong2`, `cached_network_image` (demo only, not package deps)

## Native (example app)

Aligned with Flutter **3.47.9** template / recent apps (`uzbat-seller`, `health-food-app-flutter`):

| Layer | Versions / notes |
|-------|------------------|
| Android Gradle | Wrapper **9.3.1+** |
| AGP | **9.1.0** (`com.android.application`) |
| Kotlin | **2.4.0** |
| Java | **17** |
| Flags | `android.newDsl=false`, `android.builtInKotlin=false` in `gradle.properties` |
| iOS | Deployment target **15.0** · standard `Podfile` |

Package itself has no `android/` / `ios/` plugin code to maintain.

## Meta

Match surrounding code style; minimize diff scope. Destructive git/shell commands require user approval.
