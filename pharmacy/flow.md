# Pharmacy Management System Flow / Flow ระบบจัดการร้านยา/เภสัชกรรม

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ Pharmacy Management ครอบคลุมกระบวนการสำคัญตั้งแต่การรับใบสั่งยา การตรวจสอบปฏิกิริยาระหว่างยา การจ่ายยา การจัดการสินค้าคงคลัง การจัดการยาควบคุม การให้คำปรึกษาผู้ป่วย การเบิกประกัน และการผสมยา

---

## 🔄 Core Flows / Flow หลัก

### 1. Prescription Receipt Flow / Flow การรับใบสั่งยา

```
┌─────────────────┐
│  Receive        │
│  Prescription   │
│  (e-Rx/Paper/   │
│  Phone)         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify         │
│  Prescription   │
│  Authenticity   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Contact Prescriber
   │
   ▼
┌─────────────────┐
│  Patient        │
│  Identification │
│  & Profile      │
│  Lookup         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Enter / Scan   │
│  Prescription   │
│  into System    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Insurance /    │
│  Coverage       │
│  Verification   │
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
   │         └──► Notify Patient / Suggest Alternative
   │
   ▼
┌─────────────────┐
│  Queue for      │
│  Pharmacist     │
│  Review         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Receive Prescription / รับใบสั่งยา**
   - e-Prescription (จาก EHR ผ่าน FHIR/HL7)
   - กระดาษ (Scan เข้าระบบ)
   - โทรศัพท์ (Phone Order จากแพทย์)
   - Walk-in (ลูกค้ามาด้วยใบสั่ง)

2. **Verify Prescription Authenticity / ตรวจสอบความถูกต้อง**
   - ตรวจสอบ Prescriber License
   - ตรวจสอบ Signature / Digital Signature
   - ตรวจสอบ Prescription Date (ยังไม่หมดอายุ)
   - ตรวจสอบ Prescription สำหรับ Controlled Substance

3. **Patient Identification & Profile Lookup / ระบุตัวตนและค้นหาข้อมูลผู้ป่วย**
   - ค้นหาด้วย ชื่อ, วันเกิด, เบอร์โทร
   - ดึง Patient Profile (Allergy, Med History)
   - สร้าง Profile ใหม่ (ถ้าเป็นผู้ป่วยใหม่)

4. **Enter / Scan Prescription / กรอก/สแกนใบสั่งยา**
   - บันทึก Drug, Dose, Frequency, Duration
   - Scan Barcode (ถ้าเป็น e-Rx)
   - OCR สำหรับใบสั่งกระดาษ

5. **Insurance / Coverage Verification / ตรวจสอบสิทธิ/ประกัน**
   - ส่ง Eligibility Check (EDI 270/271)
   - ตรวจสอบ Formulary Coverage
   - ตรวจสอบ Co-pay Amount
   - ตรวจสอบ Prior Authorization Requirement

6. **Queue for Pharmacist Review / เข้าคิวเภสัชกรตรวจสอบ**
   - จัดลำดับตาม Priority
   - แจ้ง Estimated Wait Time ให้ผู้ป่วย

---

### 2. Drug Interaction Check Flow / Flow การตรวจสอบปฏิกิริยาระหว่างยา

```
┌─────────────────┐
│  Prescription   │
│  Entered        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Pull Patient   │
│  Medication     │
│  Profile        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Drug-Drug      │
│  Interaction    │
│  Check          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Drug-Allergy   │
│  Check          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Drug-Disease   │
│  Contraindica-  │
│  tion Check     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Dose Range     │
│  Verification   │
│  (Age/Weight/   │
│  Renal)         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Duplicate      │
│  Therapy Check  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│No    │  │Alert │
│Issues│  │Found │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Pharmacist Intervention
   │                └──► Contact Prescriber
   │
   ▼
┌─────────────────┐
│  Approve for    │
│  Dispensing     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Prescription Entered / บันทึกใบสั่งยา**
   - ข้อมูลยาเข้าสู่ระบบ DUR (Drug Utilization Review)

2. **Pull Patient Medication Profile / ดึงข้อมูลยาของผู้ป่วย**
   - ยาที่ใช้ปัจจุบัน (Active Medications)
   - ยาจากทุกร้านยา/โรงพยาบาล (ถ้ามี PDMP)
   - OTC / Herbal Supplements

