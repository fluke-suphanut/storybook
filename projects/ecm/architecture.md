# ECM: สถาปัตยกรรม

As of: 2026-11-02

## ระบบ

ECM รับเอกสารจากระบบเดิม เก็บไฟล์แบบ content-addressed ทำ OCR แล้วส่งเข้า index ให้ผู้ใช้ค้นผ่านเว็บ และให้ผู้ช่วย AI อ่านเอกสารตามสิทธิ์ ระบบทั้งหมดเป็นงานทีม ส่วนที่เคลมอยู่ใน [README](README.md)

```text
ระบบเดิม (read-only)
   | ย้ายข้อมูลและ delta (งานทีม)
   v
CAS + PostgreSQL (งานทีม) ---> OCR worker ---> parser แยก uid
   |                              |
   |                              v
   |                       OCR engine บนเครื่อง GPU (นอก Project)
   v                              |
indexer (งานทีม) + projector --> OpenSearch ---> API และเว็บ (งานทีม) ---> ผู้ใช้
                                                  |
                                                  v
                                               ผู้ช่วย AI
```

## ส่วนประกอบ

ส่วนของเรา:

- OpenSearch cluster และสคริปต์ deploy, verify, snapshot, alert ✅ [E-15]
- OCR worker, sampler, OCR Monitor และ parser ที่แยก uid ✅ [E-29] ✅ [E-33]
- ส่วน query ใน API ที่จัดชั้นผลตรงเป๊ะ ผลชื่อใกล้เคียง และผลในเนื้อ ✅ [E-23]
- tool อ่านหน้าเอกสารของผู้ช่วย AI ✅ [E-42]
- ตัวสกัดฟิลด์จากคำฟ้อง ซึ่งเก็บแยกจากข้อมูลหลักและไม่เขียนกลับ ⚠️ [E-56]
- guard hook ✅ [E-11] และด่านตรวจ secret ใน pre-commit ซึ่งเพื่อนร่วมทีมเริ่มไฟล์ไว้ ✅ [E-47]

งานทีม:

- การย้ายไฟล์และ metadata ✅ [E-5]
- API หลัก เว็บ และ contract ✅ [E-6]
- indexer ส่วนใหญ่ ✅ [E-6]

ขนาดฝั่ง OCR worker คือไฟล์ Python 70 ไฟล์ และ test 2,840 ฟังก์ชัน ✅ [E-29] ค่านี้นับจากโค้ด ไม่ได้รัน test

ตั้งแต่ parser แยก uid ตัว worker เปิดไฟล์เองแล้วส่ง file descriptor อ่านอย่างเดียวผ่าน `SCM_RIGHTS` และ unit file กำหนดให้ parser ไม่มี network กับจำกัด memory ที่ 3G ✅ [E-33]

## การ deploy

API และเว็บ deploy ผ่าน GitOps และเป็นงานทีม ⚠️ [E-48] ตั้งแต่ 2026-09-21 การ merge เข้า main ขึ้น prod เอง ⚠️ [E-48]

OCR worker รันเป็น systemd บนเครื่อง storage เอกสารบันทึกไว้ 20 ตัว ⚠️ [E-30] การ deploy ใช้ git tag ⚠️ [E-66] การเปลี่ยน parser ใช้ canary ทีละ instance และบันทึกว่าครบ 20 ตัว ⚠️ [E-34]

OpenSearch deploy ด้วยสคริปต์ที่รันซ้ำได้ ⚠️ [E-16]

การ deploy ของ OCR engine เล่าใน Project [ocr](../ocr/architecture.md) และไม่นับเป็น Our Contribution ของ Project นี้ การ deploy ของ GPU: ไม่พบหลักฐาน การตรวจเพื่อจัดทำ Storybook นี้ไม่ได้เข้าเครื่องนั้น
