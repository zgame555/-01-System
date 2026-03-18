# Digital Wallet / E-Money System Flow / Flow ระบบกระเป๋าเงินดิจิทัล

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบกระเป๋าเงินดิจิทัล (Digital Wallet / E-Money) ครอบคลุมกระบวนการสำคัญตั้งแต่การลงทะเบียนผู้ใช้และ KYC การเติมเงิน การโอนเงินระหว่างบุคคล การชำระเงินด้วย QR Code การจ่ายบิล การถอนเงิน ประวัติธุรกรรม การจัดการระดับ KYC และระบบร้านค้า

> **หมายเหตุ:** ระบบ Digital Wallet / E-Money ต้องปฏิบัติตามกฎหมายและข้อบังคับของธนาคารแห่งประเทศไทย (ธปท.) เรื่องการให้บริการเงินอิเล็กทรอนิกส์ รวมถึงมาตรฐาน AML/CFT (Anti-Money Laundering / Combating the Financing of Terrorism) อย่างเคร่งครัด

---

## 🔄 Core Flows / Flow หลัก

### 1. User Registration & KYC Flow / Flow การลงทะเบียนและยืนยันตัวตน

```
┌─────────────────┐
│  User Opens     │
│  App / Website  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Enter Mobile   │
│  Phone Number   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send OTP       │
│  via SMS        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify OTP     │
│  (6-digit code) │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Retry OTP / Resend
   │
   ▼
┌─────────────────┐
│  Set PIN        │
│  (6-digit)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Basic Profile  │
│  - Full Name    │
│  - Email        │
│  - Date of Birth│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Accept Terms   │
│  & Conditions   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Wallet  │
│  (KYC Tier 1)   │
│  - Wallet ID    │
│  - Balance: 0   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Prompt KYC     │
│  Upgrade        │
│  (Optional)     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Later │  │Upgrade   │
│      │  │Now       │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Go to KYC Tier
   │              Management Flow
   ▼
┌─────────────────┐
│  Registration   │
│  Complete       │
│  Welcome Screen │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Enter Mobile Phone Number / กรอกหมายเลขโทรศัพท์**
   - ผู้ใช้กรอกหมายเลขโทรศัพท์มือถือ
   - ระบบตรวจสอบว่าหมายเลขนี้ลงทะเบียนแล้วหรือยัง
   - ตรวจสอบรูปแบบหมายเลขโทรศัพท์ (ประเทศไทย: 0x-xxxx-xxxx)

2. **Send & Verify OTP / ส่งและยืนยัน OTP**
   - ระบบส่งรหัส OTP 6 หลักผ่าน SMS
   - OTP มีอายุ 5 นาที
   - จำกัดการส่ง OTP ซ้ำ 3 ครั้งต่อหมายเลข (Rate Limiting)
   - ป้องกัน Brute Force โดย Lock หลังกรอกผิด 5 ครั้ง

3. **Set PIN / ตั้งรหัส PIN**
   - ผู้ใช้ตั้งรหัส PIN 6 หลัก
   - ต้องกรอกยืนยัน PIN อีกครั้ง
   - ห้ามใช้ตัวเลขเรียง (123456) หรือตัวเลขซ้ำ (111111)
   - เก็บ PIN เป็น Hashed + Salted

4. **Basic Profile / กรอกข้อมูลพื้นฐาน**
   - ชื่อ-นามสกุล, อีเมล, วันเกิด
   - ระบบสร้าง Wallet ID (UUID)
   - กำหนด KYC Tier 1 (ขีดจำกัดต่ำสุด)

5. **Create Wallet / สร้างกระเป๋าเงิน**
   - สร้าง Wallet พร้อมยอดเงินเริ่มต้น 0 บาท
   - กำหนดสกุลเงินเริ่มต้น (THB)
   - ตั้ง Transaction Limit ตาม KYC Tier 1

---

### 2. Top-up Flow / Flow การเติมเงิน

```
┌─────────────────┐
│  Select Top-up  │
│  Method         │
└────────┬────────┘
         │
    ┌────┼────────────┐
    │    │             │
    ▼    ▼             ▼
