# Subscription / Recurring Billing System Flow / Flow ระบบสมาชิกและเรียกเก็บเงินอัตโนมัติ

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบสมาชิกและเรียกเก็บเงินอัตโนมัติ (Subscription / Recurring Billing System) ครอบคลุมกระบวนการสำคัญต่างๆ ตั้งแต่การจัดการแพลน, การสร้าง Subscription, รอบการเรียกเก็บเงิน, การชำระเงิน, การอัปเกรด/ดาวน์เกรด, การยกเลิก, การเก็บเงินตามการใช้งาน และภาษี

---

## 🔄 Core Flows / Flow หลัก

### 1. Plan Management Flow / Flow การจัดการแพลน

```
┌─────────────────┐
│  Create Plan    │
│  (Name/         │
│   Description)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Pricing    │
│  Tiers          │
│  (Monthly/      │
│   Yearly/       │
│   Custom)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define Feature │
│  Matrix         │
│  (What each     │
│   plan includes)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Configure      │
│  Trial Period   │
│  (7/14/30 days) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Usage-     │
│  Based Limits   │
│  (API Calls/    │
│   Storage/      │
│   Users)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Billing    │
│  Options        │
│  (Currency/     │
│   Tax/Add-ons)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review &       │
│  Publish Plan   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Active│  │Draft     │
│(Live)│  │(Staged)  │
└──────┘  └──────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Plan / สร้างแพลน**
   - ตั้งชื่อแพลน (Free, Starter, Pro, Enterprise)
   - เขียนคำอธิบาย, จุดเด่น
   - กำหนด Plan ID สำหรับ API Reference

2. **Set Pricing Tiers / กำหนดราคา**
   - Monthly Billing: ราคาต่อเดือน
   - Yearly Billing: ราคาต่อปี (ส่วนลด 15-20%)
   - Custom: ราคาตามตกลง (Enterprise)
   - กำหนดราคาแยกตาม Currency / Region

3. **Define Feature Matrix / กำหนดตารางฟีเจอร์**
   - กำหนดว่าแต่ละแพลนได้ฟีเจอร์อะไรบ้าง
   - Boolean Features: เปิด/ปิด (เช่น Custom Domain, SSO)
   - Limit Features: มีจำนวนจำกัด (เช่น Users: 5/50/Unlimited)
   - แสดงตาราง Comparison สำหรับหน้า Pricing

4. **Configure Trial Period / ตั้งค่าช่วงทดลอง**
   - ระยะเวลาทดลอง: 7 / 14 / 30 วัน
   - ต้องใส่บัตรเครดิตหรือไม่ (Card-upfront vs No-card)
   - กำหนด Behavior หลังหมดทดลอง (Auto-charge / Downgrade)

5. **Set Usage-Based Limits / กำหนดขีดจำกัดการใช้งาน**
   - API Calls: 1,000 / 50,000 / Unlimited ต่อเดือน
   - Storage: 1GB / 100GB / 1TB
   - Seats/Users: 1 / 10 / Unlimited
   - กำหนด Overage Rate (ค่าใช้จ่ายเกินขีดจำกัด)

6. **Set Billing Options / ตั้งค่าการเรียกเก็บเงิน**
   - สกุลเงินที่รองรับ (USD, THB, EUR)
   - การคำนวณภาษี (Tax Inclusive / Exclusive)
   - Add-ons ที่ซื้อเพิ่มได้ (Extra Storage, Premium Support)

7. **Review & Publish / ตรวจสอบและเผยแพร่**
   - Draft: ยังไม่แสดงให้ลูกค้า
   - Active: เปิดให้ลูกค้าสมัคร
   - Archived: ไม่รับสมัครใหม่ แต่ยังบริการลูกค้าเก่า
   - Grandfather Clause: ลูกค้าเก่าได้ราคาเดิม

---

### 2. Subscription Creation Flow / Flow การสร้าง Subscription

```
┌─────────────────┐
│  User Selects   │
│  Plan           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Billing │
│  Cycle          │
│  (Monthly/      │
│   Yearly)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Enter Payment  │
│  Method         │
│  (Card/Bank/    │
│   Wallet)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Payment        │
│  Method         │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Retry / Change Method
   │
   ▼
