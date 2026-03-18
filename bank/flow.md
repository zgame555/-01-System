# Bank System Flow / Flow ระบบธนาคาร

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบธนาคาร ครอบคลุมกระบวนการสำคัญต่างๆ ตั้งแต่การเปิดบัญชี การทำธุรกรรม การจัดการสินเชื่อ และการชำระเงิน

---

## 🔄 Core Flows / Flow หลัก

### 1. Customer Onboarding Flow / Flow การเปิดบัญชีลูกค้า

```
┌─────────────────┐
│  Customer       │
│  Registration   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  KYC Document   │
│  Upload         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Document       │
│  Verification   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Request Resubmission
   │
   ▼
┌─────────────────┐
│  Risk Rating    │
│  Assessment     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Account        │
│  Opening        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Card Issuance  │
│  (Optional)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Welcome Kit    │
│  Generation     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Customer Registration / การลงทะเบียนลูกค้า**
   - รับข้อมูลส่วนบุคคล (ชื่อ, ที่อยู่, หมายเลขบัตรประชาชน)
   - สร้าง CIF (Customer Information File)
   - ตรวจสอบข้อมูลเบื้องต้น

2. **KYC Document Upload / อัปโหลดเอกสาร KYC**
   - อัปโหลดบัตรประชาชน/หนังสือเดินทาง
   - อัปโหลดหลักฐานที่อยู่
   - อัปโหลดเอกสารเพิ่มเติม (ถ้ามี)

3. **Document Verification / การยืนยันเอกสาร**
   - OCR อ่านข้อมูลจากเอกสาร
   - ตรวจสอบความถูกต้องของเอกสาร
   - ตรวจสอบกับฐานข้อมูลรัฐบาล (ถ้ามี)

4. **Risk Rating Assessment / การประเมินความเสี่ยง**
   - ตรวจสอบ PEP (Politically Exposed Person)
   - ตรวจสอบ Sanctions List
   - คำนวณ Risk Score
   - กำหนด Risk Rating (Low/Medium/High)

5. **Account Opening / การเปิดบัญชี**
   - เลือกประเภทบัญชี (Savings/Current/Fixed Deposit)
   - สร้าง Account Number
   - ตั้งค่า Interest Rate
   - กำหนด Minimum Balance

6. **Card Issuance / การออกบัตร** (ถ้าต้องการ)
   - สร้าง Card Number
   - ตั้งค่า PIN
   - ส่งบัตรไปยังที่อยู่ลูกค้า

7. **Welcome Kit Generation / การสร้างชุดต้อนรับ**
   - สร้าง Account Statement
   - สร้าง Terms & Conditions
   - ส่งอีเมลยืนยัน

---

### 2. Transaction Flow / Flow การทำธุรกรรม

```
┌─────────────────┐
│  Transaction    │
│  Request        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Account Status │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Return Error
   │
   ▼
┌─────────────────┐
│  Check Balance  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Enough│  │Not   │
│      │  │Enough│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Return Insufficient Funds
   │
   ▼
┌─────────────────┐
│  Check Limits   │
│  & Permissions  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Return Limit Exceeded
   │
   ▼
┌─────────────────┐
│  Start DB       │
│  Transaction    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Debit Source   │
│  Account        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Credit Target  │
│  Account        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create         │
│  Transaction    │
│  Record         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Commit DB      │
│  Transaction    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send           │
│  Notification   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Audit Log      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Transaction Request / คำขอทำธุรกรรม**
   - รับข้อมูลธุรกรรม (ประเภท, จำนวนเงิน, บัญชีต้นทาง/ปลายทาง)
   - ตรวจสอบ Channel (ATM/Mobile/Internet/Branch)

2. **Validate Account Status / ตรวจสอบสถานะบัญชี**
   - ตรวจสอบว่าบัญชี Active
   - ตรวจสอบว่าบัญชีไม่ถูก Freeze/Block
   - ตรวจสอบ Account Status

3. **Check Balance / ตรวจสอบยอดเงิน**
   - ตรวจสอบ Available Balance
   - ตรวจสอบ Hold Amount
   - ตรวจสอบ Overdraft Limit (ถ้าเป็น Current Account)

