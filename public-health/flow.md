# Public Health Surveillance System Flow / Flow ระบบเฝ้าระวังสาธารณสุข

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบเฝ้าระวังสาธารณสุข ครอบคลุมกระบวนการรายงานโรค การตรวจจับการระบาด การติดตามผู้สัมผัส การรณรงค์ฉีดวัคซีน ไปจนถึงระบบแจ้งเตือน

---

## 🔄 Core Flows / Flow หลัก

### 1. Disease Reporting Flow / Flow การรายงานโรค

```
┌─────────────────┐
│  Healthcare     │
│  Provider       │
│  Detects Case   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Determine      │
│  Reportable     │
│  Disease        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Report-│  │Not   │
│able   │  │Report-│
│       │  │able  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Standard Treatment
   │
   ▼
┌─────────────────┐
│  Submit Case    │
│  Report         │
│  (eCR / R506)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Report Data    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Classify Case  │
│  (Confirmed/    │
│  Probable/      │
│  Suspected)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Forward to     │
│  Public Health  │
│  Authority      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update         │
│  Surveillance   │
│  Dashboard      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Healthcare Provider Detects Case / สถานพยาบาลตรวจพบผู้ป่วย**
   - แพทย์ตรวจพบโรคที่ต้องรายงาน
   - ผล Lab ยืนยันเชื้อก่อโรค
   - ผู้ป่วยมีอาการตรง Case Definition

2. **Determine Reportable Disease / ตรวจสอบว่าเป็นโรคที่ต้องรายงาน**
   - ตรวจสอบบัญชีโรคที่ต้องรายงาน (506 โรค)
   - Immediately Notifiable: ภายใน 24 ชม. (เช่น อหิวาตกโรค, ไข้หวัดนก)
   - Routinely Notifiable: ภายใน 7 วัน
   - ตรวจสอบ ICD-10 Code

3. **Submit Case Report / ส่งรายงานผู้ป่วย**
   - กรอก Electronic Case Report (eCR)
   - บันทึกข้อมูลผู้ป่วย (Demographic, Clinical, Lab)
   - แนบผล Lab
   - ส่งผ่านระบบ R506 / DHDC

4. **Validate Report Data / ตรวจสอบข้อมูลรายงาน**
   - ตรวจสอบความครบถ้วน
   - ตรวจสอบ Duplicate
   - ตรวจสอบ Data Quality

5. **Classify Case / จำแนกประเภทผู้ป่วย**
   - Confirmed: ยืนยันจาก Lab
   - Probable: อาการตรงแต่ยังไม่มีผล Lab
   - Suspected: สงสัย รอตรวจ

6. **Forward to Public Health Authority / ส่งต่อหน่วยงานสาธารณสุข**
   - ส่งไป สสจ. (สำนักงานสาธารณสุขจังหวัด)
   - ส่งไป กรมควบคุมโรค
   - ส่งไป WHO (ตาม IHR ถ้าจำเป็น)

7. **Update Surveillance Dashboard / อัปเดตแดชบอร์ดเฝ้าระวัง**
   - อัปเดตจำนวนผู้ป่วยรายวัน/สัปดาห์
   - อัปเดต Epi Curve
   - อัปเดต Geographic Map

---

### 2. Outbreak Detection Flow / Flow การตรวจจับการระบาด

```
┌─────────────────┐
│  Surveillance   │
│  Data           │
│  Aggregation    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply          │
│  Detection      │
│  Algorithms     │
│  - Threshold    │
│  - CUSUM        │
│  - Aberration   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Alert │  │Normal│
│Signal│  │      │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Continue Monitoring
   │
   ▼
┌─────────────────┐
│  Epidemiologist │
│  Reviews Alert  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│True  │  │False │
│Outbreak│ │Alarm │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Dismiss & Document
   │
   ▼
┌─────────────────┐
│  Declare        │
│  Outbreak       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Activate       │
│  Response Team  │
│  (EOC)          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Field          │
│  Investigation  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Surveillance Data Aggregation / รวบรวมข้อมูลเฝ้าระวัง**
   - รวบรวมข้อมูลจากทุกสถานพยาบาล
   - รวบรวม Lab Results
   - รวบรวม Syndromic Surveillance Data

2. **Apply Detection Algorithms / ใช้ Algorithm ตรวจจับ**
   - Threshold Method: เปรียบเทียบกับค่าเฉลี่ย 5 ปี
   - CUSUM: Cumulative Sum สำหรับ Small Shifts
   - Aberration Detection: ค่าผิดปกติทางสถิติ
   - Cluster Detection (SaTScan)

