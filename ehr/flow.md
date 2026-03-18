# Electronic Health Record (EHR/EMR) System Flow / Flow ระบบเวชระเบียนอิเล็กทรอนิกส์

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ Electronic Health Record (EHR/EMR) ครอบคลุมกระบวนการสำคัญตั้งแต่การสร้างเวชระเบียนผู้ป่วย การบันทึกข้อมูลทางคลินิก การจัดการยา การรวมผลแล็บ การจัดการอาการแพ้ การส่งต่อผู้ป่วย Patient Portal และการแลกเปลี่ยนข้อมูลตามมาตรฐาน FHIR

---

## 🔄 Core Flows / Flow หลัก

### 1. Patient Record Creation Flow / Flow การสร้างเวชระเบียนผู้ป่วย

```
┌─────────────────┐
│  Patient        │
│  Arrives /      │
│  Registration   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Search         │
│  Existing       │
│  Records        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Found │  │New   │
│      │  │Patient│
└──┬───┘  └──┬───┘
   │         │
   │         ▼
   │    ┌─────────────────┐
   │    │  Collect        │
   │    │  Demographics   │
   │    │  (Name, DOB,    │
   │    │  ID, Address)   │
   │    └────────┬────────┘
   │             │
   │             ▼
   │    ┌─────────────────┐
   │    │  Assign MRN     │
   │    │  (Medical Record│
   │    │  Number)        │
   │    └────────┬────────┘
   │             │
   └──────┬──────┘
          │
          ▼
┌─────────────────┐
│  Verify         │
│  Insurance /    │
│  Coverage       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Collect        │
│  Consent Forms  │
│  (Treatment,    │
│  Privacy)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Record Medical │
│  History        │
│  (Past, Family, │
│  Social)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Record         │
│  Allergies &    │
│  Current Meds   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create         │
│  Encounter      │
│  (Visit Record) │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Patient Arrives / Registration / ผู้ป่วยมาถึง/ลงทะเบียน**
   - ผู้ป่วยมาที่ Counter ลงทะเบียน
   - ตรวจสอบ HN (Hospital Number) หรือบัตรประชาชน
   - Walk-in หรือ นัดหมายล่วงหน้า

2. **Search Existing Records / ค้นหาเวชระเบียนเดิม**
   - ค้นหาด้วย HN, ชื่อ-นามสกุล, เลขบัตรประชาชน
   - ค้นหาด้วย วันเกิด
   - MPI (Master Patient Index) ป้องกัน Duplicate

3. **Collect Demographics / เก็บข้อมูลประชากร** (ผู้ป่วยใหม่)
   - ชื่อ-นามสกุล, วันเกิด, เพศ
   - เลขบัตรประชาชน / Passport
   - ที่อยู่, เบอร์โทร, อีเมล
   - ผู้ติดต่อฉุกเฉิน

4. **Assign MRN / กำหนดหมายเลขเวชระเบียน**
   - สร้าง MRN อัตโนมัติ
   - Link กับ National ID
   - สร้าง Patient Record ในระบบ

5. **Verify Insurance / Coverage / ตรวจสอบสิทธิการรักษา**
   - ตรวจสอบสิทธิ UC (บัตรทอง)
   - ตรวจสอบสิทธิ Social Security (ประกันสังคม)
   - ตรวจสอบประกันสุขภาพเอกชน
   - ตรวจสอบสิทธิข้าราชการ

6. **Collect Consent Forms / เก็บแบบยินยอม**
   - Informed Consent สำหรับการรักษา
   - Privacy Consent (PDPA/HIPAA)
   - Research Consent (ถ้ามี)

7. **Record Medical History / บันทึกประวัติการแพทย์**
   - Past Medical History (โรคประจำตัว)
   - Family History (ประวัติครอบครัว)
   - Social History (สูบบุหรี่, ดื่มแอลกอฮอล์)
   - Surgical History (ประวัติผ่าตัด)

8. **Record Allergies & Current Meds / บันทึกอาการแพ้และยาปัจจุบัน**
   - Drug Allergies (แพ้ยาอะไร, อาการแพ้)
   - Food Allergies
   - Current Medications
   - Severity Level

9. **Create Encounter / สร้าง Encounter**
   - สร้าง Visit Record
   - กำหนด Visit Type (OPD/IPD/ER)
   - Link กับ Doctor/Department

---

### 2. Clinical Documentation Flow / Flow การบันทึกข้อมูลทางคลินิก

```
┌─────────────────┐
│  Patient        │
│  Check-in to    │
│  Clinic         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Vital Signs    │
│  Recording      │
│  (BP, HR, Temp, │
│  SpO2, Weight)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Nurse          │
│  Assessment     │
│  (Chief         │
│  Complaint,     │
│  Triage)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Physician      │
│  Examination    │
│  (SOAP Note)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Order Entry    │
│  (Lab, Imaging, │
│  Medications)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Clinical       │
│  Decision       │
│  Support (CDS)  │
│  Alerts         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Diagnosis      │
│  (ICD-10)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Treatment Plan │
│  & Orders       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Sign & Lock    │
│  Note           │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Patient Check-in to Clinic / ผู้ป่วยเข้าพบแพทย์**
   - เรียกคิว
   - ยืนยันตัวตน
   - เปิด Chart

