# Call Scoring

As of: 2026-11-02

เอกสารชุดนี้: [เรื่องเล่า](story.md), [สถาปัตยกรรม](architecture.md), [การตัดสินใจ](decisions.md), [ผลลัพธ์](results.md), [บทเรียน](lessons.md)

## ปัญหา

Call Scoring ตรวจคุณภาพการโทรของพนักงานติดตามหนี้ขององค์กร โดยดึงไฟล์เสียง ถอดเสียง ให้ LLM ประเมินตามเกณฑ์ แล้วส่งผลให้ QA ตรวจซ้ำ ระบบรับงาน 90,000-110,000 สายต่อวันทำการ ⚠️ [E-24] เอกสารระบบบอกว่าเดิมหัวหน้าต้องสุ่มฟังเอง แต่ไม่มีตัวเลขความครอบคลุมเดิม ⚠️ [E-43]

ปัญหาที่เจ้าของงานรับมาแก้คือ ระบบดูปกติแต่ไม่ได้ทำงาน เช้าวันหนึ่ง QA เปิดหน้าจอแล้วไม่มีสายให้ตรวจ ทั้งที่ทุก service ตอบ health ปกติ ⚠️ [E-23]

## บทบาท

ตำแหน่ง: AI Engineer ⚠️ [E-61]

จาก git เจ้าของงานเข้าร่วม repo เมื่อ 2026-06-05 หลังทีมเริ่มงานราวห้าเดือน ✅ [E-2] เดือน ส.ค. 2026 commit ส่วนใหญ่ของ backend มาจากเจ้าของงาน ✅ [E-3] ซึ่งเป็นตัวเลขกิจกรรม ไม่ได้บอกส่วนแบ่งผลงาน บทบาทช่วงนั้นคืองาน reliability, monitoring, auth และการกู้ข้อมูล ⚠️ [E-10] งานเรื่องโมเดลและข้อมูล train เป็นของเพื่อนร่วมทีม ⚠️ [E-53]

จำนวน commit และบรรทัดโค้ดด้านล่างเป็นกิจกรรม ไม่ใช่ผลงาน เจ้าของงานมี commit 162 จาก 327 ใน backend และ 37 จาก 104 ใน frontend ✅ [E-1] อีก 10 และ 1 commit อยู่ใต้ mailbox กลาง ซึ่งใช้ชื่อเดียวกันแต่ยืนยันผู้เขียนไม่ได้ ⚠️ [E-62] บรรทัดโค้ดที่ยังเหลืออยู่เป็นของเจ้าของงาน 29.0% ใน backend และ 7.9% ใน frontend ✅ [E-5]

## Our Contribution

งานที่พิสูจน์จาก git และ GitLab ว่าเจ้าของงานทำ:

- วาง auth ให้ route ของ backend โดยการเรียก `requireAuth` เพิ่มจาก 0 เป็น 98 จุด ✅ [E-12] ส่วน frontend แนบ token ทุก request ใน MR คู่กัน ⚠️ [E-13]
- รวมการคำนวณคะแนนไว้ที่โมดูลเดียว ให้ AI evaluator และหน้า review ใช้สูตรเดียวกัน ✅ [E-14]
- แก้ pager ที่ตัดข้อมูลเงียบจากเพดาน 200 หน้า ✅ [E-16] และคุมอัตราส่ง ASR ✅ [E-19]
- สร้าง LLM canary, SLO endpoint, scoreboard รายเช้า และ queue priority ✅ [E-21] ไฟล์เหล่านี้ไม่มี commit ของคนอื่น ✅ [E-7]
- แยกงบ retry ระหว่างปัญหาชั่วคราวกับปัญหาของตัวสาย พร้อม alarm เมื่อสายหลุดถาวร ✅ [E-26]
- เขียนพื้นที่ตรวจไฟล์เสียงอัปโหลดสำหรับงาน OA และ role บน Postgres ✅ [E-51]
- นำ test runner เข้า backend และเขียน test file 7 จาก 37 ไฟล์ ✅ [E-32]
- สร้าง alert benchmark harness ใน MR ที่ยังไม่ merge ✅ [E-37]

งานทีมที่ไม่เคลม ระบบเดิมตั้งแต่เริ่ม repo เป็นงานทีม ✅ [E-2] รวมถึงการย้าย app DB ไป Postgres, การประเมินสามโมเดล, การดึงสายจากระบบโทรศัพท์ และ manifest ของ model service ✅ [E-6] บริการ ASR และเครื่อง GPU อยู่นอกงานของเจ้าของงาน ⚠️ [E-20]

## การใช้ AI agent

AI agent ลงมือเขียนโค้ด เอกสาร และสคริปต์อ่านข้อมูล โดย commit ของเจ้าของงานมี trailer ของ Claude 120 จาก 162 ใน backend และ 35 จาก 37 ใน frontend ✅ [E-8] ช่วง 2026-08-19 ถึง 2026-08-20 ใช้ agent แยกงานตาม slice มีรายงาน 32 ไฟล์ ✅ [E-11] และ slice แรกทั้งสี่ผ่านรีวิวสองถึงสามรอบ ⚠️ [E-57]

