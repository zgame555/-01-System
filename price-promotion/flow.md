# Price / Promotion Management System Flow / Flow ระบบจัดการราคาและโปรโมชัน

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบจัดการราคาและโปรโมชัน ครอบคลุมกระบวนการตั้งแต่การจัดการ Price List กฎส่วนลด คูปอง Flash Sale การตั้งราคาแบบ Bundle Dynamic Pricing ส่วนลดสะสมแต้ม ไปจนถึง Promotion Analytics

---

## 🔄 Core Flows / Flow หลัก

### 1. Price List Management Flow / Flow การจัดการรายการราคา

```
┌─────────────────┐
│  Create / Edit  │
│  Price List     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Base       │
│  Prices         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define Price   │
│  Rules          │
│  (Region/Tier)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Effective  │
│  Date Range     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Approval       │
│  Workflow       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Appr. │  │Reject│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Return for Revision
   │
   ▼
┌─────────────────┐
│  Publish &      │
│  Distribute     │
│  to Channels    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create / Edit Price List / สร้างหรือแก้ไขรายการราคา**
   - สร้าง Price List ใหม่หรือ Clone จากที่มีอยู่
   - ตั้งชื่อและคำอธิบาย (เช่น "Q1-2026 Retail Price", "Wholesale Price")
   - เลือกสกุลเงิน (Currency)
   - กำหนดประเภท (Retail / Wholesale / Employee / VIP)

2. **Set Base Prices / ตั้งราคาฐาน**
   - นำเข้าราคาจาก ERP/CSV
   - กำหนดราคาขายปลีก (Retail Price)
   - กำหนดราคาต้นทุน (Cost Price)
   - กำหนดราคาเปรียบเทียบ (Compare-at Price)

3. **Define Price Rules / กำหนดกฎราคา**
   - กำหนดราคาตาม Region/Country
   - กำหนดราคาตาม Customer Tier (Silver/Gold/Platinum)
   - กำหนดราคาตาม Channel (Online/Offline/Marketplace)
   - กำหนดราคาตาม Quantity (Volume Pricing)

4. **Set Effective Date Range / กำหนดช่วงเวลามีผล**
   - กำหนดวันที่เริ่มต้น-สิ้นสุด
   - ตั้ง Schedule สำหรับการเปลี่ยนราคาอัตโนมัติ
   - กำหนด Overlap Rules (ราคาไหนใช้ก่อน)

5. **Approval Workflow / ขั้นตอนอนุมัติ**
   - ส่งให้ผู้มีอำนาจอนุมัติ (Pricing Manager)
   - ตรวจสอบ Margin Impact
   - ตรวจสอบ Competitive Pricing
   - อนุมัติ / ปฏิเสธ / ส่งกลับแก้ไข

6. **Publish & Distribute to Channels / เผยแพร่ไปยังช่องทาง**
   - เผยแพร่ไปยัง E-commerce, POS, Mobile App
   - Sync กับ Marketplace (Shopee, Lazada)
   - อัปเดต Price Cache
   - แจ้งทีมขาย

---

### 2. Discount Rules Engine Flow / Flow เครื่องมือกฎส่วนลด

```
┌─────────────────┐
│  Create         │
│  Discount Rule  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define         │
│  Conditions     │
│  (IF...)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define         │
│  Actions        │
│  (THEN...)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Priority   │
│  & Stacking     │
│  Rules          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Test Rule      │
│  (Sandbox)      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Fix & Retest
   │
   ▼
┌─────────────────┐
│  Activate Rule  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Runtime        │
│  Evaluation     │
│  at Checkout    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Discount Rule / สร้างกฎส่วนลด**
   - ตั้งชื่อกฎ (เช่น "ลด 20% สินค้าหมวดแฟชัน")
   - เลือกประเภทส่วนลด (Percentage / Fixed Amount / Free Item)
   - กำหนด Budget Cap (งบประมาณสูงสุด)
   - กำหนดจำนวนครั้งที่ใช้ได้

2. **Define Conditions / กำหนดเงื่อนไข (IF...)**
   - Cart Total ≥ X บาท
   - จำนวนสินค้า ≥ N ชิ้น
   - สินค้าอยู่ใน Category ที่กำหนด
   - ลูกค้าเป็น Tier ที่กำหนด
   - วันที่อยู่ในช่วงที่กำหนด
   - ช่องทาง = Online / Mobile

