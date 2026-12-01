# 🔄 กฎและแนวทางการ Refactor โค้ด (Clean Architecture & Refactoring Rules)

เอกสารฉบับนี้ระบุแนวทางและกฎการปรับปรุงโค้ด (Refactoring) โดยอ้างอิงจากคู่มือ [12-python.md](good-code-bad-code-handbook/12-python.md), [04-typescript.md](good-code-bad-code-handbook/04-typescript.md), [05-react.md](good-code-bad-code-handbook/05-react.md) และ [27-tailwindcss.md](good-code-bad-code-handbook/27-tailwindcss.md) — ภาษาอื่นให้ใช้ track ที่ตรงกันใน [handbook](good-code-bad-code-handbook/README.md)

---

## 1. หลักการสำคัญ 6 ประการในการ Refactor โค้ด (Python)

### 🚨 1.1 การจัดการหน่วยความจำด้วย Generator Streaming (Lesson 04)
- **Anti-Pattern:** การอ่านไฟล์ด้วย `.readlines()` หรือโหลดทั้งไฟล์เข้า List ก่อนประมวลผล ทำให้กิน RAM มหาศาลเมื่อไฟล์มีขนาดใหญ่
- **Refactored Pattern:** ใช้ Generator (`yield`) ในฟังก์ชัน เช่น `parse_records()` เพื่อประมวลผลข้อมูลแบบ stream ทีละบรรทัด ทำให้การใช้ RAM คงที่ (Constant Memory O(1))

### 🚨 1.2 การแทนค่าข้อมูลและ Dataclasses (Lesson 07)
- **Anti-Pattern:** การส่ง dictionary ที่มี string keys เช่น `{"total": ..., "status": ...}` ข้ามฟังก์ชัน ซึ่งเสี่ยงต่อการพิมพ์ key ผิดและไม่มี Type Checking
- **Refactored Pattern:** ใช้ `@dataclass(frozen=True)` เช่น `OrderRecord` เพื่อระบุ Type ที่ชัดเจนและป้องกันการถูกแก้ไข (Immutability)

### 🚨 1.3 การปิดทรัพยากรด้วย Context Managers (Lesson 06)
- **Anti-Pattern:** การใช้ `file = open(...)` แล้ว `file.close()` ด้วยตนเอง ซึ่งเสี่ยงที่ File Handle จะค้างเมื่อเกิด Exception
- **Refactored Pattern:** ใช้ `with open(..., encoding="utf-8") as file:` เสมอ พร้อมระบุ Encoding เพื่อป้องกันปัญหา Encoding บน Windows

### 🚨 1.4 การจัดการข้อผิดพลาดอย่างเจาะจงและ Exception Chaining (Lesson 05)
- **Anti-Pattern:** การใช้ `except Exception:` แบบครอบคลุมทั้งหมด ซึ่งจะกลืนบั๊กที่แท้จริงหายไป
- **Refactored Pattern:** ดักจับเฉพาะข้อผิดพลาดที่คาดการณ์ได้ (`ValueError`, `FileNotFoundError`) แล้วแปลงเป็น Domain Exception (เช่น `RecordParseError`) โดยผูกต้นตอด้วย `raise ... from error`

### 🚨 1.5 Dependency Injection เพื่อการทดสอบ (Lesson 09)
- **Anti-Pattern:** การเขียนฟังก์ชัน parse ที่ผูกติดกับ path ไฟล์จริงบนดิสก์ ทำให้เขียน Unit Test ยาก
- **Refactored Pattern:** แยก Logic การ parse ให้รับ `Iterable[str]` และฟังก์ชัน export ให้รับ `TextIO` เพื่อให้เขียน Unit Test ด้วย `io.StringIO` ในหน่วยความจำได้ทันที

