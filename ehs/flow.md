# EHS (Environment Health Safety) System Flow / Flow ระบบความปลอดภัยและสิ่งแวดล้อม

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ EHS ครอบคลุมกระบวนการตั้งแต่การรายงานเหตุการณ์ การสอบสวน การประเมินความเสี่ยง Permit to Work การฝึกอบรม การตรวจสอบ Compliance และการจัดการสารเคมี

---

## 🔄 Core Flows / Flow หลัก

### 1. Incident Report Flow / Flow การรายงานเหตุการณ์

```
┌─────────────────┐
│  Incident       │
│  Occurs         │
│  (Injury/Near   │
│   Miss/Spill)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Immediate      │
│  Response       │
│  (First Aid/    │
│   Containment)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Report         │
│  Submission     │
│  (Mobile/Web)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Classification │
│  (Severity/     │
│   Type/Area)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notification   │
│  to Stakeholders│
│  (EHS/Mgmt/     │
│   Regulatory)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Initial        │
│  Documentation  │
│  & Evidence     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign         │
│  Investigation  │
│  Team           │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Incident Occurs / เกิดเหตุการณ์**
   - การบาดเจ็บ (Injury), เกือบเกิดอุบัติเหตุ (Near Miss)
   - สารเคมีรั่วไหล (Spill), ไฟไหม้ (Fire)
   - ความเสียหายต่อทรัพย์สิน (Property Damage)

2. **Immediate Response / การตอบสนองเฉพาะหน้า**
   - ปฐมพยาบาล / เรียกรถพยาบาล
   - ควบคุมพื้นที่ (Containment)
   - อพยพคน (ถ้าจำเป็น)

3. **Report Submission / ส่งรายงาน**
   - กรอกแบบฟอร์มรายงานผ่าน Mobile App หรือ Web
   - แนบรูปภาพ/วิดีโอหลักฐาน
   - บันทึกตำแหน่ง GPS

4. **Classification / การจำแนก**
   - จำแนกความรุนแรง (Minor/Moderate/Major/Critical)
   - จำแนกประเภท (Injury, Environmental, Property)
   - ระบุพื้นที่และแผนก

5. **Notification / แจ้งเตือน**
   - แจ้ง EHS Manager ทันที
   - แจ้งผู้บริหาร (กรณีร้ายแรง)
   - แจ้งหน่วยงานกำกับดูแล (ตามกฎหมาย)

6. **Documentation / จัดทำเอกสาร**
   - บันทึกรายละเอียดเหตุการณ์
   - เก็บรักษาหลักฐาน
   - มอบหมายทีมสอบสวน

---

### 2. Investigation Flow / Flow การสอบสวน

```
┌─────────────────┐
│  Form           │
│  Investigation  │
│  Team           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Scene          │
│  Inspection     │
│  & Evidence     │
│  Collection     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Interview      │
│  Witnesses      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Root Cause     │
│  Analysis       │
│  (5-Why/        │
│   Fishbone)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Corrective     │
│  Actions        │
│  (CAPA)         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Report &       │
│  Recommendation │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Follow-up &    │
│  Verification   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Form Team / จัดตั้งทีม**
   - แต่งตั้งหัวหน้าทีมสอบสวน
   - รวมผู้เชี่ยวชาญที่เกี่ยวข้อง
   - กำหนด Timeline

2. **Scene Inspection / ตรวจสอบที่เกิดเหตุ**
   - ตรวจสอบสถานที่เกิดเหตุ
   - ถ่ายรูป/วิดีโอหลักฐาน
   - เก็บตัวอย่างทางกายภาพ

3. **Interview Witnesses / สัมภาษณ์พยาน**
   - สัมภาษณ์ผู้เห็นเหตุการณ์
   - บันทึกคำให้การ
   - ตรวจสอบกล้องวงจรปิด

4. **Root Cause Analysis / วิเคราะห์สาเหตุรากฐาน**
   - ใช้เทคนิค 5-Why Analysis
   - สร้าง Fishbone Diagram (Ishikawa)
   - ระบุ Contributing Factors

