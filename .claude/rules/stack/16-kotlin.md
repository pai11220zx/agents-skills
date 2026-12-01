---
paths:
  - "**/*.kt"
  - "**/*.kts"
---
# Kotlin — Review Checklist

ก่อนบอกว่างานเสร็จ โค้ด Kotlin ทุกไฟล์ที่เขียนหรือแก้ต้องผ่านทุกข้อด้านล่าง ถ้าไม่แน่ใจข้อไหน ให้เปิดลิงก์ของข้อนั้นเพื่ออ่านตัวอย่าง Good/Bad Code

- [ ] **[Null safety boundaries](../../../MainDocs/good-code-bad-code-handbook/16-kotlin.md#01-null-safety-boundaries)** — Kotlin review should make nullable contracts visible where request or Java data enters the code.
- [ ] **[Data class immutability](../../../MainDocs/good-code-bad-code-handbook/16-kotlin.md#02-data-class-immutability)** — Kotlin data classes should protect value state from caller mutation after construction.
- [ ] **[Sealed result states](../../../MainDocs/good-code-bad-code-handbook/16-kotlin.md#03-sealed-result-states)** — A sealed result lets reviewers see every branch the caller must render or log.
- [ ] **[Scope function intent](../../../MainDocs/good-code-bad-code-handbook/16-kotlin.md#04-scope-function-intent)** — Kotlin scope functions should reveal whether code transforms a value, configures an object, or records a side effect.
- [ ] **[Collection transformations](../../../MainDocs/good-code-bad-code-handbook/16-kotlin.md#05-collection-transformations)** — Kotlin collection review should connect `filter`, `map`, and `mapNotNull` to the domain rule being applied.
- [ ] **[Coroutine scope lifecycle](../../../MainDocs/good-code-bad-code-handbook/16-kotlin.md#06-coroutine-scope-lifecycle)** — Kotlin coroutine review should check which scope owns each child job and how cancellation reaches it.
- [ ] **[Flow state streams](../../../MainDocs/good-code-bad-code-handbook/16-kotlin.md#07-flow-state-streams)** — Kotlin Flow review should separate stream transformation from the lifecycle that collects it.
- [ ] **[Resource use boundaries](../../../MainDocs/good-code-bad-code-handbook/16-kotlin.md#08-resource-use-boundaries)** — Kotlin resource review should pair every opened stream with `use` or another explicit close path.
- [ ] **[JVM interop platform types](../../../MainDocs/good-code-bad-code-handbook/16-kotlin.md#09-jvm-interop-platform-types)** — Kotlin review should add a boundary check when Java APIs return values without nullability metadata.
- [ ] **[Kotest fixtures and assertions](../../../MainDocs/good-code-bad-code-handbook/16-kotlin.md#10-kotest-fixtures-and-assertions)** — Kotlin tests should assert the result shape that callers depend on, not only that a function returned a value.

กฎใน [MainDocs/CORE-RULES.md](../../../MainDocs/CORE-RULES.md) และ [code-quality.md](../code-quality.md) มีผลเหนือกว่าเสมอ
