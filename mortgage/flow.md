# Mortgage / Home Loan System Flow / Flow ระบบสินเชื่อที่อยู่อาศัย

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบสินเชื่อที่อยู่อาศัย (Home Loan) ครอบคลุมกระบวนการยื่นขอสินเชื่อ การประเมินราคาทรัพย์สิน การตรวจสอบเครดิต การพิจารณาสินเชื่อ (Underwriting) การอนุมัติ การปิดสัญญา การบริการหลังอนุมัติ (Servicing) และการ Refinance

> **หมายเหตุ:** ระบบต้องปฏิบัติตามกฎระเบียบธนาคารแห่งประเทศไทย (ธปท.) / กฎหมาย LTV (Loan-to-Value) และ พ.ร.บ. สถาบันการเงิน

---

## 🔄 Core Flows / Flow หลัก

### 1. Loan Application Flow / Flow การยื่นขอสินเชื่อ

```
┌─────────────────┐
│  Borrower       │
│  Pre-Qualify    │
│  Check          │
│  (Online Tool)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Submit         │
│  Application    │
│  - Personal Info│
│  - Income       │
│  - Property Info│
│  - Loan Amount  │
│  - Loan Term    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Upload         │
│  Documents      │
│  - ID Card      │
│  - Income Proof │
│    (Payslip/Tax)│
│  - Bank Stmt    │
│    (6 months)   │
│  - Property Doc │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Document       │
│  Verification   │
│  (Auto + Manual)│
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│ OK   │  │Incomplete│
└──┬───┘  └────┬─────┘
   │           └──► Request Additional Docs
   ▼
┌─────────────────┐
│  Assign Loan    │
│  Officer        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Initial        │
│  Assessment     │
│  - DSR Check    │
│  - LTV Check    │
│  - Eligibility  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         └──► Notify Rejection + Reason
   ▼
┌─────────────────┐
│  Proceed to     │
│  Appraisal      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Pre-Qualify Check / ตรวจสอบเบื้องต้น**
   - เครื่องมือออนไลน์คำนวณวงเงินเบื้องต้น
   - กรอกรายได้, หนี้สิน, ราคาทรัพย์สิน
   - ได้ผลประเมินเบื้องต้น (ไม่ผูกพัน)

2. **Submit Application / ยื่นคำขอ**
   - ข้อมูลส่วนบุคคล (ชื่อ, อายุ, อาชีพ)
   - ข้อมูลรายได้และภาระหนี้
   - ข้อมูลทรัพย์สินที่จะซื้อ
   - วงเงินและระยะเวลากู้ที่ต้องการ

3. **Upload Documents / อัปโหลดเอกสาร**
   - บัตรประชาชน/ทะเบียนบ้าน
   - หลักฐานรายได้ (สลิปเงินเดือน/ภาษี 50 ทวิ)
   - Statement ธนาคาร 6 เดือน
   - เอกสารทรัพย์สิน (โฉนด, สัญญาจะซื้อจะขาย)

4. **Document Verification / ตรวจสอบเอกสาร**
   - OCR อ่านข้อมูลอัตโนมัติ
   - Cross-check กับฐานข้อมูล
   - ตรวจความครบถ้วน

5. **Initial Assessment / ประเมินเบื้องต้น**
   - DSR (Debt Service Ratio): ภาระหนี้ต่อรายได้ <= 40-60%
   - LTV (Loan-to-Value): วงเงินกู้ต่อราคาทรัพย์สิน (ตามเกณฑ์ ธปท.)
   - ตรวจอายุ + ระยะเวลากู้ไม่เกินเกษียณ

---

### 2. Property Appraisal Flow / Flow การประเมินราคาทรัพย์สิน

```
┌─────────────────┐
│  Assign         │
│  Licensed       │
│  Appraiser      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Schedule       │
│  Site Visit     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Inspect        │
│  Property       │
│  - Location     │
│  - Condition    │
│  - Size / Area  │
│  - Utilities    │
│  - Legal Status │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Market         │
│  Comparison     │
│  - Comparable   │
│    Sales        │
│  - Market Trend │
│  - Location     │
│    Factor       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Appraisal      │
│  Report         │
│  - Fair Market  │
│    Value        │
│  - Forced Sale  │
│    Value        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Value │  │Value     │
│>= Loan│ │< Loan   │
└──┬───┘  └────┬─────┘
   │           └──► Reduce Loan / Reject
   ▼
