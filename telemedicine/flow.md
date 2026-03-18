# Telemedicine System Flow / Flow ระบบการแพทย์ทางไกล

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ Telemedicine ครอบคลุมกระบวนการสำคัญตั้งแต่การลงทะเบียนผู้ป่วย การนัดหมาย การปรึกษาแพทย์ผ่านวิดีโอ การสั่งยาอิเล็กทรอนิกส์ การติดตามผล การชำระเงิน/ประกัน การเชื่อมต่อเวชระเบียน และการติดตามสุขภาพระยะไกล

---

## 🔄 Core Flows / Flow หลัก

### 1. Patient Registration Flow / Flow การลงทะเบียนผู้ป่วย

```
┌─────────────────┐
│  Patient        │
│  Downloads App  │
│  / Visits Portal│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Account │
│  (Email/Phone/  │
│  Social Login)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Identity       │
│  Verification   │
│  (ID Card /     │
│  Selfie Match)  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Verified│ │Failed│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Manual Review / Re-upload
   │
   ▼
┌─────────────────┐
│  Complete       │
│  Health Profile │
│  (History,      │
│  Allergies,     │
│  Medications)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Insurance /    │
│  Payment Setup  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Consent        │
│  (Telehealth,   │
│  Privacy, PDPA) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Account        │
│  Activated      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Patient Downloads App / Visits Portal / ผู้ป่วยดาวน์โหลด App**
   - ดาวน์โหลด App (iOS/Android)
   - เข้า Web Portal
   - เลือกภาษา

2. **Create Account / สร้างบัญชี**
   - ลงทะเบียนด้วย Email หรือ Phone
   - ตั้งรหัสผ่าน
   - OTP Verification

3. **Identity Verification / ยืนยันตัวตน**
   - ถ่ายรูปบัตรประชาชน/หนังสือเดินทาง
   - ถ่ายรูป Selfie สำหรับ Face Match
   - OCR + AI Face Matching
   - ตรวจสอบ Liveness Detection

4. **Complete Health Profile / กรอกข้อมูลสุขภาพ**
   - ประวัติการแพทย์ (โรคประจำตัว)
   - อาการแพ้
   - ยาที่ใช้ปัจจุบัน
   - ประวัติครอบครัว

5. **Insurance / Payment Setup / ตั้งค่าประกัน/การชำระเงิน**
   - เพิ่มข้อมูลประกันสุขภาพ
   - เพิ่มบัตรเครดิต/เดบิต
   - เลือกสิทธิการรักษา (UC/SSS/Private)

6. **Consent / แบบยินยอม**
   - Telehealth Consent (ยินยอมรักษาทางไกล)
   - Privacy Consent (PDPA/HIPAA)
   - Terms of Service

7. **Account Activated / บัญชีเปิดใช้งาน**
   - พร้อมนัดหมาย
   - ส่ง Welcome Message

---

### 2. Appointment Scheduling Flow / Flow การนัดหมาย

```
┌─────────────────┐
│  Patient        │
│  Selects        │
│  Specialty /    │
│  Symptom        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Symptom        │
│  Checker        │
│  (AI Triage)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Recommend      │
│  Specialist     │
│  Type           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Browse         │
│  Available      │
│  Doctors        │
│  (Profile,      │
│  Rating, Price) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Doctor  │
│  & Time Slot    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Pre-visit      │
│  Questionnaire  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Confirm &      │
│  Pay Deposit    │
│  (if required)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send           │
│  Confirmation   │
│  & Reminder     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Patient Selects Specialty / Symptom / ผู้ป่วยเลือกแผนก/อาการ**
   - เลือกแผนก (อายุรกรรม, ผิวหนัง, จิตเวช)
   - หรือเลือกจากอาการ (ปวดหัว, ไข้, ผื่น)
   - เลือก Visit Type (Scheduled/Walk-in/Urgent)

2. **Symptom Checker (AI Triage) / ตรวจสอบอาการ AI**
   - ถามคำถามเพิ่มเติมเกี่ยวกับอาการ
   - AI ประเมิน Urgency Level
   - แนะนำแพทย์เฉพาะทาง
   - แนะนำ ER ถ้าอาการฉุกเฉิน

3. **Recommend Specialist Type / แนะนำแพทย์เฉพาะทาง**
   - แสดงแผนกที่เหมาะสม
   - แสดง Estimated Wait Time

