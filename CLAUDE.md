# [ชื่อโปรเจกต์] — คู่มือประจำโปรเจกต์ (CLAUDE.md)

@MainDocs/CORE-RULES.md
@GLOSSARY.md
@LESSONS-LEARNED.md

> ⚠️ ถ้าโฟลเดอร์ `.claude/` ไม่อยู่ข้างไฟล์นี้ แปลว่าคัดลอก template ไม่ครบ (โฟลเดอร์ที่ขึ้นต้นด้วยจุดอาจถูกซ่อนหรือตกหล่นตอนคัดลอก) ให้แจ้งผู้ใช้ทันที เพราะ rules, skills และการบล็อกคำสั่งอันตรายจะไม่ทำงาน
>
> ถ้ายังเห็น `[ชื่อโปรเจกต์]` ด้านบน แปลว่ายังไม่ได้ตั้งค่า ให้แนะนำผู้ใช้พิมพ์ `/project-starter` — **ยกเว้น** โฟลเดอร์นี้คือตัว template `agents-skills` เอง (มี `MainDocs/global-skills/`) ซึ่งตั้งใจคง placeholder ไว้ ให้ทำงานแก้ template ตามที่ผู้ใช้สั่งได้เลย

---

## 1. ภาพรวมโปรเจกต์ (Project Overview)
- **เป้าหมาย:** [อธิบายสั้นๆ ว่าโปรเจกต์นี้ทำอะไร แก้ปัญหาให้ใคร]
- **Tech Stack:** [ดูรายการที่เลือกใน MainDocs/TECHSTACK.md หัวข้อ "Stack ของโปรเจกต์นี้"]
- **ฐานข้อมูล:** [เช่น ไม่มี / SQLite / PostgreSQL]
- **วิธีรันโปรเจกต์ (Local):**
  - Backend / Script: `[เช่น python main.py]`
  - Frontend: `[เช่น npm run dev]`
  - Tests: `[เช่น python -m unittest discover tests]`

---

## 2. กฎเฉพาะของโปรเจกต์ (Project-Specific Rules)
*(กฎพื้นฐาน — ภาษาไทย, Git/DB Safety, De Morgan, Early Return, Naming, Refactor — โหลดจาก `MainDocs/CORE-RULES.md` และ `.claude/rules/` อยู่แล้ว ส่วนนี้ใส่เฉพาะกฎที่เพิ่มสำหรับโปรเจกต์นี้)*
- [เช่น ห้ามแก้ไขไฟล์ในโฟลเดอร์ `data/raw/` โดยตรง]
- [เช่น ข้อมูลเข้า/ออกต้องใช้ encoding `utf-8` เสมอ]

---

## 3. เอกสารอ้างอิง & มาตรฐานโค้ด (References)
- **กฎเหล็ก:** [MainDocs/CORE-RULES.md](MainDocs/CORE-RULES.md)
- **กฎเขียนโค้ด:** [DeMorgansLaws.md](MainDocs/DeMorgansLaws.md), [NamingAndStructureGuide.md](MainDocs/NamingAndStructureGuide.md), [REFACTORCODE.md](MainDocs/REFACTORCODE.md)
- **Tech Stack ที่อนุญาต:** [MainDocs/TECHSTACK.md](MainDocs/TECHSTACK.md)
- **คู่มือ Good Code / Bad Code:** [MainDocs/good-code-bad-code-handbook/](MainDocs/good-code-bad-code-handbook/README.md) (เช็กลิสต์รวม: [CHECKLIST.md](MainDocs/good-code-bad-code-handbook/CHECKLIST.md))
- **คู่มือใช้งาน template:** [MainDocs/README.md](MainDocs/README.md)
- **Skills:** `/project-starter`, `/review-against-standards`, `/record-lesson`

---

## 4. โครงสร้างโฟลเดอร์สำคัญ (Project Structure)
```text
[project-root]/
├── CLAUDE.md                 # ไฟล์นี้ (ภาพรวม กฎ สถานะล่าสุด)
├── GLOSSARY.md               # คำศัพท์เฉพาะของโปรเจกต์
├── LESSONS-LEARNED.md        # บทเรียนที่ใช้ซ้ำได้
├── .claude/                  # rules / skills / settings ของ Claude Code
├── MainDocs/                 # กฎและคู่มือมาตรฐาน
├── docs/sql/                 # SQL ให้ผู้ใช้ตรวจและรันเอง
├── src/                      # โค้ดหลัก (โครงสร้างแบบ Flat อ่านง่าย)
├── tests/                    # ชุดทดสอบอัตโนมัติ
└── .gitignore
```

---

## 5. สถานะล่าสุด (Current Status)
- **อัปเดตล่าสุด:** [YYYY-MM-DD]
- **เสร็จแล้ว:**
  - [ ] ตั้งค่าโปรเจกต์ด้วย `/project-starter`
- **กำลังทำ / งานถัดไป:**
  - [ ] [ระบุงานถัดไป]
- **หมายเหตุ / สิ่งที่รอผู้ใช้ตรวจสอบ:**
  - [เช่น ยังไม่มี / รอรัน SQL ใน `docs/sql/...`]
