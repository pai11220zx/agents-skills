---
paths:
  - "**/*.cpp"
  - "**/*.cc"
  - "**/*.cxx"
  - "**/*.hpp"
  - "**/*.hh"
---
# C++ — Review Checklist

ก่อนบอกว่างานเสร็จ โค้ด C++ ทุกไฟล์ที่เขียนหรือแก้ต้องผ่านทุกข้อด้านล่าง ถ้าไม่แน่ใจข้อไหน ให้เปิดลิงก์ของข้อนั้นเพื่ออ่านตัวอย่าง Good/Bad Code

- [ ] **[RAII resource ownership](../../../MainDocs/good-code-bad-code-handbook/18-cpp.md#01-raii-resource-ownership)** — C++ resource code should tie acquisition to an object lifetime, so exits through return or exception still release the resource.
- [ ] **[Smart pointer ownership](../../../MainDocs/good-code-bad-code-handbook/18-cpp.md#02-smart-pointer-ownership)** — A C++ API should show ownership in its type: `unique_ptr` for one owner, `shared_ptr` for shared lifetime, and raw pointers for observation.
- [ ] **[Move semantics and lifetimes](../../../MainDocs/good-code-bad-code-handbook/18-cpp.md#03-move-semantics-and-lifetimes)** — Reference members are lifetime contracts; prefer owned values when the object needs data after the caller returns.
- [ ] **[Const references and string_view](../../../MainDocs/good-code-bad-code-handbook/18-cpp.md#04-const-references-and-string_view)** — Read-only C++ parameters should say whether they borrow data, copy data, or mutate data.
- [ ] **[Rule of zero](../../../MainDocs/good-code-bad-code-handbook/18-cpp.md#05-rule-of-zero)** — If a class does not own raw resources directly, it usually should not define a destructor, copy constructor, or move constructor.
- [ ] **[Exception boundaries](../../../MainDocs/good-code-bad-code-handbook/18-cpp.md#06-exception-boundaries)** — Exceptions should travel with meaning until a boundary can translate them into a status, response, or log record.
- [ ] **[Template constraints](../../../MainDocs/good-code-bad-code-handbook/18-cpp.md#07-template-constraints)** — Template code should name the operations it needs, because unconstrained templates fail far from the call site.
- [ ] **[Algorithm and iterator intent](../../../MainDocs/good-code-bad-code-handbook/18-cpp.md#08-algorithm-and-iterator-intent)** — A standard algorithm can make a range operation read as a single reviewable action instead of a custom loop.
- [ ] **[Scoped locks for shared state](../../../MainDocs/good-code-bad-code-handbook/18-cpp.md#09-scoped-locks-for-shared-state)** — Mutex code should make the lock lifetime visible in scope, not depend on matching manual lock and unlock calls.
- [ ] **[Unit tests for edge cases](../../../MainDocs/good-code-bad-code-handbook/18-cpp.md#10-unit-tests-for-edge-cases)** — A C++ test should encode the boundary expectation in assertions so CI can fail without human log reading.

กฎใน [MainDocs/CORE-RULES.md](../../../MainDocs/CORE-RULES.md) และ [code-quality.md](../code-quality.md) มีผลเหนือกว่าเสมอ
