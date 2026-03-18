# Lending / Microfinance System Flow / Flow ระบบสินเชื่อ

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบสินเชื่อ (Lending / Microfinance) ครอบคลุมกระบวนการตั้งแต่การตั้งค่าผลิตภัณฑ์สินเชื่อ การสมัครสินเชื่อ การให้คะแนนเครดิต การอนุมัติและเบิกจ่าย การเก็บเงินชำระ การติดตามหนี้ค้าง การปรับโครงสร้างหนี้ ไปจนถึงการรายงานและการปฏิบัติตามกฎระเบียบ

---

## 🔄 Core Flows / Flow หลัก

### 1. Loan Product Setup Flow / Flow การตั้งค่าผลิตภัณฑ์สินเชื่อ

```
┌─────────────────┐
│  Define Product  │
│  Parameters      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Interest   │
│  Rate Rules     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Configure Fee  │
│  Structure      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define         │
│  Eligibility    │
│  Criteria       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Repayment  │
│  Schedule Rules │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Compliance     │
│  Check          │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Revise Product Config
   │
   ▼
┌─────────────────┐
│  Activate       │
│  Product        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Define Product Parameters / กำหนดพารามิเตอร์ผลิตภัณฑ์**
   - ตั้งชื่อผลิตภัณฑ์สินเชื่อ (Personal Loan, SME Loan, Microfinance)
   - กำหนดวงเงินขั้นต่ำ-สูงสุด (Min/Max Amount)
   - กำหนดระยะเวลาสินเชื่อ (Tenure: 3 เดือน - 30 ปี)
   - เลือกประเภทสินเชื่อ (Secured / Unsecured)

2. **Set Interest Rate Rules / ตั้งกฎอัตราดอกเบี้ย**
   - กำหนดประเภทอัตราดอกเบี้ย (Fixed / Floating / Hybrid)
   - ตั้ง Base Rate + Spread
   - กำหนดวิธีคิดดอกเบี้ย (Flat Rate / Reducing Balance / Rule of 78)
   - ตั้ง Rate Ceiling ตามกฎหมาย (เช่น พ.ร.บ.ดอกเบี้ย)

3. **Configure Fee Structure / กำหนดโครงสร้างค่าธรรมเนียม**
   - ค่าธรรมเนียมการจัดการสินเชื่อ (Processing Fee)
   - ค่าประเมินหลักทรัพย์ (Appraisal Fee)
   - ค่าธรรมเนียมชำระก่อนกำหนด (Prepayment Penalty)
   - ค่าธรรมเนียมชำระล่าช้า (Late Payment Fee)

4. **Define Eligibility Criteria / กำหนดเงื่อนไขคุณสมบัติผู้กู้**
   - อายุขั้นต่ำ-สูงสุด
   - รายได้ขั้นต่ำ
   - อาชีพที่รับ/ไม่รับ
   - เงื่อนไขด้านประวัติเครดิต

5. **Set Repayment Schedule Rules / กำหนดกฎตารางชำระหนี้**
   - รอบการชำระ (Monthly / Bi-Weekly / Weekly)
   - วันที่ชำระ (Fixed Date / Flexible)
   - Grace Period หลังเบิกจ่าย
   - วิธีการจัดสรรเงินชำระ (Interest First / Equal Principal)

6. **Compliance Check / ตรวจสอบความสอดคล้องกับกฎหมาย**
   - ตรวจสอบ APR ไม่เกินเพดานตามกฎหมาย
   - ตรวจสอบการเปิดเผยข้อมูลตาม Truth in Lending
   - ตรวจสอบ Fair Lending Practices

7. **Activate Product / เปิดใช้งานผลิตภัณฑ์**
   - เปิดให้สมัครผ่านช่องทางที่กำหนด
   - แจ้งทีมขาย/สาขา
   - เผยแพร่เงื่อนไขบนเว็บไซต์

---

### 2. Loan Application Flow / Flow การสมัครสินเชื่อ

```
┌─────────────────┐
│  Customer       │
│  Initiates App  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Loan    │
│  Product        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Fill Personal  │
│  & Financial    │
│  Information    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Upload         │
│  Documents      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Consent &      │
│  Authorization  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Preliminary    │
│  Eligibility    │
│  Check          │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Notify Rejection with Reasons
   │
   ▼
