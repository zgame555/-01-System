# Telecom Billing System Flow / Flow ระบบเรียกเก็บเงินโทรคมนาคม

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบเรียกเก็บเงินโทรคมนาคม (Telecom Billing) ครอบคลุมกระบวนการสำคัญต่างๆ ตั้งแต่ Product Catalog, การเปิดบริการผู้ใช้, การคิดค่าบริการ, การออกใบแจ้งหนี้, การชำระเงิน, การเติมเงิน Prepaid, Usage Mediation และการทวงหนี้

---

## 🔄 Core Flows / Flow หลัก

### 1. Product Catalog Flow / Flow การจัดการ Product Catalog

```
┌─────────────────┐
│  Create Product  │
│  / Plan          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define Pricing  │
│  Model           │
│  (Flat/Tiered/   │
│   Usage-based)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Configure       │
│  Bundles &       │
│  Add-ons         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Validity    │
│  & Promotion     │
│  Rules           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Approval &      │
│  Testing         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Publish to      │
│  Channels        │
│  (Web/App/       │
│   Retail)        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Product / สร้างผลิตภัณฑ์**
   - กำหนดชื่อ, Description ของแพ็กเกจ
   - เลือก Service type (Voice/Data/SMS/Bundle)
   - กำหนด Target segment (Consumer/Enterprise)

2. **Define Pricing Model / กำหนดโมเดลราคา**
   - Flat rate: ราคาคงที่ต่อเดือน
   - Tiered: ราคาตามปริมาณ (เช่น 10GB → 299, 20GB → 499)
   - Usage-based: คิดตามการใช้งานจริง
   - Hybrid: ค่าคงที่ + ส่วนเกิน

3. **Configure Bundles / ตั้งค่า Bundles**
   - รวม Voice + Data + SMS
   - เพิ่ม Add-ons (International roaming, Content)
   - กำหนด FUP (Fair Usage Policy)

4. **Set Validity & Promotion / กำหนดระยะเวลา**
   - กำหนด Campaign period
   - ตั้ง Promotional price
   - กำหนด Eligibility rules

5. **Approval & Testing / อนุมัติและทดสอบ**
   - ทดสอบ Charging ด้วย Test accounts
   - อนุมัติโดย Product manager
   - ตรวจสอบ Regulatory compliance

6. **Publish / เผยแพร่**
   - เผยแพร่ไปยัง Website, App, ร้านค้า
   - อัปเดต Product catalog
   - แจ้ง Sales team

---

### 2. Subscriber Provisioning Flow / Flow การเปิดบริการผู้ใช้

```
┌─────────────────┐
│  Customer        │
│  Registration    │
│  (KYC)           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Plan     │
│  & SIM Type      │
│  (Physical/eSIM) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Allocate        │
│  Phone Number    │
│  (MSISDN)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Provision in    │
│  Network         │
│  (HLR/HSS)      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Success│  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Retry / Manual Fix
   │
   ▼
┌─────────────────┐
│  Activate SIM    │
│  & Services      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Billing  │
│  Account         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Welcome         │
│  Notification    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Customer Registration / ลงทะเบียนลูกค้า**
   - รับข้อมูล KYC (บัตรประชาชน/Passport)
   - ถ่ายรูป Selfie + บัตร
   - ตรวจสอบกับฐานข้อมูล กสทช.

2. **Select Plan & SIM / เลือกแพ็กเกจและ SIM**
   - เลือก Postpaid หรือ Prepaid
   - เลือกแพ็กเกจที่ต้องการ
   - เลือก SIM type (Physical / eSIM)

3. **Allocate Phone Number / จ่ายเบอร์**
   - ระบบ Assign เบอร์จาก Number pool
   - ลูกค้าเลือกเบอร์ (Premium number = ค่าใช้จ่ายเพิ่ม)
   - Reserve เบอร์ชั่วคราว

4. **Provision in Network / เปิดบริการบนเครือข่าย**
   - สร้าง Subscriber profile ใน HLR/HSS
   - กำหนด QoS (Quality of Service)
   - เปิด Services (Voice/Data/SMS/VoLTE)

5. **Activate SIM / เปิดใช้งาน SIM**
   - Activate SIM card ใน OCS/IN
   - ตรวจสอบ Registration success
   - ส่ง OTA (Over-The-Air) configuration

6. **Create Billing Account / สร้างบัญชี Billing**
   - สร้าง Billing account
   - กำหนด Billing cycle (วันที่ 1 / 15)
   - กำหนด Credit limit (Postpaid)
   - กำหนด Payment method

