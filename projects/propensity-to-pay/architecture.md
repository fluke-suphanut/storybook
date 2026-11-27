# Propensity-to-Pay: สถาปัตยกรรม

As of: 2026-11-02

## ระบบ

เอกสารออกแบบวางแพลตฟอร์มเต็ม ตั้งแต่ ingestion, lakehouse, NLP, feature store, training, serving ไปจนถึง decision engine ⚠️ [E-37] สิ่งที่พบใน folder นี้เล็กกว่านั้นมาก คือสคริปต์ Python 11 ไฟล์ ✅ [E-2]

```text
แผนในเอกสาร
คลังข้อมูล (อ่านอย่างเดียว) -> lakehouse -> feature store -> training -> serving -> decision engine

สิ่งที่อยู่ใน folder นี้
ไฟล์ส่งออก -> สคริปต์ dataset -> train/val/test CSV -> ส่งขึ้น training server

ตาม handoff เท่านั้น
training server -> model + calibrator -> call list -> A/B harness
```

ส่วนที่ตรวจใน folder นี้ได้และส่วนที่เป็นแผน:

| ส่วน | สถานะ |
|---|---|
| dataset และ feature | มีโค้ด ✅ [E-12] |
| NLP weak label | มีสคริปต์สร้างชุดข้อมูล ✅ [E-23] ไม่มีโมเดลภาษา ✅ [E-8] |
| training | มีสคริปต์ LightGBM ✅ [E-8] handoff สั่ง XGBoost บน server ⚠️ [E-9] |
| assignment | มี demo ✅ [E-24] |
| calibration, decision engine, batch scoring, A/B | ไม่พบโค้ดใน folder นี้ ✅ [E-7] |
| orchestration, tracking, serving API | ไม่พบโค้ด ✅ [E-8] |

## ส่วนประกอบ

folder ใต้ package มี 5 จาก 8 ตามโครงที่วางไว้ และไม่มี tests ✅ [E-6]

- ingestion แปลงผล query เป็น CSV ⚠️ [E-47] และแบ่ง id เป็นก้อนสำหรับ query ✅ [E-32]
- dataset builder มี 5 ไฟล์ และแบ่ง train/val/test ด้วย hash ของ id ✅ [E-33]
- schema รุ่น production มี categorical 9, numeric 16, engineered 2 รวม feature 27 ตัว และเมื่อรวม id กับ label ไฟล์ CSV มี 29 คอลัมน์ ✅ [E-15] handoff เขียนว่า 28 feature ซึ่งไม่ตรงกับโค้ด ⚠️ [E-16]
- NLP ติด weak label 12 คลาสจาก keyword และฟิลด์โครงสร้าง โดย mask ข้อมูล 3 ชนิดก่อน ✅ [E-23]
- assignment demo จับคู่ 300 บัญชีกับพนักงาน 30 คน คนละ 10 บัญชี ด้วย Hungarian ✅ [E-24]

## การ deploy

ไม่พบหลักฐานว่า deploy ขึ้น production

handoff สั่งให้ train บน training server แยกต่างหาก ⚠️ [E-41] สรุปผลงานที่ agent เขียนจากการสำรวจ server เมื่อ 2026-06-30 ระบุ training server เป็น DGX B200 ⚠️ [E-45] การตั้งค่า server และไฟล์ผลบนเครื่องนั้น: ไม่พบหลักฐาน

เอกสารขัดกันเรื่อง hardware โดย handoff สั่งใช้ GPU แต่ pitch และ requirements ระบุ CPU ⚠️ [E-9] สรุปผลงานระบุ XGBoost บน GPU แต่ไม่มี run log ให้ตัดสิน ⚠️ [E-45]

การต่อเข้าระบบโทรจริงอยู่นอกขอบเขตของงาน pilot ⚠️ [E-27]
