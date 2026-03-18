# Gambling System Flow / Flow ระบบพนัน

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบพนัน ครอบคลุมกระบวนการสำคัญต่างๆ ตั้งแต่การลงทะเบียน การเดิมพัน การชำระเงิน การจัดการโบนัส และการตรวจสอบความปลอดภัย

> **Disclaimer:** เอกสารนี้มีวัตถุประสงค์เพื่อการอ้างอิงทางเทคนิคและการพัฒนาซอฟต์แวร์สำหรับการดำเนินงานพนันที่ถูกกฎหมายเท่านั้น

---

## 🔄 Core Flows / Flow หลัก

### 1. User Registration & KYC Flow / Flow การลงทะเบียนและ KYC

```
┌─────────────────┐
│  User           │
│  Registration   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Information    │
│  - Email        │
│  - Phone        │
│  - Age (18+)    │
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
│  Check          │
│  Duplicate      │
│  Account        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│New   │ │Duplicate│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Block Registration
   │
   ▼
┌─────────────────┐
│  Create User    │
│  Account        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Wallet  │
│  (Balance = 0)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Email     │
│  Verification   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  User Verifies  │
│  Email          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Request KYC    │
│  Documents      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  User Uploads   │
│  Documents      │
│  - ID Card      │
│  - Proof of     │
│    Address      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Document       │
│  Verification   │
│  (Manual/Auto)  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │ │Fail   │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Request Resubmission
   │
   ▼
┌─────────────────┐
│  AML Check      │
│  - PEP Check    │
│  - Sanctions    │
│  - Watchlist    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │ │Fail   │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Block Account
   │
   ▼
┌─────────────────┐
│  Activate       │
│  Account        │
│  (Verified)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign Welcome │
│  Bonus          │
│  (if applicable)│
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **User Registration / การลงทะเบียนผู้ใช้**
   - รับข้อมูล (Email, Phone, Password)
   - ตรวจสอบอายุ (ต้อง 18+)
   - ตรวจสอบ Terms & Conditions

2. **Validate Information / ตรวจสอบข้อมูล**
   - ตรวจสอบ Email Format
   - ตรวจสอบ Phone Format
   - ตรวจสอบ Password Strength

3. **Check Duplicate Account / ตรวจสอบบัญชีซ้ำ**
   - ตรวจสอบ Email ซ้ำ
   - ตรวจสอบ Phone ซ้ำ
   - ตรวจสอบ IP Address

4. **Create User Account / สร้างบัญชีผู้ใช้**
   - สร้าง User ID
   - Hash Password
   - ตั้งค่า Account Status = Pending Verification

5. **Create Wallet / สร้างกระเป๋าเงิน**
   - สร้าง Wallet ID
   - ตั้งค่า Balance = 0
   - ตั้งค่า Currency

6. **Send Email Verification / ส่งอีเมลยืนยัน**
   - ส่ง Verification Link
   - ตั้งค่า Expiry Time

7. **User Verifies Email / ผู้ใช้ยืนยันอีเมล**
   - คลิก Verification Link
   - อัปเดต Email Verified = True

8. **Request KYC Documents / ขอเอกสาร KYC**
   - ขอ ID Card
   - ขอ Proof of Address
   - ขอ Selfie (ถ้าจำเป็น)

9. **User Uploads Documents / ผู้ใช้อัปโหลดเอกสาร**
   - อัปโหลดไฟล์
   - OCR อ่านข้อมูล (ถ้ามี)

10. **Document Verification / การยืนยันเอกสาร**
    - ตรวจสอบความถูกต้อง
    - ตรวจสอบความชัดเจน
    - ตรวจสอบวันหมดอายุ

11. **AML Check / ตรวจสอบ AML**
    - ตรวจสอบ PEP (Politically Exposed Person)
    - ตรวจสอบ Sanctions List
    - ตรวจสอบ Watchlist

12. **Activate Account / เปิดใช้งานบัญชี**
    - ตั้งค่า Account Status = Active
    - ตั้งค่า KYC Status = Verified

13. **Assign Welcome Bonus / มอบโบนัสต้อนรับ**
    - ตรวจสอบเงื่อนไข
    - มอบโบนัส (ถ้ามี)

---

### 2. Betting Flow / Flow การเดิมพัน

```
┌─────────────────┐
│  User Selects   │
│  Event/Market   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check User     │
│  Status         │
│  - Active       │
│  - Not Self     │
│    Excluded     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │ │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Block Betting
   │
   ▼