7. **Welcome Notification / ส่งข้อความต้อนรับ**
   - ส่ง SMS ต้อนรับ
   - ส่งข้อมูลแพ็กเกจ
   - ส่ง Link ดาวน์โหลด App

---

### 3. Rating & Charging Flow / Flow การคิดค่าบริการ

```
┌─────────────────┐
│  Receive CDR     │
│  (Call Detail    │
│   Record)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate &      │
│  Enrich CDR      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Identify        │
│  Subscriber      │
│  & Plan          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply Rating    │
│  Rules           │
│  (Tariff/        │
│   Discount)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Free      │
│  Units / Bundle  │
│  Balance         │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│In    │  │Exceeded  │
│Bundle│  │Bundle    │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Apply Overage Rate
   │
   ▼
┌─────────────────┐
│  Update Balance  │
│  / Charge        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Store Rated     │
│  CDR             │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Receive CDR / รับ CDR**
   - รับ Call Detail Records จาก Network elements
   - รับ Data usage records จาก GGSN/PGW
   - รับ SMS records จาก SMSC

2. **Validate & Enrich / ตรวจสอบและเพิ่มข้อมูล**
   - ตรวจสอบ CDR format ถูกต้อง
   - ตรวจหา Duplicate CDRs
   - เพิ่มข้อมูล Location, Cell ID

3. **Identify Subscriber / ระบุผู้ใช้**
   - ค้นหา Subscriber จาก MSISDN
   - ดึง Plan / Package ปัจจุบัน
   - ตรวจสอบ Account status (Active/Suspended)

4. **Apply Rating Rules / คำนวณค่าบริการ**
   - คิดค่าบริการตาม Tariff plan
   - ใช้ Discount rules (Peak/Off-peak, Zone)
   - คำนวณ Tax / VAT

5. **Check Bundle Balance / ตรวจสอบ Bundle**
   - ตรวจสอบ Free minutes, Data, SMS ที่เหลือ
   - หัก Usage จาก Bundle
   - คิด Overage rate หากเกิน Bundle

6. **Update Balance / อัปเดตยอด**
   - Prepaid: หักจาก Balance ทันที
   - Postpaid: สะสมค่าใช้จ่าย
   - Real-time balance update

7. **Store Rated CDR / บันทึก CDR ที่คำนวณแล้ว**
   - บันทึก Rated CDR
   - พร้อมสำหรับ Invoice generation
   - เก็บสำหรับ Dispute resolution

---

### 4. Invoice Generation Flow / Flow การออกใบแจ้งหนี้

```
┌─────────────────┐
│  Billing Cycle   │
│  Trigger         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Collect All     │
│  Rated CDRs      │
│  for Period       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate       │
│  Recurring       │
│  Charges         │
│  (Monthly Fee)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply           │
│  Adjustments     │
│  & Credits       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate Tax   │
│  (VAT 7%)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate        │
│  Invoice PDF     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Invoice    │
│  (Email/SMS/     │
│   App/eBill)     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Billing Cycle Trigger / Trigger รอบบิล**
   - ระบบ Trigger ตาม Billing cycle date
   - แต่ละลูกค้ามี Billing date ต่างกัน
   - Batch processing สำหรับลูกค้าจำนวนมาก

2. **Collect Rated CDRs / รวบรวม CDR**
   - ดึง CDRs ที่คำนวณแล้วทั้งหมดในรอบบิล
   - แยกตาม Service type (Voice/Data/SMS)
   - สรุป Usage summary

3. **Calculate Recurring Charges / คำนวณค่าบริการรายเดือน**
   - ค่าแพ็กเกจรายเดือน
   - ค่า Add-on services
   - ค่าเช่าอุปกรณ์ (ถ้ามี)
   - Proration สำหรับเดือนแรก/เดือนสุดท้าย

4. **Apply Adjustments / ปรับปรุงยอด**
   - ใส่ Credit จาก Complaints
   - ใส่ Promotional discount
   - ปรับยอดจาก Disputes ที่ผ่านแล้ว

5. **Calculate Tax / คำนวณภาษี**
   - VAT 7%
   - Withholding tax (ถ้าเป็น Enterprise)
   - จัดทำ Tax invoice

6. **Generate Invoice / สร้างใบแจ้งหนี้**
   - สร้าง Invoice PDF
   - ใส่ Usage breakdown
   - กำหนด Due date (30 วัน)

7. **Send Invoice / ส่งใบแจ้งหนี้**
   - ส่ง Email พร้อม PDF
   - ส่ง SMS แจ้งเตือน
   - แสดงใน App
   - eBill สำหรับ Online banking

---

