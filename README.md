# sliding_up_panel_custom
[![pub package](https://img.shields.io/pub/v/sliding_up_panel_custom.svg)](https://pub.dev/packages/sliding_up_panel_custom)
[![GitHub Stars](https://img.shields.io/github/stars/SiKirillo/sliding_up_panel_custom.svg?logo=github)](https://github.com/SiKirillo/sliding_up_panel_custom)
[![likes](https://img.shields.io/pub/likes/sliding_up_panel_custom.svg)](https://pub.dev/packages/sliding_up_panel_custom/score)
[![points](https://img.shields.io/pub/points/sliding_up_panel_custom.svg)](https://pub.dev/packages/sliding_up_panel_custom/score)

**IMPORTANT:** This is a fork of [akshathjain/sliding_up_panel](https://github.com/akshathjain/sliding_up_panel) with extra features. The goal is to keep it up to date with Dart/Flutter changes. Suggestions and PRs are welcome.

A draggable Flutter widget that makes implementing a SlidingUpPanel much easier! Based on the Material Design bottom sheet component, this widget works on both Android & iOS.

<p>
  <img width="220px" alt="Example App Closed" src="https://raw.githubusercontent.com/SiKirillo/sliding_up_panel_custom/master/assets/exampleclosed.png"/>
  <img width="220px" alt="Example App Open" src="https://raw.githubusercontent.com/SiKirillo/sliding_up_panel_custom/master/assets/exampleopen.png"/>
</p>

<br>

## Differences

Compared to [sliding_up_panel](https://pub.dev/packages/sliding_up_panel):

| Feature | Description |
|---------|-------------|
| **`PanelController` as `ChangeNotifier`** | Listen to panel position/state changes with `addListener` (useful for syncing FABs, overlays, etc.). |
| **Dynamic max height** | Change panel height at runtime via `PanelController.maxHeight`, `open(maxHeight:)`, or `animatePanelToMaxHeight()`. |
| **`onPanelMaxHeightUpdated`** | Callback when max height changes during animation/update. |
| **`onAttached`** | Fires once the controller is attached to a `SlidingUpPanel` instance. |
| **`SlidingUpPanelOptions`** | Panel knobs (`min`/`max` height, backdrop, parallax, snap point, …) live in one options object instead of a long constructor. |
| **`material_ui`** | Uses standalone [`material_ui`](https://pub.dev/packages/material_ui) instead of deprecated `package:flutter/material.dart` (Flutter 3.47+). |

## Installing

Requires Flutter **>=3.47.0**. Add the following to your `pubspec.yaml` file:

```yaml
dependencies:
  sliding_up_panel_custom: ^2.1.3
```

If your app still imports `package:flutter/material.dart`, migrate with:

```bash
flutter pub add material_ui
dart fix --apply --code=migrate_design_widgets
```

## How to use

Basic usage matches upstream [sliding_up_panel](https://pub.dev/packages/sliding_up_panel). In this fork, pass configuration through `options: SlidingUpPanelOptions(...)`, and use the controller APIs above for dynamic height and listeners.

Import UI widgets from `package:material_ui/material_ui.dart` (or keep using this package, which already depends on it).

See `example/lib/main.dart` for a full demo (map + expandable panel).
