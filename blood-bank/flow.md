# Blood Bank System Flow / Flow ระบบธนาคารเลือด

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบธนาคารเลือด ครอบคลุมกระบวนการตั้งแต่การลงทะเบียนผู้บริจาค การคัดกรอง การเก็บเลือด การตรวจสอบ ไปจนถึงการจ่ายเลือดให้ผู้ป่วย

---

## 🔄 Core Flows / Flow หลัก

### 1. Donor Registration Flow / Flow การลงทะเบียนผู้บริจาคเลือด

```
┌─────────────────┐
│  Donor Arrives  │
│  at Blood Bank  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Donor    │
│  Database       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Existing│ │New   │
│Donor   │ │Donor │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Create New Record
   │
   ▼
┌─────────────────┐
│  Verify         │
│  Identity       │
│  (ID Card)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update         │
│  Personal       │
│  Information    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Last     │
│  Donation Date  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│OK    │  │Too   │
│(≥56d)│  │Early │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Defer & Reschedule
   │
   ▼
┌─────────────────┐
│  Fill Donor     │
│  Health         │
│  Questionnaire  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Donor Arrives / ผู้บริจาคมาถึง**
   - ลงทะเบียนที่เคาน์เตอร์
   - รับบัตรคิว
   - ตรวจสอบนัดหมาย (ถ้ามี)

2. **Check Donor Database / ตรวจสอบฐานข้อมูลผู้บริจาค**
   - ค้นหาด้วย National ID
   - ตรวจสอบประวัติการบริจาค
   - ตรวจสอบ Deferral History

3. **Verify Identity / ยืนยันตัวตน**
   - ตรวจบัตรประชาชน
   - ถ่ายภาพผู้บริจาค
   - บันทึก Biometric (ถ้ามี)

4. **Update Personal Information / อัปเดตข้อมูลส่วนตัว**
   - ที่อยู่, เบอร์โทร
   - อาชีพ, ประวัติการเดินทาง
   - ข้อมูลติดต่อฉุกเฉิน

5. **Check Last Donation Date / ตรวจสอบวันบริจาคล่าสุด**
   - Whole Blood: ≥ 56 วัน (8 สัปดาห์)
   - Platelet: ≥ 14 วัน
   - Plasma: ≥ 28 วัน

6. **Fill Donor Health Questionnaire / กรอกแบบสอบถามสุขภาพ**
   - ประวัติสุขภาพ
   - ยาที่ใช้อยู่
   - พฤติกรรมเสี่ยง
   - ประวัติการเดินทาง

---

### 2. Screening Flow / Flow การคัดกรองผู้บริจาค

```
┌─────────────────┐
│  Review Health  │
│  Questionnaire  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Physical       │
│  Examination    │
│  - Weight       │
│  - BP           │
│  - Temperature  │
│  - Hemoglobin   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Determine Deferral
   │              │
   │         ┌────┴────┐
   │         │         │
   │         ▼         ▼
   │    ┌──────┐  ┌──────┐
   │    │Temp  │  │Perm  │
   │    │Defer │  │Defer │
   │    └──┬───┘  └──┬───┘
   │       │         │
   │       └──► Set  └──► Flag
   │          Return    Permanent
   │          Date
   │
   ▼
┌─────────────────┐
│  Physician      │
│  Approval       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Donor          │
│  Cleared for    │
│  Collection     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Review Health Questionnaire / ทบทวนแบบสอบถามสุขภาพ**
   - แพทย์/พยาบาลทบทวนคำตอบ
   - สอบถามเพิ่มเติม (ถ้ามีข้อสงสัย)
   - ตรวจสอบเกณฑ์ Deferral

2. **Physical Examination / ตรวจร่างกาย**
   - น้ำหนัก: ≥ 45 กก.
   - ความดันโลหิต: 90/60 - 180/100 mmHg
   - อุณหภูมิ: ≤ 37.5°C
   - ชีพจร: 50-100 bpm
   - Hemoglobin: ≥ 12.5 g/dL

3. **Determine Deferral / กำหนดการเลื่อน** (ถ้าไม่ผ่าน)
   - Temporary Deferral: ไข้, ยาบางชนิด, การเดินทาง
   - Permanent Deferral: HIV+, Hepatitis B/C, โรคเลือดบางชนิด

