---
paths:
  - "**/app.{js,ts}"
  - "**/server.{js,ts}"
  - "**/routes/**"
  - "**/middleware*/**"
---
# Express — Review Checklist

ก่อนบอกว่างานเสร็จ โค้ด Express ทุกไฟล์ที่เขียนหรือแก้ต้องผ่านทุกข้อด้านล่าง ถ้าไม่แน่ใจข้อไหน ให้เปิดลิงก์ของข้อนั้นเพื่ออ่านตัวอย่าง Good/Bad Code

- [ ] **[App factory vs server startup](../../../MainDocs/good-code-bad-code-handbook/09-express.md#01-app-factory-vs-server-startup)** — An Express app should be buildable for tests without opening a port.
- [ ] **[Router boundaries](../../../MainDocs/good-code-bad-code-handbook/09-express.md#02-router-boundaries)** — Routers should own one resource area and receive services instead of reaching into globals.
- [ ] **[Middleware order](../../../MainDocs/good-code-bad-code-handbook/09-express.md#03-middleware-order)** — Express middleware order is behavior, not decoration.
- [ ] **[Request validation](../../../MainDocs/good-code-bad-code-handbook/09-express.md#04-request-validation)** — Route handlers should pass validated values to services, not raw request bodies.
- [ ] **[Async route error forwarding](../../../MainDocs/good-code-bad-code-handbook/09-express.md#05-async-route-error-forwarding)** — Async routes should either be awaited by Express or explicitly forwarded to next.
- [ ] **[Central error handler](../../../MainDocs/good-code-bad-code-handbook/09-express.md#06-central-error-handler)** — A central error handler keeps status codes, logging, and response bodies consistent.
- [ ] **[Response shape consistency](../../../MainDocs/good-code-bad-code-handbook/09-express.md#07-response-shape-consistency)** — Clients should not need route-specific parsing rules for common API responses.
- [ ] **[Auth middleware boundaries](../../../MainDocs/good-code-bad-code-handbook/09-express.md#08-auth-middleware-boundaries)** — Routes should consume trusted auth context instead of reparsing credentials.
- [ ] **[Rate limiting and trust proxy](../../../MainDocs/good-code-bad-code-handbook/09-express.md#09-rate-limiting-and-trust-proxy)** — Rate limiting should use a deliberate client identity, especially behind proxies.
- [ ] **[Avoiding business logic in routes](../../../MainDocs/good-code-bad-code-handbook/09-express.md#10-avoiding-business-logic-in-routes)** — Routes should translate HTTP to application calls, not contain the whole use case.

กฎใน [MainDocs/CORE-RULES.md](../../../MainDocs/CORE-RULES.md) และ [code-quality.md](../code-quality.md) มีผลเหนือกว่าเสมอ
