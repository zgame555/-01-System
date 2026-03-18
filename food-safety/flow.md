# Food Safety / HACCP System Flow / Flow ระบบความปลอดภัยอาหาร / HACCP

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบจัดการความปลอดภัยอาหารตามหลัก HACCP ครอบคลุมกระบวนการวางแผน HACCP การตรวจติดตาม CCP การบันทึกอุณหภูมิ การแก้ไข ไปจนถึงการเรียกคืนสินค้า

---

## 🔄 Core Flows / Flow หลัก

### 1. HACCP Plan Flow / Flow การวางแผน HACCP

```
┌─────────────────┐
│  Assemble       │
│  HACCP Team     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Describe       │
│  Product &      │
│  Intended Use   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create         │
│  Flow Diagram   │
│  (Production)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify         │
│  Flow Diagram   │
│  On-site        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Conduct        │
│  Hazard         │
│  Analysis       │
│  (Biological,   │
│   Chemical,     │
│   Physical)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Identify       │
│  CCPs           │
│  (Decision Tree)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Critical   │
│  Limits         │
│  per CCP        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Establish      │
│  Monitoring     │
│  Procedures     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Assemble HACCP Team / จัดตั้งทีม HACCP**
   - ผู้จัดการฝ่ายผลิต
   - ผู้เชี่ยวชาญด้านคุณภาพ (QA)
   - วิศวกร, นักจุลชีววิทยา
   - ผู้จัดการฝ่ายจัดซื้อ

2. **Describe Product & Intended Use / อธิบายผลิตภัณฑ์**
   - ชื่อผลิตภัณฑ์, ส่วนประกอบ
   - กระบวนการผลิต
   - บรรจุภัณฑ์, อายุการเก็บรักษา
   - กลุ่มผู้บริโภคเป้าหมาย

3. **Create Flow Diagram / สร้าง Flow Diagram**
   - ขั้นตอนการผลิตทั้งหมด
   - การรับวัตถุดิบ → การผลิต → การบรรจุ → การจัดส่ง
   - จุดที่มีความเสี่ยง

4. **Verify Flow Diagram On-site / ยืนยัน Flow Diagram ที่หน้างาน**
   - เดินสำรวจสายการผลิตจริง
   - ตรวจสอบว่า Flow ตรงกับความเป็นจริง
   - ปรับแก้ถ้าจำเป็น

5. **Conduct Hazard Analysis / วิเคราะห์อันตราย**
   - Biological: เชื้อแบคทีเรีย, ไวรัส, ปรสิต
   - Chemical: สารเคมี, สารพิษ, Allergens
   - Physical: เศษแก้ว, โลหะ, หิน
   - ประเมิน Severity × Likelihood

6. **Identify CCPs / ระบุจุดวิกฤตที่ต้องควบคุม**
   - ใช้ Decision Tree (Codex)
   - CCP = จุดที่ต้องควบคุมเพื่อป้องกันอันตราย
   - ตัวอย่าง: การปรุงสุก (72°C), การทำเย็น (< 5°C)

7. **Set Critical Limits / กำหนด Critical Limits**
   - อุณหภูมิ, เวลา, pH, Aw
   - ขีดจำกัดที่ต้องไม่เกิน
   - อ้างอิงจากมาตรฐาน/กฎหมาย

8. **Establish Monitoring Procedures / กำหนดวิธีการตรวจติดตาม**
   - What: วัดอะไร
   - How: วัดอย่างไร
   - When: ความถี่
   - Who: ผู้รับผิดชอบ

---

### 2. CCP Monitoring Flow / Flow การตรวจติดตาม CCP

```
┌─────────────────┐
│  Scheduled      │
│  Monitoring     │
│  Time           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Operator       │
│  Takes          │
│  Measurement    │
│  (Temp/pH/Time) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Record         │
│  in System      │
│  (Digital/Paper)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Compare with   │
│  Critical       │
│  Limits         │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Within│  │Deviation│
│Limits│  │       │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Trigger Corrective
   │              Action
   │
   ▼