4. **Physician Approval / แพทย์อนุมัติ**
   - แพทย์ลงนามอนุมัติ
   - บันทึกใน Electronic Signature

5. **Donor Cleared for Collection / ผู้บริจาคพร้อมเก็บเลือด**
   - ออก Donation Number
   - เตรียม Blood Bag Set
   - ส่งต่อไปห้องเก็บเลือด

---

### 3. Collection Flow / Flow การเก็บเลือด

```
┌─────────────────┐
│  Prepare        │
│  Collection     │
│  Setup          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify Donor   │
│  & Bag Labels   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Venipuncture   │
│  & Collection   │
│  Start          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Monitor        │
│  Collection     │
│  - Volume       │
│  - Time         │
│  - Donor Status │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Normal│  │Adverse│
│      │  │Reaction│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Stop & Treat Donor
   │
   ▼
┌─────────────────┐
│  Collection     │
│  Complete       │
│  (450ml ±10%)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Collect        │
│  Test Samples   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Donor          │
│  Post-care      │
│  & Refreshments │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Prepare Collection Setup / เตรียมอุปกรณ์เก็บเลือด**
   - เตรียม Blood Bag Set (ตาม Component ที่ต้องการ)
   - ตรวจสอบวันหมดอายุของ Bag
   - เตรียม Anticoagulant

2. **Verify Donor & Bag Labels / ตรวจสอบผู้บริจาคและฉลาก**
   - ยืนยันตัวตนผู้บริจาคอีกครั้ง
   - ติด Label บน Blood Bag
   - ติด Label บน Test Tubes
   - Barcode Match Verification

3. **Venipuncture & Collection Start / เจาะเลือดและเริ่มเก็บ**
   - เลือก Vein ที่เหมาะสม
   - ทำความสะอาดผิวหนัง (Aseptic Technique)
   - เริ่มเก็บเลือด

4. **Monitor Collection / เฝ้าสังเกตระหว่างเก็บเลือด**
   - ตรวจสอบ Volume (Scale Agitator)
   - ตรวจสอบ Flow Rate
   - สังเกตอาการผู้บริจาค

5. **Collection Complete / เก็บเลือดเสร็จ**
   - ปริมาณเป้าหมาย: 450 ml ± 10%
   - Seal Tubing
   - บันทึก Collection Time

6. **Collect Test Samples / เก็บตัวอย่างเลือดสำหรับตรวจ**
   - เก็บ Pilot Tubes
   - Label ตรงกับ Blood Bag
   - ส่งไป Lab

7. **Donor Post-care / ดูแลหลังบริจาค**
   - กดห้ามเลือดที่จุดเจาะ
   - พักผ่อน 15-20 นาที
   - ให้อาหารว่างและเครื่องดื่ม
   - ให้คำแนะนำหลังบริจาค

---

### 4. Testing Flow / Flow การตรวจสอบเลือด

```
┌─────────────────┐
│  Receive        │
│  Test Samples   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Blood Group    │
│  Typing         │
│  (ABO & Rh)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Antibody       │
│  Screening      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Infectious     │
│  Disease        │
│  Testing        │
│  - HIV          │
│  - HBV/HCV      │
│  - Syphilis     │
│  - Malaria      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  NAT Testing    │
│  (Nucleic Acid) │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│All   │  │Reactive│
│Negative│ │       │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Discard Unit
   │              └──► Notify Donor
   │
   ▼
┌─────────────────┐
│  Label Unit     │
│  with Results   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Release to     │
│  Inventory      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Receive Test Samples / รับตัวอย่างเลือด**
   - ตรวจสอบ Label ตรงกัน
   - บันทึกเวลารับ
   - ตรวจสอบสภาพตัวอย่าง

2. **Blood Group Typing / ตรวจกรุ๊ปเลือด**
   - Forward Typing (Anti-A, Anti-B, Anti-D)
   - Reverse Typing (A1 cells, B cells)
   - ตรวจ Rh Subgroups (ถ้าจำเป็น)
   - ตรวจ Weak D (ถ้า Rh negative)

