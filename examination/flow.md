# Examination System Flow / Flow ระบบสอบและประเมินผล

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบสอบและประเมินผล ครอบคลุมกระบวนการจัดการคลังข้อสอบ การสร้างข้อสอบ การสอบออนไลน์พร้อมระบบคุมสอบ การตรวจคะแนนอัตโนมัติและด้วยมือ การประกาศผล และการวิเคราะห์ข้อสอบ

> **หมายเหตุ:** ระบบสอบต้องมีความปลอดภัยสูง ป้องกันการทุจริตทุกรูปแบบ และรองรับ Concurrent Users จำนวนมากในช่วงสอบ

---

## 🔄 Core Flows / Flow หลัก

### 1. Question Bank Flow / Flow คลังข้อสอบ

```
┌─────────────────┐
│  Instructor     │
│  Creates        │
│  Question       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Type    │
│  - MCQ          │
│  - True/False   │
│  - Short Answer │
│  - Essay        │
│  - Coding       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add Content    │
│  - Question Text│
│  - Media (Img)  │
│  - Answer Key   │
│  - Rubric       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Tag & Classify │
│  - Subject      │
│  - Topic        │
│  - Difficulty   │
│  - Bloom's Level│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Peer Review    │
│  (Optional)     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Approve│ │Revise│
└──┬───┘  └──┬───┘
   │         └──► Return to Author
   ▼
┌─────────────────┐
│  Add to         │
│  Question Bank  │
│  (Status: Active│
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Question / สร้างข้อสอบ**
   - อาจารย์เข้าสู่ระบบจัดการข้อสอบ
   - เลือกวิชาและหัวข้อ
   - สร้างข้อสอบใหม่หรือ Clone จากข้อสอบเดิม

2. **Select Type / เลือกประเภทข้อสอบ**
   - MCQ (Multiple Choice): ปรนัย 4-5 ตัวเลือก
   - True/False: ถูก/ผิด
   - Short Answer: ตอบสั้น
   - Essay: เรียงความ/อัตนัย
   - Coding: เขียนโค้ด (รัน Test Case)

3. **Add Content / เพิ่มเนื้อหา**
   - พิมพ์คำถาม (รองรับ LaTeX สำหรับสูตรคณิต)
   - แนบรูปภาพ/ไดอะแกรม
   - ระบุเฉลยและเกณฑ์การให้คะแนน (Rubric)

4. **Tag & Classify / จัดหมวดหมู่**
   - Tag วิชา, หัวข้อ, บทเรียน
   - ระบุระดับความยาก (Easy/Medium/Hard)
   - ระบุ Bloom's Taxonomy Level (Remember/Understand/Apply/Analyze/Evaluate/Create)

5. **Peer Review / ตรวจสอบโดยผู้เชี่ยวชาญ**
   - อาจารย์ท่านอื่นตรวจสอบความถูกต้อง
   - ตรวจสอบภาษาและความชัดเจน
   - อนุมัติหรือส่งกลับแก้ไข

6. **Add to Question Bank / เพิ่มเข้าคลังข้อสอบ**
   - บันทึกสถานะ Active พร้อมใช้งาน
   - บันทึก Version History
   - พร้อมสำหรับดึงไปสร้างข้อสอบ

---

### 2. Exam Creation Flow / Flow การสร้างข้อสอบ

```
┌─────────────────┐
│  Create New     │
│  Exam           │
│  - Title        │
│  - Date/Time    │
│  - Duration     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Mode    │
│  - Manual Pick  │
│  - Auto Random  │
│  - Blueprint    │
└────────┬────────┘
         │
    ┌────┼─────────┐
    │    │         │
    ▼    ▼         ▼
┌─────┐┌─────┐┌────────┐
│Man- ││Auto ││Blue-   │
│ual  ││Rand ││print   │
└──┬──┘└──┬──┘└───┬────┘
   │      │       │
   └──────┼───────┘
          │
          ▼
