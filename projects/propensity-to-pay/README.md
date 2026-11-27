# Propensity-to-Pay

As of: 2026-11-02

เอกสารชุดนี้: [เรื่องเล่า](story.md), [สถาปัตยกรรม](architecture.md), [การตัดสินใจ](decisions.md), [ผลลัพธ์](results.md), [บทเรียน](lessons.md)

## ปัญหา

งานติดตามหนี้ขององค์กรโทรได้จำกัดต่อวัน และเอกสารโครงการบอกว่าการเลือกโทรใครก่อนใช้กฎและสายตา ⚠️ [E-4] เอกสารออกแบบระบุว่าพอร์ตเดียวมี 4-5 ล้านบัญชี ⚠️ [E-5]

Project นี้ออกแบบให้ทำนายว่าบัญชีที่เพิ่งมอบหมาย ⚠️ [E-38] จะจ่ายภายใน 183 วันหรือไม่ ✅ [E-10] และเอกสารวางแผนให้ใช้คะแนนจัดลำดับรายการโทร ⚠️ [E-27] การนำไปใช้งานจริง: ไม่พบหลักฐาน

## บทบาท

ตำแหน่ง: AI Engineer ⚠️ [E-44]

folder นี้ไม่มี git ✅ [E-1] ไฟล์ไม่ระบุผู้เขียน จึงอนุมานว่าเจ้าของงานทำจาก path ใน home และเนื้อหาของคำสั่งที่ส่งให้ agent ⚠️ [E-29] ไม่พบชื่อผู้ร่วมงาน แต่ก็พิสูจน์ไม่ได้ว่าทำคนเดียว ⚠️ [E-29]

## Our Contribution

ทุกข้อด้านล่างเป็นการอนุมานว่าเจ้าของงานเป็นผู้ทำ ⚠️ [E-29] สิ่งที่ตรวจได้คือไฟล์มีอยู่จริง:

- เอกสารออกแบบแพลตฟอร์มและโจทย์ ML 4 ตัว ⚠️ [E-4]
- สคริปต์ Python 11 ไฟล์ รวม 1,080 บรรทัด สำหรับ ingestion, dataset, NLP weak label, การ train และ assignment demo ✅ [E-2]
- schema ของชุดข้อมูลรุ่น production มี feature 27 ตัว ✅ [E-15] และไม่มีคอลัมน์รั่ว 5 ชื่อที่ตรวจ ✅ [E-12] ส่วน feature ที่เหลือยังไม่ได้ทดสอบว่ารั่วหรือไม่ ⚠️ [E-35]
- แผน pilot แบบ champion-challenger ⚠️ [E-27]

handoff อ้างถึง model artifact และสคริปต์บน training server ⚠️ [E-41] แต่ไม่พบใน folder นี้เมื่อค้นโดยข้าม folder ข้อมูล ✅ [E-7] จึงเคลมไม่ได้

## การใช้ AI agent

folder นี้มี skill 7 ตัวและ handoff 5 ไฟล์สำหรับสั่งงาน agent ✅ [E-28] handoff กำหนดลำดับงาน กฎ และงานที่ต้องส่ง โดยให้ agent บน server เป็นผู้รัน ⚠️ [E-29]

ผู้ลงมือเขียนโค้ดและเอกสารใน folder นี้: ไม่พบหลักฐาน ไม่พบ session ทำงานของ Project นี้ และ prompt index ไม่มีข้อความสั่งงานจาก folder นี้ ✅ [E-46] ที่เหลือคือสรุปผลงานที่ agent เขียนจากการสำรวจ server เมื่อ 2026-06-30 ซึ่งระบุบทบาทแบบเดา ⚠️ [E-45] แต่ skill ทั้ง 7 ตัวมี mtime ระหว่าง 14:54 ถึง 14:57 ของวันเดียวกัน ✅ [E-28] ซึ่งบ่งว่า agent น่าจะเขียน ⚠️ [E-29]

