---
paths:
  - "**/*.css"
  - "**/*.scss"
---
# CSS — Review Checklist

ก่อนบอกว่างานเสร็จ โค้ด CSS ทุกไฟล์ที่เขียนหรือแก้ต้องผ่านทุกข้อด้านล่าง ถ้าไม่แน่ใจข้อไหน ให้เปิดลิงก์ของข้อนั้นเพื่ออ่านตัวอย่าง Good/Bad Code

- [ ] **[Box model sizing](../../../MainDocs/good-code-bad-code-handbook/02-css.md#01-box-model-sizing)** — Prefer border-box sizing so declared component width includes padding and borders.
- [ ] **[Cascade and specificity](../../../MainDocs/good-code-bad-code-handbook/02-css.md#02-cascade-and-specificity)** — Prefer component classes and modifiers over deep selectors, IDs, and repeated !important fixes.
- [ ] **[Flex layout boundaries](../../../MainDocs/good-code-bad-code-handbook/02-css.md#03-flex-layout-boundaries)** — Prefer local flex gaps over selectors that push margins onto every child.
- [ ] **[Grid layout tracks](../../../MainDocs/good-code-bad-code-handbook/02-css.md#04-grid-layout-tracks)** — Let grid define track rules with minmax and gaps instead of distributing width through floats or nth-child margins.
- [ ] **[Responsive units](../../../MainDocs/good-code-bad-code-handbook/02-css.md#05-responsive-units)** — Use bounded responsive values so scaling cannot make text too small or too large.
- [ ] **[Color contrast states](../../../MainDocs/good-code-bad-code-handbook/02-css.md#06-color-contrast-states)** — Pair state changes with contrast and focus treatment that users can perceive.
- [ ] **[State selectors and focus-visible](../../../MainDocs/good-code-bad-code-handbook/02-css.md#07-state-selectors-and-focus-visible)** — Use :focus-visible for keyboard focus and avoid removing outlines without a visible replacement.
- [ ] **[Logical properties](../../../MainDocs/good-code-bad-code-handbook/02-css.md#08-logical-properties)** — Prefer inline and block logical properties when left/right/top/bottom are not the real intent.
- [ ] **[Custom properties as design tokens](../../../MainDocs/good-code-bad-code-handbook/02-css.md#09-custom-properties-as-design-tokens)** — Name reusable color, spacing, radius, and component accents with custom properties.
- [ ] **[Motion and reduced motion](../../../MainDocs/good-code-bad-code-handbook/02-css.md#10-motion-and-reduced-motion)** — Pair animated UI with a prefers-reduced-motion path that keeps the state change clear.

กฎใน [MainDocs/CORE-RULES.md](../../../MainDocs/CORE-RULES.md) และ [code-quality.md](../code-quality.md) มีผลเหนือกว่าเสมอ