5. **CAPA / มาตรการแก้ไขและป้องกัน**
   - กำหนด Corrective Actions (แก้ไขทันที)
   - กำหนด Preventive Actions (ป้องกันไม่ให้เกิดซ้ำ)
   - กำหนดผู้รับผิดชอบและ Deadline

6. **Follow-up / ติดตาม**
   - ตรวจสอบว่า CAPA ดำเนินการครบ
   - ประเมินประสิทธิผล
   - ปิด Investigation

---

### 3. Risk Assessment Flow / Flow การประเมินความเสี่ยง

```
┌─────────────────┐
│  Identify       │
│  Hazards        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Determine      │
│  Who is at Risk │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assess         │
│  Likelihood &   │
│  Severity       │
│  (Risk Matrix)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Risk Score     │
│  (L × S)        │
└────────┬────────┘
         │
    ┌────┴────────┐
    │    │        │
    ▼    ▼        ▼
┌────┐┌────┐ ┌──────┐
│Low ││Med │ │High/ │
│    ││    │ │Crit. │
└─┬──┘└─┬──┘ └──┬───┘
  │     │       │
  │     │       └──► Immediate Action
  │     └──► Mitigation Plan
  └──► Monitor
         │
         ▼
┌─────────────────┐
│  Implement      │
│  Controls       │
│  (Hierarchy of  │
│   Controls)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review &       │
│  Update         │
│  (Periodic)     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Identify Hazards / ระบุอันตราย**
   - สำรวจสถานที่ทำงาน
   - ทบทวนข้อมูลอุบัติเหตุย้อนหลัง
   - ระบุอันตรายทางกายภาพ เคมี ชีวภาพ

2. **Determine Who is at Risk / ระบุผู้ที่เสี่ยง**
   - พนักงานในพื้นที่
   - ผู้รับเหมา, ผู้มาเยี่ยม
   - ชุมชนรอบข้าง

3. **Assess Likelihood & Severity / ประเมินโอกาสและความรุนแรง**
   - โอกาสเกิด (1-5: Rare → Almost Certain)
   - ความรุนแรง (1-5: Negligible → Catastrophic)
   - ใช้ Risk Matrix

4. **Calculate Risk Score / คำนวณคะแนนความเสี่ยง**
   - Risk Score = Likelihood × Severity
   - จำแนก: Low (1-4), Medium (5-12), High (15-25)
   - จัดลำดับความสำคัญ

5. **Implement Controls / ใช้มาตรการควบคุม**
   - Hierarchy of Controls: Eliminate → Substitute → Engineering → Admin → PPE
   - กำหนดผู้รับผิดชอบ
   - กำหนด Timeline

6. **Review & Update / ทบทวนและอัปเดต**
   - ทบทวนตามกำหนด (รายปี/รายไตรมาส)
   - อัปเดตเมื่อมีการเปลี่ยนแปลง
   - บันทึกประวัติการทบทวน

---

### 4. Permit to Work Flow / Flow ใบอนุญาตทำงาน

```
┌─────────────────┐
│  Work Request   │
│  Submission     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Hazard         │
│  Identification │
│  for the Work   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Safety         │
│  Precautions    │
│  Checklist      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Approval       │
│  Chain          │
│  (Supervisor/   │
│   EHS/Area Own.)│
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Appro-│  │Rejec-│
│ved   │  │ted   │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Revise & Resubmit
   ▼
┌─────────────────┐
│  Issue Permit   │
│  (Time-bound)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Execute Work   │
│  with Monitoring│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Close Permit   │
│  (Work Complete/│
│   Area Clear)   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Work Request / ขอใบอนุญาต**
   - ระบุประเภทงาน (Hot Work, Confined Space, Height Work, Electrical)
   - ระบุสถานที่, วันเวลา, ผู้ปฏิบัติงาน
   - ระบุอุปกรณ์ที่ใช้