3. **Epidemiologist Reviews Alert / นักระบาดวิทยาทบทวน**
   - ตรวจสอบ Signal
   - ประเมินความน่าเชื่อถือ
   - ตรวจสอบ Reporting Artifacts

4. **Declare Outbreak / ประกาศการระบาด**
   - กำหนด Outbreak Number
   - กำหนด Outbreak Definition
   - แจ้งหน่วยงานที่เกี่ยวข้อง

5. **Activate Response Team (EOC) / เปิดศูนย์ปฏิบัติการ**
   - เรียกทีม Rapid Response Team (RRT)
   - จัดตั้ง EOC (Emergency Operations Center)
   - กำหนด Incident Commander

6. **Field Investigation / สอบสวนภาคสนาม**
   - ยืนยัน Diagnosis
   - กำหนด Case Definition
   - ค้นหาผู้ป่วยเพิ่มเติม (Active Case Finding)
   - หา Source of Infection
   - ดำเนินมาตรการควบคุม

---

### 3. Contact Tracing Flow / Flow การติดตามผู้สัมผัส

```
┌─────────────────┐
│  Confirmed      │
│  Case           │
│  Identified     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Interview      │
│  Index Case     │
│  (Contact       │
│   History)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  List All       │
│  Contacts       │
│  - Close        │
│  - Casual       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Risk           │
│  Assessment     │
│  per Contact    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│High  │  │Low   │
│Risk  │  │Risk  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Self-monitor
   │
   ▼
┌─────────────────┐
│  Notify         │
│  Contacts       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Quarantine /   │
│  Testing        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Daily          │
│  Follow-up      │
│  (14 days)      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Symptom│ │No    │
│Develop│ │Symptom│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Release from Monitoring
   │
   ▼
┌─────────────────┐
│  Refer for      │
│  Testing &      │
│  Treatment      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Confirmed Case Identified / ระบุผู้ป่วยยืนยัน**
   - รับข้อมูลผู้ป่วยจากระบบรายงาน
   - กำหนด Infectious Period
   - ตรวจสอบสถานที่ที่ไปในช่วง Infectious Period

2. **Interview Index Case / สัมภาษณ์ผู้ป่วยต้นเหตุ**
   - สอบถามสถานที่ที่ไป (Timeline)
   - สอบถามผู้ที่พบปะ
   - สอบถาน Activity ต่างๆ

3. **List All Contacts / รายชื่อผู้สัมผัสทั้งหมด**
   - Close Contact: อยู่ใกล้ < 2 เมตร > 15 นาที
   - Casual Contact: สัมผัสระยะสั้น
   - Household Contact: อยู่บ้านเดียวกัน

4. **Risk Assessment / ประเมินความเสี่ยง**
   - ระยะเวลาสัมผัส
   - ลักษณะการสัมผัส
   - การใช้ PPE
   - สถานะวัคซีน

5. **Notify Contacts / แจ้งผู้สัมผัส**
   - โทรศัพท์แจ้ง
   - ส่ง SMS/App แจ้งเตือน
   - รักษาความลับของ Index Case

6. **Quarantine / Testing / กักกัน/ตรวจ**
   - High Risk: กักกัน 14 วัน
   - ตรวจ Lab ตาม Guidelines
   - ให้คำแนะนำการปฏิบัติตัว

7. **Daily Follow-up / ติดตามรายวัน**
   - โทรสอบถามอาการทุกวัน
   - ใช้ App รายงานอาการ
   - ติดตามจนครบ Incubation Period

---

### 4. Vaccination Campaign Flow / Flow การรณรงค์ฉีดวัคซีน

```
┌─────────────────┐
│  Plan           │
│  Vaccination    │
│  Campaign       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Determine      │
│  Target         │
│  Population     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Procure &      │
│  Distribute     │
│  Vaccines       │
│  (Cold Chain)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Setup          │
│  Vaccination    │
│  Sites          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Registration   │
│  & Screening    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Eligible│ │Contra-│
│        │ │indicated│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Defer & Reschedule
   │
   ▼
┌─────────────────┐
│  Administer     │
│  Vaccine        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Observation     │
│  Period          │
│  (15-30 min)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Record in      │
│  Immunization   │
│  Registry       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Issue          │
│  Vaccination    │
│  Certificate    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Plan Vaccination Campaign / วางแผนรณรงค์ฉีดวัคซีน**
   - กำหนดวัตถุประสงค์ (Coverage Target)
   - กำหนดระยะเวลา
   - กำหนดงบประมาณ
   - วางแผน Communication Strategy

