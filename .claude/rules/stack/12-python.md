---
paths:
  - "**/*.py"
---
# Python — Review Checklist

ก่อนบอกว่างานเสร็จ โค้ด Python ทุกไฟล์ที่เขียนหรือแก้ต้องผ่านทุกข้อด้านล่าง ถ้าไม่แน่ใจข้อไหน ให้เปิดลิงก์ของข้อนั้นเพื่ออ่านตัวอย่าง Good/Bad Code

- [ ] **[Naming and readability](../../../MainDocs/good-code-bad-code-handbook/12-python.md#01-naming-and-readability)** — Readable Python starts with names that describe the domain, not the implementation shortcut.
- [ ] **[Truthy, falsy, and None checks](../../../MainDocs/good-code-bad-code-handbook/12-python.md#02-truthy-falsy-and-none-checks)** — Use `is None` when absence is different from an empty value.
- [ ] **[Mutable default arguments](../../../MainDocs/good-code-bad-code-handbook/12-python.md#03-mutable-default-arguments)** — Default arguments are evaluated once, so mutable defaults can leak state between calls.
- [ ] **[List and dict comprehensions](../../../MainDocs/good-code-bad-code-handbook/12-python.md#04-list-and-dict-comprehensions)** — A comprehension should make simple filtering and mapping easier to read, not denser to parse.
- [ ] **[Exception boundaries](../../../MainDocs/good-code-bad-code-handbook/12-python.md#05-exception-boundaries)** — Specific exceptions make failure modes reviewable; blanket catches hide the bug you need to see.
- [ ] **[Context managers for files](../../../MainDocs/good-code-bad-code-handbook/12-python.md#06-context-managers-for-files)** — Resource lifetime should be visible in the code shape, not hidden in manual cleanup.
- [ ] **[Dataclasses for data shapes](../../../MainDocs/good-code-bad-code-handbook/12-python.md#07-dataclasses-for-data-shapes)** — A named data shape makes fields, defaults, and equality behavior easier to review.
- [ ] **[Type hints at boundaries](../../../MainDocs/good-code-bad-code-handbook/12-python.md#08-type-hints-at-boundaries)** — Type hints are most valuable at module boundaries, not as decoration on obvious local variables.
- [ ] **[Dependency injection for testability](../../../MainDocs/good-code-bad-code-handbook/12-python.md#09-dependency-injection-for-testability)** — Injected dependencies make side effects explicit and keep tests focused on behavior.
- [ ] **[Async and await boundaries](../../../MainDocs/good-code-bad-code-handbook/12-python.md#10-async-and-await-boundaries)** — Calling an async function creates work to await; it does not complete the work by itself.

กฎใน [MainDocs/CORE-RULES.md](../../../MainDocs/CORE-RULES.md) และ [code-quality.md](../code-quality.md) มีผลเหนือกว่าเสมอ