┌─────────────────┐
│  Configure      │
│  - Total Marks  │
│  - Per-Q Marks  │
│  - Negative Mk  │
│  - Passing Score│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Rules      │
│  - Shuffle Q    │
│  - Shuffle Ans  │
│  - Time per Q   │
│  - Nav Rules    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Preview &      │
│  Test Run       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│ OK   │  │Fix   │
└──┬───┘  └──┬───┘
   │         └──► Edit Questions
   ▼
┌─────────────────┐
│  Publish Exam   │
│  (Status: Ready)│
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create New Exam / สร้างข้อสอบใหม่**
   - ตั้งชื่อข้อสอบ, วิชา, Section
   - กำหนดวันเวลาสอบและระยะเวลา
   - กำหนดกลุ่มผู้สอบ

2. **Select Mode / เลือกโหมดสร้าง**
   - Manual Pick: เลือกข้อสอบจากคลังด้วยตนเอง
   - Auto Random: สุ่มจากคลังตามเงื่อนไข (หัวข้อ, ความยาก)
   - Blueprint: สร้างตาม Test Blueprint (กำหนดสัดส่วนหัวข้อ/ความยาก)

3. **Configure / ตั้งค่าข้อสอบ**
   - กำหนดคะแนนเต็มรวมและคะแนนต่อข้อ
   - ตั้งค่าคะแนนติดลบ (Negative Marking) ถ้าต้องการ
   - กำหนดเกณฑ์ผ่าน (Passing Score)

4. **Set Rules / ตั้งกฎข้อสอบ**
   - สลับลำดับข้อ (Shuffle Questions) ป้องกันการลอก
   - สลับลำดับตัวเลือก (Shuffle Answers)
   - จำกัดเวลาต่อข้อ (Optional)
   - กำหนดการย้อนกลับ (Allow/Deny Back Navigation)

5. **Preview & Test Run / ดูตัวอย่างและทดสอบ**
   - อาจารย์ทดลองทำข้อสอบในมุมมองนักเรียน
   - ตรวจสอบ Rendering ของสูตร/รูปภาพ
   - ตรวจสอบเวลาว่าเหมาะสม

6. **Publish / เผยแพร่**
   - ตั้งสถานะเป็น Ready
   - ข้อสอบจะเปิดให้ทำเฉพาะตามกำหนดเวลา
   - แจ้งเตือนนักเรียนเรื่องกำหนดสอบ

---

### 3. Online Proctoring Flow / Flow การคุมสอบออนไลน์

```
┌─────────────────┐
│  Student        │
│  Accesses Exam  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  System Check   │
│  - Browser      │
│  - Camera       │
│  - Microphone   │
│  - Internet     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Pass  │  │Fail      │
└──┬───┘  └────┬─────┘
   │           └──► Troubleshoot Guide
   ▼
┌─────────────────┐
│  Identity       │
│  Verification   │
│  - Face Match   │
│  - ID Card Scan │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Match │  │Fail  │
└──┬───┘  └──┬───┘
   │         └──► Flag & Manual Review
   ▼
┌─────────────────┐
│  Lock Browser   │
│  (Secure Mode)  │
│  - Disable Copy │
│  - Disable Tab  │
│  - Full Screen  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Exam in        │
│  Progress       │
│  ┌────────────┐ │
│  │ AI Monitor │ │
│  │ - Face Det │ │
│  │ - Eye Track│ │
│  │ - Audio    │ │
│  │ - Screen   │ │
│  └────────────┘ │
└────────┬────────┘
         │
    ┌────┴──────────┐
    │               │
    ▼               ▼
┌──────────┐  ┌──────────┐
│No Issue  │  │Suspicious│
│          │  │Activity  │
└──────────┘  └────┬─────┘
                   │
                   ▼
              ┌──────────┐
              │Flag for  │
              │Proctor   │
              │Review    │
              └──────────┘
```

**ขั้นตอนการทำงาน:**

