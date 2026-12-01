---
name: php-inventory
description: Step 0 of a PHP migration. Analyse a PHP project (files, DB schema, JSON endpoints, HTML pages, form actions, session keys, security issues) and write docs/migration/inventory.md. Use before converting any PHP code, or when asked to analyse, survey or inventory a PHP codebase.
argument-hint: <path-to-php-project>
---

# PHP inventory

## Concept

You can't migrate what you haven't mapped. A PHP app mixes database access, session
handling, business rules and HTML in the same file. This skill pulls those apart
**on paper**, without changing any code, so every later skill knows what exists,
where it lives and what depends on what.

The output, `docs/migration/inventory.md`, is the map every other skill reads.

## Steps

1. **Count files** in `$ARGUMENTS` by extension. Skip `vendor/`, `.venv/`,
   `node_modules/`, `*.pyc` and binaries.
2. **Find the database**: the connection file (`new mysqli` / `new PDO`) and the schema
   (`grep "CREATE TABLE"` in `*.sql`). Note the engine and version. Never copy the
   password into the inventory; write "hardcoded in <file>" instead.
3. **Classify every `.php` file**:

   | Kind | How to recognise it |
   |---|---|
   | JSON endpoint | `header('Content-Type: application/json')` … `json_encode` |
   | Page | outputs HTML; often `session_start()` + guard + `$_POST['action']` |
   | Action script | does work, then `header('Location: ...')` (e.g. logout) |
   | Include | connection, config, shared header/footer |

4. **For each page**, record:
   - session keys it requires (the guard) and sets
   - data it loads for display (tables, filters like `?class_id=`)
   - every `$_POST['action']` branch (`grep "action === '"`)
   - the `fetch()` / AJAX calls its JavaScript makes
5. **Group into areas**, usually by folder (`api/`, `admin/`, `exam/`, ...).
6. **Security findings**: SQL built by string interpolation, plaintext passwords,
   hardcoded credentials, identity taken from query params, `CORS *`.
7. Write `docs/migration/inventory.md` (format below), then **stop**. Show it to the
   user and propose an order (smallest area first). Don't convert anything here.

## Output format

```markdown
# Inventory: <project>
DB: MySQL 9.1, database `onlinedb`, 9 tables (answer_info, chapter_info, ...)
Connection: db_connection/gens_db_connect.php (credentials hardcoded)

## Area: api (10 files)
| File | Kind | Size | Tables | Session | Actions / calls |
|---|---|---|---|---|---|
| api/questions.php | JSON | 1.4 KB | question_info, answer_info | none | GET org_id, class_id, subject_id, chapter_id? |

## Area: admin (4 files)
| admin/adminDashboard.php | Page | 106 KB | class_info, subject_info, ... | needs admin_email | create_class, update_class, ... (N actions) |

## Security findings
- api/admin_stats.php: SQL built with '$orgId' interpolation (injection)
- user_info.user_password compared in plaintext

## Proposed order
1. api  2. exam  3. users  4. admin  5. superadmin  6. reports
```

## Done when

- Every `.php` file appears in exactly one table.
- Every page lists its actions.
- The user has seen the proposed order.