┌─────────────────┐
│  Proceed to     │
│  Credit Check   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Assign Appraiser / มอบหมายผู้ประเมิน**
   - เลือกผู้ประเมินที่มีใบอนุญาต
   - ไม่มี Conflict of Interest กับผู้กู้
   - นัดหมายเข้าตรวจสอบ

2. **Site Visit / ตรวจสอบสถานที่**
   - ตรวจทำเลที่ตั้ง (ความสะดวก, สภาพแวดล้อม)
   - ตรวจสภาพอาคาร/ที่ดิน
   - วัดพื้นที่ใช้สอย/ที่ดิน
   - ตรวจสาธารณูปโภค
   - ตรวจสถานะทางกฎหมาย (โฉนด, ข้อจำกัด)

3. **Market Comparison / เปรียบเทียบตลาด**
   - หาทรัพย์สินเปรียบเทียบ (Comparable Sales)
   - วิเคราะห์แนวโน้มตลาด
   - พิจารณา Location Factor

4. **Appraisal Report / รายงานประเมิน**
   - ราคาตลาดที่เป็นธรรม (Fair Market Value)
   - ราคาบังคับขาย (Forced Sale Value)
   - ภาพถ่ายประกอบ
   - ความเห็นผู้ประเมิน

5. **Value Check / ตรวจสอบราคา**
   - ราคาประเมิน >= วงเงินกู้: ดำเนินการต่อ
   - ราคาประเมิน < วงเงินกู้: ลดวงเงินหรือปฏิเสธ

---

### 3. Credit Check Flow / Flow การตรวจสอบเครดิต

```
┌─────────────────┐
│  Pull Credit    │
│  Report         │
│  (Credit Bureau)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Credit   │
│  Score          │
│  ┌────────────┐ │
│  │Score: 750  │ │
│  │Rating: Good│ │
│  └────────────┘ │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review Credit  │
│  History        │
│  - Payment Hist │
│  - Outstanding  │
│    Debts        │
│  - Defaults     │
│  - Inquiries    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Total DSR      │
│  (All Debts)    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│DSR   │  │DSR       │
│OK    │  │Too High  │
│<=40% │  │>40%      │
└──┬───┘  └────┬─────┘
   │           └──► Reduce Amount or Reject
   ▼
┌─────────────────┐
│  Proceed to     │
│  Underwriting   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Pull Credit Report / ดึงรายงานเครดิต**
   - ขอข้อมูลจากเครดิตบูโร (NCB)
   - ต้องได้รับความยินยอมจากผู้กู้
   - ดึงข้อมูลทั้งผู้กู้หลักและผู้กู้ร่วม

2. **Check Credit Score / ตรวจ Credit Score**
   - คะแนนเครดิต (เช่น 300-900)
   - Rating (Excellent/Good/Fair/Poor)
   - เปรียบเทียบกับเกณฑ์ขั้นต่ำของธนาคาร

3. **Review Credit History / ตรวจประวัติเครดิต**
   - ประวัติการชำระ (On-time, Late, Default)
   - หนี้คงค้างทั้งหมด (บัตรเครดิต, สินเชื่อ, ค่างวด)
   - ประวัติ NPL (Non-Performing Loan)
   - จำนวนครั้งที่ถูก Inquiry

4. **Calculate Total DSR / คำนวณ DSR รวม**
   - รวมภาระหนี้ทั้งหมด + สินเชื่อใหม่
   - เปรียบเทียบกับรายได้สุทธิ
   - DSR <= 40%: ผ่าน (บางธนาคารอนุโลมถึง 60%)

---

### 4. Underwriting Flow / Flow การพิจารณาสินเชื่อ

```
┌─────────────────┐
│  Underwriter    │
│  Reviews Full   │
│  Application    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assess Risk    │
│  - Income       │
│    Stability    │
│  - Employment   │
│    History      │
│  - Credit Risk  │
│  - Collateral   │
│  - DSR / LTV    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Risk Scoring   │
│  Model          │
│  (AI/Scorecard) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Decision       │
└────────┬────────┘
         │
    ┌────┼──────────┐
    │    │          │
    ▼    ▼          ▼