1. **Access Exam / เข้าสู่ระบบสอบ**
   - นักเรียนล็อกอินและเข้าห้องสอบออนไลน์
   - ยืนยัน Exam Code (ถ้ามี)
   - ตรวจสอบอยู่ในช่วงเวลาสอบ

2. **System Check / ตรวจสอบระบบ**
   - ตรวจ Browser Compatibility (Chrome/Edge)
   - ทดสอบกล้องและไมโครโฟน
   - ทดสอบความเร็ว Internet (ขั้นต่ำ 1 Mbps)
   - ตรวจสอบ Extension/Plugin ที่ต้องติดตั้ง

3. **Identity Verification / ยืนยันตัวตน**
   - ถ่ายภาพใบหน้าเปรียบเทียบกับรูปในระบบ (Face Match)
   - สแกนบัตรประจำตัวนักเรียน/บัตรประชาชน
   - AI ตรวจสอบ Liveness (ป้องกันใช้รูปถ่าย)

4. **Lock Browser / ล็อค Browser**
   - เข้าสู่ Full Screen Mode
   - ปิดการ Copy/Paste, Print Screen
   - ปิดการเปิด Tab/Window ใหม่
   - ปิด Right-click Menu

5. **Exam in Progress + AI Monitoring / กำลังสอบ + AI คุมสอบ**
   - AI ตรวจจับใบหน้า (ต้องอยู่ในกล้องตลอด)
   - Eye Tracking (มองหน้าจอ)
   - Audio Monitoring (ตรวจเสียงพูด)
   - Screen Recording (บันทึกหน้าจอ)

6. **Suspicious Activity / กิจกรรมน่าสงสัย**
   - ใบหน้าหายไปจากกล้อง > 10 วินาที
   - มีบุคคลอื่นปรากฏในกล้อง
   - เสียงพูดคุย
   - พยายามออกจาก Full Screen
   - Flag และส่งให้ Proctor ตรวจสอบ

---

### 4. Auto & Manual Grading Flow / Flow การตรวจคะแนนอัตโนมัติและด้วยมือ