┌─────────────────┐
│  Apply Coupon / │
│  Promo Code     │
│  (Optional)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Trial          │
│  Available?     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Yes   │  │No        │
│Start │  │Charge    │
│Trial │  │Now       │
└──┬───┘  └──┬───────┘
   │         │
   └────┬────┘
        │
        ▼
┌─────────────────┐
│  Activate       │
│  Subscription   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Welcome   │
│  Email &        │
│  Onboarding     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **User Selects Plan / ผู้ใช้เลือกแพลน**
   - เลือกจากหน้า Pricing Page
   - เปรียบเทียบฟีเจอร์ระหว่างแพลน
   - Recommendation: แนะนำแพลนที่เหมาะสม (Most Popular Tag)

2. **Select Billing Cycle / เลือกรอบการชำระ**
   - Monthly: ชำระรายเดือน
   - Yearly: ชำระรายปี (ส่วนลด 15-20%)
   - แสดงราคาที่ประหยัดเมื่อเลือกรายปี

3. **Enter Payment Method / กรอกข้อมูลการชำระเงิน**
   - Credit/Debit Card (Stripe, Omise)
   - Bank Transfer / Direct Debit
   - Digital Wallet (PayPal, PromptPay)
   - เก็บข้อมูลผ่าน Payment Token (PCI Compliant)

4. **Validate Payment Method / ตรวจสอบวิธีชำระเงิน**
   - ทำ $0 / $1 Authorization เพื่อตรวจสอบบัตร
   - ตรวจสอบ Address Verification (AVS)
   - ตรวจสอบ 3D Secure (สำหรับบัตรเครดิต)

5. **Apply Coupon / Promo Code / ใช้คูปอง**
   - ตรวจสอบ Coupon Code ถูกต้องและยังไม่หมดอายุ
   - ประเภท: Percentage Off, Fixed Amount, Free Months
   - กำหนดว่าใช้ได้กี่เดือน (Duration / Forever)

6. **Trial Start or Charge Now / เริ่มทดลองหรือเรียกเก็บเงินทันที**
   - ถ้ามี Trial: เริ่มนับวันทดลองใช้, ยังไม่เรียกเก็บเงิน
   - ถ้าไม่มี Trial: เรียกเก็บเงินทันที
   - สร้าง Subscription Record ในระบบ

7. **Activate Subscription / เปิดใช้งาน Subscription**
   - Status: trialing / active
   - เปิดฟีเจอร์ตามแพลน
   - ตั้ง Billing Anchor Date (วันเรียกเก็บเงินประจำ)

8. **Send Welcome Email / ส่งอีเมลต้อนรับ**
   - ส่ง Welcome Email พร้อมรายละเอียด Subscription
   - คู่มือเริ่มต้นใช้งาน (Onboarding Guide)
   - Link ไปยัง Dashboard, Settings, Support

---

### 3. Billing Cycle Flow / Flow รอบการเรียกเก็บเงิน

