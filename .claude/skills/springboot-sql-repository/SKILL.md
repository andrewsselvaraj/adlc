---
name: springboot-sql-repository
description: Convert PHP database code (mysqli/PDO prepare, bind_param, query, fetch_assoc, uniqid ids, dynamic WHERE clauses) into Spring Boot repository classes using JdbcClient and Java records, with every value bound as a parameter. Use when porting the SQL of a PHP file to Java.
argument-hint: <php-file>
---

# PHP SQL → Spring repository

## Concept

In PHP the SQL sits inside the page. In Spring it moves into a **repository**: one
class per table (or group of tables) whose methods run SQL and return typed
**records**. Controllers never write SQL.

There are two rules:

1. **Keep the SQL text nearly identical** to the PHP, so a reviewer can put the two
   side by side.
2. **Every request value is a bound `?` parameter.** Some PHP code pastes values into
   the SQL string (`'$orgId'`), which allows SQL injection. Binding fixes that
   without changing results.

## Idiom map

| PHP | Java (JdbcClient) |
|---|---|
| `$stmt = $mysqli->prepare($sql); $stmt->bind_param('ss', $a, $b)` | `jdbc.sql(sql).param(a).param(b)` |
| `$mysqli->query("... '$x'")` | same as above, with `?`. **Mandatory fix** |
| `while ($row = $r->fetch_assoc()) $rows[] = $row;` | `.query(QuestionRow.class).list()` |
| `num_rows === 1` + `bind_result` + `fetch` | `.query(X.class).optional()` |
| `COUNT(*)` then `(int)` | `.query(Long.class).single()` |
| `uniqid('exam_')` | `Ids.uniqid("exam_")` |
| `if ($c !== '') { $sql .= ' AND x=?'; $params[] = $c; }` | `StringBuilder` + `List<Object>`, then `.params(list)` |
| several INSERT/UPDATE in one request | a `@Transactional` service method (an improvement: log it) |
| `strtolower(trim(a)) === strtolower(trim(b))` | `a.strip().equalsIgnoreCase(b.strip())` (treat null as "") |

## Example: `api/questions.php`

```php
$sql = 'SELECT q.pk_question_id, q.question_name, ... FROM question_info q
        LEFT JOIN answer_info a ON a.fk_question_id = q.pk_question_id
        WHERE q.fk_org_id = ? AND q.fk_class_id = ? AND q.fk_subject_id = ? ...';
if ($chapterId !== '') { $sql .= ' AND q.fk_chapter_id = ?'; ... }
$sql .= ' ORDER BY q.question_updated DESC';
```

```java
public record QuestionRow(String pkQuestionId, String questionName, String questionType,
                          String answers, String correctAnswer) {}

@Repository
public class QuestionRepository {
  private final JdbcClient jdbc;
  public QuestionRepository(JdbcClient jdbc) { this.jdbc = jdbc; }

  public List<QuestionRow> findActive(String orgId, String classId, String subjectId, String chapterId) {
    var sql = new StringBuilder("""
        SELECT q.pk_question_id, q.question_name, q.question_type, a.answers, a.correct_answer
        FROM question_info q
        LEFT JOIN answer_info a ON a.fk_question_id = q.pk_question_id
        WHERE q.fk_org_id = ? AND q.fk_class_id = ? AND q.fk_subject_id = ?
          AND (q.question_status = 'A' OR q.question_status = 'Active')""");
    var params = new ArrayList<Object>(List.of(orgId, classId, subjectId));
    if (!chapterId.isBlank()) { sql.append(" AND q.fk_chapter_id = ?"); params.add(chapterId); }
    sql.append(" ORDER BY q.question_updated DESC");
    return jdbc.sql(sql.toString()).params(params).query(QuestionRow.class).list();
  }
}
```

JdbcClient maps `pk_question_id` → `pkQuestionId` automatically.

## Odd PHP logic

Port it as-is and mark it, for example:
`// PHP parity: compares selected answer id to correct_answer text (submit_exam.php)`.
Log it in `docs/migration/progress.md` too.

## Done when

- No string concatenation of request values into SQL (`grep` for `+ "'"`).
- Each query's text can be matched line by line with the PHP original.
