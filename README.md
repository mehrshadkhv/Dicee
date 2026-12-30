[English](README.md) | [فارسی](README.fa.md)

# Dicee

[![Flutter](https://img.shields.io/badge/Flutter-3.47%2B-02569B?logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-%3E%3D3.4.4-0175C2?logo=dart&logoColor=white)](https://dart.dev)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A simple, lightweight two-dice roller built with Flutter. Tap either die on screen to roll both dice at once and generate a new random pair from 1 to 6.

## Screenshots

| App Icon | Splash Screen | Initial State | After Rolling |
| :---: | :---: | :---: | :---: |
| <img src="screenshots/logo.png" width="200" alt="Dicee app icon on Android home screen"/> | <img src="screenshots/splash_screen.png" width="200" alt="Dicee splash screen"/> | <img src="screenshots/main_screen.png" width="200" alt="Initial screen showing two dice on 1"/> | <img src="screenshots/main_screen(1).png" width="200" alt="Rolled dice showing 2 and 3"/> |

A short screen recording of the app in action is also available here: [Watch demo video](screenshots/A_short_video_of_the_application.mp4).

## Key Features

- **Dual-dice roll on tap:** Displays two dice side by side; tapping either the left or right die rolls both at the same time.
- **Random face generation:** Uses `dart:math`'s `Random().nextInt(6) + 1` to pick an independent value between 1 and 6 for each die.
- **Responsive side-by-side layout:** Uses `Row` with `Expanded` widgets so both dice scale evenly across different screen widths.
- **Custom launcher icon and splash screen:** Configured with dedicated app icons and launch screens for Android and iOS.
- **Cross-platform project setup:** Includes platform targets for Android, iOS, and Web.

## Tech Stack & Architecture

Because Dicee is a single-screen utility app, the entire application code lives cleanly in `lib/main.dart` without unnecessary boilerplate or external state libraries.

### Project Structure

```text
Dicee/
├── lib/
│   └── main.dart              # App entry point, MaterialApp scaffold, and DicePage widget
├── images/
│   ├── dice1.png              # Dice face assets (1 through 6)
│   ├── dice2.png
│   ├── dice3.png
│   ├── dice4.png
│   ├── dice5.png
│   └── dice6.png
├── screenshots/               # App screenshots and short demo video
├── android/                   # Android host project (Gradle 9.5.0, AGP 9.3.1, Kotlin 2.4.20)
├── ios/                       # iOS host project
├── web/                       # Web host files
├── analysis_options.yaml      # Dart analyzer & lint configuration
└── pubspec.yaml               # Dependencies and asset declarations
```

### State Management

- Uses Flutter's built-in `StatefulWidget` (`DicePage`) with `setState()`.
- `_DicePageState` holds two integer fields (`leftDiceNumber` and `rightDiceNumber`), both initialized to `1`. Calling `changeDiceFace()` updates both values inside `setState()`, which rebuilds the `Image.asset` widgets with the corresponding `images/diceN.png` files.

### Main Dependencies (`pubspec.yaml`)

- **`material_ui`** — Material Design widgets and theming (`MaterialApp`, `Scaffold`, `AppBar`, `TextButton`).
- **`cupertino_icons`** — iOS-style icon font assets.
- **`dart:math`** — Built-in Dart library used for random dice value generation.
- **`flutter_lints`** *(dev dependency)* — Recommended Dart and Flutter lint rules enabled via `analysis_options.yaml`.

## Getting Started

### Prerequisites

- Flutter SDK (`3.47.0` or newer; verified on `3.50.0`)
- Dart SDK (`>=3.4.4 <4.0.0`)
- Android Studio / Xcode / Chrome depending on your target platform
- For Android builds: JDK 17+ (tested with Android Studio's bundled JBR / Java 25)

### Installation & Running

1. Clone the repository:

```bash
git clone https://github.com/mehrshadkhv/Dicee.git
cd Dicee
```

2. Fetch project dependencies:

```bash
flutter pub get
```

3. Run the app on a connected device, emulator, or browser:

```bash
flutter run
```

> No code generation step (such as `build_runner`) is required for this project.

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
