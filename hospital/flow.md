# Hospital Management System (HMS) Flow / Flow ระบบบริหารจัดการโรงพยาบาล

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบบริหารจัดการโรงพยาบาล (HMS) ครอบคลุมกระบวนการสำคัญตั้งแต่การลงทะเบียนผู้ป่วย การรักษาผู้ป่วยนอก (OPD) และผู้ป่วยใน (IPD) ห้องฉุกเฉิน การสั่งยา ห้องปฏิบัติการ รังสีวิทยา ห้องผ่าตัด การเงินและประกัน เภสัชกรรม และการจำหน่ายผู้ป่วย

> **หมายเหตุ:** ระบบ HMS ต้องปฏิบัติตามมาตรฐาน HL7/FHIR สำหรับการแลกเปลี่ยนข้อมูลทางการแพทย์ และมาตรฐาน HIPAA/PDPA สำหรับการปกป้องข้อมูลส่วนบุคคลของผู้ป่วยอย่างเคร่งครัด

---

## 🔄 Core Flows / Flow หลัก

### 1. Patient Registration Flow / Flow การลงทะเบียนผู้ป่วย

```
┌─────────────────┐
│  Patient        │
│  Arrival        │
│  (Walk-in/      │
│   Referral/     │
│   Online)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Existing │
│  Record (HN)    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Found │  │ New  │
└──┬───┘  └──┬───┘
   │         │
   │         ▼
   │  ┌─────────────────┐
   │  │  Collect         │
   │  │  Demographics    │
   │  │  - Name (TH/EN) │
   │  │  - ID Card/      │
   │  │    Passport      │
   │  │  - Date of Birth │
   │  │  - Gender        │
   │  │  - Address       │
   │  │  - Phone/Email   │
   │  │  - Emergency     │
   │  │    Contact       │
   │  └────────┬────────┘
   │           │
   │           ▼
   │  ┌─────────────────┐
   │  │  Verify         │
   │  │  Identity       │
   │  │  (ID Card /     │
   │  │   Passport Scan)│
   │  └────────┬────────┘
   │           │
   │      ┌────┴────┐
   │      │         │
   │      ▼         ▼
   │  ┌──────┐  ┌──────┐
   │  │Valid │  │Invalid│
   │  └──┬───┘  └──┬───┘
   │     │         │
   │     │         └──► Request Correction
   │     │
   │     ▼
   │  ┌─────────────────┐
   │  │  Insurance /    │
   │  │  Coverage Info  │
   │  │  - Insurance ID │
   │  │  - Scheme Type  │
   │  │  - UCS/SSS/CSMBS│
   │  │  - Private Ins. │
   │  │  - Expiry Date  │
   │  └────────┬────────┘
   │           │
   │           ▼
   │  ┌─────────────────┐
   │  │  Verify         │
   │  │  Insurance      │
   │  │  Eligibility    │
   │  │  (Real-time API)│
   │  └────────┬────────┘
   │           │
   │           ▼
   │  ┌─────────────────┐
   │  │  Collect        │
   │  │  Medical History│
   │  │  - Allergies    │
   │  │  - Chronic Dx   │
   │  │  - Medications  │
   │  │  - Past Surgery │
   │  │  - Family Hx    │
   │  └────────┬────────┘
   │           │
   │           ▼
   │  ┌─────────────────┐
   │  │  Generate HN    │
   │  │  (Hospital No.) │
   │  │  Format:        │
   │  │  YYMM-XXXXXX   │
   │  └────────┬────────┘
   │           │
   ├───────────┘
   │
   ▼
┌─────────────────┐
│  Patient Record │
│  Ready          │
│  (EMR Created / │
│   Updated)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Issue Patient  │
│  Card / QR Code │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Patient Arrival / ผู้ป่วยมาถึง**
   - ผู้ป่วยมาถึงโรงพยาบาล (Walk-in / ส่งต่อจากสถานพยาบาลอื่น / นัดหมายออนไลน์)
   - ระบบตรวจสอบว่ามี HN (Hospital Number) อยู่แล้วหรือไม่
   - ค้นหาจากเลขบัตรประชาชน, Passport หรือชื่อ-สกุล

2. **Collect Demographics / รวบรวมข้อมูลประชากร**
   - บันทึกข้อมูลส่วนบุคคล: ชื่อ-นามสกุล (ไทย/อังกฤษ), วันเกิด, เพศ
   - บันทึกเลขบัตรประชาชน 13 หลัก หรือ Passport Number
   - ที่อยู่ปัจจุบัน, หมายเลขโทรศัพท์, Email
   - ข้อมูลผู้ติดต่อฉุกเฉิน (ชื่อ, ความสัมพันธ์, เบอร์โทร)

3. **Verify Identity / ตรวจสอบตัวตน**
   - สแกนบัตรประชาชนผ่านเครื่องอ่าน Smart Card
   - ตรวจสอบความถูกต้องของข้อมูลกับฐานข้อมูลทะเบียนราษฎร์
   - กรณีชาวต่างชาติใช้ Passport Scan + OCR

4. **Insurance / Coverage Info / ข้อมูลสิทธิการรักษา**
   - ตรวจสอบสิทธิ: บัตรทอง (UCS), ประกันสังคม (SSS), ข้าราชการ (CSMBS)
   - บันทึกข้อมูลประกันเอกชน (บริษัท, เลขกรมธรรม์, วงเงิน)
   - เรียก API ตรวจสอบสิทธิแบบ Real-time กับ สปสช. / สปส.

5. **Medical History / ประวัติทางการแพทย์**
   - บันทึกประวัติแพ้ยา/อาหาร/สารเคมี (Drug Allergy)
   - โรคประจำตัว (Chronic Diseases): เบาหวาน, ความดัน, หัวใจ
   - ยาที่ใช้ประจำ (Current Medications)
   - ประวัติการผ่าตัด (Past Surgical History)
   - ประวัติครอบครัว (Family History)

6. **Generate HN / สร้างเลข HN**
   - สร้าง Hospital Number (HN) อัตโนมัติตามรูปแบบ YYMM-XXXXXX
   - สร้างแฟ้มเวชระเบียนอิเล็กทรอนิกส์ (EMR) ในระบบ
   - ออกบัตรผู้ป่วย / QR Code สำหรับใช้ในการเข้ารับบริการ

---

### 2. OPD (Outpatient) Flow / Flow ผู้ป่วยนอก

```
┌─────────────────┐
│  Appointment    │
│  Booking        │
│  (Online/       │
│   Walk-in/      │
│   Phone)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check-in       │
│  - Scan HN Card │
│  - Self Check-in│
│    Kiosk        │
│  - Staff Counter│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Queue          │
│  Management     │
│  - Queue Number │
│  - Estimated    │
│    Wait Time    │
│  - SMS/App      │
│    Notification │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Triage /       │
│  Vital Signs    │
│  - Blood        │
│    Pressure     │
│  - Heart Rate   │
│  - Temperature  │
│  - SpO2         │
│  - Weight/Height│
│  - Pain Score   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Nurse          │
│  Assessment     │
│  - Chief        │
│    Complaint    │
│  - Preliminary  │
│    History      │
│  - Allergy      │
│    Verification │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Doctor         │
│  Consultation   │
│  - History      │
│    Taking       │
│  - Physical     │
│    Exam         │
│  - Assessment   │
│  - Diagnosis    │
│    (ICD-10)     │
│  - Treatment    │
│    Plan         │
└────────┬────────┘
         │
    ┌────┼────────────┐
    │    │            │
    ▼    ▼            ▼
┌──────┐┌──────┐ ┌──────────┐
│ Lab  ││Imaging│ │Prescription│
│Order ││Order │ │  / Drug   │
│      ││      │ │  Order    │
└──┬───┘└──┬───┘ └────┬─────┘
   │       │          │
   │       │          ▼
   │       │   ┌─────────────────┐
   │       │   │  Pharmacy       │
   │       │   │  Dispensing     │
   │       │   └────────┬────────┘
   │       │            │
   ├───────┤            │
   │       │            │
   ▼       ▼            │
┌─────────────────┐     │
│  Results Review │     │
│  by Doctor      │     │
└────────┬────────┘     │
         │              │
         ▼              │
┌─────────────────┐     │
│  Final          │     │
│  Diagnosis &    │     │
│  Treatment Plan │     │
└────────┬────────┘     │
         │              │
         ├──────────────┘
         │
         ▼
┌─────────────────┐
│  Billing &      │
│  Payment        │
│  - Service Fees │
│  - Drug Cost    │
│  - Insurance    │
│    Deduction    │
│  - Co-pay       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Discharge OPD  │
│  - Follow-up    │
│    Appointment  │
│  - Take-home    │
│    Medication   │
│  - Patient      │
│    Instructions │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Appointment Booking / การนัดหมาย**
   - ผู้ป่วยจองนัดหมายผ่านช่องทาง: เว็บไซต์, แอปพลิเคชัน, โทรศัพท์, Walk-in
   - ระบบตรวจสอบตารางแพทย์ (Doctor Schedule) และ Slot ว่าง
   - ส่งยืนยันนัดหมายทาง SMS / Email / Push Notification
   - รองรับการนัดหมายซ้ำ (Follow-up) จากการรักษาครั้งก่อน