2. **Vital Signs Recording / บันทึกสัญญาณชีพ**
   - ความดันโลหิต (Blood Pressure)
   - อัตราการเต้นหัวใจ (Heart Rate)
   - อุณหภูมิ (Temperature)
   - ความอิ่มตัวออกซิเจน (SpO2)
   - น้ำหนัก, ส่วนสูง, BMI

3. **Nurse Assessment / การประเมินของพยาบาล**
   - Chief Complaint (อาการสำคัญ)
   - Triage Level (ความเร่งด่วน)
   - Preliminary Assessment

4. **Physician Examination / การตรวจของแพทย์**
   - **S**ubjective: อาการที่ผู้ป่วยบอก
   - **O**bjective: ผลตรวจร่างกาย
   - **A**ssessment: การวินิจฉัยเบื้องต้น
   - **P**lan: แผนการรักษา

5. **Order Entry / การสั่ง**
   - สั่งตรวจ Lab (CPOE - Computerized Physician Order Entry)
   - สั่ง Imaging (X-ray, CT, MRI)
   - สั่งยา (e-Prescribing)
   - สั่ง Consult แผนกอื่น

6. **Clinical Decision Support (CDS) Alerts / ระบบสนับสนุนการตัดสินใจ**
   - แจ้งเตือน Drug-Drug Interaction
   - แจ้งเตือน Drug-Allergy Interaction
   - แจ้งเตือน Duplicate Order
   - แนะนำ Clinical Guidelines

7. **Diagnosis (ICD-10) / การวินิจฉัย**
   - ระบุ ICD-10 Code
   - กำหนด Primary Diagnosis
   - กำหนด Secondary Diagnosis

8. **Treatment Plan & Orders / แผนการรักษาและคำสั่ง**
   - ระบุแผนการรักษา
   - สั่งยา, นัดตรวจ, ส่งต่อ
   - กำหนด Follow-up

9. **Sign & Lock Note / ลงนามและล็อค**
   - แพทย์ลงนาม Digital Signature
   - Lock Note (ป้องกันแก้ไข)
   - บันทึก Audit Trail

---

### 3. Medication Management Flow / Flow การจัดการยา

