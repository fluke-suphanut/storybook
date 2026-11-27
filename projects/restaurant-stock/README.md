# Restaurant Stock

As of: 2026-11-02

เอกสารชุดนี้: [เรื่องเล่า](story.md), [สถาปัตยกรรม](architecture.md), [การตัดสินใจ](decisions.md), [ผลลัพธ์](results.md), [บทเรียน](lessons.md)

## ปัญหา

Restaurant Stock เป็นเว็บแอปจัดการสต็อกวัตถุดิบของร้านอาหารหลายสาขาที่มีคลังกลางแห่งเดียว spec ตั้งเป้าให้ยอดคงเหลือตรวจย้อนกลับได้ และรับยอดขายจาก POS โดยไม่หักซ้ำ ⚠️ [E-10]

ข้อมูลที่ใช้เดโมเป็น mock ⚠️ [E-8] และไม่พบหลักฐานว่ามีร้านจริงใช้งาน spec ยังเป็น draft และมีข้อรอยืนยันทางธุรกิจ 6 ข้อ ⚠️ [E-10]

## บทบาท

งานนี้เป็นโปรเจกต์ส่วนตัว ⚠️ [E-43] commit 43 จาก 43 ใช้ git identity ของเจ้าของงาน ✅ [E-1] ตัวเลขนี้เป็นกิจกรรม ไม่ใช่ผลงาน และ git identity ไม่พิสูจน์ผู้เขียน เพราะ 33 จาก 43 commit มี trailer ของ Claude ✅ [E-2] เอกสาร agent ของ repo พูดถึง teammate โดยไม่ระบุชื่อ จึงสรุปไม่ได้ว่าเจ้าของงานทำคนเดียว ⚠️ [E-39]

ตำแหน่งหรือผู้ว่าจ้าง: ไม่พบหลักฐาน ADR อ้างถึง product owner ที่ขอเปลี่ยนหน้าตาหลังเดโมแรกโดยไม่ระบุว่าเป็นใคร ⚠️ [E-9] ข้อความเวลา 14:58 แสดงว่าเจ้าของงานเป็นผู้สั่งเรื่องนี้ จึงอนุมานว่าเป็นคนเดียวกัน ⚠️ [E-42]

## Our Contribution

ไม่พบ git identity อื่นใน repo ✅ [E-1] แต่ git แยกไม่ได้ว่าใครลงมือแต่ละส่วน ⚠️ [E-39] ส่วนที่รวมอยู่ในสายหลักแล้วคือ 8 จาก 15 ticket ✅ [E-6] พฤติกรรมในรายการด้านล่างอ่านจาก SQL และ script เพราะ DB test ไม่ได้รันซ้ำ ✅ [E-25]:

- ledger สต็อกแบบเพิ่มอย่างเดียว พร้อม trigger ที่ปฏิเสธ update, delete และ truncate ⚠️ [E-13]
- ตัวตัดล็อตตาม FEFO หรือ FIFO ต่อวัตถุดิบ ที่ข้ามล็อตหมดอายุและล็อกแถวก่อนตัด ⚠️ [E-14]
- idempotency ของคำสั่งที่ย้ายสต็อก โดยส่งซ้ำด้วย input เดิมแล้วได้ผลเดิม ⚠️ [E-15]
- เปิด RLS ครบ 30 จาก 30 ตาราง และมี 38 policy นับจาก text ของ migration ✅ [E-11] ตัวเลขนี้นับการเปิด RLS ไม่ได้วัดขอบเขตของแต่ละ policy
- กติกาแยกหน้าที่ของ PO ที่ห้ามผู้สร้าง ผู้แก้ล่าสุด และผู้ส่ง อนุมัติ PO นั้น เมื่อเปิดกติกานี้ ⚠️ [E-16]
- งานตั้งค่าให้ agent ทำหลาย ticket ขนานกันได้ โดย wrapper แบ่ง port ของ Supabase local ต่อ worktree ⚠️ [E-17]

spec ตั้งการรับยอดขายจาก POS เป็นเกณฑ์ความสำเร็จ ⚠️ [E-10] แต่การรับยอดขายและตัดสต็อกตามสูตรยังไม่อยู่ในสายหลัก ✅ [E-6]

## การใช้ AI agent

commit ที่ไม่ใช่ merge มี trailer ของ Claude Opus 5.5 จำนวน 31 จาก 33 ✅ [E-2] trailer บอกว่า AI agent ร่วมทำ commit นั้น แต่ไม่บอกสัดส่วนของงาน งานในวันนั้นแยกเป็น worktree ของ agent อย่างน้อย 6 ชุด ✅ [E-4]