```
┌─────────────────┐
│  Billing Date   │
│  Arrives        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Invoice        │
│  (Line Items)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Proration      │
│  (If Mid-cycle  │
│   Changes)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply Credits  │
│  & Discounts    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Tax            │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Finalize       │
│  Invoice        │
│  Amount         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Charge         │
│  Payment        │
│  Method         │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Success│  │Failed    │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Enter Dunning Process
   │
   ▼
┌─────────────────┐
│  Send Receipt   │
│  & Update       │
│  Subscription   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Billing Date Arrives / ถึงวันเรียกเก็บเงิน**
   - Cron Job ตรวจสอบ Subscriptions ที่ถึงรอบ
   - ดึง Subscription ที่ Status = active และ current_period_end = today
   - ประมวลผลแบบ Batch (หลายพัน Subscriptions ต่อรอบ)

2. **Generate Invoice / สร้าง Invoice**
   - สร้าง Line Items: Plan Fee, Add-ons, Usage Overages
   - ระบุ Billing Period (Start Date - End Date)
   - กำหนด Invoice Number (Running Number)

3. **Calculate Proration / คำนวณ Proration**
   - กรณีเปลี่ยนแพลนกลางรอบ: คิดตามสัดส่วนวัน
   - Credit สำหรับวันที่เหลือของแพลนเก่า
   - Charge สำหรับวันที่เหลือของแพลนใหม่
   - สูตร: (Plan Price / Days in Period) × Remaining Days

4. **Apply Credits & Discounts / ใช้เครดิตและส่วนลด**
   - หัก Credit Balance (จาก Refund, Referral, Manual Credit)
   - ใช้ Coupon Discount (ถ้ายังมีผล)
   - ใช้ Volume Discount (ตามจำนวน Seats)

5. **Calculate Tax / คำนวณภาษี**
   - คำนวณ VAT / GST / Sales Tax ตามที่อยู่ลูกค้า
   - ตรวจสอบ Tax Exemption (B2B, Non-profit)
   - ใช้ Tax Rate ตาม Region

6. **Finalize Invoice Amount / สรุปยอดเงิน**
   - Subtotal + Tax - Credits - Discounts = Total
   - สร้าง Invoice PDF
   - บันทึก Invoice ในระบบ

7. **Charge Payment Method / เรียกเก็บเงิน**
   - เรียกเก็บจาก Payment Method ที่บันทึกไว้
   - สำเร็จ: อัปเดต Subscription Period ถัดไป
   - ล้มเหลว: เข้า Dunning Process

8. **Send Receipt / ส่งใบเสร็จ**
   - ส่ง Receipt ทางอีเมล
   - อัปเดต Billing History ใน Dashboard
   - Fire Webhook: invoice.paid

---

### 4. Payment Processing Flow / Flow การประมวลผลการชำระเงิน

```
┌─────────────────┐
│  Initiate       │
│  Charge         │
│  (Scheduled/    │
│   Manual)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send to        │
│  Payment        │
│  Gateway        │
│  (Stripe/Omise) │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Success│  │Failed    │
└──┬───┘  └──┬───────┘
   │         │
   │         ▼
   │    ┌─────────────────┐
   │    │  Retry Attempt  │
   │    │  #1 (Day 1)     │
   │    └────────┬────────┘
   │             │
   │        ┌────┴────┐
   │        │         │
   │        ▼         ▼
   │    ┌──────┐  ┌──────┐
   │    │OK    │  │Fail  │
   │    └──┬───┘  └──┬───┘
   │       │         │
   │       │         ▼
   │       │    ┌─────────────────┐
   │       │    │  Retry #2       │
   │       │    │  (Day 3)        │
   │       │    └────────┬────────┘
   │       │             │
   │       │        ┌────┴────┐
   │       │        │         │
   │       │        ▼         ▼
   │       │    ┌──────┐  ┌──────┐
   │       │    │OK    │  │Fail  │
   │       │    └──┬───┘  └──┬───┘
   │       │       │         │
   │       │       │         ▼
   │       │       │    ┌─────────────────┐
   │       │       │    │  Retry #3       │
   │       │       │    │  (Day 7)        │
   │       │       │    └────────┬────────┘
   │       │       │             │
   │       │       │        ┌────┴────┐
   │       │       │        │         │
   │       │       │        ▼         ▼
   │       │       │    ┌──────┐  ┌──────┐
   │       │       │    │OK    │  │Fail  │
   │       │       │    └──┬───┘  └──┬───┘
   │       │       │       │         │
   └───┬───┘───────┘───────┘         │
       │                             ▼
       │                   ┌─────────────────┐
       │                   │  Grace Period    │
       │                   │  (7 Days)        │
       │                   └────────┬────────┘
       │                            │
       │                            ▼
       │                   ┌─────────────────┐
       │                   │  Suspend        │
       │                   │  Subscription   │
       │                   └────────┬────────┘
       │                            │
       │                            ▼ (14 days)
       │                   ┌─────────────────┐
       │                   │  Cancel         │
       │                   │  Subscription   │
       │                   └─────────────────┘
       ▼
