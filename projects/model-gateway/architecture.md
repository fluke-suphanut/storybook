# Model Gateway: สถาปัตยกรรม

As of: 2026-11-02

## ระบบ

Project นี้มีสองระบบที่แยกจากกัน และไม่พบหลักฐานว่าระบบแรกกลายเป็นระบบที่สอง ⚠️ [E-32]

ระบบแรกคือ gateway ที่เขียนเอง ใช้ container เดียว ⚠️ [E-8]

```text
client ภายใน ── Bearer virtual key ──► /v1 ──┐
                                             ├─ gateway ──► model router บน DGX B200
browser ── SSO ──► console และ monitoring ───┘      │
                                                    └─► Postgres กลาง (schema แยก)
```

ระบบที่สองคือ LiteLLM ที่รันใน cluster เจ้าของงานดูแลเฉพาะชั้น LiteLLM ⚠️ [E-31]

```text
client ภายใน ──► nginx ด้านหน้า (เพื่อนร่วมทีม) ──► LiteLLM ──► model service
```

## ส่วนประกอบ

gateway ที่เขียนเอง:

- ฝั่ง `/v1` รับ chat completions และรายการโมเดล ตรวจ virtual key, allow-list, budget และ rpm ก่อนส่งต่อ ✅ [E-12]
- alias แปลงชื่อโมเดลเก่าเป็นชื่อหลัก 8 โมเดล 21 alias เพื่อให้ client เดิมไม่ต้องเปลี่ยนชื่อ ✅ [E-13] เช่น `MiniMax-M2` และ `gpt-4.1-mini` ✅ [E-50]
- ตอน stream ระบบส่งข้อมูลผ่านทันที และเก็บท้ายข้อความเพื่ออ่าน usage ✅ [E-30]
- DB มี 3 ตาราง คือ key, request log และ access log ✅ [E-11]
- monitoring อ่าน DCGM metrics ✅ [E-50] Prometheus และ monitor service ของ GPU server ✅ [E-28]
- model health ส่งงาน 1 token ไปทุกโมเดล และ cache ผล 45 วินาที ✅ [E-22]
- ไม่มี test อัตโนมัติ ✅ [E-11]

งานทีมที่ gateway พึ่งพา ได้แก่ model router บน GPU server และ SSO ของแพลตฟอร์ม ⚠️ [E-8]

เอกสารรุ่นก่อนหน้า:

- dashboard สองตัวออกแบบให้อ่าน log ของ LiteLLM และเก็บข้อมูลของตัวเองใน schema แยก ⚠️ [E-47]
- config ของ LiteLLM แบบ VM และแบบแพลตฟอร์มต่างกันเฉพาะการเปิด callback ไปยัง Langfuse ✅ [E-10]
- Langfuse stack มี 6 บริการ ได้แก่ web, worker, ClickHouse, MinIO, Redis และ Postgres ✅ [E-50] และออกแบบให้อยู่บน VM ⚠️ [E-9]

## การ deploy

gateway ที่เขียนเอง deploy ผ่าน GitLab CI แบบ build image แล้ว apply manifest ✅ [E-26] pipeline ไม่รอ rollout ✅ [E-26] ดังนั้น pipeline สำเร็จยังไม่ได้แปลว่า pod พร้อม ⚠️ [E-27] การ rollback ใช้ image เดิมตาม commit ที่เลือก ✅ [E-26]

ฝั่ง client การ rollback ตามแผนคือชี้ base URL กลับไปที่ upstream โดยไม่แก้ GPU server ⚠️ [E-8]

LiteLLM แบบ VM และ Langfuse stack มี compose file แต่ไม่พบหลักฐานว่าถูก deploy ⚠️ [E-49]

LiteLLM ใน cluster เพิ่ม model entry ผ่าน API โดยไม่ restart ⚠️ [E-33] การ deploy ครั้งแรกของ LiteLLM ชุดนี้: ไม่พบหลักฐาน ⚠️ [E-32]
