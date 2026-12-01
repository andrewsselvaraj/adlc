---
name: php-to-flutter
description: Guide for building the Flutter UI (Android, iOS, web, desktop) that replaces a PHP app's HTML pages, one area at a time, on top of the Spring Boot API. Runs the small skills in order - flutter-skeleton, flutter-api-client, flutter-auth-routing, flutter-responsive-layout, flutter-screen-from-php, flutter-testing. Use when the user asks to convert PHP pages/UI to Flutter or build the Flutter app for the migration.
argument-hint: <path-to-php-project> [area, e.g. exam | admin | superadmin]
---

# Guide: PHP pages → Flutter app

This skill only decides **what to run next**. Each step is its own small skill; follow
that skill's instructions when you reach it. Overview: `.claude/skills/README.md`.

## Before starting

- `docs/migration/inventory.md` must exist (otherwise run `php-inventory`).
- `docs/migration/api-contract.md` must cover the chosen area. If it doesn't, stop and
  say the backend for that area has to be converted first (`php-to-springboot`).

## Order

| Step | Skill | When |
|---|---|---|
| 1 | `flutter-skeleton` | if `flutter_app/pubspec.yaml` doesn't exist |
| 2 | `flutter-api-client` | if `lib/core/api/api_client.dart` doesn't exist |
| 3 | `flutter-auth-routing` | if there's no session/router yet, or the area has a login page |
| 4 | `flutter-responsive-layout` | if `lib/shared/layout/` doesn't exist |
| 5 | `flutter-screen-from-php` | once per PHP page in the chosen area |
| 6 | `flutter-testing` | then report and **stop** for review |

Use `$ARGUMENTS` as the PHP project path. The second argument, if given, is the area.

## Rules for every step

- Build only against endpoints in the contract. Never call `.php` URLs.
- Keep the PHP's labels, messages and flow, but use Flutter widgets.
- No secrets in the app. The API URL comes from `--dart-define=API_BASE_URL=...`.
- One area per turn. The PHP project and the backend are read-only here.
- Track progress in `docs/migration/flutter-progress.md`.