### 5. Payment Processing Flow / Flow การชำระเงิน

```
┌─────────────────┐
│  Receive         │
│  Payment         │
│  (Multi-channel) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate        │
│  Payment Info    │
│  (Account/Amount)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Process         │
│  Payment         │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Success│  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Notify & Retry
   │
   ▼
┌─────────────────┐
│  Update Account  │
│  Balance         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Issue Receipt   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Reconciliation  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Receive Payment / รับชำระเงิน**
   - Counter service (7-Eleven, ธนาคาร)
   - Online banking / Mobile banking
   - Credit/Debit card (Auto-pay)
   - QR Code (PromptPay)
   - E-Wallet

2. **Validate Payment / ตรวจสอบ**
   - ตรวจสอบ Account number
   - ตรวจสอบ Amount ≥ Minimum payment
   - ตรวจสอบ Payment method validity

3. **Process Payment / ดำเนินการ**
   - ส่ง Payment request ไป Payment gateway
   - Authorize & Capture
   - บันทึก Transaction reference

4. **Update Balance / อัปเดตยอด**
   - หักยอดค้างชำระ
   - อัปเดต Account status
   - ถ้าถูกระงับ → Reactivate บริการ

5. **Issue Receipt / ออกใบเสร็จ**
   - สร้าง Digital receipt
   - ส่ง SMS/Email ยืนยัน
   - บันทึกใน Payment history

6. **Reconciliation / กระทบยอด**
   - กระทบยอดกับ Bank statement
   - ตรวจสอบ Discrepancies
   - สร้าง Reconciliation report

---

### 6. Prepaid Recharge Flow / Flow การเติมเงิน Prepaid

```
┌─────────────────┐
│  Select          │
│  Recharge        │
│  Channel         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Enter Phone     │
│  Number &        │
│  Amount          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Payment         │
│  Processing      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Success│  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Refund & Notify
   │
   ▼
