# Speech ASR: สถาปัตยกรรม

As of: 2026-11-02

## ระบบ

ภาพรวมตามสรุปผลงาน ⚠️ [E-2]

```text
เสียงคอลเซ็นเตอร์ -> Speech Role Dataset -> Whisper + LoRA training -> Thai call center ASR API
VibeVoice-ASR -> benchmark -> VibeVoice-ASR Service
```

แผนภาพนี้เรียงจากคำอธิบายในสรุป ไม่ได้ตรวจจากโค้ด ส่วนการเชื่อมต่อจริงระหว่างแต่ละงาน: ไม่พบหลักฐาน

## ส่วนประกอบ

- Speech Role Dataset: แยกช่องเสียง, VAD, ถอดเสียงด้วย Typhoon-Whisper, ตรวจคุณภาพและ PII, คัด route เป็น accept, silver, review และ reject ⚠️ [E-2]
- สคริปต์ export: อ่าน JSONL ของ train, valid และ test แล้วเขียน `metadata.csv`, ไฟล์ JSONL ของแต่ละ split และ folder เสียง ✅ [E-11] แถวที่ไม่มีข้อความ ไม่มี path เสียง หรือหาไฟล์เสียงไม่พบจะถูกข้าม ส่วน `qa_status` ถูกเก็บเป็นคอลัมน์และไม่ได้ใช้กรอง ✅ [E-10]
- ASR training: PEFT LoRA บนฐาน `biodatlab/typhoon-whisper` วัดด้วย jiwer และ pythainlp ⚠️ [E-2]
- Thai call center ASR API: ส่งไฟล์เสียงแล้วได้ข้อความไทยกลับพร้อมเวลากำกับ ⚠️ [E-4]
- VibeVoice-ASR Service: FastAPI, Celery, Redis และ Kubernetes แยก gateway กับ worker ⚠️ [E-2]

## การ deploy

สรุปผลงานระบุว่างานทำบน NVIDIA DGX-B200 ⚠️ [E-2] และ service ใช้ Kubernetes, HPA และ Prometheus ⚠️ [E-2] manifest, config และ runbook ไม่อยู่บน Mac จากการค้นชื่อไฟล์ ✅ [E-1] รายละเอียดการ deploy: ไม่พบหลักฐาน