┌─────────────────┐
│  Supervisor     │
│  Verification   │
│  (Daily)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Records        │
│  Archived       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Scheduled Monitoring Time / ถึงเวลาตรวจ**
   - แจ้งเตือนผู้ปฏิบัติงาน
   - ตามตาราง Monitoring (ทุก 30 นาที, ทุกชั่วโมง)

2. **Operator Takes Measurement / ผู้ปฏิบัติงานวัดค่า**
   - ใช้ Thermometer ที่ Calibrate แล้ว
   - ใช้ pH Meter
   - จับเวลา (Timer)
   - ตรวจสอบด้วยตา (Visual)

3. **Record in System / บันทึกในระบบ**
   - กรอกค่าในระบบดิจิทัล/แบบฟอร์ม
   - บันทึก Timestamp อัตโนมัติ
   - บันทึก Operator Name
   - แนบรูปถ่าย (ถ้าจำเป็น)

4. **Compare with Critical Limits / เปรียบเทียบกับ Critical Limits**
   - ระบบตรวจสอบอัตโนมัติ
   - แจ้งเตือนถ้าเกินขีดจำกัด
   - Color-coded (Green/Yellow/Red)

5. **Supervisor Verification / หัวหน้าตรวจสอบ**
   - ทบทวนบันทึกประจำวัน
   - ลงนามยืนยัน
   - ตรวจสอบ Completeness

6. **Records Archived / จัดเก็บบันทึก**
   - เก็บอย่างน้อย 2 ปี (หรือตามกฎหมาย)
   - เข้าถึงได้สำหรับ Audit
   - Tamper-proof Digital Records

---

### 3. Temperature Log Flow / Flow การบันทึกอุณหภูมิ

```
┌─────────────────┐
│  IoT Temp       │
│  Sensors        │
│  (Continuous)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Transmit       │
│  Data to        │
│  Cloud/Server   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Log            │
│  Temperature    │
│  - Fridge       │
│  - Freezer      │
│  - Cooking      │
│  - Holding      │
│  - Transport    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Normal│  │Alert │
│Range │  │      │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Immediate Alert
   │              (SMS/App)
   │
   ▼
┌─────────────────┐
│  Generate       │
│  Temperature    │
│  Report         │
│  (Daily/Weekly) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Equipment      │
│  Calibration    │
│  Schedule       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **IoT Temp Sensors / เซ็นเซอร์อุณหภูมิ IoT**
   - วัดอุณหภูมิต่อเนื่อง (ทุก 5 นาที)
   - ติดตั้งใน Fridge, Freezer, Cook Area
   - Wireless (WiFi/Bluetooth/LoRa)

2. **Transmit Data / ส่งข้อมูล**
   - ส่งไป Cloud/Local Server
   - Buffer เมื่อขาดการเชื่อมต่อ
   - Data Encryption

3. **Log Temperature / บันทึกอุณหภูมิ**
   - Fridge: 0-5°C
   - Freezer: ≤ -18°C
   - Cooking: ≥ 75°C (Core Temp)
   - Hot Holding: ≥ 60°C
   - Cold Holding: ≤ 5°C
   - Transport: ตามประเภทอาหาร

4. **Alert Management / จัดการแจ้งเตือน**
   - Yellow Alert: ใกล้ขีดจำกัด (±2°C)
   - Red Alert: เกินขีดจำกัด
   - แจ้งผ่าน SMS, App Push, Email
   - Escalation ถ้าไม่ตอบรับใน 15 นาที

5. **Generate Temperature Report / สร้างรายงานอุณหภูมิ**
   - กราฟอุณหภูมิรายวัน
   - สรุป Excursions (ครั้งที่เกินขีดจำกัด)
   - เปรียบเทียบกับ Standard

6. **Equipment Calibration Schedule / ตาราง Calibrate เครื่องมือ**
   - Calibrate Thermometer ทุก 3-6 เดือน
   - บันทึก Calibration Certificate
   - แจ้งเตือนก่อน Due Date

---

### 4. Corrective Action Flow / Flow การดำเนินการแก้ไข

```
┌─────────────────┐
│  Deviation      │
│  Detected       │
│  (CCP Out of    │
│   Limit)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Isolate /      │
│  Hold           │
│  Affected       │
│  Product        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Investigate    │
│  Root Cause     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Implement      │
│  Corrective     │
│  Action         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Evaluate       │
│  Product        │
│  Safety         │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Safe  │  │Unsafe│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Discard / Recall
   │
   ▼