เจ้าของงานกำหนดเป้า เลือกทาง และอนุมัติ ใน session หลักหนึ่งชุดช่วง 2026-10-20 ถึง 2026-11-02 เจ้าของงานพิมพ์ข้อความ 23 ครั้งและตอบคำถามแบบเลือก 8 ครั้ง ส่วน agent ใน session นั้นเรียก tool 721 ครั้ง โดยไม่นับ subagent ✅ [E-9] ยอด 23 นับเฉพาะข้อความที่คนพิมพ์เอง ไม่นับข้อความแจ้งจากระบบ, skill, slash command และข้อความสรุปต่อ session ถ้านับ `/compact` และข้อความสรุปต่อ session ด้วยจะได้ 34 ✅ [E-9] ตัวเลขนี้มาจาก session เดียวและแสดงการกำกับงาน ไม่ได้พิสูจน์คุณภาพการตัดสินใจ

เจ้าของงานสร้างกลไกตรวจงานของ agent เองด้วย คือ hook ที่กันคำสั่งแก้ schema ถ้าไม่มี marker อนุมัติจากคน และกฎให้พิสูจน์กับ dependency จริงก่อนเปิด MR ✅ [E-40]

Codex ไม่มี session ของงานนี้เลย ค้นด้วย cwd ตรงตัวทั้งที่เก็บปัจจุบันและที่ archive ได้ 0 session ✅ [E-60] transcript ใน Claude Code เก่าสุดเริ่ม 2026-08-31 ⚠️ [E-10] ส่วนดัชนี prompt ยังเก็บข้อความที่เจ้าของงานพิมพ์ 33 รายการตั้งแต่ 2026-05-29 ถึง 2026-11-02 โดยอยู่ในเดือน ส.ค. 7 รายการ ✅ [E-63] ข้อความ 7 รายการนั้นเป็นคำทักทาย 1 รายการของ 2026-08-24 และคำสั่งปิดงาน 6 รายการของ 2026-08-31 ⚠️ [E-10] จึงยังแยกไม่ได้ว่าการตัดสินใจแต่ละข้อในเดือน ส.ค. มาจากเจ้าของงานหรือ agent เสนอแล้วเจ้าของงานรับ ⚠️ [E-10]

## ผลลัพธ์เด่น

- หลัง LLM หยุดทำงานเมื่อ 2026-08-21 เป้าพร้อมตรวจก่อนเช้าผ่านสามวันทำการติดกัน ที่ 96.2-96.4% และ p90 1.9-2.4 ชั่วโมง เป้าจริงคือเจ็ดวันและไม่พบหลักฐานว่าครบ ⚠️ [E-24]
- การดึงสายวันที่ 2026-08-07 ได้เพียง 44% ของต้นทาง หลังแก้ pager ดึงครบตามจำนวนที่ API รายงาน ⚠️ [E-17]
- ingestion monitor ที่ error 40 รอบติดกลับมาตอบ healthy ⚠️ [E-22]
- กู้คะแนนที่เสียหาย 30,000-40,000 แถว โดย mismatch 0 ⚠️ [E-15]

รายละเอียดและข้อจำกัดของแต่ละตัวเลขอยู่ใน [results.md](results.md)

## สถานะ

- งานเดือน ส.ค. ที่ merge แล้วอยู่ใน `master` และอยู่ใน version ที่เอกสารระบุว่ารันอยู่ ✅ [E-39]
- สถานะ production ล่าสุดที่มีบันทึกคือ 2026-10-20 การตรวจเพื่อจัดทำ Storybook นี้ไม่ได้เข้าไปตรวจซ้ำ ⚠️ [E-38]
- งาน alert benchmark ยังไม่จบ MR ของ harness ยังรอ merge ✅ [E-37] และ gold label ยังไม่เริ่ม ⚠️ [E-54]
- issue หลักเรื่องการพร้อมตรวจก่อนเช้ายังเปิดอยู่ แม้ issue ลูกปิดครบแล้ว ✅ [E-47]

## Tech stack

Backend: Node, TypeScript, Fastify 5, Prisma 7, BullMQ 5, mssql 11, Vitest 4 ✅ [E-42]

Frontend: React 19, React Router 7, Vite 7, Tailwind 4 ✅ [E-42]

ระบบรอบข้าง: Postgres, Redis, n8n, GitLab CI ⚠️ [E-38]

## English summary

Call Scoring scores debt-collection calls at the company with speech-to-text and LLM evaluation, then hands results to human QA reviewers. ⚠️ [E-43]
The team built the original pipeline, the database move, and the production models, and the owner joined later. ✅ [E-6]
Owner commits cover the health, SLO and scoring modules ✅ [E-7], endpoint authentication ✅ [E-12], an upload review area ✅ [E-51] and a test runner ✅ [E-32], directed through AI agents.
Service figures come from internal documents and were not re-measured, so each one carries a warning grade. ⚠️ [E-24]
The seven-day service target is not proven ⚠️ [E-24], and the alert benchmark is still open. ✅ [E-37]