3. **Define Actions / กำหนดการดำเนินการ (THEN...)**
   - ลดราคา X% จากราคาสินค้า
   - ลดราคา X บาท จากยอดรวม
   - ส่งฟรี (Free Shipping)
   - แถมสินค้า (Buy X Get Y)
   - ให้ Points เพิ่ม X เท่า

4. **Set Priority & Stacking Rules / กำหนดลำดับความสำคัญและการซ้อนทับ**
   - กำหนด Priority (ใช้กฎไหนก่อน)
   - กำหนดว่าส่วนลดซ้อนกันได้หรือไม่ (Stackable)
   - กำหนด Exclusive Groups (เลือกได้เพียง 1)
   - กำหนด Maximum Discount Cap

5. **Test Rule in Sandbox / ทดสอบกฎใน Sandbox**
   - จำลอง Cart ต่างๆ
   - ตรวจสอบว่าส่วนลดคำนวณถูกต้อง
   - ตรวจสอบ Edge Cases
   - เปรียบเทียบ Expected vs Actual Discount

6. **Activate Rule / เปิดใช้งานกฎ**
   - เปิดใช้งานตามวันที่กำหนด
   - Deploy ไปยังทุกช่องทาง
   - เริ่ม Monitoring

7. **Runtime Evaluation at Checkout / ประมวลผลแบบเรียลไทม์ที่ Checkout**
   - รับข้อมูล Cart
   - ประเมิน Rules ทั้งหมดที่ Active
   - คำนวณส่วนลดที่ดีที่สุดให้ลูกค้า
   - แสดง Breakdown ของส่วนลด

---

### 3. Coupon Management Flow / Flow การจัดการคูปอง

```
┌─────────────────┐
│  Create Coupon  │
│  Campaign       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Coupon Codes   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Single│  │Unique│
│Code  │  │Codes │
└──┬───┘  └──┬───┘
   │         │
   └────┬────┘
        │
        ▼
┌─────────────────┐
│  Distribute     │
│  Coupons        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Customer       │
│  Applies Coupon │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Coupon         │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Show Error Message
   │
   ▼
┌─────────────────┐
│  Apply Discount │
│  & Mark Used    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Track          │
│  Redemption     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Coupon Campaign / สร้างแคมเปญคูปอง**
   - ตั้งชื่อแคมเปญ
   - กำหนดประเภทส่วนลด (% / Fixed / Free Shipping)
   - กำหนดเงื่อนไขการใช้ (Min Purchase, Product Scope)
   - กำหนดช่วงเวลาใช้งาน

2. **Generate Coupon Codes / สร้างรหัสคูปอง**
   - **Single Code**: รหัสเดียวใช้ได้หลายคน (เช่น "NEWYEAR20")
   - **Unique Codes**: รหัสเฉพาะแต่ละคน (เช่น "ABC-123-XYZ")
   - กำหนดจำนวนที่สร้าง
   - กำหนดจำนวนครั้งที่ใช้ได้ต่อคน

3. **Distribute Coupons / แจกจ่ายคูปอง**
   - ส่งผ่าน Email Campaign
   - แจกผ่าน Social Media
   - แสดงบน Pop-up / Banner
   - แจกผ่าน Influencer / Partner
   - ให้ผ่าน Loyalty Program

4. **Customer Applies Coupon / ลูกค้าใช้คูปอง**
   - กรอกรหัสคูปอง ณ Checkout
   - หรือคลิกจาก Coupon Wallet
   - แสดง Preview ส่วนลดก่อน Apply

5. **Validate Coupon / ตรวจสอบคูปอง**
   - ตรวจสอบรหัสถูกต้อง
   - ตรวจสอบยังไม่หมดอายุ
   - ตรวจสอบยังไม่เกินจำนวนที่ใช้ได้
   - ตรวจสอบเงื่อนไข (Min Purchase, Product Scope)
   - ตรวจสอบ Usage per Customer

6. **Apply Discount & Mark Used / ใช้ส่วนลดและบันทึก**
   - คำนวณส่วนลด
   - หักจากยอดรวม
   - บันทึกว่าคูปองถูกใช้แล้ว
   - อัปเดต Redemption Counter

7. **Track Redemption / ติดตามการใช้งาน**
   - บันทึก Who/When/How Much
   - ติดตาม Redemption Rate
   - คำนวณ ROI ของแคมเปญคูปอง
   - แจ้งเตือนเมื่อใกล้หมด Budget

---

### 4. Flash Sale Flow / Flow การจัดกิจกรรม Flash Sale

```
┌─────────────────┐
│  Plan Flash     │
│  Sale Event     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select         │
│  Products &     │
│  Set Sale Price │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Inventory  │
│  Quota          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Pre-Sale       │
│  Teaser /       │
│  Countdown      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Flash Sale     │
│  STARTS         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Real-time      │
│  Inventory      │
│  Control        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Stock │  │Sold  │
│Avail │  │Out   │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Show "Sold Out" & Waitlist
   │
   └──► Continue Sale
         │
         ▼