3. **Drug-Drug Interaction Check / ตรวจสอบปฏิกิริยาระหว่างยา**
   - ตรวจสอบ Major Interactions (ห้ามใช้ร่วม)
   - ตรวจสอบ Moderate Interactions (ระวัง)
   - ตรวจสอบ Minor Interactions (แจ้งเตือน)
   - ใช้ Drug Database (First Databank, Medi-Span)

4. **Drug-Allergy Check / ตรวจสอบอาการแพ้ยา**
   - เทียบกับ Allergy List ของผู้ป่วย
   - ตรวจสอบ Cross-reactivity (เช่น Penicillin-Cephalosporin)

5. **Drug-Disease Contraindication Check / ตรวจสอบข้อห้ามใช้**
   - เทียบกับ Disease List (เช่น ห้าม NSAIDs ในผู้ป่วยไต)
   - ตรวจสอบ Pregnancy Category

6. **Dose Range Verification / ตรวจสอบขนาดยา**
   - ตรวจสอบ Max Single Dose
   - ตรวจสอบ Max Daily Dose
   - ปรับขนาดตาม Age, Weight, Renal Function (CrCl)

7. **Duplicate Therapy Check / ตรวจสอบยาซ้ำซ้อน**
   - ตรวจสอบ Same Drug (Duplicate)
   - ตรวจสอบ Same Class (Therapeutic Duplication)

8. **Approve for Dispensing / อนุมัติจ่ายยา**
   - เภสัชกร Sign off
   - ส่งเข้าสู่ขั้นตอน Dispensing

---

### 3. Dispensing Flow / Flow การจ่ายยา

```
┌─────────────────┐
│  Pharmacist     │
│  Approved       │
│  Prescription   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Pick           │
│  Medication     │
│  from Shelf     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Scan Barcode   │
│  to Verify      │
│  (Drug, Strength│
│  , NDC)         │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Match │  │Mismatch│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Alert & Re-pick
   │
   ▼
┌─────────────────┐
│  Count /        │
│  Measure        │
│  Quantity       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Print Label    │
│  (Patient Name, │
│  Drug, Dose,    │
│  Instructions)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Final          │
│  Verification   │
│  by Pharmacist  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Bag &          │
│  Stage for      │
│  Pickup         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Patient        │
│  Pickup &       │
│  Counseling     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Pharmacist Approved Prescription / เภสัชกรอนุมัติใบสั่ง**
   - ใบสั่งยาพร้อมจ่าย
   - แสดงใน Dispensing Queue

2. **Pick Medication from Shelf / หยิบยาจากชั้น**
   - ระบบแจ้ง Bin Location
   - หยิบยาตาม NDC Code
   - ตรวจสอบวันหมดอายุ

3. **Scan Barcode to Verify / สแกนบาร์โค้ดยืนยัน**
   - Scan บาร์โค้ดยา
   - เปรียบเทียบกับ Prescription
   - ตรวจสอบ Drug Name, Strength, Form

4. **Count / Measure Quantity / นับ/ตวงปริมาณ**
   - นับเม็ดยา (Tablet Counter)
   - ตวงยาน้ำ (ถ้าเป็น Liquid)
   - บันทึก Lot Number

5. **Print Label / พิมพ์ฉลากยา**
   - ชื่อผู้ป่วย
   - ชื่อยา, ความแรง, รูปแบบ
   - วิธีใช้ (Sig)
   - คำเตือนพิเศษ (Auxiliary Labels)

6. **Final Verification / ตรวจสอบขั้นสุดท้าย**
   - เภสัชกร Double-check
   - ตรวจ Drug vs Label vs Prescription
   - Sign off

7. **Bag & Stage for Pickup / บรรจุและเตรียมรอรับ**
   - บรรจุในถุง
   - แนบ Patient Information Leaflet
   - วางที่ Pickup Counter

8. **Patient Pickup & Counseling / ผู้ป่วยรับยาและรับคำปรึกษา**
   - ยืนยันตัวตนผู้ป่วย
   - เภสัชกรให้คำแนะนำ
   - ชำระเงิน / Co-pay

---

### 4. Inventory Management Flow / Flow การจัดการสินค้าคงคลัง

```
┌─────────────────┐
│  Monitor        │
│  Stock Levels   │
│  (Real-time)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check          │
│  Reorder Point  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Above │  │Below │
│ROP   │  │ROP   │
└──┬───┘  └──┬───┘
   │         │
   │         ▼
   │    ┌─────────────────┐
   │    │  Auto Generate  │
   │    │  Purchase Order │
   │    └────────┬────────┘
   │             │
   │             ▼
   │    ┌─────────────────┐
   │    │  Receive &      │
   │    │  Verify         │
   │    │  Shipment       │
   │    └────────┬────────┘
   │             │
   └──────┬──────┘
          │
          ▼
