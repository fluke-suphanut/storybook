# Early RAG

As of: 2026-11-02

เอกสารชุดนี้: [เรื่องเล่า](story.md), [สถาปัตยกรรม](architecture.md), [การตัดสินใจ](decisions.md), [ผลลัพธ์](results.md), [บทเรียน](lessons.md)

## ปัญหา

งานทดลองชุดนี้ตั้งใจให้พนักงานถามเรื่องวันหยุด ระเบียบ การลา และขั้นตอน HR จากเอกสารบริษัท แล้วได้คำตอบพร้อมแหล่งอ้างอิง ⚠️ [E-29] เจตนานี้อ่านจาก system prompt ไม่ได้พิสูจน์ว่าพนักงานใช้จริง สคริปต์แรก OCR ทุกหน้า ✅ [E-4] และตั้งชื่อฟังก์ชันว่าอ่าน PDF สแกน ⚠️ [E-29] แต่การตรวจเพื่อจัดทำ Storybook นี้ไม่ได้เปิดเอกสาร จึงยืนยันไม่ได้ว่าเอกสารเป็นไฟล์สแกนจริง

ผู้ขอโจทย์และขนาดของปัญหาเดิม เช่น เวลาที่ HR ใช้ตอบคำถาม: ไม่พบหลักฐาน

## บทบาท

ตำแหน่ง: AI Engineer ⚠️ [E-32]

ทั้งสี่ folder ไม่มี git จึงพิสูจน์ผู้เขียนโค้ดไม่ได้ สิ่งที่มีคือไฟล์อยู่ใต้บัญชีของเจ้าของเครื่อง จึงอนุมานว่าเป็นงานของเจ้าของงาน ⚠️ [E-1]

## Our Contribution

ทุกข้อด้านล่างอนุมานผู้ทำจากตำแหน่งไฟล์เท่านั้น ⚠️ [E-1] ส่วนพฤติกรรมของโค้ดตรวจจากโค้ดจริง เกรดที่แนบกับพฤติกรรมในแต่ละข้อจึงไม่ได้รับรองผู้ทำ

- สคริปต์ OCR ไฟล์เดียว เรนเดอร์ PDF ทุกหน้า OCR ด้วย Tesseract แล้วเก็บลง Qdrant ✅ [E-4] ผู้ทำอนุมาน ⚠️ [E-1]
- HR RAG demo ค้น 5 collection, rewrite คำถาม, จัดอันดับด้วยกฎและ model rerank ✅ [E-5] ✅ [E-6] ผู้ทำอนุมาน ⚠️ [E-1]
- OCR Qdrant API รับไฟล์ PDF, TXT, DOCX และรูปภาพ พร้อม route 20 ตัว ✅ [E-13] และ `/ask` ที่คืน citation ระบุไฟล์และหน้า ✅ [E-19] ผู้ทำอนุมาน ⚠️ [E-1] โดย Codex ลงมือแก้ไฟล์ส่วนหนึ่ง ✅ [E-27]

งานที่ไม่เคลม บริการ Qdrant, LLM, embedding และ rerank เป็นปลายทางที่โค้ดเรียกผ่าน URL ✅ [E-6] ผู้ดูแลบริการเหล่านี้: ไม่พบหลักฐาน

## การใช้ AI agent

พบ Codex session เดียวของงานนี้ ✅ [E-24] ทำงานใน folder ของ OCR Qdrant API ช่วง 2026-04-09 ถึง 2026-04-10 ✅ [E-27]

- agent ลงมือ: session นี้เรียก `apply_patch` 266 ครั้ง และ `exec_command` 474 ครั้ง ครอบคลุม 52 path รวมการเพิ่มแล้วลบโมดูล job, metrics และ rerank ✅ [E-27] จำนวนนี้เป็นกิจกรรมของ session เดียว ไม่ใช่ผลลัพธ์
- ขอบเขต: 15 path ถูกแก้โดยไม่มีการเพิ่มไฟล์ใน session และไฟล์ตัวอย่างเกิดก่อน session เริ่ม ✅ [E-27] จึงไม่ได้พิสูจน์ว่า agent เขียน API ทั้งหมด session เปิดด้วยการวาง error จากการรัน API ที่มีอยู่แล้ว ⚠️ [E-31] ผู้เขียนโค้ดก่อน session: ไม่พบหลักฐาน
- เจ้าของงาน: session มีข้อความที่พิมพ์ 95 รอบ ✅ [E-30] ข้อความแสดงว่าผู้สั่งรัน API เอง วาง error กลับมา กำหนดงาน และตรวจหน้า UI ⚠️ [E-31] ผู้สั่งสั่งย้อนงานรุ่นที่ปรับให้พร้อม production ให้ agent ทบทวนจุดที่ควรปรับ แล้วสั่งเอาโค้ดที่ไม่ได้ใช้ออกและไล่ตัด field ⚠️ [E-31] ผู้ร่าง brief ยาวภาษาอังกฤษ: ไม่พบหลักฐาน ส่วนผู้สั่ง session อนุมานจากบัญชีเจ้าของเครื่อง ⚠️ [E-1]
- สคริปต์ OCR และ HR RAG demo: ไม่พบ session และไม่พบไฟล์ตั้งค่า agent ✅ [E-24] ข้อนี้ไม่ได้พิสูจน์ว่าไม่ได้ใช้ agent

## ผลลัพธ์เด่น

- ไม่มีตัวเลขความแม่นยำ เพราะไม่พบชุดประเมินการค้นหาหรือคำตอบ ✅ [E-22]
- log ของ HR RAG demo มีคำถามที่ตอบจบราว 100-120 ครั้ง ในราว 15-20 บทสนทนา ช่วงหนึ่งสัปดาห์ ✅ [E-11] ตัวเลขนี้ไม่ได้บอกว่าเป็นผู้ใช้จริงหรือการทดสอบเอง
- Unit test ของ API ผ่าน 15 จาก 15 ✅ [E-20] โดย test ใช้ provider ปลอม และครอบคลุมเฉพาะส่วน OCR

## สถานะ

เป็นงานทดลองที่ไม่มีการแก้ไฟล์โค้ดหลังเดือน เม.ย. 2026 ⚠️ [E-2] ไม่พบไฟล์ deploy ✅ [E-23] การใช้งานจริงโดยพนักงาน: ไม่พบหลักฐาน

## Tech stack

- ภาษาและ API: Python, FastAPI ✅ [E-13]
- หน้าทดลอง: Chainlit ✅ [E-8] ✅ [E-13]
- Vector database: Qdrant ✅ [E-13]
- อ่านเอกสาร: Tesseract ✅ [E-4], PyMuPDF และ python-docx ✅ [E-13]
- โมเดล: `text-embedding-3-small` ✅ [E-4], `bge-m3` และ `gemma4-31b-it` เป็น default ในโค้ด ✅ [E-14] โมเดลที่ใช้จริงใน HR RAG demo: ไม่พบหลักฐาน

## English summary

Early RAG is a set of unfinished experiments intended to let employees ask about holidays, rules, and HR procedures from company documents ⚠️ [E-29].
It moved from a single OCR script to a chat demo and then an upload-and-ask API ⚠️ [E-2].
One Codex session edited the existing API with 266 `apply_patch` calls ✅ [E-27], and its 95 typed turns ✅ [E-30] show the account owner testing, directing, and cutting scope ⚠️ [E-31].
Authorship is inferred, because none of the folders has git history ⚠️ [E-1].
There is no quality evaluation ✅ [E-22] and no deployment evidence ✅ [E-23], so this shows early learning, not a production result.
