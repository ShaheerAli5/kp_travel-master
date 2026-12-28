# KP Travel — Trip Planning & Booking

A Flutter travel-planning application for exploring trip options, preparing a budget and managing booking-related information.

## Features

- Trip planning form with destination, date, guest and budget inputs
- Booking and profile screens
- Account sign-in, verification and registration flows
- Firebase packages for authentication, document storage and media

## Technology stack

Flutter · Dart · Firebase Auth · Cloud Firestore · Firebase Storage · SharedPreferences

## Getting started

### Prerequisites

- Flutter SDK and Dart compatible with [the project manifest](pubspec.yaml) (Dart constraint: `^3.6.1`).
- A supported device/emulator and the required platform development tools.
- Set up an authorized Firebase project and its platform configuration before testing authentication or data-backed features. Review the app's Firebase initialization and dependencies in `pubspec.yaml`.

### Run locally

```bash
git clone https://github.com/ShaheerAli5/kp_travel-master.git
cd kp_travel-master
flutter pub get
flutter run
```

### Development checks

```bash
flutter analyze
flutter test
```

## Code overview

- [`lib/main.dart`](lib/main.dart)
- [`lib/screens/`](lib/screens/)
- [`lib/calculation.dart`](lib/calculation.dart)

## Project status

Booking screens and sample information are present. A live reservation/payment service has not been verified.

Setup commands are provided as a development guide; a build or live deployment has not been verified as part of this documentation update.
