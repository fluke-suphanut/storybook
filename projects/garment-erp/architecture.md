# Garment ERP: สถาปัตยกรรม

As of: 2026-11-03

## ระบบ

เว็บเป็น Nuxt 3 ที่ build เป็นไฟล์ static ด้วย `npm run generate` ✅ [E-12] และเรียก API ด้วย axios ✅ [E-11] API เป็น AdonisJS 5 ที่เข้าถึง PostgreSQL ผ่าน Prisma ✅ [E-11]

```text
browser -> เว็บ Nuxt (static) -> API AdonisJS -> Prisma -> PostgreSQL
                                     |-> Airtable
                                     |-> ระบบบัญชีภายนอก
```

API มี Airtable client ใน dependency ✅ [E-11] การเชื่อมระบบบัญชีภายนอกอ่านจากชื่อ branch และ commit message เท่านั้น ⚠️ [E-15]

บรรทัดที่เหลือใต้ชื่อเจ้าของงานอยู่ฝั่งเว็บทั้งหมด ✅ [E-6] ✅ [E-7] ฝั่ง API มีเพียง commit ที่เจ้าของงานเป็น co-author ✅ [E-18]

## ส่วนประกอบ

- เว็บ: หน้าใต้ `pages/` แบ่งเป็น accounts, product, production, project, purchases, sales, settings และ store ✅ [E-15]
- module ที่มีบรรทัดใต้ชื่อเจ้าของงาน: ใบรับสินค้าใต้ purchases, เบิกจ่ายวัตถุดิบและ stock ของสินค้าใต้ store, สิทธิ์ผู้ใช้ใต้ settings ✅ [E-6]
- API: controller, model และ route ของ AdonisJS กับ Prisma schema 71 model ✅ [E-12]
- test: API มี test ฟังก์ชัน 1 ไฟล์ ✅ [E-14] เว็บไม่มีไฟล์ test ✅ [E-14]

## การ deploy

ทั้งสอง repo มี workflow ของ GitHub Actions ที่ทำงานเมื่อ push tag ✅ [E-12] เว็บ build แล้วส่งไฟล์ด้วย SFTP ⚠️ [E-12] API ส่งไฟล์ด้วย SFTP แล้วสั่ง build และ reload pm2 ผ่าน SSH และ config ของ pm2 กำหนดแบบ cluster ⚠️ [E-12]

workflow เป็นงานทีม ไม่มี commit ของเจ้าของงานใน `.github` ของทั้งสอง repo ✅ [E-12]

ตำแหน่ง host, URL, ชื่อ organization และค่าใน `.env` ไม่แสดงใน Public Layer
