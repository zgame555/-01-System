# Dental Practice System Flow / Flow ระบบคลินิกทันตกรรม

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบจัดการคลินิกทันตกรรม ครอบคลุมกระบวนการตั้งแต่การลงทะเบียนผู้ป่วย การบันทึก Dental Chart การวางแผนการรักษา ไปจนถึงการติดตามผล

---

## 🔄 Core Flows / Flow หลัก

### 1. Patient Registration Flow / Flow การลงทะเบียนผู้ป่วย

```
┌─────────────────┐
│  Patient        │
│  Arrives /      │
│  Calls          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check          │
│  Existing       │
│  Record         │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Existing│ │New   │
│Patient │ │Patient│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Create New Record
   │
   ▼
┌─────────────────┐
│  Collect        │
│  Personal &     │
│  Medical        │
│  History        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Record         │
│  Dental         │
│  Insurance      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify         │
│  Insurance      │
│  Coverage       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Sign Consent   │
│  Forms          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign         │
│  Patient ID     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Patient Arrives/Calls / ผู้ป่วยมาถึง/โทรมา**
   - Walk-in หรือ Online Booking
   - ระบุอาการเบื้องต้น
   - ตรวจสอบ Emergency หรือ Routine

2. **Check Existing Record / ตรวจสอบประวัติเดิม**
   - ค้นหาด้วยชื่อ, เบอร์โทร, HN
   - ตรวจสอบประวัติการรักษาเดิม
   - ตรวจสอบ Allergy History

3. **Collect Personal & Medical History / เก็บประวัติส่วนตัวและการแพทย์**
   - ข้อมูลส่วนตัว (ชื่อ, ที่อยู่, เบอร์โทร)
   - ประวัติการแพทย์ (โรคประจำตัว, ยาที่ใช้)
   - ประวัติแพ้ยา (Latex, Anesthesia, Antibiotics)
   - ประวัติทันตกรรม

4. **Record Dental Insurance / บันทึกประกันทันตกรรม**
   - บริษัทประกัน
   - หมายเลขกรมธรรม์
   - ความคุ้มครอง (Coverage Limits)

5. **Verify Insurance Coverage / ตรวจสอบสิทธิ์ประกัน**
   - ตรวจสอบ Real-time Eligibility
   - ตรวจสอบ Annual Maximum
   - ตรวจสอบ Waiting Period

6. **Sign Consent Forms / ลงนามใบยินยอม**
   - General Consent
   - HIPAA/PDPA Consent
   - Treatment Consent (ตามการรักษา)

---

### 2. Dental Chart Flow / Flow การบันทึก Dental Chart

```
┌─────────────────┐
│  Dentist        │
│  Opens Chart    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Load Previous  │
│  Dental Chart   │
│  (if exists)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Clinical       │
│  Examination    │
│  - Visual       │
│  - Probing      │
│  - Percussion   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Record         │
│  Tooth Status   │
│  (Per Tooth)    │
│  - Decay        │
│  - Missing      │
│  - Filled       │
│  - Crown        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Periodontal    │
│  Charting       │
│  - Pocket Depth │
│  - BOP          │
│  - Mobility     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Record         │
│  Occlusion &    │
│  TMJ Status     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Save Chart     │
│  with Timestamp │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Dentist Opens Chart / ทันตแพทย์เปิดแผนภูมิฟัน**
   - เลือกผู้ป่วยจากรายชื่อ
   - แสดง Dental Chart แบบ Interactive
   - ใช้ FDI Notation (11-48) หรือ Universal Numbering

2. **Load Previous Dental Chart / โหลด Chart เดิม**
   - แสดงสถานะฟันจาก Visit ก่อนหน้า
   - แสดงประวัติการรักษาบนฟันแต่ละซี่
   - แสดง Color-coded Status

3. **Clinical Examination / ตรวจทางคลินิก**
   - Visual Examination (ดูด้วยตา)
   - Probing (ใช้ Explorer สำรวจ)
   - Percussion Test (เคาะฟัน)
   - Vitality Test (ตรวจ Pulp)

4. **Record Tooth Status / บันทึกสถานะฟัน**
   - Decay (D): ตำแหน่ง Surface (M, O, D, B, L)
   - Missing (X): ฟันที่ถอนแล้ว
   - Filled (F): ฟันที่อุดแล้ว
   - Crown (C): ฟันที่ครอบ
   - Root Canal (RC): ฟันที่รักษารากฟัน

5. **Periodontal Charting / บันทึก Periodontal**
   - Pocket Depth (6 จุดต่อซี่)
   - Bleeding on Probing (BOP)
   - Gingival Recession
   - Tooth Mobility (Grade 1-3)

