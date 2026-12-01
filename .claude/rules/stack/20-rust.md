---
paths:
  - "**/*.rs"
  - "**/Cargo.toml"
---
# Rust — Review Checklist

ก่อนบอกว่างานเสร็จ โค้ด Rust ทุกไฟล์ที่เขียนหรือแก้ต้องผ่านทุกข้อด้านล่าง ถ้าไม่แน่ใจข้อไหน ให้เปิดลิงก์ของข้อนั้นเพื่ออ่านตัวอย่าง Good/Bad Code

- [ ] **[Ownership and borrowing](../../../MainDocs/good-code-bad-code-handbook/20-rust.md#01-ownership-and-borrowing)** — A Rust function should take ownership only when it stores, transforms, or consumes the value.
- [ ] **[Lifetimes for returned data](../../../MainDocs/good-code-bad-code-handbook/20-rust.md#02-lifetimes-for-returned-data)** — A returned reference should point to data owned outside the function, with a lifetime that makes that relationship visible.
- [ ] **[Result error boundaries](../../../MainDocs/good-code-bad-code-handbook/20-rust.md#03-result-error-boundaries)** — Rust boundary code should return typed errors instead of panicking on expected failure paths.
- [ ] **[Option instead of unwrap](../../../MainDocs/good-code-bad-code-handbook/20-rust.md#04-option-instead-of-unwrap)** — A Rust lookup that can miss should keep the miss path visible instead of unwrapping inside helper code.
- [ ] **[Pattern matching exhaustiveness](../../../MainDocs/good-code-bad-code-handbook/20-rust.md#05-pattern-matching-exhaustiveness)** — Rust enum reviews should prefer exhaustive matching over string flags or default branches that hide new states.
- [ ] **[Traits and generic contracts](../../../MainDocs/good-code-bad-code-handbook/20-rust.md#06-traits-and-generic-contracts)** — A Rust generic should declare the smallest trait contract needed by the function body.
- [ ] **[Iterator ownership](../../../MainDocs/good-code-bad-code-handbook/20-rust.md#07-iterator-ownership)** — A Rust loop should make collection ownership visible through the iterator method it chooses.
- [ ] **[Async Send and Sync boundaries](../../../MainDocs/good-code-bad-code-handbook/20-rust.md#08-async-send-and-sync-boundaries)** — Rust async review should check which values cross await points and task boundaries.
- [ ] **[Cargo feature dependencies](../../../MainDocs/good-code-bad-code-handbook/20-rust.md#09-cargo-feature-dependencies)** — A Rust crate should make optional integrations explicit through Cargo features and guarded code paths.
- [ ] **[Tests, fixtures, and assertions](../../../MainDocs/good-code-bad-code-handbook/20-rust.md#10-tests-fixtures-and-assertions)** — A Rust test should name the input fixture and assert the observable result that protects the review rule.

กฎใน [MainDocs/CORE-RULES.md](../../../MainDocs/CORE-RULES.md) และ [code-quality.md](../code-quality.md) มีผลเหนือกว่าเสมอ
