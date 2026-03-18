# Loyalty / Rewards System Flow / Flow ระบบสมาชิกสะสมคะแนน

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบสมาชิกสะสมคะแนน (Loyalty / Rewards System) ครอบคลุมกระบวนการสำคัญต่างๆ ตั้งแต่การสมัครสมาชิก, การสะสมคะแนน, การแลกคะแนน, การจัดการระดับสมาชิก, แคตตาล็อกรางวัล, แคมเปญโปรโมชัน, พาร์ทเนอร์, การหมดอายุคะแนน และการวิเคราะห์ข้อมูล

---

## 🔄 Core Flows / Flow หลัก

### 1. Member Enrollment Flow / Flow การสมัครสมาชิก

```
┌─────────────────┐
│  Customer       │
│  Registers      │
│  (App/Web/      │
│   In-Store)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Enter Profile  │
│  Information    │
│  (Name/Email/   │
│   Phone/DOB)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify         │
│  Identity       │
│  (OTP/Email     │
│   Confirm)      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Retry Verification
   │
   ▼
┌─────────────────┐
│  Assign Initial │
│  Tier           │
│  (Bronze/Basic) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Grant Welcome  │
│  Bonus Points   │
│  (e.g. 100 pts) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Issue Member   │
│  Card / App     │
│  Barcode        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Welcome   │
│  Email & App    │
│  Onboarding     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Customer Registers / ลูกค้าสมัครสมาชิก**
   - สมัครผ่าน Mobile App, Website, หรือ ณ จุดขาย (In-Store)
   - กรอกข้อมูลเบื้องต้น หรือ Social Login (Google, Facebook, LINE)
   - ยอมรับ Terms & Conditions, Privacy Policy

2. **Enter Profile Information / กรอกข้อมูลส่วนตัว**
   - ชื่อ-นามสกุล, อีเมล, เบอร์โทรศัพท์
   - วันเกิด (สำหรับ Birthday Reward)
   - เพศ, ที่อยู่ (Optional, สำหรับ Targeted Offers)
   - Preferences: หมวดหมู่สินค้าที่สนใจ

3. **Verify Identity / ยืนยันตัวตน**
   - ส่ง OTP ผ่าน SMS หรือ Email
   - ตรวจสอบ Duplicate (เบอร์โทร/อีเมลซ้ำ)
   - ป้องกัน Fake Account

4. **Assign Initial Tier / กำหนดระดับเริ่มต้น**
   - กำหนดเป็นระดับต่ำสุด (Bronze / Basic / Member)
   - สร้าง Member ID (Unique)
   - ตั้ง Tier Evaluation Period (ปฏิทินปี / 12 เดือนต่อเนื่อง)

5. **Grant Welcome Bonus Points / มอบคะแนนต้อนรับ**
   - ให้คะแนนต้อนรับ (เช่น 100 คะแนน)
   - คะแนนมีอายุตาม Expiry Policy
   - แจ้งเตือนคะแนนที่ได้รับ

6. **Issue Member Card / App Barcode / ออกบัตรสมาชิก**
   - บัตรพลาสติก (Physical Card) สำหรับ In-Store
   - Digital Card ใน App (Barcode / QR Code)
   - เชื่อมบัตรกับ Apple Wallet / Google Pay

7. **Send Welcome Email / ส่งอีเมลต้อนรับ**
   - อีเมลต้อนรับพร้อม Member ID
   - อธิบาย Benefits ของโปรแกรม
   - คู่มือเริ่มต้นสะสมคะแนน

---

### 2. Points Earning Flow / Flow การสะสมคะแนน

```
┌─────────────────┐
│  Member Makes   │
│  a Purchase     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Identify       │
│  Member         │
│  (Card/Phone/   │
│   App Scan)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Transaction    │
│  (Amount/       │
│   Category/     │
│   Eligible)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Base Points    │
│  (Earn Rate ×   │
│   Amount)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply Bonus    │
│  Multiplier     │
│  (Tier Bonus/   │
│   Campaign/     │
│   Category)     │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────┐
│  Earning Sources                    │
│                                     │
│  ┌────────┐ ┌────────┐ ┌────────┐  │
│  │Purchase│ │Activity│ │Referral│  │
│  │(Buy)   │ │(Review/│ │(Invite │  │
│  │        │ │ Survey)│ │ Friend)│  │
│  └────────┘ └────────┘ └────────┘  │
│  ┌────────┐ ┌────────┐             │
│  │Birthday│ │Partner │             │
│  │Bonus   │ │Earn    │             │
│  └────────┘ └────────┘             │
└────────┬────────────────────────────┘
         │
         ▼