┌─────────────────┐
│  User Selects   │
│  Selection &    │
│  Stake          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate Bet   │
│  - Odds Valid   │
│  - Market Open  │
│  - Min/Max Stake│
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
│  Check Balance  │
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
   │         └──► Prompt Deposit
   │
   ▼
┌─────────────────┐
│  Check Betting  │
│  Limits         │
│  - Daily Limit  │
│  - Loss Limit   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Within│ │Exceed │
│Limit │ │Limit  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Block Betting
   │
   ▼
┌─────────────────┐
│  Fraud          │
│  Detection      │
│  - Pattern      │
│  - Velocity     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │ │Fail   │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Flag & Review
   │
   ▼
┌─────────────────┐
│  Lock Stake     │
│  Amount         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Bet     │
│  Record         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Potential Win  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Debit Wallet   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Risk    │
│  Exposure       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply          │
│  Wagering       │
│  (if Bonus)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send           │
│  Confirmation   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **User Selects Event/Market / ผู้ใช้เลือก Event/Market**
   - เลือก Sport
   - เลือก Event
   - เลือก Market

2. **Check User Status / ตรวจสอบสถานะผู้ใช้**
   - ตรวจสอบ Account Active
   - ตรวจสอบไม่ Self Excluded
   - ตรวจสอบไม่ Suspended

3. **User Selects Selection & Stake / ผู้ใช้เลือก Selection และ Stake**
   - เลือก Selection (ทีม/ผล)
   - กำหนด Stake Amount
   - ดู Potential Win

4. **Validate Bet / ตรวจสอบการเดิมพัน**
   - ตรวจสอบ Odds ยัง Valid
   - ตรวจสอบ Market ยัง Open
   - ตรวจสอบ Min/Max Stake

5. **Check Balance / ตรวจสอบยอดเงิน**
   - ตรวจสอบ Available Balance
   - ตรวจสอบ Locked Balance

6. **Check Betting Limits / ตรวจสอบวงเงินเดิมพัน**
   - ตรวจสอบ Daily Limit
   - ตรวจสอบ Loss Limit
   - ตรวจสอบ Session Limit

7. **Fraud Detection / ตรวจจับการฉ้อโกง**
   - ตรวจสอบ Betting Pattern
   - ตรวจสอบ Velocity
   - ตรวจสอบ Amount Pattern

8. **Lock Stake Amount / ล็อคจำนวนเงินเดิมพัน**
   - Lock จำนวนเงิน
   - อัปเดต Locked Balance

9. **Create Bet Record / สร้างบันทึกการเดิมพัน**
   - สร้าง Bet ID
   - บันทึก Bet Details
   - ตั้งค่า Status = Pending

10. **Calculate Potential Win / คำนวณเงินที่อาจชนะ**
    - Stake × Odds

11. **Debit Wallet / หักกระเป๋าเงิน**
    - ลด Available Balance
    - สร้าง Transaction Record

12. **Update Risk Exposure / อัปเดตความเสี่ยง**
    - อัปเดต Total Liability
    - อัปเดต Risk Metrics

13. **Apply Wagering / ใช้ Wagering** (ถ้ามี Bonus)
    - อัปเดต Wagered Amount
    - ตรวจสอบ Wagering Requirement

14. **Send Confirmation / ส่งการยืนยัน**
    - ส่ง Bet Receipt
    - ส่ง Push Notification

---

### 3. Bet Settlement Flow / Flow การชำระผลการเดิมพัน

