# Data Chatbot

As of: 2026-11-02

เอกสารชุดนี้: [เรื่องเล่า](story.md), [สถาปัตยกรรม](architecture.md), [การตัดสินใจ](decisions.md), [ผลลัพธ์](results.md), [บทเรียน](lessons.md)

## ปัญหา

Data Chatbot คือต้นแบบ chatbot ภาษาไทยที่ตอบคำถามจาก Data Warehouse ขององค์กร เอกสารออกแบบตั้งเป้าให้ LLM agent เลือกดึงข้อมูลเองหลายขั้น แทนการ pre-index ทุกอย่าง และต้องตอบจากข้อมูลจริงตาม PDPA ⚠️ [E-20]

โจทย์ยากอยู่สามจุด ตารางยอดชำระใหญ่ระดับ 2-3 ล้านแถว ⚠️ [E-34] agent เลือกชุดข้อมูลผิดเมื่อชุดข้อมูลทับซ้อนกัน ⚠️ [E-23] และ LLM คิดเลขเองไม่ได้ถ้าจะให้ตัวเลขเชื่อถือได้ ⚠️ [E-36]

## บทบาท

ตำแหน่ง: AI Engineer ⚠️ [E-39]

folder นี้ไม่มี git ✅ [E-1] จึงพิสูจน์ผู้เขียนจาก commit ไม่ได้ ส่วน transcript ของ session ไม่เหลือ และ prompt index ของ Claude Code กับ Codex ไม่มีข้อความสั่งงานจาก folder นี้ ✅ [E-12] ข้อสรุปว่าเจ้าของงานออกแบบและกำกับงานนี้เป็นการอนุมานจากเจ้าของ folder และ note ของ agent ⚠️ [E-19] ไม่พบหลักฐานว่ามีคนอื่นร่วมเขียนโค้ด แต่หลักฐานที่มีก็ไม่พอจะบอกว่าไม่มี

## Our Contribution

ผู้ทำทุกข้อด้านล่างเป็นการอนุมาน ⚠️ [E-19] ส่วนสิ่งที่อยู่ในโค้ดตรวจได้จริง:

- agent graph แบบ router ไปยัง domain agent พร้อม supervisor แบบขนาน และทีม 5 บทบาทของโดเมนหนี้และ HR ✅ [E-3]
- gateway แบบ OpenAI-compatible ที่เลือก target จากฟิลด์ `model` และ fallback ไป agent กลางเมื่อ error ✅ [E-10]
- tool 10 ตัว ซึ่งผูกกับโดเมนอยู่ 7 ตัว ✅ [E-5]
- ตัวคำนวณแบบจำกัด syntax และเพดานแถว เพื่อลดการเดาตัวเลขของ LLM ✅ [E-6]
- eval ชุดหลัก 16 เคส ซึ่งเทียบเฉลยจาก DB ตรง 7 เคส และ eval HR 10 เคส ซึ่งเทียบเฉลยจาก DB ตรง 9 เคส ✅ [E-8]
- นิยาม view แบบรันซ้ำได้ 26 ตัว ✅ [E-9]
- unit test 12 ตัว ✅ [E-7]

งานที่ไม่เคลม ได้แก่ Data Warehouse, ETL และทะเบียน masked view ซึ่งเป็นของทีม DB ⚠️ [E-32] ส่วน LLM endpoint ไม่ได้อยู่ใน folder นี้ และเจ้าของระบบ: ไม่พบหลักฐาน

## การใช้ AI agent

`CLAUDE.md` เขียนเป็นคู่มือให้ Claude Code และมี project skill 5 ตัว ✅ [E-12] note ของ agent ที่เหลือ 3 ไฟล์มาจาก session เดียว ✅ [E-12] จากสองอย่างนี้สรุปได้ว่า agent เป็นผู้ลงมือพัฒนา แต่เป็นการอนุมาน แยกรายไฟล์ไม่ได้ ⚠️ [E-19]