4. **Check Limits & Permissions / ตรวจสอบวงเงินและสิทธิ์**
   - ตรวจสอบ Transaction Limit (รายวัน/รายเดือน)
   - ตรวจสอบ Velocity Check (ความถี่ในการทำธุรกรรม)
   - ตรวจสอบ Permission ของ User

5. **Start DB Transaction / เริ่ม Transaction ฐานข้อมูล**
   - ใช้ Database Transaction เพื่อความปลอดภัย
   - Lock records ที่เกี่ยวข้อง

6. **Debit Source Account / หักบัญชีต้นทาง**
   - อัปเดต Balance ของบัญชีต้นทาง
   - ลด Available Balance

7. **Credit Target Account / เพิ่มบัญชีปลายทาง**
   - อัปเดต Balance ของบัญชีปลายทาง
   - เพิ่ม Available Balance

8. **Create Transaction Record / สร้างบันทึกธุรกรรม**
   - สร้าง Transaction ID
   - บันทึก Transaction Details
   - บันทึก Maker/Checker (ถ้ามี)

9. **Commit DB Transaction / Commit Transaction**
   - Commit การเปลี่ยนแปลงทั้งหมด
   - Unlock records

10. **Send Notification / ส่งการแจ้งเตือน**
    - ส่ง SMS/Email แจ้งเตือน
    - ส่ง Push Notification (ถ้ามี Mobile App)

11. **Audit Log / บันทึก Audit**
    - บันทึก Audit Trail
    - บันทึก User Action

---

### 3. Loan Application Flow / Flow การสมัครสินเชื่อ

```
┌─────────────────┐
│  Loan           │
│  Application    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check          │
│  Eligibility    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Eligible│ │Not   │
│        │ │Eligible│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Reject Application
   │
   ▼
┌─────────────────┐
│  Credit Bureau  │
│  Check          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Document       │
│  Collection     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Credit Score   │
│  Calculation    │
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
│Approve│ │Reject│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Notify Customer
   │
   ▼
┌─────────────────┐
│  Generate       │
│  Loan Terms     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Customer       │
│  Acceptance     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Accept│ │Reject│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Close Application
   │
   ▼
┌─────────────────┐
│  Loan           │
│  Disbursement   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Loan    │
│  Account        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Amortization   │
│  Schedule       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Setup Auto     │
│  Debit          │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Loan Application / การสมัครสินเชื่อ**
   - รับข้อมูลการสมัคร (ประเภทสินเชื่อ, จำนวนเงิน, ระยะเวลา)
   - ตรวจสอบข้อมูลเบื้องต้น

2. **Check Eligibility / ตรวจสอบคุณสมบัติ**
   - ตรวจสอบอายุ
   - ตรวจสอบรายได้
   - ตรวจสอบประวัติการชำระหนี้

3. **Credit Bureau Check / ตรวจสอบกับ Credit Bureau**
   - ส่งคำขอ Credit Report
   - รับ Credit Score
   - วิเคราะห์ Credit History

4. **Document Collection / การรวบรวมเอกสาร**
   - เอกสารแสดงรายได้
   - เอกสารแสดงหลักประกัน (ถ้ามี)
   - เอกสารเพิ่มเติม

5. **Credit Score Calculation / การคำนวณ Credit Score**
   - คำนวณ Credit Score จากหลายปัจจัย
   - กำหนด Interest Rate ตาม Risk Level

6. **Risk Assessment / การประเมินความเสี่ยง**
   - ประเมินความเสี่ยงการผิดนัดชำระ
   - กำหนด Loan Terms

7. **Approve/Reject / อนุมัติ/ปฏิเสธ**
   - Loan Officer ตรวจสอบ
   - Manager อนุมัติ (ถ้าจำนวนเงินเกิน threshold)
   - ส่งผลการพิจารณา

8. **Generate Loan Terms / สร้างเงื่อนไขสินเชื่อ**
   - Interest Rate
   - EMI Amount
   - Tenure
   - Processing Fee

9. **Customer Acceptance / การยอมรับของลูกค้า**
   - ส่ง Loan Agreement
   - ลูกค้ายอมรับเงื่อนไข

10. **Loan Disbursement / การเบิกจ่ายสินเชื่อ**
    - โอนเงินเข้าบัญชีลูกค้า
    - หัก Processing Fee

11. **Create Loan Account / สร้างบัญชีสินเชื่อ**
    - สร้าง Loan Account Number
    - ตั้งค่า Loan Status = Active

12. **Generate Amortization Schedule / สร้างตารางผ่อนชำระ**
    - คำนวณ EMI
    - สร้างตารางผ่อนชำระรายเดือน

13. **Setup Auto Debit / ตั้งค่าหักอัตโนมัติ**
    - ตั้งค่า Standing Instruction
    - หัก EMI อัตโนมัติทุกเดือน

---

### 4. Payment Processing Flow / Flow การชำระเงิน

```
┌─────────────────┐
│  Payment        │
│  Request        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Payment Method │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check          │
│  Balance        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Enough│  │Not   │
│      │  │Enough│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Return Error
   │
   ▼