┌─────────────────┐
│  Payment        │
│  Confirmed      │
│  ► Continue     │
│    Service      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Initiate Charge / เริ่มเรียกเก็บเงิน**
   - Scheduled: ตาม Billing Cycle อัตโนมัติ
   - Manual: Admin เรียกเก็บเอง (กรณีพิเศษ)
   - One-time: ค่าบริการครั้งเดียว (Setup Fee, Add-on)

2. **Send to Payment Gateway / ส่งไปยัง Payment Gateway**
   - เรียก API ของ Stripe / Omise / Braintree
   - ส่ง Payment Token + Amount + Currency
   - รอ Response (Synchronous)

3. **Retry on Failure / ลองใหม่เมื่อล้มเหลว**
   - Smart Retry Schedule: Day 1, Day 3, Day 7
   - ลองเวลาต่างๆ (เช้า, บ่าย, เย็น)
   - ตรวจสอบ Error Code เพื่อเลือกกลยุทธ์ Retry
   - Hard Decline (Card Stolen): ไม่ Retry
   - Soft Decline (Insufficient Funds): Retry

4. **Dunning Process / กระบวนการทวงถาม**
   - ส่ง Email แจ้ง Payment Failed ทุกครั้งที่ Retry
   - ส่ง In-app Banner แจ้งเตือนอัปเดต Payment Method
   - เสนอให้เปลี่ยน Payment Method
   - แจ้ง Timeline ก่อน Suspension

5. **Grace Period / ช่วงผ่อนผัน**
   - 7 วันหลัง Retry ครั้งสุดท้ายล้มเหลว
   - ผู้ใช้ยังเข้าถึงบริการได้ แต่มีข้อจำกัด
   - แสดง Banner เตือนอย่างชัดเจน

6. **Suspend Subscription / ระงับ Subscription**
   - ปิดการเข้าถึงฟีเจอร์ Premium
   - เก็บข้อมูลไว้ (ไม่ลบ)
   - ผู้ใช้อัปเดต Payment Method เพื่อ Reactivate

7. **Cancel Subscription / ยกเลิก Subscription**
   - หลัง Suspension 14 วันไม่มีการชำระ
   - ส่ง Final Notice Email
   - Downgrade เป็น Free Plan (ถ้ามี)
   - เก็บข้อมูลไว้ตาม Data Retention Policy

---

### 5. Upgrade / Downgrade Flow / Flow การอัปเกรด / ดาวน์เกรด