┌──────┐┌──────┐ ┌──────────┐
│Bank  ││Card  │ │Agent /   │
│Trans.││Debit/│ │Counter   │
│      ││Credit│ │(7-11 etc)│
└──┬───┘└──┬───┘ └──┬───────┘
   │       │        │
   └───┬───┘        │
       │    ┌───────┘
       ▼    ▼
┌─────────────────┐
│  Enter Amount   │
│  (Min/Max Check)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  - KYC Limit    │
│  - Daily Limit  │
│  - Monthly Limit│
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Show Limit Error
   │
   ▼
┌─────────────────┐
│  Confirm        │
│  Top-up Details │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Process        │
│  Payment        │
│  (via Provider) │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Success│ │Failed│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Show Error + Retry
   │
   ▼
┌─────────────────┐
│  Credit Wallet  │
│  Balance        │
│  (Atomic Tx)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Tx      │
│  Record         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send           │
│  Notification   │
│  + Receipt      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Select Top-up Method / เลือกช่องทางเติมเงิน**
   - **Bank Transfer:** โอนจากบัญชีธนาคาร (PromptPay, Direct Debit)
   - **Card (Debit/Credit):** ชำระผ่านบัตร (Tokenized, PCI DSS Compliant)
   - **Agent/Counter:** เติมเงินผ่านตัวแทน เช่น 7-Eleven, เคาน์เตอร์เซอร์วิส

2. **Enter Amount / กรอกจำนวนเงิน**
   - กำหนดจำนวนเงินขั้นต่ำ (เช่น 1 บาท) และสูงสุด (ตาม KYC Tier)
   - แสดงค่าธรรมเนียม (ถ้ามี) ก่อนยืนยัน
   - ตรวจสอบ Daily/Monthly Limit

3. **Validate Limits / ตรวจสอบขีดจำกัด**
   - ตรวจสอบ KYC Tier Limit (ยอดเงินในกระเป๋าสูงสุด)
   - ตรวจสอบ Daily Top-up Limit
   - ตรวจสอบ Monthly Top-up Limit
   - ตรวจสอบว่ายอดเงินหลังเติมไม่เกินขีดจำกัดของ Tier

4. **Process Payment / ประมวลผลการชำระเงิน**
   - เชื่อมต่อกับ Payment Provider (ธนาคาร, Card Network)
   - ใช้ Idempotency Key ป้องกัน Double Charge
   - Timeout: 30 วินาที
   - Retry Logic: 3 ครั้ง

5. **Credit Wallet Balance / เพิ่มยอดเงินในกระเป๋า**
   - ดำเนินการแบบ Atomic Transaction (Database Transaction)
   - อัปเดต Balance + สร้าง Transaction Record ใน Transaction เดียว
   - ป้องกัน Race Condition ด้วย Optimistic Locking

6. **Notification / แจ้งเตือน**
   - Push Notification + In-App Notification
   - SMS (ถ้าเปิดใช้งาน)
   - สร้าง Digital Receipt

---

### 3. P2P Transfer Flow / Flow การโอนเงินระหว่างบุคคล