┌─────────────────┐
│  Release        │
│  Product        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Document &     │
│  Prevent        │
│  Recurrence     │
│  (CAPA)         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Deviation Detected / ตรวจพบค่าเบี่ยงเบน**
   - CCP เกิน Critical Limit
   - บันทึก Deviation ทันที
   - แจ้ง QA Manager

2. **Isolate/Hold Affected Product / แยก/กักผลิตภัณฑ์**
   - ติด Hold Tag
   - แยกไปบริเวณ Hold Zone
   - ห้ามจำหน่ายจนกว่าจะประเมินเสร็จ

3. **Investigate Root Cause / สอบสวนสาเหตุ**
   - 5 Whys Analysis
   - Fishbone Diagram
   - ตรวจสอบ Equipment Malfunction
   - ตรวจสอบ Human Error

4. **Implement Corrective Action / ดำเนินการแก้ไข**
   - ซ่อมแซม/เปลี่ยน Equipment
   - อบรมพนักงาน
   - ปรับกระบวนการ

5. **Evaluate Product Safety / ประเมินความปลอดภัยสินค้า**
   - ตรวจ Lab (จุลชีววิทยา, เคมี)
   - ประเมิน Risk
   - QA ตัดสินใจ Release/Discard

6. **Release Product / ปล่อยสินค้า** (ถ้าปลอดภัย)
   - ลง Sign-off
   - บันทึก Release Decision

7. **Document & Prevent Recurrence / บันทึกและป้องกัน**
   - สร้าง CAPA Report
   - Preventive Action Plan
   - ปรับ HACCP Plan (ถ้าจำเป็น)
   - Review ใน Management Meeting

---

### 5. Supplier Audit Flow / Flow การตรวจประเมิน Supplier

```
┌─────────────────┐
│  Annual         │
│  Supplier       │
│  Audit Plan     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Schedule       │
│  Audit          │
│  (Announced/    │
│   Unannounced)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Conduct        │
│  On-site        │
│  Audit          │
│  - Facility     │
│  - Process      │
│  - Records      │
│  - GMP          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Score &        │
│  Rate           │
│  Supplier       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
│(≥70%)│  │(<70%)│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Corrective Action
   │              Required
   │
   ▼
┌─────────────────┐
│  Issue          │
│  Audit Report   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update         │
│  Approved       │
│  Supplier List  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Annual Supplier Audit Plan / แผนตรวจประเมินประจำปี**
   - จัดอันดับ Supplier ตาม Risk
   - High Risk: ตรวจทุก 6 เดือน
   - Medium Risk: ตรวจทุก 1 ปี
   - Low Risk: ตรวจทุก 2 ปี

2. **Schedule Audit / กำหนดการตรวจ**
   - Announced: แจ้งล่วงหน้า
   - Unannounced: ไม่แจ้งล่วงหน้า (สำหรับ High Risk)
   - เตรียม Checklist

3. **Conduct On-site Audit / ตรวจประเมินที่โรงงาน**
   - Facility Inspection: สภาพอาคาร, สุขอนามัย
   - Process Review: กระบวนการผลิต
   - Record Review: เอกสาร HACCP, Training Records
   - GMP Compliance: การปฏิบัติตาม GMP

4. **Score & Rate Supplier / ให้คะแนน Supplier**
   - ใช้ Scoring Matrix (0-100)
   - Critical: ความปลอดภัยอาหาร
   - Major: GMP, HACCP
   - Minor: เอกสาร, การบำรุงรักษา

5. **Issue Audit Report / ออกรายงาน Audit**
   - สรุปผลการตรวจ
   - Non-conformances
   - Corrective Actions Required
   - Timeline สำหรับ Follow-up

6. **Update Approved Supplier List / อัปเดตรายชื่อ Supplier**
   - Approved: ≥ 70%
   - Conditional: 50-69% (ต้องแก้ไข)
   - Rejected: < 50% (ยกเลิกสัญญา)

---

### 6. Training Flow / Flow การอบรมพนักงาน

```
┌─────────────────┐
│  Identify       │
│  Training       │
│  Needs          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create         │
│  Training       │
│  Plan           │
│  (Annual)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Conduct        │
│  Training       │
│  - GMP          │
│  - HACCP        │
│  - Hygiene      │
│  - Allergen     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assessment     │
│  Test           │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
│(≥80%)│  │      │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Re-training
   │
   ▼
