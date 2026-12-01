---
paths:
  - "**/*.js"
  - "**/*.mjs"
  - "**/*.cjs"
  - "**/*.jsx"
---
# JavaScript — Review Checklist

ก่อนบอกว่างานเสร็จ โค้ด JavaScript ทุกไฟล์ที่เขียนหรือแก้ต้องผ่านทุกข้อด้านล่าง ถ้าไม่แน่ใจข้อไหน ให้เปิดลิงก์ของข้อนั้นเพื่ออ่านตัวอย่าง Good/Bad Code

- [ ] **[Strict equality and nullish checks](../../../MainDocs/good-code-bad-code-handbook/03-javascript.md#01-strict-equality-and-nullish-checks)** — Use strict equality for comparisons and nullish coalescing when only null or undefined should fall back.
- [ ] **[Guard clauses](../../../MainDocs/good-code-bad-code-handbook/03-javascript.md#02-guard-clauses)** — Let the common path stay shallow by returning early for invalid inputs.
- [ ] **[Validating data boundaries](../../../MainDocs/good-code-bad-code-handbook/03-javascript.md#03-validating-data-boundaries)** — Validate API, storage, and message payloads at the boundary before using nested fields.
- [ ] **[Naming side effects](../../../MainDocs/good-code-bad-code-handbook/03-javascript.md#04-naming-side-effects)** — Make mutation visible in the function name or return a new value instead.
- [ ] **[Array transformations](../../../MainDocs/good-code-bad-code-handbook/03-javascript.md#05-array-transformations)** — Prefer filter, map, and reduce when they describe the transformation without mutating input data.
- [ ] **[Async error handling](../../../MainDocs/good-code-bad-code-handbook/03-javascript.md#06-async-error-handling)** — Check both network failures and response status before trusting fetched data.
- [ ] **[Promise concurrency](../../../MainDocs/good-code-bad-code-handbook/03-javascript.md#07-promise-concurrency)** — Use Promise.all for independent required work and reserve sequential awaits for true dependencies.
- [ ] **[Event listener cleanup](../../../MainDocs/good-code-bad-code-handbook/03-javascript.md#08-event-listener-cleanup)** — Keep a stable handler reference and return a cleanup function when attaching listeners.
- [ ] **[Module boundaries and globals](../../../MainDocs/good-code-bad-code-handbook/03-javascript.md#09-module-boundaries-and-globals)** — Expose small functions from modules and pass dependencies in when code needs storage, network, or browser APIs.
- [ ] **[Dates and time zones](../../../MainDocs/good-code-bad-code-handbook/03-javascript.md#10-dates-and-time-zones)** — Use Intl date formatting and pass the intended time zone when the displayed day matters.

กฎใน [MainDocs/CORE-RULES.md](../../../MainDocs/CORE-RULES.md) และ [code-quality.md](../code-quality.md) มีผลเหนือกว่าเสมอ