```
┌─────────────────┐
│  Event          │
│  Completes      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Receive        │
│  Result Data    │
│  (Feed/Manual)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Result         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Find All       │
│  Pending Bets   │
│  for Event      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  For Each Bet:  │
│  Determine      │
│  Result         │
│  (Won/Lost/Void)│
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Won   │ │Lost   │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Update Status = Lost
   │                └──► No Payout
   │
   ▼
┌─────────────────┐
│  Calculate      │
│  Win Amount     │
│  (Stake × Odds) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Bonus    │
│  Wagering       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Cleared│ │Not   │
│       │ │Cleared│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Credit to Bonus Balance
   │
   ▼
┌─────────────────┐
│  Credit Wallet  │
│  (Cash Balance) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Unlock Stake   │
│  Amount         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Bet     │
│  Status = Won   │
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
│  Update User    │
│  Statistics     │
│  - Total Wins   │
│  - Win Rate     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send           │
│  Notification   │
│  (Win Alert)    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Event Completes / Event เสร็จสิ้น**
   - รับผลการแข่งขัน
   - ตรวจสอบความถูกต้อง

2. **Receive Result Data / รับข้อมูลผล**
   - จาก Data Feed
   - หรือ Manual Entry

3. **Validate Result / ตรวจสอบผล**
   - ตรวจสอบความถูกต้อง
   - ตรวจสอบ Source

4. **Find All Pending Bets / ค้นหาการเดิมพันที่รอผล**
   - Query Bets ที่ Status = Pending
   - Filter by Event ID

5. **Determine Result / กำหนดผล**
   - Won: Selection ถูกต้อง
   - Lost: Selection ผิด
   - Void: Event ยกเลิก/ไม่เสร็จ

6. **Calculate Win Amount / คำนวณเงินชนะ**
   - Stake × Odds
   - สำหรับ Accumulator: คำนวณตาม Odds รวม

7. **Check Bonus Wagering / ตรวจสอบ Wagering**
   - ตรวจสอบว่า Bonus Cleared หรือยัง
   - ถ้า Cleared: Credit ไป Cash Balance
   - ถ้ายังไม่ Cleared: Credit ไป Bonus Balance

8. **Credit Wallet / เพิ่มกระเป๋าเงิน**
   - เพิ่ม Available Balance
   - อัปเดต Total Wins

9. **Unlock Stake Amount / ปลดล็อคจำนวนเงินเดิมพัน**
   - ลด Locked Balance
   - อัปเดต Available Balance

10. **Update Bet Status / อัปเดตสถานะการเดิมพัน**
    - ตั้งค่า Status = Won/Lost/Void
    - บันทึก Settled Time

11. **Create Transaction Record / สร้างบันทึกธุรกรรม**
    - Type = Bet Won
    - Amount = Win Amount

12. **Update User Statistics / อัปเดตสถิติผู้ใช้**
    - Total Wins
    - Win Rate
    - Profit/Loss

13. **Send Notification / ส่งการแจ้งเตือน**
    - ส่ง Win Alert
    - ส่ง Push Notification

---

### 4. Deposit Flow / Flow การฝากเงิน

```
┌─────────────────┐
│  User Initiates │
│  Deposit        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Payment │
│  Method         │
│  - Credit Card  │
│  - Bank Transfer│
│  - E-Wallet     │
│  - Crypto       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Enter Amount   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Deposit  │
│  Limits         │
│  - Min Amount   │
│  - Max Amount   │
│  - Daily Limit  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Within│ │Exceed │
│Limit │ │Limit  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Return Error
   │
   ▼
┌─────────────────┐
│  Check KYC      │
│  Status         │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Verified│ │Not   │
│        │ │Verified│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Request KYC
   │
   ▼
┌─────────────────┐
│  AML Check      │
│  - Source of    │
│    Funds        │
│  - Transaction  │
│    Pattern      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │ │Fail   │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Flag for Review
   │
   ▼
┌─────────────────┐
│  Process        │
│  Payment        │
│  (Gateway)      │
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
│  Credit Wallet  │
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
│  Check Deposit  │
│  Bonus          │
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
   │         └──► Skip Bonus
   │
   ▼
┌─────────────────┐
│  Assign Bonus   │
│  (if applicable)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send           │
│  Confirmation   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **User Initiates Deposit / ผู้ใช้เริ่มฝากเงิน**
   - เข้า Deposit Page
   - เลือก Payment Method

2. **Select Payment Method / เลือกวิธีการชำระเงิน**
   - Credit/Debit Card
   - Bank Transfer
   - E-Wallet
   - Cryptocurrency

3. **Enter Amount / ใส่จำนวนเงิน**
   - กำหนด Amount
   - ตรวจสอบ Min/Max

4. **Check Deposit Limits / ตรวจสอบวงเงินฝาก**
   - Min Deposit Amount
   - Max Deposit Amount
   - Daily Deposit Limit

5. **Check KYC Status / ตรวจสอบสถานะ KYC**
   - ต้อง Verified ก่อนฝากเงิน
   - ตรวจสอบ Document Status

6. **AML Check / ตรวจสอบ AML**
   - ตรวจสอบ Source of Funds
   - ตรวจสอบ Transaction Pattern
   - ตรวจสอบ Amount (ผิดปกติหรือไม่)

7. **Process Payment / ประมวลผลการชำระเงิน**
   - ส่งไปยัง Payment Gateway
   - รอผลการประมวลผล

8. **Credit Wallet / เพิ่มกระเป๋าเงิน**
   - เพิ่ม Available Balance
   - อัปเดต Total Deposits

9. **Create Transaction Record / สร้างบันทึกธุรกรรม**
   - Type = Deposit
   - Status = Completed

10. **Check Deposit Bonus Eligibility / ตรวจสอบคุณสมบัติโบนัสฝาก**
    - ตรวจสอบเงื่อนไข
    - ตรวจสอบว่าเคยรับโบนัสหรือยัง