```
┌─────────────────┐
│  Physician      │
│  e-Prescribes   │
│  Medication     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  CDS Check      │
│  (Allergy,      │
│  Interaction,   │
│  Duplicate)     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Safe  │  │Alert │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Override with Reason / Change Rx
   │
   ▼
┌─────────────────┐
│  Pharmacy       │
│  Receives       │
│  Order          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Pharmacist     │
│  Review &       │
│  Verification   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Approve│ │Query │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Contact Physician
   │
   ▼
┌─────────────────┐
│  Dispensing     │
│  (Pick, Label,  │
│  Barcode Verify)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Administration │
│  (BCMA -        │
│  Barcode Scan)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Document       │
│  in MAR         │
│  (Medication    │
│  Admin Record)  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Physician e-Prescribes / แพทย์สั่งยา**
   - เลือกยาจาก Drug Formulary
   - กำหนด Dose, Route, Frequency
   - กำหนด Duration
   - ระบุ PRN (as needed) ถ้าจำเป็น

2. **CDS Check / ตรวจสอบด้วย CDS**
   - ตรวจสอบ Drug-Allergy
   - ตรวจสอบ Drug-Drug Interaction
   - ตรวจสอบ Duplicate Therapy
   - ตรวจสอบ Dose Range
   - ตรวจสอบ Renal/Hepatic Adjustment

3. **Pharmacy Receives Order / ห้องยารับคำสั่ง**
   - Order ปรากฏใน Pharmacy Queue
   - จัดลำดับตาม Priority (Stat, Routine)

4. **Pharmacist Review & Verification / เภสัชกรตรวจสอบ**
   - ตรวจสอบความเหมาะสม
   - ตรวจสอบ Dosing
   - ตรวจสอบ Insurance Coverage

5. **Dispensing / การจ่ายยา**
   - หยิบยาตามคำสั่ง
   - พิมพ์ Label (ชื่อผู้ป่วย, ยา, วิธีใช้)
   - Scan Barcode ยืนยัน (5 Rights)

6. **Administration (BCMA) / การให้ยา**
   - Scan ข้อมือผู้ป่วย (Patient Barcode)
   - Scan ยา (Medication Barcode)
   - ยืนยัน Right Patient, Right Drug, Right Dose, Right Route, Right Time

7. **Document in MAR / บันทึกใน MAR**
   - บันทึกเวลาที่ให้ยา
   - บันทึก Nurse ที่ให้
   - บันทึก Patient Response (ถ้ามี)

---

### 4. Lab Results Integration Flow / Flow การรวมผลตรวจแล็บ

```
┌─────────────────┐
│  Physician      │
│  Orders Lab     │
│  Test (CPOE)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Order Sent     │
│  to LIS         │
│  (via HL7/FHIR) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Sample         │
│  Collection     │
│  & Labeling     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Lab Processes  │
│  & Analyzes     │
│  Sample         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Results        │
│  Available      │
│  (Sent via HL7) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Display in     │
│  Patient Chart  │
│  (with Normal   │
│  Range)         │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Normal│  │Critical│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Critical Value Alert to Physician
   │
   ▼
┌─────────────────┐
│  Physician      │
│  Reviews &      │
│  Acknowledges   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Physician Orders Lab Test / แพทย์สั่งตรวจแล็บ**
   - สั่งผ่าน CPOE
   - เลือก Test (CBC, BMP, LFT, etc.)
   - กำหนด Priority (Stat/Routine)

2. **Order Sent to LIS / ส่งคำสั่งไปยัง LIS**
   - ส่งผ่าน HL7 v2 หรือ FHIR
   - สร้าง Lab Accession Number
   - พิมพ์ Label สำหรับ Specimen

3. **Sample Collection & Labeling / เก็บและติดฉลากตัวอย่าง**
   - เก็บ Blood/Urine/etc.
   - Scan ข้อมือผู้ป่วย + Label
   - ส่งตัวอย่างไปยัง Lab

4. **Lab Processes & Analyzes / Lab ประมวลผลและวิเคราะห์**
   - เครื่อง Analyzer ประมวลผล
   - Technician ตรวจสอบผล
   - Pathologist ยืนยัน (ถ้าจำเป็น)

