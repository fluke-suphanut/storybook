# Property Search

As of: 2026-11-02

เอกสารชุดนี้: [เรื่องเล่า](story.md), [สถาปัตยกรรม](architecture.md), [การตัดสินใจ](decisions.md), [ผลลัพธ์](results.md), [บทเรียน](lessons.md)

## ปัญหา

Project นี้หาราคาขายจากเว็บประกาศอสังหาสาธารณะ ✅ [E-10] แล้วเติมราคาต่ำสุด ราคาสูงสุด ราคาที่เหมาะสม และลิงก์อ้างอิงลงในแถวของทรัพย์ ✅ [E-32] โค้ด 4 folder ใช้คอลัมน์ทรัพย์ชื่อเดียวกัน ✅ [E-34] จึงอนุมานว่าทำงานกับไฟล์ Excel รายการทรัพย์ชุดเดียวกัน ⚠️ [E-48]

ความยากคือข้อมูลบนเว็บไม่เป็นระเบียบ หน้าโครงการปนค่าจากการ์ดประกาศ ⚠️ [E-36] และบางเว็บปิดกั้นการดึงหน้า ⚠️ [E-9] ผู้ขอ ความต้องการทางธุรกิจ และผลกระทบต่อการทำงาน: ไม่พบหลักฐาน

## บทบาท

ตำแหน่ง: AI Engineer ⚠️ [E-49]

ทั้ง 5 folder ไม่มี git ✅ [E-1] แต่ Codex บันทึก 9 session ใน 4 จาก 5 folder ✅ [E-29] session แยกบทบาทได้ชัด ฝ่ายผู้สั่งงานกำหนดเป้าหมายและ stack รันระบบกับไฟล์ตัวอย่าง เลือกข้อเสนอ และสั่งแก้ซ้ำ ⚠️ [E-44] ส่วน Codex เขียนโค้ด ✅ [E-42]

เอกสารนี้ถือว่าผู้สั่งงานคือเจ้าของงาน เพราะทุก session อยู่ในบัญชีเจ้าของเครื่อง หลักฐานนี้บอกบัญชี ไม่บอกตัวคน ⚠️ [E-33] ต้นแบบ Excel รุ่นแรกไม่มี session ✅ [E-29] บทบาทในรุ่นนั้นจึงอนุมานจากบัญชีเจ้าของ folder เท่านั้น ⚠️ [E-33]

## Our Contribution

ทุกข้อด้านล่างเป็นการอนุมาน และเป็นงานกำกับ ไม่ใช่การเขียนโค้ดด้วยมือ ⚠️ [E-33]

- ต้นแบบเติมราคาจาก Excel รุ่นแรก ไม่มี session จึงบอกไม่ได้ว่าทำส่วนใด ⚠️ [E-33]
- ต้นแบบรุ่นที่สอง ให้ Codex ปรับต่อจากโค้ดที่มีอยู่ก่อน session และเลือกเน้น coverage ผู้เขียนโค้ดตั้งต้น: ไม่พบหลักฐาน ⚠️ [E-47]
- ระบบประเมินราคาจาก Excel กำหนด stack ตั้งแต่ turn แรก แล้วรันชุดตัวอย่างและสั่งแก้ซ้ำจนแยกคุณภาพผลเป็นระดับ ⚠️ [E-47]
- Search API ขอให้ต่อจากต้นแบบเว็บเป็น FastAPI พร้อม PostgreSQL, SearXNG และ vLLM และสั่งเพิ่ม gate ตรวจผล ⚠️ [E-47]

งานที่ไม่เคลม ต้นแบบค้นหาบนเว็บเป็นงานของเพื่อนร่วมงาน repo ของต้นแบบนี้ไม่มี commit ของเจ้าของงาน ✅ [E-2] และไฟล์ซอร์สของ backend ตรงกับ working tree ของ repo นั้น ✅ [E-3] ส่วนต่างอยู่นอก backend ✅ [E-3] เอกสารภาพรวม, โครง FastAPI ที่ยังว่าง และการแก้หน้าเว็บมาจาก Codex session ภายหลัง ✅ [E-43] ผู้เขียนส่วนต่างที่เหลือ: ไม่พบหลักฐาน

## การใช้ AI agent