┌─────────────────┐
│  Issue          │
│  Certificate    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Record in      │
│  Training       │
│  Matrix         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Identify Training Needs / ระบุความต้องการอบรม**
   - พนักงานใหม่: Induction Training
   - ผลจาก Audit/Deviation
   - การเปลี่ยนแปลง Process/Product
   - Annual Refresher

2. **Create Training Plan / สร้างแผนอบรม**
   - หัวข้ออบรม
   - กลุ่มเป้าหมาย
   - ตารางเวลา
   - ผู้อบรม/วิทยากร

3. **Conduct Training / ดำเนินการอบรม**
   - GMP (Good Manufacturing Practice)
   - HACCP Awareness
   - Personal Hygiene & Handwashing
   - Allergen Management
   - Pest Control Awareness

4. **Assessment Test / สอบประเมิน**
   - ข้อสอบเขียน/ปรากฏิ
   - ผ่าน ≥ 80%
   - สอบใหม่ได้ 1 ครั้ง

5. **Issue Certificate / ออกใบรับรอง**
   - ใบรับรองการผ่านอบรม
   - มีอายุ 1 ปี
   - เก็บสำเนาใน File

6. **Record in Training Matrix / บันทึกใน Training Matrix**
   - อัปเดต Training Matrix
   - แจ้งเตือน Expiry
   - รายงานสถานะอบรมทั้งองค์กร

---

### 7. Compliance Audit Flow / Flow การตรวจสอบการปฏิบัติตามมาตรฐาน

```
┌─────────────────┐
│  Schedule       │
│  Internal /     │
│  External       │
│  Audit          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Prepare        │
│  Audit          │
│  Checklist      │
│  (HACCP/GMP/    │
│   BRC/ISO22000) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Conduct        │
│  Audit          │
│  - Document     │
│  - Process      │
│  - Facility     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Record         │
│  Findings       │
│  (NC/OBS/OFI)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Issue          │
│  Audit Report   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  CAPA           │
│  Follow-up      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify         │
│  Effectiveness  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Schedule Audit / กำหนดการ Audit**
   - Internal Audit: อย่างน้อยปีละ 1 ครั้ง
   - Certification Audit: ตามรอบการรับรอง
   - Customer Audit: ตามที่ลูกค้าร้องขอ

2. **Prepare Audit Checklist / เตรียม Checklist**
   - ตาม HACCP Codex
   - ตาม GMP
   - ตาม BRC/IFS/FSSC 22000
   - ตาม ISO 22000

3. **Conduct Audit / ดำเนินการ Audit**
   - Document Review: เอกสาร HACCP Plan, SOPs
   - Process Observation: สังเกตการทำงานจริง
   - Facility Inspection: สภาพอาคาร, อุปกรณ์
   - Interview: สัมภาษณ์พนักงาน

4. **Record Findings / บันทึกผลการตรวจ**
   - NC (Non-conformance): ไม่สอดคล้อง
   - OBS (Observation): ข้อสังเกต
   - OFI (Opportunity for Improvement): โอกาสปรับปรุง

5. **Issue Audit Report / ออกรายงาน Audit**
   - สรุปผลการตรวจ
   - จัดอันดับ Severity (Critical/Major/Minor)
   - กำหนด Due Date สำหรับ Corrective Action

6. **CAPA Follow-up / ติดตาม CAPA**
   - ตรวจสอบ Corrective Action ตาม Due Date
   - Verify Evidence ของการแก้ไข
   - ปิด NC เมื่อแก้ไขเรียบร้อย

7. **Verify Effectiveness / ตรวจสอบประสิทธิผล**
   - ตรวจสอบว่าปัญหาไม่เกิดซ้ำ
   - ปรับ HACCP Plan ถ้าจำเป็น
   - รายงานใน Management Review

---

### 8. Product Recall Flow / Flow การเรียกคืนสินค้า

```
┌─────────────────┐
│  Safety Issue   │
│  Identified     │
│  (Internal/     │
│   Customer/     │
│   Authority)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assemble       │
│  Recall Team    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Risk           │
│  Assessment     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Class I│ │Class II│
│(Severe)│ │(Moderate)│
└──┬───┘  └──┬───┘
   │         │
   ▼         ▼
