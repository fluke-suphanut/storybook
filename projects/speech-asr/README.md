# Speech ASR

As of: 2026-11-02

เอกสารชุดนี้: [เรื่องเล่า](story.md), [สถาปัตยกรรม](architecture.md), [การตัดสินใจ](decisions.md), [ผลลัพธ์](results.md), [บทเรียน](lessons.md)

## ปัญหา

งานสายนี้ตั้งใจทำให้การถอดเสียงคอลเซ็นเตอร์ภาษาไทยแม่นขึ้น โดยเฉพาะตัวเลขและชื่อ และลด hallucination ตามสรุปผลงาน ⚠️ [E-2] ผู้ขอโจทย์และขนาดของปัญหาเดิม: ไม่พบหลักฐาน

เอกสารชุดนี้ใช้หลักฐานฝั่ง Mac เท่านั้นตามการตัดสินของเจ้าของงาน ค้นชื่อไฟล์บน Mac ลึก 4 ชั้นไม่พบโค้ดฝึกโมเดล โค้ด service และชุดข้อมูล ✅ [E-1] เนื้อหาส่วนใหญ่จึงเป็น lead จากสรุปผลงาน ไม่ใช่ผลที่ตรวจซ้ำได้

## บทบาท

ตำแหน่ง: AI Engineer ⚠️ [E-6]

สรุปผลงานระบุว่าเจ้าของงานเป็นเจ้าของ folder งานเหล่านี้ ⚠️ [E-2] และเอกสาร GPU platform บันทึกเจ้าของ folder ระดับรวมตรงกัน ⚠️ [E-8] แต่บทบาทในงานหลักทั้ง 3 ชิ้นถูกติดป้ายว่าเดา ✅ [E-3] บทบาทจริงในแต่ละงาน: ไม่พบหลักฐาน

## Our Contribution

ทุกข้อในรายการแรกมาจากสรุปผลงานที่ agent เขียนจากการสำรวจ server ⚠️ [E-2] จึงเป็น lead ไม่ใช่ข้อพิสูจน์ว่าเจ้าของงานทำ

- Speech Role Dataset: pipeline สร้าง dataset เสียงคอลเซ็นเตอร์ แยกช่อง agent กับลูกค้า ตัดด้วย VAD ถอดเสียง ตรวจคุณภาพและ PII แล้วคัด route ⚠️ [E-2]
- Thai call center ASR training: fine-tune Whisper ด้วย LoRA ⚠️ [E-2]
- Thai call center ASR API: เสิร์ฟโมเดล Whisper กับ LoRA ที่ฝึกเอง ผ่าน route `/transcribe` ⚠️ [E-2]
- VibeVoice-ASR Service: service ที่แยก gateway กับ worker เพื่อเสิร์ฟ VibeVoice-ASR ⚠️ [E-2]
- VibeVoice-ASR benchmark: ตรวจว่าโมเดลพร้อมใช้จริงหรือไม่ ⚠️ [E-2]
- Porjai-Whisper-TH: fine-tune Whisper-medium ภาษาไทย ⚠️ [E-2] สไลด์เรียกงานนี้ว่าการทดลองช่วงต้น ⚠️ [E-4]
- ASR Benchmark: harness เทียบ VibeVoice กับ Fun-ASR ⚠️ [E-2]

สิ่งที่อยู่บน Mac และตรวจได้จริง มีสองชิ้น

- สคริปต์ export dataset สำหรับ Whisper ตรวจพฤติกรรมด้วยข้อมูลสังเคราะห์แล้ว ✅ [E-10] ไฟล์นี้ดาวน์โหลดจากแชต ChatGPT ✅ [E-9] ผู้เขียนแต่ละส่วน: ไม่พบหลักฐาน
- รายการ dependency ของ Porjai-Whisper-TH ✅ [E-12] ไม่มีโค้ดอื่นใน folder ✅ [E-1]

งานที่ไม่เคลม Fun-ASR เป็น Third-party Clone ตามสรุปผลงาน ⚠️ [E-2] งานใน workspace ของทีมถูกตัดออกเพราะเป็นของเพื่อนร่วมทีม ⚠️ [E-2] ส่วน ASR ใน pipeline QC อยู่ใน Project `call-scoring` และไม่นับซ้ำที่นี่