3. **Antibody Screening / ตรวจ Antibody**
   - Indirect Antiglobulin Test (IAT)
   - ตรวจกับ Screening Cells (3-cell panel)
   - Antibody Identification (ถ้า Positive)

4. **Infectious Disease Testing / ตรวจโรคติดเชื้อ**
   - HIV 1/2 (Antibody + Antigen)
   - Hepatitis B (HBsAg)
   - Hepatitis C (Anti-HCV)
   - Syphilis (VDRL/RPR)
   - Malaria (ในพื้นที่เสี่ยง)

5. **NAT Testing / ตรวจ NAT**
   - HIV RNA
   - HBV DNA
   - HCV RNA
   - ลด Window Period

6. **Label Unit with Results / ติดฉลากผลตรวจ**
   - ติด Blood Group Label
   - ติด Expiration Date
   - ติด Component Label

7. **Release to Inventory / ปล่อยเข้าคลังเลือด**
   - อัปเดต Status = Available
   - จัดเก็บตาม Component Type
   - บันทึกเข้า Inventory System

---

### 5. Processing Flow / Flow การแปรรูปส่วนประกอบเลือด

```
┌─────────────────┐
│  Whole Blood    │
│  Unit Received  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Weigh &        │
│  Inspect        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Centrifuge     │
│  (Separation)   │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────┐
│  Component Separation           │
│                                 │
│  ┌──────┐ ┌──────┐ ┌──────┐   │
│  │RBC   │ │Plasma│ │Buffy │   │
│  │(pRBC)│ │      │ │Coat  │   │
│  └──┬───┘ └──┬───┘ └──┬───┘   │
└─────┼────────┼────────┼────────┘
      │        │        │
      ▼        ▼        ▼
┌──────┐ ┌──────┐ ┌──────┐
│Add   │ │Freeze│ │Pool  │
│Additive│ │Plasma│ │for   │
│Solution│ │(-30°C)│ │Platelet│
└──┬───┘ └──┬───┘ └──┬───┘
   │        │        │
   ▼        ▼        ▼
┌──────┐ ┌──────┐ ┌──────┐
│Store │ │FFP/  │ │Platelet│
│2-6°C │ │Cryo  │ │Conc  │
│35days│ │1 year│ │5 days│
└──────┘ └──────┘ └──────┘
```

**ขั้นตอนการทำงาน:**

1. **Whole Blood Unit Received / รับถุงเลือดทั้งหมด**
   - ตรวจสอบ Label
   - บันทึกเวลารับ
   - ตรวจสอบ Temperature Log

2. **Weigh & Inspect / ชั่งน้ำหนักและตรวจสอบ**
   - ชั่งน้ำหนักถุงเลือด
   - ตรวจสอบการรั่วซึม
   - ตรวจสอบสี (ไม่มี Hemolysis)

3. **Centrifuge / ปั่นแยก**
   - Soft Spin สำหรับ PRP Method
   - Hard Spin สำหรับ Buffy Coat Method
   - ตั้งค่า Speed/Time/Temperature

4. **Component Separation / แยกส่วนประกอบ**
   - pRBC (Packed Red Blood Cells)
   - Plasma (Fresh Frozen Plasma)
   - Buffy Coat (สำหรับ Platelet)

5. **Process Each Component / แปรรูปแต่ละส่วน**
   - pRBC: เพิ่ม Additive Solution (SAGM), Leukoreduction
   - Plasma: แช่แข็งภายใน 8 ชม. → FFP
   - Platelet: Pool Buffy Coat + Platelet Additive Solution

6. **Storage / จัดเก็บ**
   - pRBC: 2-6°C, อายุ 35-42 วัน
   - FFP: ≤ -25°C, อายุ 1 ปี
   - Platelet: 20-24°C + Agitation, อายุ 5 วัน
   - Cryoprecipitate: ≤ -25°C, อายุ 1 ปี

---

### 6. Storage & Inventory Flow / Flow การจัดเก็บและจัดการคลังเลือด

