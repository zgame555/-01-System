# Restaurant Management System Flow / Flow ระบบจัดการร้านอาหาร

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบจัดการร้านอาหาร ครอบคลุมกระบวนการสำคัญตั้งแต่การจองโต๊ะ คิวรอ การสั่งอาหาร ระบบครัว POS การจัดการสต็อก เมนู และการวิเคราะห์ข้อมูล

---

## 🔄 Core Flows / Flow หลัก

### 1. Table Reservation Flow / Flow การจองโต๊ะ

```
┌─────────────────┐
│  Customer       │
│  Request        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Date    │
│  & Time         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Table    │
│  Availability   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Avail │  │Full  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Suggest Alternative / Waitlist
   │
   ▼
┌─────────────────┐
│  Select Party   │
│  Size & Zone    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Confirm        │
│  Reservation    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send           │
│  Confirmation   │
│  (SMS/Email)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Reminder       │
│  Notification   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Customer Request / ลูกค้าขอจองโต๊ะ**
   - รับข้อมูลจาก App, Website หรือโทรศัพท์
   - บันทึกข้อมูลลูกค้า (ชื่อ, เบอร์โทร)
   - ระบุโอกาสพิเศษ (วันเกิด, ฉลอง)

2. **Select Date & Time / เลือกวันเวลา**
   - แสดงปฏิทินพร้อมช่วงเวลาที่เปิดจอง
   - กำหนด Time Slot (เช่น ทุก 30 นาที)
   - แสดงสถานะว่าง/เต็มแบบ Real-time

3. **Check Table Availability / ตรวจสอบโต๊ะว่าง**
   - ค้นหาโต๊ะที่รองรับจำนวนคนได้
   - ตรวจสอบ Reservation ที่มีอยู่แล้ว
   - คำนวณ Buffer Time ระหว่างการจอง

4. **Select Party Size & Zone / เลือกจำนวนคนและโซน**
   - เลือกโซน: Indoor, Outdoor, Private Room
   - ระบุจำนวนผู้ใหญ่/เด็ก
   - เลือกโต๊ะจากแผนผังร้าน

5. **Confirm Reservation / ยืนยันการจอง**
   - สร้าง Reservation Record
   - กำหนด Status = Confirmed
   - จอง Hold โต๊ะไว้ 15 นาทีจากเวลาจอง

6. **Send Confirmation / ส่งยืนยัน**
   - ส่ง SMS/Email ยืนยันพร้อม QR Code
   - แสดงข้อมูลการจอง (วัน, เวลา, โต๊ะ)
   - ส่ง Reminder ก่อนถึงเวลา 2 ชั่วโมง

---

### 2. Queue / Waitlist Flow / Flow คิวรอ

```
┌─────────────────┐
│  Walk-in        │
│  Customer       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Current  │
│  Availability   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Avail │  │Full  │
└──┬───┘  └──┬───┘
   │         │
   │         ▼
   │    ┌─────────────────┐
   │    │  Add to Queue   │
   │    │  (Name/Phone)   │
   │    └────────┬────────┘
   │             │
   │             ▼
   │    ┌─────────────────┐
   │    │  Estimate Wait  │
   │    │  Time           │
   │    └────────┬────────┘
   │             │
   │             ▼
   │    ┌─────────────────┐
   │    │  Notify When    │
   │    │  Table Ready    │
   │    └────────┬────────┘
   │             │
   └──────┬──────┘
          │
          ▼
┌─────────────────┐
│  Seat Customer  │
│  & Assign Table │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Walk-in Customer / ลูกค้า Walk-in**
   - รับข้อมูลจำนวนคน
   - ตรวจสอบว่ามี Reservation หรือไม่
   - บันทึกเวลาเข้ามา

2. **Check Current Availability / ตรวจสอบโต๊ะว่าง**
   - ดู Real-time Table Status
   - คำนวณจากโต๊ะที่ใกล้จะเสร็จ
   - พิจารณาโต๊ะที่เหมาะสมกับจำนวนคน

3. **Add to Queue / เพิ่มในคิว**
   - บันทึกชื่อ, เบอร์โทร, จำนวนคน
   - ออก Queue Number
   - ส่ง SMS แจ้งหมายเลขคิว

4. **Estimate Wait Time / ประมาณเวลารอ**
   - คำนวณจากจำนวนคิวที่รออยู่
   - คำนวณจาก Average Dining Time
   - อัปเดต Estimate แบบ Real-time

5. **Notify When Ready / แจ้งเตือนเมื่อโต๊ะพร้อม**
   - ส่ง SMS/App Notification
   - เรียกผ่านจอแสดงคิว
   - ให้เวลา 5 นาทีในการมารับโต๊ะ