┌─────────────────┐
│  Expiry Date    │
│  Monitoring     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Near  │
│      │  │Expiry│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Return / Destroy
   │
   ▼
┌─────────────────┐
│  Cycle Count    │
│  & Reconcile    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Monitor Stock Levels / ติดตามระดับสต็อก**
   - ตรวจสอบ Real-time Stock
   - แสดง Dashboard สถานะสต็อก
   - แจ้งเตือน Low Stock

2. **Check Reorder Point / ตรวจสอบจุดสั่งซื้อ**
   - คำนวณ ROP จาก Average Usage + Lead Time
   - กำหนด Safety Stock
   - ปรับตาม Seasonal Demand

3. **Auto Generate Purchase Order / สร้าง PO อัตโนมัติ**
   - สร้าง PO ไปยัง Distributor/Manufacturer
   - กำหนด Quantity ตาม EOQ
   - เลือก Vendor ตาม Contract

4. **Receive & Verify Shipment / รับและตรวจสอบสินค้า**
   - ตรวจสอบ Quantity vs PO
   - ตรวจสอบ Lot Number & Expiry Date
   - ตรวจสอบ Temperature (Cold Chain Items)
   - บันทึก Goods Receipt

5. **Expiry Date Monitoring / ตรวจสอบวันหมดอายุ**
   - แจ้งเตือน 3-6 เดือนก่อนหมดอายุ
   - FEFO Dispensing (First Expiry First Out)
   - จัดการ Near-expiry Stock

6. **Cycle Count & Reconcile / นับสต็อกและกระทบยอด**
   - นับสต็อกตามรอบ
   - เปรียบเทียบ Physical vs System
   - สอบสวนความแตกต่าง (Shrinkage)

---

### 5. Controlled Substance Flow / Flow การจัดการยาควบคุม

```
┌─────────────────┐
│  Receive        │
│  Controlled     │
│  Substance Rx   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify DEA     │
│  Number /       │
│  Prescriber     │
│  Authorization  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Reject & Report
   │
   ▼
┌─────────────────┐
│  Check PDMP     │
│  (Prescription  │
│  Drug Monitoring│
│  Program)       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Clear │  │Red   │
│      │  │Flag  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Pharmacist Review
   │                └──► Report if Suspicious
   │
   ▼
┌─────────────────┐
│  Dispense with  │
│  Chain of       │
│  Custody Log    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update PDMP    │
│  Database       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Vault          │
│  Reconciliation │
│  (Daily Count)  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Receive Controlled Substance Rx / รับใบสั่งยาควบคุม**
   - รับ Schedule II-V Prescription
   - ตรวจสอบว่าเป็นใบสั่งต้นฉบับ
   - ตรวจสอบ Quantity Limits

2. **Verify DEA Number / Prescriber Authorization / ตรวจสอบใบอนุญาตผู้สั่ง**
   - ตรวจสอบ DEA Number / ใบอนุญาตแพทย์
   - ตรวจสอบ Schedule ที่อนุญาตให้สั่ง
   - ตรวจสอบ ว.ย. (วัตถุเสพติดให้โทษ) ถ้าเป็นไทย

3. **Check PDMP / ตรวจสอบ PDMP**
   - ตรวจสอบประวัติรับยาควบคุมของผู้ป่วย
   - ตรวจจับ Doctor Shopping
   - ตรวจจับ Pattern ที่น่าสงสัย

4. **Dispense with Chain of Custody Log / จ่ายยาพร้อมบันทึก**
   - บันทึก Who dispensed, To whom, What, When
   - ลงนามผู้จ่าย
   - ลงนามผู้รับ
   - เก็บใบสั่งต้นฉบับ

5. **Update PDMP Database / อัปเดตฐานข้อมูล PDMP**
   - รายงานไปยัง PDMP ภายในเวลาที่กำหนด
   - บันทึก Dispensing Details

6. **Vault Reconciliation / กระทบยอดตู้ยาควบคุม**
   - นับยาควบคุมทุกวัน
   - เปรียบเทียบ Physical vs Log
   - รายงานความแตกต่าง
   - Dual Sign-off (2 คนร่วมนับ)

---

### 6. Patient Counseling Flow / Flow การให้คำปรึกษาผู้ป่วย

```
┌─────────────────┐
│  Patient Ready  │
│  for Pickup     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify         │
│  Patient        │
│  Identity       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Explain        │
│  Medication     │
│  Purpose &      │
│  Instructions   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Explain Side   │
│  Effects &      │
│  Precautions    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Demonstrate    │
│  Usage          │
│  (Inhaler/      │
│  Injection/etc.)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Answer Patient │
│  Questions      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Document       │
│  Counseling     │
│  in System      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Patient Ready for Pickup / ผู้ป่วยพร้อมรับยา**
   - เรียกผู้ป่วยที่ Counter
   - ตรวจสอบว่ายาพร้อม

