---
paths:
  - "**/*.lua"
---
# Lua — Review Checklist

ก่อนบอกว่างานเสร็จ โค้ด Lua ทุกไฟล์ที่เขียนหรือแก้ต้องผ่านทุกข้อด้านล่าง ถ้าไม่แน่ใจข้อไหน ให้เปิดลิงก์ของข้อนั้นเพื่ออ่านตัวอย่าง Good/Bad Code

- [ ] **[Tables as records and arrays](../../../MainDocs/good-code-bad-code-handbook/21-lua.md#01-tables-as-records-and-arrays)** — Lua table review should name whether a table is a record, array, map, or mixed structure.
- [ ] **[Nil boundaries and defaults](../../../MainDocs/good-code-bad-code-handbook/21-lua.md#02-nil-boundaries-and-defaults)** — Lua code should choose defaults at input boundaries instead of scattering nil checks through business logic.
- [ ] **[Module return contracts](../../../MainDocs/good-code-bad-code-handbook/21-lua.md#03-module-return-contracts)** — A Lua module should return the functions it wants callers to use and avoid mutating global state during import.
- [ ] **[Metatable operator boundaries](../../../MainDocs/good-code-bad-code-handbook/21-lua.md#04-metatable-operator-boundaries)** — Metatable review should check whether metamethods keep domain operations visible or hide side effects.
- [ ] **[Coroutine lifecycle](../../../MainDocs/good-code-bad-code-handbook/21-lua.md#05-coroutine-lifecycle)** — Lua coroutine code should inspect resume success and status before assuming a task advanced.
- [ ] **[pcall error handling](../../../MainDocs/good-code-bad-code-handbook/21-lua.md#06-pcall-error-handling)** — Lua host code should catch plugin failures at the boundary and return a result the caller can classify.
- [ ] **[Sandboxed execution](../../../MainDocs/good-code-bad-code-handbook/21-lua.md#07-sandboxed-execution)** — Dynamic Lua execution should run with a small explicit environment instead of the full global table.
- [ ] **[Embedded API boundaries](../../../MainDocs/good-code-bad-code-handbook/21-lua.md#08-embedded-api-boundaries)** — An embedded Lua API should expose narrow commands rather than raw host objects with broad mutation power.
- [ ] **[Configuration validation](../../../MainDocs/good-code-bad-code-handbook/21-lua.md#09-configuration-validation)** — Lua config review should check required fields and value types at load time.
- [ ] **[Busted test cases](../../../MainDocs/good-code-bad-code-handbook/21-lua.md#10-busted-test-cases)** — Lua tests should name the behavior, build a small fixture, and assert the exact output or error shape.

กฎใน [MainDocs/CORE-RULES.md](../../../MainDocs/CORE-RULES.md) และ [code-quality.md](../code-quality.md) มีผลเหนือกว่าเสมอ
