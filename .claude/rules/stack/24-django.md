---
paths:
  - "**/{models,views,urls,settings,forms,admin}.py"
  - "**/migrations/*.py"
---
# Django — Review Checklist

ก่อนบอกว่างานเสร็จ โค้ด Django ทุกไฟล์ที่เขียนหรือแก้ต้องผ่านทุกข้อด้านล่าง ถ้าไม่แน่ใจข้อไหน ให้เปิดลิงก์ของข้อนั้นเพื่ออ่านตัวอย่าง Good/Bad Code

- [ ] **[URL pattern order](../../../MainDocs/good-code-bad-code-handbook/24-django.md#01-url-pattern-order)** — Django checks URL patterns in order, so route order is application behavior.
- [ ] **[Model fields and constraints](../../../MainDocs/good-code-bad-code-handbook/24-django.md#02-model-fields-and-constraints)** — A Django model should express business invariants, not just provide loose columns.
- [ ] **[QuerySets and lazy evaluation](../../../MainDocs/good-code-bad-code-handbook/24-django.md#03-querysets-and-lazy-evaluation)** — QuerySets are lazy; review where they are built, sliced, and finally evaluated.
- [ ] **[Model manager boundaries](../../../MainDocs/good-code-bad-code-handbook/24-django.md#04-model-manager-boundaries)** — Repeated filters are a sign that a query rule needs a named boundary.
- [ ] **[Forms and validation](../../../MainDocs/good-code-bad-code-handbook/24-django.md#05-forms-and-validation)** — Request data should become cleaned data before it changes the database.
- [ ] **[Class-based view responsibilities](../../../MainDocs/good-code-bad-code-handbook/24-django.md#06-class-based-view-responsibilities)** — A class-based view should clarify the request flow, not become a dumping ground for every concern.
- [ ] **[CSRF and unsafe methods](../../../MainDocs/good-code-bad-code-handbook/24-django.md#07-csrf-and-unsafe-methods)** — Unsafe methods such as POST should keep CSRF protection unless there is a deliberate API boundary.
- [ ] **[Settings by environment](../../../MainDocs/good-code-bad-code-handbook/24-django.md#08-settings-by-environment)** — Django settings are operational code; review them with security and deployment in mind.
- [ ] **[Transactions and side effects](../../../MainDocs/good-code-bad-code-handbook/24-django.md#09-transactions-and-side-effects)** — Database changes and external notifications need an explicit ordering contract.
- [ ] **[Test client and fixtures](../../../MainDocs/good-code-bad-code-handbook/24-django.md#10-test-client-and-fixtures)** — A useful Django view test proves the request behavior, not just that some text appeared.

กฎใน [MainDocs/CORE-RULES.md](../../../MainDocs/CORE-RULES.md) และ [code-quality.md](../code-quality.md) มีผลเหนือกว่าเสมอ
