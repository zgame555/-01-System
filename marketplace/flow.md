# Marketplace System Flow / Flow ระบบ Marketplace

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ Marketplace (Multi-Vendor) ครอบคลุมกระบวนการสำคัญตั้งแต่การ Onboard ผู้ขาย การลงขายสินค้า การค้นหาสินค้า การสั่งซื้อ การจัดส่ง ระบบ Escrow/Payment Split การไกล่เกลี่ยข้อพิพาท รีวิวและเรตติ้ง การวิเคราะห์ข้อมูลผู้ขาย ค่าคอมมิชชันและการจ่ายเงิน ไปจนถึงระบบโปรโมชันและวอยเชอร์

> **หมายเหตุ:** ระบบ Marketplace ต้องรักษาความเป็นกลางระหว่างผู้ซื้อและผู้ขาย เงินของผู้ซื้อต้องถูกพักไว้ในระบบ Escrow จนกว่าจะยืนยันการรับสินค้า เพื่อสร้างความเชื่อมั่นให้ทั้งสองฝ่าย

---

## 🔄 Core Flows / Flow หลัก

### 1. Seller Onboarding Flow / Flow การลงทะเบียนผู้ขาย

```
┌─────────────────┐
│  Seller         │
│  Registration   │
│  - Email        │
│  - Phone        │
│  - Password     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify Contact │
│  - OTP Email    │
│  - OTP SMS      │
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
│  Store Setup    │
│  - Store Name   │
│  - Logo         │
│  - Description  │
│  - Category     │
│  - Address      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Seller Type    │
│  Selection      │
│  - Individual   │
│  - Business     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│ KYC  │  │ KYC+KYB  │
│(Indv)│  │(Business)│
└──┬───┘  └──┬───────┘
   │         │
   └────┬────┘
        │
        ▼
┌─────────────────┐
│  Document       │
│  Upload         │
│  - ID Card      │
│  - Business Reg │
│  - Tax Cert     │
│  - Selfie       │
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
│  Bank Account   │
│  Setup          │
│  - Bank Name    │
│  - Account No.  │
│  - Account Name │
│  - Branch       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify Bank    │
│  Account        │
│  (Micro-deposit)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Commission     │
│  Agreement      │
│  - Rate %       │
│  - Payout Cycle │
│  - T&C Accept   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Platform       │
│  Review &       │
│  Approval       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Approve│ │Reject│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Notify Seller (Rejection Reason)
   │
   ▼
┌─────────────────┐
│  Activate       │
│  Seller Account │
│  - Seller ID    │
│  - Dashboard    │
│  - Welcome Kit  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Seller Registration / การลงทะเบียนผู้ขาย**
   - รับข้อมูลพื้นฐาน (อีเมล, เบอร์โทร, รหัสผ่าน)
   - ตรวจสอบอีเมลและเบอร์โทรไม่ซ้ำกับบัญชีที่มีอยู่
   - สร้าง Seller record สถานะ `pending_verification`

2. **Verify Contact / ยืนยันช่องทางติดต่อ**
   - ส่ง OTP ไปยังอีเมลและ SMS
   - OTP มีอายุ 5 นาที, ลองได้ 5 ครั้ง
   - ถ้าไม่สำเร็จ: ให้ Resend OTP (Rate Limit: 3 ครั้ง/ชั่วโมง)

3. **Store Setup / ตั้งค่าร้านค้า**
   - กรอกชื่อร้าน (ตรวจสอบชื่อซ้ำ + คำต้องห้าม)
   - อัปโหลดโลโก้ (Max 2MB, JPEG/PNG)
   - เลือก Category หลัก (เช่น แฟชั่น, อิเล็กทรอนิกส์, อาหาร)
   - กรอกที่อยู่จัดส่งสินค้า (Pickup Address)

4. **Seller Type Selection / เลือกประเภทผู้ขาย**
   - บุคคลธรรมดา (Individual): ต้องทำ KYC
   - นิติบุคคล (Business): ต้องทำ KYC + KYB
   - กำหนด Tier เริ่มต้นตามประเภท (จำกัดจำนวนสินค้า, วงเงิน)

5. **Document Upload / อัปโหลดเอกสาร**
   - บุคคล: บัตรประชาชน + Selfie ถือบัตร
   - นิติบุคคล: หนังสือจดทะเบียน + ภ.พ.20 + บัตร กรรมการ
   - ตรวจสอบเอกสารหมดอายุหรือไม่

6. **Document Verification / การตรวจสอบเอกสาร**
   - Auto: OCR + Face Matching + ตรวจสอบกับฐานข้อมูลรัฐ
   - Manual: เจ้าหน้าที่ตรวจกรณี Auto ไม่ผ่านหรือ Flagged
   - ผ่าน: ดำเนินการต่อ | ไม่ผ่าน: ส่งกลับให้แก้ไข (สูงสุด 3 ครั้ง)

7. **Bank Account Setup / ตั้งค่าบัญชีธนาคาร**
   - กรอกข้อมูลบัญชีรับเงิน
   - ชื่อบัญชีต้องตรงกับชื่อผู้สมัคร/นิติบุคคล
   - รองรับธนาคารในประเทศเท่านั้น

8. **Verify Bank Account / ยืนยันบัญชีธนาคาร**
   - โอนเงินจำนวนเล็กน้อย (0.01-0.99 บาท) ไปยังบัญชีผู้ขาย
   - ผู้ขายกรอกจำนวนเงินที่ได้รับเพื่อยืนยัน
   - ลองได้ 3 ครั้ง

9. **Commission Agreement / ข้อตกลงค่าคอมมิชชัน**
   - แสดงอัตราค่าคอมมิชชันตาม Category (เช่น 5%-15%)
   - แสดงรอบการจ่ายเงิน (Weekly/Bi-weekly/Monthly)
   - ผู้ขายต้องยอมรับ Terms & Conditions
   - บันทึก Agreement พร้อม Timestamp

10. **Platform Review & Approval / แพลตฟอร์มตรวจสอบและอนุมัติ**
    - ทีม Operations ตรวจสอบภาพรวมทั้งหมด
    - ตรวจสอบ Blacklist / Sanction List
    - อนุมัติ: สถานะเปลี่ยนเป็น `active` | ปฏิเสธ: แจ้งเหตุผล

11. **Activate Seller Account / เปิดใช้งานบัญชีผู้ขาย**
    - สร้าง Seller ID และ Store URL
    - เปิดใช้งาน Seller Dashboard
    - ส่ง Welcome Email พร้อมคู่มือการใช้งาน
    - ปลดล็อกฟีเจอร์ลงขายสินค้า

---

### 2. Product Listing Flow / Flow การลงขายสินค้า

```
┌─────────────────┐
│  Create New     │
│  Listing        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select         │
│  Category &     │
│  Sub-Category   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Product Info   │
│  - Title        │
│  - Description  │
│  - Brand        │
│  - Condition    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Upload Photos  │
│  & Videos       │
│  - Min 1 Photo  │
│  - Max 9 Photos │
│  - Max 1 Video  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Pricing    │
│  - Base Price   │
│  - Compare Price│
│  - Cost (Opt.)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Variants       │
│  Setup          │
│  - Color        │
│  - Size         │
│  - Material     │
│  - Per-variant  │
│    Price/Stock  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  SKU & Inventory│
│  - SKU Code     │
│  - Stock Qty    │
│  - Low Stock    │
│    Alert        │
│  - Warehouse    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Shipping       │
│  Config         │
│  - Weight       │
│  - Dimensions   │
│  - Free Ship?   │
│  - Carriers     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Content        │
│  Moderation     │
│  (Auto + Manual)│
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Reject│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Notify Seller (Violation Details)
   │
   ▼
┌─────────────────┐
│  Publish        │
│  - Draft        │
│  - Scheduled    │
│  - Immediate    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Product Live   │
│  on Marketplace │
│  - Indexed      │
│  - Searchable   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create New Listing / สร้างรายการสินค้าใหม่**
   - ผู้ขายเข้าหน้า Seller Dashboard กด "เพิ่มสินค้า"
   - ระบบสร้าง Draft Listing (สถานะ `draft`)
   - รองรับ Bulk Upload ผ่าน CSV/Excel