┌─────────────────┐
│  Generate       │
│  Application ID │
│  & Submit       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Customer Initiates Application / ลูกค้าเริ่มสมัคร**
   - เข้าสู่ระบบผ่าน Web/Mobile/สาขา
   - ยืนยันตัวตนเบื้องต้น (OTP / Biometric)
   - เลือกช่องทางสมัคร (Online / Offline)

2. **Select Loan Product / เลือกผลิตภัณฑ์สินเชื่อ**
   - แสดงผลิตภัณฑ์ที่ลูกค้ามีคุณสมบัติเบื้องต้น
   - ให้ลูกค้าจำลองการผ่อน (Loan Calculator)
   - แสดงอัตราดอกเบี้ยและค่าธรรมเนียม

3. **Fill Personal & Financial Information / กรอกข้อมูลส่วนตัวและการเงิน**
   - ข้อมูลส่วนบุคคล (ชื่อ, ที่อยู่, อาชีพ)
   - ข้อมูลรายได้ (เงินเดือน, รายได้อื่น)
   - ข้อมูลรายจ่าย (ค่าใช้จ่ายประจำ, หนี้สินอื่น)
   - ข้อมูลหลักทรัพย์ค้ำประกัน (ถ้ามี)

4. **Upload Documents / อัปโหลดเอกสาร**
   - บัตรประชาชน/หนังสือเดินทาง
   - สลิปเงินเดือน/หนังสือรับรองรายได้
   - Statement บัญชีธนาคาร 6 เดือน
   - เอกสารหลักทรัพย์ค้ำประกัน (โฉนดที่ดิน, ทะเบียนรถ)

5. **Consent & Authorization / ยินยอมและมอบอำนาจ**
   - ยินยอมให้ตรวจสอบเครดิตบูโร
   - ยอมรับเงื่อนไขและข้อตกลง
   - ยินยอม PDPA / Data Privacy

6. **Preliminary Eligibility Check / ตรวจสอบคุณสมบัติเบื้องต้น**
   - ตรวจสอบอายุและรายได้ตามเกณฑ์
   - ตรวจสอบ Blacklist / Fraud Database
   - ตรวจสอบสินเชื่อที่มีอยู่ (Existing Exposure)

7. **Generate Application ID & Submit / สร้างหมายเลขสมัครและส่ง**
   - สร้าง Application ID สำหรับติดตาม
   - ส่งใบสมัครเข้าระบบพิจารณา
   - ส่ง SMS/Email แจ้งยืนยันการรับใบสมัคร

---

### 3. Credit Scoring Flow / Flow การให้คะแนนเครดิต

```
┌─────────────────┐
│  Pull Credit    │
│  Bureau Report  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Collect        │
│  Internal Data  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Alternative    │
│  Data Sources   │
│  (Optional)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Run Scorecard  │
│  Model          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Debt-to-Income │
│  Ratio          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Risk           │
│  Classification │
└────────┬────────┘
         │
    ┌────┼────────┐
    │    │        │
    ▼    ▼        ▼
┌────┐┌─────┐┌──────┐
│Low ││Med  ││High  │
│Risk││Risk ││Risk  │
└──┬─┘└──┬──┘└──┬───┘
   │     │      │
   │     │      └──► Manual Review / Reject
   │     │
   │     └──► Enhanced Due Diligence
   │
   └──► Auto-Approve Path
```

**ขั้นตอนการทำงาน:**

1. **Pull Credit Bureau Report / ดึงรายงานเครดิตบูโร**
   - ส่งคำขอไปยัง NCB (National Credit Bureau) หรือเทียบเท่า
   - ดึงประวัติการชำระหนี้ย้อนหลัง
   - ดึง Credit Score จากเครดิตบูโร
   - ตรวจสอบสถานะหนี้ปัจจุบัน (NPL, Restructured)

