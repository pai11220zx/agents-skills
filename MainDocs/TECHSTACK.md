# 🧰 Tech Stack ที่อนุญาต (TECHSTACK)

แต่ละโปรเจกต์เลือก stack ของตัวเองตอนเริ่มต้นด้วย `/project-starter` โดยเลือกจากรายการในไฟล์นี้
แต่ละ track มีคู่มือใน handbook และไฟล์ rule ใน `.claude/rules/stack/` (มี Review Checklist 10 ข้อในตัว) ซึ่งโหลดเองเมื่อแตะไฟล์ที่ตรงกับ Globs
track ที่โปรเจกต์ไม่ได้ใช้ ให้ลบทั้งไฟล์ handbook และไฟล์ rule ออกเป็นคู่ แล้วลบแถวในตารางนี้ (`/project-starter` ทำให้หลังผู้ใช้ยืนยัน)
ต้องการเพิ่ม track ใหม่ ให้เพิ่ม 3 อย่าง: ไฟล์ handbook + ไฟล์ rule + แถวในตารางนี้

---

## Foundations

| Track | Handbook | Rule | Globs |
|---|---|---|---|
| HTML | [01-html.md](good-code-bad-code-handbook/01-html.md) | `.claude/rules/stack/01-html.md` | `**/*.html`, `**/*.htm` |
| CSS | [02-css.md](good-code-bad-code-handbook/02-css.md) | `.claude/rules/stack/02-css.md` | `**/*.css`, `**/*.scss` |
| JavaScript | [03-javascript.md](good-code-bad-code-handbook/03-javascript.md) | `.claude/rules/stack/03-javascript.md` | `**/*.js`, `**/*.mjs`, `**/*.cjs`, `**/*.jsx` |
| TypeScript | [04-typescript.md](good-code-bad-code-handbook/04-typescript.md) | `.claude/rules/stack/04-typescript.md` | `**/*.ts`, `**/*.tsx`, `**/*.mts` |
| Git | [22-git.md](good-code-bad-code-handbook/22-git.md) | `.claude/rules/stack/22-git.md` | *(โหลดทุก session — ห้ามลบ)* |

## Frontend

| Track | Handbook | Rule | Globs |
|---|---|---|---|
| React | [05-react.md](good-code-bad-code-handbook/05-react.md) | `.claude/rules/stack/05-react.md` | `**/*.jsx`, `**/*.tsx` |
| Vue | [06-vue.md](good-code-bad-code-handbook/06-vue.md) | `.claude/rules/stack/06-vue.md` | `**/*.vue` |
| Next.js | [07-nextjs.md](good-code-bad-code-handbook/07-nextjs.md) | `.claude/rules/stack/07-nextjs.md` | `**/next.config.*`, `**/app/**/*.tsx`, `**/app/**/*.ts` |
| Tailwind CSS | [27-tailwindcss.md](good-code-bad-code-handbook/27-tailwindcss.md) | `.claude/rules/stack/27-tailwindcss.md` | `**/tailwind.config.*`, `**/*.css`, `**/*.html`, `**/*.tsx`, `**/*.jsx`, `**/*.vue` |

## Backend

