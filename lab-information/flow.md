# Lab Information System (LIS) Flow / Flow ระบบสารสนเทศห้องปฏิบัติการ

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ Lab Information System (LIS) ครอบคลุมกระบวนการสำคัญตั้งแต่การสั่งตรวจ การเก็บและติดตามตัวอย่าง การเชื่อมต่อเครื่องมือ การบันทึกและตรวจสอบผล การแจ้งเตือนค่าวิกฤต การสร้างรายงาน และการควบคุมคุณภาพ

---

## 🔄 Core Flows / Flow หลัก

### 1. Test Order Flow / Flow การสั่งตรวจ

```
┌─────────────────┐
│  Physician      │
│  Orders Test    │
│  (CPOE)         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Order          │
│  (Patient,      │
│  Test, Priority)│
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Return to Ordering Provider
   │
   ▼
┌─────────────────┐
│  Check          │
│  Duplicate      │
│  Order          │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│New   │  │Duplicate│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Alert & Confirm
   │
   ▼
┌─────────────────┐
│  Assign         │
│  Accession      │
│  Number         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Collection     │
│  Labels         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Special  │
│  Requirements   │
│  (Fasting,      │
│  Timing, Prep)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send to        │
│  Collection     │
│  Queue          │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Physician Orders Test / แพทย์สั่งตรวจ**
   - สั่งผ่าน CPOE (EHR)
   - เลือก Test(s) จาก Test Catalog
   - กำหนด Priority (Stat/Routine/Timed)
   - ระบุ Clinical Indication

2. **Validate Order / ตรวจสอบคำสั่ง**
   - ตรวจสอบ Patient Identity
   - ตรวจสอบ Test Availability
   - ตรวจสอบ Specimen Type ที่ต้องการ
   - ตรวจสอบ Ordering Privileges

3. **Check Duplicate Order / ตรวจสอบคำสั่งซ้ำ**
   - ตรวจสอบว่ามี Test เดียวกันที่สั่งไปแล้วหรือไม่
   - กำหนด Duplicate Window (เช่น 24 ชม.)
   - แจ้งเตือนถ้าซ้ำ

4. **Assign Accession Number / กำหนดหมายเลข Accession**
   - สร้าง Accession Number อัตโนมัติ
   - เป็น Unique ID สำหรับ Lab Order
   - Link กับ Patient & Visit

5. **Generate Collection Labels / สร้างฉลากเก็บตัวอย่าง**
   - พิมพ์ Label (Patient Name, MRN, DOB)
   - ระบุ Specimen Type (สี Tube: Purple/Green/Red)
   - พิมพ์ Barcode สำหรับ Scan

6. **Check Special Requirements / ตรวจสอบข้อกำหนดพิเศษ**
   - ต้องอดอาหาร (Fasting)
   - ต้องเก็บเวลาที่กำหนด (Timed Specimen)
   - ต้องเตรียมตัวพิเศษ (Drug Level - Trough/Peak)

7. **Send to Collection Queue / ส่งเข้าคิวเก็บตัวอย่าง**
   - แสดงใน Phlebotomy Queue
   - จัดลำดับตาม Priority

---

### 2. Sample Collection & Tracking Flow / Flow การเก็บและติดตามตัวอย่าง

```
┌─────────────────┐
│  Phlebotomist   │
│  Receives       │
│  Collection     │
│  Order          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify Patient │
│  Identity       │
│  (2 Identifiers)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Collect        │
│  Specimen       │
│  (Blood/Urine/  │
│  etc.)          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Label          │
│  Specimen       │
│  at Bedside     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Scan Specimen  │
│  & Patient      │
│  Barcode        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Match │  │Mismatch│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Re-label / Re-collect
   │
   ▼
