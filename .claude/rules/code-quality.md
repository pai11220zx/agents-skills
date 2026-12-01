---
paths:
  - "**/*.{py,js,mjs,cjs,jsx,ts,tsx,mts,vue,php,java,kt,kts,c,h,cpp,cc,cxx,hpp,hh,cs,rs,lua,go,html,htm,css,scss,sql}"
---
# คุณภาพโค้ดทั่วไป (ทุกภาษา)

> สรุปข้อบังคับจาก MainDocs (ต้นฉบับ) — ถ้าแก้ไฟล์ต้นฉบับ ต้องอัปเดตสรุปนี้ให้ตรงกัน · **sync ล่าสุด: 2026-12-01**
> ต้องการตัวอย่างเต็ม: [DeMorgansLaws.md](../../MainDocs/DeMorgansLaws.md) · [NamingAndStructureGuide.md](../../MainDocs/NamingAndStructureGuide.md) · [REFACTORCODE.md](../../MainDocs/REFACTORCODE.md)

## เงื่อนไขและ Flow ([DeMorgansLaws.md](../../MainDocs/DeMorgansLaws.md))
- ห้าม `!(A && B)` / `!(A || B)` / `not (a and b)` / `not (a or b)` → กระจาย NOT เข้าไป: `!A || !B`, `!A && !B`
- เวลากระจาย NOT ต้องกลับเครื่องหมาย: `===`↔`!==`, `>`↔`<=`, `<`↔`>=`, `is`↔`is not`, `in`↔`not in`
- ห้าม if ซ้อนลึก → ใช้ Early Return / Guard Clause ดักกรณีผิดก่อน แล้วปล่อย Happy Path ไว้ล่างสุดแบบแบนราบ

## การตั้งชื่อและโครงสร้าง ([NamingAndStructureGuide.md](../../MainDocs/NamingAndStructureGuide.md))
- Python: ไฟล์/ฟังก์ชัน/ตัวแปร `snake_case`, คลาส/Exception `PascalCase` · React component `PascalCase.tsx`, helper `camelCase.ts` · ภาษาอื่นตาม convention ของภาษานั้น
- ฟังก์ชันขึ้นต้นด้วยคำกริยา · Boolean ขึ้นต้นด้วย `is_`/`has_`/`can_` (Python) หรือ `is`/`has`/`can` (TS)
- ห้ามชื่อไร้ความหมาย (`x`, `tmp`, `data`) — ใช้ชื่อตามโดเมนและตาม [GLOSSARY.md](../../GLOSSARY.md)
- โครงสร้าง Flat ไม่ซ้อนโฟลเดอร์ลึกโดยไม่จำเป็น

## ก่อนบอกว่างานเสร็จ ([REFACTORCODE.md](../../MainDocs/REFACTORCODE.md))
- มี Type Hints / Type ชัดเจนที่ Module Boundary · ไม่มี `any` / `as any`
- ไม่มี Mutable Default Arguments · ใช้ Context Manager + `encoding="utf-8"` กับ File I/O
- ดัก Exception แบบเจาะจง + `raise ... from error` (ห้าม `except Exception:` กลืน error)
- ข้อมูลภายในใช้ dataclass / interface ไม่ส่ง dict คีย์ลอยๆ · React: ใช้ Derived State แทน sync ผ่าน `useEffect`, แยก component ที่เกิน ~300 บรรทัด
- รันเทสแล้วผ่าน (คำสั่งอยู่ใน CLAUDE.md)

กฎตามภาษาอยู่ใน `.claude/rules/stack/` (โหลดเองเมื่อแตะไฟล์ภาษานั้น) ถ้าขัดกับไฟล์นี้ ให้ยึดไฟล์นี้และแจ้งผู้ใช้
