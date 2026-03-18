# Payment Gateway System Flow / Flow ระบบ Payment Gateway

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ Payment Gateway ครอบคลุมกระบวนการสำคัญตั้งแต่การ Onboard ร้านค้า (Merchant) การรับชำระเงิน การคืนเงิน การชำระแบบ Recurring การ Settlement การจัดการ Dispute/Chargeback การจ่ายเงินให้ร้านค้า การตรวจจับฉ้อโกง และระบบ Webhook

> **หมายเหตุ:** ระบบ Payment Gateway ต้องปฏิบัติตามมาตรฐาน PCI DSS (Payment Card Industry Data Security Standard) อย่างเคร่งครัด ข้อมูลบัตรเครดิตต้องถูก Tokenize และเข้ารหัสตลอดเส้นทาง

---

## 🔄 Core Flows / Flow หลัก

### 1. Merchant Onboarding Flow / Flow การลงทะเบียนร้านค้า

```
┌─────────────────┐
│  Merchant       │
│  Registration   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Business Info  │
│  - Company Name │
│  - Tax ID       │
│  - Website URL  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Return Validation Error
   │
   ▼
┌─────────────────┐
│  KYC / KYB      │
│  Document       │
│  Upload         │
│  - Business Reg │
│  - ID Director  │
│  - Bank Stmt    │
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
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Request Re-submission
   │
   ▼
┌─────────────────┐
│  Business       │
│  Verification   │
│  - Industry     │
│  - Risk Level   │
│  - Volume Est.  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Underwriting   │
│  Review         │
│  - Risk Score   │
│  - Fee Tier     │
│  - Limits       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Approve│ │Reject│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Notify Merchant (Rejection Reason)
   │
   ▼
┌─────────────────┐
│  Create Merchant│
│  Account        │
│  - Merchant ID  │
│  - Fee Config   │
│  - Payout Sched │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  API Keys       │
│  - Public Key   │
│  - Secret Key   │
│  - Webhook Key  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Setup Sandbox  │
│  Environment    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Welcome   │
│  Email + Docs   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Merchant Registration / การลงทะเบียนร้านค้า**
   - รับข้อมูลธุรกิจ (ชื่อบริษัท, เลขทะเบียนนิติบุคคล, Tax ID)
   - รับข้อมูลผู้ติดต่อหลัก (ชื่อ, อีเมล, เบอร์โทร)
   - รับข้อมูลเว็บไซต์/แอปพลิเคชัน
   - ระบุประเภทธุรกิจ (MCC - Merchant Category Code)

2. **Validate Business Info / ตรวจสอบข้อมูลธุรกิจ**
   - ตรวจสอบรูปแบบ Tax ID ว่าถูกต้อง
   - ตรวจสอบ URL เว็บไซต์ว่าเข้าถึงได้
   - ตรวจสอบ Duplicate Registration
   - ตรวจสอบ Sanctions List / Blacklist

3. **KYC / KYB Document Upload / อัปโหลดเอกสาร KYC/KYB**
   - อัปโหลดหนังสือรับรองบริษัท (Certificate of Incorporation)
   - อัปโหลดบัตรประจำตัวผู้มีอำนาจลงนาม (Director ID)
   - อัปโหลด Bank Statement ย้อนหลัง 3-6 เดือน
   - อัปโหลดใบอนุญาตประกอบธุรกิจ (ถ้ามี)

4. **Document Verification / การยืนยันเอกสาร**
   - OCR สกัดข้อมูลจากเอกสาร
   - ตรวจสอบความถูกต้องกับฐานข้อมูลราชการ
   - Auto-verify สำหรับเอกสารมาตรฐาน
   - Manual Review สำหรับเอกสารที่ระบบไม่สามารถยืนยันได้อัตโนมัติ

5. **Business Verification / การตรวจสอบธุรกิจ**
   - ตรวจสอบประเภทอุตสาหกรรม (High-risk / Low-risk)
   - ประเมินปริมาณธุรกรรมที่คาดการณ์
   - ตรวจสอบประวัติ Chargeback (ถ้าเคยมี Merchant Account ที่อื่น)
   - ตรวจสอบ MATCH List (Member Alert to Control High-risk)

6. **Underwriting Review / การพิจารณาอนุมัติ**
   - คำนวณ Risk Score ของร้านค้า
   - กำหนด Fee Tier (MDR%, Transaction Fee, Monthly Fee)
   - กำหนด Processing Limits (Daily/Monthly)
   - กำหนด Rolling Reserve % (ถ้าเป็น High-risk)

7. **Create Merchant Account / สร้างบัญชีร้านค้า**
   - สร้าง Merchant ID (MID) เฉพาะ
   - ตั้งค่า Fee Configuration
   - ตั้งค่า Payout Schedule (T+1, T+2, Weekly, etc.)
   - ตั้งค่า Settlement Currency

8. **Generate API Keys / สร้าง API Keys**
   - สร้าง Public Key (สำหรับ Client-side)
   - สร้าง Secret Key (สำหรับ Server-side)
   - สร้าง Webhook Signing Key (สำหรับยืนยัน Webhook)
   - เก็บ Secret Key แบบ Hashed ในฐานข้อมูล

9. **Setup Sandbox Environment / ตั้งค่าสภาพแวดล้อมทดสอบ**
   - สร้าง Sandbox API Keys แยกชุด
   - เตรียม Test Card Numbers
   - เปิด Sandbox Dashboard

10. **Send Welcome Email / ส่งอีเมลต้อนรับ**
    - ส่ง API Keys อย่างปลอดภัย
    - ส่ง Integration Documentation
    - ส่ง SDK Download Links
    - ส่ง Support Contact Information

---

### 2. Payment Processing Flow / Flow การประมวลผลการชำระเงิน

```
┌─────────────────┐
│  Create Payment │
│  Intent         │
│  - Amount       │
│  - Currency     │
│  - Merchant ID  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Authenticate   │
│  API Request    │
│  - Verify Key   │
│  - Check IP     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Auth  │  │Auth  │
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Return 401 Unauthorized
   │
   ▼
┌─────────────────┐
│  Validate       │
│  Payment Data   │
│  - Amount > 0   │
│  - Currency OK  │
│  - Idempotency  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Return Validation Error
   │
   ▼
┌─────────────────┐
│  Fraud Check    │
│  (Pre-Auth)     │
│  - Rule Engine  │
│  - ML Scoring   │
└────────┬────────┘
         │
    ┌────┴─────────┐
    │         │    │
    ▼         ▼    ▼
┌──────┐ ┌─────┐ ┌──────┐
│Allow │ │Review│ │Block │
└──┬───┘ └──┬──┘ └──┬───┘
   │        │       │
   │        │       └──► Decline Payment
   │        │
   │        └──► Queue for Manual Review
   │
   ▼
┌─────────────────┐
│  Validate Card  │
│  - Luhn Check   │
│  - BIN Lookup   │
│  - Expiry Check │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Return Card Error
   │
   ▼
┌─────────────────┐
│  3D Secure      │
│  Check          │
│  (3DS 2.0)      │
└────────┬────────┘
         │
    ┌────┴─────────┐
    │              │
    ▼              ▼
┌────────┐  ┌──────────┐
│Friction│  │Frictionless│
│less    │  │Challenge  │
│(Pass)  │  │Required   │
└──┬─────┘  └────┬─────┘
   │              │
   │              ▼
   │       ┌──────────┐
   │       │ Customer │
   │       │ Completes│
   │       │ 3DS Auth │
   │       └────┬─────┘
   │       ┌────┴────┐
   │       │         │
   │       ▼         ▼
   │    ┌──────┐  ┌──────┐
   │    │Pass  │  │Fail  │
   │    └──┬───┘  └──┬───┘
   │       │         │
   │       │         └──► Decline (3DS Failed)
   │       │
   ├───────┘
   │
   ▼
┌─────────────────┐
│  Send to        │
│  Card Network   │
│  (Visa/Master/  │
│   Amex/JCB)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Issuing Bank   │
│  Authorization  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Approve│ │Decline│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Return Decline Code
   │              (Insufficient Funds,
   │               Do Not Honor, etc.)
   │
   ▼