repo มี reviewer agent 3 ตัวสำหรับ ledger, สิทธิ์ และ design ขั้นตอน ticket 7 ขั้น และ hook 4 ตัว ✅ [E-18] โค้ดของ hook หนึ่งถามก่อนเขียน Supabase remote และอีกตัวห้ามแก้ migration ที่อยู่บนสายหลักแล้ว ⚠️ [E-40]

Claude Code เก็บข้อความสั่งงานของ Project นี้ไว้ 32 รายการ เป็นข้อความที่ไม่ใช่ slash command 24 รายการ แต่ไม่เหลือ transcript เต็ม ✅ [E-29] ข้อความเหล่านี้แสดงว่าเจ้าของงานสั่งแตก ticket, สั่งทำขนาน, สั่งลดขอบเขตให้ทันนำเสนอ และกำหนดทิศทาง design โดยรับตัวเลือกที่ agent แนะนำในรอบคำถาม ⚠️ [E-42] ข้อความไม่พูดถึงรายละเอียดของ schema และ SQL ⚠️ [E-42] ส่วนนี้จึงมาจาก spec หรือ agent และแยกกันไม่ได้ ไม่พบหลักฐานการตรวจโค้ดรายจุดของเจ้าของงาน

## ผลลัพธ์เด่น

- commit ทั้งหมดอยู่ในวันเดียว ระหว่าง 11:40 ถึง 15:36 ของ 2026-09-24 ✅ [E-1] เวลานี้ไม่รวมงานเตรียม spec ก่อน commit แรก ซึ่งไม่พบหลักฐาน
- รันซ้ำบนสำเนาชั่วคราว unit test ผ่าน 80 จาก 80 ✅ [E-22] typecheck และ lint ผ่าน ✅ [E-23]
- commit 3 รายการใช้ชื่อ address review findings ก่อน merge ของ ticket นั้น ✅ [E-19] ข้อความ commit บอกว่ามาจาก review ⚠️ [E-20] เช่น branch manager อ่านราคา PO ผ่าน audit log ได้ ซึ่งแก้แล้ว ⚠️ [E-20]

DB test, pgTAP และ e2e ไม่ได้รันซ้ำ ตัวเลขของกลุ่มนี้เป็นค่าจากเอกสาร รายละเอียดอยู่ใน [results.md](results.md)

## สถานะ

- ต้นแบบ MVP ที่ทำไม่ครบ ticket ปิด 8 ใบและเปิด 7 ใบ ⚠️ [E-5] ซึ่งตรงกับโค้ดบนสายหลัก ✅ [E-6]
- งานรับสินค้า, POS และตรวจนับค้างอยู่ใน worktree และไม่ได้ merge ✅ [E-7]
- commit ล่าสุดคือ 2026-09-24 ✅ [E-36]
- การ deploy: ไม่พบหลักฐานว่า deploy จริงหรือมีผู้ใช้จริง ⚠️ [E-38] เอกสารของ repo เขียนถึง production บน Supabase Cloud และ remote project ที่ใช้ร่วมกับ teammate ⚠️ [E-38] การตรวจเพื่อจัดทำ Storybook นี้ไม่ได้เชื่อมต่อ remote

## Tech stack

Next.js 16, React 19, TypeScript 5, Tailwind 4 ✅ [E-28]

Supabase, Postgres 17 ✅ [E-28], RLS ✅ [E-11]

Vitest 5, Playwright 1.63 ✅ [E-28], pgTAP ✅ [E-25]

## English summary

Restaurant Stock is a personal multi-branch restaurant stock prototype. ⚠️ [E-43] Its SQL defines an append-only ledger ⚠️ [E-13] and lot picking ⚠️ [E-14], and its migrations enable row level security on 30 of 30 tables. ✅ [E-11]
All 43 commits carry the owner's git identity and fall on a single day ✅ [E-1], and 31 of 33 non-merge commits carry a Claude trailer ✅ [E-2], so git cannot show who did which part. ⚠️ [E-39] The surviving prompts show the owner ordering the ticket split, the scope cut, and the design direction. ⚠️ [E-42]
Eight of fifteen planned tickets reached the main branch, and POS sales deduction did not. ✅ [E-6]
Unit tests, typecheck, and lint were rerun for this record, while database and browser test results come from project notes. ⚠️ [E-24]
The data is mock data ⚠️ [E-8], and the repo has no deployment configuration by filename. ✅ [E-27] Its docs name a production Supabase Cloud and a shared remote project, but no evidence of a real deployment or real restaurant use was found. ⚠️ [E-38]