2. **Collect Internal Data / รวบรวมข้อมูลภายใน**
   - ประวัติลูกค้าในระบบ (ถ้ามี)
   - ประวัติการชำระหนี้กับสถาบัน
   - ยอดเงินฝากเฉลี่ย (Average Balance)
   - ความถี่การทำธุรกรรม

3. **Alternative Data Sources / แหล่งข้อมูลทางเลือก** (สำหรับ Microfinance)
   - ข้อมูลจากโทรศัพท์มือถือ (Mobile Data)
   - ข้อมูล Social Media (ด้วยความยินยอม)
   - ข้อมูล E-commerce/Digital Wallet
   - ข้อมูลค่าสาธารณูปโภค (Utility Bills)

4. **Run Scorecard Model / ประมวลผลแบบจำลองเครดิต**
   - คำนวณ Application Scorecard
   - คำนวณ Behavioral Scorecard (ลูกค้าเก่า)
   - ใช้ ML Model สำหรับ Predictive Scoring
   - รวมคะแนนจากทุกแหล่งข้อมูล

5. **Calculate Debt-to-Income Ratio / คำนวณอัตราส่วนหนี้ต่อรายได้**
   - คำนวณรายได้สุทธิ (Net Income)
   - รวมภาระหนี้ทั้งหมด (Total Debt Obligation)
   - คำนวณ DSR (Debt Service Ratio)
   - เปรียบเทียบกับเกณฑ์ที่กำหนด (เช่น DSR ≤ 60%)

6. **Risk Classification / จัดระดับความเสี่ยง**
   - **Low Risk**: Credit Score สูง, DSR ต่ำ → อนุมัติอัตโนมัติ
   - **Medium Risk**: ต้องการข้อมูลเพิ่มเติม → Enhanced Due Diligence
   - **High Risk**: Credit Score ต่ำ, มีประวัติ NPL → พิจารณาด้วยคน/ปฏิเสธ

---

### 4. Loan Approval & Disbursement Flow / Flow การอนุมัติและเบิกจ่ายสินเชื่อ

```
┌─────────────────┐
│  Underwriter    │
│  Review         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify         │
│  Documents      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Collateral     │
│  Valuation      │
│  (if Secured)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Approval       │
│  Decision       │
└────────┬────────┘
         │
    ┌────┼────────┐
    │    │        │
    ▼    ▼        ▼
┌────┐┌─────┐┌──────┐
│Appr││Cond ││Reject│
│oved││ition││ed    │
└──┬─┘└──┬──┘└──┬───┘
   │     │      │
   │     │      └──► Send Rejection Letter
   │     │
   │     └──► Request Additional Info
   │
   ▼
┌─────────────────┐
│  Generate Loan  │
│  Agreement      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  E-Signing /    │
│  Contract Sign  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Disburse       │
│  Funds          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Repayment      │
│  Schedule       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Underwriter Review / เจ้าหน้าที่สินเชื่อพิจารณา**
   - ตรวจสอบ Credit Score และ Risk Classification
   - ทบทวนข้อมูลทางการเงินของผู้สมัคร
   - พิจารณาตามอำนาจอนุมัติ (Approval Authority)
   - ส่งต่อผู้มีอำนาจที่สูงกว่า (ถ้าวงเงินเกิน)

2. **Verify Documents / ตรวจสอบเอกสาร**
   - ยืนยันความถูกต้องของเอกสารรายได้
   - ตรวจสอบลายเซ็น/ตัวตน
   - Cross-check กับข้อมูลในใบสมัคร
   - ตรวจสอบเอกสารหลักทรัพย์ (ถ้ามี)

3. **Collateral Valuation / ประเมินหลักทรัพย์ค้ำประกัน** (สินเชื่อที่มีหลักทรัพย์)
   - ส่งผู้ประเมินภาคสนาม
   - ประเมินมูลค่าหลักทรัพย์ (LTV Ratio)
   - ตรวจสอบภาระผูกพัน (Encumbrance Check)
   - คำนวณ Loan-to-Value ไม่เกินเกณฑ์ (เช่น LTV ≤ 80%)

4. **Approval Decision / การตัดสินใจอนุมัติ**
   - **Approved**: อนุมัติตามวงเงินที่ขอหรือปรับลด
   - **Conditional**: อนุมัติแบบมีเงื่อนไข (ต้องส่งเอกสารเพิ่ม)
   - **Rejected**: ปฏิเสธพร้อมแจ้งเหตุผล

5. **Generate Loan Agreement / สร้างสัญญาสินเชื่อ**
   - สร้างสัญญาตามเงื่อนไขที่อนุมัติ
   - ระบุวงเงิน, อัตราดอกเบี้ย, ค่าธรรมเนียม
   - ระบุเงื่อนไขการผิดนัด (Default Conditions)
   - แนบตารางการชำระ

6. **E-Signing / Contract Sign / ลงนามสัญญา**
   - ส่งสัญญาให้ลูกค้าลงนาม (Digital / Physical)
   - ลงนามหลักประกัน (ถ้ามี)
   - จดจำนอง/จดทะเบียน (ถ้ามี)

7. **Disburse Funds / เบิกจ่ายเงิน**
   - โอนเงินเข้าบัญชีลูกค้า
   - หักค่าธรรมเนียมแรกเข้า (ถ้ามี)
   - บันทึกรายการในระบบบัญชี (GL Entry)
   - ส่งหลักฐานการเบิกจ่ายให้ลูกค้า

8. **Generate Repayment Schedule / สร้างตารางชำระหนี้**
   - คำนวณยอดผ่อนชำระแต่ละงวด
   - กำหนดวันที่ชำระแต่ละงวด
   - แบ่งสัดส่วนเงินต้น-ดอกเบี้ยแต่ละงวด
   - ส่งตารางให้ลูกค้า

---

### 5. Repayment Collection Flow / Flow การเก็บเงินชำระ

```
┌─────────────────┐
│  Payment Due    │
│  Date Trigger   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Payment   │
│  Reminder       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Receive        │
│  Payment        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Full  │  │Partial│
│Amount│  │/None │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Trigger Late Payment Flow
   │
   ▼