2. **Select Category / เลือกหมวดหมู่**
   - เลือก Category Tree สูงสุด 3 ระดับ (เช่น เสื้อผ้า > ผู้ชาย > เสื้อยืด)
   - แต่ละ Category มี Attribute Template แตกต่างกัน
   - บังคับเลือก Category ก่อนกรอกข้อมูลอื่น

3. **Product Info / ข้อมูลสินค้า**
   - Title: ความยาว 10-200 ตัวอักษร, ห้ามใส่ตัวพิเศษมากเกินไป
   - Description: รองรับ Rich Text (Bold, List, Table), ความยาวขั้นต่ำ 50 ตัวอักษร
   - Brand: เลือกจาก Brand Registry หรือกรอกใหม่ (ต้องรอ Approve)
   - Condition: New / Used / Refurbished

4. **Upload Photos & Videos / อัปโหลดรูปภาพและวิดีโอ**
   - รูปภาพ: JPEG/PNG/WebP, ขนาดขั้นต่ำ 500x500px, สูงสุด 5MB/รูป
   - วิดีโอ: MP4, ความยาวสูงสุด 60 วินาที, สูงสุด 30MB
   - ระบบสร้าง Thumbnail อัตโนมัติ + Watermark (ถ้าเปิดใช้)
   - AI ตรวจสอบรูปที่ไม่เหมาะสม (NSFW Detection)

5. **Set Pricing / ตั้งราคา**
   - Base Price: ราคาขาย (ต้อง > 0)
   - Compare Price: ราคาเดิมก่อนลด (ต้อง > Base Price)
   - Cost: ต้นทุน (ไม่เปิดเผยต่อผู้ซื้อ, ใช้คำนวณ Margin)
   - Currency: ตั้งตามประเทศที่ร้านค้าอยู่

6. **Variants Setup / ตั้งค่าตัวเลือกสินค้า**
   - รองรับสูงสุด 3 Attribute Types (เช่น สี + ไซส์ + วัสดุ)
   - แต่ละ Variant มี SKU, ราคา, สต็อก แยกกัน
   - Max 100 Variant Combinations ต่อ 1 Product
   - รองรับรูปภาพแยกตาม Variant

7. **SKU & Inventory / SKU และสต็อก**
   - Auto-generate SKU หรือกรอกเอง
   - ตั้ง Stock Quantity (0 = หมดสต็อก, จะไม่แสดงหรือแสดงว่า "สินค้าหมด")
   - Low Stock Alert: แจ้งเตือนเมื่อสต็อกต่ำกว่าจำนวนที่กำหนด
   - รองรับ Multi-Warehouse (ถ้าผู้ขายมีหลายคลัง)

8. **Shipping Config / ตั้งค่าการจัดส่ง**
   - กรอกน้ำหนักและขนาด (ใช้คำนวณค่าส่ง)
   - เลือกว่า Free Shipping หรือไม่
   - เลือกขนส่งที่รองรับ (เช่น Kerry, Flash, J&T, ไปรษณีย์ไทย)
   - ตั้งค่า Handling Time (วันเตรียมจัดส่ง)

9. **Content Moderation / ตรวจสอบเนื้อหา**
   - Auto: AI ตรวจจับคำต้องห้าม, สินค้าต้องห้าม, ภาพไม่เหมาะสม
   - Auto: ตรวจ Copyright / Trademark Infringement
   - Manual: เจ้าหน้าที่ตรวจกรณี Flagged
   - ไม่ผ่าน: แจ้งผู้ขายพร้อมเหตุผล, ให้แก้ไขและส่งใหม่

10. **Publish / เผยแพร่**
    - Draft: บันทึกแบบร่าง ยังไม่แสดง
    - Scheduled: ตั้งวัน-เวลาเผยแพร่
    - Immediate: เผยแพร่ทันที
    - สถานะเปลี่ยนเป็น `active` หลังเผยแพร่

11. **Product Live / สินค้าแสดงบน Marketplace**
    - Index เข้า Search Engine (Elasticsearch)
    - สร้าง Product URL (SEO-friendly Slug)
    - แสดงใน Category Page และหน้า Store ของผู้ขาย
    - เริ่มนับ View Count

---

### 3. Buyer Search & Discovery Flow / Flow การค้นหาและค้นพบสินค้า

```
┌─────────────────┐
│  Buyer Enters   │
│  Search Query   │
│  or Browses     │
└────────┬────────┘
         │
    ┌────┴────────────┐
    │                 │
    ▼                 ▼
┌──────────┐  ┌─────────────┐
│ Keyword  │  │  Category   │
│ Search   │  │  Browse     │
└────┬─────┘  └──────┬──────┘
     │               │
     └───────┬───────┘
             │
             ▼
┌─────────────────┐
│  Search Engine  │
│  Processing     │
│  - Tokenize     │
│  - Synonym      │
│  - Spell Check  │
│  - Boost Rules  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply Filters  │
│  - Price Range  │
│  - Category     │
│  - Brand        │
│  - Rating       │
│  - Location     │
│  - Shipping     │
│  - Condition    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Sort Results   │
│  - Relevance    │
│  - Price ▲▼     │
│  - Best Selling │
│  - Newest       │
│  - Rating       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Personalize    │
│  - User History │
│  - Preferences  │
│  - A/B Test     │
│  - Sponsored    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Display        │
│  Results        │
│  - Grid/List    │
│  - Pagination   │
│  - Quick View   │
└────────┬────────┘
         │
    ┌────┴────────────┐
    │                 │
    ▼                 ▼
┌──────────┐  ┌─────────────┐
│ Recommend │  │  Recently   │
│ Products  │  │  Viewed     │
│ "คุณอาจ  │  │  "สินค้าที่  │
│  ชอบ"     │  │  ดูล่าสุด"   │
└──────────┘  └─────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Buyer Enters Search / ผู้ซื้อเริ่มค้นหา**
   - พิมพ์ Keyword ในช่อง Search หรือเลือก Category จากเมนู
   - รองรับ Auto-complete / Search Suggestions
   - บันทึก Search Query ลง Search History

2. **Search Engine Processing / ประมวลผล Search Engine**
   - Tokenize: แยกคำค้นหาเป็น Token
   - Synonym Expansion: เช่น "มือถือ" = "โทรศัพท์มือถือ" = "สมาร์ทโฟน"
   - Spell Check: แก้คำสะกดผิด (เช่น "iphne" → "iphone")
   - Boost Rules: สินค้าที่ขายดี / Promoted ได้คะแนนสูงกว่า

3. **Apply Filters / ใช้ตัวกรอง**
   - Price Range: เลื่อน Slider หรือกรอกช่วงราคา
   - Category: กรองตาม Category Tree
   - Brand: เลือกแบรนด์ (แสดงจำนวนสินค้าในแต่ละแบรนด์)
   - Rating: เช่น 4 ดาวขึ้นไป
   - Location: ตามจังหวัด/ภูมิภาคของผู้ขาย
   - Shipping: Free Shipping Only
   - Condition: New / Used / Refurbished
   - Faceted Search: Filter Count อัปเดตทันทีตาม Filter ที่เลือก

4. **Sort Results / เรียงลำดับผลลัพธ์**
   - Relevance (Default): ตาม Score จาก Search Engine
   - Price Low-High / High-Low
   - Best Selling: ตามยอดขาย 30 วันล่าสุด
   - Newest: ตาม Published Date
   - Rating: ตามคะแนนรีวิวเฉลี่ย

5. **Personalize / ปรับแต่งตามผู้ใช้**
   - วิเคราะห์ประวัติการค้นหา/ซื้อ/ดูสินค้า
   - Collaborative Filtering: "คนที่ซื้อสินค้านี้ยังซื้อ..."
   - A/B Testing: ทดสอบ Layout และ Ranking Algorithm
   - Sponsored Products: แทรกสินค้า Promoted (ติด Label "Ad")

6. **Display Results / แสดงผลลัพธ์**
   - Grid View (Default) / List View
   - แสดงข้อมูลย่อ: รูป, ชื่อ, ราคา, Rating, จำนวนขาย, ชื่อร้าน
   - Lazy Loading / Infinite Scroll หรือ Pagination
   - Quick View: ดูรายละเอียดเบื้องต้นโดยไม่ต้องเปลี่ยนหน้า

7. **Recommended Products / สินค้าแนะนำ**
   - "สินค้าที่คุณอาจชอบ" (ML-based Recommendation)
   - "สินค้ายอดนิยมใน Category นี้"
   - "สินค้าจากร้านค้าที่คุณติดตาม"
   - "สินค้าคล้ายกับที่คุณเพิ่งดู"

8. **Recently Viewed / สินค้าที่ดูล่าสุด**
   - บันทึกสินค้าที่ User คลิกเข้าไปดู (สูงสุด 50 รายการ)
   - แสดงเป็น Carousel ที่หน้าแรกและหน้า Product
   - ใช้เป็น Input สำหรับ Recommendation Engine

---

### 4. Order Flow / Flow การสั่งซื้อ

```
┌─────────────────┐
│  Buyer Clicks   │
│  "Add to Cart"  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  - In Stock?    │
│  - Qty Limit?   │
│  - Seller Active│
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│ OK   │  │ Fail │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Show Error (Out of Stock / Limit)
   │
   ▼
