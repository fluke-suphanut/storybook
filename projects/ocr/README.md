# OCR

As of: 2026-11-02

เอกสารชุดนี้: [เรื่องเล่า](story.md), [สถาปัตยกรรม](architecture.md), [การตัดสินใจ](decisions.md), [ผลลัพธ์](results.md), [บทเรียน](lessons.md)

## ปัญหา

ระบบนี้อ่านเอกสารสแกนขององค์กร เช่น ทะเบียนบ้านและเอกสารคดี แล้วให้ LLM สกัดค่าตาม doc type ที่ admin ตั้งไว้ จากนั้นคนตรวจบนหน้าจอแบบ split-view ก่อนส่งค่าออก ⚠️ [E-37] ปลายทางคือระบบหลักของข้อมูลบุคคล ⚠️ [E-25]

ปัญหาที่ ADR หลายฉบับกลับมาพูดถึงคือค่าที่ผิดแล้วดูปกติ ⚠️ [E-24] กฎเดิมกันแค่ค่าว่าง จึงไม่กันค่าแบบนี้ ⚠️ [E-25] ราวครึ่งหนึ่งของ record ที่รอ sync วันหนึ่งมีค่า OCR อ่านผิด ซึ่งถ้าส่งออกจะแทนชื่อที่ถูกอยู่แล้ว ⚠️ [E-25]

## บทบาท

ตำแหน่ง: AI Engineer ⚠️ [E-57] เอกสารเรียกฝั่งนี้ว่าทีม OCR pipeline ซึ่งแยกจากทีม model-serving ⚠️ [E-44]

repo เริ่มโดยเพื่อนร่วมทีมเมื่อ 2026-05-02 และ commit แรกของเจ้าของงานคือ 2026-05-20 ✅ [E-2] ตั้งแต่ มิ.ย. commit ใน repo หลักเกือบทั้งหมดมาจากเจ้าของงาน ✅ [E-2]

จำนวนด้านล่างเป็นกิจกรรม ไม่ใช่ผลงาน นับทุก branch และไม่รวม merge commit เจ้าของงานมี 609 จาก 628 commit ใน repo หลัก และ 92 จาก 103 commit ใน repo deploy ส่วน clone เก่าเป็นประวัติชุดเดียวกันจึงไม่นับซ้ำ ✅ [E-1] อีก 4 commit ใน repo deploy อยู่ใต้ mailbox กลาง จึงเป็นของเจ้าของงานได้แค่ระดับอนุมาน ⚠️ [E-49]

บรรทัดที่เหลืออยู่นับด้วย git blame เฉพาะไฟล์ `.py`, `.ts`, `.tsx` ของแอปบน `main` ไม่รวม build output และ migration จากทั้งหมด 169,183 บรรทัด 70.1% มาจาก commit ของเจ้าของงานหลัง snapshot, 29.5% มาจาก snapshot และ 0.5% มาจากคนอื่น ✅ [E-6] commit แรกของเจ้าของงานคือ snapshot ขนาด 356 ไฟล์ ✅ [E-3] จึงแยกไม่ได้ว่างานก่อน 2026-05-20 ใครเขียนส่วนใด และบรรทัดกลุ่มนี้ไม่นับเป็นของเจ้าของงาน ⚠️ [E-4]

## Our Contribution

งานที่พิสูจน์จาก git ว่าเจ้าของงานทำหลัง snapshot โดยใช้ AI agent ลงมือ:

