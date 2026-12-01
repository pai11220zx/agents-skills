---
paths:
  - "**/*.html"
  - "**/*.htm"
---
# HTML — Review Checklist

ก่อนบอกว่างานเสร็จ โค้ด HTML ทุกไฟล์ที่เขียนหรือแก้ต้องผ่านทุกข้อด้านล่าง ถ้าไม่แน่ใจข้อไหน ให้เปิดลิงก์ของข้อนั้นเพื่ออ่านตัวอย่าง Good/Bad Code

- [ ] **[Document language and metadata](../../../MainDocs/good-code-bad-code-handbook/01-html.md#01-document-language-and-metadata)** — Start every page with language, charset, viewport, and a useful title.
- [ ] **[Semantic document structure](../../../MainDocs/good-code-bad-code-handbook/01-html.md#02-semantic-document-structure)** — Prefer meaningful landmarks over anonymous wrappers.
- [ ] **[Heading hierarchy](../../../MainDocs/good-code-bad-code-handbook/01-html.md#03-heading-hierarchy)** — Heading levels should outline the content in order, not act as font-size shortcuts.
- [ ] **[Links and navigation](../../../MainDocs/good-code-bad-code-handbook/01-html.md#04-links-and-navigation)** — If it takes the user somewhere, make it an anchor with a meaningful destination and label.
- [ ] **[Images and alternative text](../../../MainDocs/good-code-bad-code-handbook/01-html.md#05-images-and-alternative-text)** — Alt text should explain the image purpose in context, not repeat the file name.
- [ ] **[Accessible form labels](../../../MainDocs/good-code-bad-code-handbook/01-html.md#06-accessible-form-labels)** — Use a real label so the input keeps its name before, during, and after editing.
- [ ] **[Form help text and errors](../../../MainDocs/good-code-bad-code-handbook/01-html.md#07-form-help-text-and-errors)** — Use aria-describedby and aria-invalid to keep field guidance tied to the input.
- [ ] **[Interactive elements](../../../MainDocs/good-code-bad-code-handbook/01-html.md#08-interactive-elements)** — Reach for a native button when the user is triggering an action.
- [ ] **[Tables for tabular data](../../../MainDocs/good-code-bad-code-handbook/01-html.md#09-tables-for-tabular-data)** — When content is rows and columns of data, prefer table, caption, th, and scope.
- [ ] **[ARIA restraint](../../../MainDocs/good-code-bad-code-handbook/01-html.md#10-aria-restraint)** — Prefer native semantics; ARIA should clarify, not paper over the wrong element.

กฎใน [MainDocs/CORE-RULES.md](../../../MainDocs/CORE-RULES.md) และ [code-quality.md](../code-quality.md) มีผลเหนือกว่าเสมอ
