# Vehicle Insurance System Flow / Flow ระบบประกันภัยรถยนต์

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ Vehicle Insurance ครอบคลุมกระบวนการตั้งแต่การเสนอราคา การออกกรมธรรม์ การเคลม (FNOL) การประเมินความเสียหาย การอนุมัติซ่อม การชดใช้ การต่ออายุ และการตรวจจับการฉ้อฉล

---

## 🔄 Core Flows / Flow หลัก

### 1. Quote Flow / Flow การเสนอราคา

```
┌─────────────────┐
│  Customer       │
│  Info Input     │
│  (Name/Age/     │
│   License)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Vehicle Info   │
│  (Make/Model/   │
│   Year/VIN)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Risk           │
│  Assessment     │
│  (Driver/       │
│   Vehicle/Area) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Premium        │
│  Calculation    │
│  (Base + Factor)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Coverage       │
│  Options        │
│  (Type1/2/2+/   │
│   3/3+)         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Quote          │
│  Presentation   │
│  & Comparison   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Customer Info / ข้อมูลลูกค้า**
   - ชื่อ, อายุ, ประวัติขับขี่
   - ที่อยู่, อาชีพ
   - ประวัติการเคลม

2. **Vehicle Info / ข้อมูลรถ**
   - ยี่ห้อ, รุ่น, ปี, ซีซี
   - VIN, สี, ใช้งานส่วนตัว/ธุรกิจ
   - อุปกรณ์ Safety (กล้อง, Airbag)

3. **Risk Assessment / ประเมินความเสี่ยง**
   - Driver Risk: อายุ, ประวัติอุบัติเหตุ
   - Vehicle Risk: รุ่นรถ, ปี, อัตราการถูกขโมย
   - Area Risk: พื้นที่จอด, อัตราอุบัติเหตุในจังหวัด

4. **Premium Calculation / คำนวณเบี้ย**
   - Base Premium ตาม Sum Insured
   - คูณ Risk Factors
   - หัก No-claim Discount

5. **Coverage Options / ตัวเลือกความคุ้มครอง**
   - ประเภท 1: คุ้มครองสูงสุด (ทุกกรณี)
   - ประเภท 2+/3+: คุ้มครองปานกลาง
   - เพิ่มเติม: ประกันรถชน, น้ำท่วม, ไฟไหม้

6. **Quote Presentation / นำเสนอ**
   - แสดงราคาเปรียบเทียบหลายแผน
   - แสดงรายละเอียดความคุ้มครอง
   - ให้ลูกค้าเลือกแผน

---

### 2. Policy Issuance Flow / Flow การออกกรมธรรม์

```
┌─────────────────┐
│  Customer       │
│  Selects Plan   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  KYC &          │
│  Document       │
│  Verification   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Underwriting   │
│  Review         │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Appro-│  │Decli-│
│ved   │  │ned   │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Refer / Adjust Terms
   ▼
┌─────────────────┐
│  Payment        │
│  Collection     │
│  (Annual/       │
│   Installment)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Policy         │
│  Generation     │
│  & Delivery     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Select Plan / เลือกแผน**
   - ลูกค้ายืนยันแผนที่ต้องการ
   - เลือก Deductible Amount
   - เพิ่ม Rider (ถ้าต้องการ)

2. **KYC & Verification / ตรวจสอบเอกสาร**
   - ยืนยันตัวตน (บัตรประชาชน)
   - ตรวจสอบเล่มทะเบียนรถ
   - ตรวจสอบรูปถ่ายรถ (4 มุม)

3. **Underwriting / พิจารณารับประกัน**
   - ตรวจสอบ Risk Score
   - ตรวจสอบ Blacklist
   - อนุมัติหรือปฏิเสธ

4. **Payment / ชำระเงิน**
   - ชำระเต็มจำนวนรายปี
   - ผ่อนชำระ (รายเดือน/รายไตรมาส)
   - รับชำระผ่านหลายช่องทาง

5. **Policy Generation / ออกกรมธรรม์**
   - สร้างเลขกรมธรรม์
   - ออกกรมธรรม์ (E-Policy)
   - ส่งให้ลูกค้าทาง Email/App