- ระบบ re-run หน้าในชุดใหญ่ที่ล้มเพราะ gateway ล่ม และการแยกคำขอที่ถูกปฏิเสธออกจาก outage ✅ [E-18]
- การค้นภาษาไทยด้วย `pg_trgm` และการปิด parameter ใน log ของฐานข้อมูลฝั่ง API ✅ [E-18]
- ขยาย gate ตรวจก่อนส่งงานจากสคริปต์ 88 บรรทัดใน snapshot เป็น 21 ขั้น โดยบน `main` สคริปต์นี้มี 823 บรรทัด และ 759 บรรทัดมาจาก commit ของเจ้าของงานหลัง snapshot ✅ [E-19]
- ฟังก์ชัน test บน `main` มี 4,257 ตัว นับแบบ static จาก blame 3,146 ตัวมาจาก commit ของเจ้าของงานหลัง snapshot และ 1,096 ตัวมาจาก snapshot ✅ [E-19] ส่วนหลังแยกผู้เขียนไม่ได้ ⚠️ [E-4]
- job `pii-gate` ใน CI และชุดตรวจ build กับ schema ใต้ `ops` ✅ [E-21]
- ข้ามการเรียก OCR endpoint ระยะไกลแบบ text-only เมื่อ doc type ต้องใช้ layout หรือเมื่อ engine คือ PP-OCRv5 ส่วน doc type แบบ text-only ยังเรียกอยู่ ✅ [E-18]
- ADR 7 ไฟล์ และรหัสการตัดสินใจ 53 รหัสจาก 166 รหัสซึ่งเกิดหลัง snapshot ✅ [E-16] อีก 113 รหัสอยู่ในเอกสารของ snapshot แล้ว ✅ [E-16] จึงแยกผู้เขียนไม่ได้ ⚠️ [E-4]

งานที่เอกสารบอกว่าทำโดยฝั่งนี้ และ git สนับสนุนแต่ไม่ได้วัดผลซ้ำ:

- กฎ fill-only สำหรับค่าที่คนยังไม่ตรวจ ⚠️ [E-25]
- guard ที่ปฏิเสธการ sync จากเอกสารแม่และจากสถานะที่ไม่ควร sync ⚠️ [E-26] และการแก้ workflow n8n ให้ถือค่าที่ worker กันไว้ ⚠️ [E-27]
- สัญญาณ value doubts ที่ส่งค่าน่าสงสัยเข้า review ⚠️ [E-28]

งาน OCR นอก repo หลัก ซึ่งไม่มี source บนเครื่องนี้ จึงเคลมได้เพียงระดับเอกสาร:

- fine-tune Surya สำหรับภาษาไทย เจ้าของงานแจ้งว่าผลงานนั้นขึ้น production ⚠️ [E-62] บันทึกการรันซ้ำเมื่อ 2026-09-08 ยืนยันว่า script ใน folder เทรนของเจ้าของงานคือที่มาของ checkpoint ที่ให้บริการอยู่ ⚠️ [E-60] เอกสารของ node ระบุว่าโมเดล Surya ที่ให้บริการเป็นโมเดล fine-tune ⚠️ [E-61] ผู้เขียน script และผู้เทรนรอบแรกยืนยันจาก git ไม่ได้ ⚠️ [E-63]
- microservice EasyOCR Layout + Gemma มีเพียงสรุปผลงานของ agent เป็นเบาะแส ⚠️ [E-63] บนเครื่องนี้ไม่พบ source จึงไม่เคลมตัวเลข ⚠️ [E-64]
- OCR Benchmark ที่เทียบ Typhoon OCR, GLM-OCR และ Gemma มีเพียงสรุปผลงานเดียวกันเป็นเบาะแส จึงไม่เคลมผล ⚠️ [E-63]
- ชุดวัด OCR ลายมือไทยรุ่นหลัง มี commit ของเจ้าของงาน 2 ตัว ✅ [E-66] และยังไม่มีโมเดลผ่านเกณฑ์ครบทุกช่อง ⚠️ [E-67]

งานทีมที่ไม่เคลม git identity อื่น 3 ชุดซึ่งใช้ชื่อ mailbox เดียวกัน เขียน design ฉบับแรก, UI spec, prototype, pipeline CI ตัวแรก และ LDAP login ✅ [E-5] อีก 7 commit ใน repo หลักอยู่ใต้ identity ของเครื่องมือ จึงไม่นับเป็นของเจ้าของงาน ✅ [E-1] เพื่อนร่วมทีมเปลี่ยน base image เมื่อ 2026-11-01 ✅ [E-11] โดย commit message ระบุว่าเพื่อปิด CVE ⚠️ [E-50] ทีม model-serving ดูแล host, GPU และ deployment ของ Surya ซึ่งเป็น OCR engine หลัก และเป็นผู้แก้ OOM ของ Surya ⚠️ [E-44]

งาน OCR ที่ทำใน ECM อยู่ใน Project `ecm` และไม่นับที่นี่ ✅ [E-42]