6. **Record Occlusion & TMJ / บันทึกการสบฟันและข้อต่อขากรรไกร**
   - Angle Classification (Class I/II/III)
   - TMJ Status (Click, Crepitus, Pain)
   - Maximum Opening

---

### 3. Treatment Plan Flow / Flow การวางแผนการรักษา

```
┌─────────────────┐
│  Review         │
│  Dental Chart   │
│  & X-rays       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Diagnose       │
│  Conditions     │
│  (ICD Codes)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create         │
│  Treatment Plan │
│  - Phase 1:     │
│    Emergency    │
│  - Phase 2:     │
│    Disease Ctrl │
│  - Phase 3:     │
│    Definitive   │
│  - Phase 4:     │
│    Maintenance  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Estimate       │
│  Costs per      │
│  Procedure      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check          │
│  Insurance      │
│  Coverage       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Present to     │
│  Patient        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Accept│  │Modify│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Adjust Plan
   │
   ▼
┌─────────────────┐
│  Sign Treatment │
│  Consent        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Review Dental Chart & X-rays / ทบทวน Chart และภาพ X-ray**
   - ทบทวนผลตรวจทั้งหมด
   - วิเคราะห์ X-ray ร่วม
   - พิจารณาประวัติการรักษา

2. **Diagnose Conditions / วินิจฉัยปัญหา**
   - ใช้ ICD-10 Code
   - กำหนดระดับความรุนแรง
   - จัดลำดับความสำคัญ

3. **Create Treatment Plan / สร้างแผนการรักษา**
   - Phase 1: Emergency (ปวด, บวม, ฉุกเฉิน)
   - Phase 2: Disease Control (ขูดหินปูน, อุดฟัน, ถอนฟัน)
   - Phase 3: Definitive (ครอบฟัน, สะพานฟัน, รากเทียม)
   - Phase 4: Maintenance (ตรวจสุขภาพ, ทำความสะอาด)

4. **Estimate Costs / ประเมินค่าใช้จ่าย**
   - คำนวณค่าใช้จ่ายแต่ละ Procedure
   - รวม Lab Fees (ถ้ามี)
   - ส่วนลด (ถ้ามี)

5. **Check Insurance Coverage / ตรวจสอบความคุ้มครองประกัน**
   - ตรวจสอบ CDT Code Coverage
   - คำนวณ Patient Copay
   - Pre-authorization (ถ้าจำเป็น)

6. **Present to Patient / นำเสนอต่อผู้ป่วย**
   - อธิบายแผนการรักษา
   - แสดงค่าใช้จ่ายและส่วนที่ประกันครอบคลุม
   - เสนอ Payment Plan (ถ้ามี)

---

### 4. Appointment Flow / Flow การนัดหมาย

```
┌─────────────────┐
│  Appointment    │
│  Request        │
│  (Online/Phone/ │
│   Walk-in)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check          │
│  Dentist        │
│  Availability   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Estimate       │
│  Duration       │
│  per Procedure  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Book           │
│  Appointment    │
│  Slot           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send           │
│  Confirmation   │
│  (SMS/Email)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Reminder  │
│  (24hr before)  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Show  │  │No-   │
│Up    │  │Show  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Mark No-show
   │              └──► Reschedule
   │
   ▼
┌─────────────────┐
│  Patient        │
│  Check-in       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Appointment Request / ขอนัดหมาย**
   - Online Booking ผ่าน Website/App
   - โทรนัดหมาย
   - Walk-in (ถ้ามีช่องว่าง)

2. **Check Dentist Availability / ตรวจสอบเวลาว่างของทันตแพทย์**
   - ตรวจสอบตาราง Calendar
   - ตรวจสอบ Operatory Room
   - ตรวจสอบ Equipment พร้อม

3. **Estimate Duration / ประเมินระยะเวลา**
   - Cleaning: 30-60 นาที
   - Filling: 30-45 นาที
   - Crown Prep: 60-90 นาที
   - Root Canal: 60-120 นาที

4. **Book Appointment Slot / จองช่วงเวลา**
   - บันทึก Dentist, Room, Time
   - บันทึก Procedure ที่จะทำ
   - บันทึก Special Requirements

5. **Send Confirmation / ส่งยืนยันนัดหมาย**
   - ส่ง SMS/Email ยืนยัน
   - แนบ Pre-visit Instructions
   - แนบแผนที่คลินิก

6. **Send Reminder / ส่งแจ้งเตือน**
   - 24 ชม. ก่อนนัด: SMS/Email
   - 2 ชม. ก่อนนัด: Push Notification
   - ให้ผู้ป่วยยืนยัน/เลื่อน

---

### 5. Procedure Flow / Flow การทำหัตถการ