---

### 3. Claim (FNOL) Flow / Flow การเคลม

```
┌─────────────────┐
│  Accident       │
│  Occurs         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  First Notice   │
│  of Loss        │
│  (FNOL)         │
│  (App/Call/     │
│   Walk-in)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Claim          │
│  Registration   │
│  & Assign       │
│  Claim Number   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Policy         │
│  Verification   │
│  (Active/       │
│   Coverage)     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Cover-│  │Not   │
│ed    │  │Cover.│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Deny with Reason
   ▼
┌─────────────────┐
│  Assign         │
│  Surveyor /     │
│  Adjuster       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Dispatch       │
│  Emergency      │
│  (Tow/Rental)   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Accident / เกิดอุบัติเหตุ**
   - เกิดเหตุรถชน, รถถูกขโมย, ภัยธรรมชาติ
   - ตรวจสอบความปลอดภัยของบุคคลก่อน
   - เก็บหลักฐาน (รูปภาพ, ใบแจ้งความ)

2. **FNOL / แจ้งเหตุ**
   - แจ้งผ่าน App (รูปภาพ + GPS)
   - แจ้งทาง Call Center
   - Walk-in ที่สำนักงาน

3. **Claim Registration / ลงทะเบียน Claim**
   - สร้าง Claim Number
   - บันทึกรายละเอียดเหตุการณ์
   - Upload หลักฐาน

4. **Policy Verification / ตรวจสอบกรมธรรม์**
   - ตรวจสอบกรมธรรม์ Active
   - ตรวจสอบ Coverage ครอบคลุม
   - ตรวจสอบ Deductible

5. **Assign Surveyor / มอบหมาย Surveyor**
   - มอบหมาย Surveyor ที่ใกล้ที่สุด
   - กำหนด SLA Response Time
   - แจ้งลูกค้า ETA

6. **Emergency Dispatch / บริการฉุกเฉิน**
   - เรียกรถลาก (ถ้ารถเคลื่อนไม่ได้)
   - จัดรถทดแทน (ถ้ามีสิทธิ์)
   - ประสานงานโรงพยาบาล (กรณีบาดเจ็บ)

---

### 4. Damage Assessment Flow / Flow การประเมินความเสียหาย

```
┌─────────────────┐
│  Surveyor       │
│  Inspection     │
│  (On-site /     │
│   Workshop)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Photo &        │
│  Video          │
│  Documentation  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Damage         │
│  Itemization    │
│  (Part by Part) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  AI-Assisted    │
│  Damage         │
│  Estimation     │
│  (Optional)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Repair vs      │
│  Total Loss     │
│  Decision       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assessment     │
│  Report         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Surveyor Inspection / ตรวจสอบโดย Surveyor**
   - ตรวจสอบ ณ จุดเกิดเหตุ หรืออู่ซ่อม
   - ตรวจสอบความเสียหายทั้งหมด
   - ยืนยันว่าตรงกับ FNOL Report

2. **Photo Documentation / บันทึกภาพ**
   - ถ่ายรูปมุมกว้างของรถ
   - ถ่ายรูป Close-up จุดเสียหาย
   - ถ่ายวิดีโอ (ถ้าจำเป็น)

3. **Damage Itemization / แจกแจงความเสียหาย**
   - ระบุชิ้นส่วนที่เสียหาย (ทีละชิ้น)
   - ระบุ Repair หรือ Replace
   - ประมาณค่าแรงและค่าอะไหล่

4. **AI-Assisted Estimation / ประเมินด้วย AI**
   - ใช้ AI วิเคราะห์รูปภาพ
   - ประมาณค่าซ่อมเบื้องต้น
   - ช่วย Surveyor ตัดสินใจ

5. **Repair vs Total Loss / ซ่อม vs เสียหายทั้งคัน**
   - ถ้าค่าซ่อม > 70-80% ของทุนประกัน → Total Loss
   - พิจารณา Salvage Value
   - แจ้งลูกค้า

