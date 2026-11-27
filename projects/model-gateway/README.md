# Model Gateway

As of: 2026-11-02

เอกสารชุดนี้: [เรื่องเล่า](story.md), [สถาปัตยกรรม](architecture.md), [การตัดสินใจ](decisions.md), [ผลลัพธ์](results.md), [บทเรียน](lessons.md)

## ปัญหา

องค์กรรัน LLM หลายโมเดลบน NVIDIA DGX B200 ภายใน ⚠️ [E-51] และมี client ภายในหลายตัว เช่น n8n และ Open WebUI ⚠️ [E-51] เป้าของงานนี้คือมี gateway เดียวที่แยกการใช้งานราย client เก็บ log ราย request และมีหน้าจอดูสุขภาพระบบ โดยไม่แก้ฝั่ง model server ⚠️ [E-6]

ปัญหานี้แบ่งเป็นสองช่วง ช่วงแรกคือการสร้างชั้นควบคุมในเดือน ก.ค. 2026 ช่วงที่สองคือการแก้ LiteLLM ที่รันจริงใน cluster ในเดือน ก.ย. ถึง ต.ค. 2026 ซึ่งเป็นคนละระบบกับ gateway ที่เขียนเอง ⚠️ [E-32]

## บทบาท

ตำแหน่ง: AI Engineer ⚠️ [E-54]

ช่วงแรก git ระบุชื่อเจ้าของงานได้เฉพาะ gateway ที่เขียนเอง โดย 17 จาก 21 commit ใช้ชื่อเจ้าของงาน ✅ [E-2] อีก 4 ตัวใช้ mailbox กลาง ✅ [E-2] สอง dashboard ไม่มี commit ที่ใช้ชื่อเจ้าของงาน 13 จาก 15 ตัวใช้ mailbox กลาง และอีก 2 ตัวเป็นของเพื่อนร่วมทีม ผู้เขียนจึงยังยืนยันไม่ได้ ⚠️ [E-1] จำนวน commit เป็นกิจกรรม ไม่ใช่ผลงาน

ช่วงที่สองเจ้าของงานตัดสินเมื่อ 2026-09-28 ว่าตนเป็นเจ้าของชั้น LiteLLM ส่วน nginx ด้านหน้าเป็นของเพื่อนร่วมทีม ⚠️ [E-31] ใครติดตั้ง LiteLLM ตัวนี้ครั้งแรก: ไม่พบหลักฐาน ⚠️ [E-32]

## Our Contribution

งานเดือน ก.ค. ใน gateway ที่ commit ใช้ชื่อเจ้าของงาน:

- gateway แบบ all-in-one บน Next.js ขนาด tree ปัจจุบัน 5,274 บรรทัด 13 route 5 หน้า ✅ [E-11] รวมงานใต้ mailbox กลาง 4 commit ✅ [E-2]
- virtual key เก็บเป็น hash พร้อมจำกัดโมเดล, budget และ rpm ✅ [E-12]
- alias ของโมเดลชุดเดียวกับ config ของ LiteLLM เดิมครบ 21 ชื่อ ✅ [E-13]
- monitoring ราย GPU, host, container และ model health ⚠️ [E-55]

งานเดือน ก.ค. ที่ยังยืนยันผู้เขียนไม่ได้:

- alert strip และแผง traffic ใน gateway อยู่ใน commit ใต้ mailbox กลาง ✅ [E-14]
- dashboard สองตัวที่ออกแบบให้อ่าน log ของ LiteLLM ⚠️ [E-47] commit ใช้ mailbox กลาง ⚠️ [E-1]
- runbook และ config ของ LiteLLM แบบ VM, แบบแพลตฟอร์ม และ Langfuse stack อยู่ในโฟลเดอร์ไม่มี git ⚠️ [E-7]

งานเดือน ก.ย. ถึง ต.ค. เฉพาะส่วนที่เป็น gateway บน LiteLLM ที่รันจริง การ serve โมเดลอยู่ใน Project `gpu-platform`:

