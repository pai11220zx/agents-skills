---
paths:
  - "**/main.py"
  - "**/routers/**/*.py"
  - "**/api/**/*.py"
  - "**/schemas.py"
  - "**/dependencies.py"
---
# FastAPI — Review Checklist

ก่อนบอกว่างานเสร็จ โค้ด FastAPI ทุกไฟล์ที่เขียนหรือแก้ต้องผ่านทุกข้อด้านล่าง ถ้าไม่แน่ใจข้อไหน ให้เปิดลิงก์ของข้อนั้นเพื่ออ่านตัวอย่าง Good/Bad Code

- [ ] **[Path operation order](../../../MainDocs/good-code-bad-code-handbook/23-fastapi.md#01-path-operation-order)** — FastAPI path operations are evaluated in order, so route order is behavior.
- [ ] **[Request models and validation](../../../MainDocs/good-code-bad-code-handbook/23-fastapi.md#02-request-models-and-validation)** — Request bodies should cross the API boundary as validated models, not raw dictionaries.
- [ ] **[Response models as contracts](../../../MainDocs/good-code-bad-code-handbook/23-fastapi.md#03-response-models-as-contracts)** — A response model is both documentation and a guardrail for data leaving the service.
- [ ] **[Dependencies as boundaries](../../../MainDocs/good-code-bad-code-handbook/23-fastapi.md#04-dependencies-as-boundaries)** — FastAPI dependencies make repeated request setup explicit, reusable, and visible in OpenAPI.
- [ ] **[Auth with security dependencies](../../../MainDocs/good-code-bad-code-handbook/23-fastapi.md#05-auth-with-security-dependencies)** — Auth should be a dependency boundary, not repeated header parsing in every route.
- [ ] **[Async handler boundaries](../../../MainDocs/good-code-bad-code-handbook/23-fastapi.md#06-async-handler-boundaries)** — An `async def` route should not hide blocking I/O inside the event loop.
- [ ] **[HTTPException handling](../../../MainDocs/good-code-bad-code-handbook/23-fastapi.md#07-httpexception-handling)** — Expected API failures should use explicit HTTP status codes and response shapes.
- [ ] **[Database session lifecycle](../../../MainDocs/good-code-bad-code-handbook/23-fastapi.md#08-database-session-lifecycle)** — Database sessions need request-scoped ownership, cleanup, and transaction intent.
- [ ] **[Testing with dependency overrides](../../../MainDocs/good-code-bad-code-handbook/23-fastapi.md#09-testing-with-dependency-overrides)** — FastAPI dependency overrides make integration-style API tests fast and focused.
- [ ] **[App structure and routers](../../../MainDocs/good-code-bad-code-handbook/23-fastapi.md#10-app-structure-and-routers)** — A FastAPI app should wire routers and middleware; feature behavior belongs in focused modules.

กฎใน [MainDocs/CORE-RULES.md](../../../MainDocs/CORE-RULES.md) และ [code-quality.md](../code-quality.md) มีผลเหนือกว่าเสมอ