4. **Browse Available Doctors / ค้นหาแพทย์ว่าง**
   - แสดงรายชื่อแพทย์
   - แสดง Profile (ความเชี่ยวชาญ, ประสบการณ์)
   - แสดง Rating & Reviews
   - แสดงราคาค่าปรึกษา

5. **Select Doctor & Time Slot / เลือกแพทย์และเวลา**
   - เลือกแพทย์
   - เลือกวันเวลาจาก Available Slots
   - เลือก Consultation Duration (15/30/45 min)

6. **Pre-visit Questionnaire / แบบสอบถามก่อนพบแพทย์**
   - กรอกอาการปัจจุบัน
   - อัปโหลดรูปภาพ (เช่น ผื่น, บาดแผล)
   - อัปโหลดผล Lab/Imaging ก่อนหน้า

7. **Confirm & Pay Deposit / ยืนยันและชำระมัดจำ**
   - ยืนยันนัดหมาย
   - ชำระค่ามัดจำ (ถ้ามี)
   - เลือกวิธีชำระเงิน

8. **Send Confirmation & Reminder / ส่งการยืนยันและเตือน**
   - ส่ง Email/SMS ยืนยัน
   - ส่ง Calendar Invite
   - ส่ง Reminder ก่อน 1 ชม. / 15 นาที

---

### 3. Video Consultation Flow / Flow การปรึกษาแพทย์ผ่านวิดีโอ

```
┌─────────────────┐
│  Virtual        │
│  Waiting Room   │
│  (Patient &     │
│  Doctor Join)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  System Check   │
│  (Camera, Mic,  │
│  Network)       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Ready │  │Issue │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Troubleshoot / Switch to Audio
   │
   ▼
┌─────────────────┐
│  Start Video    │
│  Consultation   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Clinical       │
│  Assessment     │
│  (History,      │
│  Visual Exam)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Screen Share   │
│  (Lab Results,  │
│  Images)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Diagnosis &    │
│  Treatment Plan │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  e-Prescription │
│  & Orders       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  End            │
│  Consultation   │
│  & Generate     │
│  Summary        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Virtual Waiting Room / ห้องรอเสมือน**
   - ผู้ป่วยเข้า Waiting Room ก่อนเวลา
   - แพทย์เข้า Room
   - แสดงเวลารออยู่ (ถ้าแพทย์ยังไม่พร้อม)
   - สามารถ Chat กับ Assistant ระหว่างรอ

2. **System Check / ตรวจสอบระบบ**
   - ตรวจสอบ Camera
   - ตรวจสอบ Microphone
   - ตรวจสอบ Network Bandwidth (≥1 Mbps)
   - ทดสอบ Audio/Video

3. **Start Video Consultation / เริ่มการปรึกษา**
   - เชื่อมต่อ WebRTC Video Call
   - End-to-End Encryption
   - บันทึก Session (ถ้าได้รับอนุญาต)

4. **Clinical Assessment / การประเมินทางคลินิก**
   - ซักประวัติอาการ
   - ตรวจดู Visual (ผิวหนัง, ช่องปาก)
   - ให้ผู้ป่วยทำ Self-assessment (วัดอุณหภูมิ, ชีพจร)
   - ใช้ Connected Devices (Stethoscope, Otoscope)

5. **Screen Share / แชร์หน้าจอ**
   - แพทย์แสดงผล Lab/Imaging
   - แสดงข้อมูลความรู้ให้ผู้ป่วย
   - ผู้ป่วยแชร์รูปภาพอาการ

6. **Diagnosis & Treatment Plan / วินิจฉัยและแผนรักษา**
   - แพทย์วินิจฉัย (ICD-10)
   - กำหนดแผนการรักษา
   - อธิบายให้ผู้ป่วยเข้าใจ

7. **Generate e-Prescription & Orders / สร้างใบสั่งยาอิเล็กทรอนิกส์**
   - สั่งยาผ่าน e-Prescribing
   - สั่งตรวจ Lab (ไปเจาะที่ Lab ใกล้บ้าน)
   - ส่งต่อแพทย์เฉพาะทาง (ถ้าจำเป็น)

8. **End Consultation & Generate Summary / จบการปรึกษา**
   - สรุป Visit Summary
   - ส่ง After-Visit Summary ให้ผู้ป่วย
   - บันทึก Clinical Note

---

### 4. E-Prescription Flow / Flow การสั่งยาอิเล็กทรอนิกส์

```
┌─────────────────┐
│  Doctor         │
│  Prescribes     │
│  Medication     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Drug           │
│  Interaction    │
│  Check          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Digital        │
│  Signature      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Patient        │
│  Selects        │
│  Pharmacy       │
│  (Nearby/       │
│  Delivery)      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pickup│  │Home  │
│      │  │Delivery│
└──┬───┘  └──┬───┘
   │         │
   │         ▼
   │    ┌─────────────────┐
   │    │  Arrange        │
   │    │  Medication     │
   │    │  Delivery       │
   │    └────────┬────────┘
   │             │
   └──────┬──────┘
          │
          ▼
