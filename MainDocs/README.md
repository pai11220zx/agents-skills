# คู่มือใช้งาน agents-skills (Template กฎสำหรับ Claude Code)

`agents-skills` คือ template สำหรับเริ่มโปรเจกต์ใหม่ คัดลอกทุกอย่างไปวางที่ root ของโปรเจกต์ แล้ว Claude Code จะอ่านกฎและทำตามได้ทันที
ไม่ต้องรันสคริปต์หรือติดตั้งอะไร กฎทั้งหมดเป็น markdown มีไฟล์ตั้งค่าแค่ `.claude/settings.json` และ `.gitignore`

---

## 1. วิธีใช้

### แบบ A: เริ่มจากโฟลเดอร์ว่าง (แนะนำ)

1. สร้างโฟลเดอร์โปรเจกต์ใหม่ แล้วเปิดใน Claude Code
2. พิมพ์ `/new-project` → skill จะคัดลอก template จาก `C:\agents-skills` เข้ามา แล้วถามคำถามตั้งค่าโปรเจกต์ต่อทันที
3. ปิดแล้วเปิด session ใหม่หนึ่งครั้ง เพื่อให้กฎและการบล็อกคำสั่งโหลดครบ

> `/new-project` เป็น skill ระดับเครื่อง ต้นฉบับอยู่ที่ `MainDocs/global-skills/new-project/SKILL.md` และติดตั้งด้วย junction ที่ `%USERPROFILE%\.claude\skills\new-project` (แก้ต้นฉบับที่เดียวแล้วมีผลทันที) ส่วนโฟลเดอร์ `global-skills/` จะไม่ถูกคัดลอกเข้าโปรเจกต์
>
> **ติดตั้งบนเครื่องใหม่** (PowerShell, ไม่ต้องใช้สิทธิ์ admin) ถ้าย้าย template ไปที่อื่น ให้แก้ path `C:\agents-skills` ใน SKILL.md ด้วย:
> ```powershell
> New-Item -ItemType Junction -Path "$env:USERPROFILE\.claude\skills\new-project" -Target "C:\agents-skills\MainDocs\global-skills\new-project"
> ```

### แบบ B: คัดลอกเอง

1. เปิดโฟลเดอร์ `agents-skills` → เลือกทั้งหมด **รวมไฟล์ซ่อน** → คัดลอก แต่ **ห้ามคัดลอก** `.git/` (ประวัติ git ของ template), `MainDocs/global-skills/` (ต้นฉบับ `/new-project`) และ `.claude/settings.local.json` — ถ้าเผลอคัดลอกไป ให้ลบออกจากโปรเจกต์ใหม่ (แบบ A ทำให้อัตโนมัติ) · ถ้าโปรเจกต์มี `CLAUDE.md` หรือ `.gitignore` อยู่แล้ว **อย่าวางทับ** ให้ใช้แบบ A แทน (จะรวมเข้าไฟล์เดิมให้)
   > ⚠️ ตรวจให้แน่ใจว่า `.claude/` และ `.gitignore` ถูกคัดลอกไปด้วย ถ้ามองไม่เห็นในโฟลเดอร์ (บางเครื่องมือ เช่น การแตก zip หรือ git บางตัว ตั้งไฟล์ที่ขึ้นต้นด้วยจุดเป็นไฟล์ซ่อน) ให้เปิด Explorer → View → ติ๊ก **Hidden items** ถ้าไม่มี `.claude/` rules, skills และการบล็อกคำสั่งอันตรายจะไม่ทำงาน
2. วางที่ root ของโฟลเดอร์โปรเจกต์ใหม่ (ให้ `CLAUDE.md` อยู่ชั้นบนสุด)
3. เปิดโปรเจกต์ใน Claude Code แล้วพิมพ์ `/project-starter` → ตอบคำถาม (ชื่อ, เป้าหมาย, stack, ฐานข้อมูล) → ยืนยันการตัด track ที่ไม่ใช้