┌─────────────────┐
│  Flash Sale     │
│  ENDS /         │
│  Stock Out      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Post-Sale      │
│  Analytics      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Plan Flash Sale Event / วางแผน Flash Sale**
   - กำหนดวันเวลา (เช่น 12.12, 9.9, Midnight Sale)
   - กำหนดระยะเวลา (1 ชม., 3 ชม., 24 ชม.)
   - ประมาณการ Traffic Spike
   - เตรียม Infrastructure (Scale Up Servers)

2. **Select Products & Set Sale Price / เลือกสินค้าและตั้งราคา**
   - คัดเลือกสินค้า Flash Sale
   - กำหนดราคาพิเศษ (ลด 50-80%)
   - ตรวจสอบ Margin ขั้นต่ำ
   - สร้าง Sale Price Schedule

3. **Set Inventory Quota / กำหนดโควตาสินค้า**
   - กำหนดจำนวนจำกัดต่อ Flash Sale
   - กำหนดจำนวนจำกัดต่อคน
   - สำรอง Inventory แยกจาก Normal Stock
   - ตั้ง Buffer Stock

4. **Pre-Sale Teaser / Countdown / ทีเซอร์และนับถอยหลัง**
   - แสดง Countdown Timer บนเว็บไซต์
   - ส่ง Push Notification แจ้งเตือน
   - แสดง Teaser สินค้าที่จะลด
   - ให้ลูกค้า "Set Reminder"

5. **Flash Sale STARTS / เริ่ม Flash Sale**
   - เปลี่ยนราคาตามที่กำหนด (Atomic Update)
   - เปิด Sale Page
   - เริ่ม Traffic Management (Queue System ถ้าจำเป็น)

6. **Real-time Inventory Control / ควบคุมสต็อกแบบเรียลไทม์**
   - ใช้ Redis/In-memory สำหรับ Stock Counter
   - Atomic Decrement เมื่อมีคนสั่งซื้อ
   - จอง Stock ชั่วคราว (Cart Reservation: 10-15 นาที)
   - ปล่อยคืนเมื่อไม่ Checkout ทันเวลา

7. **Flash Sale ENDS / สิ้นสุด Flash Sale**
   - เปลี่ยนราคากลับเป็นปกติ
   - ปิด Sale Page
   - ปล่อย Reserved Stock ที่เหลือ

8. **Post-Sale Analytics / วิเคราะห์หลัง Sale**
   - สรุปยอดขาย (Revenue, Units Sold)
   - วิเคราะห์ Conversion Rate
   - วิเคราะห์ Peak Traffic
   - เปรียบเทียบกับ Flash Sale ก่อนหน้า

---

### 5. Bundle Pricing Flow / Flow การตั้งราคาแบบ Bundle