┌─────────────────┐
│  Process        │
│  Payment        │
│  Gateway        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Success│ │Failed│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Return Error
   │
   ▼
┌─────────────────┐
│  Debit Account  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create         │
│  Transaction    │
│  Record         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send           │
│  Confirmation   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Payment Request / คำขอชำระเงิน**
   - รับข้อมูลการชำระเงิน (จำนวนเงิน, วิธีการชำระ, ผู้รับเงิน)
   - ตรวจสอบ Payment Type (Bill Payment/Transfer/QR Payment)

2. **Validate Payment Method / ตรวจสอบวิธีการชำระเงิน**
   - ตรวจสอบว่า Payment Method ถูกต้อง
   - ตรวจสอบว่า Payment Method ใช้งานได้

3. **Check Balance / ตรวจสอบยอดเงิน**
   - ตรวจสอบ Available Balance
   - ตรวจสอบ Payment Limit

4. **Process Payment Gateway / ประมวลผลผ่าน Payment Gateway**
   - ส่งคำขอไปยัง Payment Gateway
   - รอผลการประมวลผล
   - ตรวจสอบ Payment Status

5. **Debit Account / หักบัญชี**
   - หักเงินจากบัญชีลูกค้า
   - อัปเดต Balance

6. **Create Transaction Record / สร้างบันทึกธุรกรรม**
   - บันทึก Transaction Details
   - บันทึก Payment Reference

7. **Send Confirmation / ส่งการยืนยัน**
   - ส่ง SMS/Email ยืนยันการชำระเงิน
   - ส่ง Receipt

---

### 5. Card Transaction Flow / Flow ธุรกรรมบัตร

