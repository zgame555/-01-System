# Affiliate Marketing System Flow / Flow ระบบ Affiliate Marketing

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ Affiliate Marketing ครอบคลุมกระบวนการสำคัญตั้งแต่การสมัคร Affiliate การสร้าง Link การติดตาม Click การระบุ Conversion การคำนวณ Commission และการจ่ายเงิน

---

## 🔄 Core Flows / Flow หลัก

### 1. Affiliate Registration Flow / Flow การสมัคร Affiliate

```
┌─────────────────┐
│  Apply to       │
│  Affiliate      │
│  Program        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Submit Profile │
│  & Channel Info │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review &       │
│  Verification   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Approve│ │Reject│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Notify Reason
   ▼
┌─────────────────┐
│  Assign Tier &  │
│  Commission Rate│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Setup Payment  │
│  Method         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Access         │
│  Dashboard      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Apply / สมัครโปรแกรม**
   - กรอกข้อมูลส่วนตัว/บริษัท
   - ระบุ Channel (Website, Blog, YouTube, Social Media)
   - ยอมรับ Terms & Conditions

2. **Submit Profile / ส่งข้อมูล**
   - URL ของเว็บไซต์/Channel
   - Traffic Statistics
   - Content Niche/Category

3. **Review / ตรวจสอบ**
   - ตรวจสอบคุณภาพ Content
   - ตรวจสอบ Traffic (ขั้นต่ำ)
   - ตรวจสอบ Brand Safety

4. **Assign Tier / กำหนด Tier**
   - Bronze: Commission 5%
   - Silver: Commission 8%
   - Gold: Commission 12%
   - Platinum: Custom Rate

5. **Payment Setup / ตั้งค่าการชำระ**
   - เลือกวิธี: Bank Transfer, PayPal, Crypto
   - กำหนด Minimum Payout Threshold
   - Tax Information (W-9/W-8BEN)

6. **Dashboard / เข้าถึง Dashboard**
   - ดู Performance Metrics
   - สร้าง Affiliate Links
   - ดาวน์โหลด Creative Assets

---

### 2. Link Generation Flow / Flow การสร้างลิงก์

```
┌─────────────────┐
│  Select Product │
│  / Landing Page │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Affiliate Link │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Embed Tracking │
│  Parameters     │
└────────┬────────┘
         │
    ┌────┴─────────┬────────────┐
    │              │            │
    ▼              ▼            ▼
┌──────┐   ┌──────────┐  ┌──────────┐
│Text  │   │Banner    │  │Deep Link │
│Link  │   │/Widget   │  │(App)     │
└──┬───┘   └──┬───────┘  └──┬───────┘
   │          │             │
   └────┬─────┴─────────────┘
        │
        ▼
┌─────────────────┐
│  Shorten URL    │
│  (Optional)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Share on       │
│  Channel        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Select Product / เลือกสินค้า**
   - เลือกจาก Product Catalog
   - เลือก Landing Page
   - เลือก Campaign/Offer

2. **Generate Link / สร้างลิงก์**
   - Append Affiliate ID
   - ใส่ Sub ID สำหรับ Tracking แยก Channel
   - Format: domain.com/?ref=AFF123&sub=youtube

3. **Tracking Parameters / พารามิเตอร์ติดตาม**
   - Affiliate ID
   - Sub ID (Channel, Placement)
   - Campaign ID
   - Click ID (Unique per click)

4. **Link Types / ประเภทลิงก์**
   - Text Link: ลิงก์ข้อความ
   - Banner: รูปภาพพร้อมลิงก์
   - Deep Link: เปิดตรงไปยังหน้าสินค้าใน App

5. **URL Shortener / ย่อ URL**
   - ย่อ URL สำหรับ Social Media
   - Custom Slug (ถ้ามี)
   - QR Code Generation

6. **Share / แชร์**
   - โพสต์บน Website/Blog
   - แชร์บน Social Media
   - ใส่ใน Email Newsletter