11. **Assign Bonus / มอบโบนัส**
    - สร้าง Bonus Record
    - Credit Bonus Balance
    - ตั้งค่า Wagering Requirement

12. **Send Confirmation / ส่งการยืนยัน**
    - ส่ง Deposit Receipt
    - ส่ง Email Confirmation

---

### 5. Withdrawal Flow / Flow การถอนเงิน

```
┌─────────────────┐
│  User Requests  │
│  Withdrawal     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Enter Amount   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check          │
│  Available      │
│  Balance        │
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
   │         └──► Return Error
   │
   ▼
┌─────────────────┐
│  Check          │
│  Withdrawal     │
│  Limits         │
│  - Min Amount   │
│  - Max Amount   │
│  - Daily Limit  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Within│ │Exceed │
│Limit │ │Limit  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Return Error
   │
   ▼
┌─────────────────┐
│  Check Bonus    │
│  Wagering       │
│  Requirement    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Cleared│ │Not   │
│       │ │Cleared│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Block Withdrawal
   │                └──► Show Wagering Status
   │
   ▼
┌─────────────────┐
│  Verify         │
│  Payment Method │
│  (Bank Account) │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Verified│ │Not   │
│        │ │Verified│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Request Verification
   │
   ▼
┌─────────────────┐
│  Lock Amount    │
│  (Pending)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create         │
│  Withdrawal     │
│  Request        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Manual Review  │
│  (if required)  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Approve│ │Reject│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Unlock Amount
   │                └──► Notify User
   │
   ▼
┌─────────────────┐
│  Process        │
│  Payment        │
│  (Bank Transfer)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Debit Wallet   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Status  │
│  = Completed    │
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

1. **User Requests Withdrawal / ผู้ใช้ขอถอนเงิน**
   - เข้า Withdrawal Page
   - เลือก Payment Method

2. **Enter Amount / ใส่จำนวนเงิน**
   - กำหนด Amount
   - ตรวจสอบ Min/Max

3. **Check Available Balance / ตรวจสอบยอดเงินพร้อมใช้**
   - ตรวจสอบ Available Balance
   - ตรวจสอบ Locked Balance

4. **Check Withdrawal Limits / ตรวจสอบวงเงินถอน**
   - Min Withdrawal Amount
   - Max Withdrawal Amount
   - Daily Withdrawal Limit

5. **Check Bonus Wagering Requirement / ตรวจสอบเงื่อนไข Wagering**
   - ตรวจสอบว่า Bonus Cleared หรือยัง
   - ถ้ายังไม่ Cleared: Block Withdrawal

6. **Verify Payment Method / ตรวจสอบวิธีการชำระเงิน**
   - ตรวจสอบ Bank Account Verified
   - ตรวจสอบ Payment Method Active

7. **Lock Amount (Pending) / ล็อคจำนวนเงิน (รอดำเนินการ)**
   - Lock จำนวนเงิน
   - อัปเดต Locked Balance

8. **Create Withdrawal Request / สร้างคำขอถอนเงิน**
   - สร้าง Withdrawal ID
   - ตั้งค่า Status = Pending

9. **Manual Review / ตรวจสอบด้วยตนเอง** (ถ้าจำเป็น)
   - สำหรับจำนวนเงินสูง
   - สำหรับผู้ใช้ใหม่
   - สำหรับ Pattern ผิดปกติ

10. **Process Payment / ประมวลผลการชำระเงิน**
    - สร้าง Bank Transfer
    - ส่งไปยัง Bank
    - รอผลการโอน

11. **Debit Wallet / หักกระเป๋าเงิน**
    - ลด Available Balance
    - ลด Locked Balance
    - อัปเดต Total Withdrawals

12. **Update Status = Completed / อัปเดตสถานะ = เสร็จสิ้น**
    - ตั้งค่า Status = Completed
    - บันทึก Completed Time

13. **Create Transaction Record / สร้างบันทึกธุรกรรม**
    - Type = Withdrawal
    - Status = Completed

14. **Send Confirmation / ส่งการยืนยัน**
    - ส่ง Withdrawal Receipt
    - ส่ง Email Confirmation

---

### 6. Bonus Management Flow / Flow การจัดการโบนัส

```
┌─────────────────┐
│  Trigger Event  │
│  - Registration │
│  - Deposit      │
│  - Promotion    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Bonus    │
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
   │         └──► Skip Bonus
   │
   ▼
┌─────────────────┐
│  Check Bonus    │
│  Terms          │
│  - One per User │
│  - Time Limit   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │ │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Skip Bonus
   │
   ▼