5. **Results Available / ผลพร้อม**
   - ส่งผลกลับผ่าน HL7/FHIR
   - บันทึกใน Patient Chart
   - แสดง Normal Range

6. **Display in Patient Chart / แสดงใน Chart ผู้ป่วย**
   - แสดงผลพร้อม Reference Range
   - Highlight ค่าผิดปกติ (High/Low)
   - แสดง Trend Graph

7. **Critical Value Alert / แจ้งเตือนค่าวิกฤต**
   - ส่ง Alert ทันทีเมื่อผลเป็น Critical
   - แพทย์ต้อง Acknowledge ภายในเวลาที่กำหนด
   - บันทึก Read-back

---

### 5. Allergy & Alert Management Flow / Flow การจัดการอาการแพ้และการแจ้งเตือน

```
┌─────────────────┐
│  Record         │
│  Allergy        │
│  Information    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Specify        │
│  Allergen       │
│  (Drug/Food/    │
│  Environmental) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Specify        │
│  Reaction Type  │
│  (Rash/Anaphy-  │
│  laxis/etc.)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Severity   │
│  (Mild/Moderate │
│  /Severe)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Save to        │
│  Allergy List   │
│  (Prominently   │
│  Displayed)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Cross-check    │
│  with Active    │
│  Medications    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Safe  │  │Conflict│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Alert Physician Immediately
   │
   ▼
┌─────────────────┐
│  Propagate to   │
│  All Systems    │
│  (Pharmacy,     │
│  Nursing, Lab)  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Record Allergy Information / บันทึกข้อมูลอาการแพ้**
   - สอบถามผู้ป่วยเกี่ยวกับอาการแพ้
   - ตรวจสอบ Previous Records
   - บันทึก NKA (No Known Allergy) ถ้าไม่มี

2. **Specify Allergen / ระบุสารก่อภูมิแพ้**
   - Drug Allergy (เช่น Penicillin, Sulfa)
   - Food Allergy (เช่น Seafood, Nuts)
   - Environmental (เช่น Latex)
   - เลือกจาก Standard Drug Database

3. **Specify Reaction Type / ระบุประเภทปฏิกิริยา**
   - Rash (ผื่น)
   - Anaphylaxis (ช็อก)
   - Angioedema (บวม)
   - GI Symptoms (คลื่นไส้, อาเจียน)

4. **Set Severity / กำหนดความรุนแรง**
   - Mild: ผื่นเล็กน้อย
   - Moderate: ผื่นทั่วตัว, บวม
   - Severe: Anaphylaxis, ช็อก

5. **Save to Allergy List / บันทึกในรายการแพ้**
   - แสดง Banner ด้านบนของ Chart
   - แสดงสีแดงเตือน
   - ติด Allergy Band (IPD)

6. **Cross-check with Active Medications / ตรวจสอบกับยาที่ใช้อยู่**
   - เปรียบเทียบ Allergy กับ Current Medications
   - ตรวจสอบ Cross-reactivity
   - แจ้งเตือนทันทีถ้ามี Conflict

7. **Propagate to All Systems / กระจายไปทุกระบบ**
   - Pharmacy System (ป้องกันจ่ายยาที่แพ้)
   - Nursing System (แจ้งเตือนพยาบาล)
   - Lab System (แจ้งเตือน Contrast Allergy)
   - All Future Encounters

---

### 6. Referral Flow / Flow การส่งต่อผู้ป่วย

```
┌─────────────────┐
│  Referring      │
│  Physician      │
│  Initiates      │
│  Referral       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select         │
│  Receiving      │
│  Specialist /   │
│  Facility       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Attach         │
│  Clinical       │
│  Summary &      │
│  Records        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check          │
│  Insurance      │
│  Authorization  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Approved│ │Denied│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Appeal / Alternative
   │
   ▼