```
┌─────────────────┐
│  Select         │
│  "Transfer"     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Enter Recipient│
│  - Phone Number │
│  - Wallet ID    │
│  - QR Code      │
│  - From Contacts│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Recipient      │
│  Exists         │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Found │  │Not   │
│      │  │Found │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Show "User Not Found"
   │
   ▼
┌─────────────────┐
│  Show Recipient │
│  Name (Masked)  │
│  e.g. พ****ศ   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Enter Amount   │
│  + Note (Opt.)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  - Sufficient   │
│    Balance      │
│  - Transfer     │
│    Limit        │
│  - Not Self     │
│    Transfer     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Show Error
   │
   ▼
┌─────────────────┐
│  Confirm        │
│  Transfer       │
│  Details        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify PIN /   │
│  Biometric      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Retry / Lock
   │
   ▼
┌─────────────────┐
│  Debit Sender   │
│  Credit Receiver│
│  (Atomic Tx)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Tx      │
│  Records (Both) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify Both    │
│  Sender +       │
│  Receiver       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Enter Recipient / กรอกข้อมูลผู้รับ**
   - ค้นหาจากหมายเลขโทรศัพท์, Wallet ID, QR Code หรือรายชื่อผู้ติดต่อ
   - รองรับ Favorites / Recent Recipients
   - ตรวจสอบว่าผู้รับมี Wallet และ Active อยู่

2. **Show Recipient Name / แสดงชื่อผู้รับ**
   - แสดงชื่อแบบ Masked เพื่อความเป็นส่วนตัว (เช่น พ****ศ)
   - ให้ผู้ใช้ยืนยันว่าถูกต้อง

3. **Enter Amount / กรอกจำนวนเงิน**
   - กรอกจำนวนเงินที่ต้องการโอน
   - เพิ่มบันทึกช่วยจำ (Optional)
   - แสดงค่าธรรมเนียม (ถ้ามี)

4. **Validate / ตรวจสอบ**
   - ตรวจสอบยอดเงินเพียงพอ
   - ตรวจสอบ Daily/Monthly Transfer Limit
   - ตรวจสอบว่าไม่ใช่การโอนให้ตัวเอง
   - ตรวจสอบ AML/CFT Rules (จำนวนเงินผิดปกติ)

5. **Verify PIN / Biometric / ยืนยันตัวตน**
   - กรอก PIN 6 หลัก หรือสแกนลายนิ้วมือ / Face ID
   - Lock หลังกรอก PIN ผิด 5 ครั้ง (ต้อง Reset PIN)
   - Session Timeout: 30 วินาที

6. **Debit & Credit / หักเงินและเพิ่มเงิน**
   - ดำเนินการแบบ Atomic Transaction
   - Debit Sender → Credit Receiver ใน Transaction เดียว
   - ถ้า Step ใด Fail จะ Rollback ทั้งหมด
   - ใช้ Distributed Lock ป้องกัน Double Spending

7. **Notify Both Parties / แจ้งเตือนทั้งสองฝ่าย**
   - ผู้ส่ง: "คุณโอนเงิน xxx บาท ให้ พ****ศ สำเร็จ"
   - ผู้รับ: "คุณได้รับเงิน xxx บาท จาก ส****น"
   - Push Notification + In-App

---

### 4. QR Payment Flow / Flow การชำระเงินด้วย QR Code

```
┌─────────────────┐
│  Merchant       │
│  Displays QR    │
│  Code           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  User Opens     │
│  "Scan QR"      │
│  in App         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Scan QR Code   │
│  (Camera)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Decode QR      │
│  - Merchant ID  │
│  - Amount (opt) │
│  - Reference    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌────────┐┌────────┐
│Amount  ││Amount  │
│in QR   ││Not in  │
│(Fixed) ││QR      │
└──┬─────┘└──┬─────┘
   │         │
   │         └──► User Enter Amount
   │
   ▼
┌─────────────────┐
│  Show Payment   │
│  Details        │
│  - Merchant Name│
│  - Amount       │
│  - Fee (if any) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Confirm        │
│  Payment        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify PIN /   │
│  Biometric      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Retry / Lock
   │
   ▼
┌─────────────────┐
│  Process        │
│  Payment        │
│  - Debit User   │
│  - Credit       │
│    Merchant     │
│  (Atomic Tx)    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Success│ │Failed│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Show Error
   │
   ▼
┌─────────────────┐
│  Generate       │
│  Receipt        │
│  - Tx ID        │
│  - Timestamp    │
│  - Merchant     │
│  - Amount       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify         │
│  User +         │
│  Merchant       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Merchant Displays QR / ร้านค้าแสดง QR Code**
   - QR Code ตามมาตรฐาน Thai QR Payment (EMVCo Standard)
   - Static QR: จำนวนเงินไม่ระบุ (ลูกค้ากรอกเอง)
   - Dynamic QR: ระบุจำนวนเงินแล้ว (สร้างต่อ Transaction)
   - QR มี Merchant ID, Reference Number

2. **Scan QR Code / สแกน QR Code**
   - เปิดกล้องจากแอป
   - ถอดรหัส QR Code (EMVCo Format)
   - ดึงข้อมูล Merchant ID, จำนวนเงิน (ถ้ามี), Reference