┌─────────────────┐
│  Credit Points  │
│  to Account     │
│  (Pending ►     │
│   Confirmed)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify Member  │
│  (Push/SMS/     │
│   In-App)       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Member Makes a Purchase / สมาชิกทำการซื้อ**
   - ซื้อสินค้าที่ร้านค้า, ออนไลน์, หรือ Partner
   - ต้องแจ้ง Member ID ก่อนชำระเงิน
   - รองรับ Retroactive: เพิ่มคะแนนย้อนหลังจาก Receipt

2. **Identify Member / ระบุตัวสมาชิก**
   - สแกนบัตรสมาชิก / QR Code จาก App
   - แจ้งเบอร์โทรศัพท์
   - Auto-detect จาก Payment Method (Linked Card)

3. **Validate Transaction / ตรวจสอบรายการ**
   - ตรวจสอบยอดเงิน (Minimum Purchase Threshold)
   - ตรวจสอบหมวดหมู่สินค้า (บางหมวดไม่ได้คะแนน)
   - ตรวจสอบว่า Transaction ยังไม่เคยให้คะแนน (Idempotent)

4. **Calculate Base Points / คำนวณคะแนนพื้นฐาน**
   - Earn Rate: เช่น 1 คะแนน ต่อ 25 บาท
   - คำนวณจากยอดก่อน Tax (หรือรวม Tax ตาม Policy)
   - ปัดเศษลง (Floor)

5. **Apply Bonus Multiplier / ใช้ตัวคูณโบนัส**
   - Tier Bonus: Silver 1.5x, Gold 2x, Platinum 3x
   - Campaign Bonus: Double Points Day
   - Category Bonus: ร้านอาหาร 3x, ท่องเที่ยว 5x
   - Stacking Rules: กำหนดว่าโบนัสซ้อนกันได้หรือไม่

6. **Earning Sources / แหล่งที่มาของคะแนน**
   - **Purchase**: ซื้อสินค้าและบริการ
   - **Activity**: เขียนรีวิว, ทำแบบสำรวจ, เข้า App รายวัน
   - **Referral**: แนะนำเพื่อน (ได้ทั้งผู้แนะนำและผู้ถูกแนะนำ)
   - **Birthday**: คะแนนโบนัสวันเกิด
   - **Partner**: ใช้จ่ายกับพาร์ทเนอร์

7. **Credit Points to Account / เพิ่มคะแนนเข้าบัญชี**
   - Pending Points: รอยืนยัน (7-14 วัน สำหรับ Return Period)
   - Confirmed Points: พร้อมใช้งาน
   - อัปเดต Point Balance แบบ Real-time

8. **Notify Member / แจ้งเตือนสมาชิก**
   - Push Notification: "คุณได้รับ 50 คะแนน!"
   - SMS: สรุปคะแนนสะสม
   - In-App: แสดง Point Animation

---

### 3. Points Redemption Flow / Flow การแลกคะแนน

