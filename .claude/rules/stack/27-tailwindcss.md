---
paths:
  - "**/tailwind.config.*"
  - "**/*.css"
  - "**/*.html"
  - "**/*.tsx"
  - "**/*.jsx"
  - "**/*.vue"
---
# Tailwind CSS — Review Checklist

ก่อนบอกว่างานเสร็จ โค้ด Tailwind CSS ทุกไฟล์ที่เขียนหรือแก้ต้องผ่านทุกข้อด้านล่าง ถ้าไม่แน่ใจข้อไหน ให้เปิดลิงก์ของข้อนั้นเพื่ออ่านตัวอย่าง Good/Bad Code

- [ ] **[Utility composition readability](../../../MainDocs/good-code-bad-code-handbook/27-tailwindcss.md#01-utility-composition-readability)** — A utility-first class list still needs structure; readable grouping makes design intent reviewable.
- [ ] **[Responsive breakpoints](../../../MainDocs/good-code-bad-code-handbook/27-tailwindcss.md#02-responsive-breakpoints)** — Responsive utilities should describe how a small-screen layout grows, not how a large layout is squeezed down.
- [ ] **[State variants: hover, focus, and disabled](../../../MainDocs/good-code-bad-code-handbook/27-tailwindcss.md#03-state-variants-hover-focus-and-disabled)** — Buttons and links should expose hover, focus-visible, and disabled states with the same care as their default style.
- [ ] **[Spacing and layout consistency](../../../MainDocs/good-code-bad-code-handbook/27-tailwindcss.md#04-spacing-and-layout-consistency)** — Repeated spacing utilities should reveal a rhythm; random values usually reveal local visual patching.
- [ ] **[Theme tokens and custom values](../../../MainDocs/good-code-bad-code-handbook/27-tailwindcss.md#05-theme-tokens-and-custom-values)** — A repeated color, spacing, or radius should usually become a token that reviewers can discuss by name.
- [ ] **[Dark mode variants](../../../MainDocs/good-code-bad-code-handbook/27-tailwindcss.md#06-dark-mode-variants)** — Dark mode should cover background, text, border, and state colors, not only the most visible foreground color.
- [ ] **[Class reuse and component boundaries](../../../MainDocs/good-code-bad-code-handbook/27-tailwindcss.md#07-class-reuse-and-component-boundaries)** — Repeated Tailwind strings are still duplication; extract them when they represent the same UI concept.
- [ ] **[Arbitrary values with restraint](../../../MainDocs/good-code-bad-code-handbook/27-tailwindcss.md#08-arbitrary-values-with-restraint)** — Arbitrary values are a precision tool; overuse makes the design system invisible to reviewers.
- [ ] **[Accessibility: contrast and focus](../../../MainDocs/good-code-bad-code-handbook/27-tailwindcss.md#09-accessibility-contrast-and-focus)** — Utility classes can make accessibility explicit when contrast, focus, and labels are part of the class list.
- [ ] **[Conditional classes and conflicts](../../../MainDocs/good-code-bad-code-handbook/27-tailwindcss.md#10-conditional-classes-and-conflicts)** — Conditional Tailwind should make variant precedence obvious; conflicting utilities turn state review into guesswork.

กฎใน [MainDocs/CORE-RULES.md](../../../MainDocs/CORE-RULES.md) และ [code-quality.md](../code-quality.md) มีผลเหนือกว่าเสมอ