```
┌─────────────────┐
│  Create Bundle  │
│  Offer          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select         │
│  Products for   │
│  Bundle         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Bundle     │
│  Pricing        │
│  Strategy       │
└────────┬────────┘
         │
    ┌────┼────────┐
    │    │        │
    ▼    ▼        ▼
┌────┐┌─────┐┌──────┐
│Fix ││%Off ││BOGO  │
│Prc ││Sum  ││      │
└──┬─┘└──┬──┘└──┬───┘
   │     │      │
   └──┬──┴──────┘
      │
      ▼
┌─────────────────┐
│  Display Bundle │
│  on Store       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Customer Adds  │
│  Bundle to Cart │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate &     │
│  Apply Bundle   │
│  Price          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Track Bundle   │
│  Performance    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Bundle Offer / สร้างข้อเสนอ Bundle**
   - ตั้งชื่อ Bundle (เช่น "Gaming Starter Pack")
   - กำหนดประเภท (Fixed Bundle / Mix & Match / BOGO)
   - กำหนดช่วงเวลา
   - กำหนดจำนวนจำกัด (ถ้ามี)

2. **Select Products for Bundle / เลือกสินค้าใน Bundle**
   - เลือกสินค้าที่เข้าร่วม
   - กำหนดจำนวนขั้นต่ำ-สูงสุดต่อ Bundle
   - ตรวจสอบ Stock Availability
   - กำหนด Substitutable Products (ถ้าหมด)

3. **Set Bundle Pricing Strategy / กำหนดกลยุทธ์ราคา**
   - **Fixed Price**: ตั้งราคา Bundle คงที่ (เช่น 999 บาท แทน 1,500 บาท)
   - **% Off Sum**: ลด X% จากยอดรวมราคาปกติ
   - **BOGO (Buy One Get One)**: ซื้อ 1 แถม 1 / ซื้อ 2 แถม 1
   - คำนวณ Margin ของ Bundle

4. **Display Bundle on Store / แสดง Bundle บนหน้าร้าน**
   - แสดงบนหน้า Product Page (Cross-Sell)
   - แสดงบน Dedicated Bundle Page
   - แสดง "Save X%" Badge
   - แสดง Individual vs Bundle Price Comparison

5. **Customer Adds Bundle to Cart / ลูกค้าเพิ่ม Bundle ลงตะกร้า**
   - เพิ่มทุกสินค้าใน Bundle เข้า Cart พร้อมกัน
   - แสดง Bundle Price ที่ลดแล้ว
   - ไม่อนุญาตลบสินค้าบางชิ้นออก (Fixed Bundle)
   - อนุญาตเปลี่ยน Variant (สี/ขนาด)

6. **Validate & Apply Bundle Price / ตรวจสอบและใช้ราคา Bundle**
   - ตรวจสอบว่าสินค้าทุกชิ้นยังอยู่ใน Stock
   - ตรวจสอบว่า Bundle ยังมีผล
   - คำนวณส่วนลดและแสดง Breakdown
   - ใช้ร่วมกับคูปองได้หรือไม่ (ตาม Stacking Rules)

7. **Track Bundle Performance / ติดตามผลของ Bundle**
   - ติดตาม Bundle Conversion Rate
   - วิเคราะห์ Attach Rate (สินค้าที่ขายเพิ่ม)
   - คำนวณ Average Order Value Impact
   - เปรียบเทียบ Bundle vs Individual Sales

---

### 6. Dynamic Pricing Flow / Flow การตั้งราคาแบบ Dynamic

```
┌─────────────────┐
│  Collect        │
│  Real-time      │
│  Data Signals   │
└────────┬────────┘
         │
    ┌────┼────────┐
    │    │        │
    ▼    ▼        ▼
┌────┐┌─────┐┌──────┐
│Dema││Compe││Inven │
│nd  ││titor││tory  │
└──┬─┘└──┬──┘└──┬───┘
   │     │      │
   └──┬──┴──────┘
      │
      ▼