┌─────────────────┐
│  Shopping Cart  │
│  - Item List    │
│  - Qty Adjust   │
│  - Remove Item  │
│  - Save for     │
│    Later        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Checkout       │
│  Initiated      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Multi-Seller   │
│  Cart Split     │
│  ┌────────────┐ │
│  │ Seller A   │ │
│  │ - Item 1   │ │
│  │ - Item 2   │ │
│  ├────────────┤ │
│  │ Seller B   │ │
│  │ - Item 3   │ │
│  ├────────────┤ │
│  │ Seller C   │ │
│  │ - Item 4   │ │
│  └────────────┘ │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Shipping       │
│  Address        │
│  - Select Saved │
│  - Add New      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Shipping       │
│  Method per     │
│  Seller Package │
│  - Standard     │
│  - Express      │
│  - Same-day     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply Voucher  │
│  / Promo Code   │
│  - Platform     │
│  - Seller       │
│  - Shipping     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Order Summary  │
│  - Subtotal     │
│  - Shipping Fee │
│  - Discount     │
│  - Tax          │
│  - Grand Total  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Payment │
│  Method         │
│  - Credit Card  │
│  - Bank Transfer│
│  - E-Wallet     │
│  - COD          │
│  - BNPL         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Process        │
│  Payment        │
│  (via Payment   │
│   Gateway)      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Paid  │  │Failed│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Retry / Choose Another Method
   │
   ▼
┌─────────────────┐
│  Create Orders  │
│  (1 per Seller) │
│  - Order ID     │
│  - Status:      │
│    "paid"       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Order          │
│  Confirmation   │
│  - Email/Push   │
│  - Notify       │
│    Seller(s)    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Add to Cart / เพิ่มสินค้าลงตะกร้า**
   - ตรวจสอบ Stock Availability (Real-time)
   - ตรวจสอบ Quantity Limit ต่อ Order (ถ้าผู้ขายตั้งไว้)
   - ตรวจสอบ Seller Status ว่ายังเปิดร้านอยู่
   - ถ้าสินค้าหมด: แสดง "สินค้าหมด" + ปุ่ม "แจ้งเตือนเมื่อมีสต็อก"
   - Cart เก็บใน Server-side (Logged-in) หรือ Local Storage (Guest)

2. **Shopping Cart / ตะกร้าสินค้า**
   - แสดงรายการสินค้าจากทุกผู้ขาย
   - ปรับจำนวน / ลบสินค้า
   - "Save for Later" ย้ายสินค้าไปรายการโปรด
   - แสดง Subtotal แบบ Real-time
   - Cart Abandonment: ส่ง Reminder Email/Push หลังทิ้ง Cart 1-24 ชั่วโมง

3. **Multi-Seller Cart Split / แยกตะกร้าตามผู้ขาย**
   - ระบบจัดกลุ่มสินค้าตาม Seller ID
   - แต่ละกลุ่มเป็น "Package" แยกกัน
   - ค่าจัดส่งคิดแยกตามแต่ละ Seller Package
   - แต่ละ Package สร้างเป็น Order แยกกัน

4. **Shipping Address / ที่อยู่จัดส่ง**
   - เลือกจาก Address Book ที่บันทึกไว้
   - เพิ่มที่อยู่ใหม่ (Validate Format)
   - ใช้ที่อยู่เดียวกันทุก Package หรือตั้งแยกได้

5. **Shipping Method / วิธีจัดส่ง**
   - เลือกแยกตามแต่ละ Seller Package
   - คำนวณค่าส่งจาก: น้ำหนัก + ขนาด + ระยะทาง + ขนส่งที่เลือก
   - Standard (3-5 วัน), Express (1-2 วัน), Same-day (ภายในวัน)
   - Free Shipping ถ้าเข้าเงื่อนไขของ Voucher หรือ Seller Promotion

6. **Apply Voucher / ใช้โค้ดส่วนลด**
   - Platform Voucher: ลดจาก Platform Budget (ใช้ได้ทั้ง Marketplace)
   - Seller Voucher: ลดจาก Seller Budget (ใช้ได้เฉพาะร้านนั้น)
   - Shipping Voucher: ลดค่าจัดส่ง
   - ตรวจสอบ Stacking Rules (ใช้ร่วมกันได้หรือไม่)
   - ตรวจสอบเงื่อนไข: Min Spend, Valid Period, Usage Limit

7. **Order Summary / สรุปคำสั่งซื้อ**
   - Subtotal: รวมราคาสินค้า
   - Shipping Fee: ค่าส่งรวมทุก Package
   - Discount: ส่วนลดจาก Voucher / Promo
   - Tax: ภาษีมูลค่าเพิ่ม (ถ้ามี)
   - Grand Total: ยอดชำระสุทธิ

8. **Select Payment Method / เลือกวิธีชำระเงิน**
   - Credit/Debit Card (3DS Authentication)
   - Bank Transfer / PromptPay
   - E-Wallet (TrueMoney, LINE Pay, etc.)
   - Cash on Delivery (COD) — ถ้าเปิดใช้
   - Buy Now Pay Later (BNPL)
   - Wallet Balance (ถ้ามีเงินใน Platform Wallet)

9. **Process Payment / ประมวลผลการชำระ**
   - เรียก Payment Gateway
   - Authorized & Captured ทั้งจำนวน
   - เงินเข้า Platform Escrow Account (ยังไม่จ่ายให้ Seller)
   - ถ้าล้มเหลว: ให้ Retry หรือเปลี่ยนวิธีชำระ

10. **Create Orders / สร้าง Orders**
    - สร้าง 1 Order ต่อ 1 Seller
    - แต่ละ Order มี Order ID ที่ไม่ซ้ำกัน
    - สถานะเริ่มต้น: `paid`
    - Reserve Stock (ลดจำนวน Available Stock)

11. **Order Confirmation / ยืนยันคำสั่งซื้อ**
    - ส่ง Email/Push Notification ให้ผู้ซื้อ
    - ส่ง Notification ให้ผู้ขายแต่ละราย
    - แสดงหน้า Order Confirmation พร้อม Order ID

---

### 5. Order Fulfillment Flow / Flow การจัดส่งสินค้า