```
┌─────────────────┐
│  Component      │
│  Processed &    │
│  Released       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign to      │
│  Storage        │
│  Location       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Monitor        │
│  Temperature    │
│  (Continuous)   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Normal│  │Alarm │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Investigate & Quarantine
   │
   ▼
┌─────────────────┐
│  Daily          │
│  Inventory      │
│  Check          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check          │
│  Expiration     │
│  Dates          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  FIFO           │
│  Management     │
│  (First In      │
│  First Out)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Stock Report   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Assign to Storage Location / จัดเข้าตำแหน่งจัดเก็บ**
   - กำหนด Refrigerator/Freezer/Incubator
   - กำหนด Shelf/Slot
   - บันทึก Location ใน System

2. **Monitor Temperature / เฝ้าระวังอุณหภูมิ**
   - ตรวจวัดอุณหภูมิอย่างต่อเนื่อง
   - แจ้งเตือนเมื่อออกนอกช่วง
   - บันทึก Temperature Log

3. **Daily Inventory Check / ตรวจสอบคลังประจำวัน**
   - นับจำนวน Stock ตาม Blood Group
   - ตรวจสอบ Physical vs System
   - รายงานความคลาดเคลื่อน

4. **Check Expiration Dates / ตรวจสอบวันหมดอายุ**
   - แจ้งเตือน Near-expiry Units (3 วันก่อนหมด)
   - Transfer ไปยังโรงพยาบาลที่ต้องการ
   - Discard หากหมดอายุ

5. **FIFO Management / จัดการแบบเข้าก่อนออกก่อน**
   - จ่ายเลือดที่เก่ากว่าก่อน
   - ยกเว้น Special Requirements (เช่น CMV-negative, Irradiated)

6. **Generate Stock Report / สร้างรายงานคลัง**
   - รายงานยอดคงเหลือตาม Blood Group
   - รายงาน Wastage Rate
   - รายงาน Utilization Rate

---

### 7. Cross-matching Flow / Flow การทดสอบความเข้ากันของเลือด

```
┌─────────────────┐
│  Blood Request  │
│  from Hospital  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Receive        │
│  Patient Sample │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Patient        │
│  Blood Grouping │
│  (ABO & Rh)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Patient        │
│  Antibody       │
│  Screen         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select         │
│  Compatible     │
│  Units          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Perform        │
│  Crossmatch     │
│  (Major)        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Compatible│ │Incomp.│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Select New Unit
   │
   ▼
┌─────────────────┐
│  Label &        │
│  Issue Units    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Blood Request from Hospital / รับคำขอเลือดจากโรงพยาบาล**
   - รับ Blood Request Form
   - ตรวจสอบข้อมูลผู้ป่วย
   - ตรวจสอบ Clinical Indication
   - ตรวจสอบ Urgency (Emergency/Routine)

2. **Receive Patient Sample / รับตัวอย่างเลือดผู้ป่วย**
   - ตรวจสอบ Label (ชื่อ, HN, วันที่เก็บ)
   - ตรวจสอบ Sample Integrity
   - Sample ต้องเก็บภายใน 72 ชม.

3. **Patient Blood Grouping / ตรวจกรุ๊ปเลือดผู้ป่วย**
   - Forward & Reverse Typing
   - เทียบกับผล Historical
   - แก้ไข Discrepancy (ถ้ามี)

4. **Patient Antibody Screen / ตรวจ Antibody ผู้ป่วย**
   - Indirect Antiglobulin Test
   - ถ้า Positive → Antibody Identification
   - เลือกเลือดที่ Antigen-negative

5. **Select Compatible Units / เลือกถุงเลือดที่เข้ากัน**
   - เลือกตาม ABO/Rh Compatible
   - พิจารณา Special Requirements
   - ตรวจสอบ Availability

6. **Perform Crossmatch / ทดสอบ Crossmatch**
   - Major Crossmatch: Donor RBC + Patient Serum
   - Immediate Spin / Full Crossmatch
   - Electronic Crossmatch (ถ้ามีระบบ)

7. **Label & Issue Units / ติดฉลากและจ่ายเลือด**
   - ติด Compatibility Label
   - ระบุ Patient Information
   - บันทึก Issue Time
   - ส่งมอบพร้อม Transfusion Tag

