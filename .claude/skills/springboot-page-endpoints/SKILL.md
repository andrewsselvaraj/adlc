---
name: springboot-page-endpoints
description: Turn one PHP HTML page (session guard + $_POST['action'] branches + data loaded for display) into Spring Boot REST endpoints - GETs for the data and one POST/PUT/PATCH/DELETE per form action - with no HTML. Use when porting a PHP page such as admin/adminDashboard.php to the Spring backend.
argument-hint: <php-page, e.g. admin/adminDashboard.php>
---

# PHP page → REST endpoints

## Concept

A PHP page is **data + actions + HTML** in one file. The HTML goes to Flutter
(`/flutter-screen-from-php`). This skill keeps the other two:

- **Data**: everything the page loads to display becomes `GET` endpoints.
- **Actions**: each `if ($_POST['action'] === '...')` branch becomes one endpoint.

```
adminDashboard.php                         REST
──────────────────                         ────
guard: $_SESSION['admin_email']     →  @PreAuthorize("hasRole('ADMIN')")
org of logged-in admin              →  org_id from the JWT
SELECT ... FROM class_info          →  GET    /api/admin/classes
action=create_class                 →  POST   /api/admin/classes
action=update_class                 →  PUT    /api/admin/classes/{id}
action=delete_class                 →  DELETE /api/admin/classes/{id}  (or PATCH status, if PHP soft-deleted)
$flashError = 'Class already exists.' → 409 {"success":false,"message":"Class already exists."}
$flashSuccess = '...'               →  200 {"success":true,"message":"...","class":{...}}
header('Location: ...')             →  nothing: Flutter decides navigation
```

Name endpoints after the **data** (`classes`, `subjects`, `questions`), not after the
PHP file.

## Steps

1. **List the actions first.** `grep "action === '"` the file, then write the list into
   `docs/migration/progress.md` before coding. Big dashboards have 10–20.
2. For each action, read the whole branch and note:
   - validation and duplicate checks, with exact messages
   - ID generation (`uniqid()`)
   - status values written (`'A'` vs `'Active'`; keep whatever that branch wrote)
   - side effects on other tables (does deleting a class touch subjects?)
3. List the display data and the filters it honours (`?class_id=`, `?subject_id=`) →
   GET endpoints with the same filters as query params.
4. Build each endpoint: repository (`/springboot-sql-repository`), a service if the
   action has more than one SQL statement (`@Transactional`), and a controller per
   resource under `controller/<area>/`.
5. Request bodies are JSON records with snake_case fields.
6. Add a contract section named after the PHP page (`/springboot-api-contract`), so the
   Flutter side can find everything one screen needs.
7. Tests (`/springboot-testing`).

## Big pages (more than 8 actions)

Do the GETs first, then actions in batches of 3–5, with tests per batch. Keep a
"remaining actions" list in `progress.md` so the next session can resume.

## Done when

- Every action and every display list in the page has an endpoint, or a noted reason
  why not.
- The contract section for the page is complete.