┌─────────────────┐
│  Transport to   │
│  Lab            │
│  (Chain of      │
│  Custody)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Lab Receiving  │
│  & Specimen     │
│  Check-in       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Accept│  │Reject │
│      │  │(Hemo- │
│      │  │lyzed, │
│      │  │Clotted)│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Request Re-collection
   │
   ▼
┌─────────────────┐
│  Route to       │
│  Appropriate    │
│  Department     │
│  (Chemistry/    │
│  Hematology)    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Phlebotomist Receives Order / เจ้าหน้าที่เจาะเลือดรับคำสั่ง**
   - ดูคิวใน Mobile App / Worklist
   - เตรียมอุปกรณ์ (Tubes, Needles)
   - ไปหาผู้ป่วย

2. **Verify Patient Identity / ยืนยันตัวตนผู้ป่วย**
   - ใช้ 2 Identifiers (ชื่อ + วันเกิด หรือ MRN)
   - Scan ข้อมือผู้ป่วย (Wristband)
   - ถ้า IPD: ตรวจสอบข้อมือ

3. **Collect Specimen / เก็บตัวอย่าง**
   - เจาะเลือด (Venipuncture/Finger Stick)
   - เก็บปัสสาวะ (Urine)
   - เก็บตัวอย่างอื่น (CSF, Swab, Stool)

4. **Label Specimen at Bedside / ติดฉลากที่ข้างเตียง**
   - ติดฉลากทันทีหลังเก็บ (ห้ามติดล่วงหน้า)
   - ระบุ Patient Name, MRN, Date/Time
   - ระบุ Collector Initials

5. **Scan Specimen & Patient Barcode / สแกนบาร์โค้ด**
   - Scan Label บน Tube
   - Scan ข้อมือผู้ป่วย
   - System ยืนยัน Match

6. **Transport to Lab / ขนส่งไปยัง Lab**
   - ใช้ Pneumatic Tube System (ถ้ามี)
   - ขนส่งด้วย Courier
   - รักษาอุณหภูมิที่เหมาะสม
   - บันทึก Chain of Custody

7. **Lab Receiving & Specimen Check-in / Lab รับและตรวจสอบตัวอย่าง**
   - Scan เข้าระบบ
   - ตรวจสอบ Specimen Quality (Hemolyzed? Clotted? Insufficient?)
   - Accept หรือ Reject

8. **Route to Department / ส่งไปยังแผนก**
   - Chemistry, Hematology, Microbiology, etc.
   - Aliquot (แบ่งตัวอย่าง) ถ้าจำเป็น
   - Centrifuge (ถ้าต้องการ Serum/Plasma)

---

### 3. Instrument Integration Flow / Flow การเชื่อมต่อเครื่องมือ