2. **Determine Target Population / กำหนดกลุ่มเป้าหมาย**
   - กลุ่มอายุ
   - กลุ่มเสี่ยง
   - บุคลากรทางการแพทย์
   - ผู้สูงอายุ/ผู้มีโรคประจำตัว

3. **Procure & Distribute Vaccines / จัดซื้อและกระจายวัคซีน**
   - สั่งซื้อวัคซีนตามจำนวนเป้าหมาย
   - จัดส่งด้วย Cold Chain (2-8°C)
   - ตรวจสอบ VVM (Vaccine Vial Monitor)
   - บันทึก Lot Number, Expiry Date

4. **Setup Vaccination Sites / จัดตั้งจุดฉีดวัคซีน**
   - โรงพยาบาล, สถานีอนามัย
   - Mobile Vaccination Units
   - Drive-through Sites
   - เตรียม Emergency Kit (Epinephrine)

5. **Registration & Screening / ลงทะเบียนและคัดกรอง**
   - ลงทะเบียนผ่าน App/Walk-in
   - คัดกรอง Contraindication
   - ตรวจสอบประวัติวัคซีน
   - Informed Consent

6. **Administer Vaccine / ฉีดวัคซีน**
   - ตรวจสอบ 7 Rights (ถูกคน, ถูกวัคซีน, ถูกขนาด, ถูกเวลา, ถูกทาง, ถูก Lot, ถูก Site)
   - ฉีดตาม Standard Procedure
   - บันทึก Injection Site

7. **Observation Period / ช่วงสังเกตอาการ**
   - นั่งรอ 15-30 นาที
   - สังเกตอาการ AEFI (Adverse Events Following Immunization)
   - พร้อม Emergency Response

8. **Record in Immunization Registry / บันทึกในทะเบียนวัคซีน**
   - บันทึกใน National Immunization Registry
   - บันทึก Vaccine Type, Lot, Dose Number
   - กำหนดนัดฉีดเข็มถัดไป (ถ้ามี)

---

### 5. Data Analytics Flow / Flow การวิเคราะห์ข้อมูล

```
┌─────────────────┐
│  Collect Data   │
│  from Multiple  │
│  Sources        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  ETL Process    │
│  (Extract,      │
│  Transform,     │
│  Load)          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Data Quality   │
│  Assessment     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Descriptive    │
│  Analysis       │
│  - Time         │
│  - Place        │
│  - Person       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Advanced       │
│  Analytics      │
│  - Forecasting  │
│  - Risk Maps    │
│  - AI/ML Models │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Epi Reports    │
│  & Dashboards   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Disseminate    │
│  to             │
│  Stakeholders   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Collect Data from Multiple Sources / เก็บข้อมูลจากหลายแหล่ง**
   - Hospital Information Systems
   - Laboratory Information Systems
   - Death Registry
   - Pharmacy Data
   - Environmental Data (อากาศ, น้ำ)

2. **ETL Process / กระบวนการ ETL**
   - Extract: ดึงข้อมูลจากแหล่งต่างๆ
   - Transform: แปลงรูปแบบ, ทำความสะอาด
   - Load: โหลดเข้า Data Warehouse

3. **Data Quality Assessment / ประเมินคุณภาพข้อมูล**
   - Completeness: ความครบถ้วน
   - Timeliness: ความทันเวลา
   - Accuracy: ความถูกต้อง
   - Consistency: ความสอดคล้อง

4. **Descriptive Analysis / การวิเคราะห์เชิงพรรณนา**
   - Time: Epidemic Curve, Trend Analysis
   - Place: Spot Map, Choropleth Map
   - Person: Age/Sex Distribution, Attack Rate

5. **Advanced Analytics / การวิเคราะห์ขั้นสูง**
   - Forecasting: คาดการณ์แนวโน้ม
   - Risk Mapping: แผนที่ความเสี่ยง
   - AI/ML: Pattern Recognition, Anomaly Detection
   - Genomic Surveillance: ติดตามสายพันธุ์

6. **Generate Reports & Dashboards / สร้างรายงานและแดชบอร์ด**
   - Weekly Epi Report (รายงานสัปดาห์)
   - Situation Report (SITREP)
   - Interactive Dashboard
   - GIS Maps

7. **Disseminate to Stakeholders / เผยแพร่ต่อผู้เกี่ยวข้อง**
   - ผู้บริหารสาธารณสุข
   - สถานพยาบาล
   - ประชาชน (Public Communication)
   - องค์กรระหว่างประเทศ (WHO, CDC)

---

### 6. Alert System Flow / Flow ระบบแจ้งเตือน

```
┌─────────────────┐
│  Trigger Event  │
│  Detected       │
│  (Threshold/    │
│   Pattern)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Determine      │
│  Alert Level    │
│  - Advisory     │
│  - Watch        │
│  - Warning      │
│  - Emergency    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Compose        │
│  Alert          │
│  Message        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Determine      │
│  Recipients     │
│  (by Region/    │
│   Role)         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Multi-channel  │
│  Distribution   │
│  - SMS          │
│  - Email        │
│  - App Push     │
│  - Media        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Track          │
│  Acknowledgment │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update /       │
│  Escalate /     │
│  Cancel Alert   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Trigger Event Detected / ตรวจพบเหตุการณ์ที่ต้องแจ้งเตือน**
   - จำนวนผู้ป่วยเกิน Threshold
   - ตรวจพบโรคใหม่/หายาก
   - ข้อมูล Lab ผิดปกติ
   - รายงานจากชุมชน