```
┌─────────────────┐
│  Member Browses │
│  Rewards        │
│  Catalog        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Reward  │
│  Item           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Points   │
│  Balance        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Enough│  │Not       │
│Points│  │Enough    │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Show Points Needed
   │              + Earn Suggestions
   │
   ▼
┌─────────────────┐
│  Confirm        │
│  Redemption     │
│  (Review &      │
│   Accept)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Deduct Points  │
│  from Balance   │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────┐
│  Fulfillment                        │
│                                     │
│  ┌──────────┐  ┌──────────┐        │
│  │Digital   │  │Physical  │        │
│  │(Voucher/ │  │(Ship     │        │
│  │ E-code)  │  │ Product) │        │
│  └──────────┘  └──────────┘        │
│  ┌──────────┐  ┌──────────┐        │
│  │Discount  │  │Experience│        │
│  │Coupon    │  │(Event/   │        │
│  │          │  │ Service) │        │
│  └──────────┘  └──────────┘        │
└────────┬────────────────────────────┘
         │
         ▼
┌─────────────────┐
│  Send           │
│  Confirmation & │
│  Delivery Info  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Member Browses Rewards Catalog / สมาชิกดูแคตตาล็อกรางวัล**
   - เข้า App > Rewards Section
   - ดูตามหมวดหมู่: Shopping, Dining, Travel, Electronics
   - กรองตามคะแนน: "แลกได้ตอนนี้" / "ใกล้ถึงแล้ว"

2. **Select Reward Item / เลือกรางวัล**
   - ดูรายละเอียดรางวัล: รูป, คำอธิบาย, เงื่อนไข
   - ตรวจสอบ Stock (จำนวนที่เหลือ)
   - ตรวจสอบวันหมดอายุของรางวัล

3. **Check Points Balance / ตรวจสอบยอดคะแนน**
   - แสดงคะแนนที่มี vs คะแนนที่ต้องใช้
   - ถ้าไม่พอ: แสดงจำนวนที่ต้องสะสมเพิ่ม
   - เสนอ Points + Cash Option (จ่ายคะแนนบางส่วน + เงินสด)

4. **Confirm Redemption / ยืนยันการแลก**
   - แสดง Summary: รางวัล, คะแนนที่ใช้, คะแนนคงเหลือ
   - ยืนยัน PIN / Biometric
   - ยอมรับ Terms & Conditions ของรางวัล

5. **Deduct Points from Balance / หักคะแนน**
   - หักคะแนนจาก Account ทันที (Atomic Transaction)
   - ใช้หลัก FIFO (First In, First Out) หักคะแนนเก่าก่อน
   - บันทึก Redemption Transaction

6. **Fulfillment / การจัดส่งรางวัล**
   - **Digital**: ส่ง E-voucher / E-code ทาง Email + App ทันที
   - **Physical**: จัดส่งสินค้าทางไปรษณีย์ (3-7 วัน)
   - **Discount Coupon**: เพิ่มเข้า App สำหรับใช้ครั้งถัดไป
   - **Experience**: จองวัน-เวลาสำหรับ Event / Service

7. **Send Confirmation / ส่งการยืนยัน**
   - ส่ง Confirmation Email + Push Notification
   - ให้ Tracking Number (กรณี Physical)
   - แสดง Expiry Date ของ Voucher / Coupon

---

### 4. Tier Management Flow / Flow การจัดการระดับสมาชิก

```
┌─────────────────┐
│  Define Tier    │
│  Structure      │
│  (Bronze/Silver/│
│   Gold/Platinum)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set            │
│  Qualification  │
│  Criteria       │
│  (Points/Spend/ │
│   Visits)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Evaluate       │
│  Member         │
│  Activity       │
│  (Monthly/      │
│   Quarterly)    │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────┐
│  Tier Change Decision               │
│                                     │
│  ┌──────────────┐ ┌──────────────┐  │
│  │ Upgrade      │ │ Maintain     │  │
│  │ (Met Higher  │ │ (Met Current │  │
│  │  Criteria)   │ │  Criteria)   │  │
│  └──────┬───────┘ └──────┬───────┘  │
│         │                │          │
│  ┌──────────────┐        │          │
│  │ Downgrade    │        │          │
│  │ (Below       │        │          │
│  │  Criteria)   │        │          │
│  └──────┬───────┘        │          │
│         │                │          │
└─────────┼────────────────┼──────────┘
          │                │
          └───────┬────────┘
                  │
                  ▼
┌─────────────────┐
│  Update Tier    │
│  & Benefits     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify Member  │
│  (Congrats /    │
│   Maintain /    │
│   Warning)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Activate Tier  │
│  Benefits       │
│  (Earn Rate/    │
│   Perks/Access) │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Define Tier Structure / กำหนดโครงสร้างระดับ**
   - Bronze (สมาชิกทั่วไป)
   - Silver (สมาชิกเงิน)
   - Gold (สมาชิกทอง)
   - Platinum (สมาชิกแพลทินัม)
   - กำหนดสี, ไอคอน, ชื่อสำหรับแต่ละระดับ

2. **Set Qualification Criteria / กำหนดเกณฑ์คุณสมบัติ**
   - Points-based: Bronze 0, Silver 5,000, Gold 15,000, Platinum 50,000
   - Spend-based: ยอดใช้จ่ายสะสม
   - Visit-based: จำนวนครั้งที่ใช้บริการ
   - Hybrid: ผสมหลายเกณฑ์
   - Evaluation Period: ปฏิทินปี / 12 เดือนต่อเนื่อง

3. **Evaluate Member Activity / ประเมินกิจกรรมสมาชิก**
   - Batch Job ประเมินทุกสิ้นเดือน / สิ้นไตรมาส
   - คำนวณ Qualifying Points (แยกจาก Redeemable Points)
   - ตรวจสอบว่าถึงเกณฑ์ระดับถัดไปหรือไม่

4. **Tier Change Decision / ตัดสินใจเปลี่ยนระดับ**
   - **Upgrade**: คะแนน/ยอดถึงเกณฑ์ระดับที่สูงกว่า ► เลื่อนขั้นทันที
   - **Maintain**: คะแนน/ยอดรักษาเกณฑ์ระดับปัจจุบัน ► คงระดับ
   - **Downgrade**: คะแนน/ยอดต่ำกว่าเกณฑ์ ► ลดระดับ (มี Grace Period)
   - Soft Landing: ลดทีละ 1 ระดับ (ไม่ตกจาก Gold ไป Bronze โดยตรง)

5. **Update Tier & Benefits / อัปเดตระดับและสิทธิประโยชน์**
   - เปลี่ยน Tier ใน Member Profile
   - อัปเดต Earn Rate (ตัวคูณคะแนน)
   - เปิด/ปิด Benefits ตามระดับ