┌─────────────────┐
│  Allocate       │
│  Payment        │
│  (Interest ►    │
│   Principal ►   │
│   Fees)         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Loan    │
│  Balance        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Receipt &      │
│  Statement      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│More  │  │Last  │
│Inst. │  │Inst. │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Close Loan & Release Collateral
   │
   └──► Continue to Next Installment
```

**ขั้นตอนการทำงาน:**

1. **Payment Due Date Trigger / ทริกเกอร์วันครบกำหนดชำระ**
   - ระบบตรวจสอบ Repayment Schedule ทุกวัน
   - ระบุรายการที่ครบกำหนดชำระ
   - เตรียมข้อมูลสำหรับการตัดบัญชีอัตโนมัติ

2. **Send Payment Reminder / ส่งการแจ้งเตือนชำระ**
   - แจ้งเตือนล่วงหน้า 7 วัน (SMS/Email/Push)
   - แจ้งเตือนล่วงหน้า 3 วัน
   - แจ้งเตือนวันครบกำหนด
   - แสดงยอดที่ต้องชำระและช่องทางชำระ

3. **Receive Payment / รับชำระเงิน**
   - รับผ่านตัดบัญชีอัตโนมัติ (Direct Debit / Standing Order)
   - รับผ่าน Mobile Banking / Internet Banking
   - รับผ่าน Counter Service / ATM
   - รับผ่าน QR Code / PromptPay

4. **Allocate Payment / จัดสรรเงินชำระ**
   - หักค่าธรรมเนียมค้างชำระก่อน (Outstanding Fees)
   - หักดอกเบี้ยค้างชำระ (Accrued Interest)
   - หักเงินต้น (Principal)
   - ส่วนที่เหลือ → Prepayment หรือ Overpayment Buffer

5. **Update Loan Balance / อัปเดตยอดคงเหลือ**
   - ลดยอดเงินต้นคงค้าง
   - อัปเดตดอกเบี้ยค้างรับ
   - อัปเดต Days Past Due = 0
   - อัปเดต Installment Status = Paid

6. **Generate Receipt & Statement / ออกใบเสร็จและใบแจ้งยอด**
   - ออกใบเสร็จรับเงินอิเล็กทรอนิกส์
   - อัปเดต Loan Statement
   - ส่งสรุปยอดให้ลูกค้า

7. **Close Loan / ปิดสินเชื่อ** (งวดสุดท้าย)
   - ตรวจสอบยอดคงเหลือ = 0
   - เปลี่ยนสถานะเป็น Closed
   - ปลดหลักประกัน (Release Collateral)
   - ออกหนังสือปลอดหนี้

---

### 6. Late Payment / Collection Flow / Flow การติดตามหนี้ค้างชำระ

```
┌─────────────────┐
│  Payment        │
│  Overdue        │
│  Detected       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate Late │
│  Fee & Penalty  │
│  Interest       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update DPD     │
│  (Days Past Due)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Collection     │
│  Stage          │
│  Assignment     │
└────────┬────────┘
         │
    ┌────┼────────┐
    │    │        │
    ▼    ▼        ▼