```
┌─────────────────┐
│  Seller         │
│  Receives Order │
│  Notification   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Seller         │
│  Confirms Order │
│  (Accept/Reject)│
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌───────┐
│Accept│  │Reject │
└──┬───┘  └──┬────┘
   │         │
   │         └──► Auto Refund ► Notify Buyer
   │
   ▼
┌─────────────────┐
│  Prepare &      │
│  Pack Order     │
│  - Pick Items   │
│  - QC Check     │
│  - Pack & Label │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Book Shipment  │
│  - Select       │
│    Carrier      │
│  - Print Waybill│
│  - Schedule     │
│    Pickup       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Hand Over to   │
│  Carrier        │
│  - Drop-off     │
│  - Pickup       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Upload         │
│  Tracking       │
│  Number         │
│  (Auto/Manual)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  In Transit     │
│  - Tracking     │
│    Updates      │
│  - Notify Buyer │
│    on Status    │
│    Change       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Delivered      │
│  (Carrier       │
│   Confirms)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Buyer Confirms │
│  Receipt        │
│  (or Auto-      │
│   Confirm in    │
│   7 days)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Order          │
│  Completed      │
│  - Release      │
│    Escrow       │
│  - Enable       │
│    Review       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Seller Receives Order / ผู้ขายได้รับ Order**
   - Notification ผ่าน Dashboard, Email, Push, SMS
   - แสดงรายละเอียด: สินค้า, จำนวน, ที่อยู่จัดส่ง, วิธีจัดส่ง
   - มี Deadline ที่ต้อง Confirm (เช่น 24-48 ชั่วโมง)

2. **Seller Confirms Order / ผู้ขายยืนยัน Order**
   - Accept: ดำเนินการจัดเตรียมสินค้า
   - Reject: ต้องระบุเหตุผล (เช่น สินค้าหมด, ข้อมูลไม่ถูกต้อง)
   - ถ้า Reject: Refund อัตโนมัติให้ผู้ซื้อ + บันทึกเป็น Seller Metric
   - ถ้าไม่ตอบภายใน Deadline: Auto-cancel + Refund + Penalty ผู้ขาย

3. **Prepare & Pack Order / เตรียมและแพ็คสินค้า**
   - Pick สินค้าจาก Inventory
   - QC Check: ตรวจสอบคุณภาพก่อนแพ็ค
   - แพ็คสินค้า + ติดใบปะหน้าพัสดุ (Shipping Label)
   - อัปเดตสถานะ: `preparing`

4. **Book Shipment / จองการจัดส่ง**
   - ใช้ Carrier ที่ผู้ซื้อเลือก หรือ Seller เลือกได้ (แล้วแต่ Policy)
   - ระบบสร้าง Waybill อัตโนมัติ
   - Print Shipping Label
   - จอง Pickup กับขนส่ง หรือ Drop-off ที่จุดรับพัสดุ

5. **Hand Over to Carrier / ส่งมอบให้ขนส่ง**
   - Drop-off: ผู้ขายนำไปส่งที่จุดรับพัสดุ
   - Pickup: ขนส่งมารับที่ร้าน/คลัง
   - Carrier Scan: ขนส่งสแกนรับพัสดุ → สถานะ `shipped`

6. **Upload Tracking Number / อัปโหลดเลข Tracking**
   - Auto: ระบบดึงจาก Carrier API อัตโนมัติ
   - Manual: ผู้ขายกรอกเลข Tracking เอง
   - Notify ผู้ซื้อพร้อมลิงก์ติดตามพัสดุ

7. **In Transit / ระหว่างขนส่ง**
   - ดึง Tracking Status จาก Carrier API (Polling / Webhook)
   - อัปเดตสถานะ: Picked up → In Transit → Out for Delivery
   - Notify ผู้ซื้อเมื่อสถานะเปลี่ยน
   - แสดง Estimated Delivery Date

8. **Delivered / จัดส่งสำเร็จ**
   - Carrier ยืนยันการจัดส่ง (พร้อม Proof of Delivery ถ้ามี)
   - สถานะเปลี่ยนเป็น `delivered`
   - Notify ผู้ซื้อว่าสินค้าถึงแล้ว

9. **Buyer Confirms Receipt / ผู้ซื้อยืนยันรับสินค้า**
   - ผู้ซื้อกดยืนยันว่าได้รับสินค้าแล้ว
   - ถ้าไม่กดภายใน 7 วัน: Auto-confirm
   - ถ้ามีปัญหา: เปิด Dispute ก่อน Auto-confirm

10. **Order Completed / Order สำเร็จ**
    - สถานะเปลี่ยนเป็น `completed`
    - ปลดล็อก Escrow → เข้าสู่ Payout Queue
    - เปิดให้ผู้ซื้อเขียนรีวิว
    - อัปเดต Seller Analytics (ยอดขาย, จำนวน Order)

---

### 6. Escrow / Payment Split Flow / Flow การพักเงินและแบ่งจ่าย

```
┌─────────────────┐
│  Buyer Pays     │
│  Grand Total    │
│  to Platform    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Payment        │
│  Gateway        │
│  Processes      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Funds Held     │
│  in Escrow      │
│  Account        │
│  (Platform)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Wait for       │
│  Delivery       │
│  Confirmation   │
└────────┬────────┘
         │
    ┌────┴──────────────┐
    │                   │
    ▼                   ▼
┌────────────┐  ┌─────────────┐
│ Buyer      │  │ Dispute     │
│ Confirms   │  │ Opened      │
│ Receipt    │  │ (Hold Funds)│
└─────┬──────┘  └──────┬──────┘
      │                │
      │                └──► Go to Dispute
      │                     Resolution Flow
      ▼
┌─────────────────┐
│  Calculate      │
│  Split          │
│  ┌────────────┐ │
│  │ Sale Amount│ │
│  │ - Commissn │ │
│  │ - Platf Fee│ │
│  │ - Tax W/H  │ │
│  │ - Shipping │ │
│  │   Cost     │ │
│  │ = Seller   │ │
│  │   Payout   │ │
│  └────────────┘ │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Record         │
│  Transaction    │
│  Ledger         │
│  - Platform Rev │
│  - Seller Rev   │
│  - Tax          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add to Seller  │
│  Pending        │
│  Balance        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Release per    │
│  Payout         │
│  Schedule       │
│  (Weekly/       │
│   Bi-weekly)    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Buyer Pays / ผู้ซื้อชำระเงิน**
   - ผู้ซื้อจ่ายเต็มจำนวน (Grand Total) ให้ Platform
   - เงินเข้า Payment Gateway ของ Platform
   - ยังไม่จ่ายให้ผู้ขาย ณ จุดนี้

2. **Funds Held in Escrow / พักเงินใน Escrow**
   - เงินถูกพักใน Platform Escrow Account
   - แยก Ledger Entry ตาม Order ID
   - ผู้ขายเห็นยอด "Pending Balance" ใน Dashboard
   - เงินจะถูก Hold จนกว่า Order จะสำเร็จ

3. **Wait for Delivery Confirmation / รอยืนยันการจัดส่ง**
   - ถ้าผู้ซื้อยืนยันรับสินค้า → ดำเนินการ Split
   - ถ้าผู้ซื้อเปิด Dispute → Hold เงินไว้จนกว่าจะ Resolve
   - ถ้า Auto-confirm (หลัง 7 วัน) → ดำเนินการ Split

4. **Calculate Split / คำนวณการแบ่งเงิน**
   - Sale Amount: ราคาสินค้าที่ผู้ซื้อจ่าย
   - Commission: ค่าคอมมิชชัน Platform (เช่น 10% ของ Sale Amount)
   - Platform Fee: ค่าบริการแพลตฟอร์มคงที่ (ถ้ามี)
   - Tax Withholding: หักภาษี ณ ที่จ่าย (ตามกฎหมาย เช่น 3%)
   - Shipping Cost: ส่วนที่ Platform อุดหนุนค่าส่ง (ถ้ามี)
   - Seller Payout = Sale Amount - Commission - Platform Fee - Tax W/H

5. **Record Transaction Ledger / บันทึกบัญชี**
   - บันทึก Double-entry Ledger:
     - Debit: Escrow Account
     - Credit: Seller Payable + Platform Revenue + Tax Payable
   - สร้าง Transaction Record พร้อม Breakdown
   - ใช้สำหรับ Reconciliation และ Audit Trail

6. **Add to Seller Pending Balance / เพิ่มยอด Pending ให้ผู้ขาย**
   - ยอดเงินเข้า Seller Wallet ในสถานะ `pending`
   - ผู้ขายเห็นใน Dashboard แต่ยังถอนไม่ได้
   - จะเปลี่ยนเป็น `available` เมื่อถึง Settlement Date

7. **Release per Payout Schedule / จ่ายตามรอบ**
   - Weekly: ทุกวันจันทร์ (สำหรับ Order ที่ Complete ก่อนศุกร์)
   - Bi-weekly: ทุก 2 สัปดาห์
   - เงินโอนเข้าบัญชีธนาคารที่ผู้ขายลงทะเบียนไว้
   - สร้าง Payout Statement ให้ผู้ขายดาวน์โหลด