---

### 8. Issue & Transfusion Flow / Flow การจ่ายเลือดและการให้เลือด

```
┌─────────────────┐
│  Units Ready    │
│  for Issue      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Final          │
│  Verification   │
│  (2-person)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Transport      │
│  to Ward        │
│  (Cold Chain)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Bedside        │
│  Check          │
│  (2-nurse)      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Match │  │Mismatch│
└──┬───┘  └──┬───┘
   │         │
   │         └──► STOP - Do NOT Transfuse
   │
   ▼
┌─────────────────┐
│  Start          │
│  Transfusion    │
│  (Slow Start)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Monitor        │
│  Patient        │
│  (15min/30min/  │
│   hourly)       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Normal│  │Reaction│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Stop Transfusion
   │              └──► Treat Patient
   │              └──► Report Reaction
   │
   ▼
┌─────────────────┐
│  Transfusion    │
│  Complete       │
│  Record         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Final Verification / ตรวจสอบขั้นสุดท้าย**
   - 2 คนตรวจสอบ Patient Name, HN
   - ตรวจสอบ Blood Group ตรงกัน
   - ตรวจสอบ Expiration Date
   - ตรวจสอบ Visual Appearance

2. **Transport to Ward / ขนส่งไปหอผู้ป่วย**
   - ใช้ Transport Box ที่ควบคุมอุณหภูมิ
   - ต้องให้เลือดภายใน 30 นาทีหลังออกจากตู้เย็น
   - บันทึกเวลาออกจาก Blood Bank

3. **Bedside Check / ตรวจสอบข้างเตียง**
   - 2 พยาบาลตรวจสอบร่วมกัน
   - เทียบกับ Patient Wristband
   - เทียบกับ Blood Compatibility Tag

4. **Start Transfusion / เริ่มให้เลือด**
   - เริ่มช้าๆ (2 ml/min ใน 15 นาทีแรก)
   - บันทึก Vital Signs ก่อนเริ่ม
   - วัด Vital Signs ที่ 15 นาที

5. **Monitor Patient / เฝ้าระวังผู้ป่วย**
   - ตรวจสอบ Vital Signs เป็นระยะ
   - สังเกตอาการ Transfusion Reaction
   - บันทึกปริมาณที่ให้

6. **Transfusion Complete Record / บันทึกเมื่อให้เลือดเสร็จ**
   - บันทึกเวลาสิ้นสุด
   - บันทึก Volume Given
   - บันทึก Vital Signs หลังให้เลือด
   - คืน Blood Bag Tag ให้ Blood Bank

---

## 📝 Notes / หมายเหตุ

### Compliance & Standards / มาตรฐานที่เกี่ยวข้อง

- **AABB Standards**: มาตรฐานธนาคารเลือดสากล
- **WHO Guidelines**: แนวทาง WHO สำหรับ Blood Safety
- **FDA 21 CFR 606**: กฎหมาย FDA สำหรับ Blood Establishments
- **ISBT 128**: มาตรฐาน Labeling สากล
- **GMP**: Good Manufacturing Practice สำหรับ Blood Components

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- ใช้ Barcode/RFID สำหรับ Tracking ทุกขั้นตอน
- ใช้ Automated Blood Grouping Analyzers
- ใช้ Electronic Crossmatch เพื่อลดเวลา
- ใช้ Platelet Bacterial Testing สำหรับ Extended Storage

### Security & Safety / ข้อควรพิจารณาด้านความปลอดภัย

- บันทึก Audit Trail ทุก Transaction
- ใช้ 2-person Verification สำหรับ Critical Steps
- Temperature Monitoring 24/7 ด้วย Alarm System
- Hemovigilance Reporting สำหรับ Transfusion Reactions
- ป้องกัน ABO Mismatch (สาเหตุหลักของ Fatal Reaction)

### Emergency Procedures / ขั้นตอนฉุกเฉิน

- Emergency Release: O-negative (Universal Donor)
- Massive Transfusion Protocol: MTP Activation
- ใช้ Electronic Issue สำหรับ Emergency
- Uncrossmatched Blood Policy

---

**Last Updated:** February 24, 2026