┌─────────────────┐
│  Store Auth     │
│  Code           │
│  - Auth Code    │
│  - Network Ref  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Capture        │
│  (Auto/Manual)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Payment │
│  Status         │
│  → "succeeded"  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Webhook   │
│  payment.       │
│  succeeded      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Record in      │
│  Settlement     │
│  Batch          │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Payment Intent / สร้าง Payment Intent**
   - รับข้อมูล Amount, Currency, Merchant ID
   - รับ Description, Metadata (optional)
   - สร้าง Unique Payment Intent ID (pi_xxx)
   - ตั้งสถานะเริ่มต้นเป็น `requires_payment_method`

2. **Authenticate API Request / ตรวจสอบสิทธิ์ API**
   - ตรวจสอบ API Key (Secret Key) ใน Header
   - ตรวจสอบ IP Whitelist (ถ้าตั้งค่าไว้)
   - ตรวจสอบ Rate Limit
   - ตรวจสอบ Merchant Account Status (Active)

3. **Validate Payment Data / ตรวจสอบข้อมูลการชำระเงิน**
   - ตรวจสอบ Amount > 0 และไม่เกิน Maximum
   - ตรวจสอบ Currency ที่รองรับ
   - ตรวจสอบ Idempotency Key (ป้องกันการเรียกซ้ำ)
   - ตรวจสอบ Merchant Processing Limits

4. **Fraud Check (Pre-Authorization) / ตรวจจับฉ้อโกง (ก่อนอนุมัติ)**
   - ผ่าน Rule Engine (Velocity Check, Amount Threshold, Country)
   - ผ่าน ML Model Scoring (Risk Score 0-100)
   - ตรวจสอบ Device Fingerprint
   - ตรวจสอบ IP Geolocation vs Card Country

5. **Validate Card / ตรวจสอบบัตร**
   - Luhn Algorithm Check (ตรวจสอบเลขบัตร)
   - BIN Lookup (ระบุ Issuing Bank, Card Brand, Card Type)
   - ตรวจสอบวันหมดอายุ
   - ตรวจสอบว่า Card Brand ที่ Merchant รองรับ

6. **3D Secure Check / ตรวจสอบ 3D Secure**
   - ส่ง 3DS Authentication Request ไปยัง Directory Server
   - หาก Frictionless → อนุมัติโดยไม่ต้องกรอก OTP
   - หาก Challenge → ส่ง Customer ไปยังหน้า 3DS ของ Issuing Bank
   - รับ 3DS Result (Authentication Value, ECI)

7. **Send to Card Network / ส่งไปยัง Card Network**
   - สร้าง Authorization Request Message (ISO 8583)
   - ส่งผ่าน Acquiring Bank → Card Network → Issuing Bank
   - รอ Response ภายใน Timeout ที่กำหนด (ปกติ 30 วินาที)

8. **Issuing Bank Authorization / ธนาคารผู้ออกบัตรอนุมัติ**
   - Issuing Bank ตรวจสอบ Available Credit/Balance
   - ตรวจสอบ Card Status (Active, Blocked, Expired)
   - ตรวจสอบ Transaction Limits ของ Cardholder
   - ส่ง Approval/Decline Code กลับมา

9. **Store Auth Code / จัดเก็บ Authorization Code**
   - บันทึก Authorization Code
   - บันทึก Network Transaction Reference
   - บันทึก AVS Result, CVV Result
   - อัปเดตสถานะเป็น `authorized`

10. **Capture / การเรียกเก็บเงิน**
    - Auto Capture: เรียกเก็บทันทีหลัง Authorization
    - Manual Capture: รอ Merchant เรียก Capture API
    - Partial Capture: เรียกเก็บบางส่วน (ถ้ารองรับ)
    - Auth จะหมดอายุใน 7 วัน (ถ้าไม่ Capture)

11. **Update Payment Status / อัปเดตสถานะการชำระเงิน**
    - อัปเดตสถานะเป็น `succeeded`
    - บันทึก Capture Reference
    - อัปเดต Merchant Balance (Pending Settlement)

12. **Send Webhook / ส่ง Webhook**
    - ส่ง Event `payment_intent.succeeded` ไปยัง Merchant
    - รวม Payment Details ใน Payload
    - Sign Payload ด้วย Webhook Signing Key

13. **Record in Settlement Batch / บันทึกใน Settlement Batch**
    - จัดกลุ่มธุรกรรมเข้า Settlement Batch ของวัน
    - คำนวณค่าธรรมเนียมเบื้องต้น

---

### 3. Checkout Flow / Flow การชำระเงินหน้าร้าน

```
┌─────────────────┐
│  Cart Summary   │
│  - Items        │
│  - Total Amount │
│  - Tax          │
│  - Shipping     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Initialize     │
│  Checkout       │
│  Session        │
│  (session_xxx)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Customer Info  │
│  - Email        │
│  - Billing Addr │
│  - Shipping Addr│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Payment Method │
│  Selection      │
│  ┌───────────┐  │
│  │ Credit    │  │
│  │ Card      │  │
│  ├───────────┤  │
│  │ Bank      │  │
│  │ Transfer  │  │
│  ├───────────┤  │
│  │ E-Wallet  │  │
│  │ (PromptPay│  │
│  │  TrueMoney│  │
│  │  LINE Pay)│  │
│  ├───────────┤  │
│  │ BNPL      │  │
│  │ (Buy Now  │  │
│  │  Pay Later)│ │
│  └───────────┘  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Tokenize       │
│  Payment Info   │
│  (Client-side)  │
│  - PCI Compliant│
│  - Token: tok_xx│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Submit Payment │
│  Token to       │
│  Server         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Process        │
│  Payment        │
│  (See Flow #2)  │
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
   │              & Retry Option
   │
   ▼
┌─────────────────┐
│  Confirmation   │
│  Page           │
│  - Payment ID   │
│  - Amount Paid  │
│  - Receipt      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Receipt   │
│  Email          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Redirect to    │
│  Merchant       │
│  Success URL    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Cart Summary / สรุปตะกร้าสินค้า**
   - แสดงรายการสินค้าและจำนวน
   - คำนวณ Subtotal, Tax, Shipping Fee
   - แสดง Total Amount ที่ต้องชำระ
   - แสดง Currency ที่ใช้ชำระ

2. **Initialize Checkout Session / เริ่มต้น Checkout Session**
   - Merchant สร้าง Checkout Session ผ่าน API
   - ระบบสร้าง Session ID (cs_xxx) มีอายุ 24 ชั่วโมง
   - ตั้งค่า Success URL และ Cancel URL
   - ตั้งค่า Payment Methods ที่อนุญาต

3. **Customer Info / ข้อมูลลูกค้า**
   - กรอกอีเมล (สำหรับส่ง Receipt)
   - กรอกที่อยู่ Billing (สำหรับ AVS Check)
   - กรอกที่อยู่จัดส่ง (ถ้ามีสินค้าจัดส่ง)
   - Auto-fill จาก Saved Customer Data (ถ้ามี)

4. **Payment Method Selection / เลือกวิธีชำระเงิน**
   - **Credit/Debit Card:** Visa, Mastercard, JCB, Amex
   - **Bank Transfer:** PromptPay QR, Internet Banking
   - **E-Wallet:** TrueMoney, LINE Pay, Rabbit LINE Pay
   - **BNPL:** Buy Now Pay Later (แบ่งจ่าย)
   - แสดงเฉพาะ Payment Methods ที่ Merchant เปิดใช้งาน

5. **Tokenize Payment Info / Tokenize ข้อมูลการชำระเงิน**
   - ข้อมูลบัตรถูกเก็บผ่าน Hosted Fields (iFrame) หรือ SDK
   - ข้อมูลบัตรถูก Tokenize ฝั่ง Client โดยตรง
   - Merchant Server ไม่ได้รับเลขบัตรจริง (PCI Compliant)
   - ได้ Payment Token (tok_xxx) กลับมา

6. **Submit Payment Token / ส่ง Payment Token ไปยัง Server**
   - Client ส่ง Token ไปยัง Merchant Server
   - Merchant Server เรียก Payment Gateway API พร้อม Token
   - ส่ง Checkout Session ID เพื่อผูกกับ Payment

7. **Process Payment / ประมวลผลการชำระเงิน**
   - ดำเนินตาม Payment Processing Flow (Flow #2)
   - สำหรับ Bank Transfer: สร้าง QR Code / Virtual Account
   - สำหรับ E-Wallet: Redirect ไปยังหน้าอนุมัติของ E-Wallet

8. **Confirmation Page / หน้ายืนยัน**
   - แสดง Payment ID / Transaction Reference
   - แสดงจำนวนเงินที่ชำระ
   - แสดงวิธีการชำระเงิน (masked)
   - แสดงปุ่ม Download Receipt

9. **Send Receipt Email / ส่งอีเมลใบเสร็จ**
   - ส่งใบเสร็จอิเล็กทรอนิกส์ไปยังอีเมลลูกค้า
   - รวมรายละเอียดการชำระเงิน
   - รวม Merchant Contact Info

10. **Redirect to Merchant / Redirect กลับไปยังร้านค้า**
    - Redirect ไปยัง Success URL ที่ Merchant กำหนด
    - ส่ง Session ID เป็น Query Parameter
    - Merchant ตรวจสอบสถานะ Session ผ่าน API

---

### 4. Refund Flow / Flow การคืนเงิน

```
┌─────────────────┐
│  Refund Request │
│  - Payment ID   │
│  - Amount       │
│  - Reason       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Authenticate   │
│  Merchant       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Refund Request │
│  - Payment Exists│
│  - Status OK    │
│  - Amount ≤ Paid│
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
   │              (already_refunded,
   │               amount_exceeds, etc.)
   │
   ▼
