---
paths:
  - "**/next.config.*"
  - "**/app/**/*.tsx"
  - "**/app/**/*.ts"
---
# Next.js — Review Checklist

ก่อนบอกว่างานเสร็จ โค้ด Next.js ทุกไฟล์ที่เขียนหรือแก้ต้องผ่านทุกข้อด้านล่าง ถ้าไม่แน่ใจข้อไหน ให้เปิดลิงก์ของข้อนั้นเพื่ออ่านตัวอย่าง Good/Bad Code

- [ ] **[App Router file conventions](../../../MainDocs/good-code-bad-code-handbook/07-nextjs.md#01-app-router-file-conventions)** — Routes should be expressed with folders and special files, not invented naming schemes.
- [ ] **[Layout and page boundaries](../../../MainDocs/good-code-bad-code-handbook/07-nextjs.md#02-layout-and-page-boundaries)** — Layouts should hold persistent UI while pages own the leaf route content.
- [ ] **[Server vs Client Components](../../../MainDocs/good-code-bad-code-handbook/07-nextjs.md#03-server-vs-client-components)** — Do not move a whole route to the client just because one child needs state.
- [ ] **[Small client component islands](../../../MainDocs/good-code-bad-code-handbook/07-nextjs.md#04-small-client-component-islands)** — A tiny client island keeps static UI and server data out of the browser bundle.
- [ ] **[Server-side data fetching](../../../MainDocs/good-code-bad-code-handbook/07-nextjs.md#05-server-side-data-fetching)** — Server Components can fetch data close to the source without exposing secrets to the client.
- [ ] **[Parallel data fetching](../../../MainDocs/good-code-bad-code-handbook/07-nextjs.md#06-parallel-data-fetching)** — Independent server requests should be initiated together, then awaited together.
- [ ] **[Loading and error boundaries](../../../MainDocs/good-code-bad-code-handbook/07-nextjs.md#07-loading-and-error-boundaries)** — Use loading and error files to keep navigation responsive and failures contained.
- [ ] **[Caching and revalidation intent](../../../MainDocs/good-code-bad-code-handbook/07-nextjs.md#08-caching-and-revalidation-intent)** — Cache data with an explicit lifetime or tag when shared content can be reused.
- [ ] **[Metadata per route](../../../MainDocs/good-code-bad-code-handbook/07-nextjs.md#09-metadata-per-route)** — Route metadata should live in metadata exports or generateMetadata.
- [ ] **[Route handlers as API boundaries](../../../MainDocs/good-code-bad-code-handbook/07-nextjs.md#10-route-handlers-as-api-boundaries)** — Route handlers should validate requests and return explicit HTTP responses.

กฎใน [MainDocs/CORE-RULES.md](../../../MainDocs/CORE-RULES.md) และ [code-quality.md](../code-quality.md) มีผลเหนือกว่าเสมอ
