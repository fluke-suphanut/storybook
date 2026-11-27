# GPU Platform

As of: 2026-11-02

เอกสารชุดนี้: [เรื่องเล่า](story.md), [สถาปัตยกรรม](architecture.md), [การตัดสินใจ](decisions.md), [ผลลัพธ์](results.md), [บทเรียน](lessons.md)

## ปัญหา

องค์กรใช้เครื่อง NVIDIA DGX B200 ⚠️ [E-41] เครื่องเดียวร่วมกันหลายทีม และเครื่องนี้มีงาน production ของคนอื่นรันอยู่ ⚠️ [E-4] งานสำรวจครั้งแรกอ่านได้ไม่ครบทุกส่วนเพราะสิทธิ์จำกัด ⚠️ [E-5] และรายงานนั้นมีรายการแก้ไขและบันทึกต่อท้ายอีก 57 รายการ ✅ [E-6]

ปัญหาที่เจ้าของงานรับมาแก้มีสองชั้น ชั้นแรกคือ deploy และปรับโมเดลบนเครื่องที่ใช้ร่วมกันโดยไม่กระทบงานของคนอื่น ชั้นที่สองคือสร้างทางทำซ้ำได้สำหรับ train, บันทึก และ serve โมเดลขนาดเล็กของเราเอง ⚠️ [E-19]

## บทบาท

ตำแหน่ง: AI Engineer ⚠️ [E-51]

จาก git เจ้าของงานเป็นผู้เขียนทุก commit คือ 434 จาก 434 ✅ [E-1] ตัวเลขนี้เป็นกิจกรรม ไม่ใช่ส่วนแบ่งผลงาน เพราะ AI agent เป็นผู้ลงมือส่วนใหญ่ และ repo นี้ไม่รวมงานของทีมอื่นบนเครื่อง จากเอกสาร เจ้าของงานเป็นหนึ่งในสองคนที่อนุมัติ plan ได้ ⚠️ [E-4] และเป็นผู้อนุมัติการตัดสินใจของงาน MLOps ส่วนการอนุมัติการใช้ข้อมูลตามแผนตั้งต้นเป็นของเพื่อนร่วมทีม ⚠️ [E-42]

## Our Contribution

งานที่ตรวจซ้ำได้ในการตรวจเพื่อจัดทำ Storybook นี้จาก git, test หรือ snapshot โดยใช้ AI agent ลงมือ:

- ปิดรูโหว่ของ guard ที่เคยปล่อยผ่านเมื่อไม่มี config ⚠️ [E-11] ตอนนี้ปฏิเสธชื่อ workload ที่ห้ามแตะแม้ไม่มี config ✅ [E-13]
- สร้างกลไกคุม agent คือ hook ที่ห้ามรูปแบบคำสั่งเสี่ยง 8 แบบ และ allowlist ที่ทุก entry ระบุผู้อนุมัติ ✅ [E-14]
- ย้าย Gemma 4 31B ไปการ์ดที่ประกาศไว้ ใช้เวลาจาก Scheduled ถึง Ready 181 วินาที ✅ [E-7] โดยบันทึกระบุว่าแก้ annotation เดียวและไม่ต้อง rollback ⚠️ [E-45]
- เขียน trainer, dataset builder และ test แบบ hermetic ที่รันซ้ำผ่านในการตรวจเพื่อจัดทำ Storybook นี้ ✅ [E-12]

งานด้านล่างอ่านจากเอกสารที่ agent เขียน จึงเป็นการอนุมาน ไม่ใช่ข้อพิสูจน์:

- สร้าง MLOps control plane, pipeline ข้อมูล, การ train และการ serve decision model ⚠️ [E-18] ⚠️ [E-24]
- วางการวัดโมเดลใหญ่กับเอกสารลายมือ และการเลือกโมเดลกรรมการสำหรับงาน QC ⚠️ [E-28] ⚠️ [E-29]

ข้อมูลที่เจ้าของงานแจ้ง และ Storybook นี้ยังไม่มีหลักฐานแยก:

- เจ้าของงานแจ้งว่าใช้ HashiCorp Vault, MLflow และ Airflow ในงานบน B200 ⚠️ [E-55] ส่วน MLflow กับ Airflow ตรงกับ pipeline ที่เอกสารของ agent บันทึกไว้ ⚠️ [E-20]

งานทีมที่ไม่เคลม ได้แก่ การย้าย model deployment เข้า k3s, HAMi ระดับคลัสเตอร์ และ monitoring กลาง ⚠️ [E-4] งาน retry และการเลื่อน cancel ของ LiteLLM อยู่ที่ [Model Gateway](../model-gateway/README.md) ที่เดียว การวัดโมเดลกับข้อมูล ECM เกิดในงาน ECM ซึ่งเป็นอีก Project ⚠️ [E-36]

## การใช้ AI agent

AI agent เขียนโค้ด เอกสาร แผน และ evidence โดย 429 จาก 434 commit มี trailer ของ Claude ✅ [E-2] รายงานสำรวจฉบับแรกเขียนโดย Claude Code ⚠️ [E-5] การเปลี่ยน production ครั้งแรกลงมือโดย Codex ⚠️ [E-8]

