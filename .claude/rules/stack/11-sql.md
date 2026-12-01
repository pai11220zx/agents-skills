---
paths:
  - "**/*.sql"
  - "docs/sql/**"
---
# SQL — Review Checklist

ก่อนบอกว่างานเสร็จ โค้ด SQL ทุกไฟล์ที่เขียนหรือแก้ต้องผ่านทุกข้อด้านล่าง ถ้าไม่แน่ใจข้อไหน ให้เปิดลิงก์ของข้อนั้นเพื่ออ่านตัวอย่าง Good/Bad Code

- [ ] **[Schema keys and constraints](../../../MainDocs/good-code-bad-code-handbook/11-sql.md#01-schema-keys-and-constraints)** — A schema should enforce the data rules the application depends on.
- [ ] **[Explicit SELECT columns](../../../MainDocs/good-code-bad-code-handbook/11-sql.md#02-explicit-select-columns)** — A query result is an API contract, so keep its shape intentional.
- [ ] **[Filtering and NULL handling](../../../MainDocs/good-code-bad-code-handbook/11-sql.md#03-filtering-and-null-handling)** — NULL is not equal to anything, so review nullable filters with extra care.
- [ ] **[Join cardinality](../../../MainDocs/good-code-bad-code-handbook/11-sql.md#04-join-cardinality)** — A join changes row count, so review the relationship before reviewing the selected columns.
- [ ] **[Aggregation and grouping](../../../MainDocs/good-code-bad-code-handbook/11-sql.md#05-aggregation-and-grouping)** — Every non-aggregated selected value should be part of the grouping intent.
- [ ] **[Index-friendly predicates](../../../MainDocs/good-code-bad-code-handbook/11-sql.md#06-index-friendly-predicates)** — A correct query can still be review-worthy if it prevents useful index access.
- [ ] **[Transactions for atomic workflows](../../../MainDocs/good-code-bad-code-handbook/11-sql.md#07-transactions-for-atomic-workflows)** — If one business action writes multiple rows, review where the transaction begins and ends.
- [ ] **[Migration backfills](../../../MainDocs/good-code-bad-code-handbook/11-sql.md#08-migration-backfills)** — A safe migration respects the data that already exists.
- [ ] **[Parameterized queries](../../../MainDocs/good-code-bad-code-handbook/11-sql.md#09-parameterized-queries)** — User input should become query data, not query text.
- [ ] **[Stable pagination](../../../MainDocs/good-code-bad-code-handbook/11-sql.md#10-stable-pagination)** — Pagination needs a stable order, not just a limit.

กฎใน [MainDocs/CORE-RULES.md](../../../MainDocs/CORE-RULES.md) และ [code-quality.md](../code-quality.md) มีผลเหนือกว่าเสมอ
