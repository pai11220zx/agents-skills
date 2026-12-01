---
paths:
  - "**/*.php"
---
# PHP — Review Checklist

ก่อนบอกว่างานเสร็จ โค้ด PHP ทุกไฟล์ที่เขียนหรือแก้ต้องผ่านทุกข้อด้านล่าง ถ้าไม่แน่ใจข้อไหน ให้เปิดลิงก์ของข้อนั้นเพื่ออ่านตัวอย่าง Good/Bad Code

- [ ] **[Strict types and return types](../../../MainDocs/good-code-bad-code-handbook/13-php.md#01-strict-types-and-return-types)** — A PHP file that owns business rules should make parameter and return expectations visible at the function boundary.
- [ ] **[Input validation and filtering](../../../MainDocs/good-code-bad-code-handbook/13-php.md#02-input-validation-and-filtering)** — Superglobals are untrusted boundaries; normalize them into explicit values before using them.
- [ ] **[Output escaping for XSS](../../../MainDocs/good-code-bad-code-handbook/13-php.md#03-output-escaping-for-xss)** — Prepared statements protect SQL, but HTML output still needs context-aware escaping.
- [ ] **[PDO prepared statements](../../../MainDocs/good-code-bad-code-handbook/13-php.md#04-pdo-prepared-statements)** — SQL structure and SQL values should stay separate; PDO placeholders make that boundary reviewable.
- [ ] **[Password hashing and verification](../../../MainDocs/good-code-bad-code-handbook/13-php.md#05-password-hashing-and-verification)** — Passwords should go through password_hash and password_verify, never fast general-purpose hashes.
- [ ] **[Session handling and cookies](../../../MainDocs/good-code-bad-code-handbook/13-php.md#06-session-handling-and-cookies)** — Session code should make cookie flags and identity transitions visible to reviewers.
- [ ] **[Error handling and exceptions](../../../MainDocs/good-code-bad-code-handbook/13-php.md#07-error-handling-and-exceptions)** — Good PHP error handling separates developer diagnostics from user-facing responses.
- [ ] **[Autoloading and namespaces](../../../MainDocs/good-code-bad-code-handbook/13-php.md#08-autoloading-and-namespaces)** — Modern PHP code should make class ownership visible through namespaces instead of require chains.
- [ ] **[Configuration and secrets](../../../MainDocs/good-code-bad-code-handbook/13-php.md#09-configuration-and-secrets)** — Secrets should be runtime configuration, not strings committed next to application logic.
- [ ] **[Separating logic from templates](../../../MainDocs/good-code-bad-code-handbook/13-php.md#10-separating-logic-from-templates)** — Templates should render a prepared view model, not query databases or decide application flow.

กฎใน [MainDocs/CORE-RULES.md](../../../MainDocs/CORE-RULES.md) และ [code-quality.md](../code-quality.md) มีผลเหนือกว่าเสมอ
