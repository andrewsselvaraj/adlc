---
name: flutter-skeleton
description: Create the Flutter app (flutter_app/) for a PHP migration that runs on Android, iOS, web, Windows, macOS and Linux - packages (riverpod, go_router, dio, secure storage), folder structure, theme taken from the PHP CSS, API base URL via --dart-define. Use once, before building any Flutter screen.
argument-hint: [app name]
---

# Flutter skeleton

## Concept

One Flutter codebase builds for phone, tablet, browser and desktop. This skill sets
up the empty app and the shared pieces every screen will use, once.

| Need | Package | Why |
|---|---|---|
| State | `flutter_riverpod` | screens read data from providers; easy to fake in tests |
| Navigation | `go_router` | real URLs on web, role-based redirects |
| HTTP | `dio` | interceptors add the token and handle 401 in one place |
| Token storage | `flutter_secure_storage` | keychain/keystore on devices |
| Formatting | `intl` | dates, numbers |
| Tests | `mocktail` | fake repositories |

Models are written by hand (`fromJson`), so there is no code-generation step to learn.

## Steps

1. `flutter --version`. If Flutter is missing, stop and tell the user.
2. Create the app:

   ```
   flutter create --org <reverse-domain> --project-name <snake_name> \
     --platforms=android,ios,web,windows,macos,linux flutter_app
   ```

3. `flutter pub add flutter_riverpod go_router dio flutter_secure_storage intl`
   `flutter pub add --dev mocktail` (this picks current versions; don't hand-write them).
4. Create the folders:

   ```
   lib/
     main.dart            ProviderScope + MaterialApp.router
     app/   router.dart  theme.dart  env.dart
     core/  api/  auth/  util/
     shared/ widgets/  layout/
     features/<area>/  data/  application/  presentation/
   ```

5. `app/env.dart`:

   ```dart
   const apiBaseUrl = String.fromEnvironment('API_BASE_URL', defaultValue: 'http://localhost:8080');
   ```

   Run it with `flutter run -d chrome --dart-define=API_BASE_URL=http://localhost:8080`.
   The Android emulator reaches the host at `http://10.0.2.2:8080`. Note that in
   `flutter_app/README.md`.
6. `app/theme.dart`: read the PHP pages' CSS for the primary colour, font and logo. Use
   `ColorScheme.fromSeed(seedColor: <primary>)` with Material 3 and light + dark.
   Copy logo/images to `assets/` and register them in `pubspec.yaml`.
7. A placeholder home screen, then `flutter analyze` and `flutter test`.

## Done when

- `flutter analyze` is clean and `flutter run -d chrome` shows the placeholder in the
  PHP app's colours.
