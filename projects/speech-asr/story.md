# Speech ASR: เรื่องเล่า

As of: 2026-11-02

## ที่มา

ที่มาของโจทย์: ไม่พบหลักฐาน สรุปผลงานเล่าว่างานสายนี้เป็น stack ต่อเนื่อง เริ่มจากสร้าง dataset เสียงคอลเซ็นเตอร์ ไปฝึกโมเดล แล้วเสิร์ฟเป็น service ⚠️ [E-2]

เรื่องทั้งหมดรู้จากการที่เจ้าของงานให้ Claude สำรวจ server เพื่อทำสไลด์แนะนำผลงาน แล้วนำสรุปกลับมาในอีก session ⚠️ [E-2] ลำดับจึงเล่าจากสรุปนั้น ไม่ใช่จากบันทึกระหว่างทำงาน

## Timeline

| ช่วง | งาน | เกรด |
|---|---|---|
| 2026-03-16 | สร้าง folder และไฟล์ dependency ของ Porjai-Whisper-TH บน Mac | ⚠️ [E-13] |
| 2026-03-26 | ดาวน์โหลดสคริปต์ export dataset จากแชต ChatGPT | ⚠️ [E-13] |
| มี.ค. ถึง เม.ย. 2026 | Speech Role Dataset ตามสรุปผลงาน | ⚠️ [E-2] |
| เม.ย. 2026 | ASR training ตามสรุปผลงาน | ⚠️ [E-2] |
| พ.ค. 2026 | VibeVoice-ASR Service ตามสรุปผลงาน | ⚠️ [E-2] |
| 2026-06-30 | สรุปผลงานเข้ามาใน session บน Mac | ✅ [E-3] |
| 2026-07-01 | export สไลด์ผลงานที่มีงาน ASR | ⚠️ [E-13] |
| 2026-07-07 | ไฟล์ล่าสุดใน folder ฝึกโมเดล ตามเอกสารที่เขียนภายหลัง | ⚠️ [E-8] |

ช่วงเวลาของ Thai call center ASR API, VibeVoice-ASR benchmark, Porjai-Whisper-TH และ ASR Benchmark: ไม่พบหลักฐาน

## อุปสรรค

อุปสรรคเหล่านี้มาจากสรุปผลงาน ไม่ใช่คำบอกเล่าของเจ้าของงานในงานนี้ ⚠️ [E-2]

- loader เดิมของ VibeVoice-ASR โหลดโมเดลไม่ได้ ⚠️ [E-2]
- benchmark สรุปว่าไม่ควรใช้ VibeVoice-ASR บน infra เดิม ⚠️ [E-2]
- ASR Benchmark ส่วนใหญ่รันไม่สำเร็จ ⚠️ [E-2]

## การแก้ปัญหา

- แยก gateway กับ worker ให้ service ของ VibeVoice-ASR และเตรียม HPA, Prometheus, runbook และการปล่อยงานเป็นขั้น ⚠️ [E-2]
- ใช้ LoRA กับ Whisper เพื่อแก้เรื่องตัวเลข ชื่อ และ hallucination ⚠️ [E-2]
- ฝั่ง Mac เหลือสคริปต์ที่แปลงไฟล์ JSONL ของ train, valid และ test เป็น folder ที่ Whisper ใช้ได้ ✅ [E-11]

folder ทดลองวัด WER บน Mac ไม่นับเป็นส่วนของงานนี้ ตาม spec ของ Storybook