┌─────┐┌──────┐┌────────┐
│Appro││Condi-││Decline │
│ve   ││tional││        │
└──┬──┘└──┬───┘└───┬────┘
   │      │        │
   │      │        └──► Notify with Reason
   │      │
   │      └──► Request Conditions
   │               (e.g. Guarantor,
   │                More Documents)
   │
   ▼
┌─────────────────┐
│  Generate       │
│  Offer Letter   │
│  - Loan Amount  │
│  - Interest Rate│
│  - Term         │
│  - Monthly Pmt  │
│  - Conditions   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Borrower       │
│  Accepts Offer  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Full Review / ตรวจสอบเต็มรูปแบบ**
   - Underwriter ตรวจสอบคำขอทั้งหมด
   - รวมผล Credit Check + Appraisal + Documents
   - ตรวจสอบความสอดคล้องของข้อมูล

2. **Risk Assessment / ประเมินความเสี่ยง**
   - ความมั่นคงของรายได้ (ประจำ vs อิสระ)
   - ประวัติการทำงาน (> 1 ปี)
   - ความเสี่ยงด้านเครดิต
   - คุณภาพหลักประกัน
   - อัตราส่วน DSR / LTV

3. **Risk Scoring / คะแนนความเสี่ยง**
   - ใช้ AI Model / Scorecard
   - คำนวณ Probability of Default (PD)
   - จัดกลุ่มความเสี่ยง

4. **Decision / ตัดสิน**
   - Approve: อนุมัติตามที่ขอ
   - Conditional: อนุมัติมีเงื่อนไข (ต้องมีผู้ค้ำ, ลดวงเงิน)
   - Decline: ปฏิเสธพร้อมเหตุผล

5. **Offer Letter / หนังสือเสนอเงื่อนไข**
   - วงเงินอนุมัติ
   - อัตราดอกเบี้ย (Fixed/Floating)
   - ระยะเวลากู้
   - ค่างวดรายเดือน
   - เงื่อนไขพิเศษ

---

### 5. Loan Approval & Closing Flow / Flow การอนุมัติและปิดสัญญา

