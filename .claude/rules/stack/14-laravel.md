---
paths:
  - "**/*.blade.php"
  - "**/app/Http/**/*.php"
  - "**/routes/*.php"
  - "**/database/migrations/*.php"
---
# Laravel — Review Checklist

ก่อนบอกว่างานเสร็จ โค้ด Laravel ทุกไฟล์ที่เขียนหรือแก้ต้องผ่านทุกข้อด้านล่าง ถ้าไม่แน่ใจข้อไหน ให้เปิดลิงก์ของข้อนั้นเพื่ออ่านตัวอย่าง Good/Bad Code

- [ ] **[Routing and controller boundaries](../../../MainDocs/good-code-bad-code-handbook/14-laravel.md#01-routing-and-controller-boundaries)** — Routes should describe how HTTP enters the app while controllers and services own the work behind that route.
- [ ] **[Form request validation](../../../MainDocs/good-code-bad-code-handbook/14-laravel.md#02-form-request-validation)** — A controller action should work with validated input instead of reading unchecked request payloads directly.
- [ ] **[Middleware and auth boundaries](../../../MainDocs/good-code-bad-code-handbook/14-laravel.md#03-middleware-and-auth-boundaries)** — Access and request-wide rules should be visible where the route is declared so protected endpoints are easy to audit.
- [ ] **[Service container bindings](../../../MainDocs/good-code-bad-code-handbook/14-laravel.md#04-service-container-bindings)** — Application code should depend on contracts or services that can be replaced in tests and configured at provider boundaries.
- [ ] **[Eloquent query scopes](../../../MainDocs/good-code-bad-code-handbook/14-laravel.md#05-eloquent-query-scopes)** — Use database queries for filtering and eager loading so request handlers do not pull more rows than they need.
- [ ] **[Migrations and schema constraints](../../../MainDocs/good-code-bad-code-handbook/14-laravel.md#06-migrations-and-schema-constraints)** — Important data rules should be enforced by the database, not only remembered by controllers or jobs.
- [ ] **[API resources and response shape](../../../MainDocs/good-code-bad-code-handbook/14-laravel.md#07-api-resources-and-response-shape)** — Responses should expose a deliberate shape instead of leaking every model field and relationship.
- [ ] **[Policies and authorization](../../../MainDocs/good-code-bad-code-handbook/14-laravel.md#08-policies-and-authorization)** — Authorization should read as a named rule at the controller boundary instead of scattered ownership checks.
- [ ] **[Queues and database commits](../../../MainDocs/good-code-bad-code-handbook/14-laravel.md#09-queues-and-database-commits)** — A queued job should not observe data that the current database transaction has not committed yet.
- [ ] **[Feature tests with database assertions](../../../MainDocs/good-code-bad-code-handbook/14-laravel.md#10-feature-tests-with-database-assertions)** — A useful feature test proves both the HTTP result and the persistent behavior users depend on.

กฎใน [MainDocs/CORE-RULES.md](../../../MainDocs/CORE-RULES.md) และ [code-quality.md](../code-quality.md) มีผลเหนือกว่าเสมอ