```
┌─────────────────┐
│  User Requests  │
│  Plan Change    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select New     │
│  Plan           │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────┐
│  Upgrade or Downgrade?              │
│                                     │
│  ┌──────────────┐ ┌──────────────┐  │
│  │ Upgrade      │ │ Downgrade    │  │
│  │ (Higher Plan)│ │ (Lower Plan) │  │
│  └──────┬───────┘ └──────┬───────┘  │
│         │                │          │
│         ▼                ▼          │
│  ┌──────────────┐ ┌──────────────┐  │
│  │ Immediate    │ │ End of       │  │
│  │ Change       │ │ Current      │  │
│  │ + Prorate    │ │ Period       │  │
│  └──────────────┘ └──────────────┘  │
└────────┬────────────────────────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Proration      │
│  (Credit/Debit) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Adjust Feature │
│  Access         │
│  (Add/Remove    │
│   Features)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Process        │
│  Payment Diff   │
│  (Charge/Credit)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Confirm &      │
│  Notify User    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **User Requests Plan Change / ผู้ใช้ขอเปลี่ยนแพลน**
   - เข้า Settings > Subscription > Change Plan
   - แสดงแพลนปัจจุบัน vs แพลนใหม่
   - แสดง Price Difference

2. **Select New Plan / เลือกแพลนใหม่**
   - เลือกแพลนที่ต้องการ
   - ดูตาราง Feature Comparison
   - ตรวจสอบ Compatibility (เช่น จำนวน Users ปัจจุบัน > Limit ของแพลนใหม่)

3. **Upgrade or Downgrade / อัปเกรดหรือดาวน์เกรด**
   - **Upgrade (เลื่อนขั้น)**:
     - มีผลทันที (Immediate)
     - คำนวณ Proration สำหรับวันที่เหลือ
     - เปิดฟีเจอร์ใหม่ทันที
   - **Downgrade (ลดขั้น)**:
     - มีผลเมื่อสิ้นสุดรอบปัจจุบัน (End of Period)
     - ใช้งานแพลนเดิมจนหมดรอบ
     - ตรวจสอบ Usage เกิน Limit ของแพลนใหม่หรือไม่

4. **Calculate Proration / คำนวณ Proration**
   - Credit: (Old Plan Price / Days) × Remaining Days
   - Debit: (New Plan Price / Days) × Remaining Days
   - Net Amount = Debit - Credit
   - ถ้า Net เป็นบวก: เรียกเก็บเพิ่ม
   - ถ้า Net เป็นลบ: เก็บเป็น Credit Balance

5. **Adjust Feature Access / ปรับการเข้าถึงฟีเจอร์**
   - Upgrade: เปิดฟีเจอร์เพิ่มเติม
   - Downgrade: กำหนดเวลาลดฟีเจอร์ (End of Period)
   - แจ้ง Warning ถ้า Usage เกิน Limit ใหม่

6. **Process Payment Diff / ประมวลผลส่วนต่าง**
   - Upgrade: เรียกเก็บส่วนต่างทันที
   - Downgrade: เก็บเป็น Credit สำหรับรอบถัดไป
   - ออก Invoice/Credit Note

7. **Confirm & Notify / ยืนยันและแจ้งเตือน**
   - ส่ง Confirmation Email
   - อัปเดต Dashboard
   - Fire Webhook: subscription.updated

---

### 6. Cancellation Flow / Flow การยกเลิก

```
┌─────────────────┐
│  User Requests  │
│  Cancellation   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Show           │
│  Cancellation   │
│  Survey         │
│  (Why leaving?) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Retention      │
│  Offer          │
│  (Discount/     │
│   Pause/        │
│   Downgrade)    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Accept│  │Decline   │
│Offer │  │(Continue │
│► Stay│  │ Cancel)  │
└──────┘  └──┬───────┘
             │
             ▼
┌─────────────────┐
│  Schedule       │
│  Cancellation   │
│  at End of      │
│  Current Period │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Access Until   │
│  Period End     │
│  (Full Feature) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Period Ends    │
│  ► Downgrade    │
│    to Free Tier │
│  ► Or Fully     │
│    Deactivate   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send           │
│  Cancellation   │
│  Confirmation   │
│  & Feedback     │
│  Summary        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Win-back       │
│  Campaign       │
│  (30/60/90 days)│
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **User Requests Cancellation / ผู้ใช้ขอยกเลิก**
   - เข้า Settings > Subscription > Cancel
   - แจ้งว่าจะสูญเสียฟีเจอร์อะไรบ้าง
   - แสดง Usage Stats (คุณใช้ X features, Y storage)

2. **Cancellation Survey / แบบสำรวจการยกเลิก**
   - ถามเหตุผล: Too expensive, Missing features, Switched to competitor, Not using enough
   - ให้เขียน Feedback เพิ่มเติม
   - ข้อมูลนี้ใช้ปรับปรุงผลิตภัณฑ์

