# 💰 คู่มือประหยัด Token / Context (Claude Code)

ทุกอย่างที่เข้า context (ไฟล์ที่อ่าน, output ของคำสั่ง, บทสนทนา) อยู่ตลอด session จนกว่าจะ `/clear` หรือ `/compact` ยิ่ง context เต็ม ยิ่งช้า แพง และ agent ยิ่งลืมกฎ
อ้างอิง: [Manage costs](https://code.claude.com/docs/en/costs.md) · [Context window](https://code.claude.com/docs/en/context-window.md) · [Permissions](https://code.claude.com/docs/en/permissions.md)

---

## 1. สิ่งที่ template ตั้งไว้ให้แล้ว (อัตโนมัติ)

| กลไก | อยู่ที่ไหน | ผล |
|---|---|---|
| `Read(...)` deny | `.claude/settings.json` | agent อ่าน `node_modules`, `dist`, `build`, `.venv`, `coverage`, ไฟล์ `.min.*`/`.map`, lock files และ `.env`/key ไม่ได้ (บล็อกการแก้ไฟล์เหล่านั้นด้วย) |
| `CLAUDE_CODE_GLOB_NO_IGNORE=false` | `.claude/settings.json` → `env` | ให้ Glob ข้ามไฟล์ใน `.gitignore` (ปกติ Glob ไม่สนใจ `.gitignore`, ส่วน Grep สนใจอยู่แล้ว) |
| `CLAUDE.md` สั้น | root | เอกสารแนะนำไม่เกิน 200 บรรทัด — template ใช้ราว 70 |
| rules แบบ `paths:` | `.claude/rules/` | กฎแต่ละภาษาโหลดเฉพาะตอนแตะไฟล์ภาษานั้น |
| `disable-model-invocation: true` | `/project-starter`, `/review-against-standards` | คำอธิบาย skill ไม่ถูกโหลดทุก session (ยังพิมพ์เรียกเองได้ตามปกติ) |
| Compact instructions | `CLAUDE.md` หัวข้อ 5 | บอกว่าตอนสรุปบทสนทนาต้องเก็บอะไร ตัดอะไรทิ้ง |
| CORE-RULES ข้อ 8 | `MainDocs/CORE-RULES.md` | agent ต้อง Grep ก่อนอ่าน, อ่านไฟล์ใหญ่เป็นช่วง, ตัด output ยาว, ใช้ subagent กับงานสำรวจกว้าง |

> ❌ **`.claudeignore` ไม่มีผล** — Claude Code ไม่รองรับไฟล์นี้ ให้ใช้ `Read(...)` deny ใน `.claude/settings.json` แทน

---

## 2. Read deny ตาม stack (ให้ `/project-starter` เสนอเพิ่ม)

| ใช้เมื่อ (track / ฐานข้อมูล / เครื่องมือ) | กฎที่เพิ่ม |
|---|---|
| Rust (20) | `Read(./**/target/**/*)` |
| Java (15) / Kotlin (16) | `Read(./**/target/**/*)`, `Read(./**/.gradle/**/*)`, `Read(./**/out/**/*)` |
| C# (19) | `Read(./**/bin/**/*)`, `Read(./**/obj/**/*)` |
| PHP (13) / Laravel (14) | `Read(./**/vendor/**/*)`, `Read(./**/composer.lock)`, `Read(./**/storage/framework/**/*)` |
| Go (25) | `Read(./**/go.sum)` |
| Next.js (07) หรือคำสั่งรันมี `vite` (React 05 / Vue 06 ที่ใช้ Vite) | `Read(./**/.turbo/**/*)`, `Read(./**/.vite/**/*)`, `Read(./**/out/**/*)` |
| Python (12), FastAPI (23), Django (24) | `Read(./**/.pytest_cache/**/*)`, `Read(./**/.mypy_cache/**/*)`, `Read(./**/.ruff_cache/**/*)` |
| Django (24) | `Read(./**/staticfiles/**/*)` |
| SQLite (ฐานข้อมูล) | `Read(./**/*.db)`, `Read(./**/*.sqlite)`, `Read(./**/*.sqlite3)` (ไฟล์ binary อ่านไปก็ไม่ได้ประโยชน์ ให้ดูข้อมูลผ่าน SQL ที่ผู้ใช้รัน) |
| ผู้ใช้บอกว่ามีข้อมูลดิบ/log ขนาดใหญ่ | `Read(./data/raw/**/*)` หรือ path ของไฟล์ CSV/log ขนาดใหญ่ในโปรเจกต์ |

**รูปแบบ path:** `./**/ชื่อ/**/*` = โฟลเดอร์นั้นทุกระดับใต้โปรเจกต์ (ลงท้าย `/**/*` เพื่อให้ยัง `ls` ดูชื่อโฟลเดอร์ได้) · deny ชนะ allow เสมอ จึงยกเว้นบางไฟล์ไม่ได้

**ข้อจำกัด:** การบล็อกกับ Grep/Glob เป็นแบบ "พยายามเต็มที่" และคำสั่ง Bash ที่กว้าง เช่น `grep -r .` ยังอาจดึงเนื้อหาออกมาได้ จึงมีกฎข้อ 8 ช่วยอีกชั้น

---

## 3. นิสัยของผู้ใช้ที่ช่วยประหยัดมากที่สุด

| ทำอะไร | เมื่อไร |
|---|---|
| `/clear` | เปลี่ยนไปทำงานใหม่ที่ไม่เกี่ยวกับงานเดิม (ใช้ `/rename` ก่อนถ้าอยากกลับมา `/resume`) |
| `/compact <สิ่งที่ต้องเก็บ>` | งานยาวแต่ยังไม่จบ เช่น `/compact เก็บเรื่องแก้บั๊ก login` |
| `/context` | อยากรู้ว่า token ไปอยู่ที่ไหน (ไฟล์ไหน, MCP ไหน) |
| `/usage` | ดูการใช้งานและคำแนะนำ |
| `/mcp` | ปิด MCP server ที่ไม่ได้ใช้ในโปรเจกต์นี้ |
| `/model` | Sonnet สำหรับงานเขียนโค้ดทั่วไป, Opus สำหรับงานออกแบบ/วิเคราะห์ซับซ้อน, Haiku สำหรับ subagent งานง่าย |
| `/effort` | ลดระดับการคิดสำหรับงานง่าย |
| Plan mode (Shift+Tab) | ก่อนงานใหญ่ — ตกลงแผนก่อน ลดการแก้ไปแก้มา |
| Esc / `/rewind` | หยุดทันทีที่เห็นว่าไปผิดทาง แทนที่จะปล่อยให้ทำต่อแล้วค่อยแก้ |
| สั่งงานให้เจาะจง | ระบุไฟล์/ฟังก์ชันที่เกี่ยวข้อง agent จะไม่ต้องสำรวจทั้งโปรเจกต์ |

---

## 4. ตัวเลขที่ควรรู้

- อ่านไฟล์ได้สูงสุด ~25,000 token ต่อครั้ง · ไฟล์เกิน 256 KB ต้องอ่านเป็นช่วง (offset/limit) หรือใช้ Grep
- output ของ Bash เก็บในบทสนทนาได้ ~30,000 ตัวอักษร ส่วนที่เกินถูกเก็บลงไฟล์และส่งมาแค่ตัวอย่าง
- กฎแบบ `paths:` ไม่ถูกใส่กลับหลัง compact (โหลดใหม่เมื่อแตะไฟล์อีกครั้ง) ส่วน `CLAUDE.md` และกฎไม่มี `paths:` ถูกเก็บไว้เสมอ
- skill ที่ถูกเรียกแล้ว จะถูกใส่กลับหลัง compact สูงสุด 5,000 token ต่อ skill