┌─────────────────┐
│  Check Refund   │
│  Policy         │
│  - Time Window  │
│  - Refund Limit │
│  - Merchant     │
│    Balance      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Reject Refund
   │
   ▼
┌─────────────────┐
│  Determine      │
│  Refund Type    │
│  ┌────────────┐ │
│  │Full Refund │ │
│  │(= Original)│ │
│  ├────────────┤ │
│  │Partial     │ │
│  │Refund      │ │
│  │(< Original)│ │
│  └────────────┘ │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Refund  │
│  Record         │
│  (re_xxx)       │
│  Status: pending│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Deduct from    │
│  Merchant       │
│  Balance        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Refund to │
│  Card Network / │
│  Payment Method │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Success│ │Failed│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Retry / Manual Review
   │
   ▼
┌─────────────────┐
│  Credit Back to │
│  Customer       │
│  - Card: 5-10   │
│    business days│
│  - Bank: 1-3    │
│    business days│
│  - Wallet:      │
│    Instant      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Records │
│  - Refund Status│
│    → succeeded  │
│  - Payment      │
│    Status Update│
│  - Merchant     │
│    Balance      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Webhook   │
│  refund.        │
│  succeeded      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify         │
│  Customer       │
│  (Email/SMS)    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Refund Request / คำขอคืนเงิน**
   - Merchant ส่งคำขอคืนเงินผ่าน API หรือ Dashboard
   - ระบุ Payment ID ที่ต้องการคืนเงิน
   - ระบุจำนวนเงิน (เท่ากับหรือน้อยกว่ายอดที่จ่าย)
   - ระบุเหตุผลการคืนเงิน (duplicate, fraudulent, requested_by_customer, etc.)

2. **Authenticate Merchant / ตรวจสอบสิทธิ์ร้านค้า**
   - ตรวจสอบ API Key
   - ตรวจสอบว่า Payment เป็นของ Merchant ที่ร้องขอ

3. **Validate Refund Request / ตรวจสอบคำขอคืนเงิน**
   - ตรวจสอบว่า Payment มีอยู่จริง
   - ตรวจสอบว่า Payment Status = `succeeded`
   - ตรวจสอบว่า Refund Amount ≤ (Paid Amount - Previously Refunded)
   - ตรวจสอบว่าไม่มี Refund ซ้ำ (Idempotency)

4. **Check Refund Policy / ตรวจสอบนโยบายคืนเงิน**
   - ตรวจสอบ Time Window (เช่น ภายใน 180 วัน)
   - ตรวจสอบ Refund Limit ของ Merchant (Daily/Monthly)
   - ตรวจสอบ Merchant Balance เพียงพอ
   - ตรวจสอบ Fraud Flag บน Payment

5. **Determine Refund Type / กำหนดประเภทการคืนเงิน**
   - **Full Refund:** คืนเต็มจำนวน = จำนวนที่จ่าย
   - **Partial Refund:** คืนบางส่วน < จำนวนที่จ่าย
   - สามารถทำ Partial Refund หลายครั้งได้ (ไม่เกินยอดเดิม)

6. **Create Refund Record / สร้างบันทึกการคืนเงิน**
   - สร้าง Refund ID (re_xxx)
   - ตั้งสถานะ `pending`
   - บันทึก Refund Amount, Reason, Metadata

7. **Deduct from Merchant Balance / หักจากยอด Merchant**
   - หักจำนวนเงินคืนจาก Merchant Balance
   - หักค่าธรรมเนียม Refund (ถ้ามี)
   - อัปเดต Pending Settlement

8. **Send Refund to Card Network / ส่งคำขอคืนเงินไปยัง Card Network**
   - สร้าง Refund Request ไปยัง Card Network
   - อ้างอิง Original Authorization Code
   - สำหรับ E-Wallet/Bank Transfer: ส่งคำขอไปยัง Provider โดยตรง

9. **Credit Back to Customer / คืนเงินกลับไปยังลูกค้า**
   - **Credit/Debit Card:** 5-10 วันทำการ (ขึ้นอยู่กับ Issuing Bank)
   - **Bank Transfer:** 1-3 วันทำการ
   - **E-Wallet:** ทันที (Instant Refund)

10. **Update Records / อัปเดตบันทึก**
    - อัปเดต Refund Status → `succeeded`
    - อัปเดต Payment Status → `refunded` หรือ `partially_refunded`
    - อัปเดต Merchant Balance
    - อัปเดต Settlement Batch

11. **Send Webhook / ส่ง Webhook**
    - ส่ง Event `refund.succeeded` ไปยัง Merchant
    - รวม Refund Details ใน Payload

12. **Notify Customer / แจ้งเตือนลูกค้า**
    - ส่ง Email/SMS แจ้งการคืนเงิน
    - แจ้ง Expected Timeline ที่เงินจะเข้าบัญชี

---

### 5. Recurring Payment / Subscription Flow / Flow การชำระเงินแบบ Recurring