2. **Check-in / การลงทะเบียนเข้ารับบริการ**
   - สแกนบัตร HN / QR Code ที่ตู้ Self Check-in Kiosk
   - หรือแจ้งเคาน์เตอร์พยาบาล
   - ระบบตรวจสอบนัดหมายและข้อมูลผู้ป่วย
   - อัปเดตข้อมูลประกันและที่อยู่ (ถ้ามีการเปลี่ยนแปลง)

3. **Queue Management / ระบบจัดการคิว**
   - สร้างหมายเลขคิวอัตโนมัติตามแผนก/คลินิก
   - คำนวณเวลารอโดยประมาณจาก Average Consultation Time
   - แจ้งเตือนผู้ป่วยเมื่อใกล้ถึงคิว (SMS / App Notification)
   - แสดงสถานะคิวบนจอมอนิเตอร์ในพื้นที่รอ
   - รองรับ Priority Queue สำหรับผู้ป่วยสูงอายุ, หญิงตั้งครรภ์, ผู้พิการ

4. **Triage / Vital Signs / คัดกรองและวัดสัญญาณชีพ**
   - วัด Blood Pressure (BP), Heart Rate (HR), Temperature (Temp)
   - วัด Oxygen Saturation (SpO2), Respiratory Rate (RR)
   - ชั่งน้ำหนัก, วัดส่วนสูง, คำนวณ BMI
   - ประเมิน Pain Score (0-10 Scale)
   - บันทึกผลลงระบบ EMR อัตโนมัติ (เชื่อมต่อ Medical Devices)

5. **Nurse Assessment / การประเมินโดยพยาบาล**
   - บันทึกอาการสำคัญ (Chief Complaint)
   - ซักประวัติเบื้องต้น (Preliminary History)
   - ทวนสอบข้อมูลแพ้ยา (Allergy Verification) ทุกครั้ง
   - ประเมินความเร่งด่วนเพื่อจัดลำดับความสำคัญ

6. **Doctor Consultation / การตรวจโดยแพทย์**
   - ซักประวัติโดยละเอียด (History Taking: HPI, PMH, ROS)
   - ตรวจร่างกาย (Physical Examination)
   - ประเมินอาการและวินิจฉัย (Assessment & Diagnosis) ใช้รหัส ICD-10
   - วางแผนการรักษา (Treatment Plan)
   - สั่งตรวจเพิ่มเติม: Lab, Imaging, Procedure
   - สั่งยา (Prescription) ผ่านระบบ CPOE

7. **Results Review / ทบทวนผลตรวจ**
   - แพทย์รอผลตรวจ Lab / Imaging ตามเวลาที่กำหนด
   - ระบบแจ้งเตือนเมื่อผลตรวจพร้อม (Auto-notification)
   - แพทย์ทบทวนผลและปรับแผนการรักษาตามผลตรวจ

8. **Billing & Payment / การเงินและชำระเงิน**
   - รวมค่าบริการทั้งหมด: ค่าตรวจ, ค่ายา, ค่า Lab, ค่า Imaging
   - หักส่วนที่ประกัน/สิทธิครอบคลุม
   - คำนวณส่วนที่ผู้ป่วยต้องจ่าย (Co-pay)
   - รับชำระเงิน: เงินสด, บัตรเครดิต/เดบิต, QR Payment, โอนเงิน

9. **Discharge OPD / จำหน่ายผู้ป่วยนอก**
   - นัดหมายครั้งถัดไป (Follow-up Appointment)
   - รับยากลับบ้าน (Take-home Medication) จากห้องยา
   - ให้คำแนะนำการดูแลตัวเอง (Patient Instructions)
   - ส่ง Visit Summary ไปยังแอปผู้ป่วย

---

### 3. IPD (Inpatient) Flow / Flow ผู้ป่วยใน

```
┌─────────────────┐
│  Admission      │
│  Request        │
│  (from OPD/ER/  │
│   Transfer/     │
│   Scheduled)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Bed      │
│  Availability   │
│  - Ward Type    │
│  - Room Class   │
│  - Isolation    │
│    Requirement  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Avail.│  │ Full │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Waitlist / Transfer
   │              to Other Facility
   ▼
┌─────────────────┐
│  Insurance      │
│  Pre-auth /     │
│  Approval       │
│  - Verify       │
│    Coverage     │
│  - Estimate     │
│    Cost         │
│  - Get Approval │
│    Number       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Admission      │
│  Processing     │
│  - Assign AN    │
│    (Admit No.)  │
│  - Consent Form │
│  - Advance      │
│    Directive    │
│  - Valuables    │
│    Inventory    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Bed Assignment │
│  - Ward / Floor │
│  - Room Number  │
│  - Bed Number   │
│  - Nurse Station│
│    Assignment   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Attending      │
│  Physician &    │
│  Care Team      │
│  Assignment     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Admission      │
│  Orders         │
│  - Diet Order   │
│  - Activity     │
│    Level        │
│  - Monitoring   │
│    Frequency    │
│  - IV Fluids    │
│  - Medications  │
│  - Lab Orders   │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────┐
│          Daily Care Loop            │
│  ┌─────────────────┐               │
│  │  Nursing        │               │
│  │  Assessment     │               │
│  │  - Vital Signs  │               │
│  │  - I/O Record   │               │
│  │  - Pain Score   │               │
│  │  - Fall Risk    │               │
│  └────────┬────────┘               │
│           │                         │
│           ▼                         │
│  ┌─────────────────┐               │
│  │  Doctor         │               │
│  │  Rounds         │               │
│  │  - Progress     │               │
│  │    Note (SOAP)  │               │
│  │  - Order Update │               │
│  │  - Consult      │               │
│  │    Request      │               │
│  └────────┬────────┘               │
│           │                         │
│           ▼                         │
│  ┌─────────────────┐               │
│  │  Treatment      │               │
│  │  Execution      │               │
│  │  - Medication   │               │
│  │    Admin (MAR)  │               │
│  │  - Procedures   │               │
│  │  - Therapy      │               │
│  └────────┬────────┘               │
│           │                         │
│      ┌────┴────┐                   │
│      │         │                   │
│      ▼         ▼                   │
│  ┌──────┐  ┌──────────┐           │
│  │ Ward │  │ Continue │──► Loop   │
│  │Trans.│  │ Care     │  Back     │
│  └──┬───┘  └──────────┘           │
│     │                              │
│     ▼                              │
│  ┌─────────────────┐              │
│  │  Ward Transfer  │              │
│  │  - New Bed      │              │
│  │  - Handover     │              │
│  │  - Update EMR   │              │
│  └─────────────────┘              │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────┐
│  Discharge      │
│  Planning       │
│  (See Flow #11) │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Admission Request / คำขอรับเข้าเป็นผู้ป่วยใน**
   - แพทย์สั่ง Admit ผู้ป่วยจาก OPD, ER หรือ Scheduled Admission
   - ระบุเหตุผลการ Admit, การวินิจฉัยเบื้องต้น (Admitting Diagnosis)
   - ระบุระดับความเร่งด่วน: Routine, Urgent, Emergency

2. **Check Bed Availability / ตรวจสอบเตียงว่าง**
   - ค้นหาเตียงว่างตามประเภทหอผู้ป่วย (Ward Type): อายุรกรรม, ศัลยกรรม, ICU, CCU
   - ตรวจสอบระดับห้อง (Room Class): สามัญ, พิเศษ, VIP, Suite
   - ตรวจสอบความต้องการพิเศษ: ห้องแยกโรค (Isolation), Telemetry
   - กรณีเตียงเต็ม: ขึ้น Waitlist หรือส่งต่อสถานพยาบาลอื่น

3. **Insurance Pre-authorization / ขออนุมัติสิทธิล่วงหน้า**
   - ยืนยันสิทธิการรักษาและวงเงินครอบคลุม
   - ประมาณการค่ารักษาเบื้องต้น (Cost Estimation)
   - ส่งขออนุมัติ (Pre-auth) จากบริษัทประกัน
   - รับเลข Approval Number / Authorization Code

4. **Admission Processing / กระบวนการรับเข้า**
   - สร้าง AN (Admission Number) อัตโนมัติ
   - ลงนามแบบฟอร์มยินยอม (Consent Form): การรักษา, ผ่าตัด, วิจัย
   - บันทึก Advance Directive (ถ้ามี): DNR, Living Will
   - บันทึกทรัพย์สินมีค่า (Valuables Inventory)

5. **Bed Assignment / จัดเตียง**
   - มอบหมายหอผู้ป่วย (Ward), ชั้น (Floor), ห้อง (Room), เตียง (Bed)
   - มอบหมาย Nurse Station ที่รับผิดชอบ
   - อัปเดตสถานะเตียงในระบบ Bed Management: Occupied

6. **Attending Physician & Care Team / ทีมดูแลรักษา**
   - มอบหมายแพทย์เจ้าของไข้ (Attending Physician)
   - มอบหมายพยาบาลประจำ (Primary Nurse)
   - มอบหมายทีมสหวิชาชีพ: เภสัชกร, นักกายภาพ, นักโภชนาการ

7. **Admission Orders / คำสั่งแรกรับ**
   - สั่งอาหาร (Diet Order): อาหารธรรมดา, อาหารอ่อน, NPO, เฉพาะโรค
   - ระดับกิจกรรม (Activity Level): Bed Rest, Ambulate, Restrict
   - ความถี่วัดสัญญาณชีพ (Monitoring): q4h, q6h, Continuous
   - สั่ง IV Fluids, Medications, Lab Orders

8. **Daily Care Loop / วงจรการดูแลประจำวัน**
   - **Nursing Assessment:** วัด Vital Signs, บันทึก I/O (Intake/Output), Pain Score, Fall Risk Assessment
   - **Doctor Rounds:** เขียน Progress Note (SOAP format), ปรับคำสั่งการรักษา, ขอ Consult แพทย์เฉพาะทาง
   - **Treatment Execution:** บริหารยาตาม MAR (Medication Administration Record), ทำหัตถการ, กายภาพบำบัด
   - **Ward Transfer:** ย้ายหอผู้ป่วย (เช่น ICU → Ward) พร้อม Nursing Handover

---

### 4. Emergency Department (ED) Flow / Flow ห้องฉุกเฉิน

```
┌─────────────────┐
│  Patient        │
│  Arrival (ER)   │
│  - Ambulance    │
│  - Walk-in      │
│  - Referral     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Registration   │
│  (Quick Reg /   │
│   Unidentified  │
│   Patient)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Triage         │
│  Assessment     │
│  (ESI / METTS)  │
│                 │
│  Level 1: ◉◉◉◉◉│
│  Resuscitation  │
│  (Immediate)    │
│                 │
│  Level 2: ◉◉◉◉ │
│  Emergent       │
│  (< 10 min)     │
│                 │
│  Level 3: ◉◉◉  │
│  Urgent         │
│  (< 30 min)     │
│                 │
│  Level 4: ◉◉   │
│  Less Urgent    │
│  (< 60 min)     │
│                 │
│  Level 5: ◉    │
│  Non-Urgent     │
│  (< 120 min)    │
└────────┬────────┘
         │
    ┌────┴────────────┐
    │                 │
    ▼                 ▼