- เปลี่ยน retry โดยไม่ restart แตะ `retry_policy` ของ LiteLLM และ `num_retries` ของ OCR deployment หนึ่งตัว ⚠️ [E-35] บันทึกไม่ได้ระบุผู้ลงมือ และ commit ที่เกี่ยวข้องแก้เฉพาะเอกสาร ⚠️ [E-53]
- เพิ่ม model entry ของ OCR หนึ่งรายการผ่าน API ของ LiteLLM แทนการแก้ ConfigMap ⚠️ [E-33]
- อ่าน log ของ nginx เพื่อนับ client abort ก่อนตัดสินเรื่อง downtime โดยไม่แก้ nginx ⚠️ [E-38]
- เพิ่ม pass-through 2 route และ virtual key จำกัดขอบเขตใน DB ของ LiteLLM ⚠️ [E-40]
- สร้าง Role อ่านอย่างเดียวใน namespace ของ gateway ⚠️ [E-40]
- ออก key จำกัดสองโมเดลบน LiteLLM ให้งานประเมิน ⚠️ [E-40]
- เขียนแผน change 4 ฉบับ และ ticket 2 ใบ ✅ [E-44]

งานทีมที่ไม่เคลม ได้แก่ model server และการ serve บน GPU ซึ่งอยู่ใน Project `gpu-platform`, nginx ด้านหน้า ⚠️ [E-31] และการย้าย LiteLLM ขึ้น cluster ⚠️ [E-32] ทีม OCR เป็นผู้วัดตัวเลขก่อนและหลังของ retry ⚠️ [E-36] ผู้เขียน monitor service ฝั่ง GPU server: ไม่พบหลักฐาน

## การใช้ AI agent

AI agent ลงมือเขียนโค้ด runbook และคำสั่งตรวจ ส่วน build brief ของ gateway เขียนเป็นคำสั่งให้ Claude Code สร้างแอปเดียวทั้งชุด ผู้เขียน brief ยืนยันไม่ได้เพราะไฟล์ไม่มี git ⚠️ [E-56] commit ใต้ mailbox กลางใน dashboard สองตัวมี trailer ของ Claude ครบ 10 จาก 10 และ 3 จาก 3 ✅ [E-14] ใน gateway มี 4 จาก 21 ตัว และทั้ง 4 ตัวอยู่ใต้ mailbox กลาง ซึ่งไม่ได้พิสูจน์ว่าอีก 17 ตัวเขียนด้วยมือ ✅ [E-14]

ช่วง 2026-07-14 ถึง 2026-07-16 มีการเปิดหน้าจอจริงผ่าน browser automation ตาม snapshot ⚠️ [E-18] เหลือไฟล์ snapshot 126 ไฟล์ ✅ [E-15] โฟลเดอร์งานมีไฟล์กำกับ agent 8 ไฟล์ รวม agent ตรวจ deploy และ rule ✅ [E-16]

transcript ของช่วงนี้ไม่เหลือ และ prompt index ของ Claude Code กับ Codex มีข้อความสั่งงานตาม path ของงานนี้ 0 รายการ ส่วนที่เหลือคือ memory 3 ไฟล์ ✅ [E-17] จึงแยกไม่ได้ว่าการตัดสินใจเดือน ก.ค. ข้อใดมาจากเจ้าของงาน และข้อใด agent เสนอแล้วเจ้าของงานรับ ส่วนที่เอกสารแสดงคือมีผลทดสอบที่คนยืนยันและคำถาม 4 ข้อที่รอคนตัดสิน ⚠️ [E-43]

ช่วงที่สอง การเรียก admin API จนถึง 2026-09-28 บันทึกว่าเจ้าของงานอนุมัติแต่ละรอบในฐานะเจ้าของ LiteLLM และอนุมานได้ว่า agent เป็นผู้รันคำสั่ง ⚠️ [E-45] แผน retry เจ้าของงานอนุมัติตามข้อแนะนำ ⚠️ [E-35] หลังจากนั้นมีบันทึกการอนุมัติเฉพาะบาง change เช่น Role อ่านอย่างเดียว ⚠️ [E-40]

## ผลลัพธ์เด่น