---

### 7. Dispute Resolution Flow / Flow การไกล่เกลี่ยข้อพิพาท

```
┌─────────────────┐
│  Buyer Opens    │
│  Dispute        │
│  - Reason       │
│  - Description  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Dispute        │
│  - Within Time  │
│    Limit?       │
│  - Valid Reason?│
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Reject Dispute (Explain Why)
   │
   ▼
┌─────────────────┐
│  Buyer Uploads  │
│  Evidence       │
│  - Photos       │
│  - Videos       │
│  - Chat Logs    │
│  - Receipt      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify Seller  │
│  (Respond in    │
│   48 hours)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Seller         │
│  Response       │
│  - Accept       │
│  - Counter      │
│  - Evidence     │
└────────┬────────┘
         │
    ┌────┴──────────┐
    │               │
    ▼               ▼
┌─────────┐  ┌──────────┐
│ Seller  │  │ Seller   │
│ Accepts │  │ Disputes │
│ (Refund)│  │ Back     │
└────┬────┘  └────┬─────┘
     │            │
     │            ▼
     │    ┌─────────────────┐
     │    │  Negotiation    │
     │    │  Period         │
     │    │  (Buyer-Seller  │
     │    │   Chat, 3 days) │
     │    └────────┬────────┘
     │             │
     │        ┌────┴────┐
     │        │         │
     │        ▼         ▼
     │    ┌──────┐  ┌──────┐
     │    │Agreed│  │ No   │
     │    │      │  │Agree │
     │    └──┬───┘  └──┬───┘
     │       │         │
     │       │         ▼
     │       │  ┌─────────────────┐
     │       │  │  Escalate to    │
     │       │  │  Platform       │
     │       │  │  Mediator       │
     │       │  └────────┬────────┘
     │       │           │
     │       │           ▼
     │       │  ┌─────────────────┐
     │       │  │  Mediator       │
     │       │  │  Reviews All    │
     │       │  │  Evidence       │
     │       │  └────────┬────────┘
     │       │           │
     │       │      ┌────┴────────┐
     │       │      │             │
     │       │      ▼             ▼
     │       │  ┌────────┐  ┌────────┐
     │       │  │ Buyer  │  │ Seller │
     │       │  │ Wins   │  │ Wins   │
     │       │  └───┬────┘  └───┬────┘
     │       │      │           │
     │       │      │           └──► Close Dispute
     │       │      │                Release Escrow
     └───────┴──────┘                to Seller
             │
             ▼
┌─────────────────┐
│  Execute        │
│  Resolution     │
│  - Full Refund  │
│  - Partial Ref. │
│  - Return &     │
│    Refund       │
│  - Replacement  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Records │
│  - Dispute Log  │
│  - Seller Score │
│  - Escrow       │
│    Adjustment   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Buyer Opens Dispute / ผู้ซื้อเปิดข้อพิพาท**
   - เลือกเหตุผล: ไม่ได้รับสินค้า, สินค้าไม่ตรงตามรายละเอียด, สินค้าชำรุด, สินค้าผิดชิ้น, สินค้าปลอม
   - เขียนรายละเอียดปัญหา
   - เปิดได้ภายใน 7 วันหลังรับสินค้า (หรือหลัง Delivered Status)

2. **Validate Dispute / ตรวจสอบข้อพิพาท**
   - ตรวจสอบว่าอยู่ภายในกรอบเวลาที่กำหนด
   - ตรวจสอบว่า Order ยังไม่เคยเปิด Dispute มาก่อน
   - ตรวจสอบเหตุผลว่า Valid หรือไม่
   - ถ้าไม่ Valid: ปฏิเสธพร้อมอธิบาย

3. **Buyer Uploads Evidence / ผู้ซื้ออัปโหลดหลักฐาน**
   - รูปถ่ายสินค้าที่ได้รับ (สูงสุด 10 รูป)
   - วิดีโอ Unboxing (ถ้ามี, สูงสุด 2 นาที)
   - Screenshot แชทกับผู้ขาย
   - ใบเสร็จ / หลักฐานอื่นที่เกี่ยวข้อง

4. **Notify Seller / แจ้งผู้ขาย**
   - ส่ง Notification ให้ผู้ขาย
   - ผู้ขายต้องตอบกลับภายใน 48 ชั่วโมง
   - ถ้าไม่ตอบ: ตัดสินให้ผู้ซื้อชนะอัตโนมัติ

5. **Seller Response / ผู้ขายตอบกลับ**
   - Accept: ยอมรับ → ดำเนินการ Refund/Return ทันที
   - Counter: โต้แย้ง → อัปโหลดหลักฐานฝั่งผู้ขาย
   - ผู้ขายสามารถเสนอ Partial Refund หรือ Replacement

6. **Negotiation Period / ช่วงเจรจา**
   - ผู้ซื้อและผู้ขายคุยผ่าน Chat ในระบบ (3 วัน)
   - ทั้งสองฝ่ายสามารถเสนอข้อตกลงได้
   - ถ้าตกลงกันได้: ดำเนินการตามข้อตกลง
   - ถ้าตกลงไม่ได้: Escalate ไป Mediator

7. **Platform Mediator / ผู้ไกล่เกลี่ยจากแพลตฟอร์ม**
   - เจ้าหน้าที่ตรวจสอบหลักฐานทั้งสองฝ่าย
   - ตรวจสอบ Tracking History, Delivery Proof
   - ตรวจสอบประวัติ Dispute ของทั้ง Buyer และ Seller
   - ตัดสินภายใน 3-5 วันทำการ

8. **Resolution / การแก้ไข**
   - Buyer Wins:
     - Full Refund: คืนเงินเต็มจำนวน
     - Partial Refund: คืนเงินบางส่วน
     - Return & Refund: ผู้ซื้อส่งคืนสินค้า → คืนเงินหลังได้รับคืน
     - Replacement: ผู้ขายส่งสินค้าใหม่ทดแทน
   - Seller Wins: ปิด Dispute, ปล่อย Escrow ให้ผู้ขาย

9. **Update Records / อัปเดตบันทึก**
   - บันทึก Dispute Log ครบถ้วน
   - อัปเดต Seller Score (Dispute Rate ส่งผลต่อ Ranking)
   - ปรับ Escrow Ledger ตามผลการตัดสิน
   - สร้าง Refund Transaction (ถ้ามี)

---

### 8. Review & Rating Flow / Flow รีวิวและเรตติ้ง

```
┌─────────────────┐
│  Order          │
│  Completed      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Prompt Buyer   │
│  to Review      │
│  (Push/Email)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Buyer Writes   │
│  Review         │
│  - Star (1-5)   │
│  - Text Comment │
│  - Photos       │
│  - Videos       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Rate Multiple  │
│  Aspects        │
│  - Product Qual │
│  - Accuracy     │
│  - Shipping Spd │
│  - Seller Comm. │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Content        │
│  Moderation     │
│  - Profanity    │
│  - Spam Check   │
│  - Fake Review  │
│    Detection    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Reject│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Notify Buyer (Reason)
   │
   ▼
┌─────────────────┐
│  Publish        │
│  Review         │
│  - Show on      │
│    Product Page │
│  - Show on      │
│    Store Page   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Seller         │
│  Response       │
│  (Optional)     │
│  - Thank/Reply  │
│  - Resolve Issue│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Aggregate      │
│  Rating Update  │
│  - Product Avg  │
│  - Seller Avg   │
│  - Category Rank│
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Prompt Buyer to Review / แจ้งให้ผู้ซื้อรีวิว**
   - หลัง Order Complete 24 ชั่วโมง: ส่ง Push Notification
   - หลัง 3 วัน (ถ้ายังไม่รีวิว): ส่ง Email Reminder
   - ผู้ซื้อมีเวลา 30 วันในการเขียนรีวิว
   - ให้ Incentive เล็กน้อย (เช่น Coins / Voucher) สำหรับรีวิวพร้อมรูป