6. **Notify Member / แจ้งเตือนสมาชิก**
   - Upgrade: "ยินดีด้วย! คุณเลื่อนเป็นสมาชิก Gold"
   - Maintain: "คุณรักษาระดับ Silver สำเร็จ"
   - Warning: "เหลืออีก 2,000 คะแนน เพื่อรักษาระดับ Gold"
   - Downgrade: "ระดับของคุณเปลี่ยนเป็น Silver พร้อมคำแนะนำกลับมา"

7. **Activate Tier Benefits / เปิดใช้สิทธิประโยชน์**
   - Earn Rate: 1x (Bronze), 1.5x (Silver), 2x (Gold), 3x (Platinum)
   - Exclusive Perks: Priority Service, Lounge Access, Free Shipping
   - Birthday Multiplier: 5x สำหรับ Platinum
   - Exclusive Sales: Early Access สำหรับ Gold+

---

### 5. Rewards Catalog Flow / Flow แคตตาล็อกรางวัล

```
┌─────────────────┐
│  Create Reward  │
│  Item           │
│  (Product/      │
│   Voucher/      │
│   Experience)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Category   │
│  & Tags         │
│  (Shopping/     │
│   Dining/       │
│   Travel)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Points     │
│  Required       │
│  (Fixed/Tier-   │
│   based)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Stock &    │
│  Inventory      │
│  (Limited/      │
│   Unlimited)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Validity   │
│  Period         │
│  (Start/End/    │
│   Voucher       │
│   Expiry)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Upload Images  │
│  & Description  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review &       │
│  Publish        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Active│  │Draft /   │
│(Live)│  │Scheduled │
└──────┘  └──────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Reward Item / สร้างรางวัล**
   - ประเภท: Physical Product, E-Voucher, Discount Coupon, Experience
   - ระบุชื่อ, รายละเอียด, เงื่อนไขการใช้
   - กำหนด Redemption Channel (Online / In-Store / Both)

2. **Set Category & Tags / กำหนดหมวดหมู่**
   - หมวดหมู่หลัก: Shopping, Dining, Travel, Entertainment, Lifestyle
   - Tags: New, Popular, Limited, Exclusive, Seasonal
   - Tier Restriction: บางรางวัลเฉพาะ Gold+ เท่านั้น

3. **Set Points Required / กำหนดคะแนนที่ต้องใช้**
   - Fixed Points: คะแนนเท่ากันทุก Tier
   - Tier-based: Platinum ใช้คะแนนน้อยกว่า Bronze
   - Points + Cash: จ่ายบางส่วนด้วยคะแนน + เงินสด
   - Variable Points: ตามมูลค่ารางวัล

4. **Set Stock & Inventory / กำหนดจำนวนสต็อก**
   - Limited Stock: มีจำนวนจำกัด (แสดง "เหลือ X ชิ้น")
   - Unlimited: E-Voucher, Digital Rewards
   - Per-member Limit: แลกได้ไม่เกิน X ครั้ง/คน
   - Alert เมื่อ Stock ใกล้หมด

5. **Set Validity Period / กำหนดระยะเวลา**
   - Campaign Period: วันเริ่ม-สิ้นสุดของ Reward ใน Catalog
   - Voucher Expiry: อายุการใช้งานหลังแลก (30/60/90 วัน)
   - Blackout Dates: วันที่ใช้ไม่ได้ (เทศกาล, วันหยุดนักขัตฤกษ์)

6. **Upload Images & Description / อัปโหลดรูปและคำอธิบาย**
   - รูปรางวัล (หลายมุม สำหรับ Physical)
   - รายละเอียดสินค้า / เงื่อนไข Voucher
   - วิธีใช้งาน (How to Redeem)

7. **Review & Publish / ตรวจสอบและเผยแพร่**
   - Draft: ยังไม่แสดงให้สมาชิก
   - Active: เปิดให้แลก
   - Scheduled: ตั้งเวลาเปิดล่วงหน้า
   - Sold Out: หมดสต็อก
   - Archived: เลิกให้แลก

---

### 6. Campaign / Promotion Flow / Flow แคมเปญโปรโมชัน

```
┌─────────────────┐
│  Create         │
│  Campaign       │
│  (Name/Type/    │
│   Objective)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define Earning │
│  Rules          │
│  (Double Points/│
│   Bonus/Extra)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Target  │
│  Segment        │
│  (All/Tier/     │
│   Behavior/     │
│   Custom)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Schedule   │
│  (Start/End/    │
│   Recurring)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Budget &   │
│  Limits         │
│  (Max Points/   │
│   Max Members)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create         │
│  Communication  │
│  (Email/Push/   │
│   In-App/SMS)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Activate       │
│  Campaign       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Monitor        │
│  Performance    │
│  (Real-time     │
│   Dashboard)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Campaign Ends  │
│  ► Generate     │
│    Report       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Campaign / สร้างแคมเปญ**
   - ตั้งชื่อ, คำอธิบาย, วัตถุประสงค์
   - ประเภท: Points Multiplier, Bonus Points, Spend & Earn, Challenge
   - กำหนด KPI: Incremental Spend, New Members, Engagement Rate

