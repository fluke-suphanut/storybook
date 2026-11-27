# Early RAG: สถาปัตยกรรม

As of: 2026-11-02

## ระบบ

งานชุดนี้ไม่ใช่ระบบเดียว แต่เป็นงานสามชิ้นที่แยกกัน โค้ดไม่ได้เรียกกันเอง

```text
สคริปต์ OCR:     PDF ทุกหน้า -> OCR -> chunk -> embedding -> Qdrant
HR RAG demo:     คำถาม -> rewrite -> ค้นหลาย collection -> จัดอันดับ -> LLM -> คำตอบ
OCR Qdrant API:  อัปโหลด -> extract -> chunk -> embedding -> Qdrant, แล้วค้นหรือถามผ่าน API
```

ค่าตัวเลขในเอกสารนี้เป็น default ในโค้ด ค่าที่ใช้จริงอาจถูก environment ทับ

## ส่วนประกอบ

| ส่วน | สคริปต์ OCR | HR RAG demo | OCR Qdrant API |
|---|---|---|---|
| ขนาด | Python 338 บรรทัด ✅ [E-4] | Python 1964 บรรทัด ✅ [E-25] | Python 6735 บรรทัด ✅ [E-25] |
| เอกสารเข้า | PDF โดย OCR ทุกหน้า ✅ [E-4] | `.txt`, `.md` ✅ [E-10] | PDF, TXT, DOCX, JPEG, PNG ✅ [E-13] |
| OCR | Tesseract ที่ 250 DPI ✅ [E-4] | ไม่มี | PaddleOCR หรือ LLM โดยเรนเดอร์หน้า PDF ที่ 150 DPI ✅ [E-14] ✅ [E-17] |
| Chunk และ overlap | 1200 และ 200 ✅ [E-4] | 800 และ 120 ✅ [E-10] | 500 และ 100 ✅ [E-14] |
| Embedding | `text-embedding-3-small` ✅ [E-4] | ไม่พบหลักฐาน | `bge-m3` ✅ [E-14] |
| การค้น | ทดสอบหนึ่งคำค้น ✅ [E-4] | 5 collection, rewrite, กฎ, model rerank ✅ [E-5] ✅ [E-6] | dense เท่านั้น ✅ [E-15] |
| หน้าใช้งาน | command line ✅ [E-4] | Chainlit ✅ [E-8] | FastAPI และหน้า Chainlit ✅ [E-13] |

ลำดับการค้นของ HR RAG demo คือ rewrite คำถาม, ค้นทุก collection ละ 3 รายการ, ตัด score ต่ำกว่า 0.2, จัดอันดับด้วยกฎ, ส่ง 12 อันดับแรกให้ model rerank แล้วเหลือ 6 รายการ ✅ [E-6]

แต่ละ collection ใช้ Qdrant key แยกกัน ✅ [E-5] memory ของบทสนทนาอยู่ใน process และ summary คือการต่อข้อความล่าสุด ไม่ได้ให้ LLM สรุป ✅ [E-9]

OCR Qdrant API อ่านข้อความจาก PDF ก่อน แล้ว OCR เฉพาะหน้าที่ไม่มีข้อความ ✅ [E-17] ตามค่า default ถ้ามี PaddleOCR จะใช้ PaddleOCR ก่อนแล้วตกไป LLM เมื่อข้อความน้อยหรือล้มเหลว ถ้าไม่มี PaddleOCR จะใช้ LLM ✅ [E-17] README เขียนว่าใช้ LLM ซึ่งจริงเมื่อไม่มี PaddleOCR หรือตั้งค่าให้ใช้ LLM ⚠️ [E-28] และ environment ในเครื่องไม่มี PaddleOCR ✅ [E-17]

`/ask` ใช้ temperature 0 จำกัด context 12000 ตัวอักษร และตอบข้อความคงที่โดยไม่เรียก LLM เมื่อไม่พบ context ✅ [E-19] สถานะไฟล์อยู่ใน memory ✅ [E-15] การ ingest ทำจบใน request เดียว ✅ [E-15]

## การ deploy

ไม่พบหลักฐาน ไม่พบไฟล์ deploy ทั้ง Docker, service unit, CI และ Kubernetes manifest ✅ [E-23] วิธีรันที่พบมีเพียงการรันบนเครื่องตาม README ⚠️ [E-26]
