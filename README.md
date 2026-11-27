# Storybook

![Storybook banner](docs/banner.png)

As of: 2026-11-03

A written record of Suphanut Meeyindee's projects, in Thai. Portfolio site: https://suphanut.pages.dev

## What it is

Each project has its own folder in `projects/`, and each folder holds the same six files:

| File | Contents |
|---|---|
| `README.md` | Summary, status and the owner's part |
| `story.md` | The problem and what was done, in order |
| `architecture.md` | How the system fits together |
| `decisions.md` | Choices made, the options against them and the result |
| `results.md` | What was measured, with each number graded |
| `lessons.md` | What went wrong and what to do differently |

`demo/` holds drawn screens and flow diagrams for each project except Garment ERP.

## Why

A CV line cannot show what was measured, what was only reported or what the team did. These files keep that apart:

- Every number carries a grade:
  - ✅ counted from real data with a command that can be run again
  - ⚠️ read from a document, estimated, inferred or reported by a tool
- Team work is written apart from the part the owner can be shown to have done.
- Each project says what AI agents carried out.
- A commit count is never used as proof of a result.

## How to read it

1. Pick a project from the index below.
2. Open its `README.md`, then `story.md` and `results.md`.
3. Open [demo/README.md](demo/README.md) to see the drawn screens.

No build or install is needed; GitHub renders the Markdown.

## Example

A results line reads like this (example wording, not a real result):

```text
ลดเวลาลง 40% ✅ [E-3]
```

`40%` is the claim, ✅ says it was counted from real data, and `[E-3]` is the evidence entry behind it.

## Limits

- The text is in Thai.
- The evidence entries (`[E-n]`) are kept on the owner's machine and are not in this repository, so a reader cannot check them here.
- The demo images are drawings with made-up values. They are not screenshots of the real systems, and their numbers are not results.
- `ไม่พบหลักฐาน` means no evidence was found. It does not mean the thing did not happen.
- The index is as of 2026-11-03. Projects added after that date are not here.

## Licence

No licence file has been added yet, so normal copyright applies.

## ภาษาไทย

ชุดเอกสารนี้บันทึกงานของเจ้าของงานเป็น Project พร้อมผลลัพธ์และข้อจำกัด ทุก Project มีไฟล์ชุดเดียวกัน เริ่มอ่านจาก `README.md` ของแต่ละ Project และคอลัมน์สถานะสรุปจากหัวข้อสถานะของ Project นั้น

## วิธีอ่าน

- ✅ หมายถึงนับจากข้อมูลจริงด้วยคำสั่งที่รันซ้ำได้
- ⚠️ หมายถึงอ่านจากเอกสาร ประมาณการ อนุมาน หรือเป็นผลที่เครื่องมือรายงานเอง
- `[E-n]` คือรหัสหลักฐานที่เก็บแยกไว้ในเครื่องของเจ้าของงาน
- `ไม่พบหลักฐาน` หมายถึงยังไม่มีหลักฐานยืนยัน ไม่ได้แปลว่าไม่เกิดขึ้น

งานทีมระบุแยกจากส่วนที่พิสูจน์ได้ว่าเจ้าของงานทำ ทุก Project บอกว่า AI agent ลงมือส่วนใด และจำนวน commit ไม่ถูกใช้เป็นหลักฐานของผลงาน

## งานในองค์กร

| Project | เนื้อหา | สถานะ |
|---|---|---|
| [ECM](projects/ecm/README.md) | ระบบจัดการเอกสารองค์กรที่ทีมสร้างเอง | ขึ้น prod ตาม gitops ยังไม่ยืนยันการตัดระบบเดิม |
| [OCR](projects/ocr/README.md) | อ่านเอกสารสแกน สกัดค่าด้วย LLM และให้คนตรวจก่อนส่งออก | pilot |
| [Call Scoring](projects/call-scoring/README.md) | ตรวจคุณภาพการโทรด้วยการถอดเสียงและ LLM | ขึ้น production |
| [GPU Platform](projects/gpu-platform/README.md) | งานดูแลและใช้เครื่อง GPU ที่ใช้ร่วมกันหลายทีม | ดำเนินอยู่ |
| [Model Gateway](projects/model-gateway/README.md) | ต้นแบบ gateway ของ LLM และงานดูแลชั้น LiteLLM ที่รันจริง | ต้นแบบและงานดูแล |
| [Number Extraction](projects/number-extraction/README.md) | ตัดเบอร์โทรจากบันทึกการติดตามและให้ QC อนุมัติ | เคยขึ้นแพลตฟอร์มภายใน |
| [Auto Assign](projects/auto-assign/README.md) | ต้นแบบจัดงานบังคับคดีด้วย optimization | ไม่พบการใช้งานจริง |
| [Data Chatbot](projects/data-chatbot/README.md) | ต้นแบบ chatbot ที่ตอบจาก Data Warehouse | ต้นแบบ |
| [Propensity to Pay](projects/propensity-to-pay/README.md) | ต้นแบบโมเดลจัดลำดับการติดตามหนี้ | ไม่พบการใช้งาน production |
| [Speech ASR](projects/speech-asr/README.md) | งาน ASR ภาษาไทยที่ฝั่ง Mac มีหลักฐานจำกัด ส่วนใหญ่เป็นข้อมูลจากสรุปผลงาน | ยืนยันไม่ได้จาก Mac |
| [Garment ERP](projects/garment-erp/README.md) | ระบบ ERP บนเว็บของโรงงานผลิตเสื้อที่ทีมสร้าง เจ้าของงานร่วมช่วงฝึกงานปี 2024 | ไม่พบการใช้งานจริง |

## เครื่องมือและงานอื่น

| Project | เนื้อหา | สถานะ |
|---|---|---|
| [Property Search](projects/property-search/README.md) | หาราคาขายจากเว็บประกาศอสังหาสาธารณะ | ไม่พบการใช้งานจริง |
| [Agent Dispatch](projects/agent-dispatch/README.md) | เครื่องมือส่วนตัวสำหรับสั่ง AI agent ผ่าน Lark | bot หยุดอยู่ รุ่นถัดไปยังไม่ merge |
| [MLOps Skeleton](projects/mlops-skeleton/README.md) | proof of concept ส่วนตัวของวงจร MLOps | POC |
| [Restaurant Stock](projects/restaurant-stock/README.md) | ต้นแบบเว็บแอปจัดการสต็อกร้านอาหารหลายสาขา | ต้นแบบ MVP |
| [Avatar APIs](projects/avatar-apis/README.md) | ต้นแบบ API สร้างวิดีโอคนพูดจากรูปและเสียง | ต้นแบบ |
| [Early RAG](projects/early-rag/README.md) | งานทดลอง RAG ยุคแรก | งานทดลอง |
## ภาพจำลองหน้าจอ

ภาพหน้าจอและ flow ของทุก Project ยกเว้น Garment ERP ที่ใช้ข้อมูลสมมติอยู่ใน [demo/README.md](demo/README.md)
