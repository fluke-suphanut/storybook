# ระบบตัดเบอร์โทร (Number Extraction)

As of: 2026-11-02

เอกสารชุดนี้: [เรื่องเล่า](story.md), [สถาปัตยกรรม](architecture.md), [การตัดสินใจ](decisions.md), [ผลลัพธ์](results.md), [บทเรียน](lessons.md)

## ปัญหา

ระบบนี้ตัดเบอร์โทรจากบันทึกผลการติดตามหนี้ขององค์กร ตรวจซ้ำกับตารางเบอร์เดิม ให้ QC อนุมัติ แล้วเขียนกลับตารางเบอร์ที่ระบบ SMS และ autodial ใช้ ⚠️ [E-1]

ปัญหาหลักคือปริมาณ เอกสารที่ตรวจกับฐานจริงเมื่อ 2026-07-24 ประมาณว่ามีบันทึกผล 500,000-1,000,000 แถวต่อวัน และเบอร์ใหม่ 100,000-200,000 เบอร์ต่อวัน ⚠️ [E-20] ตัวเลขเบอร์ใหม่มาจากการขยายผลตัวอย่าง 20,000-30,000 แถวของพอร์ตเดียว ⚠️ [E-19] QC จึงกดอนุมัติทีละเบอร์ไม่ทัน ปัญหาที่สองคือเบอร์ใหม่ส่วนใหญ่เป็นของบุคคลที่สาม เช่น ผู้ค้ำหรือที่ทำงาน ซึ่งใช้ยิง SMS หาลูกหนี้ไม่ได้ ⚠️ [E-52]

## บทบาท

ตำแหน่ง: AI Engineer ⚠️ [E-63]

memory ของ session บันทึกว่าเป็นงานคนเดียวและไม่มี deadline ⚠️ [E-10] branch พัฒนามี 97 commit ที่ใช้ชื่อเจ้าของงานทั้งหมด ✅ [E-2] จากทุก ref มี 129 commit โดย 115 ใช้ชื่อเจ้าของงาน 12 ใช้ mailbox กลางที่ยืนยันตัวผู้เขียนไม่ได้ และอีก 2 ใช้ชื่ออื่น ✅ [E-3] ตัวเลขเหล่านี้เป็นกิจกรรม ไม่ใช่ผลงาน

## Our Contribution

งานที่พิสูจน์จากโค้ดและ git:

- แอป Next.js เดียวที่เขียนใหม่ต่อจาก prototype ที่ยังไม่ขึ้น production ⚠️ [E-10] ส่วน prototype ยังค้างอยู่ใน repo ✅ [E-17] แอปมี test 302 รายการที่รันผ่านซ้ำ ✅ [E-12]
- gate การเขียนกลับตาราง production โดยมีค่าเริ่มต้นเป็น dry_run และแอปมีคำสั่ง INSERT ต่อ SQL Server จุดเดียว ส่วน prototype ที่ค้างใน repo มีอีกจุด ✅ [E-34]
- การคัดเบอร์บุคคลที่สามออกจาก export และ push ✅ [E-36]
- export ที่ตรวจ role จำกัดอัตรา และเขียน audit log ✅ [E-38]
- classifier สามชั้นสำหรับ auto-approve ✅ [E-39] flag มีค่าเริ่มต้นเป็นปิด ✅ [E-35] สถานะจริงบนแพลตฟอร์มไม่พบหลักฐาน
- การรับข้อมูลจากทุกพอร์ตที่เปิดใช้ ในสองจังหวะ ✅ [E-54]

งานที่ไม่เคลม ฐานข้อมูลต้นทาง, SSO proxy และแพลตฟอร์ม deploy เป็นของทีมอื่น ⚠️ [E-59] บน GitLab มี 4 commit ใช้ชื่อเพื่อนร่วมงาน ✅ [E-31] และ commit หลังงานของเจ้าของงานแก้เฉพาะ Dockerfile กับ manifest ✅ [E-33] รวมถึง commit ที่ระบุว่า rebuild เพื่อ patch Node เมื่อ 2026-11-01 ⚠️ [E-62]

## การใช้ AI agent

AI agent ลงมือเขียนโค้ด เอกสาร และ test ทั้ง 97 commit ของ branch พัฒนามี trailer ของ Claude ✅ [E-5] แต่กฎของ repo สั่งให้ทุก commit ใส่ trailer ตัวเลขนี้จึงบอกสัดส่วนงานไม่ได้ ⚠️ [E-6] repo มี agent definition 7 บทบาท และ branch จาก agent worktree 16 branch ✅ [E-7]