┌─────────────────┐
│  Calculate      │
│  Bonus Amount   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Bonus   │
│  Record         │
│  - Amount       │
│  - Wagering     │
│    Requirement  │
│  - Expiry Date  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Credit Bonus   │
│  Balance        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  User Places    │
│  Bet            │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply          │
│  Wagering       │
│  (if using      │
│   bonus)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update         │
│  Wagered Amount │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check if       │
│  Wagering       │
│  Cleared        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Cleared│ │Not   │
│       │ │Cleared│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Continue Wagering
   │
   ▼
┌─────────────────┐
│  Convert Bonus  │
│  to Cash        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Bonus   │
│  Status =       │
│  Cleared        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Trigger Event / เหตุการณ์ที่เรียกใช้**
   - Registration (Welcome Bonus)
   - Deposit (Deposit Bonus)
   - Promotion (Promo Code)

2. **Check Bonus Eligibility / ตรวจสอบคุณสมบัติโบนัส**
   - ตรวจสอบเงื่อนไข
   - ตรวจสอบว่าเคยรับหรือยัง

3. **Check Bonus Terms / ตรวจสอบเงื่อนไขโบนัส**
   - One per User
   - Time Limit
   - Minimum Deposit

4. **Calculate Bonus Amount / คำนวณจำนวนโบนัส**
   - ตาม Bonus Percentage
   - ตาม Fixed Amount

5. **Create Bonus Record / สร้างบันทึกโบนัส**
   - Bonus Amount
   - Wagering Requirement
   - Expiry Date
   - Min Odds

6. **Credit Bonus Balance / เพิ่มยอดโบนัส**
   - เพิ่ม Bonus Balance
   - อัปเดต Total Bonuses

7. **User Places Bet / ผู้ใช้วางเดิมพัน**
   - ใช้ Bonus Balance
   - หรือ Cash Balance

8. **Apply Wagering / ใช้ Wagering**
   - อัปเดต Wagered Amount
   - ตรวจสอบ Min Odds

9. **Update Wagered Amount / อัปเดตจำนวนที่เทิร์น**
   - เพิ่ม Wagered Amount
   - คำนวณ Remaining Wagering

10. **Check if Wagering Cleared / ตรวจสอบว่า Wagering Cleared หรือยัง**
    - เปรียบเทียบกับ Requirement
    - ถ้า Cleared: Convert to Cash

11. **Convert Bonus to Cash / แปลงโบนัสเป็นเงินสด**
    - ย้ายจาก Bonus Balance ไป Cash Balance
    - อัปเดต Bonus Status

12. **Update Bonus Status = Cleared / อัปเดตสถานะโบนัส = Cleared**
    - ตั้งค่า Status = Cleared
    - บันทึก Cleared Time

---

## 🔐 Security & Compliance Flows / Flow ความปลอดภัยและการปฏิบัติตาม

### Responsible Gaming Flow / Flow การเล่นอย่างมีความรับผิดชอบ

```
┌─────────────────┐
│  User Sets      │
│  Limits         │
│  - Deposit      │
│  - Loss         │
│  - Time         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  System         │
│  Enforces       │
│  Limits         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Limit    │
│  Before Action  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Within│ │Exceed │
│Limit │ │Limit  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Block Action
   │                └──► Show Limit Message
   │
   ▼
┌─────────────────┐
│  Allow Action   │
└─────────────────┘
```

---

## 📝 Notes / หมายเหตุ

### Best Practices / วิธีปฏิบัติที่ดี

- **KYC First**: ต้องทำ KYC ก่อนฝากเงิน
- **AML Monitoring**: ตรวจสอบ AML อย่างต่อเนื่อง
- **Responsible Gaming**: ส่งเสริมการเล่นอย่างมีความรับผิดชอบ
- **Fraud Detection**: ตรวจจับการฉ้อโกงแบบ Real-time

### Compliance Requirements / ข้อกำหนดการปฏิบัติตาม

- **Age Verification**: ตรวจสอบอายุ (18+)
- **KYC/AML**: ยืนยันตัวตนและตรวจสอบ AML
- **Self Exclusion**: รองรับ Self Exclusion
- **Transaction Limits**: จำกัดการทำธุรกรรม

### Security Measures / มาตรการรักษาความปลอดภัย

- **Encryption**: เข้ารหัสข้อมูลที่ละเอียดอ่อน
- **2FA**: Two-Factor Authentication
- **Session Management**: จัดการ Session อย่างปลอดภัย
- **Audit Logging**: บันทึก Audit Trail

---

**Last Updated:** January 21, 2025

