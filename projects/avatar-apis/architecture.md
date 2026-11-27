# Avatar APIs: สถาปัตยกรรม

As of: 2026-11-02

## ระบบ

บนเครื่องนี้มี API 2 ชุดแยก folder กัน ✅ [E-5] ทั้งสองชุดรับใบหน้าและเสียง แล้วเรียก script ของโมเดลต้นทางผ่าน subprocess ⚠️ [E-7] ⚠️ [E-9]

ความต่างหลักอยู่ที่การรอผล `wav2lip-api` ส่งงานเข้า queue แล้วให้ worker ทำ ⚠️ [E-7] ส่วน `sadtalker-mac` รันใน request เดียวจนจบ ⚠️ [E-9]

```text
wav2lip-api:   client -> FastAPI -> RQ/Redis -> worker -> Wav2Lip inference.py
sadtalker-mac: client -> FastAPI -> SadTalker inference.py --cpu
```

## ส่วนประกอบ

`wav2lip-api` มี Python 1150 บรรทัดและ 6 route ✅ [E-5]:

- API สร้าง job ดูสถานะ และดูผล ⚠️ [E-7]
- worker แปลงรูปเป็นวิดีโอ และแปลงเสียงเป็น WAV 16 kHz ก่อนเรียกโมเดล ⚠️ [E-7]
- SQLAlchemy เก็บสถานะ job และค่าตั้งต้นเป็น SQLite ⚠️ [E-7]
- ค่าตั้งต้นของ worker คือ timeout 600 วินาที ⚠️ [E-7]

`sadtalker-mac` มี Python ใน `app` 1342 บรรทัดและ 12 route ✅ [E-5]:

- `POST /jobs/generate` บันทึก input แยกราย job และคืนลิงก์ดาวน์โหลดวิดีโอ ⚠️ [E-9]
- service สั่งงานด้วย `--cpu` และเขียน stdout กับ stderr ลง log ของ job ⚠️ [E-9]
- การตัดเสียงทำก่อนส่งเข้าโมเดล ⚠️ [E-9]
- metadata ของ job เก็บเป็น JSON ราย folder ✅ [E-10]

folder `services` และ `worker` ชั้นบนสุดมี 779 บรรทัด ✅ [E-5] แต่ `app` ไม่ได้ import ✅ [E-5] จึงเป็นโค้ดรุ่นแรกที่ค้างอยู่ ⚠️ [E-9]

MuseTalk-API และ Rhubarb-API: ไม่พบหลักฐาน ในโค้ดบนเครื่องนี้ ✅ [E-17] คำบรรยายในบทสรุปผลงานเป็นเบาะแสเท่านั้น ⚠️ [E-16]

## การ deploy

ไม่พบหลักฐานการ deploy บนเครื่องนี้ ไม่มีไฟล์ Docker ✅ [E-5]

`wav2lip-api` ตั้งค่าตั้งต้นเป็น GPU ⚠️ [E-7] และ folder นี้ไม่มี `runtime`, `third_party` หรือฐานข้อมูล ✅ [E-8] จึงไม่พบหลักฐานว่ารันจาก folder นี้

`sadtalker-mac` รันบน Mac ด้วย CPU ⚠️ [E-9] และมีผลการรันจริง ✅ [E-10]

การ deploy บน server: ไม่พบหลักฐาน เพราะการตรวจเพื่อจัดทำ Storybook นี้ใช้หลักฐานฝั่ง Mac เท่านั้น ⚠️ [E-16]