2. **Define Earning Rules / กำหนดกฎการได้คะแนน**
   - Double Points: 2x คะแนนทุกการซื้อ
   - Bonus Points: ได้คะแนนเพิ่ม 500 เมื่อซื้อครบ 2,000 บาท
   - Category Bonus: 5x คะแนนสำหรับหมวดอาหาร
   - Challenge: ซื้อครบ 5 ครั้งใน 1 เดือน ได้ 1,000 คะแนน

3. **Select Target Segment / เลือกกลุ่มเป้าหมาย**
   - All Members: ทุกสมาชิก
   - Tier-based: เฉพาะ Gold+ เท่านั้น
   - Behavior-based: สมาชิกที่ไม่ได้ซื้อ 30 วัน (Win-back)
   - Custom: เลือกจาก CRM Segment
   - Geo-targeted: เฉพาะพื้นที่ที่กำหนด

4. **Set Schedule / กำหนดตารางเวลา**
   - Start Date / End Date
   - Recurring: ทุกวันจันทร์, ทุกต้นเดือน
   - Flash Campaign: 24 ชั่วโมงเท่านั้น
   - Seasonal: เทศกาลสงกรานต์, ปีใหม่

5. **Set Budget & Limits / กำหนดงบประมาณ**
   - Maximum Points Budget: ไม่เกิน 1,000,000 คะแนน
   - Per-member Cap: ไม่เกิน 5,000 คะแนน/คน
   - Maximum Participants: จำกัดจำนวนสมาชิกที่เข้าร่วม
   - Auto-stop เมื่อถึง Budget

6. **Create Communication / สร้างสื่อสาร**
   - Email Campaign: ส่งก่อนเริ่ม 3 วัน
   - Push Notification: วันเริ่มแคมเปญ
   - In-App Banner: แสดงตลอดช่วงแคมเปญ
   - SMS: สำหรับแคมเปญสำคัญ

7. **Activate Campaign / เปิดแคมเปญ**
   - เปิดใช้งานตาม Schedule
   - Earning Rules เริ่มมีผล
   - Communication ถูกส่งอัตโนมัติ

8. **Monitor Performance / ติดตามผลงาน**
   - Real-time Dashboard: จำนวนผู้เข้าร่วม, คะแนนที่แจก, Spend
   - Compare vs Objective
   - ปรับแคมเปญระหว่างทาง (ถ้าจำเป็น)

9. **Campaign Ends & Report / สิ้นสุดแคมเปญและรายงาน**
   - สรุปผล: ROI, Incremental Revenue, Engagement
   - เปรียบเทียบกับ Baseline
   - Insights สำหรับแคมเปญถัดไป

---

### 7. Partner Integration Flow / Flow การเชื่อมต่อพาร์ทเนอร์

