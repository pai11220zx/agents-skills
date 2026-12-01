---
paths:
  - "**/package.json"
  - "**/server.{js,ts}"
  - "**/*.mjs"
  - "**/*.cjs"
---
# Node.js — Review Checklist

ก่อนบอกว่างานเสร็จ โค้ด Node.js ทุกไฟล์ที่เขียนหรือแก้ต้องผ่านทุกข้อด้านล่าง ถ้าไม่แน่ใจข้อไหน ให้เปิดลิงก์ของข้อนั้นเพื่ออ่านตัวอย่าง Good/Bad Code

- [ ] **[Runtime boundaries and entry points](../../../MainDocs/good-code-bad-code-handbook/08-nodejs.md#01-runtime-boundaries-and-entry-points)** — A Node module should be importable without starting the process or opening sockets.
- [ ] **[Async filesystem without blocking](../../../MainDocs/good-code-bad-code-handbook/08-nodejs.md#02-async-filesystem-without-blocking)** — Avoid synchronous filesystem calls inside HTTP handlers and other hot paths.
- [ ] **[Async failure boundaries](../../../MainDocs/good-code-bad-code-handbook/08-nodejs.md#03-async-failure-boundaries)** — Every async request path should have a clear failure path and one response.
- [ ] **[Environment variables and configuration](../../../MainDocs/good-code-bad-code-handbook/08-nodejs.md#04-environment-variables-and-configuration)** — Config should fail fast with clear messages instead of scattering process.env reads.
- [ ] **[Module side effects and startup code](../../../MainDocs/good-code-bad-code-handbook/08-nodejs.md#05-module-side-effects-and-startup-code)** — Side effects should live behind explicit start functions or entry points.
- [ ] **[Streams for large payloads](../../../MainDocs/good-code-bad-code-handbook/08-nodejs.md#06-streams-for-large-payloads)** — For large payloads, prefer pipeline-based streaming with an explicit error path.
- [ ] **[HTTP request lifecycle](../../../MainDocs/good-code-bad-code-handbook/08-nodejs.md#07-http-request-lifecycle)** — A request handler should validate early, read bounded input, and return after sending a response.
- [ ] **[Graceful shutdown and process signals](../../../MainDocs/good-code-bad-code-handbook/08-nodejs.md#08-graceful-shutdown-and-process-signals)** — A production Node process should drain HTTP and dependency connections before exit.
- [ ] **[Structured logging](../../../MainDocs/good-code-bad-code-handbook/08-nodejs.md#09-structured-logging)** — Logs should help correlate behavior without leaking secrets or personal data.
- [ ] **[Input validation and path safety](../../../MainDocs/good-code-bad-code-handbook/08-nodejs.md#10-input-validation-and-path-safety)** — Resolve user-controlled paths against an allowed root and reject traversal attempts.

กฎใน [MainDocs/CORE-RULES.md](../../../MainDocs/CORE-RULES.md) และ [code-quality.md](../code-quality.md) มีผลเหนือกว่าเสมอ
