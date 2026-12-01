---
paths:
  - "**/*.vue"
---
# Vue — Review Checklist

ก่อนบอกว่างานเสร็จ โค้ด Vue ทุกไฟล์ที่เขียนหรือแก้ต้องผ่านทุกข้อด้านล่าง ถ้าไม่แน่ใจข้อไหน ให้เปิดลิงก์ของข้อนั้นเพื่ออ่านตัวอย่าง Good/Bad Code

- [ ] **[Single-file component boundaries](../../../MainDocs/good-code-bad-code-handbook/06-vue.md#01-single-file-component-boundaries)** — A Vue SFC should show what it receives, what it renders, and which events it can send back.
- [ ] **[Props and emits contracts](../../../MainDocs/good-code-bad-code-handbook/06-vue.md#02-props-and-emits-contracts)** — Props describe input from the parent; emits describe output back to the parent.
- [ ] **[Computed values versus watchers](../../../MainDocs/good-code-bad-code-handbook/06-vue.md#03-computed-values-versus-watchers)** — If a value can be derived from reactive inputs, prefer computed over a watcher that copies state.
- [ ] **[List rendering keys](../../../MainDocs/good-code-bad-code-handbook/06-vue.md#04-list-rendering-keys)** — A v-for key should identify the data item, not its current position in the array.
- [ ] **[Form v-model boundaries](../../../MainDocs/good-code-bad-code-handbook/06-vue.md#05-form-v-model-boundaries)** — A form component should own draft input state and send a committed value back through an event.
- [ ] **[Composables and state ownership](../../../MainDocs/good-code-bad-code-handbook/06-vue.md#06-composables-and-state-ownership)** — A composable should return the state and actions one caller needs, without sharing mutable module state by accident.
- [ ] **[Async state, loading, and errors](../../../MainDocs/good-code-bad-code-handbook/06-vue.md#07-async-state-loading-and-errors)** — Async Vue components need visible loading and error paths, not only a happy-path ref assignment.
- [ ] **[Pinia store actions](../../../MainDocs/good-code-bad-code-handbook/06-vue.md#08-pinia-store-actions)** — A Pinia store should expose state, derived getters, and named actions instead of letting components mutate shared state from any file.
- [ ] **[Provide and inject boundaries](../../../MainDocs/good-code-bad-code-handbook/06-vue.md#09-provide-and-inject-boundaries)** — Injected values should have a small contract, a typed key, and a provider close to the feature that owns the context.
- [ ] **[Slots for component composition](../../../MainDocs/good-code-bad-code-handbook/06-vue.md#10-slots-for-component-composition)** — Slots let the parent own variable content while the child owns shared structure and accessibility.

กฎใน [MainDocs/CORE-RULES.md](../../../MainDocs/CORE-RULES.md) และ [code-quality.md](../code-quality.md) มีผลเหนือกว่าเสมอ