┌────┐┌─────┐┌──────┐
│Soft││Hard ││Legal │
│Coll││Coll ││Coll  │
└──┬─┘└──┬──┘└──┬───┘
   │     │      │
   │     │      └──► File Lawsuit / Foreclosure
   │     │
   │     └──► Field Visit / External Agency
   │
   └──► SMS/Call Reminder
         │
         ▼
┌─────────────────┐
│  Payment        │
│  Received?      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Yes   │  │No    │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Escalate / Write-off / Restructure
   │
   └──► Clear Overdue Status
```

**ขั้นตอนการทำงาน:**

1. **Payment Overdue Detected / ตรวจพบการค้างชำระ**
   - ระบบตรวจสอบ Repayment Schedule ทุกวัน
   - ระบุรายการที่เลยกำหนดชำระ
   - คำนวณจำนวนวันค้างชำระ (DPD)

2. **Calculate Late Fee & Penalty Interest / คำนวณค่าปรับและดอกเบี้ยผิดนัด**
   - คำนวณค่าปรับชำระล่าช้า (Late Fee)
   - คำนวณดอกเบี้ยผิดนัด (Penalty Interest)
   - บันทึกรายการค่าปรับในระบบ

3. **Update DPD / อัปเดตจำนวนวันค้างชำระ**
   - อัปเดต DPD ทุกวัน
   - จัดกลุ่มตาม DPD Bucket (1-30, 31-60, 61-90, 90+)
   - อัปเดต Loan Classification (Pass → Special Mention → Substandard → Doubtful → Loss)

4. **Collection Stage Assignment / มอบหมายขั้นตอนติดตาม**
   - **Soft Collection (DPD 1-30)**: SMS, Email, โทรอัตโนมัติ
   - **Hard Collection (DPD 31-90)**: เจ้าหน้าที่โทรติดตาม, เยี่ยมพื้นที่, มอบบริษัทภายนอก
   - **Legal Collection (DPD 90+)**: ส่งหนังสือบังคับ, ฟ้องร้อง, บังคับคดี

5. **Soft Collection / ติดตามแบบเบา**
   - ส่ง SMS แจ้งเตือนค้างชำระ
   - โทรอัตโนมัติ (IVR Call)
   - ส่ง Email แจ้งเตือน
   - เสนอทางเลือกการชำระ

6. **Hard Collection / ติดตามแบบเข้ม**
   - เจ้าหน้าที่โทรพูดคุยโดยตรง
   - เยี่ยมบ้าน/สถานที่ทำงาน
   - ส่งหนังสือเตือนอย่างเป็นทางการ
   - มอบหมายบริษัทติดตามหนี้ภายนอก

7. **Legal Collection / ติดตามทางกฎหมาย**
   - ส่งหนังสือบอกกล่าวบังคับจำนอง
   - ฟ้องร้องดำเนินคดี
   - บังคับคดี/ยึดทรัพย์
   - ขายทอดตลาด

8. **Write-off / การตัดหนี้สูญ**
   - พิจารณาตัดหนี้สูญตามเกณฑ์
   - บันทึก Write-off ในระบบบัญชี
   - ส่งข้อมูลให้เครดิตบูโร
   - โอนไปยังบัญชีนอกงบดุล (Off-Balance Sheet)

---

### 7. Loan Restructuring Flow / Flow การปรับโครงสร้างหนี้

```
┌─────────────────┐
│  Restructuring  │
│  Request        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assess Current │
│  Financial      │
│  Status         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Determine      │
│  Restructuring  │
│  Options        │
└────────┬────────┘
         │
    ┌────┼────────────┐
    │    │            │
    ▼    ▼            ▼