---

## 2. ไฟล์ทั้งหมดและโหลดเมื่อไร

| ไฟล์ / โฟลเดอร์ | หน้าที่ | โหลดเมื่อไร |
|---|---|---|
| `CLAUDE.md` | คู่มือประจำโปรเจกต์ + import กฎเหล็ก, GLOSSARY, LESSONS | ทุก session |
| `MainDocs/CORE-RULES.md` | กฎเหล็ก 8 ข้อ | ทุก session (ผ่าน import) |
| `MainDocs/TOKEN-SAVING.md` | คู่มือประหยัด token + ตาราง Read deny ตาม stack | ใช้ตอน `/project-starter` และให้ผู้ใช้อ่าน |
| `GLOSSARY.md` / `LESSONS-LEARNED.md` | คำศัพท์โปรเจกต์ / บทเรียนที่ใช้ซ้ำได้ | ทุก session (ผ่าน import) |
| `.claude/rules/code-quality.md` | สรุปข้อบังคับ De Morgan / Naming / Refactor (~20 บรรทัด) + ลิงก์ไปต้นฉบับ | เมื่อแตะไฟล์โค้ด |
| `.claude/rules/stack/NN-*.md` | Review Checklist 10 ข้อของแต่ละภาษา (คัดจาก handbook) + ลิงก์ไปบทเรียนเต็ม | เมื่อแตะไฟล์ภาษานั้น (`22-git` โหลดทุก session) |
| `MainDocs/DeMorgansLaws.md`, `NamingAndStructureGuide.md`, `REFACTORCODE.md` | กฎเขียนโค้ด (ต้นฉบับ) | agent เปิดอ่านตามที่ rule ชี้ |
| `MainDocs/TECHSTACK.md` | stack ที่อนุญาต + stack ของโปรเจกต์นี้ | ใช้ตอน `/project-starter` และรีวิว |
| `MainDocs/good-code-bad-code-handbook/` | คู่มือ Good/Bad Code 27 tracks + `CHECKLIST.md` | agent เปิดอ่านเมื่อต้องการรายละเอียด |
| `.claude/settings.json` | บล็อกคำสั่งอันตราย + บล็อกการอ่านโฟลเดอร์ใหญ่/ความลับ + ให้ Glob ข้ามไฟล์ใน `.gitignore` | Claude Code บังคับใช้ตลอด |
| `.claude/skills/` | `/project-starter`, `/review-against-standards`, `/record-lesson`, `/sync-template` | เมื่อเรียกใช้ |
| `docs/sql/` | ที่วาง SQL ให้ผู้ใช้ตรวจและรันเอง | — |
| `MainDocs/global-skills/new-project/` | ต้นฉบับ skill `/new-project` (มีเฉพาะใน template ไม่คัดลอกเข้าโปรเจกต์) | เมื่อพิมพ์ `/new-project` ในโฟลเดอร์ใดก็ได้ |
| `.gitignore` | กันไฟล์ลับและไฟล์ build ขึ้น Git | — |

---

## 3. วิธีแก้กฎ

- **แก้กฎ:** แก้ที่ไฟล์ใน `MainDocs/` เป็นต้นฉบับ แล้ว **อัปเดตสรุปใน `.claude/rules/code-quality.md` ให้ตรงกัน** และเปลี่ยนวันที่ "sync ล่าสุด" ในหัวไฟล์นั้น (ไฟล์นี้ถูกโหลดจริงตอนเขียนโค้ด ส่วน MainDocs ถูกเปิดเมื่อต้องการตัวอย่าง) — ขอให้ agent ทำให้ได้ เช่น "แก้ DeMorgansLaws.md แล้ว sync code-quality.md ด้วย"
  - **ตรวจว่า sync หรือยัง:** ถ้าวันที่แก้ล่าสุดของไฟล์ใน MainDocs ใหม่กว่าวันที่ "sync ล่าสุด" แปลว่ายังไม่ได้ sync
