---
name: flutter-screen-from-php
description: Rebuild one PHP HTML page (forms, tables, filters, cascading selects, confirm dialogs, flash messages, JS exam timer) as a Flutter screen using the converted REST API from api-contract.md - provider, screen widgets, route. Use when converting a specific PHP page's UI to Flutter.
argument-hint: <php-page, e.g. exam/exam_start.php>
---

# PHP page → Flutter screen

## Concept

The PHP page is the **spec** for the screen: what is shown, which fields and buttons
exist, what each message says and what happens next. The API contract says where the
data comes from. This skill combines them into one screen:

```
PHP page (look + behaviour) ─┐
                             ├─► provider (state) ─► screen widgets ─► route
api-contract.md (data)  ─────┘
```

## Steps

1. Read the **whole** PHP page, including its inline JS and CSS. Write a checklist into
   `docs/migration/flutter-progress.md`: sections, tables and columns, forms and fields,
   buttons/actions, messages, links to other pages, JS behaviour.
2. Find the page's section in `docs/migration/api-contract.md`. If any action has no
   endpoint, **stop** and say which backend part is missing.
3. Add models and repository methods (`/flutter-api-client`).
4. Add a provider for the screen state in `features/<area>/application/`, e.g. an
   `AsyncNotifier` that loads the lists and exposes the actions.
5. Build the screen in `features/<area>/presentation/` with the shared widgets
   (`/flutter-responsive-layout`).
6. Add the route and role guard (`/flutter-auth-routing`).
7. Tests (`/flutter-testing`).

## Mapping

| PHP / HTML / JS | Flutter |
|---|---|
| `<table>` + `foreach` | `AppDataTable` |
| Filter dropdowns that reload the page (`?class_id=`) | filter state in the provider; re-query without leaving the screen; mirror to URL query on web |
| class → subject → chapter selects via `fetch` | dependent providers: `subjectsProvider(classId)` |
| `<form>` with `action=create_x` | adaptive form → repository → SnackBar with backend message → refresh list |
| `confirm('Delete?')` | `ConfirmDialog` with the same text |
| `$flashError` / `$flashSuccess` | `SnackBar` (or `MaterialBanner` if it stayed on screen) |
| status `A` / `Active` / `I` | `StatusChip` (one helper maps both spellings) |
| stats boxes | responsive stat grid |
| Chart.js | `fl_chart`, added only when needed |
| exam questions + radio buttons | list/`PageView`; answers kept in the notifier, not in widgets |
| JS countdown timer | `Timer.periodic` in the notifier; auto-submit at zero exactly like the JS |
| results / history | list → detail route `/exam/history/:sessionId` |
| print/PDF link | `url_launcher` to the backend's PDF endpoint |
| logout link | menu action → `session.logout()` |

## Rules

- Keep the PHP's labels, captions and messages, unless one is clearly a typo.
- Match the flow (where a save goes next, what the timer does), but use Flutter
  widgets. Don't copy the HTML layout pixel for pixel.
- No new features. Put ideas in `flutter-progress.md` as follow-ups.

## Done when

- Every checklist item is either built or has a noted deviation.
- Loading, empty and error states exist.
- Tests pass at three sizes.
