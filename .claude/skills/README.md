# Migration skills: PHP → Spring Boot + Flutter

Each skill teaches and does **one concept**. Learn them in this order, since each
builds on the one before. The two guide skills run them in sequence for you.

## Guides (run these to do a full area)

| Skill | What it does |
|---|---|
| `/php-to-springboot` | Runs the backend skills below in order for one area |
| `/php-to-flutter` | Runs the Flutter skills below in order for one area |

## 0. Understand the PHP

| # | Skill | Concept |
|---|---|---|
| 0 | `/php-inventory` | Map the PHP app (files, tables, pages, actions, sessions, risks) before changing anything |

## A. Backend: Spring Boot REST API

| # | Skill | Concept |
|---|---|---|
| A1 | `/springboot-skeleton` | Project setup: pom, folders, config, keeping secrets out of git |
| A2 | `/springboot-sql-repository` | PHP `mysqli` queries → Java repository classes (JdbcClient), safely parameterised |
| A3 | `/springboot-api-endpoint` | A PHP JSON file (`api/*.php`) → a REST controller |
| A4 | `/springboot-page-endpoints` | A PHP HTML page with form actions → REST endpoints (data only, no HTML) |
| A5 | `/springboot-jwt-auth` | PHP `$_SESSION` login → stateless JWT tokens and roles |
| A6 | `/springboot-api-contract` | Document every endpoint so the Flutter side knows exactly what to call |
| A7 | `/springboot-testing` | Prove each endpoint works and matches the PHP |

## B. Frontend: Flutter (phone, tablet, web, desktop)

| # | Skill | Concept |
|---|---|---|
| B1 | `/flutter-skeleton` | Create the app: packages, folders, theme, config |
| B2 | `/flutter-api-client` | One HTTP client + models that read the backend's JSON |
| B3 | `/flutter-auth-routing` | Login, token storage, and which screens each role may open |
| B4 | `/flutter-responsive-layout` | One layout that adapts to phone, tablet and desktop |
| B5 | `/flutter-screen-from-php` | Rebuild one PHP page as a Flutter screen |
| B6 | `/flutter-testing` | Widget tests at three screen sizes + model tests |

## Shared files (in `docs/migration/`)

```
inventory.md          written by 0, read by everyone
api-contract.md       written by A6, read by B2 and B5
progress.md           backend progress (A-skills)
flutter-progress.md   frontend progress (B-skills)
```

## How the pieces connect

```
PHP project ──0──► inventory.md
                      │
        ┌─────────────┴──────────────┐
        ▼                            ▼
  A1 skeleton                  (waits for contract)
  A5 auth
  A2 SQL ─► A3/A4 endpoints ─► A6 api-contract.md ─► B2 client ─► B5 screens
                     │                                  ▲
                     ▼                           B1, B3, B4 (once)
                  A7 tests                              │
                                                     B6 tests
```
