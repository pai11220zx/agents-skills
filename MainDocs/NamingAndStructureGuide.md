# 🏷️ มาตรฐานการตั้งชื่อและสถาปัตยกรรมโค้ด (Naming & Architecture Specification)

เอกสารฉบับนี้เป็น **"กฎระเบียบมาตรฐาน (Standard Rules)"** ที่บังคับใช้อย่างเคร่งครัดสำหรับการตั้งชื่อไฟล์ โฟลเดอร์ คลาส ฟังก์ชัน และตัวแปร ภายใต้มาตรฐาน **PEP 8 (Python) และแนวปฏิบัติของ TypeScript/React + Clean Architecture**

---

## 🧭 1. ขอบเขตและระดับการบังคับใช้ (Scope & Standards)

* **[MUST / ต้องกระทำ]:** เป็นกฎบังคับเด็ดขาด หากไม่ปฏิบัติตามจะถือว่าโค้ดไม่ผ่านเกณฑ์การตรวจสอบ
* **[MUST NOT / ห้ามเด็ดขาด]:** ข้อห้ามที่ยอมรับไม่ได้โดยสิ้นเชิง เช่น การใช้ Variable Name สั้นไร้ความหมาย (`x`, `tmp`, `data`)
* **[REQUIRED / บังคับใช้ 100%]:** ทุกโมดูลต้องมี Type Hints ที่ Boundaries และผ่าน Unit Tests ทั้งหมด

### ปรัชญาพื้นฐาน (Core Philosophies):
1. **โค้ดอธิบายตัวเองได้ (Self-Documenting Code):** ใช้ชื่อที่สื่อความหมายในโดเมนจริงของโปรเจกต์ (เช่น `total_amount`, `customer_id`)
2. **ความไม่เปลี่ยนแปลงของข้อมูล (Immutability):** Record ข้อมูลระดับ Domain ต้องใช้ `@dataclass(frozen=True)` (Python) หรือ `readonly` / `Readonly<T>` (TypeScript)
3. **การทดสอบได้ง่าย (Testability via Dependency Injection):** ฟังก์ชันหลักต้องรับ Interface อย่าง `Iterable[str]` หรือ `TextIO` เพื่อให้จำลอง Test ด้วย in-memory buffer ได้

---

## 📄 2. กฎการตั้งชื่อตามหมวดหมู่ (Naming Conventions)

### 🐍 2.1 ไฟล์สคริปต์และโมดูล Python: บังคับใช้ `snake_case.py`
> **[MUST]:** ไฟล์ Python ทั้งหมดต้องใช้ตัวพิมพ์เล็กคั่นด้วยขีดล่างแบบ **snake_case**

| หมวดหมู่ | ❌ รูปแบบที่ผิด | ✅ รูปแบบที่ถูกต้อง (snake_case) | หน้าที่ |
|---|---|---|---|
| **CLI / Entrypoint** | `ExportReport.py`, `export-report.py` | **`export_report.py`** | Entrypoint หลักสำหรับส่งออกรายงาน |
| **Unit Test** | `TestExport.py`, `export_test.py` | **`test_export_report.py`** | ชุดทดสอบฟังก์ชันและการแปลงข้อมูล |

> **📌 โปรเจกต์ใหม่:** อัปเดตส่วนนี้ให้ตรงกับโปรเจกต์ของคุณ (ชื่อไฟล์จริง / โครงโฟลเดอร์จริง / ตัวอย่างจริง)

---

### 📦 2.2 คลาสและ Exception: บังคับใช้ `PascalCase`
> **[MUST]:** Data Model, Value Objects, และ Exception ต้องตั้งชื่อด้วย **PascalCase**

| ประเภท | ตัวอย่าง | คำอธิบาย |
|---|---|---|
| **Data Record** | **`OrderRecord`** | โมเดลแทนข้อมูลคำสั่งซื้อ 1 รายการ |
| **Domain Exception** | **`ReportParseError`** | Exception เฉพาะทางเมื่อเกิดข้อผิดพลาดในการ Parse |

> **📌 โปรเจกต์ใหม่:** อัปเดตส่วนนี้ให้ตรงกับโปรเจกต์ของคุณ (ชื่อไฟล์จริง / โครงโฟลเดอร์จริง / ตัวอย่างจริง)