```
┌─────────────────┐
│  Final Approval │
│  by Committee   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Legal Review   │
│  - Title Search │
│  - Encumbrance  │
│  - Clear Title  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Clear │  │Issue     │
└──┬───┘  └────┬─────┘
   │           └──► Resolve Legal Issue
   ▼
┌─────────────────┐
│  Prepare Loan   │
│  Documents      │
│  - Loan Agree.  │
│  - Mortgage     │
│    Contract     │
│  - Insurance    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Closing        │
│  Meeting        │
│  - Sign Docs    │
│  - Mortgage     │
│    Registration │
│  - Insurance    │
│    Assignment   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Disburse Loan  │
│  - To Seller    │
│  - To Developer │
│  - To Borrower  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Transfer       │
│  Property       │
│  at Land Office │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Final Approval / อนุมัติขั้นสุดท้าย**
   - คณะกรรมการสินเชื่ออนุมัติ (วงเงินสูง)
   - ตรวจสอบครั้งสุดท้ายก่อนเบิกจ่าย

2. **Legal Review / ตรวจสอบทางกฎหมาย**
   - ตรวจโฉนด (Title Search)
   - ตรวจภาระผูกพัน (จำนอง, ภาระจำยอม)
   - ยืนยันว่ากรรมสิทธิ์ชัดเจน

3. **Prepare Documents / เตรียมเอกสาร**
   - สัญญากู้เงิน
   - สัญญาจำนอง
   - กรมธรรม์ประกันภัยทรัพย์สิน
   - เอกสารอื่นตามเงื่อนไข

4. **Closing Meeting / ประชุมปิดสัญญา**
   - ลงนามเอกสารทั้งหมด
   - จดจำนองที่กรมที่ดิน
   - โอนผลประโยชน์ประกันให้ธนาคาร

5. **Disburse Loan / เบิกจ่ายเงินกู้**
   - โอนเงินให้ผู้ขาย/Developer โดยตรง
   - หรือโอนให้ผู้กู้ (กรณี Refinance)
   - หักค่าธรรมเนียมและค่าใช้จ่าย

6. **Transfer Property / โอนกรรมสิทธิ์**
   - จดทะเบียนโอนที่กรมที่ดิน
   - จดจำนองพร้อมโอน
   - ชำระค่าธรรมเนียมโอน

---

### 6. Loan Servicing Flow / Flow การบริการหลังอนุมัติ

```
┌─────────────────┐
│  Monthly        │
│  Payment Due    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Statement │
│  & Reminder     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Borrower Pays  │
│  - Auto-debit   │
│  - Bank Transfer│
│  - Counter      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│On    │  │Late      │
│Time  │  └────┬─────┘
└──┬───┘       │
   │           ▼
   │     ┌──────────┐
   │     │Late Fee  │
   │     │+ Penalty │
   │     │Interest  │
   │     └────┬─────┘
   │          │
   │     ┌────┴──────────┐
   │     │               │
   │     ▼               ▼
   │  ┌──────┐    ┌──────────┐
   │  │Paid  │    │30+ Days  │
   │  │Later │    │Delinquent│
   │  └──────┘    └────┬─────┘
   │                   │
   │              ┌────┴────┐
   │              │         │
   │              ▼         ▼
   │         ┌───────┐ ┌────────┐
   │         │60 Days│ │90+ Days│
   │         │Warning│ │NPL     │
   │         └───────┘ └───┬────┘
   │                       │
   │                       ▼
   │                 ┌──────────┐
   │                 │Legal     │
   │                 │Action /  │
   │                 │Foreclosu-│
   │                 │re        │
   │                 └──────────┘
   │
   ▼
┌─────────────────┐
│  Update Balance │
│  & Amortization │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Monthly Payment Due / ครบกำหนดชำระรายเดือน**
   - ระบบสร้างยอดชำระ (เงินต้น + ดอกเบี้ย)
   - ส่ง Statement ทุกเดือน

2. **Payment / ชำระเงิน**
   - Auto-debit: หักบัญชีอัตโนมัติ
   - Bank Transfer: โอนเงินเอง
   - ชำระที่สาขาธนาคาร

3. **Late Payment / ชำระล่าช้า**
   - คิดค่าปรับล่าช้า (Late Fee)
   - คิดดอกเบี้ยปรับ (Penalty Interest)
   - บันทึกประวัติ

4. **Delinquency Management / จัดการหนี้ค้าง**
   - 30 วัน: ส่ง Reminder เข้มข้น
   - 60 วัน: ส่ง Warning Letter
   - 90+ วัน: จัดเป็น NPL (Non-Performing Loan)
   - ดำเนินการทางกฎหมาย / บังคับจำนอง

5. **Update Balance / อัปเดตยอดคงเหลือ**
   - คำนวณเงินต้นคงเหลือ
   - อัปเดต Amortization Schedule
   - แสดงบน Online Portal

---

### 7. Refinance Flow / Flow การ Refinance