3. **Enter Amount (ถ้า Static QR) / กรอกจำนวนเงิน**
   - กรณี Static QR ผู้ใช้กรอกจำนวนเงินเอง
   - กรณี Dynamic QR แสดงจำนวนเงินที่กำหนดไว้แล้ว

4. **Verify PIN / Biometric / ยืนยันตัวตน**
   - กรอก PIN 6 หลัก หรือ Biometric (Fingerprint/Face ID)
   - Timeout: 60 วินาทีหลังจากยืนยันรายละเอียด

5. **Process Payment / ประมวลผลการชำระเงิน**
   - Atomic Transaction: Debit User → Credit Merchant Wallet
   - สร้าง Transaction Record สำหรับทั้ง User และ Merchant
   - Real-time Processing (ภายใน 2-3 วินาที)

6. **Generate Receipt / สร้างใบเสร็จ**
   - Transaction ID, วันเวลา, ชื่อร้านค้า, จำนวนเงิน
   - แสดงบน App ทั้งฝั่ง User และ Merchant
   - สามารถ Export เป็น PDF/Image

---

### 5. Bill Payment Flow / Flow การจ่ายบิล

```
┌─────────────────┐
│  Select         │
│  "Bill Payment" │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Biller  │
│  Category       │
│  - Utilities    │
│  - Telco        │
│  - Insurance    │
│  - Gov. Fee     │
│  - Credit Card  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Biller  │
│  (e.g. MEA,     │
│   AIS, True)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Enter Account  │
│  Number /       │
│  Reference No.  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Fetch Bill     │
│  Details        │
│  (from Biller   │
│   API)          │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Found │  │Not   │
│      │  │Found │
└──┬───┘  └──┬───┘
   │         │
   │         └──► "Bill Not Found"
   │
   ▼
┌─────────────────┐
│  Show Bill      │
│  Details        │
│  - Account Name │
│  - Amount Due   │
│  - Due Date     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Enter Amount   │
│  (Full / Partial│
│   if allowed)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Confirm        │
│  Payment        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify PIN /   │
│  Biometric      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Process Bill   │
│  Payment        │
│  - Debit Wallet │
│  - Send to      │
│    Biller       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Success│ │Failed│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Show Error + Retry
   │
   ▼
┌─────────────────┐
│  Confirmation   │
│  + Receipt      │
│  + Save Biller  │
│    (Favorite)   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Select Biller Category / เลือกหมวดหมู่ผู้ให้บริการ**
   - สาธารณูปโภค (ไฟฟ้า, น้ำประปา)
   - โทรคมนาคม (AIS, True, DTAC)
   - ประกันภัย
   - ค่าธรรมเนียมราชการ
   - บัตรเครดิต / สินเชื่อ

2. **Select Biller / เลือกผู้ให้บริการ**
   - เลือกจากรายชื่อ หรือค้นหา
   - แสดง Favorite Billers (ถ้าเคยจ่ายแล้ว)

3. **Enter Account / กรอกหมายเลขบัญชี**
   - หมายเลขบัญชี, เลขที่อ้างอิง, หรือ Barcode
   - รองรับสแกน Barcode จากใบแจ้งหนี้

4. **Fetch Bill Details / ดึงข้อมูลบิล**
   - เรียก Biller API เพื่อดึงรายละเอียดบิล
   - แสดงชื่อบัญชี, จำนวนเงินที่ต้องจ่าย, วันครบกำหนด
   - ถ้าไม่พบ แสดงข้อผิดพลาด

5. **Process Payment / ประมวลผลการจ่ายบิล**
   - หักเงินจาก Wallet
   - ส่งข้อมูลการชำระไปยัง Biller ผ่าน API / Batch
   - บาง Biller เป็น Real-time, บางรายเป็น T+1

6. **Confirmation & Receipt / ยืนยันและใบเสร็จ**
   - แสดงผลสำเร็จ
   - สร้างใบเสร็จดิจิทัล
   - เสนอบันทึก Biller เป็น Favorite

---

### 6. Withdrawal / Cash-out Flow / Flow การถอนเงิน

```
┌─────────────────┐
│  Select         │
│  "Withdraw"     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Method  │
│  - Bank Account │
│  - ATM Cardless │
│  - Agent/Counter│
└────────┬────────┘
         │
    ┌────┼────────────┐
    │    │             │
    ▼    ▼             ▼
