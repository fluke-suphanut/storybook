# MLOps Skeleton

As of: 2026-11-02

เอกสารชุดนี้: [เรื่องเล่า](story.md), [สถาปัตยกรรม](architecture.md), [การตัดสินใจ](decisions.md), [ผลลัพธ์](results.md), [บทเรียน](lessons.md)

## ปัญหา

งานนี้เป็น proof of concept ส่วนตัวบน Mac เครื่องเดียว ไม่ได้ใช้งานจริงใน production ⚠️ [E-36] ข้อมูล train คือ AG News ซึ่งเป็นชุดข้อมูลสาธารณะ ✅ [E-14]

คำถามคือชุดเครื่องมือ MLOps ที่เลือกไว้บนกระดาษต่อกันได้จริงหรือไม่ ได้แก่ GitLab CI, Dagster, MLflow, DVC, MinIO, Postgres, FastAPI, Prometheus, Grafana, Polars และ PyTorch ตอนเริ่มยังไม่มีอะไรถูกสร้าง ⚠️ [E-36] เกณฑ์สำเร็จคือเปลี่ยน hyperparameter หนึ่งค่าแล้ว push จากนั้นไม่แตะอะไรอีก และโมเดลใหม่ต้องขึ้นมาตอบ ⚠️ [E-36]

คุณภาพโมเดลอยู่นอกขอบเขตโดยตั้งใจ สิ่งที่พิสูจน์คือรอยต่อระหว่างเครื่องมือ ⚠️ [E-36]

## บทบาท

เจ้าของงานทำงานนี้ร่วมกับ AI agent ✅ [E-5] จาก 84 commit เป็น identity ของเจ้าของงาน 68 และเป็นของ tool 1 ✅ [E-1] อีก 15 อยู่ใต้กล่องจดหมายที่ใช้ร่วมกัน จึงอนุมานว่าเป็นเจ้าของงานแต่ยืนยันไม่ได้ ⚠️ [E-2] ไม่พบชื่อเพื่อนร่วมทีมใน commit แต่กล่องจดหมายนี้ทำให้ยืนยันไม่ได้ว่าเจ้าของงานทำคนเดียว ⚠️ [E-2] ตัวเลขเหล่านี้เป็นกิจกรรม ไม่ใช่ผลงาน

## Our Contribution

รายการด้านล่างคือสิ่งที่ repo มีจากงานนี้ โดยเขียนร่วมกับ AI agent ✅ [E-5] สัดส่วนการลงมือและการกำกับของเจ้าของงานแยกไม่ได้ ตามหัวข้อการใช้ AI agent:

- Stack บน Docker Compose 13 service ✅ [E-9]
- Pipeline บน Dagster 4 asset จากการอ่าน Dataset Version ถึงการตัดสิน Promotion ✅ [E-15]
- Serving API ตามโค้ด ตาม `Production` alias ของ MLflow เองทุก 10 วินาที ✅ [E-16] และตาม docstring ไม่ต้อง restart ⚠️ [E-40]
- GitLab CI 6 stage และ 10 job บน Runner ในเครื่อง ✅ [E-10]
- โค้ดหลัก 1,693 บรรทัด และโค้ด test 4,655 บรรทัด ✅ [E-7] ฟังก์ชัน test 102 ตัว ✅ [E-8]
- ADR 8 ฉบับ ✅ [E-18]
- MLOps Handbook ภาษาไทย 206 หน้าเว็บ และ PDF 1,036 หน้า ✅ [E-21]

สิ่งที่ไม่เคลม: เครื่องมือโอเพนซอร์สทั้งหมด, โมเดลตั้งต้น BERT-tiny ของ Google ✅ [E-14] และชุด skill ของ agent ซึ่งมาจาก repo โอเพนซอร์สของบุคคลอื่น ⚠️ [E-38] commit แรกเป็น snapshot ของชุด skill นั้นและไม่มีโค้ดของงานนี้ ✅ [E-6]

## การใช้ AI agent

AI agent ลงมือเขียนโค้ด test เอกสาร และ commit message โดย 76 จาก 78 commit ที่ไม่ใช่ merge มี trailer ของ Claude ✅ [E-5] trailer บอกว่า agent ร่วมเขียน แต่ไม่ได้บอกสัดส่วน ขั้นตอนหลักคือซักถามจนชัด เขียน spec แตก ticket แล้วลงมือทีละ ticket ด้วย TDD และ code review ⚠️ [E-38]

ช่วงท้ายใช้ agent หลายตัวแยกงาน แล้วให้ agent อื่นรีวิวไขว้ รอบ C7 มีรายงานงานย่อย 18 ไฟล์ ✅ [E-30]