note ระบุการตัดสินใจของเจ้าของงานไว้หนึ่งข้อ คือ routing ตาม capability หรือโดเมนเท่านั้น ⚠️ [E-30] นอกจากข้อนี้ แยกไม่ได้ว่าข้อใดเจ้าของงานเป็นคนคิด สัดส่วนงานระหว่างคนกับ agent และการตรวจงานของเจ้าของงาน: ไม่พบหลักฐาน

## ผลลัพธ์เด่น

- eval ชุดหลัก 16 เคส ซึ่งเป็นคำถามพอร์ตหนี้ 7 เคส ✅ [E-8] ได้ 16/16 กับ Gemma (`gemma4-31b-it`) และ 15/16 กับ DeepSeek (`deepseek-flash`) ⚠️ [E-22] ตัวเลขนี้อ่านจากเอกสาร ไม่มี log และ 5 เคสอ้าง tool หรือ view ที่ไม่อยู่ในโค้ดปัจจุบัน ยังไม่ได้รันยืนยัน ✅ [E-8]
- หลังเปลี่ยนเป็น router เอกสารระบุเวลาเฉลี่ยราว 2.5 วินาที ⚠️ [E-23]
- unit test ผ่าน 12 จาก 12 เมื่อรันซ้ำในการตรวจเพื่อจัดทำ Storybook นี้ โดย mock LLM และ DB ✅ [E-7]

รายละเอียดและข้อจำกัดอยู่ใน [results.md](results.md)

## สถานะ

- เป็นต้นแบบ ไฟล์ถูกแก้ล่าสุด 2026-06-25 ✅ [E-2] และไม่มีไฟล์ deploy ✅ [E-13]
- ไม่พบหลักฐานว่าเคยมีผู้ใช้จริง จึงไม่นำป้ายสถานะจากสรุป Portfolio ใน session ภายหลังมาเคลม ⚠️ [E-33]
- เอกสารใน folder ล้าหลังโค้ดหลายจุด ✅ [E-15] ชุดนี้จึงยึดโค้ดเป็นหลัก
- การตรวจเพื่อจัดทำ Storybook นี้ไม่ได้ query Data Warehouse ไม่ได้รัน eval ซ้ำ และสถานะ view ปัจจุบัน: ไม่พบหลักฐาน

## Tech stack

Agent และ API: Python 3.11 ขึ้นไป, LangGraph 1.2, LangChain 1.3, FastAPI 0.137, httpx 0.28, Pydantic 2.13 ✅ [E-11]

ข้อมูล: Supabase (PostgREST) ⚠️ [E-21] อ่านผ่าน view ที่กำหนดไว้ ✅ [E-9]

LLM: Gemma (`gemma4-31b-it`) เป็น default ✅ [E-6] DeepSeek (`deepseek-flash`) เป็นทางเลือก ⚠️ [E-22] ทั้งคู่เรียกผ่าน OpenAI-compatible endpoint ในเครือข่ายภายใน ⚠️ [E-21]

ทดสอบและสังเกตการณ์: pytest 9.1, LangSmith 0.8, LangGraph CLI 0.4 ✅ [E-11] และ LangGraph Studio ⚠️ [E-38]

## English summary

Data Chatbot is a Thai-language prototype that answers questions from the company's data warehouse through LLM agents that pick their own retrieval steps. ⚠️ [E-20]
The code holds a router graph, a parallel supervisor, and five-role teams for the debt and HR domains. ✅ [E-3]
No git history or session transcript survives ✅ [E-1], and the prompt indexes hold nothing for this folder ✅ [E-12], so the owner's authorship is inferred. ⚠️ [E-19]
The recorded 16/16 eval score comes from a document ⚠️ [E-22], and 5 of its cases refer to a tool or view absent from the current code, which no run has confirmed. ✅ [E-8]
No deployment files exist, and real use is not proven. ✅ [E-13]
