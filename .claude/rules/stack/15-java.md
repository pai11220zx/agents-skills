---
paths:
  - "**/*.java"
---
# Java — Review Checklist

ก่อนบอกว่างานเสร็จ โค้ด Java ทุกไฟล์ที่เขียนหรือแก้ต้องผ่านทุกข้อด้านล่าง ถ้าไม่แน่ใจข้อไหน ให้เปิดลิงก์ของข้อนั้นเพื่ออ่านตัวอย่าง Good/Bad Code

- [ ] **[Null handling and Optional boundaries](../../../MainDocs/good-code-bad-code-handbook/15-java.md#01-null-handling-and-optional-boundaries)** — A Java method should make missing data visible in its return type or exception path, not hide it behind a nullable value.
- [ ] **[Immutable data and defensive copies](../../../MainDocs/good-code-bad-code-handbook/15-java.md#02-immutable-data-and-defensive-copies)** — Objects that represent a completed decision should not change because a caller still holds a mutable collection reference.
- [ ] **[equals, hashCode, and value objects](../../../MainDocs/good-code-bad-code-handbook/15-java.md#03-equals-hashcode-and-value-objects)** — If a type can be used as a map key or set member, equality and hash behavior must be deliberate and consistent.
- [ ] **[Exception handling boundaries](../../../MainDocs/good-code-bad-code-handbook/15-java.md#04-exception-handling-boundaries)** — Exceptions should carry useful meaning inside the system and become user-facing responses only at a clear boundary.
- [ ] **[try-with-resources cleanup](../../../MainDocs/good-code-bad-code-handbook/15-java.md#05-try-with-resources-cleanup)** — Any Java object that must be closed should have an obvious owner and a cleanup path that survives exceptions.
- [ ] **[Generics and collection types](../../../MainDocs/good-code-bad-code-handbook/15-java.md#06-generics-and-collection-types)** — A Java collection type should tell reviewers what it contains and what key shape it expects.
- [ ] **[Streams vs readable loops](../../../MainDocs/good-code-bad-code-handbook/15-java.md#07-streams-vs-readable-loops)** — The best Java iteration shape is the one that makes intent and failure points easiest to review.
- [ ] **[Concurrency and shared state](../../../MainDocs/good-code-bad-code-handbook/15-java.md#08-concurrency-and-shared-state)** — If multiple threads can touch a value, the code should show which primitive owns synchronization.
- [ ] **[Records and DTO boundaries](../../../MainDocs/good-code-bad-code-handbook/15-java.md#09-records-and-dto-boundaries)** — Boundary data should cross the application as a named shape with validation close to the edge.
- [ ] **[Package and service boundaries](../../../MainDocs/good-code-bad-code-handbook/15-java.md#10-package-and-service-boundaries)** — A Java class is easier to review when HTTP, business rules, and persistence are separated by clear package boundaries.

กฎใน [MainDocs/CORE-RULES.md](../../../MainDocs/CORE-RULES.md) และ [code-quality.md](../code-quality.md) มีผลเหนือกว่าเสมอ
