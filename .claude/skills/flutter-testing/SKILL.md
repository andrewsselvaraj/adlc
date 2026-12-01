---
name: flutter-testing
description: Test the Flutter app of a PHP migration - model fromJson tests from api-contract.md examples, widget tests with fake repositories (loading, data, empty, error, each action's messages), layout tests at phone/tablet/desktop sizes, router guard tests, and a manual run against the backend. Use after building Flutter screens or when asked to verify the Flutter UI.
argument-hint: [feature/screen]
---

# Testing the Flutter app

## Concept

The screen depends on the backend, but tests shouldn't. Riverpod lets a test
**override** the repository with a fake that returns ready-made data or throws an
`ApiException`, so every state can be tested quickly and reliably.

| Test | Proves |
|---|---|
| Model test | `fromJson` reads the exact JSON from the contract (including numbers sent as strings) |
| Widget test | the screen shows loading/data/empty/error, and each action shows the right message |
| Layout test | no overflow at phone, tablet and desktop size |
| Router test | guards send each role to the right place |
| Manual run | it really works against the running backend |

## Steps

1. **Model tests**: paste the contract's example JSON and assert every field.
2. **Widget tests** with a fake repository:

   ```dart
   class FakeExamRepo extends Mock implements ExamRepository {}

   testWidgets('shows backend error message', (t) async {
     final repo = FakeExamRepo();
     when(() => repo.classes()).thenThrow(ApiException('org_id required'));
     await t.pumpWidget(ProviderScope(
       overrides: [examRepositoryProvider.overrideWithValue(repo)],
       child: const MaterialApp(home: ExamSelectionScreen()),
     ));
     await t.pumpAndSettle();
     expect(find.text('org_id required'), findsOneWidget);
   });
   ```

   Cover loading, data, empty, error, and the success and error message of each action.
3. **Layout test** at three sizes:

   ```dart
   for (final size in [const Size(360, 800), const Size(800, 1100), const Size(1440, 900)]) {
     t.view.physicalSize = size; t.view.devicePixelRatio = 1;
     // pump screen, then: expect(t.takeException(), isNull);
   }
   addTearDown(t.view.reset);
   ```

4. **Timer logic** (exam): use `fakeAsync` to advance time and assert auto-submit.
5. **Router tests**: logged out → login; wrong role → own home.
6. `flutter analyze` (no issues) and `flutter test` (all pass).
7. **Manual run**, if the backend is up:
   `flutter run -d chrome --dart-define=API_BASE_URL=http://localhost:8080`.
   Walk the flow. In the report, say whether you did this or only ran tests.

## Done when

- Every screen in the area has widget and layout tests, and every model has a test.
- analyze and test are clean, and the report states what was run.
