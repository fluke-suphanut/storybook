# MLOps Skeleton: สถาปัตยกรรม

As of: 2026-11-02

## ระบบ

ระบบเป็น loop เดียวบนเครื่องเดียว ไม่ใช่ platform สำหรับใช้งานจริง ⚠️ [E-36]

```text
git push
  -> GitLab CI บน Runner ในเครื่อง: lint, test, build, launch, acceptance
  -> Dagster: training_data -> prepared_features -> recorded_run -> promotion
  -> MLflow: Run และ Registered Model กับ Production alias
  -> FastAPI: ตาม alias และตอบพร้อมบอกว่าใช้ Registered Model ใด
  -> Prometheus และ Loki: Grafana แสดงผล
```

CI ถาม Dagster ผ่าน GraphQL แล้วจบทันทีเมื่อ Dagster รับงาน ไม่รอ round ✅ [E-17] Stage `acceptance` เป็นผู้ตรวจว่า loop ปิด ⚠️ [E-12]

Stage test เทรนโมเดลเล็กใน test ด้วย แต่โมเดลที่ใช้ตอบจริงมาจาก round ของ Dagster ⚠️ [E-34]

## ส่วนประกอบ

| ส่วน | หน้าที่ | หลักฐาน |
|---|---|---|
| Dagster | ลำดับขั้นของ pipeline จำนวน 4 asset | ✅ [E-15] |
| DVC | เจ้าของ Dataset Version โดย git เก็บ pointer | ⚠️ [E-33] |
| MLflow | เจ้าของ Run และ Registered Model | ⚠️ [E-33] |
| MinIO และ Postgres | เก็บ object และฐานข้อมูลของเครื่องมือ | ✅ [E-9] |
| PyTorch และ Transformers | fine-tune BERT-tiny บน CPU | ✅ [E-14] |
| FastAPI | ตอบคำทำนาย ตาม alias ทุก 10 วินาที | ✅ [E-16] |
| Prometheus และ Grafana | metric 4 ตัวจาก serving และ scrape 4 job | ✅ [E-18] |
| Loki และ Alloy | เก็บ log ของ container | ✅ [E-9] |

Promotion เป็นอัตโนมัติ ถ้า accuracy น้อยกว่า threshold จะไม่ promote และ Run ยังอยู่ ถ้าไม่น้อยกว่าจะ register แล้วย้าย alias ✅ [E-15] threshold ตั้งต้นคือ 0.5 ✅ [E-14]

API ตอบ 503 เมื่อไม่มีโมเดลให้ตอบ หรือเข้า registry ไม่ได้ และตอบ 422 เมื่อข้อความยาวเกิน แทนการตัดข้อความเงียบ ๆ ✅ [E-16]

ค่าตั้งต้นของการเทรน: 15,000 แถว train, 2,000 แถว eval, 2 epoch, batch 32 ✅ [E-14]

## การ deploy

ทุกอย่างรันบน Docker Compose ใน Mac เครื่องเดียว ⚠️ [E-33] Compose มี 13 service ซึ่งรวม one-shot job ที่สร้าง bucket และเติมข้อมูล ✅ [E-9] ไม่มี GitLab server, GitLab Runner หรือ dbt ใน Compose หลัก ✅ [E-9]

Runner รันเป็น container แยก เพราะถ้าอยู่ใน Compose การ down stack จะพา CI หายไปด้วย ⚠️ [E-27] GitLab ใช้แบบ SaaS ⚠️ [E-33]

ไม่มีการ deploy ไปเครื่องอื่น ไม่มี Kubernetes และไม่มี cloud target ตามขอบเขตของ spec ⚠️ [E-36]