- **Checklist ใน `.claude/rules/stack/`** คัดมาจากหัวข้อ "Review Checklist" ของ handbook ถ้าแก้ handbook ต้องคัดลอก checklist ใหม่ไปทับด้วย
- **แก้ที่ template ต้นฉบับ** (โฟลเดอร์ `agents-skills`) ถ้าอยากให้โปรเจกต์ใหม่ได้กฎใหม่ ส่วนโปรเจกต์ที่สร้างไปแล้ว ให้เปิดโปรเจกต์นั้นแล้วพิมพ์ `/sync-template` เพื่อดึงกฎใหม่ (ไม่แตะ CLAUDE.md, GLOSSARY, LESSONS, TECHSTACK ที่กรอกไว้)
- **เพิ่ม track ใหม่:** เพิ่มไฟล์ handbook (ต้องมีหัวข้อ `## Review Checklist`) + ไฟล์ rule ใน `.claude/rules/stack/` (คัดลอกไฟล์ที่มีอยู่แล้วไปแก้ `paths:`, ชื่อ และ checklist) + แถวใน `TECHSTACK.md` (`/new-project` เทียบจำนวนไฟล์กับ template เอง ไม่ต้องแก้)
- ตรงไหนที่มีกล่อง **📌 โปรเจกต์ใหม่** ให้อัปเดตตัวอย่างให้ตรงกับโปรเจกต์จริง

---

## 4. คำสั่งที่ถูกบล็อก (`.claude/settings.json`)

| กลุ่ม | คำสั่ง (ทั้งใน Bash และ PowerShell) |
|---|---|
| Git ที่เปลี่ยนสถานะหรือทิ้งงาน | `git add`, `git commit`, `git push`, `git reset`, `git restore`, `git clean`, `git stash`, `git branch`, `git checkout`, `git switch`, `git merge`, `git rebase`, `git cherry-pick`, `git revert`, `git tag`, `git rm`, `git mv`, และ `git -C ...` ทุกรูปแบบ |
| Database CLI | `psql`, `mysql`, `sqlite3`, `sqlcmd`, `mongosh`, `redis-cli` |
| อ่าน/แก้ไฟล์ (`Read` deny — ประหยัด token และกันความลับ) | `node_modules`, `.venv`/`venv`, `__pycache__`, `dist`, `build`, `.next`, `coverage`, `*.min.js`/`*.min.css`/`*.map`, lock files (`package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`, `poetry.lock`, `uv.lock`), `.env` ทุกแบบยกเว้น `.env.example`, `*.pem`, `*.key` — เพิ่มตาม stack ได้ผ่าน `/project-starter` (ดู [TOKEN-SAVING.md](TOKEN-SAVING.md)) |

- **ไม่บล็อก:** `git status`, `git diff`, `git log`, `git show` (ใช้แบบ `cd` เข้าโฟลเดอร์ ไม่ใช้ `-C`)
- **บล็อกแม้จะแค่อ่าน:** `git branch` (ดูรายชื่อ), `git stash list`, `git tag -l` เพราะ deny จับจากคำนำหน้าคำสั่ง — agent ดูชื่อ branch จาก `git status` แทน
- คำสั่งประกอบ เช่น `cd src && git commit` ถูกบล็อกด้วย
- **ข้อจำกัด:** deny จับจากข้อความคำสั่ง ไม่ใช่ทุกทางที่เรียกโปรแกรมได้ (เช่น เรียกผ่านสคริปต์อื่น) จึงเป็นรั้วกันพลาด ไม่ใช่ระบบความปลอดภัย ส่วนที่เหลือมี CORE-RULES ข้อ 4–5 ช่วยกันอีกชั้น
- `Read` deny บล็อกการแก้ไฟล์เหล่านั้นด้วย (เช่น agent สร้าง `.env` ให้ไม่ได้ ต้องสร้างเอง) และ `.claudeignore` **ไม่มีผล** ใน Claude Code
- การบล็อกนี้มีผลกับตัวโฟลเดอร์ `agents-skills` ด้วย ถ้าเปิดในโฟลเดอร์นี้ คุณเป็นคน commit เองเสมอ