┌──────────┐   ┌──────────┐
│Level 1-2 │   │Level 3-5 │
│Immediate │   │Wait Queue│
│Treatment │   └────┬─────┘
└────┬─────┘        │
     │              ▼
     │       ┌─────────────────┐
     │       │  Queue by       │
     │       │  Priority &     │
     │       │  Arrival Time   │
     │       └────────┬────────┘
     │                │
     ├────────────────┘
     │
     ▼
┌─────────────────┐
│  Immediate      │
│  Assessment     │
│  - ABCDE        │
│  - Vital Signs  │
│  - GCS Score    │
│  - Rapid History│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Emergency      │
│  Intervention   │
│  - IV Access    │
│  - Medications  │
│  - Intubation   │
│  - CPR (if      │
│    needed)      │
│  - Blood        │
│    Transfusion  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Diagnostic     │
│  Workup         │
│  - Stat Labs    │
│  - Imaging      │
│    (X-ray/CT/   │
│     Ultrasound) │
│  - ECG / Monitor│
│  - Point-of-Care│
│    Testing      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Stabilization  │
│  & Monitoring   │
│  - Continuous   │
│    Monitoring   │
│  - Re-assess    │
│    q15-30 min   │
│  - Adjust       │
│    Treatment    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Disposition    │
│  Decision       │
└────────┬────────┘
         │
    ┌────┼────────────┐
    │    │            │
    ▼    ▼            ▼
┌──────┐┌──────┐ ┌──────────┐
│Admit ││ Obs  │ │Discharge │
│(IPD) ││Unit  │ │  Home    │
│      ││(< 24h)│ │         │
└──────┘└──────┘ └──────────┘
```

**ขั้นตอนการทำงาน:**

1. **Patient Arrival / ผู้ป่วยมาถึงห้องฉุกเฉิน**
   - มาถึงโดยรถพยาบาล (EMS), เดินมาเอง (Walk-in), ส่งต่อจาก รพ. อื่น
   - กรณี EMS: รับข้อมูล Pre-hospital Report จากทีมฉุกเฉิน
   - กรณีผู้ป่วยไม่ทราบชื่อ (Unknown/John Doe) สร้าง Temporary ID

2. **Quick Registration / การลงทะเบียนเร็ว**
   - ลงทะเบียนข้อมูลเบื้องต้น (ชื่อ, อายุ, อาการหลัก) เท่าที่ทำได้
   - ไม่รอข้อมูลครบก่อนเข้ารับการรักษา (Registration follows patient)
   - สร้าง ER Visit Number อัตโนมัติ

3. **Triage Assessment / การคัดแยกผู้ป่วย**
   - ใช้ระบบ ESI (Emergency Severity Index) หรือ METTS 5 ระดับ
   - **Level 1 - Resuscitation:** ต้องช่วยชีวิตทันที (Cardiac Arrest, Severe Trauma)
   - **Level 2 - Emergent:** อาการรุนแรง ต้องได้รับการดูแลภายใน 10 นาที
   - **Level 3 - Urgent:** ต้องรักษาภายใน 30 นาที
   - **Level 4 - Less Urgent:** ภายใน 60 นาที
   - **Level 5 - Non-Urgent:** ภายใน 120 นาที (อาจส่งไป OPD Fast Track)
   - ติด Triage Tag สี: แดง, ส้ม, เหลือง, เขียว, ขาว

4. **Immediate Assessment / การประเมินเบื้องต้น**
   - ประเมิน ABCDE: Airway, Breathing, Circulation, Disability, Exposure
   - วัด Vital Signs ครบ + GCS (Glasgow Coma Scale)
   - ซักประวัติแบบรวดเร็ว (SAMPLE: Symptoms, Allergies, Medications, Past history, Last meal, Events)

5. **Emergency Intervention / การช่วยเหลือฉุกเฉิน**
   - เปิดเส้นเลือด (IV Access), ให้สารน้ำ/ยาฉุกเฉิน
   - ใส่ท่อช่วยหายใจ (Intubation) ถ้าจำเป็น
   - CPR กรณี Cardiac Arrest
   - ให้เลือด (Blood Transfusion) กรณีเสียเลือดมาก

6. **Diagnostic Workup / การตรวจวินิจฉัย**
   - สั่ง Stat Lab (ผลภายใน 30-60 นาที): CBC, BMP, Troponin, Lactate
   - Imaging: X-ray Portable, CT Scan, Ultrasound (FAST), ECG
   - Point-of-Care Testing (POCT): Blood Gas, Glucose, Urine Dip

7. **Stabilization / การรักษาให้คงที่**
   - เฝ้าระวังอย่างต่อเนื่อง (Continuous Monitoring)
   - ประเมินซ้ำทุก 15-30 นาที
   - ปรับการรักษาตามอาการและผลตรวจ

8. **Disposition Decision / การตัดสินใจจัดการ**
   - **Admit (IPD):** รับเข้าเป็นผู้ป่วยในหากต้องการดูแลต่อเนื่อง
   - **Observation Unit:** สังเกตอาการไม่เกิน 24 ชั่วโมง
   - **Discharge Home:** จำหน่ายกลับบ้านพร้อมคำแนะนำและนัดติดตาม

---

### 5. Doctor Order / Prescription Flow / Flow การสั่งยาและคำสั่งการรักษา

```
┌─────────────────┐
│  Doctor Creates │
│  Order (CPOE)   │
│  - Medication   │
│  - Lab          │
│  - Imaging      │
│  - Procedure    │
│  - Diet         │
│  - Activity     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Drug           │
│  Interaction    │
│  Check          │
│  - Drug-Drug    │
│  - Drug-Food    │
│  - Duplicate    │
│    Therapy      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│ Safe │  │Interaction│
│      │  │ Detected │
└──┬───┘  └────┬─────┘
   │           │
   │           ▼
   │    ┌─────────────────┐
   │    │  Alert Doctor   │
   │    │  - Severity     │
   │    │    Level        │
   │    │  - Alternative  │
   │    │    Suggestions  │
   │    │  - Override     │
   │    │    Option       │
   │    └────────┬────────┘
   │             │
   │        ┌────┴────┐
   │        │         │
   │        ▼         ▼
   │    ┌──────┐  ┌──────┐
   │    │Modify│  │Override│
   │    │Order │  │(+Reason)│
   │    └──┬───┘  └──┬───┘
   │       │         │
   │       ├─────────┘
   │       │
   ├───────┘
   │
   ▼
┌─────────────────┐
│  Allergy Check  │
│  - Patient      │
│    Allergy List │
│  - Cross-       │
│    Reactivity   │
│  - Food Allergy │
│    (for Diet)   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│ Safe │  │ Allergy  │
│      │  │ Alert!   │
└──┬───┘  └────┬─────┘
   │           │
   │           └──► Hard Stop
   │                (Must Change)
   ▼