```
┌─────────────────┐
│  Card           │
│  Transaction    │
│  Request        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate Card  │
│  Status         │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Active│ │Blocked│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Decline Transaction
   │
   ▼
┌─────────────────┐
│  Verify PIN     │
│  (if required)  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │ │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Decline Transaction
   │
   ▼
┌─────────────────┐
│  Check          │
│  Credit Limit   │
│  / Balance      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Enough│ │Not   │
│      │ │Enough│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Decline Transaction
   │
   ▼
┌─────────────────┐
│  Fraud          │
│  Detection      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │ │Fail   │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Block Card & Alert
   │
   ▼
┌─────────────────┐
│  Authorize      │
│  Transaction    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Card    │
│  Balance        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create         │
│  Transaction    │
│  Record         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send           │
│  Notification   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Card Transaction Request / คำขอทำธุรกรรมบัตร**
   - รับข้อมูลธุรกรรม (Card Number, Amount, Merchant)
   - ตรวจสอบ Transaction Type (Purchase/Cash Withdrawal)

2. **Validate Card Status / ตรวจสอบสถานะบัตร**
   - ตรวจสอบว่า Card Active
   - ตรวจสอบว่า Card ไม่ถูก Block/Lost/Stolen
   - ตรวจสอบ Expiry Date

3. **Verify PIN / ตรวจสอบ PIN** (ถ้าจำเป็น)
   - ตรวจสอบ PIN
   - นับจำนวนครั้งที่ PIN ผิด
   - Block Card ถ้า PIN ผิดเกิน 3 ครั้ง

4. **Check Credit Limit / Balance / ตรวจสอบวงเงิน/ยอดเงิน**
   - สำหรับ Credit Card: ตรวจสอบ Available Credit
   - สำหรับ Debit Card: ตรวจสอบ Available Balance

5. **Fraud Detection / ตรวจจับการฉ้อโกง**
   - ตรวจสอบ Transaction Pattern
   - ตรวจสอบ Location (ถ้ามี)
   - ตรวจสอบ Velocity (ความถี่)
   - ตรวจสอบ Amount (ผิดปกติหรือไม่)

6. **Authorize Transaction / อนุมัติธุรกรรม**
   - สร้าง Authorization Code
   - Lock จำนวนเงิน

7. **Update Card Balance / อัปเดตยอดบัตร**
   - สำหรับ Credit Card: เพิ่ม Outstanding Balance
   - สำหรับ Debit Card: ลด Available Balance

8. **Create Transaction Record / สร้างบันทึกธุรกรรม**
   - บันทึก Transaction Details
   - บันทึก Authorization Code

9. **Send Notification / ส่งการแจ้งเตือน**
   - ส่ง SMS/Email แจ้งเตือน
   - ส่ง Push Notification

---

## 🔐 Security Flows / Flow ความปลอดภัย

### Authentication Flow / Flow การยืนยันตัวตน

```
┌─────────────────┐
│  Login Request  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify         │
│  Credentials    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │ │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Increment Failed Attempts
   │                └──► Lock Account if > 3
   │
   ▼
┌─────────────────┐
│  Check 2FA      │
│  Required       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Yes   │ │No     │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Generate Session Token
   │
   ▼
┌─────────────────┐
│  Request OTP    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify OTP     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │ │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Return Error
   │
   ▼
┌─────────────────┐
│  Generate       │
│  Session Token  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Last    │
│  Login Time     │
└─────────────────┘
```

---

## 📊 Reporting Flows / Flow การรายงาน

### End of Day (EOD) Processing Flow / Flow การประมวลผลสิ้นวัน

```
┌─────────────────┐
│  EOD Trigger    │
│  (Scheduled)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Close All      │
│  Transactions   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Interest       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Post Interest  │
│  Entries        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Fees           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Post Fee       │
│  Entries        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Reconcile      │
│  Accounts       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Reports        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Backup         │
│  Database       │
└─────────────────┘
```

---

## 🔄 Integration Flows / Flow การเชื่อมต่อ

### Payment Gateway Integration Flow / Flow การเชื่อมต่อ Payment Gateway

```
┌─────────────────┐
│  Payment        │
│  Request        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Format         │
│  Request        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Encrypt        │
│  Data           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send to        │
│  Gateway        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Wait for       │
│  Response       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify         │
│  Signature      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │ │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Log Error & Alert
   │
   ▼
┌─────────────────┐
│  Process        │
│  Response       │
└─────────────────┘
```

---

## 📝 Notes / หมายเหตุ

### Error Handling / การจัดการข้อผิดพลาด

- ทุก Flow ต้องมี Error Handling
- ใช้ Database Transaction เพื่อความปลอดภัย
- Rollback เมื่อเกิด Error
- Log ทุก Error สำหรับ Audit

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- ใช้ Cache สำหรับข้อมูลที่เข้าถึงบ่อย
- ใช้ Queue สำหรับงานที่ใช้เวลานาน
- ใช้ Index สำหรับ Database Queries
- ใช้ Connection Pooling

### Security Considerations / ข้อควรพิจารณาด้านความปลอดภัย

- Encrypt ข้อมูลที่ละเอียดอ่อน
- ใช้ HTTPS สำหรับทุก API
- ตรวจสอบ Authentication & Authorization
- ใช้ Rate Limiting
- Log ทุกการเข้าถึง

---

**Last Updated:** January 21, 2025

