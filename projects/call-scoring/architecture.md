# Call Scoring: สถาปัตยกรรม

As of: 2026-11-02

## ระบบ

ระบบเป็นงานทีม เอกสารนี้เล่าโดยย่อและระบุส่วนที่เป็น Our Contribution

```text
ระบบบันทึกเสียง -> fetch queue -> ASR -> job monitor -> evaluation queue -> alert queue -> หน้าเว็บ QA
                                   n8n เป็นตัวเรียกงานตามเวลาและตรวจสุขภาพ
```

n8n เป็นผู้เรียก ingestion, recovery และการตรวจตามเวลา ไม่ใช่โค้ดใน repo ⚠️ [E-22] pipeline ที่ทำงานจริงตามเอกสารเป็น Node ล้วน ⚠️ [E-46] โค้ด Python queue-worker ยังอยู่ใน repo และชี้ไปคนละฐานข้อมูล ✅ [E-45]

เอกสารบางฉบับใน repo ยังบอกว่ามีสอง pipeline และใช้ SQL Server เป็น app DB ซึ่งเก่ากว่าระบบปัจจุบัน ⚠️ [E-46]

## ส่วนประกอบ

Our Contribution:

- ชั้น auth ของ route ✅ [E-12] และการแนบ token จาก frontend ⚠️ [E-13]
- โมดูลคะแนนกลาง ✅ [E-14]
- การคุมอัตราและจำกัดการส่งงานเข้า ASR ✅ [E-19]
- โมดูลตัดสินสุขภาพที่แยกเป็น pure function ได้แก่ canary, SLO และ scoreboard ✅ [E-7]
- การจำกัดงบ retry ของการประเมิน ✅ [E-26]
- พื้นที่ตรวจไฟล์เสียงอัปโหลด ส่วนแรก ✅ [E-51]

งานทีม:

- โค้ด backend และ frontend ส่วนใหญ่ ✅ [E-5]
- การประเมินสามโมเดล, alert SLM และการดึงสายจากระบบโทรศัพท์ ✅ [E-6]

ขนาดระบบปัจจุบันมี 17 Prisma model ✅ [E-42]

Alarm แบ่งเป็นสองระดับ ระดับแรกปลุกคนได้และมีสามการตรวจแยก workflow กัน ระดับที่สองเป็นรายงานรายเช้าที่ไม่ปลุกใคร ⚠️ [E-22]

## การ deploy

`.gitlab-ci.yml` ของ frontend กำหนดให้ build ครั้งเดียวแล้ว promote image ผ่าน GitOps ✅ [E-50] ระบบนี้เป็นงานทีม

Backend ตามเอกสาร deploy ด้วยมือ ⚠️ [E-52] CI ของ backend มีเฉพาะ SAST ไม่มี build, test หรือ deploy ✅ [E-33]

เอกสารสำรวจ 2026-09-03 ระบุว่า model service ของ QC รันบน DGX B200 ด้วย vLLM ⚠️ [E-64] และโมเดลเป็นของเพื่อนร่วมทีม ⚠️ [E-53] รายละเอียดการ deploy ของ ASR และ LLM บน node นั้น: ไม่พบหลักฐาน การตรวจเพื่อจัดทำ Storybook นี้ไม่ได้เข้า node นั้น