```
┌─────────────────┐
│  Borrower       │
│  Requests       │
│  Refinance      │
│  - Lower Rate   │
│  - Cash-out     │
│  - Term Change  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check          │
│  Eligibility    │
│  - Current Loan │
│    Status (OK?) │
│  - Payment Hist │
│  - Property Val │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Elig- │  │Not   │
│ible  │  │Elig. │
└──┬───┘  └──┬───┘
   │         └──► Explain Requirements
   ▼
┌─────────────────┐
│  New Appraisal  │
│  (Current Value)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  New            │
│  Underwriting   │
│  - New Rate     │
│  - New Term     │
│  - Cash-out Amt │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Approve│ │Decline│
└──┬───┘  └──────┘
   ▼
┌─────────────────┐
│  Pay Off Old    │
│  Loan           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  New Mortgage   │
│  Registration   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  New Loan       │
│  Begins         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Request Refinance / ขอ Refinance**
   - ต้องการดอกเบี้ยต่ำลง
   - ต้องการเงินเพิ่ม (Cash-out Refinance)
   - ต้องการเปลี่ยนระยะเวลากู้

2. **Check Eligibility / ตรวจสอบคุณสมบัติ**
   - สถานะสินเชื่อปัจจุบันปกติ
   - ประวัติชำระดี (ไม่เคยค้าง)
   - ราคาทรัพย์สินปัจจุบัน

3. **New Appraisal / ประเมินราคาใหม่**
   - ประเมินราคาทรัพย์สิน ณ ปัจจุบัน
   - อาจสูงขึ้นหรือลดลง
   - คำนวณ LTV ใหม่

4. **New Underwriting / พิจารณาสินเชื่อใหม่**
   - คำนวณอัตราดอกเบี้ยใหม่
   - กำหนดระยะเวลาใหม่
   - คำนวณวงเงิน Cash-out (ถ้ามี)

5. **Pay Off Old Loan / ปิดสินเชื่อเดิม**
   - คำนวณยอดปิด (Prepayment)
   - หัก Prepayment Penalty (ถ้ามี)
   - ปลดจำนองเดิม

6. **New Mortgage / จดจำนองใหม่**
   - จดจำนองใหม่ที่กรมที่ดิน
   - เริ่มสินเชื่อใหม่ตามเงื่อนไข
   - ส่งเงิน Cash-out ให้ผู้กู้ (ถ้ามี)

---

## 📝 Notes / หมายเหตุ

### Error Handling / การจัดการข้อผิดพลาด

- ทุก Flow ต้องมี Error Handling ครบถ้วน
- Credit Bureau ล่ม: Queue คำขอและ Retry
- Appraisal Dispute: มีกระบวนการอุทธรณ์
- Disbursement Failed: Hold และ Retry (ห้ามจ่ายซ้ำ)
- Loan Calculation: Double-check ด้วย Secondary System

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- ใช้ Cache สำหรับอัตราดอกเบี้ย/ราคาตลาด
- ใช้ Queue สำหรับ Credit Bureau Requests
- ใช้ Background Job สำหรับ Monthly Statement Generation
- Batch Processing สำหรับ Auto-debit จำนวนมาก
- Risk Scoring Model: Pre-compute Scores

### Security Considerations / ข้อควรพิจารณาด้านความปลอดภัย

- PII/Financial Data ต้อง Encrypt at Rest & In Transit
- ปฏิบัติตามกฎ ธปท. และ PDPA
- Multi-factor Authentication สำหรับ Loan Officer
- Separation of Duties: ผู้ขอ ≠ ผู้อนุมัติ
- Digital Signature ต้อง Legally Binding
- Audit Trail ทุกขั้นตอนการพิจารณา
- Credit Bureau Data มีกำหนดลบ

### Integration Points / จุดเชื่อมต่อกับระบบอื่น

- NCB (National Credit Bureau) สำหรับ Credit Check
- กรมที่ดินสำหรับตรวจสอบโฉนด/จดจำนอง
- ระบบ Core Banking สำหรับ Disbursement & Payment
- บริษัทประเมินราคา (Appraisal Partners)
- บริษัทประกัน (Property Insurance)
- ระบบ ERP/Accounting
- ธนาคารอื่น (กรณี Refinance)

---

**Last Updated:** February 24, 2026