┌─────────────────┐
│  Pharmacy       │
│  Receives &     │
│  Dispenses      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Patient        │
│  Receives       │
│  Medication     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Doctor Prescribes Medication / แพทย์สั่งยา**
   - เลือกยาจาก Formulary
   - กำหนด Dose, Frequency, Duration
   - เพิ่ม Special Instructions

2. **Drug Interaction Check / ตรวจสอบปฏิกิริยายา**
   - ตรวจสอบ Drug-Drug Interaction
   - ตรวจสอบ Drug-Allergy
   - ตรวจสอบ Dose Range

3. **Digital Signature / ลงนามดิจิทัล**
   - แพทย์ลงนาม Digital Signature
   - สร้าง e-Prescription Document
   - ตรวจสอบ Medical License

4. **Patient Selects Pharmacy / ผู้ป่วยเลือกร้านยา**
   - แสดงร้านยาใกล้บ้าน (Map-based)
   - เลือก Pickup หรือ Home Delivery
   - แสดง Estimated Price & Wait Time

5. **Pharmacy Receives & Dispenses / ร้านยารับและจ่ายยา**
   - ร้านยารับ e-Prescription
   - เภสัชกรตรวจสอบ
   - จ่ายยาตามใบสั่ง

6. **Patient Receives Medication / ผู้ป่วยรับยา**
   - รับยาที่ร้าน หรือ จัดส่งถึงบ้าน
   - เภสัชกรให้คำปรึกษา (Video/Phone ถ้า Delivery)
   - ยืนยันการรับยา

---

### 5. Follow-up Flow / Flow การติดตามผล

```
┌─────────────────┐
│  Post-visit     │
│  Auto Schedule  │
│  Follow-up      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send           │
│  Follow-up      │
│  Questionnaire  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Patient        │
│  Reports        │
│  Symptoms /     │
│  Progress       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  AI Analyze     │
│  Response       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Improving│ │Worse│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Escalate to Doctor
   │                └──► Schedule Urgent Visit
   │
   ▼
┌─────────────────┐
│  Continue       │
│  Monitoring     │
│  or Close Case  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Post-visit Auto Schedule / นัด Follow-up อัตโนมัติ**
   - ตั้ง Follow-up ตามแผนแพทย์
   - กำหนด Follow-up Date
   - ส่ง Reminder

2. **Send Follow-up Questionnaire / ส่งแบบสอบถามติดตาม**
   - ส่ง Symptom Check (วันที่ 3, 7, 14)
   - ถามเกี่ยวกับอาการ
   - ถามเกี่ยวกับ Side Effects ของยา

3. **Patient Reports Symptoms / ผู้ป่วยรายงานอาการ**
   - กรอกแบบสอบถาม
   - Upload รูปภาพ (ถ้าจำเป็น)
   - บันทึก Vital Signs (จาก Wearable)

4. **AI Analyze Response / AI วิเคราะห์คำตอบ**
   - ประเมิน Improvement/Deterioration
   - เปรียบเทียบกับ Baseline
   - Flag Concerning Responses

5. **Continue Monitoring or Close / ติดตามต่อหรือปิด Case**
   - ถ้าดีขึ้น: ส่ง Congratulations, ปิด Case
   - ถ้าแย่ลง: แจ้งแพทย์, นัด Urgent Visit
   - ถ้าเหมือนเดิม: ติดตามต่อ

---

### 6. Payment & Insurance Flow / Flow การชำระเงินและประกัน

```
┌─────────────────┐
│  Consultation   │
│  Completed      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Invoice        │
│  (Consult Fee   │
│  + Rx + Lab)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check          │
│  Insurance      │
│  Coverage       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Covered│ │Not   │
│       │ │Covered│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Full Self-pay
   │
   ▼
