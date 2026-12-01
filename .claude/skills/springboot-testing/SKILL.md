---
name: springboot-testing
description: Test converted Spring Boot endpoints for a PHP migration - @WebMvcTest for JSON shape, validation messages and auth (401/403), repository tests with Testcontainers MySQL, and side-by-side comparison against the still-running PHP app. Use after converting backend endpoints, or when asked to verify parity with PHP.
argument-hint: [area or controller]
---

# Testing the backend port

## Concept

A port is only finished when you can show it behaves like the PHP. There are three
layers, from fastest to most realistic:

| Layer | Tool | Proves |
|---|---|---|
| Controller | `@WebMvcTest` + MockMvc, repository mocked | URL, params, JSON keys, messages, status codes, auth |
| Repository | `@JdbcTest` / `@SpringBootTest` + Testcontainers MySQL | the SQL actually runs and returns the right rows |
| Parity | same request to PHP and to Spring | real-world equivalence |

## Steps

1. **Controller test per endpoint**. At minimum:

   ```java
   @WebMvcTest(QuestionApiController.class)
   @Import(SecurityConfig.class)
   class QuestionApiControllerTest {
     @Autowired MockMvc mvc;
     @MockitoBean QuestionRepository repo;

     @Test void missingParams_returnsPhpMessage() throws Exception {
       mvc.perform(get("/api/questions").with(jwt().authorities(new SimpleGrantedAuthority("ROLE_USER"))))
          .andExpect(status().isBadRequest())
          .andExpect(jsonPath("$.success").value(false))
          .andExpect(jsonPath("$.message").value("org_id, class_id, subject_id required"));
     }
     // happy path: snake_case keys + order
     // no token → 401, wrong role → 403
     // legacy /api/questions.php → 200 even on validation error
   }
   ```

2. **Repository test** for any query with joins, GROUP BY or dynamic WHERE. Use
   Testcontainers MySQL loaded with the schema from the PHP project's `.sql` dump
   (schema only, plus a few seed rows). If Docker isn't available, write the test,
   mark it `@Disabled("needs Docker")` and say so in the report.
3. **Parity check** if the PHP still runs (e.g. WAMP at `http://localhost/genExams/`):
   send the same inputs to both, then compare keys, values, ordering and messages.
   Record differences in `docs/migration/progress.md`, either as fixed or as an
   intended change.
4. Run `mvn -q package`. Every test must pass.

## Done when

- Every endpoint has a controller test covering success, validation and auth.
- Non-trivial SQL has a repository test (or a disabled one with the reason).
- The report states clearly which parity checks were actually run.