```
┌─────────────────┐
│  Create         │
│  Subscription   │
│  Plan           │
│  - Price        │
│  - Interval     │
│  - Trial Days   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Customer       │
│  Subscribes     │
│  - Select Plan  │
│  - Provide      │
│    Payment      │
│    Method       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Setup Mandate  │
│  / Save Card    │
│  - Tokenize Card│
│  - Store Token  │
│  - Get Consent  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  First Payment  │
│  (or Start      │
│   Free Trial)   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Success│ │Failed│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Subscription Not Created
   │
   ▼
┌─────────────────┐
│  Subscription   │
│  Active         │
│  Status: active │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────┐
│          Recurring Cycle            │
│                                     │
│  ┌─────────────────┐               │
│  │  Schedule Next  │               │
│  │  Payment        │               │
│  │  (Cron Job)     │               │
│  └────────┬────────┘               │
│           │                         │
│           ▼                         │
│  ┌─────────────────┐               │
│  │  Generate       │               │
│  │  Invoice        │               │
│  └────────┬────────┘               │
│           │                         │
│           ▼                         │
│  ┌─────────────────┐               │
│  │  Charge Saved   │               │
│  │  Payment Method │               │
│  └────────┬────────┘               │
│           │                         │
│      ┌────┴────┐                   │
│      │         │                   │
│      ▼         ▼                   │
│  ┌──────┐  ┌──────┐               │
│  │Success│ │Failed│               │
│  └──┬───┘  └──┬───┘               │
│     │         │                    │
│     │         ▼                    │
│     │  ┌─────────────────┐        │
│     │  │  Retry Logic    │        │
│     │  │  Attempt 1: +1d │        │
│     │  │  Attempt 2: +3d │        │
│     │  │  Attempt 3: +5d │        │
│     │  └────────┬────────┘        │
│     │           │                  │
│     │      ┌────┴────┐            │
│     │      │         │            │
│     │      ▼         ▼            │
│     │  ┌──────┐  ┌──────┐        │
│     │  │Success│ │All   │        │
│     │  │(Retry)│ │Failed│        │
│     │  └──┬───┘  └──┬───┘        │
│     │     │         │             │
│     │     │         ▼             │
│     │     │  ┌─────────────────┐  │
│     │     │  │  Dunning        │  │
│     │     │  │  Process        │  │
│     │     │  │  - Email #1     │  │
│     │     │  │  - Email #2     │  │
│     │     │  │  - Email #3     │  │
│     │     │  │  - Final Notice │  │
│     │     │  └────────┬────────┘  │
│     │     │           │           │
│     │     │      ┌────┴────┐     │
│     │     │      │         │     │
│     │     │      ▼         ▼     │
│     │     │  ┌──────┐  ┌──────┐  │
│     │     │  │Card  │  │No    │  │
│     │     │  │Updated│ │Action│  │
│     │     │  └──┬───┘  └──┬───┘  │
│     │     │     │         │      │
│     │     │     │         ▼      │
│     │     │     │  ┌──────────┐  │
│     │     │     │  │Cancel    │  │
│     │     │     │  │Subscript.│  │
│     │     │     │  └──────────┘  │
│     │     │     │                │
│     ├─────┼─────┘                │
│     │     │                      │
│     ▼     ▼                      │
│  ┌─────────────────┐            │
│  │  Payment        │            │
│  │  Recorded       │            │
│  │  → Next Cycle   │            │
│  └─────────────────┘            │
│                                  │
└──────────────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Subscription Plan / สร้างแผนสมาชิก**
   - กำหนดราคา (Price) และสกุลเงิน
   - กำหนดรอบการชำระ (daily, weekly, monthly, yearly)
   - กำหนดจำนวนวัน Trial (ถ้ามี)
   - กำหนด Billing Anchor Date (วันตัดรอบ)

2. **Customer Subscribes / ลูกค้าสมัครสมาชิก**
   - เลือกแผนที่ต้องการ
   - กรอกข้อมูลการชำระเงิน
   - ยอมรับ Terms & Conditions
   - ยินยอมให้หักเงินอัตโนมัติ (Mandate)

3. **Setup Mandate / Save Card / ตั้งค่า Mandate**
   - Tokenize ข้อมูลบัตรและจัดเก็บ Token
   - บันทึก Card Token สำหรับการใช้งานในอนาคต
   - ได้รับ Consent จากลูกค้าสำหรับ Recurring Charge
   - ตรวจสอบบัตรด้วย Zero-amount Authorization

4. **First Payment / การชำระเงินครั้งแรก**
   - ถ้ามี Trial Period: บันทึก Subscription โดยยังไม่ Charge
   - ถ้าไม่มี Trial: Charge ทันที
   - ดำเนินตาม Payment Processing Flow
   - ถ้าชำระไม่สำเร็จ: ไม่สร้าง Subscription

5. **Subscription Active / Subscription เปิดใช้งาน**
   - สถานะ Subscription = `active`
   - บันทึก Current Period Start/End
   - ตั้ง Schedule สำหรับ Next Payment

6. **Schedule Next Payment / ตั้งเวลาชำระเงินรอบถัดไป**
   - Cron Job ตรวจสอบ Subscription ที่ถึงกำหนดชำระ
   - สร้าง Invoice ล่วงหน้า (3-7 วัน)
   - ส่ง Upcoming Payment Notification ให้ลูกค้า

7. **Generate Invoice / สร้าง Invoice**
   - สร้าง Invoice Number
   - คำนวณยอดรวม (Plan Price + Add-ons - Discounts)
   - ระบุ Due Date
   - ส่ง Invoice Email ให้ลูกค้า

8. **Charge Saved Payment Method / เรียกเก็บเงินจาก Payment Method ที่บันทึกไว้**
   - ใช้ Stored Card Token ทำการ Charge
   - ทำ Merchant-initiated Transaction (MIT)
   - ใช้ 3DS Exemption (Recurring Payment Exemption)

9. **Retry Logic / ตรรกะการลองใหม่**
   - **Attempt 1:** ลองใหม่หลังจาก 1 วัน
   - **Attempt 2:** ลองใหม่หลังจาก 3 วัน
   - **Attempt 3:** ลองใหม่หลังจาก 5 วัน
   - Smart Retry: เลือกเวลาที่มีโอกาสสำเร็จสูง (เช่น วันเงินเดือนออก)

10. **Dunning Process / กระบวนการติดตามหนี้**
    - **Email #1 (Day 1):** แจ้งเตือน "การชำระเงินไม่สำเร็จ"
    - **Email #2 (Day 3):** แจ้งเตือน "กรุณาอัปเดตวิธีชำระเงิน"
    - **Email #3 (Day 7):** แจ้งเตือน "บริการจะถูกระงับใน X วัน"
    - **Final Notice (Day 14):** แจ้งเตือน "บริการถูกยกเลิก"
    - หาก Customer อัปเดตบัตรใหม่: ลอง Charge อีกครั้ง

11. **Cancel Subscription / ยกเลิก Subscription**
    - ถ้า Dunning ไม่สำเร็จ: อัปเดตสถานะเป็น `canceled`
    - ส่ง Cancellation Email
    - ส่ง Webhook `subscription.canceled`
    - ระงับการเข้าถึงบริการ

---

### 6. Settlement Flow / Flow การชำระเงินให้ร้านค้า (Settlement)

```
┌─────────────────┐
│  Settlement     │
│  Trigger        │
│  (End of Day /  │
│   Scheduled)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Batch          │
│  Transactions   │
│  - Captured     │
│    Payments     │
│  - Refunds      │
│  - Chargebacks  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate Fees │
│  per Merchant   │
│  - MDR %        │
│  - Txn Fee      │
│  - Monthly Fee  │
│  - Chargeback   │
│    Fee          │
│  - Refund Fee   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate Net  │
│  Settlement     │
│                 │
│  Gross Amount   │
│  - Refunds      │
│  - Fees         │
│  - Rolling      │
│    Reserve      │
│  ─────────────  │
│  = Net Amount   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply Rolling  │
│  Reserve        │
│  (if High-risk) │
│  - Hold X% for  │
│    N days       │
│  - Release Old  │
│    Reserve      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Settlement     │
│  Report         │
│  - Per Merchant │
│  - Summary      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Initiate Bank  │
│  Transfer       │
│  - ACH / SWIFT  │
│  - Local Bank   │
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
   │         └──► Retry / Alert Ops Team
   │
   ▼
┌─────────────────┐
│  Reconciliation │
│  - Match with   │
│    Bank Stmt    │
│  - Identify     │
│    Discrepancy  │
│  - Auto-resolve │
│    or Flag      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Merchant│
│  Balance        │
│  - Available    │
│  - Pending      │
│  - Reserved     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Settlement│
│  Notification   │
│  & Report       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Webhook   │
│  payout.paid    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Settlement Trigger / เริ่มกระบวนการ Settlement**
   - ระบบทำ Settlement อัตโนมัติตาม Schedule (เช่น ทุกเที่ยงคืน)
   - แยกตาม Settlement Cycle ของ Merchant (T+1, T+2, Weekly)
   - สามารถ Trigger ด้วยมือได้ผ่าน Admin Dashboard