┌─────────────────┐
│  Submit Claim   │
│  to Insurance   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Collect        │
│  Co-pay /       │
│  Self-pay       │
│  from Patient   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Process        │
│  Payment        │
│  (Card/QR/      │
│  Transfer)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Issue Receipt  │
│  & Tax Invoice  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Consultation Completed / การปรึกษาเสร็จสิ้น**
   - แพทย์ปิด Encounter
   - ระบบคำนวณค่าใช้จ่าย

2. **Generate Invoice / สร้างใบแจ้งหนี้**
   - ค่าปรึกษาแพทย์
   - ค่ายา (ถ้าสั่ง)
   - ค่า Lab/Imaging (ถ้าสั่ง)
   - ค่าจัดส่งยา (ถ้ามี)

3. **Check Insurance Coverage / ตรวจสอบสิทธิ**
   - ตรวจสอบว่า Teleconsultation Covered หรือไม่
   - คำนวณ Co-pay
   - ตรวจสอบ Benefit Limit

4. **Submit Claim to Insurance / ส่งเบิกประกัน**
   - ส่ง Claim อัตโนมัติ
   - แนบ Clinical Summary
   - รอ Adjudication

5. **Collect Payment from Patient / เก็บเงินจากผู้ป่วย**
   - แจ้งจำนวนเงิน (Co-pay/Self-pay)
   - แสดง Payment Options

6. **Process Payment / ประมวลผลการชำระเงิน**
   - ตัดบัตรเครดิต/เดบิต
   - QR Payment (PromptPay)
   - Bank Transfer
   - E-wallet

7. **Issue Receipt & Tax Invoice / ออกใบเสร็จ**
   - ส่ง e-Receipt
   - ส่ง Tax Invoice (ถ้าขอ)
   - พร้อมสำหรับ Reimbursement

---

### 7. Medical Record Integration Flow / Flow การเชื่อมต่อเวชระเบียน

```
┌─────────────────┐
│  Teleconsult    │
│  Note Created   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Structure Data │
│  (FHIR          │
│  Resources)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Sync to        │
│  Hospital EHR   │
│  (if patient    │
│  has record)    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Linked│  │No EHR│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Store in Telehealth EHR
   │
   ▼
┌─────────────────┐
│  Update Patient │
│  Health Record  │
│  (Encounter,    │
│  Meds, Dx)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Share with     │
│  Other          │
│  Providers      │
│  (via HIE/FHIR) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Patient Access │
│  via Portal     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Teleconsult Note Created / สร้าง Note จากการปรึกษา**
   - SOAP Note จากแพทย์
   - Diagnosis (ICD-10)
   - Medications Prescribed
   - Follow-up Plan

2. **Structure Data (FHIR Resources) / จัดโครงสร้างข้อมูล**
   - สร้าง FHIR Encounter Resource
   - สร้าง FHIR Condition Resource
   - สร้าง FHIR MedicationRequest
   - สร้าง FHIR DocumentReference

3. **Sync to Hospital EHR / Sync กับ EHR โรงพยาบาล**
   - ส่งข้อมูลผ่าน FHIR API
   - ส่งผ่าน HL7 v2 (ถ้า Legacy)
   - อัปเดต Patient Chart

4. **Update Patient Health Record / อัปเดตเวชระเบียน**
   - เพิ่ม Encounter Record
   - อัปเดต Medication List
   - อัปเดต Problem List

5. **Share with Other Providers / แชร์กับแพทย์อื่น**
   - ส่งผ่าน HIE (Health Information Exchange)
   - ส่ง CCD/C-CDA
   - Consent-based Sharing

6. **Patient Access via Portal / ผู้ป่วยเข้าถึงผ่าน Portal**
   - ดู Visit Summary
   - ดู Medications
   - ดาวน์โหลด Records

---

### 8. Remote Monitoring Flow / Flow การติดตามสุขภาพระยะไกล

```
┌─────────────────┐
│  Patient        │
│  Enrolls in     │
│  RPM Program    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Configure      │
│  Devices        │
│  (BP Monitor,   │
│  Glucometer,    │
│  SpO2, Scale)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Patient Takes  │
│  Measurements   │
│  (Daily/Weekly) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Data           │
│  Transmitted    │
│  to Platform    │
│  (BLE/WiFi)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  AI Analyzes    │
│  Trends &       │
│  Thresholds     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Normal│  │Alert │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Notify Care Team
   │                └──► Schedule Intervention
   │
   ▼
