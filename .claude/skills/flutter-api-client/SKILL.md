---
name: flutter-api-client
description: Build the Flutter networking layer for the migrated app - one Dio ApiClient (base URL, bearer token, JSON envelope success/message handling, 401 handling), ApiException, hand-written models with defensive fromJson parsing, and one repository per feature. Use when connecting Flutter to the Spring Boot API or adding models/repositories for new endpoints.
argument-hint: [feature/area]
---

# Flutter API client, models and repositories

## Concept

Screens should never deal with HTTP. There are three layers:

```
Screen ──► Provider ──► Repository ──► ApiClient ──► Spring Boot
                         (per feature)   (one, shared)
```

- **ApiClient** knows the base URL, adds the token, and turns the backend envelope
  into data or an `ApiException`.
- A **repository** has one method per endpoint in `api-contract.md` and returns models.
- A **model** is a Dart class with `fromJson`, one per JSON shape.

All errors carry the backend's message, which is the same text the PHP showed, so
screens can display it directly.

## Steps

1. `core/api/api_exception.dart`:

   ```dart
   class ApiException implements Exception {
     ApiException(this.message, [this.statusCode]);
     final String message; final int? statusCode;
     @override String toString() => message;
   }
   ```

2. `core/api/api_client.dart` (Dio):
   - `baseUrl` from `env.dart`
   - interceptor: add `Authorization: Bearer <token>` if logged in
   - on 401 → tell the session notifier to log out (`/flutter-auth-routing`)
   - `Future<Map<String, dynamic>> get(path, {query})`, `post`, `put`, `patch`, `delete`
   - if `success == false` or status ≥ 400 → throw `ApiException(json['message'] ?? 'Request failed', status)`
   - network errors → `ApiException('Cannot reach server')`
3. `core/util/json.dart`, defensive parsers, because legacy endpoints may send numbers
   as strings:

   ```dart
   int asInt(Object? v) => v is num ? v.toInt() : int.tryParse('$v') ?? 0;
   String asString(Object? v) => v?.toString() ?? '';
   ```

4. **Models**: one per shape in the contract, with keys exactly as in the JSON:

   ```dart
   class ClassItem {
     ClassItem({required this.id, required this.name});
     final String id; final String name;
     factory ClassItem.fromJson(Map<String, dynamic> j) =>
         ClassItem(id: asString(j['pk_class_id']), name: asString(j['class_name']));
   }
   ```

5. **Repository** per feature, `features/<area>/data/<area>_repository.dart`, with
   methods that mirror the contract:

   ```dart
   Future<List<ClassItem>> classes() async {
     final j = await api.get('/api/classes');
     return (j['classes'] as List).map((e) => ClassItem.fromJson(e)).toList();
   }
   ```

   Expose it as a Riverpod provider so tests can override it.
6. Only call endpoints that are in `docs/migration/api-contract.md`. If something is
   missing, stop and ask for the backend to be converted first.

## Done when

- Each model has a `fromJson` test that uses the example JSON from the contract.
- No screen imports Dio.
