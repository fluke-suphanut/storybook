# Garment ERP

As of: 2026-11-04

เอกสารชุดนี้: [เรื่องเล่า](story.md), [สถาปัตยกรรม](architecture.md), [การตัดสินใจ](decisions.md), [ผลลัพธ์](results.md), [บทเรียน](lessons.md)

## ปัญหา

Garment ERP เป็นระบบ ERP บนเว็บ แยกเป็น repo ของ API และ repo ของเว็บ ✅ [E-11] เว็บมีเมนูงานขาย จัดซื้อ คลัง การผลิต บัญชี และตั้งค่าระบบ เช่น spec sheet, ใบขอซื้อ, ใบรับสินค้า, เบิกจ่ายวัตถุดิบ และ work order ✅ [E-15] ผู้ใช้เป็นโรงงานผลิตเสื้อ ซึ่งอนุมานจากชื่อ module งานตัดเย็บและชื่อ organization บน GitHub ⚠️ [E-15]

ปัญหาทางธุรกิจที่ระบบตั้งใจแก้: ไม่พบหลักฐาน เพราะ repo ไม่มีเอกสารนอกจาก README ตั้งต้นของ Nuxt ✅ [E-17]

## บทบาท

ตำแหน่ง: นักศึกษาฝึกงาน ตามที่เจ้าของงานแจ้ง ⚠️ [E-20]

repo ทั้งสองเริ่มก่อนเจ้าของงานเข้ามา API เริ่ม 2023-08-02 และเว็บเริ่ม 2023-08-17 ✅ [E-3] commit ของเจ้าของงานอยู่ระหว่าง 2024-04-29 ถึง 2024-06-19 ✅ [E-3]

งานส่งเข้าทีมผ่าน PR ที่ GitHub squash ลง branch `FEATURE` ✅ [E-4] commit ที่ squash มี git identity ชุดที่สองเป็นผู้เขียน ✅ [E-4] เจ้าของงานยืนยันว่าบัญชี GitHub นี้เป็นของตน ⚠️ [E-20] ซึ่งสอดคล้องกับชื่อ branch, fork ของ repo เว็บ และไฟล์ที่ตรงกันกับ commit จากเครื่อง ⚠️ [E-2]

squash ทำให้แยกผู้เขียนรายบรรทัดไม่ได้ commit ที่เจ้าของงานเป็นผู้เขียน 5 ตัวมี `Co-authored-by` ของเพื่อนร่วมทีมคนหนึ่ง ✅ [E-4] ซึ่งเอกสารนี้เรียกว่า dev หลัก เพราะมีบรรทัดที่เหลือมากที่สุดในทั้งสอง repo ✅ [E-6] ✅ [E-7] ในทางกลับกัน เจ้าของงานเป็น `Co-authored-by` ใน commit ของคนอื่นบน `FEATURE` 5 ตัวฝั่งเว็บและ 1 ตัวฝั่ง API ✅ [E-18] บรรทัดใน commit กลุ่มนี้ blame ไปที่ผู้เขียนหลักของ commit ✅ [E-18]

จำนวนด้านล่างเป็นกิจกรรม ไม่ใช่ผลงาน นับทุก branch และ remote ไม่รวม merge commit และ stash เจ้าของงานมี 29 จาก 807 commit ในเว็บ และ 4 จาก 622 commit ใน API ✅ [E-1] แต่ละ repo มี git identity 25 ชุด ✅ [E-1]

บรรทัดที่เหลือนับด้วย `git blame -w` บน `FEATURE` ฝั่งเว็บนับไฟล์ `.vue` และ `.ts` ไม่รวม build output จาก 74,223 บรรทัด 3.9% อยู่ใต้ชื่อเจ้าของงาน และ 74.3% อยู่ใต้ชื่อ dev หลัก ✅ [E-6] ฝั่ง API ไม่มีบรรทัดใต้ชื่อเจ้าของงานใน 35,968 บรรทัดของไฟล์ `.ts` และใน Prisma schema ✅ [E-7] บน `main` ของทั้งสอง repo ไม่มี commit ของเจ้าของงาน ✅ [E-5]