2. **Verify Patient Identity / ยืนยันตัวตน**
   - ถามชื่อ-นามสกุล, วันเกิด
   - เปรียบเทียบกับ Label บนซองยา

3. **Explain Medication Purpose & Instructions / อธิบายยาและวิธีใช้**
   - อธิบายว่ายาใช้รักษาอะไร
   - อธิบายวิธีรับประทาน (ก่อน/หลังอาหาร)
   - อธิบาย Dose, Frequency, Duration

4. **Explain Side Effects & Precautions / อธิบายผลข้างเคียง**
   - แจ้งผลข้างเคียงที่พบบ่อย
   - แจ้งอาการที่ต้องหยุดยาและพบแพทย์ทันที
   - แจ้งข้อห้าม (เช่น ห้ามดื่มแอลกอฮอล์)

5. **Demonstrate Usage / สาธิตวิธีใช้**
   - สาธิต Inhaler Technique
   - สาธิต Insulin Injection
   - สาธิต Eye Drop / Nasal Spray

6. **Answer Patient Questions / ตอบคำถามผู้ป่วย**
   - ตอบข้อสงสัย
   - ให้ Written Information
   - แนะนำ Follow-up

7. **Document Counseling / บันทึกการให้คำปรึกษา**
   - บันทึกหัวข้อที่ปรึกษา
   - บันทึก Patient Understanding
   - บันทึก Pharmacist ที่ให้คำปรึกษา

---

### 7. Insurance Claims Flow / Flow การเบิกประกัน

```
┌─────────────────┐
│  Verify         │
│  Patient        │
│  Eligibility    │
│  (EDI 270)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Submit Claim   │
│  to PBM/        │
│  Insurance      │
│  (EDI 837P/NCPDP│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Receive        │
│  Adjudication   │
│  Response       │
└────────┬────────┘
         │
    ┌────┴─────────┐
    │    │         │
    ▼    ▼         ▼
┌──────┐┌──────┐┌──────┐
│Paid  ││Reject││Prior │
│      ││      ││Auth  │
│      ││      ││Needed│
└──┬───┘└──┬───┘└──┬───┘
   │       │       │
   │       │       └──► Submit PA Request
   │       │
   │       └──► Fix & Resubmit
   │
   ▼
┌─────────────────┐
│  Collect        │
│  Co-pay from    │
│  Patient        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Reconcile      │
│  Remittance     │
│  (EDI 835)      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Verify Patient Eligibility / ตรวจสอบสิทธิ**
   - ส่ง Eligibility Check (EDI 270)
   - รับ Response (EDI 271)
   - ตรวจสอบ Coverage, Co-pay, Deductible

2. **Submit Claim / ส่งเรื่องเบิก**
   - ส่ง Claim (NCPDP D.0 / EDI 837P)
   - ระบุ Drug NDC, Quantity, DAW Code
   - ระบุ Diagnosis Code

3. **Receive Adjudication Response / รับผลการพิจารณา**
   - Paid: อนุมัติ (ระบุ Amount Paid, Co-pay)
   - Rejected: ปฏิเสธ (ระบุ Rejection Code)
   - Prior Authorization Needed: ต้องขอ PA

4. **Handle Rejection / จัดการกรณีปฏิเสธ**
   - แก้ไข Rejection (เช่น Wrong NDC, Quantity Limit)
   - ส่ง Override Code
   - Contact Insurance

5. **Collect Co-pay / เก็บส่วนร่วมจ่าย**
   - แจ้งผู้ป่วยจำนวน Co-pay
   - รับชำระเงิน
   - ออกใบเสร็จ

6. **Reconcile Remittance / กระทบยอดการชำระ**
   - รับ Remittance Advice (EDI 835)
   - เปรียบเทียบ Claim vs Payment
   - ติดตาม Outstanding Claims

---

### 8. Compounding Flow / Flow การผสมยา

```
┌─────────────────┐
│  Receive        │
│  Compounding    │
│  Prescription   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify         │
│  Formula &      │
│  Compatibility  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Prepare        │
│  Ingredients &  │
│  Equipment      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Compounding    │
│  Process        │
│  (Follow SOP)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Quality        │
│  Check          │
│  (Visual,       │
│  Weight, pH)    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Discard & Re-compound
   │
   ▼