| Track | Handbook | Rule | Globs |
|---|---|---|---|
| Node.js | [08-nodejs.md](good-code-bad-code-handbook/08-nodejs.md) | `.claude/rules/stack/08-nodejs.md` | `**/package.json`, `**/server.{js,ts}`, `**/*.mjs`, `**/*.cjs` |
| Express | [09-express.md](good-code-bad-code-handbook/09-express.md) | `.claude/rules/stack/09-express.md` | `**/app.{js,ts}`, `**/server.{js,ts}`, `**/routes/**`, `**/middleware*/**` |
| NestJS | [10-nestjs.md](good-code-bad-code-handbook/10-nestjs.md) | `.claude/rules/stack/10-nestjs.md` | `**/*.{module,controller,service,guard,pipe,interceptor,filter}.ts` |
| Python | [12-python.md](good-code-bad-code-handbook/12-python.md) | `.claude/rules/stack/12-python.md` | `**/*.py` |
| PHP | [13-php.md](good-code-bad-code-handbook/13-php.md) | `.claude/rules/stack/13-php.md` | `**/*.php` |
| Laravel | [14-laravel.md](good-code-bad-code-handbook/14-laravel.md) | `.claude/rules/stack/14-laravel.md` | `**/*.blade.php`, `**/app/Http/**/*.php`, `**/routes/*.php`, `**/database/migrations/*.php` |
| Java | [15-java.md](good-code-bad-code-handbook/15-java.md) | `.claude/rules/stack/15-java.md` | `**/*.java` |
| Kotlin | [16-kotlin.md](good-code-bad-code-handbook/16-kotlin.md) | `.claude/rules/stack/16-kotlin.md` | `**/*.kt`, `**/*.kts` |
| C | [17-c.md](good-code-bad-code-handbook/17-c.md) | `.claude/rules/stack/17-c.md` | `**/*.c`, `**/*.h` |
| C++ | [18-cpp.md](good-code-bad-code-handbook/18-cpp.md) | `.claude/rules/stack/18-cpp.md` | `**/*.cpp`, `**/*.cc`, `**/*.cxx`, `**/*.hpp`, `**/*.hh` |
| C# | [19-csharp.md](good-code-bad-code-handbook/19-csharp.md) | `.claude/rules/stack/19-csharp.md` | `**/*.cs`, `**/*.csproj` |
| Rust | [20-rust.md](good-code-bad-code-handbook/20-rust.md) | `.claude/rules/stack/20-rust.md` | `**/*.rs`, `**/Cargo.toml` |
| Lua | [21-lua.md](good-code-bad-code-handbook/21-lua.md) | `.claude/rules/stack/21-lua.md` | `**/*.lua` |
| FastAPI | [23-fastapi.md](good-code-bad-code-handbook/23-fastapi.md) | `.claude/rules/stack/23-fastapi.md` | `**/main.py`, `**/routers/**/*.py`, `**/api/**/*.py`, `**/schemas.py`, `**/dependencies.py` |
| Django | [24-django.md](good-code-bad-code-handbook/24-django.md) | `.claude/rules/stack/24-django.md` | `**/{models,views,urls,settings,forms,admin}.py`, `**/migrations/*.py` |
| Go | [25-go.md](good-code-bad-code-handbook/25-go.md) | `.claude/rules/stack/25-go.md` | `**/*.go`, `**/go.mod` |

## Data + Ops

| Track | Handbook | Rule | Globs |
|---|---|---|---|
| SQL | [11-sql.md](good-code-bad-code-handbook/11-sql.md) | `.claude/rules/stack/11-sql.md` | `**/*.sql`, `docs/sql/**` |
| Docker | [26-docker.md](good-code-bad-code-handbook/26-docker.md) | `.claude/rules/stack/26-docker.md` | `**/Dockerfile*`, `**/*.dockerfile`, `**/{compose,docker-compose}*.{yml,yaml}`, `**/.dockerignore` |

---

## ชุดแนะนำ (ไม่บังคับ — เลือกชุดที่เล็กที่สุดที่ทำเป้าหมายได้)

| เป้าหมาย | ชุด | tracks |
|---|---|---|
| เว็บแสดงข้อมูลคงที่ (เมนู, โปรไฟล์, หน้าแนะนำร้าน) | HTML + CSS | 01, 02, 22 |
| เว็บที่มีปุ่ม/ฟอร์มโต้ตอบเล็กน้อย ไม่มีระบบหลังบ้าน | HTML + CSS + JavaScript | 01, 02, 03, 22 |
| สคริปต์ประมวลผลข้อมูล / งานอัตโนมัติ | Python | 12, 22 (+11 ถ้ามีฐานข้อมูล) |
| API หลังบ้าน | Python + FastAPI + SQL | 11, 12, 22, 23 |
| เว็บแอปเต็มรูปแบบ (หน้าบ้าน + หลังบ้าน + ฐานข้อมูล) | Python + React + TypeScript + Tailwind CSS + Vite | 01, 02, 03, 04, 05, 11, 12, 22, 27 |

---

## Stack ของโปรเจกต์นี้

- (ยังไม่ได้เลือก — รัน /project-starter)
