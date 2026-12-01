---
name: php-to-springboot
description: Guide for converting a PHP web app into a Spring Boot REST API backend, one area at a time. Runs the small skills in order - php-inventory, springboot-skeleton, springboot-jwt-auth, springboot-sql-repository, springboot-api-endpoint / springboot-page-endpoints, springboot-api-contract, springboot-testing. Use when the user asks to port, migrate or convert PHP backend code to Spring Boot, or passes a PHP project path to this skill. The UI is built separately by php-to-flutter.
argument-hint: <path-to-php-project> [area, e.g. api | exam | admin]
---

# Guide: PHP → Spring Boot REST API

This skill only decides **what to run next**. Each step is its own small skill; follow
that skill's instructions when you reach it. Overview: `.claude/skills/README.md`.

## Order

| Step | Skill | When |
|---|---|---|
| 0 | `php-inventory` | if `docs/migration/inventory.md` doesn't exist. Then **stop** for the user to pick an area |
| 1 | `springboot-skeleton` | if `pom.xml` is missing or empty |
| 2 | `springboot-jwt-auth` | if there is no `SecurityConfig` yet (needed before protected endpoints) |
| 3 | per file in the chosen area: | |
|   | `springboot-sql-repository` | its SQL |
|   | `springboot-api-endpoint` | if it's a JSON file (`api/*.php`) |
|   | `springboot-page-endpoints` | if it's an HTML page or action script |
| 4 | `springboot-api-contract` | after the area's endpoints exist |
| 5 | `springboot-testing` | then report and **stop** for review |

Use `$ARGUMENTS` as the PHP project path. The second argument, if given, is the area.

## Rules for every step

- **Behaviour-preserving port**: same DB, same rules, same messages. Odd logic is ported
  as-is with a `// PHP parity:` comment.
- **Always fixed**: SQL injection (bind every value), credentials out of source,
  identity from the token rather than query params. Log each fix.
- **Plaintext passwords** keep working; flag them and hash only if the user asks.
- One area per turn. The PHP project is read-only.
- Track progress in `docs/migration/progress.md`: PHP file → Java classes → endpoints,
  deviations, TODOs.