2. **Batch Transactions / รวมธุรกรรมเป็น Batch**
   - รวมธุรกรรม Captured Payments ทั้งหมดในรอบ
   - รวมรายการ Refunds ที่เกิดขึ้น
   - รวมรายการ Chargebacks / Disputes
   - จัดกลุ่มตาม Merchant ID

3. **Calculate Fees / คำนวณค่าธรรมเนียม**
   - **MDR (Merchant Discount Rate):** เช่น 2.9% ของยอดธุรกรรม
   - **Transaction Fee:** เช่น ฿10 ต่อธุรกรรม
   - **Monthly Fee:** ค่าบริการรายเดือน (ถ้ามี)
   - **Chargeback Fee:** ค่าธรรมเนียม Chargeback (เช่น ฿500/รายการ)
   - **Refund Fee:** ค่าธรรมเนียม Refund (ถ้ามี)
   - **Cross-border Fee:** ค่าธรรมเนียมข้ามประเทศ (ถ้ามี)

4. **Calculate Net Settlement / คำนวณยอด Settlement สุทธิ**
   - Gross Amount (ยอดรวมธุรกรรม)
   - ลบ Refund Amount (ยอดคืนเงิน)
   - ลบ Total Fees (ค่าธรรมเนียมทั้งหมด)
   - ลบ Rolling Reserve (ส่วนกัน)
   - = Net Settlement Amount (ยอดสุทธิที่จ่าย Merchant)

5. **Apply Rolling Reserve / จัดการ Rolling Reserve**
   - สำหรับ Merchant ที่เป็น High-risk: หัก X% (เช่น 5-10%) จากทุกรอบ
   - เก็บไว้ N วัน (เช่น 90-180 วัน) แล้วปล่อยคืน
   - คืน Reserve เก่าที่ครบกำหนดในรอบนี้
   - Reserve ใช้เป็นหลักประกัน Chargeback

6. **Generate Settlement Report / สร้างรายงาน Settlement**
   - รายงานแยกตาม Merchant แต่ละราย
   - สรุป Transaction Count, Gross, Fees, Net
   - สรุป Refund Count และ Amount
   - สรุป Chargeback Count และ Amount

7. **Initiate Bank Transfer / เริ่มการโอนเงิน**
   - ส่งคำสั่งโอนเงินไปยังธนาคาร
   - ใช้ ACH (ในสหรัฐ), SWIFT (ข้ามประเทศ), หรือ Local Bank Transfer
   - Batch Transfer สำหรับหลาย Merchants พร้อมกัน
   - รอ Bank Processing Time (1-3 วันทำการ)

8. **Reconciliation / การกระทบยอด**
   - เปรียบเทียบข้อมูลธุรกรรมกับ Bank Statement
   - ระบุรายการที่ไม่ตรงกัน (Discrepancy)
   - Auto-resolve สำหรับ Timing Differences เล็กน้อย
   - Flag และส่ง Alert สำหรับ Discrepancy ใหญ่

9. **Update Merchant Balance / อัปเดตยอด Merchant**
   - ย้ายจาก Pending Balance → Available Balance
   - อัปเดต Reserved Amount
   - อัปเดต Lifetime Volume, Lifetime Fees

10. **Send Settlement Notification / ส่งการแจ้งเตือน Settlement**
    - ส่ง Email รายงาน Settlement ให้ Merchant
    - แนบ Settlement Report (PDF/CSV)
    - ส่ง Webhook Event `payout.paid`
    - อัปเดตใน Merchant Dashboard

---

### 7. Dispute / Chargeback Flow / Flow การจัดการข้อพิพาท

```
┌─────────────────┐
│  Cardholder     │
│  Files Dispute  │
│  with Issuing   │
│  Bank           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Card Network   │
│  Sends Dispute  │
│  to Acquirer    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Receive        │
│  Dispute        │
│  Notification   │
│  - Reason Code  │
│  - Amount       │
│  - Deadline     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Provisional    │
│  Debit from     │
│  Merchant       │
│  Balance        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify Merchant│
│  - Dispute Info │
│  - Evidence     │
│    Deadline     │
│  - Amount       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Merchant       │
│  Decision       │
│  ┌────────────┐ │
│  │Accept      │ │
│  │Dispute     │ │
│  ├────────────┤ │
│  │Challenge   │ │
│  │Dispute     │ │
│  └────────────┘ │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌─────────────────┐
│Accept│  │  Evidence       │
│      │  │  Collection     │
└──┬───┘  │  - Receipt      │
   │      │  - Delivery     │
   │      │    Proof        │
   │      │  - Customer     │
   │      │    Communication│
   │      │  - Refund Policy│
   │      │  - AVS/CVV      │
   │      │    Results      │
   │      └────────┬────────┘
   │               │
   │               ▼
   │      ┌─────────────────┐
   │      │  Submit         │
   │      │  Evidence to    │
   │      │  Card Network   │
   │      └────────┬────────┘
   │               │
   │               ▼
   │      ┌─────────────────┐
   │      │  Card Network   │
   │      │  Reviews        │
   │      │  Evidence       │
   │      │  (30-75 days)   │
   │      └────────┬────────┘
   │               │
   │          ┌────┴────┐
   │          │         │
   │          ▼         ▼
   │      ┌──────┐  ┌──────┐
   │      │Won   │  │Lost  │
   │      │(Merch│  │(Card-│
   │      │ant)  │  │holder)│
   │      └──┬───┘  └──┬───┘
   │         │         │
   │         ▼         │
   │  ┌───────────┐   │
   │  │Reverse    │   │
   │  │Provisional│   │
   │  │Debit      │   │
   │  └───────────┘   │
   │                   │
   ├───────────────────┘
   │
   ▼
┌─────────────────┐
│  Adjust Merchant│
│  Balance        │
│  - Final Debit  │
│    (if lost)    │
│  - Reverse      │
│    (if won)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Records │
│  - Dispute      │
│    Status       │
│  - Chargeback   │
│    Rate         │
│  - Risk Profile │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Webhook   │
│  dispute.       │
│  closed         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Cardholder Files Dispute / ผู้ถือบัตรเปิด Dispute**
   - ผู้ถือบัตรติดต่อ Issuing Bank ร้องเรียนธุรกรรม
   - สาเหตุ: ไม่ได้สั่งซื้อ, ไม่ได้รับสินค้า, สินค้าไม่ตรงปก, ถูกเรียกเก็บเงินซ้ำ, ฉ้อโกง
   - Issuing Bank เปิด Case และส่ง Dispute ไปยัง Card Network

2. **Card Network Sends Dispute / Card Network ส่ง Dispute**
   - Card Network (Visa/Mastercard) ส่ง Dispute Notification ไปยัง Acquiring Bank
   - ระบุ Reason Code (เช่น Visa 13.1 - Merchandise Not Received)
   - กำหนด Deadline สำหรับการตอบกลับ (ปกติ 7-30 วัน)

3. **Receive Dispute Notification / รับแจ้ง Dispute**
   - ระบบรับ Dispute จาก Acquiring Bank
   - สร้าง Dispute Record (dp_xxx)
   - บันทึก Reason Code, Amount, Deadline
   - ตรวจสอบ Original Payment ที่เกี่ยวข้อง

4. **Provisional Debit / หักเงินชั่วคราว**
   - หักจำนวนเงิน Dispute จาก Merchant Balance ทันที
   - หักค่าธรรมเนียม Chargeback (เช่น ฿500-฿1,500)
   - เงินถูก Hold จนกว่าจะมีผลตัดสิน

5. **Notify Merchant / แจ้งเตือนร้านค้า**
   - ส่ง Email แจ้ง Dispute พร้อมรายละเอียด
   - แจ้ง Reason Code และคำอธิบาย
   - แจ้ง Deadline สำหรับการส่งหลักฐาน
   - ส่ง Webhook `dispute.created`

6. **Merchant Decision / การตัดสินใจของร้านค้า**
   - **Accept:** ยอมรับ Dispute (เงินถูกคืนให้ผู้ถือบัตร)
   - **Challenge:** ส่งหลักฐานโต้แย้ง

7. **Evidence Collection / รวบรวมหลักฐาน**
   - **Receipt/Invoice:** ใบเสร็จ/ใบแจ้งหนี้
   - **Delivery Proof:** หลักฐานการจัดส่ง (Tracking Number, Signature)
   - **Customer Communication:** บันทึกการสื่อสารกับลูกค้า
   - **Refund Policy:** นโยบายคืนเงิน/เปลี่ยนสินค้า
   - **AVS/CVV Results:** ผลตรวจสอบที่อยู่และ CVV
   - **3DS Authentication:** หลักฐานการ Authenticate ด้วย 3DS

8. **Submit Evidence / ส่งหลักฐาน**
   - Merchant อัปโหลดหลักฐานผ่าน Dashboard หรือ API
   - ระบบ Package หลักฐานตาม Format ของ Card Network
   - ส่งไปยัง Card Network ก่อน Deadline

9. **Card Network Reviews / Card Network พิจารณา**
   - Card Network ตรวจสอบหลักฐานจากทั้งสองฝ่าย
   - ระยะเวลาพิจารณา: 30-75 วัน
   - ตัดสินผลว่าเข้าข้างฝ่ายใด

10. **Resolution / ผลตัดสิน**
    - **Won (Merchant):** Reverse Provisional Debit → เงินกลับเข้า Merchant Balance
    - **Lost (Cardholder):** Provisional Debit เป็น Final → เงินคืนผู้ถือบัตร
    - ค่าธรรมเนียม Chargeback ไม่คืน (ไม่ว่าจะแพ้หรือชนะ)

11. **Adjust Merchant Balance / ปรับยอด Merchant**
    - อัปเดต Available Balance ตามผลตัดสิน
    - อัปเดต Chargeback Rate (จำนวน Chargeback / จำนวนธุรกรรม)
    - หาก Chargeback Rate > 1%: แจ้งเตือน Merchant
    - หาก Chargeback Rate > 2%: เข้า Monitoring Program ของ Card Network

12. **Update Records & Webhook / อัปเดตบันทึกและส่ง Webhook**
    - อัปเดต Dispute Status → `won` หรือ `lost`
    - อัปเดต Merchant Risk Profile
    - ส่ง Webhook `dispute.closed`
    - บันทึก Audit Log

---

### 8. Payout Flow / Flow การจ่ายเงินให้ร้านค้า

```
┌─────────────────┐
│  Payout         │
│  Trigger        │
│  - Scheduled    │
│  - Manual       │
│  - Instant      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Merchant │
│  Balance        │
│  - Available    │
│    Balance      │
│  - Minimum      │
│    Payout       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Balance│ │Below │
│≥ Min │  │Min   │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Skip Payout
   │              (Try Next Cycle)
   │
   ▼