┌─────────────────┐
│  Dosage         │
│  Validation     │
│  - Age-based    │
│  - Weight-based │
│  - Renal Adjust │
│  - Max Dose     │
│    Check        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Order          │
│  Confirmation   │
│  & Electronic   │
│  Signature      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Route to       │
│  Department     │
│  - Pharmacy     │
│    Queue        │
│  - Lab Queue    │
│  - Radiology    │
│    Queue        │
│  - Nursing      │
│    Task List    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Pharmacist     │
│  Verification   │
│  - Clinical     │
│    Review       │
│  - Approve /    │
│    Clarify      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Dispense       │
│  Medication     │
│  (See Flow #10) │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Doctor Creates Order (CPOE) / แพทย์สร้างคำสั่งผ่านระบบ CPOE**
   - Computerized Physician Order Entry (CPOE) สำหรับทุกคำสั่งการรักษา
   - ประเภทคำสั่ง: ยา (Medication), Lab, Imaging, หัตถการ (Procedure), อาหาร (Diet), กิจกรรม (Activity)
   - ระบุรายละเอียดยา: ชื่อยา, ขนาด, วิถีบริหาร (Route), ความถี่ (Frequency), ระยะเวลา
   - รองรับ Order Set / Protocol สำเร็จรูป (เช่น DKA Protocol, Chest Pain Protocol)

2. **Drug Interaction Check / ตรวจสอบปฏิกิริยาระหว่างยา**
   - ตรวจสอบ Drug-Drug Interaction กับยาทั้งหมดที่ผู้ป่วยใช้อยู่
   - ตรวจสอบ Drug-Food Interaction
   - ตรวจสอบ Duplicate Therapy (สั่งยากลุ่มเดียวกันซ้ำ)
   - แบ่งระดับความรุนแรง: Minor, Moderate, Major, Contraindicated

3. **Interaction Alert / แจ้งเตือนปฏิกิริยา**
   - แสดง Alert พร้อมรายละเอียดปฏิกิริยาและผลกระทบ
   - เสนอยาทางเลือก (Alternative Suggestions)
   - แพทย์สามารถ Modify Order หรือ Override พร้อมระบุเหตุผล
   - บันทึก Override Reason สำหรับ Audit Trail

4. **Allergy Check / ตรวจสอบการแพ้ยา**
   - เปรียบเทียบยาที่สั่งกับ Allergy List ของผู้ป่วย
   - ตรวจสอบ Cross-Reactivity (เช่น แพ้ Penicillin → ระวัง Cephalosporin)
   - กรณีแพ้: **Hard Stop** ไม่สามารถ Override ได้ ต้องเปลี่ยนยา
   - แจ้งเตือนสีแดงชัดเจนบนหน้าจอ

5. **Dosage Validation / ตรวจสอบขนาดยา**
   - ตรวจสอบขนาดยาตามอายุ (Age-based Dosing) โดยเฉพาะเด็กและผู้สูงอายุ
   - คำนวณตามน้ำหนักตัว (Weight-based: mg/kg)
   - ปรับขนาดตามค่าไต (Renal Dosing Adjustment) จาก GFR/CrCl
   - ตรวจสอบ Maximum Dose ไม่เกินขนาดที่กำหนด

6. **Order Confirmation / ยืนยันคำสั่ง**
   - แพทย์ยืนยันคำสั่งด้วย Electronic Signature (PIN / Biometric)
   - บันทึก Timestamp และผู้สั่ง (Ordering Physician)
   - สถานะคำสั่ง: Pending → Verified → Active → Completed

7. **Route to Department / ส่งคำสั่งไปแผนก**
   - คำสั่งยา → Pharmacy Queue
   - คำสั่ง Lab → Laboratory Queue
   - คำสั่ง Imaging → Radiology Queue
   - คำสั่ง Nursing → Nurse Task List (MAR, Procedures)

8. **Pharmacist Verification / เภสัชกรตรวจสอบ**
   - เภสัชกรทบทวนคำสั่งยาทางคลินิก (Clinical Review)
   - ตรวจสอบความเหมาะสม: Indication, Dose, Route, Frequency, Duration
   - Approve หรือ Clarify กลับไปหาแพทย์ (ถ้ามีข้อสงสัย)

---

### 6. Laboratory Flow / Flow ห้องปฏิบัติการ

```
┌─────────────────┐
│  Lab Order      │
│  Received       │
│  (from CPOE)    │
│  - Routine      │
│  - Stat (ด่วน)  │
│  - ASAP         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Order          │
│  Verification   │
│  - Test Code    │
│  - Patient Info │
│  - Priority     │
│  - Special      │
│    Instructions │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Barcode Label  │
│  - Patient HN   │
│  - Test Code    │
│  - Collection   │
│    Date/Time    │
│  - Specimen Type│
│  - Tube Color   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Sample         │
│  Collection     │
│  - Phlebotomy   │
│    (Blood Draw) │
│  - Urine        │
│  - Swab/Culture │
│  - CSF / Other  │
│                 │
│  Verify:        │
│  - 2 Patient ID │
│  - Scan Barcode │
│  - Label Tubes  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Specimen       │
│  Transport      │
│  - Pneumatic    │
│    Tube System  │
│  - Manual       │
│    Transport    │
│  - Temperature  │
│    Control      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Specimen       │
│  Reception &    │
│  Accessioning   │
│  - Scan Barcode │
│  - Check Quality│
│  - Reject if    │
│    Inadequate   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Accept│  │Rejected  │
└──┬───┘  └────┬─────┘
   │           │
   │           └──► Re-collect
   │                Notification
   ▼
┌─────────────────┐
│  Testing /      │
│  Analysis       │
│  - Automated    │
│    Analyzer     │
│  - Manual Test  │
│  - QC Check     │
│  (LIS System)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Result Entry   │
│  & Validation   │
│  - Auto from    │
│    Analyzer     │
│  - Manual Entry │
│  - Reference    │
│    Range Check  │
│  - Critical     │
│    Value Alert  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────────┐
│Normal│  │Critical Value│
└──┬───┘  └──────┬───────┘
   │             │
   │             └──► Immediate Phone
   │                  Call to Doctor
   │                  (Document Time
   │                   & Recipient)
   ▼
┌─────────────────┐
│  Technologist   │
│  Review &       │
│  Approval       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Pathologist    │
│  Review         │
│  (if required)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Result Release │
│  to EMR         │
│  - Auto-notify  │
│    Doctor       │
│  - Available in │
│    Patient      │
│    Portal       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Lab Order Received / รับคำสั่ง Lab**
   - รับคำสั่งจากระบบ CPOE พร้อมระดับความเร่งด่วน
   - **Routine:** ผลภายใน 4-6 ชั่วโมง
   - **ASAP:** ผลภายใน 1-2 ชั่วโมง
   - **Stat (ด่วน):** ผลภายใน 30-60 นาที
   - ตรวจสอบความครบถ้วนของคำสั่ง

2. **Order Verification / ตรวจสอบคำสั่ง**
   - ยืนยันรหัสการตรวจ (Test Code), ข้อมูลผู้ป่วย, ลำดับความสำคัญ
   - ตรวจสอบคำสั่งพิเศษ: Fasting Required, Timed Specimen, Special Handling
   - ตรวจสอบว่าไม่มี Duplicate Order ภายในกรอบเวลาที่กำหนด

3. **Generate Barcode Label / สร้างบาร์โค้ด**
   - พิมพ์ Label พร้อมข้อมูล: HN ผู้ป่วย, Test Code, วันเวลาเก็บ
   - ระบุประเภทสิ่งส่งตรวจ (Specimen Type) และสีหลอด (Tube Color)
   - ใช้ Barcode/QR Code สำหรับ Tracking ตลอดกระบวนการ

4. **Sample Collection / การเก็บสิ่งส่งตรวจ**
   - **Phlebotomy:** เจาะเลือดโดยเจ้าหน้าที่เจาะเลือด
   - ยืนยันตัวตนผู้ป่วย 2 วิธี (2 Patient Identifiers): ชื่อ + HN / วันเกิด
   - สแกน Barcode บนหลอดเลือดเพื่อยืนยันตรงกับผู้ป่วย
   - ติด Label ทันทีหลังเจาะ (ห้ามติดล่วงหน้า)

5. **Specimen Transport / การขนส่งสิ่งส่งตรวจ**
   - ส่งผ่านระบบท่อลม (Pneumatic Tube System) หรือเจ้าหน้าที่ขนส่ง
   - ควบคุมอุณหภูมิตามข้อกำหนดของการตรวจ (Room Temp / Cold Chain)
   - บันทึกเวลาส่ง (Timestamp) สำหรับ TAT (Turnaround Time) Tracking

6. **Specimen Reception & Accessioning / รับและบันทึกสิ่งส่งตรวจ**
   - สแกน Barcode เมื่อถึง Lab
   - ตรวจสอบคุณภาพสิ่งส่งตรวจ: ปริมาณเพียงพอ, ไม่ Hemolyzed, Label ถูกต้อง
   - กรณี Reject: แจ้งกลับไปเก็บใหม่ (Re-collect Notification)

7. **Testing / Analysis / การตรวจวิเคราะห์**
   - ตรวจด้วยเครื่องอัตโนมัติ (Automated Analyzer) เชื่อมต่อ LIS (Lab Information System)
   - การตรวจแบบ Manual สำหรับ Special Tests
   - ผ่าน Quality Control (QC) Check ทุกรอบการตรวจ

8. **Result Entry & Validation / บันทึกและตรวจสอบผล**
   - ผลจากเครื่องอัตโนมัติ Upload เข้า LIS โดยตรง
   - ตรวจสอบกับ Reference Range ตามอายุ/เพศ
   - **Critical Value Alert:** แจ้งแพทย์ทันทีทางโทรศัพท์ พร้อมบันทึกเวลาและผู้รับแจ้ง
   - ตัวอย่าง Critical Values: K+ > 6.0, Glucose < 40, Troponin สูงผิดปกติ

9. **Review & Release / ทบทวนและปล่อยผล**
   - นักเทคนิคการแพทย์ทบทวนและ Approve ผล
   - กรณีผลผิดปกติมาก: พยาธิแพทย์ทบทวนเพิ่มเติม
   - ปล่อยผลเข้า EMR → แจ้งเตือนแพทย์อัตโนมัติ
   - ผู้ป่วยสามารถดูผลบางรายการผ่าน Patient Portal

---

### 7. Radiology / Imaging Flow / Flow รังสีวิทยา

```
┌─────────────────┐
│  Imaging Order  │
│  Received       │
│  (from CPOE)    │
│  - X-ray        │
│  - CT Scan      │
│  - MRI          │
│  - Ultrasound   │
│  - Mammography  │
│  - Fluoroscopy  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Order          │
│  Screening      │
│  - Clinical     │
│    Indication   │
│  - Contrast     │
│    Required?    │
│  - Pregnancy    │
│    Check        │
│  - Renal        │
│    Function     │
│    (for CT)     │
│  - MRI Safety   │
│    Screening    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│ OK   │  │Contra-   │
│      │  │indicated │
└──┬───┘  └────┬─────┘
   │           │
   │           └──► Notify Doctor
   │                Alternative Exam
   ▼
┌─────────────────┐
│  Schedule       │
│  Appointment    │
│  - Stat         │
│  - Routine      │
│  - Slot         │
│    Availability │
│  - Room/Machine │
│    Assignment   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Patient        │
│  Preparation    │
│  - Fasting      │
│    Instructions │
│  - Contrast     │
│    Consent      │
│  - IV Access    │
│    (if needed)  │
│  - Change Gown  │
│  - Remove Metal │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Perform Scan   │
│  - Verify       │
│    Patient ID   │
│  - Position     │
│    Patient      │
│  - Acquire      │
│    Images       │
│  - Contrast     │
│    Injection    │
│    (if needed)  │
│  - Tech QC      │
│    Review       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│ Good │  │ Repeat   │
│Quality│ │ Required │
└──┬───┘  └────┬─────┘
   │           │
   │           └──► Re-scan
   │
   ▼
┌─────────────────┐
│  PACS Upload    │
│  (Picture       │
│   Archiving &   │
│   Communication │
│   System)       │
│  - DICOM Format │
│  - Auto Archive │
│  - Available to │
│    All Clinics  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Radiologist    │
│  Interpretation │
│  - Read Images  │
│  - Compare      │
│    Prior Studies│
│  - Dictate      │
│    Report       │
│  - Critical     │
│    Finding      │
│    Alert        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Report         │
│  Finalization   │
│  - Proofread    │
│  - E-Signature  │
│  - Release to   │
│    EMR          │
│  - Notify       │
│    Ordering     │
│    Doctor       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Imaging Order Received / รับคำสั่งตรวจทางรังสี**
   - รับคำสั่งจาก CPOE: X-ray, CT Scan, MRI, Ultrasound, Mammography, Fluoroscopy
   - ระดับความเร่งด่วน: Stat (ทำทันที), Urgent (ภายใน 2 ชม.), Routine (ตามนัด)

2. **Order Screening / คัดกรองคำสั่ง**
   - ตรวจสอบ Clinical Indication (เหตุผลทางการแพทย์)
   - ตรวจสอบว่าต้องใช้สารทึบรังสี (Contrast) หรือไม่
   - **Pregnancy Check:** ตรวจการตั้งครรภ์สำหรับผู้หญิงวัยเจริญพันธุ์ (CT/X-ray)
   - **Renal Function:** ตรวจค่าไต (Cr, GFR) ก่อนให้ Contrast CT
   - **MRI Safety:** ตรวจสอบโลหะในร่างกาย, Pacemaker, Implants

3. **Schedule Appointment / นัดหมายตรวจ**
   - จัดตาราง Slot ตามความเร่งด่วนและเครื่องมือที่ว่าง
   - มอบหมายห้องตรวจ/เครื่อง (Room/Machine Assignment)
   - Stat Order: ทำทันทีไม่ต้องนัด

4. **Patient Preparation / เตรียมผู้ป่วย**
   - แจ้งคำแนะนำ: งดอาหาร (Fasting), ดื่มน้ำมาก (Hydration สำหรับ CT Contrast)
   - ลงนาม Informed Consent สำหรับการตรวจที่ใช้ Contrast
   - เตรียม IV Access (ถ้าต้องฉีด Contrast)
   - เปลี่ยนชุดตรวจ, ถอดเครื่องประดับโลหะ

5. **Perform Scan / ทำการตรวจ**
   - ยืนยันตัวตนผู้ป่วย (2 Identifiers) + ยืนยันรายการตรวจ
   - จัดท่าผู้ป่วย (Positioning) ตาม Protocol
   - ถ่ายภาพ / สแกน ตามเทคนิคที่กำหนด
   - ฉีด Contrast (ถ้ามี) โดย Radiologist/Nurse
   - นักรังสีเทคนิคตรวจสอบคุณภาพภาพเบื้องต้น (Tech QC)

6. **PACS Upload / อัปโหลดเข้า PACS**
   - ภาพถูก Upload อัตโนมัติเข้าระบบ PACS ในรูปแบบ DICOM
   - จัดเก็บถาวรและเข้าถึงได้จากทุกคลินิก/หอผู้ป่วย
   - เชื่อมต่อกับ EMR ของผู้ป่วย

7. **Radiologist Interpretation / แพทย์รังสีอ่านผล**
   - รังสีแพทย์อ่านภาพบน PACS Workstation
   - เปรียบเทียบกับภาพตรวจครั้งก่อน (Prior Studies Comparison)
   - บันเทิงรายงาน (Dictation) ผ่านระบบ Voice Recognition หรือพิมพ์
   - **Critical Finding:** แจ้งแพทย์ผู้สั่งทันที (เช่น Pneumothorax, Fracture, PE)

8. **Report Finalization / สรุปรายงาน**
   - รังสีแพทย์ตรวจทาน (Proofread) และลงนามอิเล็กทรอนิกส์
   - ปล่อยรายงานเข้า EMR
   - แจ้งเตือนแพทย์ผู้สั่งว่าผลพร้อมแล้ว

---

### 8. Surgery / Operating Room Flow / Flow ห้องผ่าตัด

```
┌─────────────────┐
│  Surgery        │
│  Request        │
│  - Elective     │
│  - Urgent       │
│  - Emergency    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Pre-operative  │
│  Assessment     │
│  - Medical Hx   │
│  - Physical Exam│
│  - ASA Class    │
│  - Lab Results  │
│  - Imaging      │
│  - NPO Status   │
│  - Consent Form │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│ Fit  │  │ Not Fit  │
│for OR│  │(Optimize)│
└──┬───┘  └────┬─────┘
   │           │
   │           └──► Postpone &
   │                Optimize
   │                Condition
   ▼
┌─────────────────┐
│  OR Scheduling  │
│  - Date/Time    │
│  - OR Room      │
│  - Surgeon      │
│  - Anesthesia   │
│    Team         │
│  - Equipment    │
│  - Implants     │
│  - Blood Bank   │
│    Reserve      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Day of Surgery │
│  - Patient      │
│    Check-in     │
│  - Pre-op       │
│    Holding Area │
│  - Final        │
│    Verification │
│  - Mark Site    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Surgical       │
│  Safety         │
│  Checklist      │
│  (WHO)          │
│                 │
│  ☐ Sign In      │
│  (Before        │
│   Anesthesia)   │
│  - Patient ID   │
│  - Site Marked  │
│  - Consent      │
│  - Allergy      │
│  - Airway Risk  │
│  - Blood Loss   │
│    Risk         │
│                 │
│  ☐ Time Out     │
│  (Before        │
│   Incision)     │
│  - Team Intro   │
│  - Confirm      │
│    Patient/Site │
│    /Procedure   │
│  - Antibiotics  │
│  - Imaging      │
│    Available    │
│                 │
│  ☐ Sign Out     │
│  (Before        │
│   Leaving OR)   │
│  - Procedure    │
│    Name         │
│  - Instrument   │
│    Count        │
│  - Specimen     │
│    Label        │
│  - Equipment    │
│    Issues       │
│  - Recovery     │
│    Plan         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Anesthesia     │
│  - Pre-op Eval  │
│  - Anesthesia   │
│    Plan (GA/    │
│    Regional/    │
│    Local/MAC)   │
│  - Induction    │
│  - Maintenance  │
│  - Monitoring   │
│    (ECG, SpO2,  │
│     EtCO2, BP,  │
│     Temp)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Surgery        │
│  Procedure      │
│  - Incision     │
│  - Operative    │
│    Steps        │
│  - Specimen     │
│    Collection   │
│  - Hemostasis   │
│  - Closure      │
│  - Instrument & │
│    Sponge Count │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Post-operative │
│  Care           │
│  - PACU         │
│    (Recovery    │
│     Room)       │
│  - Pain Mgmt    │
│  - Monitor      │
│    Vitals       │
│  - Aldrete      │
│    Score ≥ 9    │
│  - Transfer to  │
│    Ward / ICU   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Operative      │
│  Report &       │
│  Documentation  │
│  - Procedure    │
│    Detail       │
│  - Findings     │
│  - Complications│
│  - Post-op      │
│    Orders       │
│  - Anesthesia   │
│    Record       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Surgery Request / คำขอผ่าตัด**
   - แพทย์สร้างคำขอผ่าตัดในระบบ
   - ประเภท: Elective (นัด), Urgent (ด่วน), Emergency (ฉุกเฉิน)
   - ระบุ: หัตถการ (Procedure), ตำแหน่ง (Site/Side), ระยะเวลาโดยประมาณ

2. **Pre-operative Assessment / การประเมินก่อนผ่าตัด**
   - ทบทวนประวัติโรคประจำตัว, ยาที่ใช้อยู่, ประวัติแพ้ยา/สารเคมี
   - ตรวจร่างกายและประเมิน ASA Classification (I-VI)
   - ตรวจ Lab ก่อนผ่าตัด: CBC, BMP, Coag, Blood Type & Crossmatch
   - ตรวจสอบผลภาพรังสี (Imaging) ที่จำเป็น
   - ตรวจสอบ NPO Status (งดอาหาร/น้ำ)
   - ลงนาม Informed Consent: อธิบายหัตถการ, ความเสี่ยง, ทางเลือก

3. **OR Scheduling / จัดตาราง OR**
   - จัดวัน-เวลา, ห้องผ่าตัด (OR Room)
   - มอบหมายทีม: Surgeon, Assistant, Anesthesiologist, Scrub Nurse, Circulating Nurse
   - จองอุปกรณ์พิเศษ, Implants, Blood Bank Reserve
   - ส่งรายการ OR Schedule ให้ทุกแผนกที่เกี่ยวข้อง

4. **Day of Surgery / วันผ่าตัด**
   - ผู้ป่วย Check-in ที่ Pre-op Holding Area
   - ตรวจสอบสุดท้าย: ตัวตน, ตำแหน่งผ่าตัด, เอกสารยินยอม, NPO
   - ศัลยแพทย์ Mark Surgical Site ด้วยตัวเอง

5. **WHO Surgical Safety Checklist / รายการตรวจสอบความปลอดภัย WHO**
   - **Sign In (ก่อนให้ยาสลบ):** ยืนยันตัวตน, ตำแหน่งผ่าตัด, ใบยินยอม, แพ้ยา, ความเสี่ยงทางเดินหายใจ
   - **Time Out (ก่อนลงมีด):** ทีมแนะนำตัว, ยืนยัน Patient/Site/Procedure, ยาปฏิชีวนะ, ภาพรังสีพร้อม
   - **Sign Out (ก่อนออกจาก OR):** ยืนยันชื่อหัตถการ, นับเครื่องมือ/ผ้าก๊อซ, ติด Label ชิ้นเนื้อ, แผนการดูแลหลังผ่าตัด

6. **Anesthesia / การดมยาสลบ**
   - ประเมินก่อนให้ยาสลบ (Pre-op Anesthesia Evaluation)
   - วางแผนการระงับความรู้สึก: GA (ทั้งตัว), Regional (เฉพาะส่วน), Local, MAC
   - ให้ยาสลบ (Induction) → รักษาระดับ (Maintenance)
   - เฝ้าระวังตลอดการผ่าตัด: ECG, SpO2, EtCO2, BP, Temperature

7. **Surgery Procedure / การผ่าตัด**
   - ลงมีด (Incision) → ทำหัตถการตามขั้นตอน
   - เก็บชิ้นเนื้อ (Specimen) ส่งพยาธิวิทยา
   - ห้ามเลือด (Hemostasis) → เย็บปิดแผล (Closure)
   - นับเครื่องมือและผ้าก๊อซให้ครบ (Instrument & Sponge Count)

8. **Post-operative Care / การดูแลหลังผ่าตัด**
   - ย้ายไป PACU (Post-Anesthesia Care Unit / ห้องพักฟื้น)
   - ดูแลอาการปวด (Pain Management)
   - เฝ้าระวัง Vital Signs, ระดับสติ, Wound
   - ประเมิน Aldrete Score ≥ 9 ก่อนย้ายกลับ Ward หรือ ICU

9. **Operative Report / รายงานผ่าตัด**
   - ศัลยแพทย์บันทึกรายงานการผ่าตัด: รายละเอียดขั้นตอน, สิ่งที่พบ, ภาวะแทรกซ้อน
   - บันทึก Post-op Orders: ยา, สารน้ำ, ดูแลแผล, กิจกรรม, อาหาร
   - วิสัญญีแพทย์บันทึก Anesthesia Record

---

### 9. Billing & Insurance Flow / Flow การเงินและประกัน

```
┌─────────────────┐
│  Charge Capture │
│  (Auto from     │
│   Services)     │
│  - Consultation │
│  - Procedures   │
│  - Medications  │
│  - Lab Tests    │
│  - Imaging      │
│  - Room & Board │
│  - Supplies     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Charge         │
│  Validation     │
│  - Verify Code  │
│    (ICD-10,     │
│     ICD-10-PCS, │
│     CPT)        │
│  - Check        │
│    Duplicate    │
│  - Verify       │
│    Quantity     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Insurance      │
│  Verification   │
│  - Check Active │
│    Policy       │
│  - Coverage     │
│    Details      │
│  - Pre-auth     │
│    Status       │
│  - Benefit      │
│    Limit        │
│  - Exclusions   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Covered│ │Not       │
│      │  │Covered   │
└──┬───┘  └────┬─────┘
   │           │
   │           └──► Patient Self-pay
   │                / Other Coverage
   ▼
┌─────────────────┐
│  Claims         │
│  Preparation    │
│  - Bundle       │
│    Charges      │
│  - Apply DRG    │
│    (Inpatient)  │
│  - Apply Fee    │
│    Schedule     │
│  - Attach       │
│    Clinical     │
│    Documents    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Claims         │
│  Submission     │
│  - Electronic   │
│    Submission   │
│  - สปสช. / สปส.│
│    / กรม บช.กลาง│
│  - Private      │
│    Insurance    │
│    Portal       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Claims         │
│  Adjudication   │
│  (Insurer Side) │
└────────┬────────┘
         │
    ┌────┼────────────┐
    │    │            │
    ▼    ▼            ▼
┌──────┐┌──────┐ ┌──────────┐
│Approve││Partial│ │ Denied  │
│      ││Approve│ │         │
└──┬───┘└──┬───┘ └────┬─────┘
   │       │          │
   │       │          └──► Appeal Process
   │       │               / Patient Bill
   ├───────┘
   │
   ▼
┌─────────────────┐
│  Calculate      │
│  Patient        │
│  Responsibility │
│  - Co-pay       │
│  - Deductible   │
│  - Co-insurance │
│  - Non-covered  │
│    Items        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Cashier /      │
│  Payment        │
│  - Cash         │
│  - Credit/Debit │
│  - QR Payment   │
│  - Transfer     │
│  - Installment  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Receipt &      │
│  Invoice        │
│  Generation     │
│  - Tax Invoice  │
│  - Medical      │
│    Certificate  │
│    (ใบรับรอง    │
│     แพทย์)      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Charge Capture / บันทึกค่าบริการ**
   - ระบบบันทึกค่าบริการอัตโนมัติจากทุกจุดบริการ
   - ค่าตรวจแพทย์, ค่าหัตถการ, ค่ายา, ค่า Lab, ค่า Imaging
   - ค่าห้อง-ค่าอาหาร (Room & Board) สำหรับผู้ป่วยใน
   - ค่าเวชภัณฑ์และวัสดุสิ้นเปลือง (Supplies)

2. **Charge Validation / ตรวจสอบค่าบริการ**
   - ตรวจสอบรหัส ICD-10 (Diagnosis), ICD-10-PCS/CPT (Procedure)
   - ตรวจสอบ Duplicate Charges
   - ตรวจสอบจำนวนและราคาตาม Fee Schedule

3. **Insurance Verification / ตรวจสอบสิทธิประกัน**
   - ตรวจสอบสถานะกรมธรรม์ (Active/Inactive)
   - ตรวจสอบรายละเอียดความคุ้มครอง (Coverage Details)
   - ตรวจสอบสถานะ Pre-authorization
   - ตรวจสอบวงเงินคงเหลือ (Benefit Limit) และข้อยกเว้น (Exclusions)

4. **Claims Preparation / เตรียมเคลม**
   - รวมค่าบริการตาม Episode of Care
   - คำนวณตาม DRG (Diagnosis-Related Group) สำหรับผู้ป่วยใน
   - ใช้ Fee Schedule ตามสัญญากับบริษัทประกัน
   - แนบเอกสารทางคลินิก: Medical Summary, Lab Results, Imaging

5. **Claims Submission / ส่งเคลม**
   - ส่งเคลมอิเล็กทรอนิกส์ไปยัง:
     - สปสช. (สิทธิบัตรทอง)
     - สปส. (ประกันสังคม)
     - กรมบัญชีกลาง (สิทธิข้าราชการ)
     - บริษัทประกันเอกชน (ผ่าน Portal/EDI)
   - ใช้มาตรฐาน HL7/FHIR สำหรับ Electronic Claims

6. **Claims Adjudication / การพิจารณาเคลม**
   - ผู้จ่าย (Payer) พิจารณาเคลม: Approve, Partial Approve, Denied
   - กรณี Denied: ส่ง Appeal พร้อมเอกสารเพิ่มเติม หรือเรียกเก็บจากผู้ป่วย

7. **Calculate Patient Responsibility / คำนวณส่วนผู้ป่วยจ่าย**
   - Co-pay: ค่าบริการร่วมจ่ายคงที่
   - Deductible: ค่าใช้จ่ายส่วนแรก
   - Co-insurance: สัดส่วนร่วมจ่าย (เช่น 80/20)
   - Non-covered Items: รายการที่ไม่ครอบคลุม

8. **Cashier / Payment / แคชเชียร์**
   - รับชำระเงิน: เงินสด, บัตรเครดิต/เดบิต, QR Payment, โอนเงิน
   - รองรับผ่อนชำระ (Installment) สำหรับค่ารักษาจำนวนมาก
   - ออกใบเสร็จ (Receipt), ใบกำกับภาษี (Tax Invoice)
   - ออกใบรับรองแพทย์ (Medical Certificate) ตามร้องขอ

---

### 10. Pharmacy Flow / Flow เภสัชกรรม

```
┌─────────────────┐
│  Prescription   │
│  Queue Received │
│  (from CPOE)    │
│  - OPD Rx       │
│  - IPD Rx       │
│  - ER Rx        │
│  - Discharge Rx │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Pharmacist     │
│  Clinical       │
│  Review         │
│  - Drug-Drug    │
│    Interaction  │
│  - Drug-Allergy │
│  - Dose Check   │
│  - Indication   │
│  - Duplicate    │
│    Therapy      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│ OK   │  │ Issue    │
│      │  │ Found   │
└──┬───┘  └────┬─────┘
   │           │
   │           └──► Contact Doctor
   │                for Clarification
   ▼
┌─────────────────┐
│  Stock Check    │
│  - Available    │
│    in Pharmacy  │
│  - Alternative  │
│    Drug         │
│  - Auto         │
│    Substitution │
│    (Generic)    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│In    │  │Out of    │
│Stock │  │Stock     │
└──┬───┘  └────┬─────┘
   │           │
   │           └──► Request from
   │                Warehouse /
   │                Substitute
   ▼
┌─────────────────┐
│  Dispensing     │
│  Preparation    │
│  - Pick Drug    │
│  - Verify:      │
│    5 Rights     │
│    ✓ Right      │
│      Patient    │
│    ✓ Right Drug │
│    ✓ Right Dose │
│    ✓ Right Route│
│    ✓ Right Time │
│  - Label Print  │
│  - Barcode Scan │
│    Verification │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Double Check   │
│  by 2nd         │
│  Pharmacist     │
│  (High-Alert    │
│   Medications)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Patient        │
│  Counseling     │
│  - How to Take  │
│  - Side Effects │
│  - Storage      │
│  - Drug         │
│    Interaction  │
│    Warning      │
│  - Return Visit │
│    Instructions │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Dispense &     │
│  Handover       │
│  - Verify       │
│    Patient ID   │
│  - Sign         │
│    Acknowledgment│
│  - Update       │
│    Inventory    │
│  - Record in    │
│    EMR          │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Prescription Queue Received / รับใบสั่งยา**
   - รับใบสั่งยาจากระบบ CPOE แยกตามประเภท: OPD, IPD, ER, Discharge
   - จัดลำดับตามความเร่งด่วน: Stat → ASAP → Routine
   - แสดงบน Pharmacy Queue Board / Display

2. **Pharmacist Clinical Review / เภสัชกรทบทวนทางคลินิก**
   - ตรวจสอบ Drug-Drug Interaction ซ้ำ (Double Check จากระบบ CPOE)
   - ตรวจสอบ Drug-Allergy Match
   - ตรวจสอบขนาดยาเหมาะสม (Dose, Route, Frequency)
   - ตรวจสอบ Indication ตรงกับ Diagnosis
   - ตรวจสอบ Duplicate Therapy
   - กรณีพบปัญหา: ติดต่อแพทย์เพื่อ Clarification

3. **Stock Check / ตรวจสอบคลังยา**
   - ตรวจสอบยาคงคลังในห้องยา
   - กรณียาหมด: เสนอยาทดแทน (Generic Substitution) หรือเบิกจากคลังกลาง
   - ระบบแจ้งเตือนเมื่อยาใกล้หมด (Auto Reorder Point)

4. **Dispensing Preparation / เตรียมจ่ายยา**
   - หยิบยาตามใบสั่ง (Pick Drug)
   - ตรวจสอบ 5 Rights: Right Patient, Right Drug, Right Dose, Right Route, Right Time
   - พิมพ์ Label ยา: ชื่อยา, วิธีใช้, ขนาด, ความถี่, คำเตือน
   - สแกน Barcode ยืนยันยาถูกต้อง (Barcode Medication Verification)

5. **Double Check / ตรวจสอบซ้ำ**
   - ยา High-Alert (เช่น Insulin, Anticoagulant, Chemotherapy) ต้องตรวจสอบโดยเภสัชกรคนที่ 2
   - ยา Narcotic / Controlled Drug: ตรวจนับและบันทึกพิเศษ

6. **Patient Counseling / ให้คำปรึกษาผู้ป่วย**
   - อธิบายวิธีรับประทาน/ใช้ยา
   - แจ้งอาการข้างเคียงที่อาจเกิดขึ้น
   - คำแนะนำการเก็บรักษายา
   - เตือนปฏิกิริยาระหว่างยากับอาหาร/เครื่องดื่ม
   - เน้นยาที่ต้องระวังเป็นพิเศษ (เช่น Warfarin ต้องตรวจเลือดสม่ำเสมอ)

7. **Dispense & Handover / จ่ายยาและส่งมอบ**
   - ยืนยันตัวตนผู้ป่วย/ผู้รับยา
   - ผู้ป่วยลงนามรับยา (Acknowledgment)
   - อัปเดตคลังยา (Inventory Deduction)
   - บันทึกการจ่ายยาใน EMR

---

### 11. Discharge Flow / Flow การจำหน่ายผู้ป่วย

```
┌─────────────────┐
│  Discharge      │
│  Planning       │
│  (Starts at     │
│   Admission)    │
│  - Estimated    │
│    Discharge    │
│    Date         │
│  - Discharge    │
│    Criteria     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Doctor         │
│  Discharge      │
│  Order          │
│  - Clinical     │
│    Criteria Met │
│  - Stable       │
│    Condition    │
│  - Tolerating   │
│    Oral Meds    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Discharge      │
│  Summary        │
│  - Admission Dx │
│  - Discharge Dx │
│  - Procedures   │
│    Performed    │
│  - Significant  │
│    Findings     │
│  - Condition at │
│    Discharge    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Medication     │
│  Reconciliation │
│  - Compare:     │
│    Pre-admission│
│    + Inpatient  │
│    + Discharge  │
│  - Continue /   │
│    Modify /     │
│    Discontinue  │
│  - New Meds     │
│    Added        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Discharge      │
│  Prescriptions  │
│  - Take-home    │
│    Medications  │
│  - Send to      │
│    Pharmacy     │
│    Queue        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Follow-up      │
│  Planning       │
│  - Next Appt    │
│    Date         │
│  - Specialist   │
│    Referral     │
│  - Home Care    │
│    Services     │
│  - Rehab Plan   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Patient        │
│  Education      │
│  - Medication   │
│    Instructions │
│  - Wound Care   │
│  - Activity     │
│    Restrictions │
│  - Diet         │
│    Instructions │
│  - Warning Signs│
│    (When to     │
│     Return)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Final Billing  │
│  - Total Charges│
│  - Insurance    │
│    Settlement   │
│  - Patient      │
│    Payment      │
│  - Deposit      │
│    Refund       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Discharge      │
│  Execution      │
│  - Remove IV    │
│  - Return       │
│    Valuables    │
│  - Transport    │
│    Arrangement  │
│  - Bed Release  │
│    & Cleaning   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Post-Discharge │
│  Follow-up      │
│  - Phone Call   │
│    (48-72 hrs)  │
│  - Satisfaction │
│    Survey       │
│  - Readmission  │
│    Monitoring   │
│  - Continuity   │
│    of Care      │
│    Document     │
│    (HL7 CDA)    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Discharge Planning / วางแผนจำหน่าย**
   - เริ่มวางแผนตั้งแต่วันแรกที่ Admit (ไม่ใช่วันที่จะ Discharge)
   - กำหนด Estimated Discharge Date (EDD)
   - ระบุเกณฑ์การจำหน่าย (Discharge Criteria): ไข้ลง, รับประทานอาหารได้, เดินได้
   - ทีมสหวิชาชีพร่วมวางแผน (Multidisciplinary Discharge Planning)

2. **Doctor Discharge Order / แพทย์สั่งจำหน่าย**
   - แพทย์ประเมินว่าผู้ป่วยเข้าเกณฑ์จำหน่าย
   - อาการคงที่, สัญญาณชีพปกติ
   - รับประทานยาทางปากได้ (Tolerating Oral Medications)
   - สร้าง Discharge Order ในระบบ CPOE

3. **Discharge Summary / สรุปจำหน่าย**
   - บันทึก Admitting & Discharge Diagnosis (ICD-10)
   - สรุปหัตถการที่ทำ (Procedures Performed)
   - สรุปผลตรวจสำคัญ (Significant Findings)
   - บันทึกอาการขณะจำหน่าย (Condition at Discharge)
   - เอกสารนี้จะส่งไปยัง Referring Doctor / Primary Care (HL7 CDA)

4. **Medication Reconciliation / เปรียบเทียบรายการยา**
   - เปรียบเทียบยา 3 รายการ: ยาก่อน Admit + ยาระหว่าง Admit + ยาที่จะสั่ง Discharge
   - ตัดสินใจ: ยาเดิมที่ใช้ต่อ / ปรับขนาด / หยุดใช้ / เพิ่มยาใหม่
   - จุดประสงค์: ป้องกันข้อผิดพลาดจากการสั่งยาซ้ำหรือหยุดยาจำเป็น

5. **Discharge Prescriptions / ใบสั่งยากลับบ้าน**
   - สร้างใบสั่งยากลับบ้าน (Take-home Medication)
   - ส่ง Prescription เข้า Pharmacy Queue เพื่อเตรียมจ่ายยา
   - รวมยาเดิมที่ต้องใช้ต่อ + ยาใหม่

6. **Follow-up Planning / วางแผนติดตาม**
   - นัดหมายพบแพทย์ครั้งถัดไป (Follow-up Appointment)
   - ส่งต่อแพทย์เฉพาะทาง (Specialist Referral) ถ้าจำเป็น
   - จัด Home Care Services: การพยาบาลที่บ้าน, กายภาพบำบัดที่บ้าน
   - วางแผนฟื้นฟู (Rehabilitation Plan) ถ้าจำเป็น

7. **Patient Education / ให้ความรู้ผู้ป่วย**
   - สอนวิธีรับประทานยา (Medication Instructions)
   - สอนการดูแลแผล (Wound Care) ถ้ามี
   - แจ้งข้อจำกัดกิจกรรม (Activity Restrictions): ยกของหนัก, ขับรถ
   - คำแนะนำอาหาร (Diet Instructions)
   - **Warning Signs:** อาการที่ต้องกลับมาพบแพทย์ทันที (เช่น ไข้สูง, เลือดออกผิดปกติ)

8. **Final Billing / คิดค่ารักษาสุดท้าย**
   - รวมค่ารักษาทั้งหมดตลอด Episode
   - ส่งเคลมประกัน / เบิกสิทธิ
   - คำนวณส่วนที่ผู้ป่วยต้องจ่าย
   - คืนเงินมัดจำส่วนที่เหลือ (Deposit Refund)

9. **Discharge Execution / ดำเนินการจำหน่าย**
   - ถอดอุปกรณ์ทางการแพทย์ (IV, Catheter, Monitor)
   - คืนทรัพย์สินมีค่าที่ฝากไว้
   - จัดการขนส่ง: รถเข็น, รถพยาบาล, ญาติมารับ
   - ปลดล็อคเตียง (Bed Release) → แจ้งทำความสะอาด → พร้อมรับผู้ป่วยใหม่

10. **Post-Discharge Follow-up / ติดตามหลังจำหน่าย**
    - โทรศัพท์ติดตามอาการภายใน 48-72 ชั่วโมง
    - ส่งแบบประเมินความพึงพอใจ (Patient Satisfaction Survey)
    - ติดตาม Readmission Rate (ภายใน 30 วัน)
    - ส่ง Continuity of Care Document (CCD) ในรูปแบบ HL7 CDA ไปยังสถานพยาบาลต้นทาง

---

## 📝 Notes / หมายเหตุ

### HL7/FHIR Integration / การเชื่อมต่อตามมาตรฐาน HL7/FHIR

- **HL7 v2.x Messages:** ใช้สำหรับส่งข้อมูลระหว่างระบบภายใน (ADT, ORM, ORU, RDE, DFT)
  - ADT (Admit/Discharge/Transfer): แจ้ง Admit, Discharge, Transfer ผู้ป่วย
  - ORM (Order Message): ส่งคำสั่ง Lab/Imaging/Procedure
  - ORU (Observation Result): ส่งผลตรวจ Lab/Radiology
  - RDE (Pharmacy Encoded Order): ส่งคำสั่งยา
  - DFT (Detailed Financial Transaction): ส่งข้อมูลค่ารักษา
- **FHIR R4 Resources:** ใช้สำหรับ API สมัยใหม่ และการแลกเปลี่ยนข้อมูลข้ามสถานพยาบาล
  - Patient, Encounter, Condition, Observation, MedicationRequest, DiagnosticReport
  - AllergyIntolerance, Procedure, Claim, Coverage, Appointment
- **CDA (Clinical Document Architecture):** Discharge Summary, Referral Letter, Continuity of Care Document
- **DICOM:** มาตรฐานสำหรับภาพทางการแพทย์ (Radiology, Pathology) เชื่อมต่อกับ PACS
- **IHE Profiles:** XDS (Cross-Enterprise Document Sharing), PIX (Patient Identifier Cross-referencing)

### Patient Safety / ความปลอดภัยผู้ป่วย

- **Patient Identification:** ใช้ 2 Identifiers เสมอ (ชื่อ + HN หรือ ชื่อ + วันเกิด)
- **Allergy Alert:** ป้องกันแพ้ยาด้วย Hard Stop ในระบบ CPOE ที่ไม่สามารถ Override ได้
- **Drug Interaction:** ตรวจสอบอัตโนมัติทุกครั้งที่สั่งยาใหม่
- **5 Rights of Medication:** Right Patient, Right Drug, Right Dose, Right Route, Right Time
- **Barcode Medication Administration (BCMA):** สแกนทั้ง Patient Wristband และ Drug Barcode ก่อนให้ยา
- **WHO Surgical Safety Checklist:** Sign In, Time Out, Sign Out ทุกเคสผ่าตัด
- **Fall Prevention:** ประเมิน Morse Fall Scale ทุกผู้ป่วยใน + ติด Alert สำหรับกลุ่มเสี่ยง
- **Critical Value Reporting:** แจ้งผลวิกฤตภายใน 15 นาที พร้อม Read-back Verification
- **Sentinel Event Reporting:** ระบบรายงานเหตุการณ์ไม่พึงประสงค์ (Incident Report) ไม่ลงโทษ

### Data Privacy & HIPAA/PDPA Compliance / การปกป้องข้อมูลส่วนบุคคล

- **HIPAA Compliance (สำหรับระบบสากล):**
  - Privacy Rule: จำกัดการเข้าถึง PHI (Protected Health Information) เฉพาะผู้ที่มีสิทธิ์
  - Security Rule: Encrypt ข้อมูล At-rest (AES-256) และ In-transit (TLS 1.2+)
  - Breach Notification Rule: แจ้งผู้ป่วยภายใน 60 วันกรณีข้อมูลรั่วไหล
- **PDPA (พ.ร.บ. คุ้มครองข้อมูลส่วนบุคคล) สำหรับประเทศไทย:**
  - เก็บข้อมูลเท่าที่จำเป็น (Data Minimization)
  - ขอความยินยอม (Consent) ก่อนประมวลผลข้อมูลอ่อนไหว (Health Data)
  - สิทธิของเจ้าของข้อมูล: เข้าถึง, แก้ไข, ลบ, เพิกถอนความยินยอม
- **Role-Based Access Control (RBAC):** แพทย์, พยาบาล, เภสัชกร, เจ้าหน้าที่การเงิน เข้าถึงข้อมูลต่างกัน
- **Audit Trail:** บันทึกทุกการเข้าถึง, แก้ไข, พิมพ์, Export ข้อมูลผู้ป่วย พร้อม Timestamp + UserID
- **Break-the-Glass:** กรณีฉุกเฉินสามารถเข้าถึงข้อมูลนอกสิทธิ์ปกติ แต่ต้อง Log และ Review ทุกครั้ง
- **De-identification:** ลบ PHI ออกจากข้อมูลที่ใช้สำหรับวิจัย/สถิติ

### Performance / ประสิทธิภาพ

- **EMR Response Time:** แสดงข้อมูลผู้ป่วยภายใน 2 วินาที (P95)
- **CPOE Order Processing:** ส่งคำสั่งไปแผนกภายใน 3 วินาที
- **Lab TAT (Turnaround Time):** Stat < 60 นาที, Routine < 4 ชั่วโมง
- **Radiology Report TAT:** Stat < 1 ชั่วโมง, Routine < 24 ชั่วโมง
- **Pharmacy Dispensing:** OPD < 30 นาที, IPD Stat < 15 นาที
- **Uptime SLA:** 99.95% (ไม่เกิน 4.38 ชั่วโมง downtime/ปี)
- **Concurrent Users:** รองรับ 1,000+ users พร้อมกัน
- **Database:** ใช้ Read Replica, Connection Pooling, Query Optimization
- **Caching:** Cache Patient Demographics, Drug Database, Fee Schedule (Redis)
- **Search:** ใช้ Elasticsearch สำหรับค้นหาผู้ป่วย, ยา, ICD-10 Code
- **PACS Storage:** ใช้ Tiered Storage (Hot/Warm/Cold) สำหรับภาพทางการแพทย์
- **Message Queue:** ใช้ RabbitMQ/Kafka สำหรับ HL7 Message Routing, Notification, Billing Events

### Error Handling / การจัดการข้อผิดพลาด

- ทุก Flow ต้องมี Error Handling ที่ชัดเจน
- ใช้ Database Transaction สำหรับ Critical Operations (Admission, Billing, Medication)
- Rollback เมื่อเกิด Error ระหว่างทาง
- Log ทุก Error พร้อม Context (Patient HN, User, Action, Timestamp) สำหรับ Audit
- ระบบ Failover สำหรับ Mission-Critical Systems: EMR, CPOE, PACS

---

**Last Updated:** February 24, 2026
