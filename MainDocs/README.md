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

1. เปิดโฟลเดอร์ `agents-skills` → เลือกทั้งหมด **รวมไฟล์ซ่อน** → คัดลอก
   > ⚠️ ตรวจให้แน่ใจว่า `.claude/` และ `.gitignore` ถูกคัดลอกไปด้วย ถ้ามองไม่เห็นในโฟลเดอร์ (บางเครื่องมือ เช่น การแตก zip หรือ git บางตัว ตั้งไฟล์ที่ขึ้นต้นด้วยจุดเป็นไฟล์ซ่อน) ให้เปิด Explorer → View → ติ๊ก **Hidden items** ถ้าไม่มี `.claude/` rules, skills และการบล็อกคำสั่งอันตรายจะไม่ทำงาน
2. วางที่ root ของโฟลเดอร์โปรเจกต์ใหม่ (ให้ `CLAUDE.md` อยู่ชั้นบนสุด)
3. เปิดโปรเจกต์ใน Claude Code แล้วพิมพ์ `/project-starter` → ตอบคำถาม (ชื่อ, เป้าหมาย, stack, ฐานข้อมูล) → ยืนยันการตัด track ที่ไม่ใช้

---

## 2. ไฟล์ทั้งหมดและโหลดเมื่อไร

| ไฟล์ / โฟลเดอร์ | หน้าที่ | โหลดเมื่อไร |
|---|---|---|
| `CLAUDE.md` | คู่มือประจำโปรเจกต์ + import กฎเหล็ก, GLOSSARY, LESSONS | ทุก session |
| `MainDocs/CORE-RULES.md` | กฎเหล็ก 7 ข้อ | ทุก session (ผ่าน import) |
| `GLOSSARY.md` / `LESSONS-LEARNED.md` | คำศัพท์โปรเจกต์ / บทเรียนที่ใช้ซ้ำได้ | ทุก session (ผ่าน import) |
| `.claude/rules/code-quality.md` | ชี้ไปที่ De Morgan / Naming / Refactor | เมื่อแตะไฟล์โค้ด |
| `.claude/rules/stack/NN-*.md` | ชี้ไปที่ Review Checklist ของแต่ละภาษา | เมื่อแตะไฟล์ภาษานั้น (`22-git` โหลดทุก session) |
| `MainDocs/DeMorgansLaws.md`, `NamingAndStructureGuide.md`, `REFACTORCODE.md` | กฎเขียนโค้ด (ต้นฉบับ) | agent เปิดอ่านตามที่ rule ชี้ |
| `MainDocs/TECHSTACK.md` | stack ที่อนุญาต + stack ของโปรเจกต์นี้ | ใช้ตอน `/project-starter` และรีวิว |
| `MainDocs/good-code-bad-code-handbook/` | คู่มือ Good/Bad Code 27 tracks + `CHECKLIST.md` | agent เปิดอ่านเมื่อต้องการรายละเอียด |
| `.claude/settings.json` | บล็อกคำสั่งอันตราย | Claude Code บังคับใช้ตลอด |
| `.claude/skills/` | `/project-starter`, `/review-against-standards`, `/record-lesson` | เมื่อเรียกใช้ |
| `docs/sql/` | ที่วาง SQL ให้ผู้ใช้ตรวจและรันเอง | — |
| `MainDocs/global-skills/new-project/` | ต้นฉบับ skill `/new-project` (มีเฉพาะใน template ไม่คัดลอกเข้าโปรเจกต์) | เมื่อพิมพ์ `/new-project` ในโฟลเดอร์ใดก็ได้ |
| `.gitignore` | กันไฟล์ลับและไฟล์ build ขึ้น Git | — |

---

## 3. วิธีแก้กฎ

