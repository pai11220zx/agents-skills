---
paths:
  - "**/*.jsx"
  - "**/*.tsx"
---
# React — Review Checklist

ก่อนบอกว่างานเสร็จ โค้ด React ทุกไฟล์ที่เขียนหรือแก้ต้องผ่านทุกข้อด้านล่าง ถ้าไม่แน่ใจข้อไหน ให้เปิดลิงก์ของข้อนั้นเพื่ออ่านตัวอย่าง Good/Bad Code

- [ ] **[Props component boundaries](../../../MainDocs/good-code-bad-code-handbook/05-react.md#01-props-component-boundaries)** — Prefer explicit props for presentational components over hidden app-state reach-ins.
- [ ] **[Stable keys in lists](../../../MainDocs/good-code-bad-code-handbook/05-react.md#02-stable-keys-in-lists)** — Prefer durable IDs for list keys instead of array positions.
- [ ] **[Derived state](../../../MainDocs/good-code-bad-code-handbook/05-react.md#03-derived-state)** — Prefer render-time derived values when state can be calculated from existing data.
- [ ] **[Updating state from previous state](../../../MainDocs/good-code-bad-code-handbook/05-react.md#04-updating-state-from-previous-state)** — When state depends on prior state, pass an updater function to the setter.
- [ ] **[Controlled form inputs](../../../MainDocs/good-code-bad-code-handbook/05-react.md#05-controlled-form-inputs)** — Controlled inputs make the displayed value and submitted value come from one source.
- [ ] **[Effect dependencies](../../../MainDocs/good-code-bad-code-handbook/05-react.md#06-effect-dependencies)** — Complete dependency arrays make effects follow the data they read.
- [ ] **[Async effect cleanup](../../../MainDocs/good-code-bad-code-handbook/05-react.md#07-async-effect-cleanup)** — Clean up async effects when inputs change or the component unmounts.
- [ ] **[Context boundaries](../../../MainDocs/good-code-bad-code-handbook/05-react.md#08-context-boundaries)** — Keep context narrow so components do not subscribe to unrelated app state.
- [ ] **[Memoization when it helps](../../../MainDocs/good-code-bad-code-handbook/05-react.md#09-memoization-when-it-helps)** — Memoization should have a clear cost to avoid and a complete dependency list.
- [ ] **[Composition over prop flags](../../../MainDocs/good-code-bad-code-handbook/05-react.md#10-composition-over-prop-flags)** — Use children and named slots when a component has multiple content variants.

กฎใน [MainDocs/CORE-RULES.md](../../../MainDocs/CORE-RULES.md) และ [code-quality.md](../code-quality.md) มีผลเหนือกว่าเสมอ