## Our Contribution

งานที่เจ้าของงานเป็นผู้เขียนของ commit และอยู่บน `FEATURE` ฝั่งเว็บ:

- เริ่ม module ใบรับสินค้า (Goods Receive) ด้วย commit squash 25 ไฟล์ 2,275 บรรทัดเมื่อ 2024-05-27 ✅ [E-8] หลังจากนั้นเจ้าของงานกับเพื่อนร่วมทีมอีกคนทำต่อใน branch แยกตามวันถึง 2024-05-31 ✅ [E-8] งานช่วงนี้เข้า `FEATURE` เป็น squash 3 ตัวใต้ชื่อเพื่อนร่วมทีม โดยมีเจ้าของงานเป็น `Co-authored-by` ✅ [E-18] บน `FEATURE` ยังเหลือบรรทัดใต้ชื่อเจ้าของงานใน module นี้ 1,707 บรรทัด รวม type และ column template ✅ [E-6]
- UI หน้าเบิกจ่ายวัตถุดิบ (Material Delivery) 15 ไฟล์ 977 บรรทัด เมื่อ 2024-05-01 ✅ [E-9] ยังเหลือ 448 บรรทัด ✅ [E-6] API ของ module นี้เป็นงานของ dev หลักและเพื่อนร่วมทีม ✅ [E-14] โดยเจ้าของงานเป็น `Co-authored-by` ใน 1 commit ✅ [E-18]
- สร้างและแก้ stock จากหน้าสินค้า รวม lot สำรอง ใน 3 commit squash ระหว่าง 2024-06-05 ถึง 2024-06-19 ✅ [E-9] ยังเหลือ 432 บรรทัด ✅ [E-6]
- ปุ่มเลือกสิทธิ์ทั้งหมดในหน้าตั้งค่าผู้ใช้ รวมการแก้ modal แก้ไขผู้ใช้และ label สิทธิ์ที่กดไม่ได้ ✅ [E-9]
- สถานะ `isProcessing` บนปุ่มบันทึกใน 35 ไฟล์ ✅ [E-9] dev หลักเป็น committer ของ commit นี้ ✅ [E-16] จุดประสงค์ว่าเพื่อกันกดซ้ำอ่านจากโค้ด ไม่มีเอกสารยืนยัน ⚠️ [E-9]
- ลบผังบัญชีออกจากหน้าลูกค้า ทั้งเว็บและ API ✅ [E-9]
- ใน 4 commit squash ที่เจ้าของงานเป็นผู้เขียน คือใบรับสินค้า, เบิกจ่ายวัตถุดิบ และ stock สองครั้ง โค้ดฝั่งเว็บเรียก API ของ backend ผ่าน `useApiFetch` 28 จุด โดย 17 จุดอยู่ในใบรับสินค้า ✅ [E-21] และตรวจ form ด้วย Vuelidate ใน 3 ไฟล์ ซึ่ง 2 ไฟล์อยู่ในใบรับสินค้า ✅ [E-21] commit ใบรับสินค้าและเบิกจ่ายวัตถุดิบมี dev หลักเป็น co-author ✅ [E-4]

commit ในเครื่อง 13 ตัว แบ่งเป็นเว็บ 12 และ API 1 ไม่อยู่บน remote ref ใด ✅ [E-5] 4 ตัวในนั้นเป็นงานใบรับสินค้าหลัง squash แรก และอยู่บน branch เดียวกับ squash ของเพื่อนร่วมทีมที่มีเจ้าของงานเป็น co-author ✅ [E-18] จึงอนุมานว่าเนื้องานเข้า `FEATURE` ทางนั้น ⚠️ [E-18]

งานทีมที่ไม่เคลม: โครงของระบบ, API, Prisma schema 71 model และ workflow deploy ✅ [E-12] dev หลักมีบรรทัดที่เหลือ 74.3% ของเว็บและ 85.9% ของ API ✅ [E-6] ✅ [E-7]