┌────┐┌───────┐┌─────────┐
│Rate││Extend ││Payment  │
│Red ││Tenure ││Holiday  │
└──┬─┘└──┬────┘└──┬──────┘
   │     │        │
   └──┬──┴────────┘
      │
      ▼
┌─────────────────┐
│  Committee      │
│  Approval       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Appr. │  │Reject│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Continue Normal Collection
   │
   ▼
┌─────────────────┐
│  New Agreement  │
│  & Schedule     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Monitor        │
│  Compliance     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Restructuring Request / คำขอปรับโครงสร้างหนี้**
   - ลูกค้ายื่นคำร้องขอปรับโครงสร้าง
   - เจ้าหน้าที่ติดตามหนี้เสนอทางเลือก
   - ธนาคารแจ้งโปรแกรมปรับโครงสร้าง (เช่น มาตรการ COVID)

2. **Assess Current Financial Status / ประเมินสถานะการเงินปัจจุบัน**
   - ตรวจสอบรายได้ปัจจุบันของลูกค้า
   - ตรวจสอบภาระหนี้ทั้งหมด
   - วิเคราะห์ความสามารถในการชำระหนี้
   - ประเมินมูลค่าหลักประกัน (ถ้ามี)

3. **Determine Restructuring Options / กำหนดทางเลือกการปรับโครงสร้าง**
   - **Rate Reduction**: ลดอัตราดอกเบี้ย
   - **Extend Tenure**: ขยายระยะเวลาผ่อนชำระ
   - **Payment Holiday**: พักชำระหนี้ชั่วคราว
   - **Haircut**: ลดยอดเงินต้น (กรณีพิเศษ)
   - **Debt Consolidation**: รวมหนี้หลายก้อน

4. **Committee Approval / คณะกรรมการอนุมัติ**
   - นำเสนอต่อคณะกรรมการปรับโครงสร้างหนี้
   - พิจารณาผลกระทบต่อ P&L และ Provision
   - ตัดสินใจอนุมัติ/ปฏิเสธ
   - กำหนดเงื่อนไขเพิ่มเติม

5. **New Agreement & Schedule / สัญญาและตารางใหม่**
   - ร่างสัญญาปรับโครงสร้างหนี้
   - คำนวณตารางชำระใหม่
   - ลูกค้าลงนามยอมรับ
   - บันทึกในระบบ

6. **Monitor Compliance / ติดตามการปฏิบัติตามเงื่อนไข**
   - ติดตามการชำระตามตารางใหม่
   - ตรวจสอบว่าลูกค้าปฏิบัติตามเงื่อนไข
   - อัปเดต Loan Classification ตามเกณฑ์
   - รายงานผลไปยังหน่วยงานกำกับ

---

### 8. Reporting & Compliance Flow / Flow การรายงานและการปฏิบัติตามกฎระเบียบ