┌──────┐┌──────┐ ┌──────────┐
│Bank  ││ATM   │ │Agent /   │
│Acct  ││Card- │ │Counter   │
│      ││less  │ │          │
└──┬───┘└──┬───┘ └──┬───────┘
   │       │        │
   │       │        │
   ▼       ▼        ▼
┌─────────────────┐
│  Enter Amount   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  - Balance      │
│  - Withdrawal   │
│    Limit        │
│  - Fee          │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Show Error
   │
   ▼
┌─────────────────┐
│  Show Summary   │
│  - Amount       │
│  - Fee          │
│  - Net Amount   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify PIN /   │
│  Biometric      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Process        │
│  Withdrawal     │
│  - Debit Wallet │
│  - Initiate     │
│    Transfer     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Success│ │Failed│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Refund + Error
   │
   ▼
┌─────────────────┐
│  Confirmation   │
│  + ETA          │
│  (Bank: T+1,    │
│   ATM: Instant) │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Select Withdrawal Method / เลือกช่องทางถอนเงิน**
   - **Bank Account:** โอนเข้าบัญชีธนาคาร (PromptPay / บัญชีที่ผูกไว้)
   - **ATM Cardless:** ถอนเงินจาก ATM โดยไม่ต้องใช้บัตร (QR Code / OTP)
   - **Agent/Counter:** ถอนเงินผ่านตัวแทน (7-Eleven, ธนาคาร)

2. **Enter Amount / กรอกจำนวนเงิน**
   - กำหนดขั้นต่ำ/สูงสุดตามช่องทาง
   - แสดงค่าธรรมเนียมก่อนยืนยัน

3. **Validate / ตรวจสอบ**
   - ยอดเงินเพียงพอ (รวมค่าธรรมเนียม)
   - ไม่เกินขีดจำกัดถอนรายวัน
   - ตรวจสอบ AML/CFT (ถอนเงินจำนวนมาก)

4. **Process Withdrawal / ประมวลผลการถอน**
   - หักเงินจาก Wallet ทันที
   - เริ่มกระบวนการโอนเงิน
   - Bank Transfer: T+1 (หรือ Instant ถ้า PromptPay)
   - ATM Cardless: สร้าง QR Code / OTP มีอายุ 15 นาที
   - Agent: สร้าง Withdrawal Code มีอายุ 24 ชั่วโมง

5. **Handle Failure / จัดการกรณีล้มเหลว**
   - ถ้าการโอนล้มเหลว → คืนเงินเข้า Wallet อัตโนมัติ
   - ส่ง Notification แจ้งผู้ใช้
   - สร้าง Refund Transaction Record

---

### 7. Transaction History Flow / Flow ประวัติธุรกรรม