3. **Retention Offer / ข้อเสนอดึงกลับ**
   - เสนอส่วนลด (20-50% off สำหรับ 3 เดือน)
   - เสนอ Pause Subscription (1-3 เดือน)
   - เสนอ Downgrade แทน Cancel
   - เสนอ Feature Request Follow-up

4. **Schedule Cancellation / ตั้งเวลายกเลิก**
   - ไม่ยกเลิกทันที: มีผลเมื่อสิ้นสุดรอบที่ชำระแล้ว
   - Status: cancel_at_period_end
   - ผู้ใช้สามารถ Reactivate ได้ก่อนถึงวัน

5. **Access Until Period End / ใช้งานได้จนหมดรอบ**
   - ฟีเจอร์ทั้งหมดยังใช้ได้
   - แสดง Countdown วันที่เหลือ
   - ส่ง Reminder ก่อน Cancellation มีผล (3 วัน, 1 วัน)

6. **Period Ends / หมดรอบ**
   - ถ้ามี Free Tier: Downgrade อัตโนมัติ (เก็บข้อมูล, จำกัดฟีเจอร์)
   - ถ้าไม่มี Free Tier: Deactivate Account (เก็บข้อมูล 90 วัน)
   - Export Data: เสนอให้ผู้ใช้ Export ข้อมูลก่อน

7. **Cancellation Confirmation / ยืนยันการยกเลิก**
   - ส่ง Email ยืนยันพร้อม Summary
   - ระบุวันที่เข้าถึงได้ถึงเมื่อไหร่
   - ระบุวิธี Resubscribe

8. **Win-back Campaign / แคมเปญดึงกลับ**
   - ส่ง Email หลัง 30 / 60 / 90 วัน
   - เสนอ Special Discount สำหรับกลับมา
   - แสดง New Features ที่เพิ่มมา
   - Personalized Offer ตาม Feedback ที่ให้ไว้

---

### 7. Usage-Based Billing Flow / Flow การเก็บเงินตามการใช้งาน

