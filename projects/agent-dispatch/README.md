# Agent Dispatch

As of: 2026-11-02

เอกสารชุดนี้: [เรื่องเล่า](story.md), [สถาปัตยกรรม](architecture.md), [การตัดสินใจ](decisions.md), [ผลลัพธ์](results.md), [บทเรียน](lessons.md)

## ปัญหา

Agent Dispatch เป็นเครื่องมือส่วนตัวของเจ้าของงาน ใช้สั่ง AI agent บน Mac ผ่าน DM ของ Lark รุ่นแรกตอบคำถามผ่าน LiteLLM บน B200 และส่งงานที่คนยืนยันแล้วให้ Codex ทำผ่าน Orca ⚠️ [E-13]

ปัญหาที่เหลือจากรุ่นแรกมีสองข้อ ปิด Mac แล้ววงจรรับงานหยุด และงานจบโดยไม่มีผู้ตรวจอิสระ ⚠️ [E-31] รุ่นถัดไปชื่อ Chief ออกแบบมาแก้สองข้อนี้ แต่ไม่พบร่องรอยว่าเคยเปิดใช้บนเครื่องนี้ ✅ [E-10]

## บทบาท

ตำแหน่ง: AI Engineer ⚠️ [E-33]

ทุก commit อยู่ใต้ตัวตน git ของเจ้าของงาน 106 จาก 106 ✅ [E-1] ตัวเลขนี้เป็นกิจกรรม ไม่ใช่ผลงาน และไม่ได้แปลว่าเจ้าของงานพิมพ์โค้ดเอง

เจ้าของงานเป็นผู้กำหนดความต้องการ อนุมัติ และเลือกทางในจุดที่ agent ถาม ⚠️ [E-25] ส่วนการเขียนเป็นงานของ agent ดูหัวข้อการใช้ AI agent ด้านล่าง

## Our Contribution

งานนี้เป็น Our Work ทั้ง Project ไม่พบ commit ของคนอื่น ✅ [E-1] ส่วน Orca, LiteLLM และ B200 เป็นระบบที่มีอยู่แล้วและไม่ได้เคลม

- รุ่นแรก: bot รับ DM ผ่าน WebSocket ของ Lark, คิวรอยืนยันใน SQLite, ส่งงานเข้า Orca, และส่งคำตอบสุดท้ายกลับ DM โค้ด ✅ [E-14] ✅ [E-15] งานจริงจบ 1 งาน ✅ [E-12] การทดสอบ DM สดอ่านจาก README ⚠️ [E-13]
- ประตูอนุมัติ: รับเฉพาะเจ้าของงานในแชตส่วนตัว และงานเริ่มหลัง `ยืนยัน` เท่านั้น ✅ [E-14]
- Chief ใน branch ที่ยังไม่ merge: state machine ของ Task plan, dispatcher, การตั้งค่า sandbox ต่อ run และ clone แยกต่อ agent ทั้งหมดตรวจด้วย test บน fake Orca เท่านั้น ✅ [E-24]
- ความต้องการและการตัดสินใจของ Chief บันทึกไว้เป็น spec กับ ADR ✅ [E-21]

## การใช้ AI agent

AI agent น่าจะเขียนโค้ด เอกสาร และ test เกือบทั้งหมด ⚠️ [E-32] commit 90 จาก 106 มี trailer ของ Claude ✅ [E-2] แต่ trailer เป็นเพียงร่องรอย ไม่ใช่หลักฐานผู้เขียนโดยตรง อีก 16 commit แรกน่าจะมาจาก Codex เพราะ subject ทั้ง 16 อยู่ใน session ของ Codex ⚠️ [E-3]

เจ้าของงานกำหนดเป้าและตอบคำถาม ใน session หลักหนึ่งชุดเจ้าของงานพิมพ์ 17 ข้อความ แบ่งเป็นข้อความปกติ 12 และ slash command ที่มีข้อความสั่งงาน 5 โดยไม่นับคำตอบแบบเลือก ส่วน agent เรียก tool 220 ครั้ง ในนั้นเป็นการส่ง subagent 53 ครั้ง โดยไม่นับงานภายใน subagent ✅ [E-4] ตัวเลขนี้มาจาก session เดียวและแสดงการกำกับงาน ไม่ได้พิสูจน์คุณภาพการตัดสินใจ

การตัดสินใจส่วนใหญ่เป็นการรับข้อเสนอของ agent ในรอบซักถาม spec เจ้าของงานตอบ 24 ตัวเลือก เป็นตัวเลือก a 23 ข้อ ✅ [E-5] และ agent สรุปว่าสองรอบตรงกับที่แนะนำทั้งหมด ⚠️ [E-6] การตรวจโค้ด Chief มาจาก reviewer subagent ⚠️ [E-23] ไม่พบหลักฐานว่าเจ้าของงานอ่านโค้ด dispatcher เอง

## ผลลัพธ์เด่น

- รุ่นแรกรับคำขอจริงน้อยกว่า 10 รายการ จบและแจ้งผลกลับ 1 งาน ที่เหลือถูกปฏิเสธ ✅ [E-12]
- Chief ผ่าน test ของตัวเอง Python 398 ข้อ บน fake Orca โดยไม่มี agent จริง ส่วน JS 21 ข้อเป็นชุดของ bot รุ่นแรกที่ไม่ต่างจาก `main` ✅ [E-8]
- รีวิวอิสระของแบบ Chief พบความเสี่ยงจาก `.git` ที่แชร์กับ repo จริง จึงเปลี่ยนมาใช้ clone แยก ⚠️ [E-25]

ไม่มีตัวเลขว่าประหยัดเวลาได้เท่าไร รายละเอียดอยู่ใน [results.md](results.md)

## สถานะ

- รุ่นแรก: ณ 2026-11-02 bot ไม่ได้รัน ✅ [E-11] เอกสารของ repo ยังเขียนว่า bot รันอยู่ ⚠️ [E-13]
- Chief: อยู่บน branch นำหน้า `main` 58 commit และยังไม่ merge ✅ [E-7] รีวิวรอบสุดท้ายค้างอยู่ ⚠️ [E-30]
- เปิดใช้จริง: ไม่พบบันทึก preflight บนเครื่องนี้ ✅ [E-10] และใน test บน fake Orca dispatcher ไม่เปิด run ใหม่ถ้าไม่มีบันทึกนั้น ส่วน run ที่ถืออยู่ยังถูกติดตามต่อ ✅ [E-24]
- การทำงานตอนปิด Mac: ไม่พบหลักฐานว่าทำได้

## Tech stack

รันไทม์: Node 22 ขึ้นไป, Python 3.9 ขึ้นไป, Lark Node SDK 1.76.0, SQLite, macOS LaunchAgent ✅ [E-29]

Agent: Orca, Claude Code, Codex ⚠️ [E-25]

Model: Muse Glimmer 30B ผ่าน LiteLLM บน B200 ⚠️ [E-19]

ฉบับร่างที่ไม่ได้ใช้: n8n ⚠️ [E-18]

## English summary

Agent Dispatch is a personal tool that lets the owner direct AI agents on a Mac from a private Lark chat. ⚠️ [E-13]
The first version ran one approved task end to end ✅ [E-12] and is not running now. ✅ [E-11]
The second version, Chief, adds independent verification and sandboxed agents, but it is unmerged and no record shows a run with live agents. ⚠️ [E-9]
AI agents likely wrote nearly all the code, while the owner set goals, answered design questions, and gave go-aheads when asked. ⚠️ [E-32]
No time-saving or before-and-after figures were found.