```
┌─────────────────┐
│  Open           │
│  "Transaction   │
│   History"      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Load Recent    │
│  Transactions   │
│  (Paginated)    │
│  Default: 20    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Display List   │
│  - Date/Time    │
│  - Type Icon    │
│  - Description  │
│  - Amount (+/-) │
│  - Balance      │
└────────┬────────┘
         │
    ┌────┼────────────┐
    │    │             │
    ▼    ▼             ▼
┌──────┐┌──────┐ ┌──────────┐
│Filter││Search│ │Export    │
│      ││      │ │Statement │
└──┬───┘└──┬───┘ └──┬───────┘
   │       │        │
   ▼       ▼        │
┌─────────────────┐ │
│  Filter By:     │ │
│  - Type (Top-up,│ │
│    Transfer,    │ │
│    Payment,     │ │
│    Withdraw)    │ │
│  - Date Range   │ │
│  - Amount Range │ │
│  - Status       │ │
└────────┬────────┘ │
         │          │
         ▼          │
┌─────────────────┐ │
│  Display        │ │
│  Filtered       │ │
│  Results        │ │
└────────┬────────┘ │
         │          │
         ▼          ▼
┌─────────────────┐
│  View Detail    │
│  (Tap on Item)  │
│  - Full Info    │
│  - Receipt      │
│  - Repeat Tx    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Export Options  │
│  - PDF Statement│
│  - CSV / Excel  │
│  - Email        │
│  - Date Range   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Load Transactions / โหลดรายการธุรกรรม**
   - โหลดแบบ Paginated (20 รายการต่อหน้า)
   - เรียงจากล่าสุดก่อน (DESC by createdAt)
   - Infinite Scroll / Load More

2. **Display List / แสดงรายการ**
   - แสดง Icon ตามประเภท (เติมเงิน, โอน, ชำระ, ถอน)
   - จำนวนเงิน: สีเขียว (+) สำหรับเงินเข้า, สีแดง (-) สำหรับเงินออก
   - แสดงยอดคงเหลือหลังธุรกรรม

3. **Filter / กรอง**
   - ตามประเภท: Top-up, Transfer, Payment, Withdrawal, Bill Payment
   - ตามช่วงเวลา: วันนี้, สัปดาห์นี้, เดือนนี้, กำหนดเอง
   - ตามจำนวนเงิน: ช่วงจำนวนเงิน
   - ตามสถานะ: Success, Pending, Failed, Refunded

4. **Search / ค้นหา**
   - ค้นหาด้วย Transaction ID, ชื่อผู้รับ/ผู้ส่ง, คำอธิบาย
   - Full-text Search

5. **View Detail / ดูรายละเอียด**
   - แสดงข้อมูลครบถ้วนของธุรกรรม
   - แสดง/ดาวน์โหลดใบเสร็จ
   - ปุ่ม "ทำรายการซ้ำ" (Repeat Transaction)

6. **Export Statement / ส่งออกใบแจ้งยอด**
   - เลือกช่วงเวลา
   - รูปแบบ: PDF, CSV, Excel
   - ส่งผ่านอีเมลหรือดาวน์โหลด
   - รองรับ Statement สำหรับยื่นภาษี

---

### 8. KYC Tier Management Flow / Flow การจัดการระดับ KYC

```
┌─────────────────────────────────────────────────┐
│              KYC Tier Structure                  │
├─────────┬──────────────┬────────────────────────┤
│         │  Tier 1      │  Tier 2     │  Tier 3  │
│         │  (Basic)     │  (Standard) │  (Full)  │
├─────────┼──────────────┼─────────────┼──────────┤
│Require  │Phone+Name    │+ID Card     │+Face     │
│         │              │+Selfie      │ Verify   │
│         │              │             │+Address  │
│         │              │             │ Proof    │
├─────────┼──────────────┼─────────────┼──────────┤
│Balance  │ 10,000 THB   │ 100,000 THB │Unlimited │
│Limit    │              │             │          │
├─────────┼──────────────┼─────────────┼──────────┤
│Transfer │  5,000/day   │ 50,000/day  │500,000/  │
│Limit    │              │             │day       │
├─────────┼──────────────┼─────────────┼──────────┤
│Top-up   │ 10,000/month │100,000/month│Unlimited │
│Limit    │              │             │          │
└─────────┴──────────────┴─────────────┴──────────┘
```

```
┌─────────────────┐
│  User Requests  │
│  KYC Upgrade    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Current  │
│  Tier Level     │
└────────┬────────┘
         │
    ┌────┴──────────┐
    │               │
    ▼               ▼
┌──────────┐  ┌──────────┐
│Tier 1►2  │  │Tier 2►3  │
└──┬───────┘  └──┬───────┘
   │             │
   ▼             ▼
┌──────────┐  ┌──────────────┐
│Upload    │  │Upload        │
│- ID Card │  │- Address     │
│  (Front/ │  │  Proof       │
│   Back)  │  │- Bank Stmt   │
│- Selfie  │  │- Face Verify │
│  with ID │  │  (Liveness)  │
└──┬───────┘  └──┬───────────┘
   │             │
   └──────┬──────┘
          │
          ▼