## การใช้ AI agent

AI agent ลงมือเขียนโค้ด เอกสาร และสคริปต์ โดย commit ของเจ้าของงานมี trailer ของ Claude 592 จาก 609 ใน repo หลัก และ 85 จาก 92 ใน repo deploy ✅ [E-7]

เจ้าของงานกำหนดเป้า เลือกทาง และอนุมัติ ในสี่ session หลักของ Claude ช่วง 2026-09-11 ถึง 2026-10-22 เจ้าของงานพิมพ์ข้อความ 403 ครั้ง ส่วน agent ถามคำถามแบบเลือก 17 ครั้งและได้ผลที่ไม่เป็น error 16 ครั้ง ✅ [E-8] agent เรียก tool 6,779 ครั้งและเปิด subagent 351 ครั้ง โดยไม่นับ tool ที่ subagent เรียกเอง ✅ [E-8] ตัวเลขนี้ไม่รวม Codex และแสดงการกำกับงาน ไม่ได้พิสูจน์คุณภาพการตัดสินใจ

บันทึกที่ระบุชื่อเจ้าของงานเป็นผู้ตัดสินมีเรื่องการจัด branch และลำดับ deploy ⚠️ [E-17] การแก้ workflow บน production โดย agent เกิดเมื่อเจ้าของงานอนุมัติเป็นรอบ ⚠️ [E-47] การ push ที่ทำให้ deploy ต้องได้คำอนุมัติจากเจ้าของงาน ⚠️ [E-41]

กลไกกำกับ agent มีไฟล์นิยาม agent 24 ไฟล์, hook 10 ไฟล์ และ rule 8 ไฟล์ใน repo ✅ [E-21] และมี 6 commit test ที่หัวข้อระบุว่าเป็นการตรวจแบบ independent ✅ [E-46]

ประวัติ session มีสองที่เก็บ Codex มี 40 session ที่เริ่มใน repo หลัก แบ่งเป็น session หลัก 21 และ subagent 19 ช่วง 2026-05-15 ถึง 2026-10-08 เรียก tool ระดับบนสุด 4,510 ครั้ง โดยไม่นับคำสั่งที่ซ้อนใน tool ✅ [E-53] Claude เริ่ม 2026-09-11 ⚠️ [E-9] ระหว่าง 2026-05-29 ถึง 2026-09-10 ไม่พบ transcript ในทั้งสองที่เก็บ ทั้งที่ commit ของเจ้าของงานช่วงนั้น 191 commit มี trailer ของ Claude ทุก commit ✅ [E-55] แต่ดัชนี prompt ยังเก็บข้อความที่เจ้าของงานพิมพ์ก่อน 2026-09-11 จำนวน 149 รายการ ✅ [E-58]

tool call ของ Codex เรียก patch บน 98 path ใน 5 session โดย 45 path อยู่ใน worktree ของ session เดือน พ.ค., 27 path เป็นเอกสารปฏิบัติการ, 11 path เป็นโค้ดแอป และ 15 path เป็นไฟล์อื่น ✅ [E-54] นี่บอกเพียงว่า path ใดถูกเรียก patch ไม่ได้ตรวจว่า patch สำเร็จ ไม่ได้บอกว่าโค้ดนั้นเหลืออยู่ใน repo และไม่นับไฟล์ที่แก้ผ่านคำสั่ง shell ✅ [E-54]

session ของ Codex แสดงกิจกรรมและวันที่ของ agent แต่ metadata ไม่บอกว่าใครตัดสินอะไร การตรวจเพื่อจัดทำ Storybook นี้อ่านเฉพาะข้อความพิมพ์ในดัชนี prompt แบบปิดตัวเลข ซึ่งระบุผู้ตัดสินได้บางข้อ ⚠️ [E-59] การตัดสินใจก่อน 2026-09-11 ส่วนใหญ่จึงยังแยกไม่ได้ว่ามาจากเจ้าของงานหรือ agent เสนอแล้วเจ้าของงานรับ ⚠️ [E-9]

## ผลลัพธ์เด่น

