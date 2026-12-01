# 🚨 Project Rules: De Morgan's Laws & Early Return

**สถานะ:** บังคับใช้ (Mandatory)  
**เป้าหมาย:** บังคับให้ AI Agents และนักพัฒนาทุกคนในโปรเจกต์นี้ เขียนโค้ดที่คลีน อ่านง่าย โครงสร้างแบนราบ (Flat) และไม่มีการปฏิเสธซ้อนกัน — ใช้กับทุกภาษาในโปรเจกต์ (ตัวอย่างหลักเป็น TypeScript และ Python)

---

## 📜 กฎข้อบังคับที่ 1: De Morgan's Laws (การจัดการเงื่อนไข)

**ห้าม**เขียนเงื่อนไขที่มีการใช้ NOT (`!` / `not`) ครอบวงเล็บของนิพจน์ทางตรรกศาสตร์ (เช่น `!(A && B)` หรือ `not (a or b)`) หากพบโครงสร้างแบบนี้ในโค้ด **คุณต้องทำการ Refactor โดยใช้กฎของ De Morgan ทันที**

### กฎย่อย 1.1: ห้ามใช้ `!(A && B)`
เมื่อพบเงื่อนไขรูปแบบ `!(A && B)` **ต้องแปลงเป็น** `!A || !B` เสมอ

| ภาษา | ❌ ห้าม | ✅ ต้องเป็น |
|---|---|---|
| TypeScript / JavaScript | `!(isReady && hasData)` | `!isReady \|\| !hasData` |
| Python | `not (is_ready and has_data)` | `not is_ready or not has_data` |

### กฎย่อย 1.2: ห้ามใช้ `!(A || B)`
เมื่อพบเงื่อนไขรูปแบบ `!(A || B)` **ต้องแปลงเป็น** `!A && !B` เสมอ

| ภาษา | ❌ ห้าม | ✅ ต้องเป็น |
|---|---|---|
| TypeScript / JavaScript | `!(isClosed \|\| isLocked)` | `!isClosed && !isLocked` |
| Python | `not (is_closed or is_locked)` | `not is_closed and not is_locked` |

> [!IMPORTANT]
> **คำสั่งสำหรับ AI Agents**: ก่อนทำการ Submit โค้ด, เสนอแนวทางแก้ไข, หรือ Refactor โค้ด ให้สแกนเงื่อนไข `if-else` ทุกครั้ง หากพบการละเมิดกฎนี้ ให้จัดการแปลง (Distribute) เครื่องหมาย `!` / `not` เข้าไปข้างในวงเล็บโดยอัตโนมัติ

### 🛠 กฎการกลับเครื่องหมาย (Operator Inversion)
เวลาที่กระจาย `!` / `not` เข้าไปหาตัวแปรหรือนิพจน์ **คุณต้องกลับด้านเครื่องหมายเปรียบเทียบ** ตามกฎตายตัวด้านล่างนี้:

| เมื่อเจอเครื่องหมายนี้ (TS/JS) | ...ต้องถูกเปลี่ยนเป็น (TS/JS) | Python |
|---|---|---|
| `===` (เท่ากับ) | `!==` (ไม่เท่ากับ) | `==` → `!=` |
| `!==` (ไม่เท่ากับ) | `===` (เท่ากับ) | `!=` → `==` |
| `>` (มากกว่า) | `<=` (น้อยกว่าหรือเท่ากับ) | `>` → `<=` |
| `<` (น้อยกว่า) | `>=` (มากกว่าหรือเท่ากับ) | `<` → `>=` |
| `>=` (มากกว่าหรือเท่ากับ) | `<` (น้อยกว่า) | `>=` → `<` |
| `<=` (น้อยกว่าหรือเท่ากับ) | `>` (มากกว่า) | `<=` → `>` |
| — | — | `is` → `is not` / `is not` → `is` |
| — | — | `in` → `not in` / `not in` → `in` |

---

## 🚀 กฎข้อบังคับที่ 2: Early Return Pattern (การจัดการ Flow)

**Early Return** (บางครั้งใช้ร่วมกับแนวคิด Guard Clause) คือเทคนิคการสั่ง `return` เพื่อออกจากฟังก์ชันทันทีเมื่อเข้าเงื่อนไขข้อผิดพลาดหรือไม่ตรงเงื่อนไข 

**ห้าม** ใช้ `if-else` ซ้อนทับกันลึกๆ (Nested If / Arrow Code) หากสามารถดักจับเงื่อนไขที่ไม่ตรงเป้าหมายแล้วออกจากฟังก์ชันก่อนได้ **ต้องทำทันที**

### 💻 ตัวอย่างการบังคับใช้ใน TypeScript / React

#### ❌ ก่อนใช้ Early Return (ห้ามเขียนแบบนี้ — ซ้อนลึก อ่านยาก):
```typescript
function handleItemSelect(item: Item | null) {
  if (item !== null) {
    if (!isClosing) {
      if (item.name.length > 0) {
        setSelected(item);
        openModal();
      }
    }
  }
}
```

#### ✅ หลังใช้ Early Return และ Guard Clauses (แบนราบ อ่านง่าย สบายตา):
```typescript
function handleItemSelect(item: Item | null) {
  // ดักจับเงื่อนไขที่ไม่ถูกต้องแล้ว Return ออกทันที
  if (!item || isClosing) return;
  if (item.name.length === 0) return;

  // Happy Path การทำงานหลัก
  setSelected(item);
  openModal();
}
```

### 🐍 ตัวอย่างการบังคับใช้ใน Python

#### ❌ ก่อนใช้ Early Return:
```python
def apply_discount(order: Order | None, code: str) -> float:
    if order is not None:
        if not order.is_paid:
            if code in ACTIVE_CODES:
                return order.total * 0.9
    return order.total if order else 0.0
```

#### ✅ หลังใช้ Early Return และ Guard Clauses:
```python
def apply_discount(order: Order | None, code: str) -> float:
    if order is None:
        return 0.0
    if order.is_paid or code not in ACTIVE_CODES:
        return order.total

    return order.total * 0.9
```

### 💻 ตัวอย่างจริงในโปรเจกต์

```typescript
useEffect(() => {
  const section = sectionRef.current;
  const image = imageRef.current;

  // Guard Clause: หากไม่มี Element ให้ Return ออกทันที
  if (!section || !image) return;

  // ทำงานกับ IntersectionObserver ต่อไป...
}, []);
```

> **📌 โปรเจกต์ใหม่:** อัปเดตส่วนนี้ให้ตรงกับโปรเจกต์ของคุณ (ชื่อไฟล์จริง / โครงโฟลเดอร์จริง / ตัวอย่างจริง)