2. **Buyer Writes Review / ผู้ซื้อเขียนรีวิว**
   - Star Rating: 1-5 ดาว (บังคับ)
   - Text Comment: 10-1000 ตัวอักษร (Optional แต่แนะนำ)
   - Photos: สูงสุด 5 รูป (Optional)
   - Video: สูงสุด 1 วิดีโอ 30 วินาที (Optional)
   - Anonymous Option: เลือกรีวิวแบบไม่ระบุชื่อได้

3. **Rate Multiple Aspects / ให้คะแนนหลายด้าน**
   - Product Quality: คุณภาพสินค้า
   - Description Accuracy: ตรงตามรายละเอียดหรือไม่
   - Shipping Speed: ความเร็วในการจัดส่ง
   - Seller Communication: การสื่อสารของผู้ขาย
   - แต่ละด้าน 1-5 ดาว

4. **Content Moderation / ตรวจสอบเนื้อหา**
   - Profanity Filter: กรองคำหยาบ
   - Spam Detection: ตรวจจับรีวิวสแปม (ข้อความซ้ำ, เนื้อหาไม่เกี่ยวข้อง)
   - Fake Review Detection:
     - ตรวจสอบว่า Buyer ซื้อจริง (Verified Purchase)
     - ตรวจ Pattern: Review Velocity, IP Analysis, Device Fingerprint
     - ML Model: ตรวจจับ Review ที่ถูก Incentivize อย่างไม่เหมาะสม
   - ผ่าน: เผยแพร่ | ไม่ผ่าน: แจ้ง Buyer พร้อมเหตุผล

5. **Publish Review / เผยแพร่รีวิว**
   - แสดงบน Product Page + Store Page
   - เรียงตาม: Newest / Most Helpful / Rating High-Low
   - แสดง Badge "Verified Purchase" สำหรับผู้ซื้อจริง
   - ผู้ใช้อื่นสามารถกด "Helpful" / "Not Helpful" ได้

6. **Seller Response / ผู้ขายตอบกลับ**
   - ผู้ขายเห็น Notification เมื่อมีรีวิวใหม่
   - ตอบกลับได้ 1 ครั้งต่อรีวิว (Public Reply)
   - ตอบขอบคุณ หรือเสนอแก้ไขปัญหา
   - ห้ามข่มขู่ / ให้สินจ้างเพื่อแก้ไขรีวิว

7. **Aggregate Rating Update / อัปเดตคะแนนรวม**
   - คำนวณ Product Average Rating (Weighted: รีวิวใหม่มี Weight สูงกว่า)
   - คำนวณ Seller Average Rating
   - อัปเดต Category Ranking
   - ใช้เป็น Signal สำหรับ Search Ranking

---

### 9. Seller Analytics Flow / Flow การวิเคราะห์ข้อมูลผู้ขาย

```
┌─────────────────┐
│  Seller Opens   │
│  Analytics      │
│  Dashboard      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Date Range     │
│  Selection      │
│  - Today        │
│  - 7 Days       │
│  - 30 Days      │
│  - Custom       │
└────────┬────────┘
         │
         ▼
┌──────────────────────────────────────┐
│  Overview Cards                      │
│  ┌────────┐ ┌────────┐ ┌────────┐   │
│  │Revenue │ │Orders  │ │Visitors│   │
│  │฿45,200 │ │ 128    │ │ 3,450  │   │
│  │+12%▲   │ │ +8%▲   │ │ +5%▲   │   │
│  └────────┘ └────────┘ └────────┘   │
│  ┌────────┐ ┌────────┐ ┌────────┐   │
│  │Convers.│ │Avg.Ord │ │Rating  │   │
│  │ 3.7%   │ │฿353    │ │ 4.8★   │   │
│  │+0.2%▲  │ │-2%▼    │ │ =      │   │
│  └────────┘ └────────┘ └────────┘   │
└────────┬────────────────────────────┘
         │
         ▼
┌─────────────────┐
│  Revenue Chart  │
│  (Line/Bar)     │
│  - Daily Rev    │
│  - Cumulative   │
│  - Compare Last │
│    Period       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Top Products   │
│  - By Revenue   │
│  - By Qty Sold  │
│  - By Views     │
│  - By Convers.  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Traffic Source  │
│  - Search       │
│  - Category     │
│  - Direct       │
│  - Ads / Promo  │
│  - External     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Performance    │
│  Metrics        │
│  - Ship on Time │
│  - Cancel Rate  │
│  - Dispute Rate │
│  - Response Time│
│  - Return Rate  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Export Report  │
│  - CSV          │
│  - PDF          │
│  - Schedule     │
│    Auto-send    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Analytics Dashboard / หน้า Dashboard วิเคราะห์**
   - ผู้ขายเข้าหน้า Seller Center → Analytics
   - แสดง Real-time Data + Historical Data
   - Data Refresh: ทุก 15 นาทีสำหรับ Overview, ทุก 1 ชั่วโมงสำหรับ Detail

2. **Date Range Selection / เลือกช่วงเวลา**
   - Preset: วันนี้, 7 วัน, 30 วัน, 90 วัน, 1 ปี
   - Custom: เลือกวันที่เริ่มต้น-สิ้นสุด
   - Compare: เปรียบเทียบกับช่วงเวลาก่อนหน้า

3. **Overview Cards / การ์ดภาพรวม**
   - Revenue: รายได้รวม + % การเปลี่ยนแปลง
   - Orders: จำนวน Order + % การเปลี่ยนแปลง
   - Visitors: จำนวนคนเข้าชมร้าน
   - Conversion Rate: อัตราการเปลี่ยนผู้ชมเป็นผู้ซื้อ
   - Average Order Value: มูลค่าเฉลี่ยต่อ Order
   - Rating: คะแนนรีวิวเฉลี่ย

4. **Revenue Chart / กราฟรายได้**
   - แสดง Line Chart รายวัน/รายสัปดาห์/รายเดือน
   - เปรียบเทียบกับช่วงเวลาก่อนหน้า
   - แยกตาม Category / Product (ถ้าต้องการ)
   - Hover แสดงรายละเอียด

5. **Top Products / สินค้าขายดี**
   - เรียงตาม Revenue, Quantity Sold, Page Views, Conversion Rate
   - แสดง Top 10/20/50
   - คลิกเข้าไปดู Product-level Analytics ได้

6. **Traffic Source / แหล่งที่มาของ Traffic**
   - Search: มาจากการค้นหาใน Marketplace
   - Category Browse: มาจากหน้า Category
   - Direct: เข้า Store URL ตรง
   - Ads / Promo: มาจาก Sponsored Ads หรือ Campaign
   - External: มาจาก Social Media / Search Engine ภายนอก

7. **Performance Metrics / เมตริกประสิทธิภาพ**
   - Ship on Time Rate: % ที่ส่งสินค้าตรงเวลา
   - Cancellation Rate: % Order ที่ถูกยกเลิก
   - Dispute Rate: % Order ที่มี Dispute
   - Response Time: เวลาเฉลี่ยในการตอบข้อความผู้ซื้อ
   - Return Rate: % สินค้าที่ถูกส่งคืน
   - เมตริกเหล่านี้ส่งผลต่อ Seller Tier / Visibility

8. **Export Report / ส่งออกรายงาน**
   - CSV: สำหรับนำไป Analyze เพิ่มเติม
   - PDF: สำหรับ Print / Share
   - Schedule: ตั้งค่าส่ง Report อัตโนมัติ (รายวัน/สัปดาห์/เดือน) ทาง Email

---

### 10. Commission & Payout Flow / Flow ค่าคอมมิชชันและการจ่ายเงิน

```
┌─────────────────┐
│  Order          │
│  Completed      │
│  (Escrow        │
│   Released)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Commission     │
│  - Category Rate│
│  - Seller Tier  │
│  - Promo Rate   │
│  - Min/Max Cap  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Platform Fees  │
│  - Transaction  │
│    Fee          │
│  - Payment Proc.│
│    Fee          │
│  - Shipping     │
│    Subsidy      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Tax            │
│  Withholding    │
│  - WHT Rate %   │
│  - Issue Tax    │
│    Certificate  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Net Seller     │
│  Earnings       │
│  ┌────────────┐ │
│  │Sale  ฿1000 │ │
│  │Comm.  -100 │ │
│  │TxnFee  -15 │ │
│  │PayFee  -29 │ │
│  │WHT     -30 │ │
│  │Net    ฿826 │ │
│  └────────────┘ │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Accumulate in  │
│  Seller Wallet  │
│  (Available     │
│   Balance)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Payout         │
│  Schedule       │
│  Check          │
│  - Min Payout   │
│    Amount?      │
│  - Schedule Day?│
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│ Met  │  │ Not  │
│      │  │ Met  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Wait for Next Cycle
   │
   ▼