2. **Hazard Identification / ระบุอันตราย**
   - ระบุอันตรายที่เกี่ยวข้องกับงาน
   - ระบุ Isolation Requirements
   - กำหนด Emergency Procedure

3. **Safety Checklist / รายการตรวจสอบความปลอดภัย**
   - ตรวจสอบ PPE ที่ต้องใช้
   - ตรวจสอบ Gas Testing (สำหรับ Confined Space)
   - ตรวจสอบ Fire Watch (สำหรับ Hot Work)

4. **Approval Chain / ลำดับการอนุมัติ**
   - Supervisor อนุมัติ
   - EHS Officer ตรวจสอบ
   - Area Owner อนุมัติ

5. **Issue Permit / ออกใบอนุญาต**
   - กำหนดระยะเวลา (เช่น 8 ชั่วโมง)
   - ใบอนุญาตต้องอยู่ ณ สถานที่ทำงาน
   - Cross-reference กับ Permit อื่น

6. **Execute & Close / ปฏิบัติงานและปิด**
   - ทำงานตาม Safety Precautions
   - Monitor ระหว่างทำงาน
   - ปิด Permit เมื่อเสร็จ (ตรวจสอบพื้นที่สะอาด)

---

### 5. Safety Training Flow / Flow การฝึกอบรมความปลอดภัย

```
┌─────────────────┐
│  Training Need  │
│  Analysis       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Training Plan  │
│  & Schedule     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Course         │
│  Content        │
│  Preparation    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Training       │
│  Delivery       │
│  (Classroom/    │
│   Online/OJT)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assessment     │
│  & Evaluation   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Retrain
   ▼
┌─────────────────┐
│  Certification  │
│  & Record       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Training Need Analysis / วิเคราะห์ความต้องการ**
   - ประเมินความต้องการฝึกอบรมตาม Job Role
   - ตรวจสอบ Regulatory Requirements
   - วิเคราะห์ Gap จากอุบัติเหตุที่เกิดขึ้น

2. **Training Plan / แผนฝึกอบรม**
   - กำหนดหลักสูตร (Fire Safety, First Aid, Chemical Handling)
   - กำหนดตารางเวลา
   - กำหนดผู้เข้าอบรม

3. **Content Preparation / เตรียมเนื้อหา**
   - สร้างเนื้อหาหลักสูตร
   - สร้าง Video, Presentation, Quiz
   - ทบทวนเนื้อหาให้ทันสมัย

4. **Training Delivery / จัดอบรม**
   - Classroom Training (สอนในห้อง)
   - Online/E-Learning
   - On-the-Job Training (OJT)

5. **Assessment / ประเมินผล**
   - ทำข้อสอบ/Quiz
   - Practical Assessment (ทดสอบภาคปฏิบัติ)
   - กำหนด Passing Score

6. **Certification / ใบรับรอง**
   - ออกใบรับรองเมื่อผ่าน
   - บันทึกในทะเบียนอบรม
   - กำหนดวันหมดอายุ (ต้อง Refresh)

---

### 6. Compliance Audit Flow / Flow การตรวจสอบ Compliance

```
┌─────────────────┐
│  Audit Plan     │
│  & Schedule     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Audit Team     │
│  Assignment     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Document       │
│  Review         │
│  (Policies/     │
│   Records)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Site           │
│  Inspection     │
│  & Interview    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Finding        │
│  Classification │
│  (Major/Minor/  │
│   Observation)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Audit Report   │
│  & CAPA         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Follow-up      │
│  & Close-out    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Audit Plan / แผนตรวจสอบ**
   - กำหนดขอบเขตและวัตถุประสงค์
   - กำหนดตารางตรวจสอบ (รายปี/รายไตรมาส)
   - กำหนด Regulatory Standards ที่ตรวจ

2. **Audit Team / ทีมตรวจสอบ**
   - แต่งตั้ง Lead Auditor
   - รวมผู้เชี่ยวชาญเฉพาะทาง
   - ตรวจสอบ Conflict of Interest

