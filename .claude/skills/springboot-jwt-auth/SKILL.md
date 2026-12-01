---
name: springboot-jwt-auth
description: Replace PHP session login ($_SESSION, session_start, login pages, logout scripts, role checks) with stateless JWT bearer-token auth in Spring Security - login endpoint, roles, protected routes, JSON 401/403. Use when porting PHP login/logout/session guards to Spring Boot, or setting up security for the migrated API.
---

# PHP sessions → JWT auth

## Concept

PHP remembers who you are in a **server session** tied to a browser cookie. A
Flutter app on a phone or desktop isn't a browser, so instead:

1. The user logs in → the server checks the password the same way PHP did → returns a
   signed **token** (JWT) holding `sub` (user), `role` and `org_id`.
2. The app sends `Authorization: Bearer <token>` on every request.
3. Spring verifies the signature, so no session is stored anywhere. That is what
   "stateless" means.

```
PHP                                       Spring
$_SESSION['admin_email'] = $email     →   token claim  sub
$_SESSION['org_id']                   →   token claim  org_id
isset($_SESSION['admin_email'])       →   hasRole('ADMIN')
header('Location: adminLogin.php')    →   401 {"success":false,"message":"..."}
session_destroy()                     →   app deletes token; POST /api/auth/logout
```

## Steps

1. From the inventory, list every PHP login (admin, superadmin, user-by-org, guest) and
   exactly what each checks (role column, status `A`/`Active`, org match).
2. `POST /api/auth/login` with a `login_type` field, or one endpoint per login if
   their inputs differ a lot. Keep each PHP check and its message.
3. **Passwords**: if PHP compares plaintext, keep it so existing users can still log
   in, but put it in one `security/PasswordCheck` class and flag it. Add hashing only
   if the user asks.
4. Roles `SUPERADMIN`, `ADMIN`, `USER`, `GUEST`, taken from real DB values. Map case
   variants (`Admin`/`admin`) in one place.
5. Tokens: HS256 via Spring's `NimbusJwtEncoder`/`NimbusJwtDecoder.withSecretKey`
   (no extra library). Secret from `${JWT_SECRET}` (≥32 bytes, kept in
   `application-local.yml`). Expiry 8h, guest 2h.
6. `SecurityFilterChain`: stateless, CSRF off (there are no cookies), CORS on.
   Permit `/api/auth/**`, pre-login lookups (`/api/organisations*`), and
   `/v3/api-docs/**`, `/swagger-ui/**`. Everything else requires a token.
7. `JwtAuthenticationConverter`: `role` claim → `ROLE_<ROLE>`.
8. `security/CurrentUser` record + argument resolver, so controllers write
   `CurrentUser user` and never parse claims.
9. 401/403 return the JSON envelope, not an HTML page.
10. The legacy `/api/login.php` alias returns the old keys **plus** `token`.

## Example response

```json
{ "success": true, "token": "eyJ...", "role": "admin", "org_id": "O1", "user": "a@x.com" }
```

## Done when

- A protected endpoint returns 401 without a token, 403 with the wrong role, and 200
  with the right one.
- Every PHP login flow has a matching login path with the same error messages.
