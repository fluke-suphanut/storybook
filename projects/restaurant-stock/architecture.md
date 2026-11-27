# Restaurant Stock: สถาปัตยกรรม

As of: 2026-11-02

## ระบบ

Restaurant Stock เป็นเว็บแอป Next.js ที่อ่านและเขียนข้อมูลผ่าน Supabase ตรรกะที่ย้ายสต็อกอยู่ใน Postgres function ส่วนโค้ดฝั่งแอปไม่เขียนตารางตรงเลย และเรียก RPC 39 จุด ✅ [E-12]

เอกสารของ repo วาง invariant 6 ข้อให้ทุก ticket ถือ ⚠️ [E-37] ข้อที่อ่านจากโค้ดได้คือ ledger มี trigger ปฏิเสธการแก้ไข ⚠️ [E-13] ทุกตารางเปิด RLS ✅ [E-11] และคำสั่งย้ายสต็อกรับ idempotency key ⚠️ [E-15]

ส่วนต่อ POS มีแบบใน spec และเอกสาร บนสายหลักมีเฉพาะตาราง `pos_menus` และคำสั่งจับคู่เมนูกับสูตรจาก ticket 06 ✅ [E-6] ยังไม่มี route หรือ migration ที่รับยอดขาย ✅ [E-6]

## ส่วนประกอบ

บนสายหลัก พฤติกรรมของ Ledger, Lot picker และ Command log อ่านจาก SQL เพราะ DB test ไม่ได้รันซ้ำ ✅ [E-25]:

- Web app มี 34 หน้า ✅ [E-6]
- ฐานข้อมูลมี migration 12 ไฟล์, 30 ตาราง และ 38 policy ✅ [E-11]
- Ledger คือ `stock_movements` ที่ปฏิเสธการแก้ไข การแก้ยอดใช้รายการกลับ ⚠️ [E-13]
- Lot picker เรียงตาม FEFO หรือ FIFO ของวัตถุดิบ ข้ามล็อตหมดอายุ ล็อกแถว และถ้าของไม่พอจะล้มทั้งคำสั่งโดยไม่ตัดบางส่วน ⚠️ [E-14]
- Command log เก็บผลของคำสั่ง ส่งซ้ำด้วย input เดิมได้ผลเดิม และ key เดิมกับ input ใหม่ถูกปฏิเสธ ⚠️ [E-15]
- Overview มี KPI แต่ไม่มีข้อมูล POS ✅ [E-35] และ ticket dashboard ยังเปิดอยู่ ⚠️ [E-5]
- Mock data มี 4 site, 26 วัตถุดิบ, 7 สูตร, 78 ล็อต และ 15 scenario ✅ [E-23]

นอกสายหลัก:

- รับสินค้าอยู่บน branch และตรวจนับอยู่ใน branch ที่มีงานยังไม่ commit ✅ [E-7]
- POS มี migration และ test ที่ยังไม่ commit ใน worktree ✅ [E-7]

## การ deploy

ไม่พบหลักฐานว่า deploy จริงหรือมีผู้ใช้จริง ⚠️ [E-38] แผนภาพใน repo เขียนว่า production ใช้ Supabase Cloud และเอกสาร agent ระบุ Supabase remote project ที่ใช้ร่วมกันทุก workspace และ teammate ⚠️ [E-38] การตรวจเพื่อจัดทำ Storybook นี้ไม่ได้เชื่อมต่อ remote จึงไม่ทราบสถานะของมัน ตามชื่อไฟล์ repo ไม่มีไฟล์ตั้งค่า deploy หรือ CI ✅ [E-27] เอกสารที่มีอธิบายการรันบนเครื่อง โดย wrapper ของ Supabase CLI แบ่ง port ต่อ worktree ได้ 80 ช่อง ⚠️ [E-17]
