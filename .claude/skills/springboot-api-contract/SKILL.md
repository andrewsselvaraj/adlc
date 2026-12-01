---
name: springboot-api-contract
description: Write or update docs/migration/api-contract.md - the hand-off document listing every converted REST endpoint (method, path, role, inputs, example JSON, error messages), grouped by the PHP page it came from - so the Flutter app can be built against it. Use after converting backend endpoints, or when the Flutter side needs to know what to call.
argument-hint: [area or PHP page]
---

# API contract

## Concept

The backend and the Flutter app are built separately, sometimes by different people
or different sessions. The **contract** is the agreement between them: one Markdown
file that says exactly what each endpoint accepts and returns.

- The backend skills **write** it, after each endpoint.
- The Flutter skills **read** it and build only against what is in it.

If the contract is wrong, the app breaks, so every entry has to match the real code.

## Format

Group endpoints under the PHP page or file they replace, so a Flutter screen finds
everything it needs in one section.

````markdown
## exam/exam_selection.php
Screen: pick class → subject → chapter, then start exam.

### GET /api/classes
- Role: USER, GUEST
- Query: none (org from token)
- 200:
  ```json
  { "success": true, "classes": [ { "pk_class_id": "c1", "class_name": "Class 11" } ] }
  ```
- Errors: 401 no token

### POST /api/exams
- Role: USER, GUEST
- Body: `{ "class_id": "c1", "subject_id": "s1", "chapter_id": "", "answers": { "q1": "a3" } }`
- 200: `{ "success": true, "score": 7, "total": 10, "session_id": "sess_..." }`
- Errors: 400 "Missing required fields"
- Types: score, total = number
- Notes: PHP parity: scoring compares answer id with correct_answer text
````

## Steps

1. For each new or changed endpoint, read the **controller and record code**. Don't
   write from memory.
2. Write a real example JSON. Better still, copy it from a test's expected output.
3. List every error message the endpoint can return, with its status.
4. State number vs string types explicitly. PHP sent many numbers as strings, so the
   Flutter side needs to know which ones changed.
5. Note anything a screen must handle specially (pagination, empty states, parity quirks).
6. If springdoc is running, check that `/v3/api-docs` lists the same endpoints.

## Done when

- Every endpoint in the code is in the contract, and every contract entry exists in
  the code.
- Every entry has role, inputs, example 200 and errors.