```
┌─────────────────┐
│  Load Specimen  │
│  onto Analyzer  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Analyzer       │
│  Reads Barcode  │
│  & Queries LIS  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  LIS Sends      │
│  Test Order     │
│  to Analyzer    │
│  (Host Query)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Analyzer       │
│  Processes      │
│  Sample         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Analyzer       │
│  Sends Results  │
│  to LIS         │
│  (HL7 / ASTM)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  LIS Auto-      │
│  validates      │
│  (Rules Engine) │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Auto  │  │Manual│
│Release│ │Review│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Technician Review
   │
   ▼
┌─────────────────┐
│  Results        │
│  Available      │
│  in EHR         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Load Specimen onto Analyzer / ใส่ตัวอย่างเข้าเครื่อง**
   - วาง Tube บน Rack
   - ใส่เข้า Analyzer
   - Automated Track System (ถ้ามี)

2. **Analyzer Reads Barcode & Queries LIS / เครื่องอ่านบาร์โค้ดและถาม LIS**
   - เครื่อง Scan Barcode บน Tube
   - ส่ง Query ไปยัง LIS (HL7 Host Query)
   - รับ Test List ที่ต้องทำ

3. **LIS Sends Test Order / LIS ส่งคำสั่งตรวจ**
   - ส่ง Order Message (ASTM/HL7)
   - ระบุ Test Codes
   - ระบุ Sample Type

4. **Analyzer Processes Sample / เครื่องประมวลผลตัวอย่าง**
   - วิเคราะห์ตัวอย่าง
   - คำนวณผล
   - ตรวจสอบ QC Flags

5. **Analyzer Sends Results to LIS / เครื่องส่งผลไปยัง LIS**
   - ส่งผ่าน HL7 OUL/ORU Message
   - ส่ง Numeric Results, Units, Flags
   - ส่ง Instrument QC Flags

6. **LIS Auto-validates / LIS ตรวจสอบอัตโนมัติ**
   - ตรวจสอบ Delta Check (เปรียบเทียบกับผลก่อนหน้า)
   - ตรวจสอบ Critical Value Range
   - ตรวจสอบ Linearity / Absurd Values
   - Apply Auto-verification Rules

7. **Results Available in EHR / ผลพร้อมใน EHR**
   - ส่งผลกลับ EHR ผ่าน HL7 ORU
   - แสดงใน Patient Chart
   - Notify Ordering Physician

---

### 4. Result Entry & Validation Flow / Flow การบันทึกและตรวจสอบผล

```
┌─────────────────┐
│  Results        │
│  Received       │
│  (Auto/Manual)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply Normal   │
│  Range          │
│  (Age/Gender    │
│  Specific)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Flag Abnormal  │
│  Results        │
│  (H/L/Critical) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Delta Check    │
│  (Compare with  │
│  Previous)      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Investigate & Possibly Re-run
   │
   ▼
┌─────────────────┐
│  Technician     │
│  Review &       │
│  Verification   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Pathologist    │
│  Sign-off       │
│  (if required)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Release        │
│  Results        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Results Received / รับผล**
   - รับจาก Analyzer (Automated)
   - กรอกด้วยมือ (Manual Entry) สำหรับ Manual Tests
   - Import จาก Reference Lab

2. **Apply Normal Range / ใส่ค่าปกติ**
   - กำหนด Normal Range ตามอายุและเพศ
   - ใช้ LOINC Code สำหรับ Standardization
   - แสดง Reference Range ข้างผล

3. **Flag Abnormal Results / ทำเครื่องหมายผลผิดปกติ**
   - H (High) / L (Low)
   - HH (Critical High) / LL (Critical Low)
   - Panic Values

4. **Delta Check / ตรวจสอบ Delta**
   - เปรียบเทียบกับผลครั้งก่อน
   - ตรวจจับ % Change ที่ผิดปกติ
   - ป้องกัน Specimen Mix-up

5. **Technician Review & Verification / นักเทคนิคตรวจสอบ**
   - ตรวจสอบ Specimen Quality
   - ตรวจสอบ Instrument QC ผ่านหรือไม่
   - Re-run ถ้าจำเป็น
   - Electronic Sign-off

6. **Pathologist Sign-off / พยาธิแพทย์ลงนาม** (ถ้าจำเป็น)
   - Histopathology Results
   - Cytology Results
   - Complex Interpretive Tests

7. **Release Results / ปล่อยผล**
   - ส่งผลไปยัง EHR
   - ส่ง Alert ถ้าเป็น Critical
   - อัปเดต Patient Chart

---

### 5. Critical Value Alert Flow / Flow การแจ้งเตือนค่าวิกฤต

