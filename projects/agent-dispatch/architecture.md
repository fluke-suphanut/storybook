# สถาปัตยกรรม

As of: 2026-11-02

## ระบบ

Project มีสองรุ่นในโค้ดชุดเดียว รุ่นแรกอยู่บน `main` และ Chief สมบูรณ์กว่าบน branch ที่ยังไม่ merge ✅ [E-7]

รุ่นแรก ตามโค้ด:

```text
Lark DM -> Mac bot (WebSocket) -> ตรวจเจ้าของงานและแชตส่วนตัว
  ถาม   -> LiteLLM บน B200 -> ตอบกลับ DM
  งาน   -> SQLite: pending_review -> ยืนยัน -> Orca + Codex
                                       -> ตรวจงานจบ -> ตอบกลับ DM
```

Chief ตาม spec และโค้ดบน branch โดยไม่พบบันทึกว่าเคยรันกับ agent จริง ⚠️ [E-9]

```text
เจ้าของงาน -> Chief (Claude Code, อ่านอย่างเดียว) -> Task plan -> เจ้าของงานอนุมัติ
      -> Specialist (Claude Code ใน clone ของตัวเอง) -> commit
      -> Verifier (Codex ใน clone ของตัวเอง) -> Verdict
      -> เจ้าของงานรับหรือปฏิเสธผล
```

## ส่วนประกอบ

| ส่วน | หน้าที่ | สถานะ |
|---|---|---|
| Mac bot | รับ DM, ตรวจผู้ส่ง, ตอบ | อยู่บน `main`, ณ 2026-11-02 ไม่ได้รัน ✅ [E-11] |
| คิว SQLite | เก็บคำขอ, กันข้อความซ้ำ, นับการแจ้งผล | ใช้จริงในรุ่นแรก ✅ [E-12] |
| ตัวกรองผลลัพธ์ | จำกัด 1200 ตัวอักษร, ตรวจข้อความอ่อนไหวก่อนส่ง, ส่งซ้ำไม่เกิน 3 ครั้ง | อยู่ในโค้ด ✅ [E-15] |
| Allowlist | จำกัด repo ที่รับงานได้ 5 repo | อยู่ในโค้ด ✅ [E-20] |
| Domain ของ Chief | Task plan 9 state, Subtask 11 state, test เทียบตารางกับ spec | อยู่บน branch ✅ [E-21] |
| Dispatcher | ปล่อยและติดตาม agent, ไม่เปิด run ใหม่ถ้าบันทึก preflight ไม่ผ่าน แต่ยังติดตาม run ที่ถืออยู่ | อยู่บน branch, ผ่าน test บน fake Orca ✅ [E-24] |
| Clone แยก | ให้ Specialist และ Verifier ทำงานใน clone ของตัวเองนอก repo จริง | อยู่บน branch, ผ่าน test บน fake Orca ✅ [E-24] |
| Evidence package และการอัปโหลดให้เปิดบนมือถือ | ส่งหลักฐานเต็มให้เจ้าของงาน | ยังไม่มีโค้ด ✅ [E-28] |

Orca เป็นตัวเปิด terminal ของ agent และ LiteLLM เป็น gateway ของ model ทั้งสองเป็นระบบที่มีอยู่แล้ว ⚠️ [E-13]

## การ deploy

รุ่นแรกติดตั้งเป็น macOS LaunchAgent เริ่มตอน login และไม่ restart เอง ✅ [E-29] สิทธิ์ของ Lark app มี 2 scope และ key ของ LiteLLM จำกัด route, อายุ และ rate ไว้ ⚠️ [E-16]

Chief: ไม่พบร่องรอยว่าเคยเปิดใช้บนเครื่องนี้ ✅ [E-10] host สำหรับทำงานตอนปิด Mac: ไม่พบหลักฐาน