```
┌─────────────────┐
│  User Activity  │
│  Generates      │
│  Usage Events   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Metering       │
│  Service        │
│  Collects       │
│  Events         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Aggregate      │
│  Usage per      │
│  Billing Period │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Against  │
│  Plan Limits    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────────┐ ┌──────────┐
│Within    │ │Over      │
│Limit     │ │Limit     │
└──┬───────┘ └──┬───────┘
   │             │
   │             ▼
   │        ┌─────────────────┐
   │        │  Calculate      │
   │        │  Overage Cost   │
   │        │  (Per Unit Rate)│
   │        └────────┬────────┘
   │                 │
   └────────┬────────┘
            │
            ▼
┌─────────────────┐
│  Add to Next    │
│  Invoice        │
│  (Usage Line    │
│   Items)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Usage     │
│  Alert          │
│  (80%/90%/100%) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Dashboard      │
│  Usage Report   │
│  (Real-time)    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **User Activity Generates Usage Events / กิจกรรมผู้ใช้สร้าง Usage Events**
   - ทุก API Call, File Upload, Message Sent ► บันทึก Usage Event
   - Event: { userId, metric, quantity, timestamp }
   - ส่งผ่าน Event Queue (Kafka / SQS) เพื่อ Reliability

2. **Metering Service Collects Events / ระบบวัดปริมาณเก็บ Events**
   - รวบรวม Events จาก Queue
   - Deduplicate (ป้องกันนับซ้ำ)
   - จัดเก็บใน Time-series Database

3. **Aggregate Usage per Billing Period / รวมปริมาณใช้งานต่อรอบ**
   - สรุปยอดรวมแยกตาม Metric (API Calls, Storage, Users)
   - คำนวณทุก 1 ชั่วโมง (Near Real-time)
   - สรุปสิ้นรอบ Billing เพื่อออก Invoice

4. **Check Against Plan Limits / ตรวจสอบกับ Limit ของแพลน**
   - เปรียบเทียบ Usage กับ Included Quota
   - Within Limit: ไม่มีค่าใช้จ่ายเพิ่ม
   - Over Limit: คำนวณ Overage

5. **Calculate Overage Cost / คำนวณค่าใช้จ่ายส่วนเกิน**
   - Overage = (Usage - Included Quota) × Per Unit Rate
   - Tiered Pricing: อัตราลดลงเมื่อใช้มาก
   - ตัวอย่าง: API Calls 50,000 included, $0.001 per extra call

6. **Add to Next Invoice / เพิ่มใน Invoice ถัดไป**
   - Usage Line Items ถูกเพิ่มใน Invoice ของรอบถัดไป
   - แสดง Breakdown: Metric, Quantity, Unit Price, Total
   - Arrears Billing: เก็บเงินหลังใช้งาน

7. **Send Usage Alert / ส่งแจ้งเตือนการใช้งาน**
   - แจ้งเตือนเมื่อถึง 80%, 90%, 100% ของ Quota
   - แนะนำ Upgrade เมื่อใกล้หมด Quota
   - Hard Limit: หยุดให้บริการเมื่อเกิน (Optional)
   - Soft Limit: อนุญาตให้เกินแต่เก็บเงินเพิ่ม

8. **Dashboard Usage Report / รายงานการใช้งาน**
   - แสดง Real-time Usage ใน Dashboard
   - กราฟ Usage Over Time
   - Forecast ค่าใช้จ่ายสิ้นเดือน
   - Export Report เป็น CSV

---

### 8. Tax & Compliance Flow / Flow ภาษีและการปฏิบัติตามกฎหมาย

```
┌─────────────────┐
│  Determine      │
│  Customer       │
│  Location       │
│  (Billing       │
│   Address)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Identify       │
│  Applicable     │
│  Tax Rules      │
│  (Country/      │
│   State/City)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Tax      │
│  Exemption      │
│  (B2B / Tax ID /│
│   Non-profit)   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Exempt│  │Taxable   │
└──┬───┘  └──┬───────┘
   │         │
   │         ▼
   │    ┌─────────────────┐
   │    │  Calculate Tax  │
   │    │  Amount         │
   │    │  (VAT/GST/      │
   │    │   Sales Tax)    │
   │    └────────┬────────┘
   │             │
   └──────┬──────┘
          │
          ▼
┌─────────────────┐
│  Generate       │
│  Tax-compliant  │
│  Invoice        │
│  (Tax ID/       │
│   Rate/Amount)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Collect &      │
│  Remit Tax      │
│  to Authorities │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate Tax   │
│  Reports        │
│  (Monthly/      │
│   Quarterly/    │
│   Annual)       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Determine Customer Location / ระบุที่ตั้งลูกค้า**
   - ใช้ Billing Address เป็นหลัก
   - ตรวจสอบ IP Address เป็น Secondary
   - กรณี B2B: ใช้ที่อยู่ธุรกิจ

2. **Identify Tax Rules / ระบุกฎภาษีที่เกี่ยวข้อง**
   - ประเทศไทย: VAT 7%
   - EU: VAT ตาม Country (19-27%)
   - US: Sales Tax ตาม State + City (Nexus Rules)
   - Singapore: GST 9%
   - ใช้ Tax Provider (Stripe Tax / TaxJar / Avalara)

3. **Check Tax Exemption / ตรวจสอบการยกเว้นภาษี**
   - B2B ใน EU: Reverse Charge (ถ้ามี VAT ID ถูกต้อง)
   - Non-profit Organizations: ยกเว้นในบาง Region
   - ตรวจสอบ Tax ID ถูกต้อง (VIES Validation สำหรับ EU)

4. **Calculate Tax Amount / คำนวณภาษี**
   - Tax Inclusive: ราคารวม Tax แล้ว (แสดง Tax แยก)
   - Tax Exclusive: บวก Tax เพิ่มจากราคา
   - คำนวณแยกตาม Line Item (บางรายการอาจมี Tax Rate ต่างกัน)