6. **Assessment Report / รายงานประเมิน**
   - สร้างรายงานประเมิน
   - แนบรูปภาพประกอบ
   - ส่งให้ Claim Team

---

### 5. Repair Authorization Flow / Flow การอนุมัติซ่อม

```
┌─────────────────┐
│  Select         │
│  Repair Shop    │
│  (In-network /  │
│   Customer Pref)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Repair         │
│  Estimate       │
│  from Shop      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Compare with   │
│  Assessment     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Match │  │Over  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Negotiate / Supplemental
   ▼
┌─────────────────┐
│  Issue Repair   │
│  Authorization  │
│  (RA Number)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Monitor        │
│  Repair         │
│  Progress       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Select Repair Shop / เลือกอู่ซ่อม**
   - อู่ในเครือข่าย (ส่วนลดค่าซ่อม)
   - อู่ที่ลูกค้าเลือก
   - ศูนย์บริการ OEM

2. **Repair Estimate / ใบเสนอราคาจากอู่**
   - อู่ส่ง Estimate (ค่าแรง + อะไหล่)
   - ใช้ราคาอะไหล่ OEM หรือ Aftermarket
   - ระบุระยะเวลาซ่อม

3. **Compare / เปรียบเทียบ**
   - เปรียบเทียบกับ Assessment Report
   - ตรวจสอบราคาสมเหตุสมผล
   - เจรจาถ้าราคาสูงกว่า

4. **Issue RA / ออกใบอนุมัติ**
   - ออก Repair Authorization Number
   - กำหนดวงเงินอนุมัติ
   - แจ้งอู่และลูกค้า

5. **Monitor / ติดตาม**
   - ติดตามความคืบหน้าการซ่อม
   - ตรวจสอบ Supplemental (งานเพิ่มเติม)
   - แจ้งลูกค้าสถานะ

---

### 6. Settlement Flow / Flow การชดใช้

```
┌─────────────────┐
│  Repair         │
│  Completion     │
│  & QC           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Final Invoice  │
│  from Shop      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Invoice        │
│  Verification   │
│  (vs RA)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Deductible     │
│  Collection     │
│  from Customer  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Payment to     │
│  Repair Shop    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Close Claim    │
│  & Customer     │
│  Satisfaction   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Repair Completion / ซ่อมเสร็จ**
   - อู่แจ้งซ่อมเสร็จ
   - ตรวจสอบคุณภาพ
   - ถ่ายรูปหลังซ่อม

2. **Final Invoice / ใบแจ้งหนี้สุดท้าย**
   - อู่ส่ง Final Invoice
   - ตรงกับ RA ที่อนุมัติ
   - รวม Supplemental (ถ้ามี)

3. **Verification / ตรวจสอบ**
   - ตรวจสอบ Invoice กับ RA
   - ตรวจสอบราคาอะไหล่
   - ตรวจสอบค่าแรง

4. **Deductible / เก็บค่าเสียหายส่วนแรก**
   - เก็บ Deductible จากลูกค้า
   - ลูกค้าชำระที่อู่
   - ออกใบเสร็จ

5. **Payment to Shop / จ่ายเงินอู่**
   - จ่ายเงินให้อู่ (หัก Deductible)
   - โอนเงิน (30-60 วัน)
   - ออก Remittance Advice

6. **Close Claim / ปิด Claim**
   - ปิด Claim ในระบบ
   - สำรวจความพึงพอใจ
   - บันทึก Claim History

---

### 7. Renewal Flow / Flow การต่ออายุ