เจ้าของงานตอบคำถามตอนซักแนวคิด ตกลงจุดที่จะ test ⚠️ [E-31] และน่าจะเป็นผู้จัดหา credential ของ GitLab ซึ่งมาถึงระหว่างงาน ⚠️ [E-29] แผน handbook ส่งคำถาม 6 ข้อให้ผู้ใช้อนุมัติก่อนเริ่ม ⚠️ [E-31] เอกสารของ handbook บันทึกผล 2 ข้อ คือแนวทาง dbt อนุมัติแล้ว และ GitLab ยังไม่อนุมัติให้ถ่ายภาพ แต่ไม่ระบุชื่อผู้อนุมัติ ⚠️ [E-31] อีก 4 ข้อไม่พบบันทึกคำตอบ ผลใน repo ตรงกับคำแนะนำของแผนทั้ง 4 ข้อ จึงอนุมานได้เพียงว่าผู้ใช้รับคำแนะนำ ⚠️ [E-31]

ไม่พบ transcript ของ Claude Code หรือ Codex และไม่พบข้อความใน prompt index ที่ทำงานใน folder ของ repo นี้ ✅ [E-32] จึงแยกไม่ได้ว่าการตัดสินใจแต่ละข้อมาจากเจ้าของงาน หรือ agent เสนอแล้วเจ้าของงานรับ และไม่พบหลักฐานแยกว่าเจ้าของงานตรวจผลส่วนใดด้วยตัวเอง ตัวเลขการกำกับงานใน repo นี้จึงเป็น `ไม่พบหลักฐาน`

หลังจบ POC เจ้าของงานให้ agent ทำเว็บนำเสนอจาก handbook และสคริปต์พูด 10 นาทีใน folder แยก ⚠️ [E-42] งานส่วนนั้นไม่เหลือ transcript แต่เหลือข้อความสั่งงาน 41 รายการ ไม่ใช่ slash command 33 รายการ ✅ [E-41] ข้อความเหล่านี้แสดงว่าเจ้าของงานตอบรอบคำถาม requirement และสั่งแก้เนื้อหากับ UI เอง ⚠️ [E-42]

## ผลลัพธ์เด่น

- Commit ที่แก้ learning rate บรรทัดเดียว ✅ [E-11] ปิด loop จาก push ถึงคำตอบของ API ตามบันทึกใน ticket แต่รอบนั้นมี job `launch` หนึ่งงานล้มตอน clone และมีคน retry ด้วยมือ จึงไม่ตรงเกณฑ์ไม่แตะอะไรอีก ⚠️ [E-12] Pipeline ก่อนหน้าผ่านครบห้า stage โดยไม่มีคนแตะ แต่บันทึกไม่ได้ระบุว่ารอบนั้นแก้ hyperparameter ⚠️ [E-12]
- ช่องงานของ 9 ticket ติ๊กแล้ว 66 ช่อง และเปิดอยู่ 1 ช่อง คือการดู panel ของ Grafana ด้วยตา ⚠️ [E-13]
- การรัน CI จริงจับรายงานเขียวที่ผิดของ agent ได้ เช่น stage test รันจบใน CI ไม่ได้มาสองรอบงาน ⚠️ [E-25]

ทุกผลจาก pipeline เป็นบันทึกในเอกสารและ commit message ตรวจกับ GitLab ไม่ได้ ✅ [E-24] รายละเอียดอยู่ใน [results.md](results.md)

## สถานะ

- งานหยุดที่ commit ล่าสุดวันที่ 2026-08-17 ✅ [E-3]
- เป็น POC และ spec ไม่รวมการ deploy ไปเครื่องอื่น ⚠️ [E-36]
- Handbook มี tag รุ่น 0.1.0 ในเครื่องแล้ว ✅ [E-23] แต่ release note ยังเขียนว่าร่างและยังไม่ tag ⚠️ [E-39]
- สถานะบน GitLab ของ commit ช่วงท้าย: ไม่พบหลักฐาน ⚠️ [E-37]
- เว็บนำเสนอและสคริปต์พูดมีอยู่ใน folder แยก ⚠️ [E-42] การนำเสนอจริงและการเผยแพร่ handbook ออกนอกเครื่อง: ไม่พบหลักฐาน

## Tech stack

Python, Dagster, MLflow, DVC, Polars, PyTorch, Transformers, FastAPI, uvicorn, MinIO, Postgres, Prometheus, Grafana, Loki, Grafana Alloy, Docker Compose, GitLab CI, uv, ruff, pytest, Eleventy, Playwright, Mermaid, Pagefind

## English summary

A personal proof of concept on one Mac, not used in production, built to test whether a chosen MLOps stack connects from a git push to a served prediction. ⚠️ [E-36]
76 of 78 non-merge commits carry a Claude trailer, which shows AI co-authorship but not its share. ✅ [E-5]
The repository holds a 13-service Compose stack ✅ [E-9] and a Thai handbook of 206 web pages. ✅ [E-21]
Pipeline results come from the project's own notes and could not be rechecked against GitLab. ✅ [E-24]
After the proof of concept, the owner had an agent build a presentation site and a talk script from the handbook. ⚠️ [E-42]
