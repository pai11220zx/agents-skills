---
paths:
  - "**/*.ts"
  - "**/*.tsx"
  - "**/*.mts"
---
# TypeScript — Review Checklist

ก่อนบอกว่างานเสร็จ โค้ด TypeScript ทุกไฟล์ที่เขียนหรือแก้ต้องผ่านทุกข้อด้านล่าง ถ้าไม่แน่ใจข้อไหน ให้เปิดลิงก์ของข้อนั้นเพื่ออ่านตัวอย่าง Good/Bad Code

- [ ] **[Type inference and explicit boundaries](../../../MainDocs/good-code-bad-code-handbook/04-typescript.md#01-type-inference-and-explicit-boundaries)** — Annotate function inputs, return contracts, and exported APIs while letting local implementation details infer naturally.
- [ ] **[Narrowing unknown](../../../MainDocs/good-code-bad-code-handbook/04-typescript.md#02-narrowing-unknown)** — Narrow unknown input to make invalid states harder to express after validation.
- [ ] **[Avoiding unsafe assertions](../../../MainDocs/good-code-bad-code-handbook/04-typescript.md#03-avoiding-unsafe-assertions)** — Treat `as` as a last resort at trusted boundaries, not a way to skip validation.
- [ ] **[Discriminated unions](../../../MainDocs/good-code-bad-code-handbook/04-typescript.md#04-discriminated-unions)** — Use discriminated unions to make invalid states harder to express.
- [ ] **[Exhaustive checks with never](../../../MainDocs/good-code-bad-code-handbook/04-typescript.md#05-exhaustive-checks-with-never)** — Use a `never` assignment in the final branch to make missing union cases a type error.
- [ ] **[Precise function types](../../../MainDocs/good-code-bad-code-handbook/04-typescript.md#06-precise-function-types)** — Use precise function signatures to make invalid calls harder to express.
- [ ] **[Optional properties vs nullable values](../../../MainDocs/good-code-bad-code-handbook/04-typescript.md#07-optional-properties-vs-nullable-values)** — Use `?` when a property may be omitted and `null` when the property is present but intentionally empty.
- [ ] **[Generic constraints](../../../MainDocs/good-code-bad-code-handbook/04-typescript.md#08-generic-constraints)** — Use `extends` to keep generic functions flexible without losing the properties they rely on.
- [ ] **[Utility types at API boundaries](../../../MainDocs/good-code-bad-code-handbook/04-typescript.md#09-utility-types-at-api-boundaries)** — Use Pick, Omit, Partial, and Readonly to express boundary-specific contracts from existing domain types.
- [ ] **[Type-only imports and module boundaries](../../../MainDocs/good-code-bad-code-handbook/04-typescript.md#10-type-only-imports-and-module-boundaries)** — Use `import type` when a module only needs a type and keep runtime imports for values that execute.

กฎใน [MainDocs/CORE-RULES.md](../../../MainDocs/CORE-RULES.md) และ [code-quality.md](../code-quality.md) มีผลเหนือกว่าเสมอ