```
┌─────────────────┐
│  Data           │
│  Collection     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Provision      │
│  Calculation    │
│  (ECL Model)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Regulatory     │
│  Report         │
│  Generation     │
└────────┬────────┘
         │
    ┌────┼────────┐
    │    │        │
    ▼    ▼        ▼
┌────┐┌─────┐┌──────┐
│BOT ││NCB  ││AML   │
│Rpt ││Rpt  ││Report│
└──┬─┘└──┬──┘└──┬───┘
   │     │      │
   └──┬──┴──────┘
      │
      ▼
┌─────────────────┐
│  Internal       │
│  Management     │
│  Reports        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Audit Trail    │
│  & Archive      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Data Collection / รวบรวมข้อมูล**
   - รวบรวมข้อมูลสินเชื่อทั้งหมดในระบบ
   - สรุป Portfolio Summary (ยอดคงค้าง, จำนวนบัญชี)
   - จำแนกตาม Loan Classification
   - จำแนกตาม DPD Bucket

2. **Provision Calculation / คำนวณเงินสำรอง**
   - คำนวณ Expected Credit Loss (ECL) ตาม TFRS 9
   - แบ่งตาม Stage (Stage 1, 2, 3)
   - คำนวณ PD (Probability of Default)
   - คำนวณ LGD (Loss Given Default) และ EAD (Exposure at Default)

3. **Regulatory Report Generation / สร้างรายงานหน่วยงานกำกับ**
   - **BOT Report**: รายงานธนาคารแห่งประเทศไทย (สินเชื่อ, NPL, Provision)
   - **NCB Report**: รายงานเครดิตบูโร (ข้อมูลสินเชื่อรายบุคคล)
   - **AML Report**: รายงานธุรกรรมที่น่าสงสัย (STR/CTR)

4. **Internal Management Reports / รายงานภายในสำหรับผู้บริหาร**
   - Portfolio Performance Dashboard
   - Delinquency Trend Report
   - Collection Efficiency Report
   - Disbursement & Pipeline Report
   - Profitability Analysis

5. **Audit Trail & Archive / บันทึกตรวจสอบและจัดเก็บ**
   - บันทึกทุกการเปลี่ยนแปลงในระบบ (Audit Log)
   - จัดเก็บเอกสารตามระยะเวลาที่กฎหมายกำหนด
   - สำรองข้อมูลตาม Retention Policy
   - รองรับการตรวจสอบจากผู้สอบบัญชี/หน่วยงานกำกับ

---

## 📝 Notes / หมายเหตุ

### Regulatory Compliance / การปฏิบัติตามกฎระเบียบ
- ต้องปฏิบัติตาม พ.ร.บ.การประกอบธุรกิจสินเชื่อรายย่อย
- ต้องรายงานข้อมูลสินเชื่อให้ NCB ตามกำหนด
- ต้องปฏิบัติตาม AML/CFT (ป้องกันฟอกเงิน/สนับสนุนการก่อการร้าย)
- ต้องเปิดเผยอัตราดอกเบี้ยที่แท้จริง (Effective Interest Rate)
- ต้องปฏิบัติตาม PDPA สำหรับข้อมูลส่วนบุคคล

### Interest Calculation / การคำนวณดอกเบี้ย
- **Flat Rate**: คิดจากเงินต้นเริ่มต้นทั้งจำนวน → ง่ายแต่จ่ายดอกเบี้ยมากกว่า
- **Reducing Balance**: คิดจากเงินต้นคงเหลือ → ยุติธรรมกว่าสำหรับผู้กู้
- **Rule of 78**: วิธีปันส่วนดอกเบี้ยแบบก้าวหน้า → ไม่แนะนำ (ถูกห้ามในบางประเทศ)
- **Day Count Convention**: 30/360, Actual/365, Actual/360
- ต้องระวังเรื่อง Accrued Interest Recognition ตามมาตรฐานบัญชี

### Risk Management / การบริหารความเสี่ยง
- **Credit Risk**: ใช้ Scorecard Model + ML สำหรับ Underwriting
- **Concentration Risk**: กำหนดเพดานสินเชื่อต่อกลุ่มอุตสาหกรรม
- **Liquidity Risk**: จัดการ Asset-Liability Matching
- **Operational Risk**: ป้องกัน Fraud, Human Error ในกระบวนการสินเชื่อ
- **Interest Rate Risk**: จัดการ Gap Analysis ระหว่าง Fixed/Floating Rate

### Integration / การเชื่อมต่อระบบ
- **Core Banking System**: บันทึกบัญชี GL, ตัดบัญชีอัตโนมัติ
- **Credit Bureau (NCB)**: ดึง/ส่งข้อมูลเครดิต
- **Payment Gateway**: รับชำระเงินหลายช่องทาง
- **Document Management**: จัดเก็บเอกสารสินเชื่อ
- **Notification Service**: SMS, Email, Push Notification
- **Accounting System**: บันทึกรายการทางบัญชีอัตโนมัติ
- **BI/Analytics**: ส่งข้อมูลสำหรับ Dashboard และ Report