```
┌─────────────────┐
│  Partner        │
│  Onboarding     │
│  (Agreement /   │
│   Contract)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  API            │
│  Integration    │
│  (Earn/Burn     │
│   Endpoints)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define         │
│  Exchange Rate  │
│  (Partner Pts   │
│   ⟷ Our Pts)   │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────┐
│  Partner Actions                    │
│                                     │
│  ┌──────────────┐ ┌──────────────┐  │
│  │ Earn with    │ │ Burn with    │  │
│  │ Partner      │ │ Partner      │  │
│  │ (Buy at      │ │ (Redeem at   │  │
│  │  Partner ►   │ │  Partner)    │  │
│  │  Get Points) │ │              │  │
│  └──────────────┘ └──────────────┘  │
│  ┌──────────────┐                   │
│  │ Points       │                   │
│  │ Transfer     │                   │
│  │ (Convert     │                   │
│  │  Between     │                   │
│  │  Programs)   │                   │
│  └──────────────┘                   │
└────────┬────────────────────────────┘
         │
         ▼
┌─────────────────┐
│  Settlement &   │
│  Reconciliation │
│  (Monthly)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Partner        │
│  Report         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Partner Onboarding / การเข้าร่วมของพาร์ทเนอร์**
   - ลงนาม Partnership Agreement
   - กำหนด: Earn Rate, Burn Rate, Settlement Terms
   - กำหนดข้อจำกัดและเงื่อนไข

2. **API Integration / เชื่อมต่อ API**
   - Earn API: พาร์ทเนอร์เรียกเมื่อสมาชิกซื้อสินค้า
   - Burn API: พาร์ทเนอร์เรียกเมื่อสมาชิกใช้คะแนน
   - Balance API: ตรวจสอบยอดคะแนน
   - Authentication: API Key + OAuth2

3. **Define Exchange Rate / กำหนดอัตราแลกเปลี่ยน**
   - Earn Rate: 1 บาท ที่พาร์ทเนอร์ = X คะแนนของเรา
   - Burn Rate: Y คะแนนของเรา = 1 บาท ที่พาร์ทเนอร์
   - Transfer Rate: Z คะแนนของเรา = W คะแนนของพาร์ทเนอร์
   - อัตราอาจไม่สมมาตร (Earn Rate ≠ Burn Rate)

4. **Earn with Partner / สะสมคะแนนกับพาร์ทเนอร์**
   - สมาชิกซื้อสินค้า/บริการที่พาร์ทเนอร์
   - แจ้ง Member ID ตอนซื้อ
   - พาร์ทเนอร์เรียก Earn API
   - คะแนนถูกเพิ่มเข้า Account (Pending ► Confirmed)

5. **Burn with Partner / ใช้คะแนนที่พาร์ทเนอร์**
   - สมาชิกเลือกใช้คะแนนแทนเงินสดที่พาร์ทเนอร์
   - พาร์ทเนอร์เรียก Burn API (ตรวจสอบ Balance ก่อน)
   - หักคะแนนทันที
   - Fallback: ถ้า API ล้มเหลว ► Offline Voucher

6. **Points Transfer / โอนคะแนนระหว่างโปรแกรม**
   - สมาชิกสามารถโอนคะแนนไปยังโปรแกรมพาร์ทเนอร์
   - คำนวณตาม Exchange Rate
   - หัก Points จากเรา + เพิ่ม Points ที่พาร์ทเนอร์
   - Minimum Transfer Amount (ป้องกัน Micro Transfer)

7. **Settlement & Reconciliation / การหักบัญชีและกระทบยอด**
   - สรุปยอด Earn/Burn ทุกสิ้นเดือน
   - คำนวณ Net Settlement: Points Earned - Points Burned
   - ออก Invoice / Credit Note
   - ชำระเงินตาม Settlement Agreement (30-60 วัน)

8. **Generate Partner Report / สร้างรายงานพาร์ทเนอร์**
   - Transaction Report: รายละเอียดทุก Transaction
   - Summary Report: Earn/Burn/Transfer สรุป
   - Member Activity: จำนวนสมาชิกที่ใช้งาน
   - Revenue Impact: มูลค่ารายได้ที่เกิดจาก Partnership

---

### 8. Points Expiry Flow / Flow การหมดอายุคะแนน

```
┌─────────────────┐
│  Define Expiry  │
│  Policy         │
│  (12/24/36      │
│   months)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Daily Batch    │
│  Check Expiring │
│  Points         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Warning   │
│  Notification   │
│  (90/60/30/7    │
│   days before)  │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────┐
│  Member Action?                     │
│                                     │
│  ┌──────────────┐ ┌──────────────┐  │
│  │ Use Points   │ │ No Action    │  │
│  │ (Redeem/     │ │ (Points      │  │
│  │  Transfer)   │ │  Will Expire)│  │
│  └──────┬───────┘ └──────┬───────┘  │
│         │                │          │
└─────────┼────────────────┼──────────┘
          │                │
          │                ▼
          │       ┌─────────────────┐
          │       │  Expire Points  │
          │       │  (Set Balance   │
          │       │   to Zero/      │
          │       │   Partial)      │
          │       └────────┬────────┘
          │                │
          └───────┬────────┘
                  │
                  ▼
┌─────────────────┐
│  Update Point   │
│  Statement      │
│  (Expired Line  │
│   Item)         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify Member  │
│  (Expired       │
│   Summary)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Offer Re-earn  │
│  Suggestions    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Define Expiry Policy / กำหนดนโยบายหมดอายุ**
   - Fixed Expiry: หมดอายุ 12/24/36 เดือนหลังได้รับ
   - Rolling Expiry: หมดอายุเมื่อไม่มี Activity เกิน X เดือน
   - Calendar Year: หมดอายุสิ้นปีปฏิทิน
   - Tier-based: ระดับสูงหมดอายุช้ากว่า (Platinum ไม่มีหมดอายุ)

2. **Daily Batch Check / ตรวจสอบรายวัน**
   - Batch Job ทำงานทุกวัน (กลางคืน)
   - ค้นหาคะแนนที่จะหมดอายุใน 90/60/30/7 วัน
   - ค้นหาคะแนนที่หมดอายุวันนี้