6. **Seat Customer / จัดที่นั่ง**
   - นำลูกค้าไปยังโต๊ะ
   - อัปเดต Table Status = Occupied
   - อัปเดต Queue Status = Seated

---

### 3. Order Flow (Dine-in / Takeaway) / Flow การสั่งอาหาร

```
┌─────────────────┐
│  Browse Menu    │
│  (QR/Tablet)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Items   │
│  & Customize    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review Cart    │
│  & Special Req  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Submit Order   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Dine  │  │Takeaway  │
│-in   │  │/Delivery │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Set Pickup Time / Delivery Address
   │
   ▼
┌─────────────────┐
│  Send to        │
│  Kitchen (KDS)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Track Order    │
│  Status         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Serve / Pickup │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Browse Menu / ดูเมนู**
   - สแกน QR Code หรือใช้ Tablet บนโต๊ะ
   - แสดงเมนูพร้อมรูปภาพและราคา
   - แสดงสถานะ Available/Sold Out
   - กรองตาม Category, Dietary, Allergen

2. **Select Items & Customize / เลือกรายการและปรับแต่ง**
   - เลือกขนาด (S/M/L)
   - เพิ่ม/ลด Topping
   - ระบุระดับความเผ็ด
   - เพิ่มหมายเหตุพิเศษ

3. **Review Cart / ตรวจสอบตะกร้า**
   - แสดงรายการทั้งหมด
   - คำนวณราคารวม
   - ใส่ Voucher/Promo Code
   - ระบุ Special Request

4. **Submit Order / ส่งออเดอร์**
   - สร้าง Order Record
   - แยกออเดอร์ตาม Station (Bar, Hot, Cold)
   - กำหนด Priority (เด็ก, ผู้สูงอายุ)

5. **Send to Kitchen / ส่งเข้าครัว**
   - แสดงบน Kitchen Display System
   - จัดลำดับตาม FIFO + Priority
   - แจ้งเตือนพนักงานครัว

6. **Track & Serve / ติดตามและเสิร์ฟ**
   - อัปเดตสถานะ: Preparing ► Ready ► Served
   - แจ้งเตือนลูกค้าเมื่ออาหารพร้อม
   - บันทึกเวลาเสิร์ฟ

---

### 4. Kitchen Display System (KDS) Flow / Flow ระบบจอครัว

```
┌─────────────────┐
│  Receive Order  │
│  from POS       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Route to       │
│  Station        │
│  (Hot/Cold/Bar) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Display on     │
│  Kitchen Screen │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Chef Accepts   │
│  & Start Cook   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Mark Item      │
│  Ready          │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Partial│ │All Items │
│Ready │  │Ready     │
└──┬───┘  └──┬───────┘
   │         │
   │         ▼
   │    ┌─────────────────┐
   │    │  Notify Server  │
   │    │  to Pickup      │
   │    └────────┬────────┘
   │             │
   └──────┬──────┘
          ▼
┌─────────────────┐
│  Update Order   │
│  Status         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Receive Order / รับออเดอร์**
   - รับข้อมูลจาก POS, QR Order, Delivery Platform
   - แยกรายการตาม Station
   - กำหนดลำดับความสำคัญ

2. **Route to Station / จัดสายไปสถานี**
   - Hot Kitchen: อาหารปรุงร้อน
   - Cold Kitchen: สลัด, ของเย็น
   - Bar: เครื่องดื่ม
   - Dessert: ขนมหวาน

3. **Display on Screen / แสดงบนจอ**
   - แสดงรายการพร้อม Timer
   - เรียงตามเวลาที่รับออเดอร์
   - ไฮไลท์ออเดอร์ที่ใกล้เกินเวลา (สีเหลือง ► แดง)

4. **Chef Accepts / เชฟรับออเดอร์**
   - แตะเพื่อรับงาน
   - เริ่มจับเวลาทำอาหาร
   - อัปเดตสถานะ: Pending ► In Progress

5. **Mark Item Ready / เสร็จแล้ว**
   - แตะเมื่อเมนูเสร็จ
   - ตรวจสอบว่าครบทุก Item ใน Order หรือยัง
   - อัปเดตสถานะ: In Progress ► Ready

6. **Notify Server / แจ้งพนักงานเสิร์ฟ**
   - ส่ง Notification ไปยังพนักงานเสิร์ฟ
   - แสดงที่ Expo Station
   - บันทึกเวลาตั้งแต่สั่งจนเสร็จ

---

### 5. POS (Point of Sale) Flow / Flow ระบบ POS