3. **Document Review / ตรวจสอบเอกสาร**
   - ตรวจสอบ Policies และ Procedures
   - ตรวจสอบ Training Records
   - ตรวจสอบ Incident Reports

4. **Site Inspection / ตรวจสถานที่**
   - ตรวจสอบสภาพทางกายภาพ
   - สัมภาษณ์พนักงาน
   - ตรวจสอบอุปกรณ์ Safety

5. **Finding Classification / จำแนก Finding**
   - Major Non-conformance: ไม่ปฏิบัติตามข้อกำหนดสำคัญ
   - Minor Non-conformance: ไม่ปฏิบัติตามข้อกำหนดรอง
   - Observation: ข้อสังเกตที่ควรปรับปรุง

6. **Report & Follow-up / รายงานและติดตาม**
   - สร้าง Audit Report
   - กำหนด CAPA สำหรับ Findings
   - ติดตามจนปิด Finding ทั้งหมด

---

### 7. Chemical Management Flow / Flow การจัดการสารเคมี

```
┌─────────────────┐
│  Chemical       │
│  Registration   │
│  (New Chemical) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  SDS (Safety    │
│  Data Sheet)    │
│  Review         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Risk           │
│  Assessment     │
│  (Health/Fire/  │
│   Environment)  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Appro-│  │Rejec-│
│ved   │  │ted   │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Find Alternative
   ▼
┌─────────────────┐
│  Storage &      │
│  Labeling       │
│  (GHS)          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Inventory      │
│  Tracking       │
│  (Receive/Use/  │
│   Dispose)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Disposal &     │
│  Waste          │
│  Management     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Chemical Registration / ลงทะเบียนสารเคมี**
   - ลงทะเบียนสารเคมีใหม่ในระบบ
   - ระบุชื่อ CAS Number, Supplier
   - ระบุปริมาณที่จะใช้

2. **SDS Review / ตรวจสอบ SDS**
   - ตรวจสอบ Safety Data Sheet
   - ระบุอันตรายและข้อควรระวัง
   - ระบุ First Aid Procedures

3. **Risk Assessment / ประเมินความเสี่ยง**
   - ประเมินอันตรายต่อสุขภาพ
   - ประเมินความเสี่ยงไฟไหม้/ระเบิด
   - ประเมินผลกระทบต่อสิ่งแวดล้อม

4. **Storage & Labeling / จัดเก็บและติดฉลาก**
   - จัดเก็บตาม Compatibility Matrix
   - ติดฉลากตามมาตรฐาน GHS
   - ควบคุมอุณหภูมิและสภาพแวดล้อม

5. **Inventory Tracking / ติดตาม Inventory**
   - บันทึกการรับ, การใช้, การโอนย้าย
   - ตรวจสอบ Stock Level
   - แจ้งเตือนเมื่อหมดอายุ

6. **Disposal / การกำจัด**
   - กำจัดตามข้อกำหนด Regulatory
   - จัดการ Hazardous Waste
   - บันทึก Waste Manifest

---

## 📝 Notes / หมายเหตุ

- **Regulatory Compliance:** ปฏิบัติตามกฎหมายท้องถิ่น (พ.ร.บ. ความปลอดภัย อาชีวอนามัย) และมาตรฐานสากล (ISO 45001, ISO 14001)
- **Culture of Safety:** สร้างวัฒนธรรมความปลอดภัยที่ทุกคนมีส่วนร่วม
- **Leading Indicators:** ติดตาม Leading Indicators (Near Miss, Training Hours) ไม่ใช่แค่ Lagging Indicators (Injury Rate)
- **Mobile First:** ใช้ Mobile App สำหรับการรายงานเหตุการณ์และ Inspections ที่หน้างาน
- **Data Analytics:** ใช้ Data Analytics วิเคราะห์แนวโน้มและทำนายความเสี่ยง
- **Contractor Management:** รวม Contractor เข้าในระบบ EHS ด้วย
- **Emergency Preparedness:** ซ้อมแผนฉุกเฉินเป็นประจำ