┌─────────────────┐
│  Send Referral  │
│  (e-Referral /  │
│  FHIR)          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Receiving      │
│  Provider       │
│  Accepts        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Schedule       │
│  Appointment    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Receive        │
│  Consultation   │
│  Report         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Referring Physician Initiates / แพทย์ส่งต่อเริ่มกระบวนการ**
   - ระบุเหตุผลในการส่งต่อ
   - ระบุ Urgency (Routine/Urgent/Emergent)

2. **Select Receiving Specialist / Facility / เลือกแพทย์/สถานพยาบาลที่รับ**
   - เลือกแพทย์เฉพาะทาง
   - เลือกโรงพยาบาลที่รับส่งต่อ
   - ตรวจสอบ Provider Directory

3. **Attach Clinical Summary & Records / แนบข้อมูลทางคลินิก**
   - สร้าง Clinical Summary (CCD/CDA)
   - แนบผล Lab, Imaging
   - แนบ Medication List, Allergy List

4. **Check Insurance Authorization / ตรวจสอบสิทธิ**
   - ตรวจสอบว่าต้อง Pre-authorization หรือไม่
   - ส่งขอ Authorization
   - รอ Approval

5. **Send Referral / ส่งใบส่งต่อ**
   - ส่งผ่าน e-Referral System
   - ส่งผ่าน FHIR API (ถ้าเป็น Inter-hospital)
   - แจ้งผู้ป่วย

6. **Receiving Provider Accepts / ผู้รับส่งต่อตอบรับ**
   - ตรวจสอบ Referral
   - ตอบรับ / ขอข้อมูลเพิ่ม
   - Reject พร้อมเหตุผล (ถ้า)

7. **Schedule Appointment / นัดหมาย**
   - นัดหมายกับ Specialist
   - แจ้งผู้ป่วยวันเวลา

8. **Receive Consultation Report / รับรายงาน Consult**
   - Specialist ส่ง Consultation Report กลับ
   - บันทึกใน Chart ของ Referring Physician
   - Close Referral

---

### 7. Patient Portal Flow / Flow พอร์ทัลผู้ป่วย

```
┌─────────────────┐
│  Patient        │
│  Registers /    │
│  Logs in        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Identity       │
│  Verification   │
│  (MFA)          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  View Medical   │
│  Records        │
│  (Labs, Notes,  │
│  Medications)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Request        │
│  Appointment    │
│  / Refill       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Secure         │
│  Messaging      │
│  with Provider  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  View & Pay     │
│  Bills          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Download       │
│  Health         │
│  Summary        │
│  (CCD/Blue      │
│  Button)        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Patient Registers / Logs in / ผู้ป่วยลงทะเบียน/เข้าสู่ระบบ**
   - ลงทะเบียนด้วย Email / Phone
   - Verify ตัวตนกับ MRN
   - Login ด้วย MFA (2-Factor)

2. **Identity Verification / ยืนยันตัวตน**
   - OTP via SMS/Email
   - Biometric (Face ID / Fingerprint)
   - Security Questions

3. **View Medical Records / ดูเวชระเบียน**
   - ดูผล Lab (พร้อม Normal Range)
   - ดู Clinical Notes
   - ดู Medication List
   - ดู Immunization Records

4. **Request Appointment / Refill / ขอนัดหมาย/ขอยาเติม**
   - เลือกแผนก/แพทย์
   - เลือกวันเวลา
   - ขอ Refill ยาที่ใช้ประจำ

5. **Secure Messaging / ส่งข้อความปลอดภัย**
   - ส่งข้อความถึงแพทย์/พยาบาล
   - แนบรูป/เอกสาร
   - Encrypted Communication

6. **View & Pay Bills / ดูและชำระค่ารักษา**
   - ดู Statement / Invoice
   - ชำระออนไลน์
   - ดู Insurance Claim Status

7. **Download Health Summary / ดาวน์โหลดสรุปสุขภาพ**
   - ดาวน์โหลด CCD (Continuity of Care Document)
   - ดาวน์โหลด Blue Button (ข้อมูลทั้งหมด)
   - Export เป็น PDF / FHIR Bundle

---

### 8. Data Exchange (FHIR) Flow / Flow การแลกเปลี่ยนข้อมูล (FHIR)

```
┌─────────────────┐
│  External       │
│  System         │
│  Requests Data  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Authentication │
│  (OAuth 2.0 /   │
│  SMART on FHIR) │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Auth  │  │Denied│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Return 401 Unauthorized
   │
   ▼