┌─────────────────┐
│  Verify Bank    │
│  Account        │
│  - Account No.  │
│  - Routing No.  │
│  - Account Name │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Hold Payout
   │              & Alert Merchant
   │
   ▼
┌─────────────────┐
│  Calculate      │
│  Payout Amount  │
│  Available Bal. │
│  - Pending      │
│    Disputes     │
│  - Hold Amount  │
│  ─────────────  │
│  = Payout Amt   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Payout  │
│  Record         │
│  (po_xxx)       │
│  Status: pending│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Deduct from    │
│  Merchant       │
│  Available      │
│  Balance        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Initiate Bank  │
│  Transfer       │
│  - ACH/Wire     │
│  - FPS/PromptPay│
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Success│ │Failed│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Reverse Balance
   │              & Retry
   │
   ▼
┌─────────────────┐
│  Payout         │
│  Confirmation   │
│  - Bank Ref No. │
│  - Settled Date │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Records │
│  - Payout Status│
│    → paid       │
│  - Merchant     │
│    Balance      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Webhook   │
│  payout.paid    │
│  + Notification │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Payout Trigger / เริ่มการจ่ายเงิน**
   - **Scheduled:** อัตโนมัติตาม Schedule (T+1, T+2, Weekly, Monthly)
   - **Manual:** Merchant ร้องขอผ่าน Dashboard หรือ API
   - **Instant:** จ่ายทันที (มีค่าธรรมเนียมเพิ่ม)

2. **Check Merchant Balance / ตรวจสอบยอด Merchant**
   - ตรวจสอบ Available Balance
   - ตรวจสอบ Minimum Payout Threshold (เช่น ฿500)
   - ถ้ายอดต่ำกว่า Minimum: ข้ามไปรอบถัดไป

3. **Verify Bank Account / ตรวจสอบบัญชีธนาคาร**
   - ตรวจสอบ Bank Account Number ที่ลงทะเบียน
   - ตรวจสอบ Account Name ตรงกับ Business Name
   - ตรวจสอบ Bank Account Status (Active)
   - หากข้อมูลไม่ถูกต้อง: Hold Payout และแจ้ง Merchant

4. **Calculate Payout Amount / คำนวณจำนวนเงินที่จ่าย**
   - เริ่มจาก Available Balance
   - หัก Pending Disputes Amount
   - หัก Hold Amount (ถ้ามี)
   - = Payout Amount สุทธิ

5. **Create Payout Record / สร้างบันทึก Payout**
   - สร้าง Payout ID (po_xxx)
   - ตั้งสถานะ `pending`
   - บันทึก Amount, Currency, Bank Account

6. **Deduct from Merchant Balance / หักจากยอด Merchant**
   - หัก Payout Amount จาก Available Balance
   - อัปเดต Balance Breakdown (Available, Pending, Reserved)

7. **Initiate Bank Transfer / เริ่มการโอนเงิน**
   - สร้างคำสั่งโอนเงินไปยังธนาคาร
   - ใช้ ACH, Wire Transfer, FPS, หรือ PromptPay
   - Instant Payout: ใช้ Real-time Payment Rails
   - Standard Payout: Batch Processing

8. **Payout Confirmation / ยืนยัน Payout**
   - รับ Bank Reference Number
   - บันทึก Settled Date
   - ยืนยันจำนวนเงินที่โอนจริง

9. **Update Records / อัปเดตบันทึก**
   - อัปเดต Payout Status → `paid`
   - อัปเดต Merchant Balance (Final)
   - อัปเดต Payout History

10. **Send Webhook & Notification / ส่ง Webhook และการแจ้งเตือน**
    - ส่ง Webhook `payout.paid`
    - ส่ง Email แจ้ง Payout สำเร็จ พร้อมรายละเอียด
    - อัปเดตใน Merchant Dashboard

---

### 9. Fraud Detection Flow / Flow การตรวจจับฉ้อโกง

