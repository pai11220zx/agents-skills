---
name: new-project
description: สร้างโปรเจกต์ใหม่จาก template agents-skills ในโฟลเดอร์ปัจจุบัน (ใช้ได้ในโฟลเดอร์ว่าง) — คัดลอกกฎ, rules, skills และ MainDocs เข้ามา แล้วตั้งค่าโปรเจกต์ต่อทันที ใช้เมื่อผู้ใช้พิมพ์ /new-project หรือขอเริ่มโปรเจกต์ใหม่ด้วย agents-skills
disable-model-invocation: true
---

# New Project (จาก template agents-skills)

สื่อสารเป็นภาษาไทยตลอด

- **Template:** `C:\agents-skills`
- **ปลายทาง:** โฟลเดอร์ที่ Claude Code เปิดอยู่ (current working directory)

## ขั้นที่ 1: ตรวจก่อนคัดลอก (ห้ามข้าม)

1. ถ้าไม่มีโฟลเดอร์ `C:\agents-skills` หรือไม่มีไฟล์ `C:\agents-skills\CLAUDE.md` ให้ถามผู้ใช้ว่า template อยู่ที่ไหน แล้วใช้ path นั้นแทนตลอดขั้นตอน
2. **ปลายทาง = โฟลเดอร์ที่ผู้ใช้เปิด Claude Code อยู่** ถ้าเป็นตัว template เอง (path เดียวกับ template หรือมี `MainDocs/global-skills/`) ให้ **หยุด** และบอกว่าต้องเปิดโฟลเดอร์โปรเจกต์ใหม่ก่อน
3. แสดงรายการไฟล์และโฟลเดอร์ที่มีอยู่แล้วในปลายทาง (รวมไฟล์ที่ขึ้นต้นด้วยจุด) แล้วถาม **คำถามเดียว** ตามกรณี:
   - **ว่าง:** ไปขั้นที่ 2 ได้เลย ไม่ต้องถาม
   - **มีไฟล์ชื่อซ้ำกับ template** (`CLAUDE.md`, `GLOSSARY.md`, `LESSONS-LEARNED.md`, `.gitignore`, `.claude/`, `MainDocs/`, `docs/sql/`): แจ้งรายชื่อ แล้วถามว่าจะ (ก) ใส่ template โดยไม่เขียนทับไฟล์เดิม (แนะนำ) หรือ (ข) ยกเลิก — **ห้ามเขียนทับเด็ดขาด** ถ้าเลือก (ก):
     - `CLAUDE.md` เดิม: ไม่คัดลอกทับ — ขั้นที่ 0 ของ project-starter จะเสนอ **รวม** import และหัวข้อของ template ต่อท้ายไฟล์เดิม (ถ้าข้ามโดยไม่รวม กฎของ template จะไม่ถูกโหลด)
     - `.gitignore` เดิม: ไม่คัดลอกทับ — ต่อท้ายเฉพาะบรรทัดของ template ที่ไฟล์เดิมยังไม่มี
     - ไฟล์/โฟลเดอร์ซ้ำอื่นๆ: ข้าม (ไฟล์ข้างในที่ยังไม่มีให้คัดลอกเพิ่มได้)
   - **มีไฟล์อื่นแต่ไม่ซ้ำ:** แจ้งว่าจะเพิ่มไฟล์ template เข้าไปโดยไม่แตะไฟล์เดิม แล้วถามยืนยัน

## ขั้นที่ 2: คัดลอก

คัดลอกทุกอย่างใน template มาที่ปลายทาง **รวมไฟล์ที่ขึ้นต้นด้วยจุด** โดย **ไม่คัดลอก**:
- `.git/` (ประวัติ git ของ template)
- `.claude/settings.local.json` (ค่าส่วนตัวของเครื่อง)
- `MainDocs/global-skills/` (ต้นฉบับของ skill นี้ ไม่ต้องไปอยู่ในทุกโปรเจกต์)
- ไฟล์ที่ผู้ใช้เลือกข้ามในขั้นที่ 1