```
┌─────────────────┐
│  Patient        │
│  Seated in      │
│  Chair          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review         │
│  Medical/Dental │
│  History        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Administer     │
│  Anesthesia     │
│  (if needed)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Perform        │
│  Procedure      │
│  per Treatment  │
│  Plan           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Document       │
│  Procedure      │
│  Notes          │
│  - CDT Code     │
│  - Materials    │
│  - Tooth #      │
│  - Surface      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update         │
│  Dental Chart   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Post-op        │
│  Instructions   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Schedule       │
│  Next Visit     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Patient Seated / ผู้ป่วยนั่งบนเก้าอี้**
   - ปรับเก้าอี้ทันตกรรม
   - เตรียมอุปกรณ์ตาม Procedure
   - สวม PPE

2. **Review History / ทบทวนประวัติ**
   - ตรวจสอบ Allergy
   - ตรวจสอบยาที่ใช้อยู่ (Blood Thinner)
   - ตรวจสอบอาการปัจจุบัน

3. **Administer Anesthesia / ให้ยาชา** (ถ้าจำเป็น)
   - Topical Anesthesia
   - Local Anesthesia (Infiltration/Block)
   - บันทึกประเภทและปริมาณ

4. **Perform Procedure / ทำหัตถการ**
   - ดำเนินการตามแผนการรักษา
   - ตรวจสอบ Occlusion หลังทำ
   - ถ่ายภาพ (ถ้าจำเป็น)

5. **Document Procedure Notes / บันทึกหัตถการ**
   - CDT Code (D0120, D2140, etc.)
   - Tooth Number & Surface
   - วัสดุที่ใช้ (Composite, Amalgam, etc.)
   - ภาวะแทรกซ้อน (ถ้ามี)

6. **Update Dental Chart / อัปเดต Dental Chart**
   - อัปเดตสถานะฟัน
   - บันทึก Treatment History
   - อัปเดต Treatment Plan Progress

7. **Post-op Instructions / คำแนะนำหลังทำ**
   - คำแนะนำเฉพาะ Procedure
   - ยาที่ต้องรับประทาน
   - สิ่งที่ควรหลีกเลี่ยง
   - เมื่อไหร่ควรกลับมาพบแพทย์ฉุกเฉิน

---

### 6. Billing Flow / Flow การเรียกเก็บเงิน

```
┌─────────────────┐
│  Procedure      │
│  Completed      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Charge Sheet   │
│  (CDT Codes)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check          │
│  Insurance      │
│  Claim          │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Insured│ │Self- │
│       │ │Pay   │
└──┬───┘  └──┬───┘
   │         │
   ▼         └──► Calculate Full Amount
┌─────────────────┐
│  Submit         │
│  Insurance      │
│  Claim          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Patient        │
│  Copay          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Collect        │
│  Payment        │
│  (Cash/Card/    │
│   Transfer)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Issue          │
│  Receipt        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Generate Charge Sheet / สร้างใบเรียกเก็บ**
   - รวม CDT Codes ที่ทำ
   - คำนวณราคาแต่ละ Procedure
   - รวมค่า Lab (ถ้ามี)

2. **Check Insurance Claim / ตรวจสอบสิทธิ์ประกัน**
   - ตรวจสอบ Coverage ต่อ Procedure
   - ตรวจสอบ Annual Maximum ที่เหลือ
   - ตรวจสอบ Pre-authorization Status

3. **Submit Insurance Claim / ส่งเคลมประกัน**
   - สร้าง Electronic Claim
   - แนบ X-ray (ถ้าจำเป็น)
   - ส่งผ่าน EDI/Portal

4. **Calculate Patient Copay / คำนวณส่วนที่ผู้ป่วยจ่าย**
   - Deductible
   - Copay Percentage
   - Non-covered Services

5. **Collect Payment / เก็บเงิน**
   - Cash / Credit/Debit Card / Transfer
   - Payment Plan (ผ่อนชำระ)
   - บันทึก Payment Method

6. **Issue Receipt / ออกใบเสร็จ**
   - ใบเสร็จรับเงิน
   - ใบเสร็จสำหรับเบิกประกัน
   - สำเนาอิเล็กทรอนิกส์

---

### 7. X-ray Flow / Flow การถ่ายภาพรังสี