---

### 3. Click Tracking Flow / Flow การติดตาม Click

```
┌─────────────────┐
│  User Clicks    │
│  Affiliate Link │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Tracking       │
│  Server         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Record Click   │
│  Data           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Cookie /   │
│  Fingerprint    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Fraud Check    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Fraud │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Flag & Block
   ▼
┌─────────────────┐
│  Redirect to    │
│  Merchant       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **User Click / ผู้ใช้คลิก**
   - คลิกลิงก์ Affiliate
   - ส่งไปยัง Tracking Server

2. **Tracking Server / เซิร์ฟเวอร์ติดตาม**
   - รับ Request พร้อม Parameters
   - Parse Affiliate ID, Sub ID
   - Generate Unique Click ID

3. **Record Data / บันทึกข้อมูล**
   - Timestamp, IP Address, User Agent
   - Referrer URL
   - Device Type, OS, Browser

4. **Set Cookie / ตั้ง Cookie**
   - First-party Cookie (30 วัน)
   - Cookie-less Tracking (Fingerprint, Server-side)
   - Attribution Window กำหนด

5. **Fraud Check / ตรวจ Fraud**
   - Bot Detection (User Agent Pattern)
   - Click Flooding (IP Rate Limit)
   - Click Injection Detection
   - VPN/Proxy Detection

6. **Redirect / ส่งไปยัง Merchant**
   - 302 Redirect ไปยังหน้าสินค้า
   - ส่ง Click ID ให้ Merchant
   - แสดงหน้าสินค้าแก่ผู้ใช้

---

### 4. Conversion Attribution Flow / Flow การระบุที่มา Conversion

```
┌─────────────────┐
│  User Converts  │
│  (Purchase/Lead)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Merchant       │
│  Fires Postback │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Match Click    │
│  to Conversion  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Match │  │No Match  │
│Found │  │          │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Organic (No Commission)
   ▼
┌─────────────────┐
│  Validate       │
│  Conversion     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Attribute to   │
│  Affiliate      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Record as      │
│  Pending        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Conversion / ผู้ใช้ทำ Conversion**
   - ซื้อสินค้า, สมัครสมาชิก, กรอกฟอร์ม
   - บันทึก Order ID, Amount

2. **Postback / ส่ง Postback**
   - Server-to-Server Postback
   - Pixel Tracking (Client-side)
   - API Callback

3. **Match / จับคู่**
   - ค้นหา Click ID จาก Cookie
   - ถ้าไม่มี Cookie ► ใช้ Fingerprint
   - ตรวจสอบ Attribution Window (ยังไม่หมดอายุ)

4. **Validate / ตรวจสอบ**
   - ตรวจ Duplicate Conversion
   - ตรวจ Refund/Cancellation
   - ตรวจ Fraud Pattern

5. **Attribute / ระบุ Affiliate**
   - Last Click Attribution (Default)
   - กำหนด Conversion ให้ Affiliate
   - บันทึก Affiliate ID + Commission Rate

6. **Record Pending / บันทึกรอยืนยัน**
   - Status = Pending (รอ Validation Period)
   - Validation Period: 30-90 วัน (สำหรับ Refund)
   - Merchant อนุมัติหลังพ้น Period

---

### 5. Commission Calculation Flow / Flow การคำนวณ Commission