### 🚨 1.6 Fault Tolerance สำหรับข้อมูลนำเข้า
- ระบบต้องรองรับการข้ามบรรทัดที่เสียหายพร้อมบันทึก Warning Log เพื่อให้ข้อมูลส่วนใหญ่แปลงสำเร็จ โดยเปิดโอกาสให้ใช้โหมด `--strict` เพื่อ Fail Fast เมื่อต้องการตรวจสอบความสมบูรณ์แบบเข้มงวด

---

## 2. รายการตรวจสอบก่อนยอมรับโค้ด (Refactoring Checklist)

ก่อนยืนยันว่าการ Refactor หรือพัฒนาเสร็จสมบูรณ์:
- [ ] ทุกฟังก์ชันระดับ Module Boundary มี Type Hints ชัดเจน
- [ ] ไม่มี Mutable Default Arguments (`[]` หรือ `{}`)
- [ ] ใช้ Context Manager สำหรับ File I/O ทุกจุด พร้อม `encoding="utf-8"`
- [ ] จัดการค่าว่างและค่าผิดพลาดตามข้อตกลงใน [GLOSSARY.md](../GLOSSARY.md) (หมวดสถานะและค่าคงที่)
- [ ] ผ่านชุดการทดสอบทั้งหมดด้วย Exit Code 0: `[คำสั่งรันเทสของโปรเจกต์ ดูใน CLAUDE.md]`

---

## 3. กฎและแนวทางการ Refactor ฝั่ง Web Frontend (React & TypeScript)

### ⚛️ 3.1 การแยก Component Boundaries ให้ชัดเจน (05-react.md Lesson 01)
- **Anti-Pattern:** การรวม Logic, การดึงข้อมูล, ตาราง, และสถิติทั้งหมดไว้ในไฟล์เดียว เช่น `App.tsx` ขนาดใหญ่เกิน 300 บรรทัด
- **Refactored Pattern:** แยกคอมโพเนนต์ย่อยออกตามหน้าที่ (เช่น `StatCard.tsx`, `FilterBar.tsx`, `OrderTable.tsx`, `Pagination.tsx`) โดยส่งผ่านข้อมูลด้วย Explicit Props Interfaces

### ⚛️ 3.2 การใช้ Derived State แทนการ Sync ใน Effect (05-react.md Lesson 03)
- **Anti-Pattern:** การสร้าง State ซ้ำซ้อนสำหรับเก็บผลลัพธ์การกรอง (`const [filtered, setFiltered] = useState()`) แล้วคอยอัปเดตผ่าน `useEffect`
- **Refactored Pattern:** คำนวณค่าที่ได้จาก State เดิม (รายการที่กรองแล้ว, สถิติ) ในรอบการ Render โดยตรง และใช้ `useMemo` เมื่อการคำนวณหนัก ช่วยป้องกันปัญหา Stale State และ Re-render ซ้ำซ้อน

### ⚛️ 3.3 การกำหนด Type Boundaries ที่เคร่งครัด (04-typescript.md Lesson 01 & 04)
- **Anti-Pattern:** การใช้ `any` หรือหลีกเลี่ยงการ Type Check ด้วย Type Assertions (`as any`)
- **Refactored Pattern:** กำหนด Union Type เช่น `OrderStatus = 'pending' | 'paid' | 'cancelled'` และ Interface ใน `types.ts` พร้อมฟังก์ชัน Normalization ที่ปลอดภัย

### ⚛️ 3.4 โครงสร้างแบบ Flat Architecture ไม่ซ้อนลึก
- จัดวางโมดูลไว้ในโฟลเดอร์ `src/` โดยตรง ไม่สร้างโฟลเดอร์ย่อยหลายชั้นซับซ้อน เพื่อให้ทีมงานสามารถเปิดอ่านและแก้ไขโค้ดได้ง่ายและรวดเร็ว (Beginner-friendly)

> **📌 โปรเจกต์ใหม่:** อัปเดตส่วนนี้ให้ตรงกับโปรเจกต์ของคุณ (ชื่อไฟล์จริง / โครงโฟลเดอร์จริง / ตัวอย่างจริง)