5. **Generate Tax-compliant Invoice / สร้าง Invoice ที่ถูกต้องตามกฎหมาย**
   - ระบุ: Seller Tax ID, Buyer Tax ID (ถ้ามี)
   - ระบุ: Tax Rate, Tax Amount, Total with Tax
   - ปฏิบัติตามข้อกำหนดของแต่ละประเทศ (e-Tax Invoice สำหรับไทย)
   - Sequential Invoice Numbering

6. **Collect & Remit Tax / เก็บและนำส่งภาษี**
   - รวบรวมภาษีที่เก็บจากลูกค้า
   - นำส่งภาษีให้หน่วยงานที่เกี่ยวข้อง (กรมสรรพากร, EU Tax Authority)
   - กำหนดรอบนำส่ง (รายเดือน / รายไตรมาส)

7. **Generate Tax Reports / สร้างรายงานภาษี**
   - รายงาน VAT/GST: ยอดขาย, Tax Collected, Tax Paid
   - EC Sales List (สำหรับ EU B2B)
   - Withholding Tax Report (สำหรับบาง Region)
   - Export สำหรับ Auditor / Accountant

---

## 📝 Notes / หมายเหตุ

### Payment Gateway Integration

| Gateway | Region | Features |
|---------|--------|----------|
| Stripe | Global | Cards, Wallets, ACH, SEPA |
| Omise | SEA/Japan | Cards, PromptPay, TrueMoney |
| Braintree | Global | PayPal, Cards, Venmo |
| Adyen | Global | Cards, Local Payments |
| GoCardless | EU/UK | Direct Debit, Bank Transfer |

- ใช้ Payment Token (ไม่เก็บ Card Number ใน Database)
- PCI DSS Level 1 Compliance
- 3D Secure 2.0 สำหรับ Strong Customer Authentication
- Webhook สำหรับ Payment Events (charge.succeeded, charge.failed)

### Revenue Recognition (ASC 606 / IFRS 15)

- Recognize Revenue ตามระยะเวลาให้บริการ (Over Time)
- Deferred Revenue: เงินที่รับล่วงหน้า (Annual Plan)
- Proration สำหรับ Mid-cycle Changes
- Revenue Schedule: บันทึกรายได้รายเดือน

### Key Metrics

| Metric | Formula | Description |
|--------|---------|-------------|
| MRR | Sum of Monthly Recurring Revenue | รายได้ประจำต่อเดือน |
| ARR | MRR × 12 | รายได้ประจำต่อปี |
| Churn Rate | Cancellations / Total Subscribers | อัตราการยกเลิก |
| ARPU | MRR / Total Subscribers | รายได้ต่อลูกค้า |
| LTV | ARPU / Churn Rate | มูลค่าตลอดชีพลูกค้า |
| CAC | Marketing Spend / New Customers | ต้นทุนได้ลูกค้าใหม่ |
| Net Revenue Retention | (MRR + Expansion - Contraction - Churn) / Starting MRR | การรักษารายได้สุทธิ |

### Webhook Events

```
subscription.created      ► เมื่อสร้าง Subscription ใหม่
subscription.updated      ► เมื่อเปลี่ยนแพลน / อัปเดต
subscription.canceled     ► เมื่อยกเลิก
subscription.trial_ending ► 3 วันก่อนหมดทดลอง
invoice.created           ► เมื่อสร้าง Invoice
invoice.paid              ► เมื่อชำระสำเร็จ
invoice.payment_failed    ► เมื่อชำระไม่สำเร็จ
charge.succeeded          ► เมื่อเรียกเก็บเงินสำเร็จ
charge.failed             ► เมื่อเรียกเก็บเงินล้มเหลว
customer.updated          ► เมื่ออัปเดตข้อมูลลูกค้า
```

- ใช้ HMAC Signature เพื่อ Verify Webhook
- Retry Policy: 3 ครั้ง (1min, 5min, 30min)
- Idempotency Key สำหรับป้องกัน Duplicate Processing