- คำค้นชื่อจังหวัดที่เคยคืน 0 ทั้งที่มี 200-300 เอกสารที่มีคำนั้น ถูกแก้ด้วยการค้นแบบ trigram ⚠️ [E-22]
- gate เดิมจับหน้าที่มีค่าผิดได้ 0% หลังเพิ่ม value doubts จับได้ราว 23% จาก replay ราว 250 หน้า ⚠️ [E-28]
- การตรวจ grounding ติด flag บน 1,300-1,400 ช่อง และถูกเปลี่ยนเป็นข้อสังเกต กฎที่แก้แล้วเคลียร์ flag ได้ราว 97% และยังมี 40-50 ช่องที่ถือ flag อยู่ ⚠️ [E-24]
- บน verify stack ด้วยเอกสารสังเคราะห์ 8 หน้าของ doc type ที่ต้องใช้ layout การข้ามการเรียก endpoint นี้ลดเวลาทั้งชุดจาก 114.9 s เป็น 63.0 s ⚠️ [E-29]

ยังไม่มีตัวเลขความแม่นยำที่อ้างได้ เพราะชุด reference ยังคีย์ได้ 0 จาก 200 หน้า ⚠️ [E-15] รายละเอียดอยู่ใน [results.md](results.md)

## สถานะ

- ระบบรันแบบ pilot และยังไม่อนุมัติขยาย go-live เอกสารสถานะที่วัดซ้ำล่าสุด 2026-10-22 ระบุคะแนน 60/100 ตามเกณฑ์ production-audit ซึ่ง agent ประเมิน และ blocker เปิด 9 ข้อ ⚠️ [E-14]
- build ล่าสุดที่เอกสารยืนยันบน production คือ 2026-10-21 ⚠️ [E-13] pipeline ของ build นั้นผ่าน และรอบตามตารางหลังจากนั้นไม่ได้ตรวจ build ซ้ำ ✅ [E-12]
- commit ล่าสุดของเจ้าของงานคือ 2026-10-22 ✅ [E-2]
- GitLab project ปัจจุบันของ repo ทั้งสองสร้างเมื่อ 2026-07-08 และมี MR รวม 1 ตัว issue 0 ตัว MR ตัวนั้นเจ้าของงานเปิด คนอื่นกด merge และไม่มี comment ✅ [E-10] project ก่อนหน้ามี MR 6 ตัว ในนี้ 3 ตัวของเจ้าของงานถูกคนอื่น merge โดยไม่มี comment ✅ [E-10] ใน project ปัจจุบันจึงไม่พบ comment หรือ approval จากคนอื่น ซึ่งไม่ได้แปลว่าไม่เคยมีการรีวิว ⚠️ [E-51]

## Tech stack

Web: React 19, Vite 6, Tailwind 3, TanStack Query ✅ [E-39]

API และ worker: Python, FastAPI, SQLModel, Alembic, Celery, httpx ✅ [E-39]

ระบบรอบข้าง: Postgres, Redis, n8n, MSSQL ⚠️ [E-37] Kubernetes, GitLab CI ✅ [E-40]

OCR และ LLM: Surya เป็น OCR engine หลัก, PP-OCRv5 เป็น candidate, Gemma 4 สกัดค่า และ LiteLLM เป็น gateway ⚠️ [E-52] ทั้งหมดเป็น service ระยะไกล ไม่มี library OCR ใน worker ✅ [E-39]

## English summary

The OCR system reads the company's scanned documents, extracts fields with an LLM per document type, and lets a person review them before any sync. ⚠️ [E-37]
Three non-owner git identities that share one mailbox name wrote the first design, UI spec, prototype, first CI pipeline, and LDAP login, ✅ [E-5] and another team runs the model hosts and the Surya deployment. ⚠️ [E-44]
The owner directed AI agents on Thai search and outage re-run, ✅ [E-18] and extended the verification gate after the snapshot commit. ✅ [E-19] The owner reports that his Thai Surya fine-tune reached production, ⚠️ [E-62] and node records tie the served weights to a script in his training folder. ⚠️ [E-60]
Internal documents credit this work with the sync safety rules and review signals, ⚠️ [E-25] and service figures from them were not re-measured, so each one carries a warning grade. ⚠️ [E-24]
No accuracy figure can be claimed yet because the reference set stands at 0 of 200 pages, and go-live expansion is not approved. ⚠️ [E-15]