---

## 5. Skills

| คำสั่ง | ใช้เมื่อ |
|---|---|
| `/new-project` | ในโฟลเดอร์ว่าง เพื่อคัดลอก template และตั้งค่าโปรเจกต์ในขั้นตอนเดียว (skill ระดับเครื่อง) |
| `/project-starter` | หลังคัดลอก template เข้าโปรเจกต์ใหม่ หรือเมื่อต้องการอัปเดตภาพรวม / stack (เรียกเองเท่านั้น) |
| `/review-against-standards` | ก่อน commit หรือเมื่ออยากให้ตรวจโค้ดตามมาตรฐาน (รายงานอย่างเดียว ไม่แก้เอง, เรียกเองเท่านั้น) |
| `/record-lesson` | หลังแก้ทางหรือสอน agent เพื่อบันทึกบทเรียนที่ใช้ซ้ำได้ |
| `/sync-template` | ในโปรเจกต์ที่สร้างไปแล้ว เพื่อดึงกฎ / rules / skills ใหม่จาก template (แสดงรายการและถามก่อนเปลี่ยน, เรียกเองเท่านั้น) |

> **ใช้ร่วมกับ plugin อื่น (เช่น superpowers):** ถ้า plugin สั่งให้ commit หรือสร้าง branch/worktree agent จะข้ามขั้นนั้นแล้วแจ้งว่า "ถึงจุดที่ควร commit" ตาม CORE-RULES ข้อ 4 — คุณ commit เอง

---

## 6. ทำไมโครงสร้างเป็นแบบนี้

- **Template แบบคัดลอก:** แต่ละโปรเจกต์มีกฎติดตัว ใช้ได้ทุกเครื่องโดยไม่ต้องติดตั้ง
- **`CLAUDE.md` สั้น + rules แยกตามชนิดไฟล์:** ถ้ารวมทุกอย่างไว้ไฟล์เดียว กฎยิ่งยาว agent ยิ่งทำตามได้น้อยลง การแบ่งชั้นทำให้โหลดเฉพาะสิ่งที่เกี่ยวกับงานตรงหน้า
- **rule มีเนื้อหาจริงแบบสั้น ไม่ใช่แค่ตัวชี้:** ถ้า rule แค่ชี้ไปไฟล์ใหญ่ agent ต้องอ่าน handbook 500–900 บรรทัดเพื่อหา checklist 10 ข้อ ซึ่งสิ้นเปลืองและมักถูกข้าม การใส่ checklist/สรุปไว้ใน rule ทำให้กฎอยู่ตรงหน้า agent ทันที แลกกับต้อง sync เมื่อแก้ต้นฉบับ
- **handbook เปิดอ่านเมื่อต้องการตัวอย่าง:** 17,000 บรรทัดใหญ่เกินกว่าจะโหลดทุกครั้ง
- **ประหยัด token หลายชั้น:** บล็อกการอ่านโฟลเดอร์ใหญ่ใน `settings.json` (บังคับจริง) + CORE-RULES ข้อ 8 (นิสัยของ agent) + Compact instructions + คู่มือ [TOKEN-SAVING.md](TOKEN-SAVING.md) (นิสัยของผู้ใช้)
- **`settings.json` ไฟล์เดียว:** กฎใน markdown เป็นแค่คำแนะนำ ส่วน deny คือสิ่งที่ Claude Code บังคับใช้จริง จึงใช้กับกฎที่ห้ามพลาด (Git / ฐานข้อมูล) โดยไม่ต้องมีสคริปต์
