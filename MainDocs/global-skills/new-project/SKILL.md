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
2. ถ้าปลายทางคือตัว template เอง (path เดียวกับ template) ให้ **หยุด** และบอกว่าต้องเปิดโฟลเดอร์โปรเจกต์ใหม่ก่อน
3. แสดงรายการไฟล์และโฟลเดอร์ที่มีอยู่แล้วในปลายทาง (รวมไฟล์ที่ขึ้นต้นด้วยจุด)
   - **ว่าง:** ไปขั้นที่ 2 ได้เลย
   - **มีไฟล์ชื่อซ้ำกับ template** (`CLAUDE.md`, `GLOSSARY.md`, `LESSONS-LEARNED.md`, `.gitignore`, `.claude/`, `MainDocs/`, `docs/sql/`): แจ้งรายชื่อ แล้วถามว่าจะ (ก) ข้ามไฟล์ที่ซ้ำ หรือ (ข) ยกเลิก — **ห้ามเขียนทับเด็ดขาด**
   - **มีไฟล์อื่นแต่ไม่ซ้ำ:** แจ้งว่าจะเพิ่มไฟล์ template เข้าไปโดยไม่แตะไฟล์เดิม แล้วถามยืนยัน

## ขั้นที่ 2: คัดลอก

คัดลอกทุกอย่างใน template มาที่ปลายทาง **รวมไฟล์ที่ขึ้นต้นด้วยจุด** โดย **ไม่คัดลอก**:
- `.git/` (ประวัติ git ของ template)
- `.claude/settings.local.json` (ค่าส่วนตัวของเครื่อง)
- `MainDocs/global-skills/` (ต้นฉบับของ skill นี้ ไม่ต้องไปอยู่ในทุกโปรเจกต์)
- ไฟล์ที่ผู้ใช้เลือกข้ามในขั้นที่ 1

ตัวอย่างคำสั่ง (PowerShell) สำหรับปลายทางที่ว่าง:

```powershell
$template = 'C:\agents-skills'
$exclude = @('.git')
Get-ChildItem -LiteralPath $template -Force | Where-Object { $exclude -notcontains $_.Name } |
  Copy-Item -Destination . -Recurse
Remove-Item -LiteralPath '.\MainDocs\global-skills' -Recurse -Force -ErrorAction SilentlyContinue
Remove-Item -LiteralPath '.\.claude\settings.local.json' -Force -ErrorAction SilentlyContinue
```

## ขั้นที่ 3: ตรวจว่าคัดลอกครบ

ต้องมีครบทุกรายการ ถ้าขาดให้แจ้งผู้ใช้และหยุด:
- `CLAUDE.md`
- `.claude/settings.json`
- `.claude/rules/code-quality.md` และ `.claude/rules/stack/` (27 ไฟล์)
- `.claude/skills/project-starter/SKILL.md`
- `MainDocs/CORE-RULES.md`, `MainDocs/TECHSTACK.md`, `MainDocs/good-code-bad-code-handbook/`

## ขั้นที่ 4: ตั้งค่าโปรเจกต์ต่อทันที

อ่าน `.claude/skills/project-starter/SKILL.md` ที่เพิ่งคัดลอกมา แล้วทำตามทุกขั้นตอนใน session นี้เลย (ไม่ต้องให้ผู้ใช้พิมพ์ `/project-starter` เอง) และข้าม "ขั้นที่ 0 ข้อ 1" ของ project-starter เพราะตรวจไปแล้วในขั้นที่ 1 ของ skill นี้

## ขั้นที่ 5: ปิดงาน

บอกผู้ใช้ว่า:
1. ให้ **ปิดแล้วเปิด session ใหม่** ในโฟลเดอร์นี้หนึ่งครั้ง เพื่อให้ Claude Code โหลด `CLAUDE.md`, rules และการบล็อกคำสั่งใน `.claude/settings.json` ครบ
2. ถ้าต้องการใช้ git ให้รัน `git init` เอง (agent ห้ามรันคำสั่ง git ที่เปลี่ยนสถานะ)
