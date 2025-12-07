# app_mobile

Flutter App

## Getting Started

use context.setLocale(Locale('ar')); to change the locale to Arabic

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Lab: Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Cookbook: Useful Flutter samples](https://docs.flutter.dev/cookbook)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.

##  flutter pub run build_runner build --delete-conflicting-outputs

flutter clean
rm -rf ios/Pods ios/Podfile.lock
flutter pub get
cd ios
pod install
cd ..
flutter run --release

flutter run

flutter run --release

open -a Simulator
flutter run
# app_store
