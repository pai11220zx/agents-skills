---
paths:
  - "**/*.{module,controller,service,guard,pipe,interceptor,filter}.ts"
---
# NestJS — Review Checklist

ก่อนบอกว่างานเสร็จ โค้ด NestJS ทุกไฟล์ที่เขียนหรือแก้ต้องผ่านทุกข้อด้านล่าง ถ้าไม่แน่ใจข้อไหน ให้เปิดลิงก์ของข้อนั้นเพื่ออ่านตัวอย่าง Good/Bad Code

- [ ] **[Module, controller, and provider boundaries](../../../MainDocs/good-code-bad-code-handbook/10-nestjs.md#01-module-controller-and-provider-boundaries)** — Controllers should translate HTTP requests while providers own application work and modules wire the feature together.
- [ ] **[Dependency injection providers](../../../MainDocs/good-code-bad-code-handbook/10-nestjs.md#02-dependency-injection-providers)** — Constructor injection makes dependencies visible and gives tests a stable place to replace infrastructure.
- [ ] **[DTO validation pipes](../../../MainDocs/good-code-bad-code-handbook/10-nestjs.md#03-dto-validation-pipes)** — A controller should receive data that already passed DTO validation and transformation rules.
- [ ] **[Guards for auth and authorization](../../../MainDocs/good-code-bad-code-handbook/10-nestjs.md#04-guards-for-auth-and-authorization)** — Authorization checks belong before the route body, not halfway through controller logic.
- [ ] **[Exception filters and error shape](../../../MainDocs/good-code-bad-code-handbook/10-nestjs.md#05-exception-filters-and-error-shape)** — Exception filters should translate failures into consistent responses without leaking internal details.
- [ ] **[Interceptors for response and logging work](../../../MainDocs/good-code-bad-code-handbook/10-nestjs.md#06-interceptors-for-response-and-logging-work)** — Interceptors should wrap route execution without forcing every controller method to repeat the same timing or response code.
- [ ] **[Configuration module validation](../../../MainDocs/good-code-bad-code-handbook/10-nestjs.md#07-configuration-module-validation)** — Configuration should be parsed once at startup and injected as typed values instead of read ad hoc from process.env.
- [ ] **[Repository and service boundaries](../../../MainDocs/good-code-bad-code-handbook/10-nestjs.md#08-repository-and-service-boundaries)** — Services should express use cases while repositories express database queries and persistence details.
- [ ] **[Request lifecycle: middleware and guards](../../../MainDocs/good-code-bad-code-handbook/10-nestjs.md#09-request-lifecycle-middleware-and-guards)** — Middleware is for low-level request work; guards decide access before pipes and controller logic run.
- [ ] **[Testing module overrides](../../../MainDocs/good-code-bad-code-handbook/10-nestjs.md#10-testing-module-overrides)** — A test should replace external providers at the module boundary instead of reaching into service internals.

กฎใน [MainDocs/CORE-RULES.md](../../../MainDocs/CORE-RULES.md) และ [code-quality.md](../code-quality.md) มีผลเหนือกว่าเสมอ