## การใช้ AI agent

- agent ลงมือ: สรุปผลงานมาจาก Claude ที่สำรวจ server ตามคำขอของเจ้าของงาน ⚠️ [E-2] ส่วนสคริปต์ export ดาวน์โหลดจากแชต ChatGPT ✅ [E-9] และผู้เขียนจริง: ไม่พบหลักฐาน
- agent กับการฝึกโมเดลหรือการสร้าง service: ไม่พบหลักฐาน session บน Mac ไม่มี prompt ที่พิมพ์เรื่องงานเหล่านี้ ✅ [E-14] ข้อนี้ไม่ได้บอกว่าไม่ได้ใช้ agent เพราะงานทำบน server และแชต ChatGPT ไม่อยู่ในเครื่อง
- เจ้าของงานออกแบบ ตัดสินใจ หรือตรวจส่วนใดของ ASR: ไม่พบหลักฐาน ที่บันทึกไว้มีเพียงการนำงานเหล่านี้ขึ้นสไลด์ผลงาน ⚠️ [E-4]

## ผลลัพธ์เด่น

ตัวเลขชุดนี้ยกมาจากสไลด์ผลงาน ไม่มีการวัดซ้ำ และไม่มีโค้ดหรือ log บน Mac ให้คำนวณใหม่ จากการค้นชื่อไฟล์ ✅ [E-1]

- dataset จาก 900-1,100 สาย ได้ 5,000-6,000 ตัวอย่าง ⚠️ [E-4]
- VibeVoice-ASR Service ถอดเสียงในราว 1 วินาที เร็วกว่าระบบเดิม 25-30 เท่า ⚠️ [E-4]
- VibeVoice-ASR benchmark ใช้ไฟล์เสียงรวมราว 90 ชั่วโมง ⚠️ [E-4]

ค่า CER และ WER ของ Whisper กับ LoRA และ Porjai-Whisper-TH มีอยู่ในสรุปผลงาน แต่การตรวจเพื่อจัดทำ Storybook นี้อ่านสรุปแบบปิดตัวเลข จึงไม่ยกมา

## สถานะ

สรุปผลงานระบุ Speech Role Dataset เป็น production ส่วนงาน training, service และ API เป็น pilot ⚠️ [E-2] ฝั่ง Mac ยืนยันไม่ได้ ไม่พบชื่อ VibeVoice ใน snapshot ของ cluster ที่เก็บบน Mac ช่วงเดือน ต.ค. 2026 ✅ [E-15] แต่ snapshot ครอบคลุมไม่ครบทุกวันและทุก namespace จึงบอกสถานะการใช้งานไม่ได้ สถานะปัจจุบัน: ไม่พบหลักฐาน

## Tech stack

ทุกรายการมาจากเอกสารหรือไฟล์ dependency ไม่ได้ตรวจจากโค้ดที่รันจริง

- สรุปผลงาน: Whisper, PEFT (LoRA), `biodatlab/typhoon-whisper`, webrtcvad, librosa, pydub, jiwer, pythainlp, FastAPI, Celery, Redis, Kubernetes, HPA, Prometheus, NVIDIA DGX-B200 ⚠️ [E-2]
- ไฟล์ dependency ของ Porjai-Whisper-TH: Transformers, Datasets, Evaluate, Accelerate, jiwer, PyTorch, torchaudio, soundfile, librosa, huggingface_hub ✅ [E-12]

## English summary

This Project collects Thai call center speech-to-text work: a dataset pipeline, Whisper LoRA fine-tuning, serving, and benchmarks ⚠️ [E-2].
Almost all of it comes from an agent-written survey of a GPU server, so it is a lead and does not prove the owner's contribution ⚠️ [E-2].
Only two pieces exist on this Mac, a dataset export script ✅ [E-10] and a dependency list ✅ [E-12].
Carried figures such as a service 25-30 times faster than the old system are unverified ⚠️ [E-4].
A file-name search of this Mac finds no training code, service code, or data ✅ [E-1], and the owner chose not to read the server again.