ตัวอย่างคำสั่ง (PowerShell) — ใช้ path แบบเต็มเสมอ และคัดลอกทีละไฟล์โดย **ข้ามไฟล์ที่มีอยู่แล้ว** (จึงปลอดภัยทั้งกรณีปลายทางว่างและไม่ว่าง):

```powershell
$template = 'C:\agents-skills'
$dest = (Get-Location).Path   # โฟลเดอร์โปรเจกต์ที่เปิดอยู่ — ตรวจแล้วในขั้นที่ 1 ว่าไม่ใช่ $template
$skipDirs = @('.git', 'MainDocs\global-skills')
Get-ChildItem -LiteralPath $template -Recurse -File -Force | ForEach-Object {
  $rel = $_.FullName.Substring($template.Length + 1)
  if ($skipDirs | Where-Object { $rel -eq $_ -or $rel.StartsWith("$_\") }) { return }
  if ($rel -eq '.claude\settings.local.json') { return }
  $target = Join-Path $dest $rel
  if (Test-Path -LiteralPath $target) { "SKIP (มีอยู่แล้ว): $rel"; return }
  New-Item -ItemType Directory -Force -Path (Split-Path $target) | Out-Null
  Copy-Item -LiteralPath $_.FullName -Destination $target
}
```

หลังคัดลอก ถ้ามี `.gitignore` เดิม ให้ต่อท้ายบรรทัดของ template ที่ยังขาดตามที่ผู้ใช้เลือกในขั้นที่ 1

## ขั้นที่ 3: ตรวจว่าคัดลอกครบ

เทียบกับ template จริง (ไม่ใช้จำนวนตายตัว) ถ้าขาดให้แจ้งรายชื่อและหยุด:
- ไฟล์ทุกไฟล์ใน template (ยกเว้น `.git/`, `MainDocs/global-skills/`, `.claude/settings.local.json` และไฟล์ที่ผู้ใช้เลือกข้าม) ต้องมีในปลายทาง — เทียบด้วยการนับและรายชื่อไฟล์ เช่น จำนวนไฟล์ใน `.claude/rules/stack/` และโฟลเดอร์ใน `.claude/skills/` ต้องเท่ากับของ template
- ตรวจเฉพาะตัวสำคัญให้แน่ใจ: `CLAUDE.md`, `GLOSSARY.md`, `LESSONS-LEARNED.md`, `.gitignore`, `.claude/settings.json` (เป็น JSON ที่ถูกต้อง), `.claude/skills/project-starter/SKILL.md`, `MainDocs/CORE-RULES.md`, `docs/sql/README.md`

## ขั้นที่ 4: ตั้งค่าโปรเจกต์ต่อทันที

อ่าน `.claude/skills/project-starter/SKILL.md` ที่เพิ่งคัดลอกมา (skill นี้ตั้ง `disable-model-invocation` ไว้ จึงต้องเปิดอ่านไฟล์เอง) แล้วทำตามทุกขั้นตอนใน session นี้เลย (ไม่ต้องให้ผู้ใช้พิมพ์ `/project-starter` เอง) และข้าม "ขั้นที่ 0 ข้อ 1" ของ project-starter เพราะตรวจไปแล้วในขั้นที่ 1 ของ skill นี้

## ขั้นที่ 5: ปิดงาน

หลังสรุปของ project-starter (ซึ่งเตือนเรื่อง `git init` แล้ว) ให้บอกเพิ่มเพียงข้อเดียว: **ปิดแล้วเปิด session ใหม่** ในโฟลเดอร์นี้หนึ่งครั้ง เพื่อให้ Claude Code โหลด `CLAUDE.md`, rules และการบล็อกคำสั่งใน `.claude/settings.json` ครบ (สำหรับมือใหม่ ให้พูดว่า "ปิดหน้าต่างแชตนี้ แล้วเปิด Claude Code ในโฟลเดอร์นี้ใหม่อีกครั้ง จากนั้นบอกได้เลยว่าอยากให้เริ่มทำอะไร")