2. **Determine Alert Level / กำหนดระดับแจ้งเตือน**
   - Advisory: ให้ข้อมูล, ยังไม่มีผลกระทบ
   - Watch: เฝ้าระวังใกล้ชิด
   - Warning: ต้องดำเนินการ
   - Emergency: สถานการณ์ฉุกเฉิน

3. **Compose Alert Message / เขียนข้อความแจ้งเตือน**
   - สรุปสถานการณ์
   - คำแนะนำการปฏิบัติ
   - ข้อมูลติดต่อ
   - ใช้ภาษาที่เข้าใจง่าย

4. **Determine Recipients / กำหนดผู้รับแจ้งเตือน**
   - ตามพื้นที่ (จังหวัด, อำเภอ)
   - ตาม Role (แพทย์, สสจ., ผู้บริหาร)
   - ประชาชนทั่วไป (ถ้าเป็น Public Alert)

5. **Multi-channel Distribution / กระจายหลายช่องทาง**
   - SMS Blast
   - Email ไปยัง Health Networks
   - Push Notification ผ่าน App
   - แถลงข่าว/Social Media

6. **Track Acknowledgment / ติดตามการรับทราบ**
   - ตรวจสอบ Read Receipt
   - ตรวจสอบ Response
   - ติดตามหน่วยงานที่ยังไม่ตอบรับ

7. **Update / Escalate / Cancel Alert / อัปเดต/ยกระดับ/ยกเลิก**
   - อัปเดตสถานการณ์ล่าสุด
   - ยกระดับถ้าสถานการณ์แย่ลง
   - ยกเลิกเมื่อสถานการณ์สงบ

---

## 📝 Notes / หมายเหตุ

### Compliance & Regulations / กฎระเบียบที่เกี่ยวข้อง

- **IHR (2005)**: International Health Regulations ของ WHO
- **พ.ร.บ. โรคติดต่อ พ.ศ. 2558**: กฎหมายไทยว่าด้วยโรคติดต่อ
- **PDPA**: การปกป้องข้อมูลส่วนบุคคลผู้ป่วย
- **HL7/FHIR**: มาตรฐานแลกเปลี่ยนข้อมูลสุขภาพ
- **HIPAA**: สำหรับข้อมูลสุขภาพ (กรณีทำงานร่วมกับ US)

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- ใช้ Real-time Data Pipeline สำหรับ Surveillance
- ใช้ GIS Engine สำหรับ Spatial Analysis
- ใช้ ML Models สำหรับ Early Warning
- ใช้ Message Queue สำหรับ Alert Distribution
- ใช้ Data Lake สำหรับ Multi-source Integration

### Security Considerations / ข้อควรพิจารณาด้านความปลอดภัย

- De-identify ข้อมูลสำหรับ Public Dashboard
- เข้ารหัสข้อมูลผู้ป่วย
- Role-based Access Control
- Audit Trail ทุกการเข้าถึง
- Secure API สำหรับ Data Exchange

### Interoperability / การเชื่อมต่อระบบ

- เชื่อมต่อกับ HIS ของโรงพยาบาล
- เชื่อมต่อกับ Lab Information System
- เชื่อมต่อกับ WHO IHR Reporting
- เชื่อมต่อกับ National Death Registry
- เชื่อมต่อกับ Immunization Registry

---

**Last Updated:** February 24, 2026