┌─────────────────┐
│  Label &        │
│  Assign BUD     │
│  (Beyond-Use    │
│  Date)          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Document       │
│  Compounding    │
│  Record         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Receive Compounding Prescription / รับใบสั่งผสมยา**
   - รับใบสั่งยาที่ต้องผสมเฉพาะ
   - ตรวจสอบความเป็นไปได้ในการผสม

2. **Verify Formula & Compatibility / ตรวจสอบสูตรและความเข้ากัน**
   - ตรวจสอบ Master Formula
   - ตรวจสอบ Chemical Compatibility
   - ตรวจสอบ Stability Data

3. **Prepare Ingredients & Equipment / เตรียมวัตถุดิบและอุปกรณ์**
   - ชั่ง Active Ingredients
   - เตรียม Excipients
   - ทำความสะอาดอุปกรณ์ (Clean Room ถ้าเป็น Sterile)

4. **Compounding Process / กระบวนการผสม**
   - ทำตาม SOP (Standard Operating Procedure)
   - บันทึกทุกขั้นตอน
   - ควบคุมสภาพแวดล้อม (Temperature, Humidity)

5. **Quality Check / ตรวจสอบคุณภาพ**
   - ตรวจ Visual (สี, ความใส, Particle)
   - ตรวจ Weight/Volume
   - ตรวจ pH (ถ้าเกี่ยวข้อง)
   - ตรวจ Potency (ถ้าจำเป็น)

6. **Label & Assign BUD / ติดฉลากและกำหนดวันหมดอายุ**
   - ติดฉลาก (ตาม USP <795>/<797>)
   - กำหนด Beyond-Use Date (BUD)
   - ระบุ Storage Conditions

7. **Document Compounding Record / บันทึกเอกสารการผสม**
   - บันทึก Compounding Log
   - บันทึก Lot Numbers of Ingredients
   - บันทึก Pharmacist ที่ผสม
   - เก็บ Retain Sample

---

## 📝 Notes / หมายเหตุ

### Drug Database / ฐานข้อมูลยา

- **First Databank (FDB)**: Drug Interaction, Allergy Check
- **Medi-Span**: Drug Pricing, NDC Database
- **Micromedex**: Drug Information Reference
- **Thai FDA Drug Database**: ข้อมูลยาจาก อย.

### Regulatory Requirements / กฎระเบียบ

- พ.ร.บ. ยา พ.ศ. 2510
- พ.ร.บ. วัตถุเสพติดให้โทษ
- มาตรฐาน GPP (Good Pharmacy Practice)
- USP <795> (Non-sterile Compounding)
- USP <797> (Sterile Compounding)
- PDPA (Personal Data Protection Act)

### Barcode / BCMA / บาร์โค้ดและ BCMA

- **NDC Barcode**: ระบุยาและผู้ผลิต
- **BCMA (Barcode Medication Administration)**: ป้องกัน Medication Error
- **2D Barcode**: เก็บข้อมูล Lot, Expiry, Serial
- **GS1 DataMatrix**: มาตรฐานสากลสำหรับยา

### Integration Points / จุดเชื่อมต่อ

- **EHR/EMR**: CPOE, Medication Reconciliation
- **Lab (LIS)**: Drug Level Monitoring
- **Insurance (PBM)**: Claims, Eligibility, PA
- **Distributor**: Purchase Order, Inventory
- **PDMP**: Controlled Substance Reporting

---

**Last Updated:** February 24, 2026
