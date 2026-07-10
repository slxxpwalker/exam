# ExamSimple

เว็บแอปทำข้อสอบแบบเลือกวิชา หน้าเดียว ไม่มี build step ใช้ได้ทันทีบน static hosting ใดก็ได้ (เช่น GitHub Pages)

## โครงสร้างไฟล์

```
ai/
  index.html               หน้าเว็บทั้งหมด (HTML+CSS+JS ในไฟล์เดียว)
  exams.json                manifest รายชื่อวิชาที่มีให้เลือก
  digital-tech-career-exam.json   คลังข้อสอบวิชา 1
  sart-phraracha-exam.json        คลังข้อสอบวิชา 2
```

`index.html` โหลด `exams.json` ก่อนเพื่อสร้างหน้าเลือกวิชา พอกดวิชาไหนก็ค่อย fetch ไฟล์ข้อสอบของวิชานั้นมาเล่น

## วิธีเพิ่มข้อสอบวิชาใหม่

1. สร้างไฟล์ JSON ใหม่ในโฟลเดอร์นี้ (ชื่อไฟล์อะไรก็ได้ แนะนำ kebab-case เช่น `my-subject-exam.json`) ตามฟอร์แมตนี้:

```json
{
  "title": "ชื่อชุดข้อสอบ",
  "source_file": "ที่มาของเนื้อหา (ถ้ามี)",
  "generated_at": "วันที่สร้าง",
  "questions": [
    {
      "q": "โจทย์คำถาม",
      "choices": [
        { "t": "ตัวเลือกที่ผิด" },
        { "t": "ตัวเลือกที่ถูก", "correct": true },
        { "t": "ตัวเลือกที่ผิด" }
      ]
    }
  ]
}
```

กติกา: แต่ละคำถามต้องมี `choices` อย่างน้อย 2 ข้อ และต้องมี `correct: true` ตรงตัวเลือกที่ถูก **เพียงข้อเดียวเท่านั้น**

2. เพิ่มรายการวิชาใหม่ลงใน `exams.json`:

```json
{
  "subjects": [
    { "id": "digital-tech-career", "title": "เทคโนโลยีดิจิทัลกับการประกอบอาชีพ", "file": "digital-tech-career-exam.json" },
    { "id": "sart-phraracha", "title": "หลักปรัชญาของเศรษฐกิจพอเพียงเพื่อการดำเนินชีวิต", "file": "sart-phraracha-exam.json" },
    { "id": "my-subject", "title": "ชื่อวิชาที่จะแสดงในหน้าเลือกวิชา", "file": "my-subject-exam.json" }
  ]
}
```

ไม่ต้องแก้ `index.html` เลย — หน้าเลือกวิชาจะขึ้นวิชาใหม่ให้อัตโนมัติ

## รันดูในเครื่อง

ต้องเสิร์ฟผ่าน HTTP server (เปิดไฟล์ตรงๆ แบบ `file://` จะโหลด JSON ไม่ได้เพราะ CORS) เช่น:

```
python -m http.server 8000
```

แล้วเปิด `http://localhost:8000/index.html`

## ขึ้น GitHub Pages

อัปโหลดไฟล์ทั้งหมดในโฟลเดอร์นี้ขึ้น repo แล้วไปที่ Settings → Pages → Source: Deploy from a branch → เลือก branch และโฟลเดอร์ที่มี `index.html` อยู่ที่ root