- **แก้กฎ:** แก้ที่ไฟล์ใน `MainDocs/` เท่านั้น ไฟล์ใน `.claude/rules/` เป็นตัวชี้ จึงไม่ต้องแก้ตาม (ยกเว้นเปลี่ยนชื่อไฟล์หรือชื่อหัวข้อ)
- **แก้ที่ template ต้นฉบับ** (โฟลเดอร์ `agents-skills`) ถ้าอยากให้โปรเจกต์ใหม่ได้กฎใหม่ โปรเจกต์ที่คัดลอกไปแล้วจะไม่เปลี่ยนตาม ต้องคัดลอกไฟล์ที่แก้ไปทับเอง
- **เพิ่ม track ใหม่:** เพิ่มไฟล์ handbook + ไฟล์ rule ใน `.claude/rules/stack/` (คัดลอกไฟล์ที่มีอยู่แล้วไปแก้ `paths:` และชื่อ) + แถวใน `TECHSTACK.md`
- ตรงไหนที่มีกล่อง **📌 โปรเจกต์ใหม่** ให้อัปเดตตัวอย่างให้ตรงกับโปรเจกต์จริง

---

## 4. คำสั่งที่ถูกบล็อก (`.claude/settings.json`)

| กลุ่ม | คำสั่ง (ทั้งใน Bash และ PowerShell) |
|---|---|
| Git ที่เปลี่ยนสถานะ | `git commit`, `git push`, `git reset`, `git branch`, `git checkout`, `git merge`, `git rebase` |
| Database CLI | `psql`, `mysql`, `sqlite3`, `mongosh` |

- **ไม่บล็อก:** `git status`, `git diff`, `git log`, `git show`
- คำสั่งประกอบ เช่น `cd src && git commit` ถูกบล็อกด้วย
- **ข้อจำกัด:** รูปแบบที่ไม่ได้ขึ้นต้นด้วยชื่อคำสั่งตรงๆ เช่น `git -C path commit` อาจหลุดได้ ส่วนนี้มี CORE-RULES ข้อ 4–5 ช่วยกันอีกชั้น
- การบล็อกนี้มีผลกับตัวโฟลเดอร์ `agents-skills` ด้วย ถ้าเปิดในโฟลเดอร์นี้ คุณเป็นคน commit เองเสมอ

---

## 5. Skills

| คำสั่ง | ใช้เมื่อ |
|---|---|
| `/new-project` | ในโฟลเดอร์ว่าง เพื่อคัดลอก template และตั้งค่าโปรเจกต์ในขั้นตอนเดียว (skill ระดับเครื่อง) |
| `/project-starter` | หลังคัดลอก template เข้าโปรเจกต์ใหม่ หรือเมื่อต้องการอัปเดตภาพรวม / stack |
| `/review-against-standards` | ก่อน commit หรือเมื่ออยากให้ตรวจโค้ดตามมาตรฐาน (รายงานอย่างเดียว ไม่แก้เอง) |
| `/record-lesson` | หลังแก้ทางหรือสอน agent เพื่อบันทึกบทเรียนที่ใช้ซ้ำได้ |

---

## 6. ทำไมโครงสร้างเป็นแบบนี้

- **Template แบบคัดลอก:** แต่ละโปรเจกต์มีกฎติดตัว ใช้ได้ทุกเครื่องโดยไม่ต้องติดตั้ง
- **`CLAUDE.md` สั้น + rules แยกตามชนิดไฟล์:** ถ้ารวมทุกอย่างไว้ไฟล์เดียว กฎยิ่งยาว agent ยิ่งทำตามได้น้อยลง การแบ่งชั้นทำให้โหลดเฉพาะสิ่งที่เกี่ยวกับงานตรงหน้า
- **rule ชี้ไป MainDocs ไม่คัดลอกเนื้อหา:** เนื้อหามีที่เดียว แก้ครั้งเดียวไม่มีไฟล์ซ้ำที่ต้องตามแก้
- **handbook เปิดอ่านเมื่อต้องการ:** 17,000 บรรทัดใหญ่เกินกว่าจะโหลดทุกครั้ง
- **`settings.json` ไฟล์เดียว:** กฎใน markdown เป็นแค่คำแนะนำ ส่วน deny คือสิ่งที่ Claude Code บังคับใช้จริง จึงใช้กับกฎที่ห้ามพลาด (Git / ฐานข้อมูล) โดยไม่ต้องมีสคริปต์