AI agent คือ Codex บนโมเดล GPT-5.5, GPT-5.4 และ GPT-5.4-mini มี 9 session ซึ่ง 1 session มีเพียงคำสั่งเดียวและไม่ได้รันเครื่องมือ และแก้ไฟล์ด้วย patch 484 ครั้ง ตัวเลขนี้เป็นกิจกรรม ไม่ใช่ผลงาน ✅ [E-29]

Agent ลงมือ: ไฟล์ Python ของระบบประเมินราคา 17 จาก 17 ไฟล์ และของ Search API 42 จาก 42 ไฟล์เป็นไฟล์ที่ Codex เพิ่ม รวมเทสต์ด้วย ✅ [E-42] หลักฐานนี้ไม่ตัดการแก้ด้วยมือภายหลัง เอกสารส่งต่อเขียนถึงโมเดลตัวถัดไป ⚠️ [E-28] เพราะผู้สั่งงานสั่งให้สรุประบบไว้ส่งต่อ ⚠️ [E-47]

เจ้าของงานออกแบบ: กำหนด stack และบริการของระบบประเมินราคา และขอ stack ของ Search API ⚠️ [E-47] ผู้ร่าง brief ยาวที่ใช้เริ่ม Search API: ไม่พบหลักฐาน

เจ้าของงานตัดสินใจ: เลือกจากข้อเสนอของ agent และสั่งเดินหน้า ⚠️ [E-44] บางข้อใช้ถ้อยคำของ agent ตรงตัว ✅ [E-46] ค่าเกณฑ์ตัวเลขทุกค่าที่ตรวจมาจาก patch ของ agent ไม่ได้มาจากข้อความผู้สั่งงาน ✅ [E-45]

เจ้าของงานตรวจสอบ: 46 จาก 158 turn ส่งไฟล์ผลลัพธ์ให้ agent อ่านหรือวิเคราะห์ ⚠️ [E-44] การตรวจจึงอาศัยคำอธิบายของ agent เป็นหลัก และไม่มี ground truth ⚠️ [E-8]

## ผลลัพธ์เด่น

- เทสต์ของ Search API ผ่าน 41 จาก 48 ตัว บนสำเนาที่ไม่มีไฟล์ข้อมูล ✅ [E-6] เทสต์ที่ไม่ผ่าน 4 ตัวต้องใช้ไฟล์ข้อมูล และอีก 3 ตัวไม่ผ่านบนค่า default ของโค้ด ✅ [E-6]
- เอกสารรายงานชุดคำค้นทดสอบ 10 คำ สำเร็จ 3 บางส่วน 4 ล้มเหลว 3 ⚠️ [E-8] การตรวจเพื่อจัดทำ Storybook นี้ไม่ได้รันซ้ำ และไม่มี ground truth
- รอบเติมลิงก์ตัวอย่างได้ลิงก์ 4 จาก 5 แถวและ 2 จาก 3 แถว ⚠️ [E-27] ตัวเลขนี้บอกว่าได้ลิงก์ ไม่ได้บอกว่าลิงก์ถูก

ไม่มีตัวเลขความแม่นยำของราคา รายละเอียดอยู่ใน [results.md](results.md)

## สถานะ

ไม่พบหลักฐานว่าใช้งานจริงบน production ไฟล์ล่าสุดของทุก folder เก่ากว่า 2026-04-30 ⚠️ [E-4] Search API เป็นรุ่นล่าสุดตามวันแก้ไขไฟล์ ⚠️ [E-4] และยังมีเทสต์ที่ไม่ผ่าน ✅ [E-6]

## Tech stack

Search API ใช้ Python, FastAPI, PostgreSQL, Redis, SearXNG, Alembic, Docker Compose และ LLM ผ่าน vLLM ต้นแบบ Excel ใช้ pandas, openpyxl, Serper, SerpAPI, Tavily, Firecrawl, ScrapingBee, Gemini และ Gemma ต้นแบบเว็บของเพื่อนร่วมงานใช้ Bun, Elysia, React, SQLite และ Playwright

## English summary

Property Search looks up asking prices for assets on public listing sites and writes price ranges and reference links back to each asset row.
It grew through several prototypes into a FastAPI search service, ordered here by Codex session logs and file dates ⚠️ [E-4].
There is no git history, but Codex logs cover four of the five folders: the agent wrote the code, and the account owner set goals and chose among proposals ⚠️ [E-44].
The web prototype's backend is a colleague's work and is not claimed.
There is no measured price accuracy and no evidence of production use.