ฝั่งเจ้าของงาน handoff แสดงการกำกับ คือสั่งตรวจ leak และสั่งรายงานทั้ง random split และ out-of-time ⚠️ [E-29] ไม่พบหลักฐานว่าเจ้าของงานคิดข้อไหนเอง และข้อไหน agent เสนอแล้วเจ้าของงานรับ ⚠️ [E-29]

## ผลลัพธ์เด่น

- schema รุ่น production ไม่มีคอลัมน์รั่ว 5 ชื่อที่ตรวจ ✅ [E-12] การตรวจนี้ดูแค่ชื่อ จึงยังตัดความเสี่ยงของคอลัมน์ที่เหลือไม่ได้ ⚠️ [E-35] และสคริปต์ train ยังรับ 2 ใน 5 ชื่อนี้ถ้ามีในไฟล์นำเข้า ✅ [E-42]
- ชุดข้อมูลตามเอกสารโตจาก 60,000-70,000 เป็น 280,000-290,000 บัญชี ⚠️ [E-14]
- เปลี่ยนโจทย์จาก label 30 วันเป็น 183 วัน ✅ [E-10]
- เอกสารมีตัวเลขคุณภาพโมเดล แต่ไม่นับเป็นผลลัพธ์ ⚠️ [E-17] เพราะไม่พบไฟล์ run output ใน folder นี้เมื่อค้นโดยข้าม folder ข้อมูล ✅ [E-7]
- ผลจริงจาก pilot: ไม่พบหลักฐาน

รายละเอียดอยู่ใน [results.md](results.md)

## สถานะ

- ไฟล์ล่าสุดใน folder นี้ ไม่นับ folder ข้อมูล มี mtime 2026-06-18 ✅ [E-3]
- เอกสาร pitch ระบุว่าก้าวถัดไปคือขออนุมัติ pilot ⚠️ [E-27] การอนุมัติและการรัน pilot: ไม่พบหลักฐาน
- ไฟล์ล่าสุดเป็น handoff สั่งสร้างสคริปต์ pilot ซึ่งไม่ใช่รายงานผล ⚠️ [E-27] และไม่พบสคริปต์เหล่านั้นใน folder นี้ ✅ [E-7]
- สรุปผลงานที่ agent เขียนจากการสำรวจ server เมื่อ 2026-06-30 เรียกสถานะว่า pilot-ready และระบุว่ายังไม่ต่อระบบโทรจริง ⚠️ [E-45] ส่วนสคริปต์ที่คำนี้อาศัยไม่พบใน folder นี้ ✅ [E-7]
- การใช้งาน production: ไม่พบหลักฐาน

## Tech stack

ในโค้ด: Python, LightGBM, scikit-learn, SciPy ✅ [E-8] pandas, NumPy ✅ [E-31] และ PostgREST ตามคอมเมนต์ในโค้ด ⚠️ [E-38]

ตาม handoff: XGBoost ⚠️ [E-9] ซึ่งไม่พบในโค้ดของ folder นี้ ✅ [E-8]

แผนในเอกสาร ยังไม่พบในโค้ด: Airflow หรือ Prefect, MLflow, FastAPI, Hugging Face Transformers ⚠️ [E-37]

## English summary

Propensity-to-Pay is designed to predict whether newly assigned debt accounts at the company ⚠️ [E-38] will pay within 183 days ✅ [E-10], and its documents plan to use that score to order collectors' calls. ⚠️ [E-27]
The local folder holds a design, 11 Python scripts ✅ [E-2], seven agent skills, and five handoff prompts for a training server. ✅ [E-28]
The folder has no git history, so owner attribution is inferred. ⚠️ [E-29]
Reported model metrics are not counted here ⚠️ [E-17] because a search of this folder, which skipped its data directory, found no run output. ✅ [E-7]
No evidence shows that the pilot ran or that the system reached production. ⚠️ [E-27]
