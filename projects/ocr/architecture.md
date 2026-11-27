# OCR: สถาปัตยกรรม

As of: 2026-11-02

## ระบบ

เอกสารเข้าทาง API แล้วไปที่ worker ซึ่งเรียก Surya อ่านข้อความพร้อม bounding box จากนั้นเรียก Gemma 4 สกัดค่าตาม doc type ⚠️ [E-52] ค่าที่ได้เข้าหน้า review แบบ split-view และคนเป็นผู้สั่งส่งค่าออกผ่าน workflow n8n ไปยังระบบปลายทาง ⚠️ [E-37]

```text
upload -> API -> queue -> worker -> Surya
                            |-> Gemma 4
                            v
                         Postgres -> review UI -> คนสั่งส่ง -> n8n -> ระบบปลายทาง
```

ระบบไม่มี sync อัตโนมัติตาม confidence ทุก sync เริ่มโดยคน ⚠️ [E-37]

แยก engine ออกเป็นสองชั้น ชั้นแรกคือ deployment และ host ของ Surya ซึ่งเป็นงานทีมและทีม model-serving ดูแล ⚠️ [E-44] ชั้นที่สองคือ weights ที่ deployment นั้นเสิร์ฟ บันทึกการรันซ้ำโยงกลับไปที่ script ใน folder เทรนของเจ้าของงาน ⚠️ [E-60] และเจ้าของงานแจ้งว่าเป็นงาน fine-tune ของตน ⚠️ [E-62] การ fine-tune รอบใหม่ใน ADR ยังเป็นงานอนาคต เพราะทีมไม่ได้คุม deployment ⚠️ [E-38]

ส่วน PP-OCRv5 เป็น engine ที่ทีม OCR ตัดสินใจดูแลเอง ⚠️ [E-65] และยังไม่มีเอกสารจริงวิ่งผ่าน ⚠️ [E-38]

## ส่วนประกอบ

- Console: React บน Vite ✅ [E-39] deploy จาก repo หลัก ⚠️ [E-41]
- API: FastAPI กับ SQLModel และ migration 17 ไฟล์ ✅ [E-18]
- Worker: Celery ทำงาน OCR, extraction และการส่งค่าออก โดยไม่มี library OCR ในเครื่อง ✅ [E-39]
- PP-OCRv5: OCR engine ตัวที่สอง เป็น candidate ที่ยังไม่มีเอกสารจริงวิ่งผ่าน ⚠️ [E-38]
- Validator และ value doubts: แยกค่าที่พิสูจน์ว่าผิดออกจากค่าที่น่าสงสัย ⚠️ [E-24]
- Workflow n8n: จุดเขียนลงระบบปลายทาง และจุดที่ guard ทำงาน ⚠️ [E-26]

## การ deploy

มีสอง repo repo หลักเก็บโค้ดทั้งหมดและ deploy เฉพาะ console ส่วน repo deploy รับโค้ด API กับ worker ที่ sync มาจาก repo หลัก ⚠️ [E-41]

CI ของ repo deploy มี job `pii-gate`, build, deploy และ job ตรวจ build กับ schema ✅ [E-40]

OCR engine: Surya รันบน deployment ของทีม model-serving ⚠️ [E-44] PP-OCRv5 candidate เป็น deployment ของทีม OCR บน DGX B200 เรียกผ่าน gateway เดียวกัน และเจ้าของงานอนุมัติทิศทางนี้ ⚠️ [E-65]

CI ไม่รัน test ✅ [E-19] gate เต็มรันบนเครื่องของคนทำงานเท่านั้น และ hook ก่อน push ตรวจว่า gate ผ่านกับ tree ที่จะ push ⚠️ [E-41]

ตำแหน่ง host, URL, ชื่อ namespace และเส้นทางการเขียนลงระบบปลายทางไม่แสดงใน Public Layer