---

### ⚙️ 2.3 ฟังก์ชันและตัวแปร: บังคับใช้ `snake_case` (Python) / `camelCase` (TS/JS)
> **[MUST]:** ชื่อฟังก์ชันต้องเริ่มต้นด้วยคำกริยาแสดงการกระทำ

- **ฟังก์ชันแปลงและอ่านข้อมูล:** `parse_order_line`, `parse_total_amount`, `convert_report_file`
- **ฟังก์ชันส่งออกข้อมูล:** `export_records_to_csv`
- **ตัวแปรเชิงตรรกะ (Boolean):** ต้องขึ้นต้นด้วย `is_`, `has_`, หรือ `can_` (Python) / `is`, `has`, `can` (TS) เช่น `is_paid`, `hasError`

---

### ⚛️ 2.4 สถาปัตยกรรมและไฟล์เว็บ (React / TypeScript / Frontend)
> **[MUST]:** คอมโพเนนต์ React ใช้ **`PascalCase.tsx`** และไฟล์ Utility/Helper ใช้ **`camelCase.ts`** โดยจัดโครงสร้างแบบ Flat ไม่ซ้อนลึกในโฟลเดอร์ `src/`

| หมวดหมู่ | ตัวอย่างไฟล์ | หน้าที่ |
|---|---|---|
| **React Components** | `App.tsx`, `StatCard.tsx`, `FilterBar.tsx`, `OrderTable.tsx`, `Pagination.tsx` | คอมโพเนนต์สำหรับแสดงผล UI แยกตามหน้าที่ชัดเจน |
| **Data Contracts / Types** | `types.ts` | กำหนด Domain Interfaces และ Status Unions (`pending`, `paid`, `cancelled`) |
| **Services / Helpers** | `csvParser.ts` | ฟังก์ชันดาวน์โหลดและแปลงข้อมูล CSV สำหรับ Frontend |

> **📌 โปรเจกต์ใหม่:** อัปเดตส่วนนี้ให้ตรงกับโปรเจกต์ของคุณ (ชื่อไฟล์จริง / โครงโฟลเดอร์จริง / ตัวอย่างจริง)

---

### 🌐 2.5 ภาษาอื่นๆ
> **[MUST]:** ใช้ convention ของภาษานั้นตาม handbook track ที่ตรงกันใน [good-code-bad-code-handbook](good-code-bad-code-handbook/README.md) (ดูรายการ track ที่โปรเจกต์ใช้ใน [TECHSTACK.md](TECHSTACK.md))

---

## 📁 3. สถาปัตยกรรมโครงสร้างโปรเจกต์ (Folder Architecture)

```text
project-root/
├── CLAUDE.md                    # คู่มือประจำโปรเจกต์ (ภาพรวม กฎ สถานะล่าสุด)
├── GLOSSARY.md                  # คำศัพท์เฉพาะของโปรเจกต์
├── LESSONS-LEARNED.md           # บทเรียนที่ใช้ซ้ำได้
├── .claude/                     # rules / skills / settings ของ Claude Code
├── MainDocs/                    # กฎและคู่มือมาตรฐาน (ต้นฉบับ)
│
├── src/                         # ซอร์สโค้ดหลัก (Flat — ไม่ซ้อนลึก)
│   ├── App.tsx
│   ├── OrderTable.tsx
│   ├── types.ts
│   └── order_report/            # แพ็กเกจ Python (ถ้ามี) แยกตามหน้าที่: models / parser / exporter / cli
│
├── tests/                       # ชุดทดสอบอัตโนมัติ
├── data/                        # ข้อมูลดิบ (input/) และผลลัพธ์ (output/)
├── docs/
│   └── sql/                     # สคริปต์ SQL ให้ผู้ใช้ตรวจและรันเอง
└── .gitignore
```

> **📌 โปรเจกต์ใหม่:** อัปเดตส่วนนี้ให้ตรงกับโปรเจกต์ของคุณ (ชื่อไฟล์จริง / โครงโฟลเดอร์จริง / ตัวอย่างจริง)