```
┌─────────────────┐
│  Open Check /   │
│  Bill           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add Items      │
│  to Check       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply Discount │
│  / Promo        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Total + Tax    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Payment │
│  Method         │
└────────┬────────┘
         │
    ┌────┴─────────┬────────────┐
    │              │            │
    ▼              ▼            ▼
┌──────┐   ┌──────────┐  ┌──────────┐
│Cash  │   │Card/QR   │  │Split     │
│      │   │Payment   │  │Bill      │
└──┬───┘   └──┬───────┘  └──┬───────┘
   │          │             │
   └────┬─────┴─────────────┘
        │
        ▼
┌─────────────────┐
│  Print Receipt  │
│  / E-Receipt    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Close Check    │
│  & Free Table   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Open Check / เปิดบิล**
   - ผูกกับ Table Number หรือ Order Number
   - บันทึกพนักงานที่รับผิดชอบ
   - กำหนดประเภท: Dine-in / Takeaway

2. **Add Items / เพิ่มรายการ**
   - เพิ่มรายการจาก Order ที่สั่ง
   - เพิ่มรายการเพิ่มเติม (สั่งเพิ่ม)
   - แก้ไขรายการ (ยกเลิก, เปลี่ยน)

3. **Apply Discount / ใช้ส่วนลด**
   - ส่วนลดสมาชิก
   - Promo Code / Voucher
   - ส่วนลดพนักงาน (ต้องมีสิทธิ์)
   - Happy Hour Pricing

4. **Calculate Total / คำนวณยอด**
   - รวมราคาทุกรายการ
   - คำนวณ Service Charge (ถ้ามี)
   - คำนวณ VAT
   - หักส่วนลด

5. **Select Payment / เลือกวิธีชำระ**
   - เงินสด: คำนวณเงินทอน
   - บัตรเครดิต/เดบิต: เชื่อมต่อ Payment Terminal
   - QR Payment: PromptPay, TrueMoney
   - Split Bill: แบ่งจ่ายตามคน/รายการ

6. **Print Receipt & Close / พิมพ์ใบเสร็จและปิดบิล**
   - พิมพ์ใบเสร็จ / ส่ง E-Receipt
   - อัปเดต Table Status = Available
   - บันทึกยอดขายเข้า Daily Report

---

### 6. Inventory Management Flow / Flow จัดการสต็อกวัตถุดิบ

```
┌─────────────────┐
│  Stock Check    │
│  (Daily)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auto Deduct    │
│  from Orders    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Low Stock      │
│  Alert          │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Auto  │  │Manual    │
│PO    │  │PO        │
└──┬───┘  └──┬───────┘
   │         │
   └────┬────┘
        │
        ▼
┌─────────────────┐
│  Receive Goods  │
│  & QC Check     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Stock   │
│  Level          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Waste / Spoil  │
│  Tracking       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Stock Check / ตรวจนับสต็อก**
   - ตรวจนับวัตถุดิบประจำวัน
   - เปรียบเทียบกับ System Stock
   - บันทึกส่วนต่าง (Variance)

2. **Auto Deduct / หักสต็อกอัตโนมัติ**
   - หักวัตถุดิบตาม Recipe ของเมนูที่ขาย
   - คำนวณจาก BOM (Bill of Materials)
   - อัปเดต Real-time เมื่อออเดอร์เสร็จ

3. **Low Stock Alert / แจ้งเตือนสต็อกต่ำ**
   - เปรียบเทียบกับ Minimum Level
   - ส่งแจ้งเตือนไปยัง Manager
   - แสดงรายการที่ต้องสั่งซื้อ

4. **Purchase Order / สั่งซื้อ**
   - Auto PO: สั่งอัตโนมัติเมื่อถึง Reorder Point
   - Manual PO: สั่งเองโดย Manager
   - เลือก Supplier ที่เหมาะสม

5. **Receive Goods / รับสินค้า**
   - ตรวจสอบจำนวน/คุณภาพ
   - บันทึกวันหมดอายุ (FIFO)
   - อัปเดต Stock Level

6. **Waste Tracking / ติดตามของเสีย**
   - บันทึกวัตถุดิบหมดอายุ
   - บันทึกของเสียจากการปรุง
   - วิเคราะห์ Waste Percentage

---

### 7. Menu Management Flow / Flow จัดการเมนู