┌─────────────────┐
│  OCR + AI       │
│  Document       │
│  Verification   │
│  - Extract Info │
│  - Match Data   │
│  - Detect Fraud │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Auto  │  │Manual│
│Pass  │  │Review│
└──┬───┘  └──┬───┘
   │         │
   │         ▼
   │    ┌─────────────┐
   │    │  Human      │
   │    │  Reviewer   │
   │    │  Decision   │
   │    └──┬──────────┘
   │       │
   │  ┌────┴────┐
   │  │         │
   │  ▼         ▼
   │┌──────┐ ┌──────┐
   ││Approve│ │Reject│
   │└──┬───┘ └──┬───┘
   │   │        │
   │   │        └──► Notify + Request
   │   │             Resubmission
   └───┤
       │
       ▼
┌─────────────────┐
│  Upgrade Tier   │
│  - Update Limits│
│  - Update Badge │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify User    │
│  "KYC Upgraded" │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **KYC Tier Structure / โครงสร้างระดับ KYC**
   - **Tier 1 (Basic):** ลงทะเบียนด้วยโทรศัพท์ + ชื่อ → ยอดเงินสูงสุด 10,000 บาท
   - **Tier 2 (Standard):** + บัตรประชาชน + Selfie → ยอดเงินสูงสุด 100,000 บาท
   - **Tier 3 (Full):** + ยืนยันใบหน้า (Liveness) + หลักฐานที่อยู่ → ไม่จำกัด

2. **Document Upload / อัปโหลดเอกสาร**
   - Tier 1→2: บัตรประชาชน (หน้า-หลัง), Selfie ถือบัตร
   - Tier 2→3: หลักฐานที่อยู่, Bank Statement, Face Verification (Liveness Detection)
   - รองรับไฟล์ JPEG, PNG ขนาดไม่เกิน 10MB

3. **OCR + AI Verification / ตรวจสอบด้วย OCR และ AI**
   - OCR อ่านข้อมูลจากบัตรประชาชน
   - เปรียบเทียบข้อมูลกับที่ลงทะเบียน
   - AI ตรวจจับเอกสารปลอม (Fraud Detection)
   - Face Matching: เปรียบเทียบ Selfie กับรูปในบัตร

4. **Review Process / กระบวนการตรวจสอบ**
   - Auto Pass: ถ้า AI มั่นใจ > 95% → อนุมัติอัตโนมัติ
   - Manual Review: ถ้า AI มั่นใจ < 95% → ส่งให้เจ้าหน้าที่ตรวจสอบ
   - SLA: Auto ภายใน 5 นาที, Manual ภายใน 24 ชั่วโมง

5. **Upgrade Tier / อัปเกรดระดับ**
   - อัปเดต Transaction Limits ตาม Tier ใหม่
   - อัปเดต Badge/Icon แสดงระดับการยืนยัน
   - แจ้งเตือนผู้ใช้

---

### 9. Merchant Payment Flow / Flow ระบบร้านค้า

```
┌─────────────────────────────────────────┐
│         Merchant Onboarding             │
└────────────────┬────────────────────────┘
                 │
                 ▼
┌─────────────────┐
│  Merchant       │
│  Registration   │
│  - Business Name│
│  - Tax ID       │
│  - Owner Info   │
│  - Bank Account │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Document       │
│  Verification   │
│  - Business Reg │
│  - ID Owner     │
│  - Bank Book    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Approve│ │Reject│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Notify Rejection
   │
   ▼
┌─────────────────┐
│  Create Merchant│
│  Account        │
│  - Merchant ID  │
│  - Commission % │
│  - Settlement   │
│    Schedule     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Static QR Code │
│  (PromptPay     │
│   Standard)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Merchant       │
│  Dashboard      │
│  Ready          │
└─────────────────┘
```