เจ้าของงานตอบการซักถาม requirement เพื่อกำหนด scope ⚠️ [E-10] และรัน push เพื่อ deploy เอง เพราะ agent ทำขั้นนี้ไม่ได้ ⚠️ [E-11] การเลือก use-case เป็นเบอร์ลูกหนี้ถูกบันทึกไว้โดยไม่ระบุผู้ตัดสินใจ ⚠️ [E-57]

หลักฐานจุดนี้มีข้อจำกัดชัดเจน transcript ไม่เหลือ และ prompt index ไม่มีข้อความสั่งงานจาก repo นี้ มีเพียงไฟล์ memory 4 ไฟล์ ✅ [E-9] ADR 5 จาก 6 ฉบับระบุ agent ในช่องผู้ตัดสินใจ โดย 4 ฉบับมาจาก task เขียนเอกสารปิดงาน และ 1 ฉบับระบุว่าตามคำสั่งเจ้าของระบบ ⚠️ [E-8] จึงแยกไม่ได้ว่าการตัดสินใจแต่ละข้อมาจากเจ้าของงาน หรือ agent เสนอแล้วเจ้าของงานรับ

## ผลลัพธ์เด่น

- test 302 จาก 302 ผ่านที่ tip ของ clone ในเครื่อง ✅ [E-12] และ TypeScript compile ผ่าน ✅ [E-13]
- การตรวจฐานจริงก่อนเขียนระบบเปลี่ยนแผนเรื่องปริมาณ cursor และการใช้เบอร์ ⚠️ [E-52]
- pipeline deploy ล่าสุดสำเร็จเมื่อ 2026-11-01 จาก commit ของเพื่อนร่วมงาน ✅ [E-32] แต่ pipeline ไม่รอ rollout จึงไม่ใช่หลักฐานว่าระบบรัน ✅ [E-64]
- บันทึกล่าสุดของเจ้าของงานเมื่อ 2026-07-27 บอกว่า cron อ่านครบทั้งสี่พอร์ต และยังเป็น dry_run ⚠️ [E-30]

ผลต่อธุรกิจ เช่น จำนวนเบอร์ที่เขียนกลับจริงหรือเวลาที่ QC ประหยัดได้ ไม่พบหลักฐาน

## สถานะ

- ระบบเคยขึ้นแพลตฟอร์มภายในตามบันทึกเมื่อ 2026-07-25 ⚠️ [E-30] สภาพการทำงานหลัง 2026-07-27: ไม่พบหลักฐาน ⚠️ [E-30] และการตรวจเพื่อจัดทำ Storybook นี้ไม่ได้เข้าฐาน production
- commit ล่าสุดบน GitLab ต่างจากงานของเจ้าของงานเมื่อ 2026-07-27 เฉพาะ Dockerfile กับ manifest ✅ [E-33]
- task behind-proxy smoke, dry-run observation และ go-live ยังไม่ปิดตามไฟล์ task ⚠️ [E-41]
- checklist พร้อมขึ้น production tick แล้ว 4 จาก 32 ข้อ ⚠️ [E-42] แต่เอกสารนี้ไม่ได้อัปเดตหลัง deploy จึงอาจต่ำกว่าสภาพจริง

## Tech stack

Application: Next.js 15, React 19, TypeScript 5, Prisma 6, mssql 11, node-cron 3, Recharts 2, exceljs 4 ✅ [E-46]

ทดสอบ: Vitest 2 ✅ [E-46]

ข้อมูล: Supabase PostgreSQL 15 และ Microsoft SQL Server ⚠️ [E-56]

Deploy: Docker ✅ [E-46] Kubernetes ✅ [E-47] และ GitLab CI ✅ [E-58]

## English summary

Number Extraction pulls new phone numbers out of the company's debt-collection notes, removes duplicates, and sends the rest to human QC before they can reach SMS and autodial lists. ⚠️ [E-1]
It is one Next.js app with 302 passing tests ✅ [E-12], every commit on its development branch carries a Claude trailer ✅ [E-5], and the earlier prototype is still in the repo. ✅ [E-17]
Writes to the production table stay behind a gate that defaults to dry run ✅ [E-34], and third-party numbers are blocked from export and push. ✅ [E-36]
The last recorded state is July 2026, with dry run on and no evidence of numbers written back or of business impact. ⚠️ [E-30]