3. **Send Warning Notification / ส่งแจ้งเตือนล่วงหน้า**
   - 90 วันก่อน: Email (รายงานยอดที่จะหมดอายุ)
   - 60 วันก่อน: Push Notification
   - 30 วันก่อน: Email + Push + In-App Banner
   - 7 วันก่อน: SMS + Push (เร่งด่วน)
   - แนะนำรางวัลที่แลกได้ด้วยคะแนนที่จะหมดอายุ

4. **Member Action / การตัดสินใจของสมาชิก**
   - **Use Points**: แลกรางวัล, โอนคะแนน, บริจาค
   - **Extend**: บางโปรแกรมอนุญาตจ่ายเงินเพื่อต่ออายุ
   - **No Action**: คะแนนจะหมดอายุตามกำหนด

5. **Expire Points / หักคะแนนที่หมดอายุ**
   - หักคะแนนตาม FIFO (คะแนนเก่าหมดก่อน)
   - บันทึก Expiry Transaction
   - ลด Point Balance

6. **Update Point Statement / อัปเดต Statement**
   - เพิ่ม Line Item "Points Expired" ใน Statement
   - แสดงจำนวนคะแนนที่หมดอายุ
   - แสดง Balance หลังหักคะแนนหมดอายุ

7. **Notify Member / แจ้งเตือนสมาชิก**
   - สรุปคะแนนที่หมดอายุ
   - แสดง Balance ปัจจุบัน
   - แจ้ง Batch ถัดไปที่จะหมดอายุ

8. **Offer Re-earn Suggestions / เสนอวิธีสะสมใหม่**
   - แนะนำโปรโมชัน Double Points
   - แนะนำ Partner ที่ให้คะแนนสูง
   - เสนอ Challenge ที่ให้ Bonus Points

---

### 9. Analytics Flow / Flow การวิเคราะห์ข้อมูล