┌─────────────────┐
│  Credit to       │
│  Prepaid Balance │
│  (Real-time)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Activate        │
│  Bonus /         │
│  Promotion       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send            │
│  Confirmation    │
│  SMS             │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Select Channel / เลือกช่องทาง**
   - USSD (*123#)
   - App
   - Website
   - Counter service
   - Scratch card / Voucher

2. **Enter Details / กรอกข้อมูล**
   - เบอร์โทรศัพท์ที่ต้องการเติม
   - เลือกจำนวนเงิน (20/50/100/200/500)
   - เลือก Package (ถ้าต้องการ)

3. **Payment Processing / ดำเนินการชำระ**
   - หักเงินจาก Payment method
   - ตรวจสอบ Transaction
   - บันทึก Payment

4. **Credit Balance / เพิ่มยอดเงิน**
   - เพิ่ม Main balance แบบ Real-time
   - ต่ออายุ SIM (ถ้าใกล้หมดอายุ)
   - ระบบ OCS อัปเดตทันที

5. **Activate Bonus / เปิดโบนัส**
   - โบนัสเติมเงิน (เช่น เติม 100 ได้โบนัส 20)
   - เปิด Data package ฟรี
   - สะสมแต้ม Loyalty

6. **Confirmation / ยืนยัน**
   - ส่ง SMS ยืนยันการเติมเงิน
   - แสดงยอดคงเหลือใหม่
   - แสดงวันหมดอายุ

---

### 7. Usage Mediation Flow / Flow การจัดการข้อมูลการใช้งาน

```
┌─────────────────┐
│  Collect Raw     │
│  Usage Data      │
│  from Network    │
│  Elements        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Parse &         │
│  Normalize       │
│  CDR Format      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate &      │
│  Filter          │
│  (Remove Errors/ │
│   Duplicates)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Correlate       │
│  Records         │
│  (Multi-leg      │
│   calls)         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Enrich with     │
│  Reference Data  │
│  (Destination/   │
│   Zone/Type)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Route to        │
│  Billing /       │
│  Rating Engine   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Archive Raw     │
│  Data            │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Collect Raw Data / เก็บข้อมูลดิบ**
   - รับจาก MSC (Voice), GGSN/PGW (Data), SMSC (SMS)
   - รับจาก Roaming partners (TAP files)
   - รับจาก VAS platforms

2. **Parse & Normalize / แปลงรูปแบบ**
   - แปลง Vendor-specific format เป็น Standard format
   - Normalize date/time เป็น UTC
   - แปลง Unit (bytes → MB, seconds → minutes)

3. **Validate & Filter / ตรวจสอบ**
   - ลบ Duplicate records
   - ลบ Zero-duration calls
   - ตรวจสอบ Mandatory fields
   - แยก Error records ไป Error queue

4. **Correlate / จับคู่ Records**
   - จับคู่ Call legs (Originating + Terminating)
   - จับคู่ Forwarded calls
   - จับคู่ Conference calls

5. **Enrich / เพิ่มข้อมูล**
   - เพิ่ม Destination type (Local/National/International)
   - เพิ่ม Zone information
   - เพิ่ม Service type (Voice/Data/SMS/MMS)

6. **Route to Billing / ส่งไป Billing**
   - ส่ง Mediated CDRs ไป Rating engine
   - ส่งไป Real-time OCS (Prepaid)
   - ส่งไป Batch billing (Postpaid)

7. **Archive / จัดเก็บ**
   - เก็บ Raw CDRs ตาม Retention policy (เช่น 2 ปี)
   - เก็บสำหรับ Audit / Dispute
   - Compress และย้ายไป Cold storage

---

### 8. Dunning Management Flow / Flow การทวงหนี้

```
┌─────────────────┐
│  Detect          │
│  Overdue         │
│  Payment         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Reminder   │
│  (SMS/Email)     │
│  Day 1-7         │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Paid  │  │Not Paid  │
└──┬───┘  └──┬───────┘
   │         │
   │         ▼
   │   ┌─────────────┐
   │   │ Send Warning │
   │   │ Day 8-14     │
   │   └──────┬──────┘
   │          │
   │     ┌────┴────┐
   │     │         │
   │     ▼         ▼
   │  ┌──────┐  ┌──────────┐
   │  │Paid  │  │Not Paid  │
   │  └──┬───┘  └──┬───────┘
   │     │         │
   │     │         ▼
   │     │   ┌─────────────┐
   │     │   │ Suspend      │
   │     │   │ Service      │
   │     │   │ Day 15-30    │
   │     │   └──────┬──────┘
   │     │          │
   │     │          ▼
   │     │   ┌─────────────┐
   │     │   │ Terminate &  │
   │     │   │ Write-off    │
   │     │   │ Day 31+      │
   │     │   └─────────────┘
   │     │
   └─────┘──► Reactivate
```

**ขั้นตอนการทำงาน:**

1. **Detect Overdue / ตรวจจับค้างชำระ**
   - ระบบตรวจสอบ Payment due date
   - ระบุลูกค้าที่ค้างชำระ
   - จัดกลุ่มตาม Age of debt

2. **Reminder (Day 1-7) / เตือนครั้งที่ 1**
   - ส่ง SMS เตือนอัตโนมัติ
   - ส่ง Email แจ้งยอดค้างชำระ
   - แสดงใน App notification

3. **Warning (Day 8-14) / เตือนครั้งที่ 2**
   - ส่ง SMS เตือน + Warning
   - โทรติดตาม (Auto-dialer)
   - ส่งจดหมายเตือน

4. **Suspend Service (Day 15-30) / ระงับบริการ**
   - Suspend outgoing calls/data
   - ยังรับสายได้ (Incoming only)
   - แจ้งเตือนว่าจะถูกยกเลิก

5. **Terminate (Day 31+) / ยกเลิกบริการ**
   - ยกเลิกบริการทั้งหมด
   - คืนเบอร์เข้า Number pool
   - ส่งต่อหนี้ให้ Collection agency
   - Write-off bad debt (ตาม Policy)

---

## 📝 Notes / หมายเหตุ

### Regulatory Compliance / การปฏิบัติตามกฎหมาย
- ปฏิบัติตามข้อกำหนด กสทช. (NBTC)
- Retain CDR data ตามกฎหมาย (90 วัน+)
- KYC ตาม พ.ร.บ.ป้องกันและปราบปรามการฟอกเงิน
- อัตราค่าบริการต้องจดทะเบียนกับ กสทช.

### Performance / ประสิทธิภาพ
- Mediation: ประมวลผล > 1M CDRs/hour
- Rating: Real-time สำหรับ Prepaid (< 100ms)
- Invoice generation: Batch ล้านใบ/รอบบิล
- Payment: Real-time balance update

### Integration / การเชื่อมต่อ
- เชื่อมต่อกับ Network elements (MSC, GGSN, HSS)
- เชื่อมต่อกับ Payment gateways
- เชื่อมต่อกับ CRM สำหรับ Customer 360
- เชื่อมต่อกับ Roaming partners (TAP/RAP)

### High Availability / ความพร้อมใช้งาน
- ระบบ Rating ต้อง 99.999% uptime
- Disaster recovery สำหรับ Billing data
- Redundant mediation servers
- Real-time replication สำหรับ Prepaid balance
