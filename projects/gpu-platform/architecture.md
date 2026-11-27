# GPU Platform: สถาปัตยกรรม

As of: 2026-11-02

## ระบบ

เครื่อง NVIDIA DGX B200 ⚠️ [E-41] และคลัสเตอร์เป็นของทีม เอกสารนี้เล่าเฉพาะส่วนที่เป็น Our Contribution และไม่ระบุ topology ของเครื่องหรืองานของคนอื่น ⚠️ [E-4]

```text
workstation (Mac)
  ├─ เอกสาร, แผน, สคริปต์, test
  ├─ hook และ guard คุมคำสั่งของ agent
  └─ agent lane ที่รันเฉพาะชุดคำสั่งที่คนอนุมัติ
        │
        ▼
เครื่อง NVIDIA DGX B200 ที่ใช้ร่วมกัน (k3s)
  ├─ model deployment ของเรา ผ่าน LiteLLM
  └─ namespace MLOps
       ├─ control plane: PostgreSQL, MLflow, Airflow
       ├─ งาน GPU: train และ serve decision model
       └─ พื้นที่ไฟล์: dataset, checkpoint, artifact
```

สถาปัตยกรรมนี้มาจากเอกสารและ manifest ใน repo ⚠️ [E-41] การอ่านเครื่องวันที่ 2026-11-02 ยืนยันเฉพาะ model service ของเราและงาน MLOps ⚠️ [E-48] ⚠️ [E-49] ส่วนประกอบอื่นยังไม่ได้ตรวจ

## ส่วนประกอบ

Our Contribution:

**ชั้นควบคุมงานของ agent.** hook ปฏิเสธรูปแบบคำสั่งเสี่ยง 8 แบบ และ allowlist เก็บเฉพาะคำสั่งที่มีผู้อนุมัติกับวันที่ ✅ [E-14] node gate ทำให้คำสั่งที่แตะเครื่องต้องถามคน ยกเว้น agent lane ที่รันคำสั่งซึ่งตรงกับ allowlist ที่คนอนุมัติไว้ ⚠️ [E-15] pre-commit ของ repo นี้เรียก secret scan ที่เทียบค่าจริงใน diff และ test ของตัวสแกนผ่าน 30 ข้อ ✅ [E-12]

**Guard.** สคริปต์ตัดสิน path, การ์ด และชื่อ workload โดยไม่ต้องต่อเครือข่าย ✅ [E-13]

**MLOps control plane.** ไม่ใช้ GPU และอยู่ใน namespace ของตัวเอง ⚠️ [E-19] ใช้ไฟล์บนเครื่องผ่าน artifact address แทน MinIO ⚠️ [E-19]

**Pipeline ของ decision model.** Airflow เรียก pod สำหรับบันทึก dataset, train และเลือกโมเดล แล้วลงทะเบียนใน MLflow ⚠️ [E-20] ข้อมูลส่วนบุคคลไม่เข้า git และ MLflow เก็บเฉพาะ metric, param และรหัสเอกสาร ⚠️ [E-43]

**Serving.** decision model ตอบผ่าน API แบบ typed question ซึ่งเป็นสัญญาเดียวกันสำหรับโมเดลรุ่นถัดไป ⚠️ [E-19] การสลับรุ่นมีเงื่อนไขเทียบ majority และ rollback ⚠️ [E-24]

**Weights ของ decision model.** มีสำเนาบน workstation ขนาดรวม 647M ตรง checksum ครบ 5 ไฟล์ ✅ [E-33] ตัว weights เป็นของ upstream ไม่ใช่งานของเรา

งานทีม: คลัสเตอร์ k3s, HAMi, monitoring กลางที่ใช้ Prometheus, Grafana และ DCGM ⚠️ [E-41] และการย้าย deployment เข้าคลัสเตอร์ ⚠️ [E-4]

## การ deploy

กฎของงานคือการเปลี่ยนบนเครื่องใช้แผนหนึ่งฉบับต่อหนึ่งการเปลี่ยน และมีการอนุมัติจากคน ⚠️ [E-15] repo มีแผนใน commit 49 ฉบับ ✅ [E-17] manifest เป็น YAML ธรรมดาที่เก็บใน repo ⚠️ [E-41]

image ไม่ผ่าน registry แต่ build แบบ staged บนเครื่อง ตรวจ digest แล้ว import เข้า k3s ⚠️ [E-19]

Database dump ของ control plane รันทุกคืน ⚠️ [E-37]

CI/CD: ไม่พบหลักฐาน repo นี้ไม่มี remote ✅ [E-38] การตรวจก่อน commit ใช้ git hook ในเครื่อง ✅ [E-12]