```
┌─────────────────┐
│  Create / Edit  │
│  Menu Item      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Recipe     │
│  & Ingredients  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Pricing    │
│  & Cost         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Upload Photo   │
│  & Description  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Category   │
│  & Tags         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Publish to     │
│  Active Menu    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Sync to All    │
│  Channels       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create/Edit Menu Item / สร้าง/แก้ไขเมนู**
   - ตั้งชื่อเมนู (ไทย/อังกฤษ)
   - ระบุ Portion Size
   - กำหนด Availability (วัน/เวลา)

2. **Set Recipe / ตั้งค่าสูตร**
   - ระบุวัตถุดิบและปริมาณ
   - สร้าง BOM สำหรับหักสต็อก
   - คำนวณ Food Cost

3. **Set Pricing / ตั้งราคา**
   - กำหนดราคาขาย
   - คำนวณ Gross Margin
   - ตั้งราคาพิเศษ (Happy Hour, Promotion)

4. **Upload Photo & Description / อัปโหลดรูปและรายละเอียด**
   - อัปโหลดรูปเมนู
   - เขียนรายละเอียดอาหาร
   - ระบุ Allergen Information

5. **Set Category & Tags / จัดหมวดหมู่**
   - กำหนด Category (อาหารจานเดียว, กับข้าว, เครื่องดื่ม)
   - เพิ่ม Tags (Vegetarian, Spicy, Best Seller)
   - จัดลำดับการแสดงผล

6. **Publish & Sync / เผยแพร่และ Sync**
   - เผยแพร่ไปยัง POS, QR Menu, Website
   - Sync ไปยัง Delivery Platforms (Grab, LINE MAN)
   - อัปเดตทุก Channel พร้อมกัน

---

### 8. Analytics & Reporting Flow / Flow วิเคราะห์ข้อมูล

```
┌─────────────────┐
│  Collect Data   │
│  (POS/Orders)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Process &      │
│  Aggregate      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Reports        │
└────────┬────────┘
         │
    ┌────┴─────────┬────────────┐
    │              │            │
    ▼              ▼            ▼
┌──────┐   ┌──────────┐  ┌──────────┐
│Sales │   │Inventory │  │Staff     │
│Report│   │Report    │  │Report    │
└──┬───┘   └──┬───────┘  └──┬───────┘
   │          │             │
   └────┬─────┴─────────────┘
        │
        ▼
┌─────────────────┐
│  Dashboard      │
│  Visualization  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Insights &     │
│  Recommendations│
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Collect Data / เก็บข้อมูล**
   - รวบรวมข้อมูลยอดขายจาก POS
   - เก็บข้อมูลออเดอร์และเมนูยอดนิยม
   - บันทึก Peak Hours, Average Spend

2. **Process & Aggregate / ประมวลผล**
   - คำนวณ Daily/Weekly/Monthly Summary
   - วิเคราะห์ Trend และ Pattern
   - เปรียบเทียบกับ Historical Data

3. **Generate Reports / สร้างรายงาน**
   - Sales Report: ยอดขายรายวัน/เดือน/ปี
   - Inventory Report: สต็อกคงเหลือ, ของเสีย
   - Staff Report: ยอดขายต่อพนักงาน

4. **Dashboard / แดชบอร์ด**
   - แสดงข้อมูลแบบ Real-time
   - กราฟยอดขาย, จำนวนลูกค้า
   - เปรียบเทียบสาขา (ถ้ามี)

5. **Insights & Recommendations / ข้อเสนอแนะ**
   - เมนูที่ควรโปรโมท
   - ช่วงเวลาที่ควรเพิ่ม/ลดพนักงาน
   - วัตถุดิบที่มี Waste สูง

---

## 📝 Notes / หมายเหตุ

### Error Handling / การจัดการข้อผิดพลาด

- ทุก Flow ต้องมี Error Handling ครอบคลุม
- POS ต้องทำงานได้แม้ Internet ขาด (Offline Mode)
- ใช้ Transaction สำหรับการชำระเงินทุกครั้ง
- Retry Mechanism สำหรับ Payment Gateway

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- ใช้ Cache สำหรับ Menu Data
- Queue System สำหรับ Kitchen Orders
- Real-time Update ผ่าน WebSocket
- Optimize สำหรับ Peak Hours

### Security Considerations / ข้อควรพิจารณาด้านความปลอดภัย

- PCI DSS Compliance สำหรับการรับบัตรเครดิต
- Staff Authentication ด้วย PIN/Fingerprint
- Audit Log ทุกการแก้ไข Order/Payment
- Role-based Access Control (Manager, Chef, Server, Cashier)

### Integration Points / จุดเชื่อมต่อ

- Payment Gateway: PromptPay, Credit Card Terminal
- Delivery Platforms: Grab, LINE MAN, Foodpanda
- Accounting Software: สำหรับปิดบัญชี
- Loyalty/CRM System: สะสมแต้มลูกค้า

---

**Last Updated:** February 24, 2026