```
┌─────────────────┐
│  Payment        │
│  Request        │
│  Received       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Collect Data   │
│  Points         │
│  - IP Address   │
│  - Device Info  │
│  - Card BIN     │
│  - Email        │
│  - Amount       │
│  - Billing Addr │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Rule Engine    │
│  Checks         │
│  ┌────────────┐ │
│  │Velocity    │ │
│  │ - N txns in│ │
│  │   X mins   │ │
│  ├────────────┤ │
│  │Amount      │ │
│  │ - Threshold│ │
│  │ - Unusual  │ │
│  ├────────────┤ │
│  │Geography   │ │
│  │ - IP ≠ Card│ │
│  │   Country  │ │
│  ├────────────┤ │
│  │Blacklist   │ │
│  │ - Card     │ │
│  │ - IP       │ │
│  │ - Email    │ │
│  │ - Device   │ │
│  ├────────────┤ │
│  │Pattern     │ │
│  │ - Card     │ │
│  │   Testing  │ │
│  │ - BIN Att. │ │
│  └────────────┘ │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  ML Scoring     │
│  Model          │
│  - Feature      │
│    Extraction   │
│  - Risk Score   │
│    (0-100)      │
│  - Behavioral   │
│    Analysis     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Combine        │
│  Scores         │
│  Rule + ML      │
│  = Final Score  │
└────────┬────────┘
         │
    ┌────┴──────────┐
    │       │       │
    ▼       ▼       ▼
┌──────┐ ┌─────┐ ┌──────┐
│Low   │ │Med  │ │High  │
│Risk  │ │Risk │ │Risk  │
│(0-30)│ │31-70│ │71-100│
└──┬───┘ └──┬──┘ └──┬───┘
   │        │       │
   ▼        ▼       ▼
┌──────┐ ┌─────┐ ┌──────┐
│Allow │ │3DS  │ │Block │
│      │ │Chall│ │      │
│      │ │enge │ │      │
└──┬───┘ └──┬──┘ └──┬───┘
   │        │       │
   │        │       ▼
   │        │  ┌─────────────────┐
   │        │  │  Decline        │
   │        │  │  Payment        │
   │        │  │  Reason: fraud  │
   │        │  └────────┬────────┘
   │        │           │
   │        │           ▼
   │        │  ┌─────────────────┐
   │        │  │  Add to         │
   │        │  │  Watchlist      │
   │        │  └─────────────────┘
   │        │
   │        ▼
   │  ┌─────────────────┐
   │  │  3D Secure      │
   │  │  Challenge      │
   │  │  (OTP/Biometric)│
   │  └────────┬────────┘
   │      ┌────┴────┐
   │      │         │
   │      ▼         ▼
   │  ┌──────┐  ┌──────┐
   │  │Pass  │  │Fail  │
   │  └──┬───┘  └──┬───┘
   │     │         │
   │     │         └──► Decline + Alert
   │     │
   ├─────┘
   │
   ▼
┌─────────────────┐
│  Continue       │
│  Payment        │
│  Processing     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Log Fraud      │
│  Decision       │
│  - Score        │
│  - Rules Hit    │
│  - Decision     │
│  - Timestamp    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Alert Team     │
│  (if suspicious)│
│  - Slack/Email  │
│  - Dashboard    │
│    Alert        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Feed Back to   │
│  ML Model       │
│  (for Training) │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Payment Request Received / รับคำขอชำระเงิน**
   - ทุก Payment Request จะถูกส่งผ่าน Fraud Detection Engine
   - ทำงานแบบ Real-time (< 100ms)
   - ทำงาน Asynchronous กับ Payment Flow หลัก

2. **Collect Data Points / เก็บข้อมูลประกอบ**
   - **IP Address:** ที่อยู่ IP ของ Request
   - **Device Fingerprint:** Browser, OS, Screen Resolution, Language
   - **Card BIN:** 6 ตัวแรกของเลขบัตร (ระบุ Issuing Bank, Country)
   - **Email:** ตรวจสอบ Domain, Format, Age
   - **Amount:** จำนวนเงิน
   - **Billing Address:** ที่อยู่สำหรับ AVS Check

3. **Rule Engine Checks / ตรวจสอบด้วย Rule Engine**
   - **Velocity Check:** จำนวนธุรกรรมในช่วงเวลา (เช่น > 5 ครั้ง/ชั่วโมง)
   - **Amount Threshold:** ธุรกรรมเกินจำนวนปกติ
   - **Geography Mismatch:** IP อยู่คนละประเทศกับ Card Issuing Country
   - **Blacklist Check:** ตรวจสอบ Card, IP, Email, Device ใน Blacklist
   - **Card Testing Pattern:** พยายามหลายครั้งด้วยยอดเล็ก (card testing attack)
   - **BIN Attack:** ใช้ BIN เดียวกันหลายเลขบัตร

4. **ML Scoring Model / โมเดล ML ให้คะแนน**
   - สกัด Features จากข้อมูลทั้งหมด
   - ผ่าน Trained ML Model (Gradient Boosting, Neural Network)
   - คำนวณ Risk Score 0-100
   - Behavioral Analysis: เปรียบเทียบกับ Pattern ปกติ

5. **Combine Scores / รวมคะแนน**
   - รวม Rule Engine Score + ML Score = Final Risk Score
   - ใช้ Weighted Average หรือ Ensemble Method
   - **Low Risk (0-30):** Allow → ดำเนินการต่อ
   - **Medium Risk (31-70):** Challenge → ขอ 3DS Authentication
   - **High Risk (71-100):** Block → Decline ทันที

6. **3D Secure Challenge / ท้าทาย 3D Secure**
   - สำหรับธุรกรรม Medium Risk: ส่ง 3DS Challenge
   - ลูกค้าต้องกรอก OTP หรือใช้ Biometric
   - ถ้าผ่าน: ดำเนินการชำระเงินต่อ
   - ถ้าไม่ผ่าน: Decline + Alert

7. **Block / Decline / ปฏิเสธ**
   - สำหรับธุรกรรม High Risk: ปฏิเสธทันที
   - Return Decline Reason: `fraud_suspected`
   - เพิ่ม Card/IP/Email เข้า Watchlist

8. **Log Fraud Decision / บันทึกการตัดสินใจ**
   - บันทึก Risk Score, Rules ที่ Trigger, Final Decision
   - บันทึก Timestamp, Merchant ID, Payment ID
   - ใช้สำหรับ Reporting และ Audit

9. **Alert Team / แจ้งเตือนทีม**
   - แจ้งเตือนผ่าน Slack/Email สำหรับธุรกรรมที่น่าสงสัย
   - แสดง Alert บน Fraud Dashboard
   - Trigger Manual Review Queue (ถ้าจำเป็น)

10. **Feed Back to ML Model / ส่งข้อมูลกลับ ML Model**
    - บันทึก Outcome ของธุรกรรม (Legitimate/Fraudulent)
    - ใช้ข้อมูล Chargeback/Dispute เป็น Label
    - Retrain Model เป็นระยะเพื่อเพิ่มความแม่นยำ

---

### 10. Webhook / Callback Flow / Flow ระบบ Webhook

```
┌─────────────────┐
│  Event Trigger  │
│  - payment.     │
│    succeeded    │
│  - refund.      │
│    succeeded    │
│  - dispute.     │
│    created      │
│  - payout.paid  │
│  - subscription.│
│    updated      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Event   │
│  Record         │
│  (evt_xxx)      │
│  - Event Type   │
│  - Payload      │
│  - Timestamp    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Lookup Merchant│
│  Webhook Config │
│  - Endpoint URL │
│  - Signing Key  │
│  - Active Events│
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Config│  │No    │
│Exists│  │Config│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Log & Skip
   │
   ▼
┌─────────────────┐
│  Build Payload  │
│  {              │
│   id: evt_xxx,  │
│   type: "...",  │
│   data: {...},  │
│   created: ts   │
│  }              │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Sign Payload   │
│  HMAC-SHA256    │
│  (Webhook Key)  │
│  → Signature    │
│    Header       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send HTTP POST │
│  to Merchant    │
│  Endpoint       │
│  Headers:       │
│  - Content-Type │
│  - Signature    │
│  - Event-Type   │
│  Timeout: 30s   │
└────────┬────────┘
         │
    ┌────┴────────┐
    │             │
    ▼             ▼
┌───────┐  ┌──────────┐
│2xx OK │  │Non-2xx / │
│       │  │Timeout   │
└──┬────┘  └────┬─────┘
   │            │
   │            ▼
   │     ┌─────────────────┐
   │     │  Retry Logic    │
   │     │  (Exponential   │
   │     │   Backoff)      │
   │     │                 │
   │     │  Retry 1: 1 min │
   │     │  Retry 2: 5 min │
   │     │  Retry 3: 30min │
   │     │  Retry 4: 2 hrs │
   │     │  Retry 5: 8 hrs │
   │     │  Retry 6: 24hrs │
   │     └────────┬────────┘
   │              │
   │         ┌────┴────┐
   │         │         │
   │         ▼         ▼
   │     ┌──────┐  ┌──────┐
   │     │2xx OK│  │All   │
   │     │(Retry│  │Retries│
   │     │ OK)  │  │Failed│
   │     └──┬───┘  └──┬───┘
   │        │         │
   │        │         ▼
   │        │  ┌─────────────────┐
   │        │  │  Mark Webhook   │
   │        │  │  as Failed      │
   │        │  │  - Disable      │
   │        │  │    Endpoint     │
   │        │  │  - Alert        │
   │        │  │    Merchant     │
   │        │  └─────────────────┘
   │        │
   ├────────┘
   │
   ▼