```
┌─────────────────┐
│  Exam           │
│  Submitted      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Classify       │
│  Question Types │
└────────┬────────┘
         │
    ┌────┴──────────┐
    │               │
    ▼               ▼
┌──────────┐  ┌──────────┐
│Auto-     │  │Manual    │
│Gradeable │  │Gradeable │
│- MCQ     │  │- Essay   │
│- T/F     │  │- Short   │
│- Coding  │  │- Project │
└────┬─────┘  └────┬─────┘
     │              │
     ▼              ▼
┌──────────┐  ┌──────────┐
│Auto Grade│  │Assign to │
│Engine    │  │Graders   │
│- Compare │  │(Blind)   │
│  Answer  │  └────┬─────┘
│- Run     │       │
│  Tests   │       ▼
└────┬─────┘  ┌──────────┐
     │        │Grade with│
     │        │Rubric    │
     │        └────┬─────┘
     │             │
     │        ┌────┴────┐
     │        │         │
     │        ▼         ▼
     │   ┌──────┐ ┌──────────┐
     │   │Done  │ │Disagree  │
     │   └──┬───┘ └────┬─────┘
     │      │          │
     │      │          ▼
     │      │    ┌──────────┐
     │      │    │3rd Grader│
     │      │    │Arbitrate │
     │      │    └────┬─────┘
     │      │         │
     └──────┼─────────┘
            │
            ▼
┌─────────────────┐
│  Aggregate      │
│  Total Score    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Quality Check  │
│  & Finalize     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Exam Submitted / ส่งข้อสอบ**
   - บันทึกคำตอบทั้งหมดพร้อม Timestamp
   - ล็อคไม่ให้แก้ไขหลัง Submit
   - คำนวณเวลาที่ใช้ทำสอบ

2. **Classify Question Types / จำแนกประเภทข้อสอบ**
   - แยกข้อที่ตรวจอัตโนมัติได้ (MCQ, T/F, Coding)
   - แยกข้อที่ต้องตรวจด้วยมือ (Essay, Short Answer)

3. **Auto-Grade Engine / เครื่องมือตรวจอัตโนมัติ**
   - MCQ/T/F: เปรียบเทียบกับ Answer Key
   - Coding: รัน Test Cases และตรวจ Output
   - รองรับ Partial Credit (คะแนนบางส่วน)

4. **Manual Grading / ตรวจด้วยมือ**
   - มอบหมาย Grader แบบ Blind (ไม่เห็นชื่อนักเรียน)
   - ตรวจตาม Rubric ที่กำหนด
   - รองรับ Double Grading (2 คนตรวจ)

5. **Dispute Resolution / แก้ไขข้อขัดแย้ง**
   - ถ้า 2 Grader ให้คะแนนต่างกันมาก (> Threshold)
   - ส่งให้ Grader คนที่ 3 ตัดสิน
   - บันทึกเหตุผลการให้คะแนน

6. **Aggregate & Finalize / รวมคะแนนและสรุป**
   - รวมคะแนนทุกข้อ (Auto + Manual)
   - ตรวจสอบคุณภาพ (Quality Check)
   - ล็อคผลคะแนนสุดท้าย

---

### 5. Result Publication Flow / Flow การประกาศผลสอบ

```
┌─────────────────┐
│  All Exams      │
│  Graded         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Statistics     │
│  - Mean/Median  │
│  - Std Dev      │
│  - Distribution │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply Curve    │
│  (Optional)     │
│  - Normal Dist  │
│  - T-Score      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Instructor     │
│  Review &       │
│  Approve        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Publish        │
│  Results        │
│  - Score        │
│  - Rank         │
│  - Percentile   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify         │
│  Students       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Open Appeal    │
│  Period         │
│  (7-14 days)    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│No    │  │Appeal    │
│Appeal│  │Filed     │
└──────┘  └────┬─────┘
               │
               ▼
         ┌──────────┐
         │Re-check  │
         │& Respond │
         └──────────┘
```

**ขั้นตอนการทำงาน:**

1. **Generate Statistics / สร้างสถิติ**
   - คำนวณค่ากลาง (Mean, Median, Mode)
   - คำนวณส่วนเบี่ยงเบนมาตรฐาน (Std Dev)
   - สร้าง Score Distribution Graph

2. **Apply Curve / ปรับเกรดตามเส้นโค้ง**
   - ใช้ Normal Distribution ปรับคะแนน (ถ้าต้องการ)
   - คำนวณ T-Score หรือ Z-Score
   - อาจารย์ตัดสินใจว่าจะใช้ Curve หรือไม่

3. **Review & Approve / ตรวจสอบและอนุมัติ**
   - อาจารย์ตรวจสอบผลสอบภาพรวม
   - ปรับแก้ถ้ามีข้อสอบที่มีปัญหา (ยกเลิกข้อ)
   - อนุมัติผลสอบ

4. **Publish Results / ประกาศผล**
   - เผยแพร่คะแนน, อันดับ, Percentile
   - แสดงเฉลยข้อสอบ (ถ้าเปิดให้ดู)
   - แสดง Feedback ต่อข้อ (ถ้ามี)

5. **Notify Students / แจ้งเตือนนักเรียน**
   - Push Notification / Email
   - แสดงบน Student Portal
   - สรุปคะแนนและจุดที่ต้องปรับปรุง

6. **Appeal Period / ช่วงอุทธรณ์**
   - เปิดให้ยื่นอุทธรณ์ 7-14 วัน
   - นักเรียนระบุข้อที่ต้องการให้ตรวจใหม่
   - อาจารย์ตรวจสอบและตอบกลับ

---

### 6. Exam Analysis Flow / Flow การวิเคราะห์ข้อสอบ

```
┌─────────────────┐
│  Collect Exam   │
│  Data           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Item Analysis  │
│  per Question   │
│  - Difficulty   │
│    Index (p)    │
│  - Discrimina-  │
│    tion (r)     │
│  - Distractor   │
│    Analysis     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Reliability    │
│  Analysis       │
│  - Cronbach's α │
│  - KR-20        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Report         │
│  - Good Items   │
│  - Poor Items   │
│  - Suggestions  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update         │
│  Question Bank  │
│  - Tag Quality  │
│  - Retire Poor  │
│  - Revise Items │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Collect Exam Data / รวบรวมข้อมูลสอบ**
   - ดึงข้อมูลคำตอบทั้งหมดจากการสอบ
   - รวบรวม Response Time ต่อข้อ
   - จัดกลุ่มตาม High/Low Performers

