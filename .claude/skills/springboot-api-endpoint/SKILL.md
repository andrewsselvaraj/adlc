---
name: springboot-api-endpoint
description: Convert one PHP JSON endpoint (a file like api/questions.php that reads $_GET/$_POST and echoes json_encode) into a Spring Boot @RestController with the same validation messages and JSON keys, plus a legacy .php URL alias. Use when porting a PHP API file to Spring Boot.
argument-hint: <php-file, e.g. api/questions.php>
---

# PHP JSON file → REST controller

## Concept

A PHP API file does three jobs in one: read the request, query the DB, and echo
JSON. Spring splits them:

```
QuestionApiController  →  reads params, validates, builds the response
QuestionRepository     →  the SQL            (see /springboot-sql-repository)
QuestionService        →  only if there's real logic (scoring, stats)
```

The **response envelope** stays the same as the PHP, so existing clients keep working:

```json
{ "success": true,  "questions": [ ... ] }
{ "success": false, "message": "org_id, class_id, subject_id required" }
```

## Steps

1. Read the whole PHP file. Note the params, required checks with their **exact
   messages**, the SQL, and the output keys.
2. Create the repository method (`/springboot-sql-repository`).
3. Create a response record, e.g. `record QuestionsResponse(boolean success, List<QuestionRow> questions)`.
   With the global SNAKE_CASE setting, `pkQuestionId` is emitted as `pk_question_id`.
4. Create the controller and map **two paths**:

   ```java
   @GetMapping({"/api/questions", "/api/questions.php"})
   ```

   - `/api/questions` is the clean path used by Flutter.
   - `/api/questions.php` is the legacy alias, so the old `index.html` keeps working.
     Remove it when the user retires the old frontend.

5. Status codes:
   - legacy `.php` path: always HTTP 200, as PHP did
   - clean path: 400 for validation, 404 for not found, 409 for duplicates, with the
     same envelope and message
6. **Identity params.** If the PHP takes `org_id` / `exam_taken_by` from the URL:
   - clean path: take them from the logged-in token (`/springboot-jwt-auth`)
   - legacy path: keep accepting them, and log it as a known gap
7. **POST input**: the legacy path reads form fields (`@RequestParam`), and the
   clean path reads a JSON body (`@RequestBody` record).
   PHP arrays like `answer[q1]=a3` become JSON `{"answers": {"q1": "a3"}}` on the clean path.
8. Numbers: PHP's mysqli returns numbers as strings unless the code casts them. On the
   clean path, emit real numbers and record the type in the contract.
9. Add the endpoint to the contract (`/springboot-api-contract`) and write tests
   (`/springboot-testing`).

## Example: what changes and what doesn't

| | PHP `api/history.php` | Spring clean path |
|---|---|---|
| URL | `GET api/history.php?org_id=O1&exam_taken_by=u@x` | `GET /api/history` |
| Who is the user | from query string | from the JWT |
| Missing param | 200 + `success:false` | 400 + `success:false`, same message |
| `score` | `"3"` (string) | `3` (number) |

## Done when

- Both paths respond, keys match the PHP, messages match word for word.
- The contract entry exists and tests pass.