```
┌─────────────────────────────────────────┐
│         Settlement Flow                 │
└────────────────┬────────────────────────┘
                 │
                 ▼
┌─────────────────┐
│  End of         │
│  Settlement     │
│  Period         │
│  (Daily/Weekly) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  - Total Sales  │
│  - Commission   │
│  - Fee          │
│  - Net Amount   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Settlement     │
│  Report         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Transfer to    │
│  Merchant       │
│  Bank Account   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Success│ │Failed│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Retry + Alert
   │
   ▼
┌─────────────────┐
│  Notify         │
│  Merchant       │
│  + Statement    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Merchant Onboarding / การลงทะเบียนร้านค้า**
   - กรอกข้อมูลธุรกิจ: ชื่อร้าน, เลขประจำตัวผู้เสียภาษี, ข้อมูลเจ้าของ
   - อัปโหลดเอกสาร: หนังสือจดทะเบียนบริษัท, บัตรประชาชนเจ้าของ, สมุดบัญชีธนาคาร
   - ตรวจสอบและอนุมัติ

2. **Create Merchant Account / สร้างบัญชีร้านค้า**
   - สร้าง Merchant ID
   - กำหนดอัตราค่าคอมมิชชัน (เช่น 0.5% - 2%)
   - กำหนดรอบการจ่ายเงิน (รายวัน / รายสัปดาห์)

3. **QR Code Generation / สร้าง QR Code**
   - สร้าง Static QR ตามมาตรฐาน PromptPay
   - รองรับ Dynamic QR ผ่าน API / POS App
   - QR Code มี Merchant ID + Reference

4. **Settlement / การจ่ายเงินให้ร้านค้า**
   - สิ้นสุดรอบ Settlement → คำนวณยอดรวม
   - หัก Commission + Fee
   - โอนยอดสุทธิเข้าบัญชีธนาคารร้านค้า
   - สร้าง Settlement Report

5. **Merchant Dashboard / แดชบอร์ดร้านค้า**
   - ดูยอดขายรายวัน / รายเดือน
   - ดูรายการธุรกรรมทั้งหมด
   - ดูรายงาน Settlement
   - จัดการ QR Code (สร้าง Dynamic QR)
   - ดาวน์โหลด Statement / Report

---

## 📌 Notes / หมายเหตุสำคัญ

### E-Money Regulation / กฎระเบียบเงินอิเล็กทรอนิกส์

- ต้องได้รับใบอนุญาตจากธนาคารแห่งประเทศไทย (ธปท.)
- ปฏิบัติตาม พ.ร.บ. ระบบการชำระเงิน พ.ศ. 2560
- Float Management: เงินที่ผู้ใช้เติมต้องฝากไว้ในบัญชี Trust Account
- ต้องมี Reserve Fund ตามที่ ธปท. กำหนด
- รายงานธุรกรรมต่อ ธปท. ตามกำหนด

### Security / ความปลอดภัย

- **PIN:** 6 หลัก, Hashed + Salted, Lock หลัง 5 ครั้ง
- **Biometric:** Fingerprint, Face ID (Device-level)
- **Session:** JWT Token, Expire 30 นาที, Refresh Token 30 วัน
- **Encryption:** TLS 1.3 (Transit), AES-256 (At Rest)
- **Device Binding:** ผูก Wallet กับ Device ID
- **Transaction Signing:** ทุก Transaction ต้องมี Digital Signature

### AML/CFT / ป้องกันการฟอกเงิน

- **Transaction Monitoring:** ตรวจจับธุรกรรมผิดปกติแบบ Real-time
- **Threshold Reporting:** รายงานธุรกรรมเกิน 700,000 บาท ต่อ ปปง.
- **Suspicious Activity:** แจ้งเตือนอัตโนมัติเมื่อพบรูปแบบผิดปกติ
- **Sanctions Screening:** ตรวจสอบรายชื่อบุคคลต้องห้าม

### Performance / ประสิทธิภาพ

- **Transaction Processing:** < 2 วินาที (P99)
- **QR Scan to Complete:** < 5 วินาที
- **Concurrent Transactions:** รองรับ 10,000 TPS
- **Uptime:** 99.99% SLA
- **Database:** Sharding by User ID, Read Replicas

### Integration / การเชื่อมต่อ

- **PromptPay:** National Payment Infrastructure (ITMX)
- **Banks:** Direct API Integration กับธนาคารพาณิชย์
- **Billers:** CompCode System (ระบบรับชำระเงิน)
- **Card Network:** Visa, Mastercard (via Payment Gateway)
- **Telco:** SMS Gateway สำหรับ OTP
- **Government:** DOPA (กรมการปกครอง) สำหรับยืนยันบัตรประชาชน