เจ้าของงานกำหนดเป้า เลือกทาง ตั้งเกณฑ์ผ่าน และอนุมัติการเปลี่ยนบนเครื่อง ⚠️ [E-42] ในประวัติ Claude Code ช่วง 2026-09-21 ถึง 2026-11-02 จำนวน 18 session หลัก เจ้าของงานพิมพ์ข้อความ 299 ครั้ง agent ถามคำถามแบบเลือก 131 ครั้ง และเรียก tool 5,633 ครั้ง โดยไม่นับ subagent ✅ [E-3] ยอดนี้ไม่รวม Codex อีก 11 session ช่วง 2026-10-07 ถึง 2026-10-28 ✅ [E-3] ตัวเลขนี้แสดงการกำกับงาน ไม่ได้พิสูจน์คุณภาพการตัดสินใจ

กฎของงานคือ agent อนุมัติเองไม่ได้ และมี agent แตะเครื่องได้ทีละตัว ⚠️ [E-15] ตั้งแต่ 2026-10-07 มี verifier แยกซึ่งถูกกำหนดให้ไม่แก้ไฟล์ ⚠️ [E-39] agent เป็นผู้บันทึกคำอนุมัติลงเอกสาร บทบาทของเจ้าของงานส่วนใหญ่จึงเป็นการอนุมานจากบันทึก ⚠️ [E-42] transcript ก่อน 2026-09-21 ไม่เหลือ ✅ [E-3] แต่ข้อความสั่งงานของเจ้าของงานช่วงก่อนหน้านั้นเหลือ 120 รายการ ✅ [E-52] ข้อความเหล่านี้ยืนยันบางข้อได้โดยตรง เช่น คำสั่งรื้อ monitoring ⚠️ [E-53]

## ผลลัพธ์เด่น

- Test แบบ hermetic ที่รันซ้ำเมื่อ 2026-11-02 จำนวน 7 ชุดผ่าน 670 ข้อ ตก 0 ข้อ ✅ [E-12] จากทั้งหมด 75 ชุดใน repo ✅ [E-46] ชุดที่เหลือส่วนใหญ่ไม่ได้รัน
- การย้าย Gemma 4 31B ใช้เวลาจาก Scheduled ถึง Ready 181 วินาที ✅ [E-7] และบันทึกระบุ restart 0 ครั้ง ⚠️ [E-45]
- decision model ได้ accuracy 0.9153 ซึ่งเป็นค่าดีที่สุดจาก 3 seed ของ arm ที่เลือก ค่าเฉลี่ยของ arm คือ 0.8701 เทียบ majority 0.8475 ⚠️ [E-22] แต่เมื่อวัดกับข้อมูล ECM จริง จับค่าผิดได้ 0 จาก 39 ⚠️ [E-25] ระบบทำงานครบ แต่โมเดลนี้ใช้งานไม่ได้
- งานเอกสารลายมือยังไม่มีโมเดลผ่านเกณฑ์ครบ Gemma 4 31B ซึ่งดีที่สุดผ่าน 2 จาก 5 ช่อง ⚠️ [E-29]

รายละเอียดและข้อจำกัดอยู่ใน [results.md](results.md)

## สถานะ

- สถานะบนเครื่องวันที่ 2026-11-02: workload ของเราที่ตั้งให้รันอยู่แสดง Ready ⚠️ [E-48] ⚠️ [E-49] Gemma 4 31B ตอบ health และ list model ได้ ⚠️ [E-48] นี่คือสิ่งที่เห็นในการอ่านครั้งเดียว ไม่ได้บอกเสถียรภาพหรือการใช้งานจริง บันทึกการตรวจ endpoint ก่อนหน้าคือ 2026-10-26 ⚠️ [E-34]
- โมเดลรอบแรกถูก ECM ปิดรอบวัดโดยไม่ใช้ ⚠️ [E-26] แผนชุดข้อมูลใหม่ยังอยู่ขั้นเตรียมในเครื่อง ⚠️ [E-32]
- การ fine-tune เอกสารลายมือยังเป็นร่าง ⚠️ [E-29]
- กรรมการ QC ตามผลที่ commit แล้วผ่านเกณฑ์ 1 จาก 2 โมเดล ขณะที่ต้องมีอย่างน้อย 3 กรรมการ จึงยังสร้าง label ไม่ได้ ⚠️ [E-28]
- งานจำนวนมากยังไม่ commit ✅ [E-31]
- MR และ pipeline: ไม่พบหลักฐาน repo นี้ไม่มี remote ✅ [E-38]

## Tech stack

แพลตฟอร์ม: NVIDIA DGX B200, CUDA, k3s, HAMi สำหรับแบ่งการ์ด, vLLM, LiteLLM, nginx ส่วน monitoring กลางของทีมใช้ Prometheus, Grafana และ DCGM ⚠️ [E-41]

MLOps: MLflow, Airflow, DVC, PostgreSQL ⚠️ [E-41]

ภาษาและเครื่องมือ: Python, Bash, Kubernetes manifest แบบ YAML ธรรมดา ⚠️ [E-41]

## English summary

The owner operated model serving and built a small MLOps path on an NVIDIA DGX B200 shared with other teams in the company, directing AI agents through a human approval gate. ⚠️ [E-15]
All 434 commits carry the owner's identity, which shows activity and not a share of the outcome, and cluster-level work belongs to the team. ✅ [E-1]
Seven hermetic test suites out of 75 in the repository were rerun for this record and passed, including the guard's own test suite. ✅ [E-12] ✅ [E-46]
The trained decision model beat a majority baseline in its pipeline but caught none of the wrong values in the measurement on real ECM data, so it was not adopted. ⚠️ [E-25]
Node status was read once on 2026-11-02 and covers only our own workloads. ⚠️ [E-48]