```
┌─────────────────┐
│  Collect Member │
│  Activity Data  │
│  (Earn/Burn/    │
│   Login/Browse) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Process &      │
│  Store in       │
│  Data Warehouse │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────┐
│  Analytics Modules                  │
│                                     │
│  ┌──────────┐  ┌──────────┐        │
│  │Member    │  │Points    │        │
│  │Activity  │  │Economy   │        │
│  │Report    │  │Report    │        │
│  └──────────┘  └──────────┘        │
│  ┌──────────┐  ┌──────────┐        │
│  │ROI       │  │Segment   │        │
│  │Analysis  │  │Analysis  │        │
│  └──────────┘  └──────────┘        │
│  ┌──────────┐                      │
│  │Churn     │                      │
│  │Prediction│                      │
│  └──────────┘                      │
└────────┬────────────────────────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Dashboard &    │
│  Reports        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Actionable     │
│  Insights       │
│  (Auto-trigger  │
│   Campaigns)    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Collect Member Activity Data / เก็บข้อมูลกิจกรรม**
   - Earn Events: ทุก Transaction ที่ได้คะแนน
   - Burn Events: ทุก Redemption
   - Engagement: Login, Browse, Click, Share
   - เก็บใน Event Stream (Kafka / Kinesis)

2. **Process & Store / ประมวลผลและจัดเก็บ**
   - ETL Pipeline: Extract, Transform, Load
   - Data Warehouse: BigQuery / Redshift / Snowflake
   - Pre-compute Aggregations สำหรับ Dashboard
   - Data Freshness: Near Real-time (< 1 ชั่วโมง)

3. **Member Activity Report / รายงานกิจกรรมสมาชิก**
   - Active Members: จำนวนสมาชิกที่มี Activity ในช่วงเวลา
   - Enrollment Rate: อัตราสมัครสมาชิกใหม่
   - Engagement Rate: % สมาชิกที่ Earn / Burn ในเดือนนั้น
   - Tier Distribution: สัดส่วนสมาชิกแต่ละระดับ

4. **Points Economy Report / รายงานเศรษฐกิจคะแนน**
   - Points Issued: คะแนนที่แจกทั้งหมด
   - Points Redeemed: คะแนนที่ถูกแลกไป
   - Points Expired: คะแนนที่หมดอายุ
   - Outstanding Liability: คะแนนที่ยังไม่ถูกแลก (มูลค่าภาระหนี้สิน)
   - Breakage Rate: % คะแนนที่คาดว่าจะไม่ถูกแลก

5. **ROI Analysis / วิเคราะห์ ROI**
   - Incremental Revenue: รายได้ที่เพิ่มขึ้นจากโปรแกรม
   - Cost of Points: ต้นทุนคะแนนที่แจก
   - Program ROI: (Incremental Revenue - Program Cost) / Program Cost
   - Campaign ROI: เปรียบเทียบ ROI แต่ละแคมเปญ

6. **Segment Analysis / วิเคราะห์กลุ่ม**
   - RFM Analysis: Recency, Frequency, Monetary
   - High-value Members: ระบุสมาชิกที่ทำรายได้สูง
   - At-risk Members: สมาชิกที่กิจกรรมลดลง
   - Dormant Members: สมาชิกที่ไม่มี Activity เกิน 90 วัน

7. **Churn Prediction / คาดการณ์การเลิกใช้**
   - ML Model ทำนายสมาชิกที่เสี่ยงจะหายไป
   - Features: Recency, Frequency, Tier Change, Redemption Rate
   - Risk Score: Low / Medium / High
   - Auto-trigger: ส่ง Retention Campaign สำหรับ High-risk

8. **Dashboard & Reports / แดชบอร์ดและรายงาน**
   - Executive Dashboard: KPIs สรุปภาพรวม
   - Operational Dashboard: Daily Operations
   - Custom Reports: สร้างรายงานตาม Ad-hoc Query
   - Export: PDF, Excel, CSV

9. **Actionable Insights / ข้อมูลเชิงปฏิบัติ**
   - Auto-trigger Campaigns ตาม Segment
   - แนะนำการปรับ Earn/Burn Rate
   - แจ้งเตือน Anomaly (คะแนนผิดปกติ ► อาจเป็น Fraud)
   - แนะนำรางวัลที่ควรเพิ่ม/ถอนจาก Catalog

---

## 📝 Notes / หมายเหตุ

### Gamification

- **Badges & Achievements**: ให้ Badge เมื่อทำ Milestone (ซื้อครบ 10 ครั้ง, แลกครบ 5 ครั้ง)
- **Challenges**: สร้าง Quest ให้สมาชิกทำ (ซื้อสินค้า 3 หมวดใน 1 เดือน)
- **Leaderboard**: อันดับสมาชิกที่สะสมคะแนนมากที่สุด (สัปดาห์/เดือน)
- **Streak Rewards**: ให้ Bonus เมื่อซื้อติดต่อกัน 7 วัน
- **Progress Bar**: แสดงความคืบหน้าไปยัง Tier ถัดไป

### Multi-Channel Support

| Channel | Earn | Burn | Balance Check |
|---------|------|------|---------------|
| Mobile App | ✅ QR Scan | ✅ Digital Voucher | ✅ Real-time |
| Website | ✅ Linked Card | ✅ E-code | ✅ Real-time |
| In-Store (POS) | ✅ Card/Phone | ✅ POS Deduct | ✅ POS Display |
| Partner | ✅ API | ✅ API | ✅ API |
| Call Center | ✅ Manual | ✅ Manual | ✅ Agent View |

- Omnichannel Experience: ข้อมูลเดียวกันทุกช่องทาง
- Offline Support: Queue Transactions เมื่อ Offline ► Sync เมื่อ Online

### Fraud Prevention

- **Velocity Check**: จำกัดจำนวน Earn/Burn ต่อวัน/ชั่วโมง
- **Anomaly Detection**: ML ตรวจจับพฤติกรรมผิดปกติ
- **Duplicate Transaction**: ป้องกันนับ Transaction ซ้ำ (Idempotent)
- **Account Linking Abuse**: ป้องกันการสร้างหลาย Account เพื่อรับ Welcome Bonus
- **Redemption Fraud**: ตรวจสอบ Redemption Pattern ผิดปกติ
- **Geo-fencing**: ตรวจสอบ Location ที่เป็นไปไม่ได้ (ซื้อ 2 ที่ห่างกันใน 1 ชม.)

### Performance

- **Points Balance**: Redis Cache (< 50ms Response Time)
- **Earn Processing**: Async Queue (Kafka) ► Process ► Confirm
- **Reporting**: Pre-computed Aggregations (Materialized Views)
- **Database**: PostgreSQL (Transactions) + Redis (Balance Cache) + ClickHouse (Analytics)
- **Scalability**: Horizontal Scaling สำหรับ Earn/Burn APIs
- **Peak Load**: Auto-scaling ช่วง Double Points Campaign

### Integration Architecture

```
┌─────────┐     ┌──────────┐     ┌──────────┐
│  POS    │────►│  Loyalty │────►│  CRM     │
│  System │     │  Engine  │     │  System  │
└─────────┘     └────┬─────┘     └──────────┘
                     │
          ┌──────────┼──────────┐
          │          │          │
     ┌────▼───┐ ┌───▼────┐ ┌──▼───────┐
     │ Mobile │ │ Website│ │ Partner  │
     │ App    │ │        │ │ APIs     │
     └────────┘ └────────┘ └──────────┘
```

- **Event-Driven Architecture**: ใช้ Event Bus สำหรับ Loose Coupling
- **CQRS**: แยก Command (Earn/Burn) กับ Query (Balance/History)
- **API Gateway**: Rate Limiting, Authentication, Logging
- **Webhook**: แจ้งเตือน Partner เมื่อมี Event สำคัญ
