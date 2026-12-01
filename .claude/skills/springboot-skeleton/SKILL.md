---
name: springboot-skeleton
description: Create the Spring Boot REST project skeleton for a PHP migration - pom.xml, package folders, application.yml with environment-variable placeholders, git-ignored local secrets, CORS config, JSON error envelope. Use once, before converting any PHP code to Spring Boot, or when pom.xml is missing or empty.
argument-hint: [project name, e.g. genExams]
---

# Spring Boot skeleton

## Concept

This is the foundation every converted endpoint sits on, so set it up once and build
it before any PHP is ported. Then, if a build fails later, you know the cause is the
converted code and not the setup.

Three decisions are made here:

- **REST only, no HTML.** The UI is Flutter, so the backend only returns JSON.
- **JDBC, not JPA.** PHP apps use hand-written SQL and string IDs (`uniqid()`).
  Keeping the SQL nearly verbatim (JdbcClient) makes it easy to check the port against
  the original. JPA would rewrite every query.
- **No secrets in git.** The PHP had the DB password in source. Here it comes from
  environment variables or a git-ignored file.

## Steps

1. If `pom.xml` already has content, adapt to it and don't overwrite it.
2. Check versions: `java -version` (need 21+), and the current Spring Boot release on
   start.spring.io or Maven Central. Don't guess versions from memory.
3. Create `pom.xml` with:
   - `spring-boot-starter-web`, `-jdbc`, `-validation`, `-security`, `-oauth2-resource-server`
   - `org.springdoc:springdoc-openapi-starter-webmvc-ui` (version matching Boot)
   - `com.mysql:mysql-connector-j` (runtime)
   - test: `spring-boot-starter-test`, `spring-security-test`, optional `org.testcontainers:mysql`
4. Create the packages:

   ```
   src/main/java/<base>/
     Application.java
     config/       WebConfig (CORS), SecurityConfig, ClockConfig, OpenApiConfig
     controller/   api/ auth/ <area>/
     service/  repository/  dto/  security/  util/  error/
   ```

5. `application.yml`:

   ```yaml
   spring:
     datasource:
       url: jdbc:mysql://${DB_HOST:localhost}:${DB_PORT:3306}/${DB_NAME:onlinedb}
       username: ${DB_USER:}
       password: ${DB_PASSWORD:}
     jackson:
       property-naming-strategy: SNAKE_CASE   # PHP used snake_case keys
     profiles:
       active: ${SPRING_PROFILES_ACTIVE:local}
   app:
     cors.allowed-origins: ${CORS_ORIGINS:http://localhost:*}
   ```

6. Add `application-local.yml` to `.gitignore` **first**, then create it with the real
   values. Ask the user for them rather than copying from the PHP file.
7. `error/ApiExceptionHandler` (`@RestControllerAdvice`) → `{"success":false,"message":"..."}`.
8. `util/Ids.uniqid(prefix)`, which mimics PHP's `uniqid()` (prefix + 13 hex chars).
9. Leave the security config to `/springboot-jwt-auth`. For now, permit all.
10. `mvn -q -DskipTests package`.

## Done when

- `mvn package` succeeds and the app starts against the DB.
- No password appears in any tracked file (`git grep -i password`).