```
┌─────────────────┐
│  Dentist        │
│  Orders X-ray   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select         │
│  X-ray Type     │
│  - Periapical   │
│  - Bitewing     │
│  - Panoramic    │
│  - CBCT         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Patient        │
│  Preparation    │
│  (Lead Apron)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Capture        │
│  Image          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Quality        │
│  Check          │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Good  │  │Retake│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Adjust & Retake
   │
   ▼
┌─────────────────┐
│  Store in       │
│  Patient Record │
│  (DICOM)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Dentist        │
│  Interprets     │
│  & Documents    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Dentist Orders X-ray / ทันตแพทย์สั่งถ่าย X-ray**
   - ระบุ Indication
   - ระบุ Area of Interest
   - ใช้ ALARA Principle (As Low As Reasonably Achievable)

2. **Select X-ray Type / เลือกประเภท X-ray**
   - Periapical: ดูรากฟันเฉพาะซี่
   - Bitewing: ดูฟันกรามและหินปูน
   - Panoramic (OPG): ดูฟันทั้งปาก
   - CBCT: 3D Imaging สำหรับ Implant/Surgery

3. **Patient Preparation / เตรียมผู้ป่วย**
   - สวม Lead Apron/Thyroid Shield
   - ถอดเครื่องประดับ
   - จัดท่า

4. **Capture Image / ถ่ายภาพ**
   - ใช้ Digital Sensor / Phosphor Plate
   - ตั้งค่า Exposure Parameters
   - ถ่ายภาพ

5. **Quality Check / ตรวจสอบคุณภาพ**
   - ตรวจสอบความคมชัด
   - ตรวจสอบ Coverage
   - ตรวจสอบ Contrast

6. **Store in Patient Record / จัดเก็บในประวัติผู้ป่วย**
   - บันทึกเป็น DICOM Format
   - Link กับ Patient Record
   - บันทึก Exposure Data

7. **Dentist Interprets / ทันตแพทย์อ่านผล**
   - วิเคราะห์ Findings
   - บันทึกรายงาน
   - อ้างอิงในแผนการรักษา

---

### 8. Follow-up Flow / Flow การติดตามผล

```
┌─────────────────┐
│  Treatment      │
│  Completed      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Follow-up  │
│  Schedule       │
│  based on       │
│  Procedure      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send           │
│  Follow-up      │
│  Reminder       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Follow-up      │
│  Visit          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Evaluate       │
│  Treatment      │
│  Outcome        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Good  │  │Issue │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Additional Treatment
   │
   ▼
┌─────────────────┐
│  Schedule       │
│  Regular        │
│  Check-up       │
│  (6 months)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send           │
│  Recall         │
│  Notification   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Set Follow-up Schedule / กำหนดตารางติดตามผล**
   - Filling: 1-2 สัปดาห์
   - Root Canal: 1 สัปดาห์, 3 เดือน, 6 เดือน
   - Extraction: 1 สัปดาห์
   - Implant: 1 สัปดาห์, 1 เดือน, 3 เดือน
   - Crown: 1-2 สัปดาห์ (หลังใส่)

2. **Send Follow-up Reminder / ส่งแจ้งเตือนติดตามผล**
   - SMS/Email ก่อนวันนัด
   - Push Notification
   - โทรศัพท์ (ถ้าไม่ตอบ)

3. **Follow-up Visit / การมาตรวจติดตาม**
   - ตรวจสอบ Healing
   - ตรวจสอบ Symptoms
   - ถ่าย X-ray (ถ้าจำเป็น)

4. **Evaluate Treatment Outcome / ประเมินผลการรักษา**
   - ตรวจสอบความสำเร็จ
   - บันทึกผลลัพธ์
   - ถ่ายภาพ Before/After

5. **Schedule Regular Check-up / นัดตรวจสุขภาพปกติ**
   - ทุก 6 เดือน
   - ขูดหินปูน + ตรวจสุขภาพ
   - ถ่าย Bitewing X-ray ทุก 1-2 ปี

6. **Send Recall Notification / ส่งแจ้งเตือน Recall**
   - แจ้งเตือนอัตโนมัติก่อน 2 สัปดาห์
   - หลายช่องทาง (SMS, Email, LINE)
   - Recall หลายรอบถ้าไม่ตอบ

---

## 📝 Notes / หมายเหตุ

### Standards & Compliance / มาตรฐานที่เกี่ยวข้อง

- **ADA CDT Codes**: รหัสหัตถการทันตกรรม
- **FDI Tooth Notation**: ระบบหมายเลขฟัน
- **HIPAA/PDPA**: การปกป้องข้อมูลผู้ป่วย
- **OSHA**: มาตรฐานความปลอดภัยในการทำงาน
- **Infection Control**: แนวทาง CDC สำหรับทันตกรรม

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- ใช้ Digital Imaging สำหรับ X-ray ลด Retake
- ใช้ Online Booking ลดเวลาจัดคิว
- ใช้ Automated Insurance Verification
- ใช้ Template Notes สำหรับ Common Procedures

### Security Considerations / ข้อควรพิจารณาด้านความปลอดภัย

- เข้ารหัส Patient Records
- Access Control ตาม Role (Dentist, Hygienist, Front Desk)
- Audit Trail ทุกการเข้าถึงข้อมูล
- Backup ข้อมูลอัตโนมัติ
- Secure Messaging สำหรับ Patient Communication

---

**Last Updated:** February 24, 2026