```
┌─────────────────┐
│  Renewal        │
│  Reminder       │
│  (60/30/7 Days) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review         │
│  Current Policy │
│  & Claims       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Recalculate    │
│  Premium        │
│  (NCD + Claims) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Renewal Offer  │
│  (Same/Better/  │
│   Adjusted)     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Accept│  │Lapse │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Winback Campaign
   ▼
┌─────────────────┐
│  Payment &      │
│  New Policy     │
│  Issuance       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Reminder / แจ้งเตือน**
   - แจ้งเตือน 60, 30, 7 วันก่อนหมดอายุ
   - ส่งผ่าน SMS, Email, App, LINE
   - แสดงรายละเอียดกรมธรรม์ปัจจุบัน

2. **Review / ทบทวน**
   - ทบทวนกรมธรรม์ปัจจุบัน
   - ตรวจสอบประวัติเคลม
   - คำนวณ No-claim Discount (NCD)

3. **Recalculate Premium / คำนวณเบี้ยใหม่**
   - ปรับเบี้ยตาม NCD (ไม่เคลม = ลดเบี้ย)
   - เพิ่มเบี้ยถ้ามี Claims
   - ปรับตาม Sum Insured ใหม่

4. **Renewal Offer / เสนอต่ออายุ**
   - เสนอแผนเดิมหรือแผนที่ดีกว่า
   - เสนอ Loyalty Discount
   - เปรียบเทียบกับปีก่อน

5. **Accept or Lapse / ต่อหรือปล่อยหมด**
   - Accept: ชำระเงินและออกกรมธรรม์ใหม่
   - Lapse: กรมธรรม์หมดอายุ → ส่ง Winback Campaign

---

### 8. Fraud Detection Flow / Flow การตรวจจับการฉ้อฉล

```
┌─────────────────┐
│  Claim Data     │
│  Analysis       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Rule-Based     │
│  Screening      │
│  (Red Flags)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  ML Fraud       │
│  Scoring        │
│  Model          │
└────────┬────────┘
         │
    ┌────┴────────┐
    │    │        │
    ▼    ▼        ▼
┌────┐┌─────┐┌──────┐
│Low ││Med  ││High  │
│Risk││Risk ││Risk  │
└─┬──┘└──┬──┘└──┬───┘
  │      │      │
  │      │      └──► SIU Investigation
  │      └──► Enhanced Review
  └──► Auto Process
         │
         ▼
┌─────────────────┐
│  Investigation  │
│  & Evidence     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Decision       │
│  (Pay/Deny/     │
│   Refer to Law) │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Claim Data Analysis / วิเคราะห์ข้อมูล**
   - วิเคราะห์ข้อมูล Claim ทั้งหมด
   - ตรวจสอบ Pattern ผิดปกติ
   - เปรียบเทียบกับ Historical Data

2. **Rule-Based Screening / กรองด้วยกฎ**
   - ตรวจสอบ Red Flags (เคลมบ่อย, กรมธรรม์ใหม่)
   - ตรวจสอบ Duplicate Claims
   - ตรวจสอบ Inconsistency ในรายงาน

3. **ML Fraud Scoring / คะแนนฉ้อฉลด้วย ML**
   - ใช้ ML Model คำนวณ Fraud Score
   - Input: Claim Data, Customer History, Network
   - Output: Fraud Probability

4. **Investigation / สอบสวน**
   - SIU (Special Investigation Unit) สอบสวน
   - ตรวจสอบหลักฐาน (รูป, Video, Witness)
   - ตรวจสอบ Social Network Analysis

5. **Decision / ตัดสินใจ**
   - Pay: จ่ายตามปกติ
   - Deny: ปฏิเสธ Claim (พร้อมเหตุผล)
   - Refer: ส่งเรื่องดำเนินคดี

---

## 📝 Notes / หมายเหตุ

- **OIC Compliance:** ปฏิบัติตามข้อกำหนดของ คปภ. (สำนักงานคณะกรรมการกำกับและส่งเสริมการประกอบธุรกิจประกันภัย)
- **Digital Claim:** ใช้ AI/ML สำหรับ Fast-track Claim (ความเสียหายเล็กน้อย)
- **Telematics:** ใช้ Telematics Data สำหรับ Usage-Based Insurance
- **NCD:** No-claim Discount สูงสุด 50% สำหรับปีที่ 6+
- **Subrogation:** ไล่เบี้ยจากคู่กรณี (ถ้าฝ่ายตรงข้ามเป็นฝ่ายผิด)
- **Reinsurance:** กระจายความเสี่ยงด้วย Reinsurance สำหรับ Claim ขนาดใหญ่
- **Customer Experience:** ลด Claim Processing Time ให้สั้นที่สุด