```
┌─────────────────┐
│  Result Hits    │
│  Critical       │
│  Threshold      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify Result  │
│  (Re-run /      │
│  Confirm)       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Confirmed│ │Error│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Discard & Re-test
   │
   ▼
┌─────────────────┐
│  Notify         │
│  Ordering       │
│  Physician      │
│  (Phone Call)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Document       │
│  Read-back      │
│  (Who, When,    │
│  Value Read)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Physician      │
│  Acknowledges   │
│  in EHR         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Track          │
│  Notification   │
│  Turnaround     │
│  Time           │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Result Hits Critical Threshold / ผลถึงค่าวิกฤต**
   - ระบบตรวจจับผลที่อยู่ใน Critical Range
   - เช่น Potassium > 6.5, Glucose < 40, Hgb < 5.0
   - แจ้งเตือน Technician ทันที

2. **Verify Result / ยืนยันผล**
   - Re-run Sample
   - ตรวจสอบ Specimen Quality
   - ยืนยันว่าผลถูกต้อง

3. **Notify Ordering Physician / แจ้งแพทย์ผู้สั่ง**
   - โทรศัพท์แจ้งแพทย์โดยตรง
   - แจ้งพยาบาลประจำ Ward (ถ้าแพทย์ไม่ว่าง)
   - ส่ง Alert ผ่านระบบ (เสริม)

4. **Document Read-back / บันทึก Read-back**
   - บันทึกชื่อผู้รับแจ้ง
   - บันทึกเวลาแจ้ง
   - Read-back ค่าที่แจ้ง
   - บันทึก Technician ที่แจ้ง

5. **Physician Acknowledges / แพทย์ตอบรับ**
   - แพทย์ Acknowledge ใน EHR
   - บันทึก Action Taken
   - Track Acknowledgement Time

6. **Track Notification Turnaround Time / ติดตามเวลา**
   - วัด Time from Result to Notification
   - Target: ภายใน 15-30 นาที
   - รายงาน Compliance Rate

---

### 6. Report Generation Flow / Flow การสร้างรายงานผล

```
┌─────────────────┐
│  All Results    │
│  Verified &     │
│  Released       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Compile        │
│  Results into   │
│  Report         │
│  Template       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add            │
│  Interpretive   │
│  Comments       │
│  (if applicable)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Format         │
│  Report         │
│  (PDF/HL7/FHIR) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Distribute     │
│  Report         │
│  (EHR/Print/    │
│  Portal)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Archive        │
│  Report         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **All Results Verified & Released / ผลทั้งหมดผ่านการตรวจสอบ**
   - ตรวจสอบว่าผลครบทุก Test ใน Order
   - Partial Results อาจส่งก่อน (Preliminary)

2. **Compile Results into Report / รวบรวมผลเข้ารายงาน**
   - จัดกลุ่มผลตาม Category
   - แสดง Normal Range, Flags
   - แสดง Previous Results (Comparison)

3. **Add Interpretive Comments / เพิ่มความเห็น**
   - Pathologist Comments (Histopathology)
   - Microbiologist Comments (Culture & Sensitivity)
   - Suggested Follow-up Tests

4. **Format Report / จัดรูปแบบรายงาน**
   - PDF สำหรับ Print / Patient Portal
   - HL7 ORU สำหรับ EHR Integration
   - FHIR DiagnosticReport สำหรับ Modern Systems

5. **Distribute Report / กระจายรายงาน**
   - ส่งไปยัง EHR (HL7/FHIR)
   - พิมพ์กระดาษ (ถ้าจำเป็น)
   - แสดงใน Patient Portal
   - Fax/Email ไปยังแพทย์ภายนอก

6. **Archive Report / จัดเก็บรายงาน**
   - จัดเก็บในระบบ LIS
   - Retention Period: 10+ ปี
   - พร้อมสำหรับ Retrieval & Audit

---

### 7. Quality Control Flow / Flow การควบคุมคุณภาพ