┌─────────────────┐
│  Check Patient  │
│  Consent        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Granted│ │Denied│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Return 403 Forbidden
   │
   ▼
┌─────────────────┐
│  Query FHIR     │
│  Resources      │
│  (Patient,      │
│  Observation,   │
│  Condition)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Transform &    │
│  Return         │
│  FHIR Bundle    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Audit Log      │
│  (Who accessed  │
│  what, when)    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **External System Requests Data / ระบบภายนอกขอข้อมูล**
   - Health Information Exchange (HIE) ขอข้อมูล
   - โรงพยาบาลอื่นขอข้อมูลผู้ป่วย
   - Third-party App (ผ่าน Patient Consent)

2. **Authentication / การยืนยันตัวตน**
   - OAuth 2.0 Authentication
   - SMART on FHIR Launch
   - ตรวจสอบ Client Credentials

3. **Check Patient Consent / ตรวจสอบความยินยอม**
   - ตรวจสอบ Consent Record
   - ตรวจสอบ Scope of Access
   - ตรวจสอบ Data Sharing Policy

4. **Query FHIR Resources / Query ข้อมูล FHIR**
   - Patient Resource (ข้อมูลผู้ป่วย)
   - Observation (ผล Lab, Vital Signs)
   - Condition (โรค/การวินิจฉัย)
   - MedicationRequest (ยา)
   - AllergyIntolerance (อาการแพ้)

5. **Transform & Return FHIR Bundle / แปลงและส่ง FHIR Bundle**
   - สร้าง FHIR Bundle (JSON/XML)
   - Apply Data Masking (ถ้าจำเป็น)
   - ส่ง Response

6. **Audit Log / บันทึก Audit**
   - บันทึก Who accessed What
   - บันทึก When, From Where
   - เก็บสำหรับ Compliance Audit

---

## 📝 Notes / หมายเหตุ

### HL7 / FHIR Standards / มาตรฐาน HL7 / FHIR

- **HL7 v2**: Messaging standard สำหรับ Lab, Pharmacy (ADT, ORM, ORU)
- **HL7 v3 / CDA**: Clinical Document Architecture
- **FHIR (R4/R5)**: RESTful API-based, Modern standard
- **SMART on FHIR**: Authorization framework สำหรับ EHR Apps

### HIPAA / PDPA Compliance / การปฏิบัติตาม HIPAA/PDPA

- PHI (Protected Health Information) ต้องเข้ารหัส
- Minimum Necessary Rule: เข้าถึงเท่าที่จำเป็น
- Audit Trail บันทึกทุกการเข้าถึง
- Breach Notification ภายใน 72 ชั่วโมง
- Data Retention ตามกฎหมาย (10 ปี+)

### Clinical Decision Support (CDS) / ระบบสนับสนุนการตัดสินใจทางคลินิก

- Drug-Drug Interaction Check
- Drug-Allergy Check
- Dose Range Check
- Preventive Care Reminders
- Clinical Guidelines Integration
- Sepsis / Deterioration Alerts

### Interoperability / การทำงานร่วมกัน

- **HIE**: Health Information Exchange (ระดับชาติ)
- **IHE Profiles**: XDS, PIX, PDQ
- **Terminology**: SNOMED CT, LOINC, ICD-10, RxNorm
- **Document**: CCD, C-CDA

---

**Last Updated:** February 24, 2026
