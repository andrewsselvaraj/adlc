---
name: flutter-auth-routing
description: Build Flutter login and navigation for the migrated app - login screens mirroring the PHP logins, a session notifier holding token/role/org in secure storage, go_router routes and redirects that keep each role on its own screens, and logout. Use when adding login, logout, routes or role guards to the Flutter app.
---

# Flutter auth and routing

## Concept

In PHP, every page started with `session_start()` and a guard that redirected to
login. In Flutter the same thing happens in **one place**, the router:

```
PHP page guard                          Flutter
if (!isset($_SESSION['admin_email']))   router redirect: not logged in → /admin/login
header('Location: adminLogin.php')      role USER opens /admin/... → /exam/select
logout.php: session_destroy()           session.logout() → token deleted → router → login
```

The **session notifier** is the single source of truth for whether someone is logged
in. It holds the token, role, org_id and user, and saves them in secure storage so the
app stays logged in after a restart.

## Steps

1. `core/auth/session.dart`:
   - `Session` class: `token, role, orgId, user` (or `null` when logged out)
   - `SessionNotifier`: `load()` from secure storage at startup, `login(...)`,
     `logout()`
   - Login calls `POST /api/auth/login` (see the contract) and stores the response.
2. **Login screens** mirror each PHP login (admin, superadmin, user-by-org, guest), with
   the same fields, labels and error messages (shown from `ApiException.message`).
   User-by-org first loads organisations (`GET /api/organisations`) for a dropdown,
   as the PHP did.
3. `app/router.dart` (go_router):
   - routes mirror the PHP structure: `/admin/login`, `/admin/dashboard`,
     `/exam/select`, `/exam/start`, `/exam/results/:sessionId`, ...
   - `refreshListenable` follows the session, so login and logout move the user
     automatically
   - `redirect`:
     - not logged in + protected route → that area's login
     - logged in + wrong role → that role's home
     - logged in + on a login page → home
4. The ApiClient's 401 handler calls `logout()`, so an expired token returns the user to
   login (`/flutter-api-client`).
5. Logout goes in the app bar/menu and lands where the PHP logout redirected.

## Role → home

| Role | Home |
|---|---|
| SUPERADMIN | /superadmin/dashboard |
| ADMIN | /admin/dashboard |
| USER, GUEST | /exam/select |

(Confirm against the PHP redirects; this table is the expected default.)

## Done when

- Tests: logged-out user → login; wrong role → own home; login success → home;
  401 → login.
- Restarting the app keeps the user logged in until the token expires.