```
┌─────────────────┐
│  Daily QC       │
│  Schedule       │
│  Triggered      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Run QC         │
│  Materials      │
│  (Low/Normal/   │
│  High)          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Record QC      │
│  Results        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Evaluate       │
│  Westgard       │
│  Rules          │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│In    │  │Out of│
│Control│ │Control│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Troubleshoot
   │                └──► Calibrate / Maintenance
   │                      └──► Re-run QC
   │
   ▼
┌─────────────────┐
│  Approve QC     │
│  & Release      │
│  Patient        │
│  Results        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Levey-Jennings │
│  Chart          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Participate    │
│  in External    │
│  QA (PT/EQA)    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Daily QC Schedule Triggered / กำหนดการ QC ประจำวัน**
   - QC ต้องรันก่อนปล่อยผลผู้ป่วย
   - กำหนดรอบ QC (ต้นกะ, กลางกะ, เปลี่ยน Reagent)

2. **Run QC Materials / รัน QC**
   - รัน Low, Normal, High Level Controls
   - ใช้ Commercial QC Materials
   - บันทึก Lot Number & Expiry

3. **Record QC Results / บันทึกผล QC**
   - บันทึกในระบบ LIS
   - Plot ใน Levey-Jennings Chart
   - คำนวณ Mean, SD, CV%

4. **Evaluate Westgard Rules / ประเมินตามกฎ Westgard**
   - 1-2s: Warning Rule
   - 1-3s: Reject (Random Error)
   - 2-2s: Reject (Systematic Error)
   - R-4s: Reject (Random Error)
   - 4-1s / 10x: Reject (Systematic Error)

5. **Troubleshoot / แก้ไขปัญหา** (ถ้า Out of Control)
   - ตรวจสอบ Reagent (Expired? Contaminated?)
   - ตรวจสอบ Calibration
   - ทำ Maintenance
   - Re-run QC

6. **Approve QC & Release Results / อนุมัติ QC และปล่อยผล**
   - Supervisor Sign-off QC
   - อนุญาตให้ปล่อยผลผู้ป่วย

7. **Generate Levey-Jennings Chart / สร้างกราฟ Levey-Jennings**
   - แสดง Trend ของ QC ตลอดเดือน
   - ตรวจจับ Drift / Shift
   - รายงานต่อ Lab Director

8. **External QA / ประกันคุณภาพภายนอก**
   - เข้าร่วม PT (Proficiency Testing)
   - เข้าร่วม EQA (External Quality Assessment)
   - วิเคราะห์ผล PT
   - Corrective Action ถ้า Unacceptable

---

## 📝 Notes / หมายเหตุ

### HL7 / Interface Standards / มาตรฐาน HL7

- **HL7 v2.x**: ORM (Order), ORU (Result) - มาตรฐานหลัก
- **ASTM E1381/E1394**: Instrument Interface Protocol
- **FHIR**: ServiceRequest, DiagnosticReport, Observation
- **LIS2-A2**: Communication with Automated Clinical Laboratory Systems

### LOINC (Logical Observation Identifiers Names and Codes)

- ระบบรหัสสากลสำหรับ Lab Tests & Clinical Observations
- ใช้ LOINC Code แทน Local Code เพื่อ Interoperability
- ตัวอย่าง: 2160-0 = Creatinine, 2345-7 = Glucose

### Instrument Interface / การเชื่อมต่อเครื่องมือ

- **Uni-directional**: เครื่องส่งผลอย่างเดียว
- **Bi-directional**: เครื่องรับ Order + ส่งผล (Host Query)
- **Middleware**: ซอฟต์แวร์กลางเชื่อมต่อหลายเครื่อง
- Protocol: Serial (RS-232), TCP/IP, HL7

### Quality / คุณภาพ

- **ISO 15189**: Medical Laboratory Accreditation
- **CAP (College of American Pathologists)**: Lab Accreditation
- **CLIA**: Clinical Laboratory Improvement Amendments
- Six Sigma สำหรับ Lab Quality Metrics

### Compliance / การปฏิบัติตามกฎระเบียบ

- สภาเทคนิคการแพทย์ (Thai MSLT)
- กฎกระทรวงว่าด้วยห้องปฏิบัติการ
- HIPAA/PDPA สำหรับ Patient Data
- Specimen Retention Policies

---

**Last Updated:** February 24, 2026