┌─────────────────┐
│  Provider       │
│  Reviews        │
│  Dashboard      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Adjust         │
│  Treatment Plan │
│  (if needed)    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Patient Enrolls in RPM Program / ผู้ป่วยลงทะเบียน RPM**
   - แพทย์สั่ง Remote Patient Monitoring
   - ผู้ป่วยยินยอม
   - กำหนด Monitoring Parameters

2. **Configure Devices / ตั้งค่าอุปกรณ์**
   - Pair อุปกรณ์ (Blood Pressure, Glucose, SpO2, Scale)
   - ตั้งค่า Bluetooth/WiFi Connection
   - ทดสอบการส่งข้อมูล

3. **Patient Takes Measurements / ผู้ป่วยวัดค่า**
   - วัดตามตาราง (เช่น BP วันละ 2 ครั้ง)
   - ส่ง Reminder ถ้าลืม
   - Manual Entry (ถ้าอุปกรณ์ไม่ Auto-sync)

4. **Data Transmitted to Platform / ส่งข้อมูลไปยังแพลตฟอร์ม**
   - ส่งผ่าน Bluetooth Low Energy (BLE)
   - ส่งผ่าน WiFi
   - ใช้ FHIR Observation Resources

5. **AI Analyzes Trends & Thresholds / AI วิเคราะห์แนวโน้มและเกณฑ์**
   - ตรวจจับ Abnormal Readings
   - วิเคราะห์ Trend (Getting Better/Worse)
   - ตรวจจับ Missing Readings

6. **Notify Care Team / แจ้งทีมดูแล** (ถ้ามี Alert)
   - ส่ง Alert ไปยังแพทย์/พยาบาล
   - ระบุ Severity Level
   - แนะนำ Action

7. **Provider Reviews Dashboard / แพทย์ตรวจสอบ Dashboard**
   - ดูภาพรวมผู้ป่วยทั้งหมด
   - ดู Individual Patient Trends
   - Review Alerts & Actions

8. **Adjust Treatment Plan / ปรับแผนการรักษา**
   - ปรับยา (เช่น เพิ่ม/ลด BP Med)
   - นัด Teleconsult
   - ส่งต่อ ER (ถ้าจำเป็น)

---

## 📝 Notes / หมายเหตุ

### WebRTC / เทคโนโลยีวิดีโอ

- ใช้ WebRTC สำหรับ Real-time Video/Audio
- End-to-End Encryption (SRTP/DTLS)
- Adaptive Bitrate สำหรับ Network ไม่เสถียร
- Fallback: Audio-only ถ้า Bandwidth ต่ำ
- TURN/STUN Servers สำหรับ NAT Traversal

### HIPAA / PDPA Compliance / การปฏิบัติตามกฎระเบียบ

- Video Session ต้อง Encrypted
- ห้ามใช้ Consumer Video Apps (Zoom Free, LINE) ถ้าไม่ Compliant
- Audit Log ทุก Session
- Patient Consent ก่อนทุกครั้ง
- Data Retention ตามกฎหมาย

### Licensing / ใบอนุญาตประกอบวิชาชีพ

- แพทย์ต้องมีใบอนุญาตในรัฐ/จังหวัดที่ผู้ป่วยอยู่
- Cross-state/Province Licensing Requirements
- Prescribing Restrictions สำหรับ Telemedicine
- Standard of Care เดียวกับ In-person Visit

### Integration Points / จุดเชื่อมต่อ

- **EHR/EMR**: FHIR API, HL7 v2
- **Pharmacy**: e-Prescription (NCPDP SCRIPT)
- **Lab**: HL7 ORM/ORU
- **Insurance**: EDI 837/835, Real-time Eligibility
- **Wearable Devices**: Bluetooth, Apple HealthKit, Google Fit
- **Payment Gateway**: Stripe, Omise, 2C2P

---

**Last Updated:** February 24, 2026