┌─────────────────┐
│  Generate       │
│  Payout Batch   │
│  - Seller List  │
│  - Amount Each  │
│  - Bank Details │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Compliance     │
│  Review         │
│  (Large Payouts │
│   or Flagged)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Bank Transfer  │
│  Execution      │
│  (Bulk Transfer)│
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
│  Send Payout    │
│  Statement      │
│  to Seller      │
│  - Breakdown    │
│  - Tax Cert.    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Calculate Commission / คำนวณค่าคอมมิชชัน**
   - Category Rate: อัตราตาม Category (เช่น แฟชั่น 10%, อิเล็กทรอนิกส์ 5%)
   - Seller Tier Discount: ผู้ขาย Tier สูง อาจได้ลด Commission
   - Promotional Rate: อัตราพิเศษช่วง Campaign
   - Min/Max Cap: ค่าคอมมิชชันขั้นต่ำ/สูงสุดต่อ Order (ถ้ามี)

2. **Calculate Platform Fees / คำนวณค่าธรรมเนียมแพลตฟอร์ม**
   - Transaction Fee: ค่าธรรมเนียมต่อรายการ (เช่น ฿5 คงที่)
   - Payment Processing Fee: ค่าธรรมเนียม Payment Gateway (เช่น 2.9% + ฿10)
   - Shipping Subsidy: ส่วนที่ Platform อุดหนุนค่าส่ง (หักจาก Platform Budget)

3. **Tax Withholding / หักภาษี ณ ที่จ่าย**
   - คำนวณ WHT ตามกฎหมาย (เช่น 3% สำหรับนิติบุคคล)
   - บุคคลธรรมดา: อาจหักอัตราอื่นตามกฎหมายท้องถิ่น
   - ออกหนังสือรับรองภาษีหัก ณ ที่จ่าย (50 ทวิ) ให้ผู้ขาย
   - จัดทำรายงานภาษีสำหรับ Submit กรมสรรพากร

4. **Net Seller Earnings / รายได้สุทธิผู้ขาย**
   - Net = Sale Amount - Commission - Transaction Fee - Payment Fee - WHT
   - แสดง Breakdown ให้ผู้ขายเห็นใน Dashboard
   - สร้าง Statement ทุก Order

5. **Accumulate in Seller Wallet / สะสมใน Wallet ผู้ขาย**
   - เงินเข้า Available Balance หลัง Escrow Release
   - ผู้ขายเห็นยอดรวมที่พร้อมถอน
   - แยก Pending (Order ยังไม่ Complete) vs Available (พร้อมจ่าย)

6. **Payout Schedule Check / ตรวจสอบรอบจ่ายเงิน**
   - Minimum Payout: ยอดขั้นต่ำที่จะจ่าย (เช่น ฿100)
   - Schedule: ตามรอบที่ Seller เลือก (Weekly / Bi-weekly)
   - ถ้ายอดไม่ถึง Minimum: ยกยอดไปรอบถัดไป

7. **Generate Payout Batch / สร้าง Batch จ่ายเงิน**
   - รวม Seller ทั้งหมดที่ถึงรอบจ่าย
   - สร้าง Batch File สำหรับ Bank Transfer
   - ตรวจสอบข้อมูลบัญชีธนาคาร

8. **Compliance Review / ตรวจสอบ Compliance**
   - Payout > ฿50,000: ต้อง Review เพิ่มเติม
   - Seller ที่ถูก Flag: ระงับ Payout ชั่วคราว
   - ตรวจสอบ Anti-Money Laundering (AML) Threshold
   - Approve หรือ Hold สำหรับ Manual Review

9. **Bank Transfer Execution / โอนเงินเข้าบัญชี**
   - Bulk Transfer ผ่าน Banking API
   - สำเร็จ: อัปเดตสถานะ `paid` + หัก Available Balance
   - ล้มเหลว: Retry อัตโนมัติ 3 ครั้ง → ถ้ายังไม่ได้: Manual Review
   - บันทึก Transaction Reference Number

10. **Send Payout Statement / ส่งใบแจ้งยอดจ่ายเงิน**
    - ส่ง Email พร้อม Statement (PDF)
    - รายละเอียด: Order Breakdown, Commission, Fees, Tax, Net Payout
    - Tax Certificate: หนังสือรับรอง WHT (รายเดือน/รายปี)
    - ผู้ขายดาวน์โหลดได้จาก Seller Dashboard

---

### 11. Promotion / Voucher Flow / Flow โปรโมชันและวอยเชอร์