2. **Item Analysis / วิเคราะห์รายข้อ**
   - Difficulty Index (p): สัดส่วนคนตอบถูก (0.20-0.80 = ดี)
   - Discrimination Index (r): ความสามารถแยกเก่ง/อ่อน (> 0.30 = ดี)
   - Distractor Analysis: ตรวจตัวเลือกที่ไม่มีคนเลือก

3. **Reliability Analysis / วิเคราะห์ความน่าเชื่อถือ**
   - Cronbach's Alpha (> 0.70 = เชื่อถือได้)
   - KR-20 สำหรับข้อสอบ Dichotomous
   - Standard Error of Measurement

4. **Generate Report / สร้างรายงาน**
   - สรุปข้อดี/ข้อที่ต้องปรับปรุง
   - แนะนำข้อที่ควรแก้ไข/เลิกใช้
   - Visualize ด้วย Chart และ Graph

5. **Update Question Bank / อัปเดตคลังข้อสอบ**
   - Tag คุณภาพข้อสอบ (Good/Fair/Poor)
   - ปลดระวางข้อสอบที่ไม่ดี
   - สร้าง Revision Request สำหรับข้อที่ปรับปรุงได้

---

## 📝 Notes / หมายเหตุ

### Error Handling / การจัดการข้อผิดพลาด

- ทุก Flow ต้องมี Error Handling ครบถ้วน
- Auto-save คำตอบทุก 30 วินาที (ป้องกัน Internet ขาด)
- กรณี Browser Crash: นักเรียนกลับเข้าสอบต่อได้ (Resume)
- บันทึก Audit Log ทุกการกระทำในช่วงสอบ

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- ใช้ CDN สำหรับรูปภาพในข้อสอบ
- ใช้ WebSocket สำหรับ Real-time Proctoring
- Auto-scaling ช่วงสอบ (อาจมี 10,000+ Concurrent Users)
- ใช้ Queue สำหรับ Auto-grading (Coding Questions ใช้เวลานาน)
- Cache Question Bank ที่ใช้บ่อย
- Async Processing สำหรับ Item Analysis

### Security Considerations / ข้อควรพิจารณาด้านความปลอดภัย

- Encrypt ข้อสอบทั้งหมด (At Rest & In Transit)
- ข้อสอบดึงมาแสดงทีละข้อ (ไม่ส่งทั้งชุดมา Client)
- ป้องกัน Screen Capture / Screen Sharing
- IP Whitelist สำหรับสอบในศูนย์สอบ
- Anti-Cheat: ตรวจจับ Copy/Paste จากภายนอก
- Watermark บนหน้าจอข้อสอบ (ระบุชื่อผู้สอบ)
- Blind Grading: Grader ไม่เห็นชื่อนักเรียน
- ป้องกัน SQL Injection ในข้อสอบ Coding

### Integration Points / จุดเชื่อมต่อกับระบบอื่น

- ระบบ SIS/LMS สำหรับดึงรายชื่อนักเรียน
- ระบบ Grade Management สำหรับส่งผลคะแนน
- AI/ML Service สำหรับ Proctoring และ Plagiarism Detection
- Code Execution Sandbox สำหรับข้อสอบ Coding

---

**Last Updated:** February 24, 2026
