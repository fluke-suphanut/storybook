# Avatar APIs

As of: 2026-11-02

เอกสารชุดนี้: [เรื่องเล่า](story.md), [สถาปัตยกรรม](architecture.md), [การตัดสินใจ](decisions.md), [ผลลัพธ์](results.md), [บทเรียน](lessons.md)

## ปัญหา

งานนี้รวมต้นแบบ API ที่รับรูปใบหน้ากับเสียง แล้วสร้างวิดีโอคนพูด โดยห่อโมเดล open source ไว้หลัง FastAPI บนเครื่อง Mac มี 2 ชุด ✅ [E-5] ชุดแรกห่อ Wav2Lip ⚠️ [E-7] ส่วนชุดที่สองห่อ SadTalker ⚠️ [E-9]

ผู้ขอและโจทย์ธุรกิจของงาน: ไม่พบหลักฐาน บทสรุปผลงานจากการสำรวจ server จัดงานกลุ่มนี้เป็น PoC แต่บทสรุปนั้นเป็นเพียงเบาะแส ⚠️ [E-16]

## บทบาท

ตำแหน่ง: AI Engineer ⚠️ [E-18]

ทั้งสอง folder อยู่นอก git ✅ [E-5] จึงไม่มีหลักฐานว่าใครเขียนโค้ดตั้งต้น ⚠️ [E-20] สิ่งที่บันทึกได้คือ prompt ที่ส่งถึง coding agent ในบัญชีนี้ และงานทดสอบที่รันบนเครื่องนี้

## Our Contribution

ทุกข้อเป็นการอ่านจาก prompt หรือการอนุมานจากเวลาไฟล์:

- ส่ง prompt ที่กำหนดขอบเขตการเชื่อม SadTalker เข้ากับ FastAPI รวมถึงรายการที่ไม่ทำ เช่น Docker และ queue ⚠️ [E-13]
- ทดสอบ API แล้วส่ง error กลับให้ agent แก้เป็นรอบ จนได้ response ที่สำเร็จ ⚠️ [E-14]
- สั่งเพิ่มการตัดเสียงอัตโนมัติหลัง job หมดเวลา ⚠️ [E-14]
- สั่งเปลี่ยนเวอร์ชัน Python ของ `wav2lip-api` ⚠️ [E-14]

MuseTalk-API และ Rhubarb-API ไม่อยู่ใน Our Contribution เพราะบนเครื่องนี้ไม่พบ folder ของทั้งสองงาน ✅ [E-4] รายละเอียดของทั้งสองงานมีเฉพาะในบทสรุปผลงาน ⚠️ [E-16] เอกสาร GPU platform เอ่ยชื่อ MuseTalk ในรายการ folder รวมเท่านั้น ⚠️ [E-21]

โมเดล Wav2Lip และ SadTalker เป็นงาน open source ของผู้อื่น ไม่นับเป็นผลงานของงานนี้

## การใช้ AI agent

Codex ทำงานใน 3 thread ✅ [E-1] มี 14 prompt และเรียก `apply_patch` 44 ครั้ง ✅ [E-2] จำนวนนี้บอกปริมาณการเรียก ไม่บอกสัดส่วนงาน prompt index ไม่มีแถวของงานนี้ ✅ [E-3] prompt ที่เหลือจึงมีเฉพาะใน transcript ของ Codex

เจ้าของงานเป็นผู้ส่ง prompt ทดสอบ และตัดสินใจขั้นถัดไป ⚠️ [E-14] การแก้แต่ละไฟล์อนุมานจากเวลาไฟล์ที่ตรงกับ thread เพราะการตรวจเพื่อจัดทำ Storybook นี้ไม่ได้เปิด payload ของ tool ⚠️ [E-20]

## ผลลัพธ์เด่น

- `sadtalker-mac` สร้างวิดีโอสำเร็จ 1 จาก 7 job ที่มี metadata ใน 857 วินาที ✅ [E-10] โดยสั่งงานบน CPU ⚠️ [E-9] ไฟล์ผลลัพธ์มีอยู่จริง ✅ [E-12] แต่คุณภาพวิดีโอไม่ได้ตรวจ
- บทสรุปผลงานระบุว่า Wav2Lip-API บน server รัน 45 job สำเร็จ 29 คิดเป็น 64% ⚠️ [E-16] ตัวเลขนี้ไม่มีบันทึกบนเครื่องนี้ ✅ [E-8] จึงยังเป็นเบาะแส

## สถานะ

ต้นแบบ ไฟล์ล่าสุดของ `sadtalker-mac` มีเวลา 2026-04-22 ✅ [E-15] ไม่พบหลักฐานการ deploy หรือผู้ใช้จริงบนเครื่องนี้ สถานะบน server: ไม่พบหลักฐาน

## Tech stack

Python, FastAPI, Pydantic, SQLAlchemy, Redis, RQ, PyTorch, OpenCV, librosa, ffmpeg, Wav2Lip, SadTalker, GFPGAN ⚠️ [E-19]

## English summary

Avatar APIs covers prototype services that turn a face image and an audio clip into a talking-head video, wrapping open-source models behind FastAPI.
This Mac holds two folders, one for Wav2Lip and one for SadTalker ✅ [E-5]. Neither is in git, so the author of the first code is unknown ⚠️ [E-20].
Prompts sent from the owner's account set the SadTalker scope ⚠️ [E-13], and the owner tested it and sent errors back to Codex ⚠️ [E-14].
One of 7 test jobs with metadata produced a video on CPU in 857 seconds ✅ [E-10]. Video quality was not reviewed.
Details of MuseTalk-API and Rhubarb-API, and the server job figures, come only from an agent-written summary, so they stay unverified leads ⚠️ [E-16].