## การใช้ AI agent

AI agent ลงมือส่วนใด: ไม่พบหลักฐาน ไม่พบข้อความที่อ้างถึง Claude, Copilot, ChatGPT, OpenAI หรือ Cursor ใน commit message ของทั้งสอง repo ✅ [E-10] `Co-authored-by` ที่พบเป็นของคนในทีมทั้งหมด ✅ [E-18] ไม่พบ transcript ของ agent สำหรับช่วงนี้ ⚠️ [E-10] ข้อนี้ไม่ได้พิสูจน์ว่าไม่ได้ใช้ AI เพราะเครื่องมือเติมโค้ดไม่ทิ้ง trailer ไว้ใน commit

## ผลลัพธ์เด่น

- commit ของเจ้าของงาน 10 ตัวขึ้น `FEATURE` ของเว็บ ✅ [E-5] และ 7 ตัวอยู่ใน release tag ✅ [E-13] workflow ของ repo deploy เมื่อ push tag ✅ [E-12] จึงอนุมานว่างานกลุ่มนี้เข้า build ที่ deploy ⚠️ [E-13] การตรวจเพื่อจัดทำ Storybook นี้ไม่ได้เปิด GitHub Actions
- module ใบรับสินค้าที่เจ้าของงานเริ่มยังอยู่บน `FEATURE` และงานต่อจากนั้นเข้า `FEATURE` โดยมีเจ้าของงานเป็น co-author ✅ [E-18]

ไม่พบหลักฐานของตัวเลขทางธุรกิจหรือจำนวนผู้ใช้ รายละเอียดอยู่ใน [results.md](results.md)

## สถานะ

- งานจบแล้ว commit ล่าสุดของเจ้าของงานคือ 2024-06-19 และ commit ล่าสุดของ repo คือ 2024-06-21 ✅ [E-3]
- clone ในเครื่อง fetch ล่าสุดเมื่อ 2024-06-21 สำหรับเว็บ และ 2024-07-07 สำหรับ API ✅ [E-13] สถานะหลังจากนั้นไม่พบหลักฐาน
- 3 commit เรื่อง stock ยังไม่อยู่ใน tag ใดของ clone นี้ ✅ [E-13]
- การใช้งานจริง: ไม่พบหลักฐาน
- สถานะฟีเจอร์ของเจ้าของงาน: เจ้าของงานแจ้งว่าอยู่ในขั้นทดสอบภายในทีม ⚠️ [E-22]
- ภาพจำลองหน้าจอใน `demo/` ยังไม่มีสำหรับ Project นี้

## Tech stack

Web: Nuxt 3, Vue 3, TypeScript 5, Pinia, Tailwind กับ daisyUI, jsPDF และ pdfmake ✅ [E-11]

API: AdonisJS 5, TypeScript 4.6, Prisma 5, PostgreSQL, Airtable client ✅ [E-11]

Deploy: GitHub Actions ส่งไฟล์ด้วย SFTP เมื่อ push tag และ API รันด้วย pm2 แบบ cluster ⚠️ [E-12]

## English summary

Garment ERP is a team-built web ERP with a Nuxt front end and an AdonisJS and Prisma API, and both repos started months before the owner joined ✅ [E-3] as an intern. ⚠️ [E-20]
The owner's commits span 2024-04-29 to 2024-06-19 and come to 29 of 807 web commits and 4 of 622 API commits. ✅ [E-1]
On the shared `FEATURE` branch, 3.9% of surviving web lines and none of the API lines blame to the owner, ✅ [E-6] but squash merges hide part of the work: the owner is a co-author on 5 web commits and 1 API commit under other names. ✅ [E-18]
The owner started Goods Receive, built the Material Delivery screens and stock editing on the product page, and added a select-all permission control. ✅ [E-9]
No AI tool appears in either repo's commit messages, ✅ [E-10] and no evidence of business outcomes or real use was found; the owner reports that their features were in internal team testing. ⚠️ [E-22]
