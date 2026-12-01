---
name: review-against-standards
description: รีวิวการเปลี่ยนแปลงล่าสุดตามกฎของ template (CORE-RULES, De Morgan, Naming, Refactor และ checklist ของ stack) แล้วรายงานเป็นภาษาไทย ใช้ก่อนผู้ใช้ commit หรือเมื่อขอให้รีวิวโค้ด
---

# Review Against Standards

รีวิวงานตามมาตรฐานของโปรเจกต์ **รายงานอย่างเดียว ห้ามแก้โค้ดจนกว่าผู้ใช้สั่ง**

## ขั้นที่ 1: หาสิ่งที่ต้องรีวิว

- รัน `git status` และ `git diff` (และ `git diff --staged`) เพื่อดูไฟล์ที่เปลี่ยน
- ถ้าไม่ใช่ git repo หรือไม่มีการเปลี่ยนแปลง ให้ถามผู้ใช้ว่าจะรีวิวไฟล์หรือโฟลเดอร์ไหน
- ถ้าผู้ใช้ระบุขอบเขตมาเอง (เช่น "รีวิว src/api") ให้ใช้ขอบเขตนั้น

## ขั้นที่ 2: ตรวจแต่ละไฟล์ตามลำดับชั้น

1. [MainDocs/CORE-RULES.md](../../../MainDocs/CORE-RULES.md): โดยเฉพาะข้อ 3 (แก้นอกขอบเขต) และข้อ 5 (SQL ต้องอยู่ใน `docs/sql/` ไม่ได้รันตรง)
2. [MainDocs/DeMorgansLaws.md](../../../MainDocs/DeMorgansLaws.md): หา `!(...)` / `not (...)` และ if ที่ซ้อนลึก
3. [MainDocs/NamingAndStructureGuide.md](../../../MainDocs/NamingAndStructureGuide.md): ชื่อไฟล์, ชื่อฟังก์ชัน/ตัวแปร, Boolean prefix, ความลึกของโฟลเดอร์
4. [MainDocs/REFACTORCODE.md](../../../MainDocs/REFACTORCODE.md): รายการตรวจสอบก่อนยอมรับโค้ด
5. Review Checklist ของ track ที่ตรงกับไฟล์: อ่านจาก `.claude/rules/stack/NN-*.md` (สั้น มี 10 ข้อ) ดูว่าไฟล์ไหนตรง track ไหนจาก Globs ใน [MainDocs/TECHSTACK.md](../../../MainDocs/TECHSTACK.md) และเปิด handbook เฉพาะข้อที่ต้องการตัวอย่าง
6. ความลับที่อาจหลุด (`.env`, key, token) และ `.gitignore`

## ขั้นที่ 3: รายงาน (ภาษาไทย)

| ไฟล์:บรรทัด | กฎที่ละเมิด | ความรุนแรง | วิธีแก้ที่เสนอ |
|---|---|---|---|

- ความรุนแรง: **สูง** (บั๊ก / ความปลอดภัย / ละเมิด CORE-RULES), **กลาง** (ละเมิดกฎเขียนโค้ด), **ต่ำ** (ความอ่านง่าย / สไตล์)
- เรียงจากรุนแรงมากไปน้อย ถ้าไม่พบปัญหา ให้บอกตรงๆ ว่าตรวจอะไรไปบ้าง
- ปิดท้ายด้วยคำถาม: "ต้องการให้แก้ข้อไหนบ้าง?"