```
┌─────────────────┐
│  Create         │
│  Promotion      │
│  - Seller       │
│  - Platform     │
└────────┬────────┘
         │
    ┌────┴──────────┐
    │               │
    ▼               ▼
┌──────────┐  ┌──────────┐
│ Seller   │  │ Platform │
│ Voucher  │  │ Voucher  │
└────┬─────┘  └────┬─────┘
     │             │
     └──────┬──────┘
            │
            ▼
┌─────────────────┐
│  Configure      │
│  Promotion      │
│  - Type         │
│  - Value        │
│  - Conditions   │
│  - Budget       │
│  - Duration     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Promotion Type │
│  ┌────────────┐ │
│  │% Discount  │ │
│  │฿ Fixed Off │ │
│  │Free Ship   │ │
│  │Flash Sale  │ │
│  │Bundle Deal │ │
│  │Buy X Get Y │ │
│  │Coins Back  │ │
│  └────────────┘ │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Conditions │
│  - Min Spend    │
│  - Max Discount │
│  - Specific     │
│    Products     │
│  - Specific     │
│    Categories   │
│  - New Buyer    │
│    Only?        │
│  - Usage Limit  │
│    per User     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Budget Control │
│  - Total Budget │
│  - Daily Limit  │
│  - Auto-pause   │
│    at Threshold │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Stacking       │
│  Rules Check    │
│  - Platform +   │
│    Seller OK?   │
│  - Max Stack    │
│    Count        │
│  - Priority     │
│    Order        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review &       │
│  Approve        │
│  (Platform      │
│   Voucher Only) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Publish        │
│  Promotion      │
│  - Active Now   │
│  - Scheduled    │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────┐
│  Buyer Applies Voucher         │
│  at Checkout                   │
│  ┌───────────────────────────┐ │
│  │ Original     ฿1,200      │ │
│  │ Seller 10%    -120       │ │
│  │ Platform ฿50   -50       │ │
│  │ Free Ship      -40       │ │
│  │ ─────────────────────    │ │
│  │ Final         ฿990      │ │
│  └───────────────────────────┘ │
└────────┬────────────────────────┘
         │
         ▼
┌─────────────────┐
│  Deduct from    │
│  Respective     │
│  Budgets        │
│  - Seller Budget│
│  - Platform     │
│    Budget       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Track          │
│  Performance    │
│  - Redemptions  │
│  - Revenue Lift │
│  - ROI          │
│  - Budget Used  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Promotion / สร้างโปรโมชัน**
   - Seller Voucher: ผู้ขายสร้างเอง ใช้ได้เฉพาะร้านตัวเอง
   - Platform Voucher: Platform Admin สร้าง ใช้ได้ทั้ง Marketplace
   - Flash Sale: Platform จัดงาน ผู้ขายสมัครเข้าร่วม (ต้อง Approve)

2. **Configure Promotion / ตั้งค่าโปรโมชัน**
   - Type: % Discount, ฿ Fixed Off, Free Shipping, Flash Sale, Bundle, Buy X Get Y, Coins Back
   - Value: จำนวนส่วนลด (เช่น 10% หรือ ฿50)
   - Voucher Code: Auto-generate หรือกำหนดเอง
   - Duration: วันเริ่มต้น - วันสิ้นสุด

3. **Set Conditions / ตั้งเงื่อนไข**
   - Min Spend: ยอดขั้นต่ำ (เช่น ซื้อขั้นต่ำ ฿500)
   - Max Discount: ลดสูงสุด (เช่น 10% สูงสุด ฿200)
   - Applicable Products/Categories: เฉพาะสินค้า/หมวดหมู่ที่กำหนด
   - New Buyer Only: เฉพาะผู้ซื้อใหม่
   - Usage Limit: จำกัดจำนวนครั้งต่อ User (เช่น 1 ครั้ง/คน)
   - Total Quantity: จำนวนโค้ดทั้งหมด (เช่น 1,000 โค้ด)

4. **Budget Control / ควบคุมงบประมาณ**
   - Total Budget: งบรวมทั้งหมดสำหรับโปรโมชันนี้
   - Daily Budget: งบต่อวัน (ป้องกันใช้หมดในวันเดียว)
   - Auto-pause: หยุดอัตโนมัติเมื่อใช้งบถึง Threshold (เช่น 90%)
   - Alert: แจ้งเตือนเมื่อใช้งบถึง 50%, 75%, 90%

5. **Stacking Rules / กฎการใช้ร่วมกัน**
   - Platform Voucher + Seller Voucher: ใช้ร่วมกันได้ (ถ้า Enable)
   - Seller Voucher + Seller Voucher: ปกติใช้ร่วมไม่ได้
   - Free Shipping Voucher: ใช้ร่วมกับ Discount Voucher ได้
   - Max Stack: สูงสุดกี่ Voucher ต่อ Order
   - Priority: ลดจาก Seller Voucher ก่อน → Platform Voucher

6. **Review & Approve / ตรวจสอบและอนุมัติ**
   - Platform Voucher: ต้องผ่าน Approval จาก Marketing Team
   - Flash Sale: ตรวจสอบราคาว่าลดจริงหรือไม่ (ห้ามปั่นราคาก่อนลด)
   - Seller Voucher: ไม่ต้อง Approve (แต่ตรวจสอบ Auto)

7. **Publish Promotion / เผยแพร่โปรโมชัน**
   - Active Now: เริ่มใช้ทันที
   - Scheduled: ตั้งเวลาเริ่ม (เช่น Flash Sale เริ่ม 12.00 น.)
   - แสดงบน Voucher Page, Banner, Product Page

8. **Buyer Applies Voucher / ผู้ซื้อใช้วอยเชอร์**
   - กรอก Code ที่หน้า Checkout หรือกด "Collect" จากหน้า Voucher
   - ระบบตรวจสอบ: เงื่อนไขครบ? ยังไม่หมดอายุ? ยังเหลือ Quota?
   - คำนวณส่วนลดและแสดง Breakdown
   - Lock Voucher จนกว่าจะ Checkout หรือ Cancel

9. **Deduct from Budgets / หักจากงบประมาณ**
   - Seller Voucher Discount: หักจาก Seller Revenue (ผู้ขายรับเงินน้อยลง)
   - Platform Voucher Discount: หักจาก Platform Marketing Budget
   - Shipping Subsidy: หักจากงบอุดหนุนค่าส่ง
   - บันทึก Ledger Entry แยกชัดเจน

10. **Track Performance / ติดตามผลลัพธ์**
    - Redemptions: จำนวนครั้งที่ใช้
    - Revenue Lift: รายได้เพิ่มเทียบช่วงปกติ
    - ROI: (Revenue Lift - Voucher Cost) / Voucher Cost
    - Budget Used: % งบที่ใช้ไปแล้ว
    - Dashboard แสดงแบบ Real-time

---

## 📝 Notes / หมายเหตุ

### Multi-Vendor Architecture / สถาปัตยกรรม Multi-Vendor

- **Tenant Isolation:** แต่ละ Seller มี Virtual Store แยกจากกัน (Logical Separation)
- **Shared Infrastructure:** ใช้ Platform เดียวกัน แต่แยก Data ด้วย Seller ID
- **Multi-Seller Cart:** รองรับ Cart ข้าม Seller, แยก Order ตาม Seller อัตโนมัติ
- **Catalog Management:** Shared Category Tree แต่ Listing แยกตาม Seller
- **Order Routing:** กระจาย Order ไปให้ Seller ที่ถูกต้องอัตโนมัติ
- **White-label Ready:** รองรับ Custom Storefront สำหรับ Seller ที่ต้องการ Branding แยก

### Trust & Safety / ความน่าเชื่อถือและความปลอดภัย

- **Escrow Protection:** เงินผู้ซื้อปลอดภัยจนกว่าจะได้รับสินค้า
- **KYC/KYB:** ยืนยันตัวตนผู้ขายทุกราย ป้องกันการหลอกลวง
- **Seller Scoring:** คะแนนผู้ขายจากประสิทธิภาพจริง (Ship on Time, Dispute Rate, Rating)
- **Buyer Protection:** นโยบายคืนเงิน/คืนสินค้าชัดเจน + ระบบ Dispute
- **Anti-Fraud:** ตรวจจับ Fake Reviews, Fake Orders, Price Manipulation
- **Content Moderation:** AI + Manual Review สำหรับ Listing และ Review
- **Counterfeit Detection:** ตรวจสอบสินค้าลอกเลียนแบบ (Brand Protection Program)
- **Account Suspension:** ระบบ Warning → Suspension → Ban สำหรับผู้ฝ่าฝืน

### Performance / ประสิทธิภาพ

- **Search Response:** < 200ms สำหรับ Search Query (Elasticsearch)
- **Product Page Load:** < 1 วินาที (CDN + Cache)
- **Checkout Processing:** < 3 วินาที (รวม Payment)
- **Notification Delivery:** < 5 วินาทีหลัง Event
- **Dashboard Analytics:** < 2 วินาทีสำหรับ Pre-computed Data
- **Image Loading:** Progressive JPEG + WebP + Lazy Loading
- **API Response:** < 500ms P95 สำหรับทุก API Endpoint

### Scalability / ความสามารถรองรับการขยาย

- **Database Sharding:** แบ่ง Shard ตาม Seller ID สำหรับ Products/Orders
- **Read Replicas:** ใช้ Replica สำหรับ Read-heavy Operations (Search, Browse)
- **Message Queue:** Async Processing สำหรับ Order, Payment, Notification
- **Caching Strategy:**
  - L1: Application Memory (Hot Products, Categories)
  - L2: Redis Cluster (Sessions, Cart, Search Cache)
  - L3: CDN (Images, Static Assets)
- **Auto-scaling:** Horizontal Scale ตาม Traffic (Peak Hours, Flash Sales)
- **Event-Driven Architecture:** CQRS + Event Sourcing สำหรับ Order/Payment
- **Rate Limiting:** API Rate Limit ตาม Seller Tier (เช่น 100-1000 req/min)

### Integration / การเชื่อมต่อ

- **Payment Gateway:** Stripe, Omise, 2C2P, PayPal (ผ่าน Payment Abstraction Layer)
- **Logistics Partners:** Kerry, Flash, J&T, ไปรษณีย์ไทย, Grab Express (ผ่าน Shipping Aggregator)
- **Identity Verification:** Jumio, Onfido, NDID (สำหรับ KYC/KYB)
- **Search Engine:** Elasticsearch / OpenSearch (Full-text + Faceted Search)
- **Recommendation:** ML-based (Collaborative Filtering, Content-based)
- **Chat System:** In-app Chat (Buyer-Seller) + Customer Support
- **Notification Service:** Push (FCM/APNs), Email (SES/SendGrid), SMS (Twilio)
- **Analytics:** Platform Analytics + Google Analytics + Meta Pixel
- **Tax Service:** เชื่อมต่อระบบ e-Tax Invoice กรมสรรพากร
- **Monitoring:** Prometheus + Grafana (Metrics), ELK Stack (Logs), Sentry (Errors)
- **CDN:** CloudFlare / AWS CloudFront สำหรับ Images และ Static Assets

---

**Last Updated:** February 24, 2026