```
┌─────────────────┐
│  Conversion     │
│  Approved       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Lookup         │
│  Commission     │
│  Structure      │
└────────┬────────┘
         │
    ┌────┴─────────┬────────────┐
    │              │            │
    ▼              ▼            ▼
┌──────┐   ┌──────────┐  ┌──────────┐
│% of  │   │Flat Fee  │  │Tiered   │
│Sale  │   │per Conv  │  │/Bonus    │
└──┬───┘   └──┬───────┘  └──┬───────┘
   │          │             │
   └────┬─────┴─────────────┘
        │
        ▼
┌─────────────────┐
│  Calculate      │
│  Amount         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply Bonus /  │
│  Deductions     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add to         │
│  Affiliate      │
│  Balance        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Approved / อนุมัติ**
   - Merchant อนุมัติ Conversion
   - ผ่าน Validation Period แล้ว
   - ไม่มี Refund/Chargeback

2. **Commission Structure / โครงสร้าง Commission**
   - Percentage: 5-15% ของยอดขาย
   - Flat Fee: $10 ต่อ Conversion
   - Tiered: ยิ่งขายมาก Commission ยิ่งสูง

3. **Calculate / คำนวณ**
   - Commission = Order Amount × Rate
   - หัก Discount/Coupon (ถ้ากำหนด)
   - หัก Tax (ถ้ามี)

4. **Bonus / โบนัส**
   - Performance Bonus (ถ้าเกิน Target)
   - First Sale Bonus
   - Seasonal Multiplier

5. **Add to Balance / เพิ่มในยอดคงเหลือ**
   - อัปเดต Affiliate Balance
   - บันทึก Transaction History
   - อัปเดต Tier (ถ้าถึง Threshold)

---

### 6. Payout Flow / Flow การจ่ายเงิน

```
┌─────────────────┐
│  Payout Cycle   │
│  Trigger        │
│  (Monthly)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Minimum  │
│  Threshold      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Above │  │Below     │
│Min   │  │Min       │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Carry Forward
   ▼
┌─────────────────┐
│  Generate       │
│  Payout Report  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Process        │
│  Payment        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Payment   │
│  Notification   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Tax Document   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Payout Cycle / รอบจ่ายเงิน**
   - Net-30: จ่ายทุกเดือน
   - Net-15: จ่ายทุก 15 วัน
   - On-demand: จ่ายเมื่อขอ (Premium Affiliates)

2. **Minimum Check / ตรวจขั้นต่ำ**
   - Minimum Payout: $50-$100
   - ถ้ายังไม่ถึง ► ยกยอดไปเดือนถัดไป

3. **Payout Report / สร้างรายงาน**
   - สรุป Conversions ที่ Approved
   - คำนวณ Total Commission
   - หัก Adjustments (Refunds, Clawback)

4. **Process Payment / ดำเนินการจ่าย**
   - Bank Transfer (ACH, Wire)
   - PayPal / Wise
   - สกุลเงินตาม Affiliate Preference

5. **Notification / แจ้งเตือน**
   - Email แจ้ง Payment Processed
   - แจ้ง Transaction ID
   - อัปเดต Dashboard Balance = 0

6. **Tax Document / เอกสารภาษี**
   - สร้าง 1099 (US) / Tax Invoice
   - สรุปรายได้ประจำปี
   - ส่ง Affiliate สำหรับยื่นภาษี

---

## 📝 Notes / หมายเหตุ

### Error Handling / การจัดการข้อผิดพลาด

- Cookie Blocking: ใช้ Server-side Tracking
- Payment Failure: Auto-retry + Notify
- Conversion Dispute: Investigation Workflow
- Affiliate Fraud: Auto-suspend + Review

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- Click Tracking ต้อง < 50ms Redirect Time
- Real-time Commission Dashboard
- Batch Processing สำหรับ Payout
- CDN สำหรับ Banner/Creative Delivery

### Security Considerations / ข้อควรพิจารณาด้านความปลอดภัย

- Click Fraud Detection & Prevention
- Cookie Stuffing Prevention
- Commission Clawback สำหรับ Fraudulent Conversions
- Secure Postback URLs (HMAC Signature)

### Integration Points / จุดเชื่อมต่อ

- E-commerce Platform: Shopify, WooCommerce, Magento
- Payment: PayPal, Wise, Stripe
- Analytics: Google Analytics, Mixpanel
- CRM: HubSpot, Salesforce

---

**Last Updated:** February 24, 2026