┌─────────────────┐
│  Log Delivery   │
│  - Status       │
│  - Response Code│
│  - Response Time│
│  - Attempt #    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Event   │
│  Record         │
│  Status:        │
│  delivered /    │
│  failed         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Event Trigger / เหตุการณ์ที่ Trigger**
   - **payment_intent.succeeded:** การชำระเงินสำเร็จ
   - **payment_intent.failed:** การชำระเงินล้มเหลว
   - **refund.succeeded:** การคืนเงินสำเร็จ
   - **dispute.created:** มี Dispute ใหม่
   - **dispute.closed:** Dispute ได้รับการแก้ไข
   - **payout.paid:** จ่ายเงินให้ Merchant สำเร็จ
   - **subscription.created / updated / canceled:** สถานะ Subscription เปลี่ยน

2. **Create Event Record / สร้าง Event Record**
   - สร้าง Event ID (evt_xxx) เฉพาะ
   - บันทึก Event Type, Payload, Timestamp
   - ใช้ Event Sourcing Pattern
   - Events ไม่ถูกลบ (Immutable Log)

3. **Lookup Merchant Webhook Config / ค้นหาการตั้งค่า Webhook**
   - ค้นหา Webhook Endpoint URL ที่ Merchant ลงทะเบียน
   - ค้นหา Webhook Signing Key
   - ตรวจสอบว่า Event Type อยู่ใน Active Events ที่สมัคร
   - ถ้าไม่มี Config: บันทึก Log แล้วข้าม

4. **Build Payload / สร้าง Payload**
   - สร้าง JSON Payload ตาม Standard Format
   - ประกอบด้วย: id, type, data (object), created (timestamp)
   - data object มีรายละเอียดเฉพาะแต่ละ Event Type
   - API Version ในรายละเอียด (สำหรับ backward compatibility)

5. **Sign Payload / ลงนาม Payload**
   - ใช้ HMAC-SHA256 กับ Webhook Signing Key
   - สร้าง Signature จาก Timestamp + Payload
   - ส่ง Signature ใน HTTP Header
   - Merchant ต้องตรวจสอบ Signature ก่อนประมวลผล

6. **Send HTTP POST / ส่ง HTTP POST**
   - ส่ง POST Request ไปยัง Merchant Endpoint
   - Headers: Content-Type, X-Signature, X-Event-Type, X-Timestamp
   - Body: JSON Payload
   - Timeout: 30 วินาที
   - คาดหวัง HTTP 2xx Response

7. **Retry Logic (Exponential Backoff) / ตรรกะการลองใหม่**
   - **Retry 1:** หลัง 1 นาที
   - **Retry 2:** หลัง 5 นาที
   - **Retry 3:** หลัง 30 นาที
   - **Retry 4:** หลัง 2 ชั่วโมง
   - **Retry 5:** หลัง 8 ชั่วโมง
   - **Retry 6:** หลัง 24 ชั่วโมง
   - หลัง 6 Retries ล้มเหลว: Mark as Failed

8. **Handle All Retries Failed / จัดการกรณี Retry ล้มเหลวทั้งหมด**
   - Mark Webhook Endpoint เป็น `disabled`
   - ส่ง Email แจ้ง Merchant ว่า Endpoint ไม่ตอบสนอง
   - แสดง Alert ใน Merchant Dashboard
   - Merchant ต้องแก้ไขและ Re-enable Endpoint

9. **Log Delivery / บันทึกการส่ง**
   - บันทึก HTTP Status Code ที่ได้รับ
   - บันทึก Response Time (ms)
   - บันทึก Attempt Number
   - บันทึก Request/Response Headers

10. **Update Event Record / อัปเดต Event Record**
    - อัปเดตสถานะ Event: `delivered` หรือ `failed`
    - บันทึก Delivery Timestamp
    - ใช้สำหรับ Merchant ที่ต้องการ Query Events ผ่าน API

---

## 📝 Notes / หมายเหตุ

### Security / ความปลอดภัย

- **PCI DSS Compliance:** ระบบต้องผ่านการตรวจ PCI DSS Level 1 สำหรับ Payment Gateway
- **Data Encryption:** ข้อมูลบัตรต้อง Encrypt ด้วย AES-256 ทั้ง At-rest และ In-transit
- **Tokenization:** ไม่เก็บเลขบัตรจริง (PAN) ใช้ Token แทนทุกที่
- **TLS 1.2+:** การสื่อสารทั้งหมดต้องใช้ TLS 1.2 ขึ้นไป
- **API Key Security:** Secret Key ต้อง Hash ก่อนเก็บ, ส่งผ่าน HTTPS เท่านั้น
- **Webhook Signature:** ทุก Webhook ต้อง Sign ด้วย HMAC-SHA256
- **IP Whitelisting:** รองรับการจำกัด IP ที่เข้าถึง API ได้
- **Rate Limiting:** จำกัดจำนวน Request ต่อ API Key (เช่น 100 req/s)

### PCI DSS Compliance / การปฏิบัติตามมาตรฐาน PCI DSS

- **Requirement 1-2:** ติดตั้งและดูแล Firewall, ไม่ใช้ Default Password
- **Requirement 3:** ป้องกันข้อมูลบัตรที่จัดเก็บ (Encrypted, Token-based)
- **Requirement 4:** Encrypt ข้อมูลบัตรที่ส่งผ่านเครือข่าย
- **Requirement 5-6:** ใช้ Antivirus, พัฒนาซอฟต์แวร์อย่างปลอดภัย
- **Requirement 7-8:** จำกัดการเข้าถึง, ระบุตัวตนผู้ใช้งาน
- **Requirement 9:** จำกัดการเข้าถึงทางกายภาพ
- **Requirement 10:** ติดตามและบันทึกการเข้าถึงทรัพยากรเครือข่าย
- **Requirement 11:** ทดสอบระบบความปลอดภัยอย่างสม่ำเสมอ
- **Requirement 12:** จัดทำนโยบายความปลอดภัยสารสนเทศ

### Performance / ประสิทธิภาพ

- **Payment Processing:** ตอบสนองภายใน 2 วินาที (P99)
- **Fraud Detection:** ประมวลผลภายใน 100 ms
- **API Response Time:** < 500 ms (P95)
- **Webhook Delivery:** ส่งภายใน 5 วินาทีหลัง Event เกิด
- **Uptime SLA:** 99.99% (ไม่เกิน 52 นาที downtime/ปี)
- **TPS (Transactions Per Second):** รองรับ 1,000+ TPS
- **Idempotency:** ทุก API ต้องรองรับ Idempotency Key
- **Database:** ใช้ Read Replica, Connection Pooling, Query Optimization
- **Caching:** Cache Merchant Config, BIN Database, Fraud Rules (Redis)

### Integration / การเชื่อมต่อ

- **Card Networks:** Visa, Mastercard, JCB, Amex, UnionPay
- **Acquiring Banks:** เชื่อมต่อผ่าน ISO 8583 หรือ API
- **3D Secure:** ใช้ 3DS 2.0 Server (EMVCo Certified)
- **E-Wallets:** TrueMoney, LINE Pay, Rabbit LINE Pay, WeChat Pay, Alipay
- **Bank Transfer:** PromptPay, Internet Banking, Direct Debit
- **BNPL:** Atome, Grab PayLater, ShopBack PayLater
- **SDKs:** JavaScript (Web), iOS (Swift), Android (Kotlin), React Native, Flutter
- **Plugins:** WooCommerce, Shopify, Magento, PrestaShop
- **Monitoring:** Prometheus + Grafana, ELK Stack, Sentry, PagerDuty

---

**Last Updated:** February 24, 2026
