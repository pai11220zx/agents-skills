---
paths:
  - "**/*.cs"
  - "**/*.csproj"
---
# C# — Review Checklist

ก่อนบอกว่างานเสร็จ โค้ด C# ทุกไฟล์ที่เขียนหรือแก้ต้องผ่านทุกข้อด้านล่าง ถ้าไม่แน่ใจข้อไหน ให้เปิดลิงก์ของข้อนั้นเพื่ออ่านตัวอย่าง Good/Bad Code

- [ ] **[Nullable reference boundaries](../../../MainDocs/good-code-bad-code-handbook/19-csharp.md#01-nullable-reference-boundaries)** — A C# method should make absence visible in its return type so callers choose the missing-data response at the boundary.
- [ ] **[Records and immutable DTOs](../../../MainDocs/good-code-bad-code-handbook/19-csharp.md#02-records-and-immutable-dtos)** — DTOs are easier to review when construction and mutation are separate: map once, then pass a stable value.
- [ ] **[Async await and cancellation](../../../MainDocs/good-code-bad-code-handbook/19-csharp.md#03-async-await-and-cancellation)** — Async C# code should carry `CancellationToken` through every operation that can wait on I/O.
- [ ] **[Dependency injection boundaries](../../../MainDocs/good-code-bad-code-handbook/19-csharp.md#04-dependency-injection-boundaries)** — A C# service should reveal the collaborators it needs instead of constructing database, clock, or HTTP clients inside methods.
- [ ] **[Using declarations and disposal](../../../MainDocs/good-code-bad-code-handbook/19-csharp.md#05-using-declarations-and-disposal)** — Disposable resources should have a scope-owned lifetime so exceptions and early returns still release them.
- [ ] **[Exceptions and result boundaries](../../../MainDocs/good-code-bad-code-handbook/19-csharp.md#06-exceptions-and-result-boundaries)** — C# exception handling should preserve the failure reason until a boundary can map it to HTTP, UI, or logging.
- [ ] **[LINQ query intent](../../../MainDocs/good-code-bad-code-handbook/19-csharp.md#07-linq-query-intent)** — LINQ works best when each step names a collection transformation, not when the query hides mutation or logging.
- [ ] **[Pattern matching switches](../../../MainDocs/good-code-bad-code-handbook/19-csharp.md#08-pattern-matching-switches)** — A C# switch expression should show each known state and make unknown states visible instead of silently falling through.
- [ ] **[Options configuration](../../../MainDocs/good-code-bad-code-handbook/19-csharp.md#09-options-configuration)** — Configuration should cross into services as typed values that were validated during startup.
- [ ] **[Unit tests with arrange act assert](../../../MainDocs/good-code-bad-code-handbook/19-csharp.md#10-unit-tests-with-arrange-act-assert)** — A C# test should name the behavior, create only the data it needs, execute one action, and assert the observable result.

กฎใน [MainDocs/CORE-RULES.md](../../../MainDocs/CORE-RULES.md) และ [code-quality.md](../code-quality.md) มีผลเหนือกว่าเสมอ