- retry ของ LiteLLM ต่อ 16 concurrent ลดจาก 38 เหลือ 16 upstream attempts ⚠️ [E-36] และ client ได้ 429 เร็วขึ้นจาก 6.3-7.3 เป็น 0.08-0.20 วินาที ⚠️ [E-36] แต่ request ที่ได้ 200 ลดจาก 9 เหลือ 4 จาก 16 ⚠️ [E-36] ทีม OCR วัดด้วยงานสังเคราะห์
- เลื่อน change ที่ต้อง restart ออกไป เพราะ log ช่วงราว 2.5 วันมี client abort 1 ครั้งจาก 60,000-70,000 request ⚠️ [E-38]
- gateway เปิดหน้าจอจริงและ DB เชื่อมต่อได้ใน snapshot ⚠️ [E-18] และ alert strip แสดงผลบนหน้าจอจริง ⚠️ [E-21] pipeline สำเร็จ 20 จาก 20 ✅ [E-2] แต่ pipeline ไม่รอ rollout จึงไม่ใช่หลักฐานว่าระบบรัน ✅ [E-26]

ผลที่ยังไม่เกิด gateway ที่เขียนเองไม่มีหลักฐานว่า client จริงย้ายมาใช้ ใน snapshot สุดท้าย request ผ่าน gateway เป็น 0 ใน 24 ชั่วโมง ⚠️ [E-18] ขณะที่ router ฝั่ง GPU นับ 20,000-30,000 request ตั้งแต่ 05:00 ตามป้ายบนหน้าจอ ⚠️ [E-19]

รายละเอียดและข้อจำกัดอยู่ใน [results.md](results.md)

## สถานะ

- gateway ที่เขียนเอง: commit ล่าสุด 2026-07-16 ✅ [E-4] โค้ดในเครื่องตรงกับ GitLab ครบ 62 ไฟล์ที่เทียบ ✅ [E-3] ยังรันอยู่หรือไม่: ไม่พบหลักฐาน
- dashboard สองตัว: กิจกรรมล่าสุด 2026-07-14 ✅ [E-4]
- LiteLLM แบบ VM และแบบแพลตฟอร์ม: ไม่พบหลักฐานการ deploy ⚠️ [E-7]
- Langfuse stack: ไม่พบหลักฐานการ deploy ⚠️ [E-49]
- LiteLLM ใน cluster: commit ล่าสุดที่กล่าวถึงคือ 2026-10-28 ⚠️ [E-40] การตรวจเพื่อจัดทำ Storybook นี้ไม่ได้เข้าไปตรวจซ้ำ
- การยกเลิกงานเมื่อ client หลุดยังไม่ทำตามบันทึกล่าสุด ⚠️ [E-37]

## Tech stack

Next.js 14.2.35, React 18.3.1, TypeScript 5.5.3, node-postgres 8.13.1, Node 22 ✅ [E-42]

Deploy: Kubernetes และ GitLab CI ✅ [E-26]

ระบบรอบข้าง: Postgres ✅ [E-42], Prometheus ✅ [E-28], DCGM, LiteLLM, Langfuse, ClickHouse, MinIO และ Redis ✅ [E-50], nginx ⚠️ [E-31]

โมเดลที่ gateway รับ: Gemma 4, DeepSeek V4 Flash, Step-3.7 Flash, UI-TARS 1.5, Qwen 3.6 และ OCR model ขององค์กร ✅ [E-50]

Hardware: NVIDIA DGX B200 ⚠️ [E-51]

## English summary

A single-container model gateway, admin console, and GPU monitoring app was built in-house. ⚠️ [E-8] Its commits span three days, ✅ [E-4] AI agents took part, ✅ [E-14] and the owner's name is on 17 of its 21 commits. ✅ [E-2]
No evidence shows that real clients moved to it, and the last snapshot shows zero requests in 24 hours. ⚠️ [E-18]
The owner later took ownership of the LiteLLM layer that runs in the cluster. ⚠️ [E-31]
A retry change there cut upstream attempts from 38 to 16 in a synthetic test by the OCR team, while 200 responses fell from 9 to 4 of 16. ⚠️ [E-36]
Model serving and the front nginx are team work and are not claimed here. ⚠️ [E-31]