┌─────────────────┐
│  Identify       │
│  Affected       │
│  Products       │
│  (Lot/Batch)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify         │
│  - Authority    │
│  - Distributors │
│  - Retailers    │
│  - Consumers    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Execute        │
│  Recall         │
│  (Retrieve      │
│   Products)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify         │
│  Recall         │
│  Effectiveness  │
│  (% Retrieved)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Root Cause     │
│  Investigation  │
│  & Report       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Safety Issue Identified / พบปัญหาความปลอดภัย**
   - ตรวจพบจาก QC/Lab
   - ร้องเรียนจากผู้บริโภค
   - แจ้งจากหน่วยงาน (อย., FDA)

2. **Assemble Recall Team / จัดตั้งทีม Recall**
   - QA Manager (หัวหน้าทีม)
   - Production, Logistics, Legal, PR
   - กำหนด Communication Protocols

3. **Risk Assessment / ประเมินความเสี่ยง**
   - Class I: อันตรายร้ายแรง/ถึงชีวิต
   - Class II: อันตรายปานกลาง
   - Class III: ไม่เป็นอันตรายต่อสุขภาพ

4. **Identify Affected Products / ระบุสินค้าที่ได้รับผลกระทบ**
   - Trace ด้วย Lot/Batch Number
   - ตรวจสอบ Distribution Records
   - ระบุจำนวน/สถานที่

5. **Notify Stakeholders / แจ้งผู้เกี่ยวข้อง**
   - อย./หน่วยงานกำกับดูแล
   - ผู้จัดจำหน่าย/ค้าปลีก
   - ผู้บริโภค (Press Release, Social Media)
   - สายด่วน Recall Hotline

6. **Execute Recall / ดำเนินการเรียกคืน**
   - ดึงสินค้าออกจากชั้นวาง
   - รวบรวมสินค้าที่คืน
   - ทำลายสินค้าอย่างปลอดภัย

7. **Verify Recall Effectiveness / ตรวจสอบประสิทธิภาพ**
   - % สินค้าที่เรียกคืนได้
   - ตรวจสอบว่าไม่มีสินค้าหลุดในตลาด
   - Mock Recall: ทดสอบทุก 6 เดือน

8. **Root Cause Investigation & Report / สอบสวนสาเหตุ**
   - สอบสวน Root Cause
   - เขียน Recall Report
   - ส่งรายงานให้หน่วยงาน
   - ปรับปรุง HACCP Plan

---

## 📝 Notes / หมายเหตุ

### Standards & Certification / มาตรฐานและการรับรอง

- **Codex HACCP**: หลักการ HACCP 7 ข้อ
- **ISO 22000**: ระบบจัดการความปลอดภัยอาหาร
- **BRC Global Standard**: มาตรฐาน BRC
- **FSSC 22000**: Foundation FSSC
- **GMP**: หลักเกณฑ์วิธีการที่ดีในการผลิต
- **อย. (Thai FDA)**: กฎหมายอาหารของไทย

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- ใช้ IoT Sensors สำหรับ Real-time Temperature Monitoring
- ใช้ Mobile App สำหรับ CCP Recording (ลดกระดาษ)
- ใช้ Automated Alert System สำหรับ Deviations
- ใช้ Blockchain สำหรับ Traceability (ถ้าต้องการ)

### Traceability / การตรวจสอบย้อนกลับ

- Trace Forward: วัตถุดิบ → สินค้าสำเร็จรูป → ลูกค้า
- Trace Backward: ลูกค้า → สินค้า → วัตถุดิบ → Supplier
- ระบุได้ภายใน 4 ชั่วโมง (One-up, One-back)
- ทดสอบ Mock Recall ทุก 6 เดือน

---

**Last Updated:** February 24, 2026