┌─────────────────┐
│  Pricing        │
│  Algorithm      │
│  Calculation    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply Business │
│  Constraints    │
│  (Min/Max/Margin│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  A/B Test       │
│  Price          │
│  (Optional)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Price   │
│  in Real-time   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Monitor &      │
│  Feedback Loop  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Collect Real-time Data Signals / รวบรวมข้อมูลแบบเรียลไทม์**
   - **Demand Signals**: จำนวนผู้เข้าชม, Cart Adds, Wishlist, Search Volume
   - **Competitor Prices**: Crawl ราคาจากคู่แข่ง (Web Scraping)
   - **Inventory Level**: จำนวนสต็อกคงเหลือ
   - **Time Factors**: วันหยุด, ฤดูกาล, เวลาในวัน
   - **External**: สภาพอากาศ, ข่าว, Event

2. **Pricing Algorithm Calculation / คำนวณด้วยอัลกอริทึม**
   - ใช้ ML Model (Regression, Gradient Boosting)
   - คำนวณ Price Elasticity of Demand
   - คำนวณ Optimal Price Point
   - พิจารณา Customer Willingness to Pay

3. **Apply Business Constraints / ใช้ข้อจำกัดทางธุรกิจ**
   - กำหนดราคาขั้นต่ำ (Floor Price) ไม่ต่ำกว่าทุน + Margin
   - กำหนดราคาสูงสุด (Ceiling Price) ไม่เกิน MAP (Minimum Advertised Price)
   - กำหนด Max Price Change % ต่อวัน (ป้องกัน Price Shock)
   - ตรวจสอบกฎหมายห้าม Price Gouging

4. **A/B Test Price / ทดสอบ A/B กับราคา** (ไม่บังคับ)
   - แบ่ง Traffic เป็นกลุ่ม A/B
   - แสดงราคาต่างกัน
   - วัด Conversion Rate แต่ละกลุ่ม
   - เลือกราคาที่ Revenue สูงสุด

5. **Update Price in Real-time / อัปเดตราคาแบบเรียลไทม์**
   - อัปเดตราคาบนทุกช่องทาง
   - ใช้ Cache Invalidation
   - อัปเดต Price ใน Search Index
   - แสดง "Price Drop" Badge (ถ้าลดลง)

6. **Monitor & Feedback Loop / ติดตามและ Feedback Loop**
   - ติดตาม Revenue Impact
   - ติดตาม Conversion Rate Change
   - ตรวจสอบ Customer Complaints (ราคาไม่เป็นธรรม)
   - ปรับ Algorithm Parameters ตาม Performance

---

### 7. Loyalty Discount Flow / Flow ส่วนลดสะสมแต้ม

```
┌─────────────────┐
│  Customer       │
│  Makes Purchase │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Points Earned  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Points  │
│  Balance        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Tier     │
│  Upgrade        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Tier  │  │Same  │
│Up    │  │Tier  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► No Change
   │
   └──► Unlock New Benefits
         │
         ▼
┌─────────────────┐
│  Customer       │
│  Redeems Points │
│  for Discount   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate &     │
│  Deduct Points  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply Loyalty  │
│  Discount       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Customer Makes Purchase / ลูกค้าซื้อสินค้า**
   - ลูกค้าทำรายการซื้อ
   - ระบุ Loyalty Member ID
   - บันทึก Transaction

2. **Calculate Points Earned / คำนวณแต้มที่ได้รับ**
   - คำนวณ Base Points (เช่น 1 บาท = 1 แต้ม)
   - คำนวณ Bonus Points (Category Multiplier, Promotion)
   - คำนวณ Tier Multiplier (Gold = 1.5x, Platinum = 2x)
   - คำนวณ Partner Points (ถ้ามี)

3. **Update Points Balance / อัปเดตยอดแต้ม**
   - เพิ่มแต้มเข้าบัญชี
   - แสดง Points Earned Notification
   - ตรวจสอบ Pending Points (รอ Return Period ก่อน Confirm)
   - จัดการ Points Expiry

4. **Check Tier Upgrade / ตรวจสอบการเลื่อนระดับ**
   - ตรวจสอบ Spending/Points ในรอบปี
   - เปรียบเทียบกับ Tier Threshold
   - **Tier Up**: แจ้งเตือน + ปลดล็อค Benefits ใหม่
   - **Tier Down**: แจ้งเตือนล่วงหน้า (เมื่อถึง Review Period)

5. **Customer Redeems Points / ลูกค้าแลกแต้ม**
   - เลือกใช้แต้มแลกส่วนลด
   - กำหนด Conversion Rate (เช่น 100 แต้ม = 10 บาท)
   - เลือก Partial / Full Redemption
   - แลก Reward (Voucher, Gift, Experience)

6. **Validate & Deduct Points / ตรวจสอบและหักแต้ม**
   - ตรวจสอบยอดแต้มเพียงพอ
   - ตรวจสอบ Minimum Redemption
   - หักแต้มจากบัญชี (FIFO - แต้มเก่าก่อน)
   - บันทึก Redemption Transaction

7. **Apply Loyalty Discount / ใช้ส่วนลดสมาชิก**
   - คำนวณส่วนลดจากแต้มที่แลก
   - หักจากยอดรวม
   - แสดง "Points Discount" ใน Receipt
   - อัปเดต Points Balance หลังหัก

---

### 8. Promotion Analytics Flow / Flow การวิเคราะห์โปรโมชัน

```
┌─────────────────┐
│  Collect        │
│  Promotion      │
│  Data           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate KPIs │
│  (Revenue, ROI, │
│   Redemption)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Segment        │
│  Analysis       │
│  (Channel/Cust) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Cannibalization│
│  & Incremental  │
│  Analysis       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Reports &      │
│  Dashboards     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Recommendations│
│  for Next       │
│  Promotion      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Collect Promotion Data / รวบรวมข้อมูลโปรโมชัน**
   - รวบรวมข้อมูลการขายช่วงโปรโมชัน
   - รวบรวม Redemption Data (คูปอง, แต้ม)
   - รวบรวม Traffic Data (Page Views, Clicks)
   - รวบรวม Customer Data (New vs Returning)

2. **Calculate KPIs / คำนวณตัวชี้วัด**
   - **Revenue**: ยอดขายช่วงโปรโมชัน vs ปกติ
   - **ROI**: (Incremental Revenue - Promotion Cost) / Promotion Cost
   - **Redemption Rate**: จำนวนคูปองที่ใช้ / จำนวนที่แจก
   - **Conversion Rate**: จำนวนสั่งซื้อ / จำนวนผู้เข้าชม
   - **Average Order Value (AOV)**: ยอดรวมต่อออเดอร์
   - **Cost per Acquisition (CPA)**: ต้นทุนต่อลูกค้าใหม่

3. **Segment Analysis / วิเคราะห์ตาม Segment**
   - วิเคราะห์ตามช่องทาง (Online/Offline/App)
   - วิเคราะห์ตาม Customer Tier
   - วิเคราะห์ตามหมวดสินค้า
   - วิเคราะห์ตาม Geography

4. **Cannibalization & Incremental Analysis / วิเคราะห์การแย่งยอดขายและยอดเพิ่ม**
   - วิเคราะห์ว่าโปรโมชันเพิ่มยอดขายจริง (Incremental) หรือแค่ดึงจากสินค้าอื่น (Cannibalization)
   - เปรียบเทียบ Baseline vs Actual Sales
   - วิเคราะห์ Halo Effect (สินค้าอื่นที่ขายดีขึ้น)
   - วิเคราะห์ Pull-forward Effect (ลูกค้าซื้อเร็วขึ้นแต่รวมเท่าเดิม)

5. **Generate Reports & Dashboards / สร้างรายงานและ Dashboard**
   - Promotion Performance Dashboard
   - สรุป Top/Bottom Performing Promotions
   - Trend Analysis (เทียบ Period-over-Period)
   - Export รายงานสำหรับผู้บริหาร

6. **Recommendations for Next Promotion / คำแนะนำสำหรับโปรโมชันถัดไป**
   - แนะนำ Promotion Type ที่ ROI สูง
   - แนะนำ Optimal Discount Depth
   - แนะนำ Target Segment ที่ตอบสนองดี
   - แนะนำ Best Time / Duration

---

## 📝 Notes / หมายเหตุ

### Real-time Pricing / การตั้งราคาแบบเรียลไทม์
- ใช้ Redis / In-memory Cache สำหรับ Price Lookup
- ราคาต้องอัปเดตภายใน < 1 วินาที ทุกช่องทาง
- ต้องมี Price Consistency ระหว่าง Cart → Checkout → Payment
- ป้องกัน Race Condition เมื่อราคาเปลี่ยนระหว่าง Checkout

### Scalability / ความสามารถรองรับปริมาณ
- Flash Sale: ต้องรองรับ 100,000+ Concurrent Users
- ใช้ Queue System สำหรับ High Traffic
- Pre-compute Price สำหรับ Product Listing
- ใช้ CDN สำหรับ Price Display (Short TTL)

### A/B Testing / การทดสอบ A/B
- ทดสอบ Discount Depth (10% vs 15% vs 20%)
- ทดสอบ Promotion Messaging
- ทดสอบ Display Format (% Off vs Amount Off)
- ใช้ Statistical Significance ก่อนตัดสินใจ
- ระวังเรื่อง Price Fairness (ลูกค้าเห็นราคาต่างกัน)
