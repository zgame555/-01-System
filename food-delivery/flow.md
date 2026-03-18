# Food Delivery System Flow / Flow ระบบสั่งอาหารออนไลน์

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบสั่งอาหารออนไลน์ (Food Delivery System) ครอบคลุมกระบวนการสำคัญตั้งแต่การ Onboard ร้านอาหาร การค้นหาและเลือกเมนู การสั่งอาหาร การจัดสรร Rider การติดตามแบบ Real-time การจัดส่ง การชำระเงินและการ Settlement การให้คะแนนและรีวิว การคืนเงินและข้อพิพาท และระบบโปรโมชัน

> **หมายเหตุ:** ระบบ Food Delivery ต้องรองรับ Peak Hour Traffic (เที่ยง/เย็น) ที่สูงกว่าเวลาปกติ 5-10 เท่า และต้องมี Location Services ที่แม่นยำสำหรับการจัดส่ง

---

## 🔄 Core Flows / Flow หลัก

### 1. Restaurant Onboarding Flow / Flow การลงทะเบียนร้านอาหาร

```
┌─────────────────┐
│  Restaurant     │
│  Registration   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Business Info  │
│  - Shop Name    │
│  - Owner Name   │
│  - Phone / Email│
│  - Tax ID       │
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
│  Upload         │
│  Documents      │
│  - Business Reg │
│  - Food License │
│  - Bank Account │
│  - Shop Photos  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Menu Setup     │
│  - Categories   │
│  - Menu Items   │
│  - Prices       │
│  - Photos       │
│  - Options /    │
│    Add-ons      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Delivery   │
│  Area Coverage  │
│  - Max Radius   │
│  - Zone Mapping │
│  - Operating    │
│    Hours        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Commission     │
│  Rate Agreement │
│  - Platform Fee │
│  - Tier Setup   │
│  - Payout Cycle │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verification   │
│  Review         │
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
   │         └──► Request Corrections
   │
   ▼
┌─────────────────┐
│  Activate       │
│  Restaurant     │
│  - Status: Live │
│  - Tablet Setup │
│  - Training     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Go Live!       │
│  Visible to     │
│  Customers      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Restaurant Registration / การลงทะเบียนร้านอาหาร**
   - เจ้าของร้านกรอกข้อมูลพื้นฐาน: ชื่อร้าน, ชื่อเจ้าของ, เบอร์โทร, อีเมล
   - ระบุประเภทร้านอาหาร (ไทย, จีน, ญี่ปุ่น, Fast Food ฯลฯ)
   - ระบุเลขทะเบียนพาณิชย์ / Tax ID
   - ระบุที่อยู่ร้านพร้อม GPS Pin

2. **Document Upload / การอัปโหลดเอกสาร**
   - ใบทะเบียนพาณิชย์ / หนังสือรับรองบริษัท
   - ใบอนุญาตจำหน่ายอาหาร (อย.)
   - สำเนาบัญชีธนาคารสำหรับรับเงิน
   - รูปถ่ายร้าน (หน้าร้าน, ครัว, บรรยากาศภายใน)

3. **Menu Setup / การตั้งค่าเมนู**
   - สร้าง Category (อาหารจานหลัก, ของทานเล่น, เครื่องดื่ม ฯลฯ)
   - เพิ่มรายการอาหารพร้อมราคา, คำอธิบาย, รูปภาพ
   - ตั้งค่า Options/Add-ons (ระดับความเผ็ด, เพิ่มไข่ดาว, ไม่ใส่ผัก ฯลฯ)
   - กำหนดเมนูที่มีสต็อกจำกัด (Mark as Sold Out ได้)

4. **Area Coverage / การตั้งค่าพื้นที่ให้บริการ**
   - กำหนดรัศมีจัดส่งสูงสุด (เช่น 5 กม., 10 กม.)
   - Mapping กับ Zone/District ที่ Platform กำหนด
   - ตั้งเวลาเปิด-ปิดร้าน (แยกตามวัน, มีช่วงพักกลางวันได้)
   - กำหนดเวลาเตรียมอาหารเฉลี่ย (Avg. Prep Time)

5. **Commission Rate Agreement / การตกลงค่าคอมมิชชัน**
   - Platform Fee อัตรามาตรฐาน (เช่น 25-35% ของยอดขาย)
   - Tier-based Commission (ยอดขายสูง → ค่า Commission ลด)
   - รอบการจ่ายเงิน (รายวัน/รายสัปดาห์)
   - ค่าธรรมเนียมเพิ่มเติม (Marketing Fee, Featured Listing ฯลฯ)

6. **Verification & Go Live / การตรวจสอบและเปิดร้าน**
   - ตรวจสอบเอกสารอัตโนมัติ (OCR + Rule-based) + Manual Review
   - ตรวจสอบคุณภาพรูปภาพเมนู
   - ติดตั้ง Tablet/App สำหรับรับออร์เดอร์
   - อบรมการใช้งานระบบ
   - เปิดร้านบน Platform ให้ลูกค้าเห็นและสั่งได้

---

### 2. Customer Browsing Flow / Flow การค้นหาและเลือกร้านอาหาร

```
┌─────────────────┐
│  Customer       │
│  Opens App      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Location       │
│  Detection      │
│  - GPS Auto     │
│  - Manual Input │
│  - Saved Address│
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
   │         └──► Prompt Manual Address
   │
   ▼
┌─────────────────┐
│  Load Nearby    │
│  Restaurants    │
│  - Within Radius│
│  - Open Now     │
│  - Sort by      │
│    Relevance    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Search &       │
│  Filter         │
│  - Keyword      │
│  - Cuisine Type │
│  - Price Range  │
│  - Rating       │
│  - Delivery Fee │
│  - Delivery Time│
│  - Promo / Free │
│    Delivery     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Restaurant     │
│  Listing        │
│  - Name / Photo │
│  - Rating       │
│  - Est. Time    │
│  - Delivery Fee │
│  - Promo Badge  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select         │
│  Restaurant     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Menu Browsing  │
│  - Categories   │
│  - Item Details │
│  - Photos       │
│  - Reviews      │
│  - Customization│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add to Cart    │
│  - Select Qty   │
│  - Choose Option│
│  - Special Note │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Location Detection / การตรวจจับตำแหน่ง**
   - เมื่อลูกค้าเปิดแอป ระบบขอสิทธิ์เข้าถึง GPS
   - ตรวจจับตำแหน่งอัตโนมัติผ่าน GPS / Wi-Fi / Cell Tower
   - ถ้าตรวจจับไม่ได้ → ให้ลูกค้ากรอกที่อยู่ด้วยตนเอง หรือเลือกจากที่อยู่ที่บันทึกไว้
   - แปลงที่อยู่เป็น Coordinates (Geocoding) ด้วย Google Maps / Mapbox API
   - Reverse Geocoding เพื่อแสดงชื่อถนน/ย่านให้ลูกค้าเห็น

2. **Load Nearby Restaurants / โหลดร้านใกล้เคียง**
   - Query ร้านอาหารที่อยู่ภายในรัศมีจัดส่ง (Geospatial Query)
   - กรองเฉพาะร้านที่เปิดอยู่ ณ เวลาปัจจุบัน
   - เรียงตาม Relevance Score (ระยะทาง + Rating + Popularity + Promotion + Personalization)
   - แสดง Estimated Delivery Time ตาม Prep Time + Distance + Rider Availability

3. **Search & Filter / การค้นหาและกรอง**
   - ค้นหาด้วยคำสำคัญ (ชื่อร้าน, ชื่ออาหาร, ประเภทอาหาร)
   - กรองตามประเภทอาหาร (ไทย, ญี่ปุ่น, อิตาเลียน, Healthy ฯลฯ)
   - กรองตามช่วงราคา, คะแนนรีวิว, ค่าจัดส่ง, เวลาจัดส่ง
   - กรองร้านที่มีโปรโมชัน / Free Delivery
   - ใช้ Elasticsearch สำหรับ Full-text Search + Fuzzy Matching

4. **Menu Browsing / การเลือกเมนู**
   - แสดงเมนูแบ่งตาม Category พร้อมรูปภาพ
   - แสดงรายละเอียด: ชื่อ, ราคา, คำอธิบาย, รูป, คะแนน, จำนวนรีวิว
   - Customization: เลือก Options / Add-ons / ระดับความเผ็ด ฯลฯ
   - เพิ่มหมายเหตุพิเศษ (เช่น "ไม่ใส่ผักชี", "แพ้ถั่ว")

5. **Add to Cart / เพิ่มลงตะกร้า**
   - เลือกจำนวน, Options, Add-ons
   - ระบบคำนวณราคารวม (ราคาอาหาร + Options)
   - สามารถเพิ่มรายการอื่นจากร้านเดียวกัน
   - ถ้าเพิ่มจากร้านอื่น → แจ้งเตือนว่าจะล้างตะกร้าจากร้านก่อน (Single-restaurant Cart)
   - แสดง Mini Cart สรุปรายการและยอดรวม

---

### 3. Order Placement Flow / Flow การสั่งซื้อ

```
┌─────────────────┐
│  Cart Review    │
│  - Item List    │
│  - Subtotal     │
│  - Edit Qty     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply Promo    │
│  Code / Voucher │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Show Error
   │              (Expired / Min Order
   │               Not Met / Used)
   ▼
┌─────────────────┐
│  Calculate      │
│  Order Total    │
│  - Subtotal     │
│  - Discount     │
│  - Delivery Fee │
│  - Platform Fee │
│  - Tax          │
│  = Grand Total  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select / Confirm│
│  Delivery Address│
│  - Saved Address │
│  - New Address   │
│  - Pin on Map    │
│  - Add Note      │
│    (Gate Code)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Payment │
│  Method         │
│  - Credit/Debit │
│  - E-Wallet     │
│  - Bank Transfer│
│  - Cash on      │
│    Delivery     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Place Order    │
│  Confirmation   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Payment│ │Payment│
│Success│ │Failed │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Retry / Change Method
   │
   ▼
┌─────────────────┐
│  Order Created  │
│  - Order ID     │
│  - Status:      │
│    PENDING      │
│  - Send to      │
│    Restaurant   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Order          │
│  Confirmation   │
│  - Push Notif   │
│  - In-App       │
│  - Email/SMS    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Cart Review / ตรวจสอบตะกร้า**
   - แสดงรายการอาหารทั้งหมด พร้อมราคาแต่ละรายการ
   - ลูกค้าสามารถเพิ่ม/ลดจำนวน หรือลบรายการ
   - แสดง Subtotal (ยอดรวมก่อนค่าจัดส่งและส่วนลด)
   - ตรวจสอบ Minimum Order Amount ของร้าน

2. **Apply Promo Code / ใช้โค้ดโปรโมชัน**
   - ลูกค้าใส่โค้ดโปรโมชัน หรือเลือกจาก Voucher ที่มี
   - ตรวจสอบ: โค้ดหมดอายุหรือไม่, ยอดขั้นต่ำถึงหรือไม่, ใช้ไปแล้วหรือยัง
   - ตรวจสอบเงื่อนไขเพิ่ม: ร้านนี้ร่วมรายการหรือไม่, จำนวนครั้งที่ใช้ได้
   - คำนวณส่วนลด: ลด % หรือ ลดเป็นจำนวนเงิน (มี Cap สูงสุด)

3. **Calculate Order Total / คำนวณยอดรวม**
   - **Subtotal:** ราคาอาหารรวมทั้งหมด
   - **Discount:** ส่วนลดจาก Promo Code
   - **Delivery Fee:** คำนวณจากระยะทาง + Surge Pricing (ช่วง Peak / ฝนตก)
   - **Platform Fee:** ค่าบริการ Platform (Small Order Fee ถ้ายอดต่ำ)
   - **Tax:** ภาษี (ถ้ามี)
   - **Grand Total:** ยอดรวมสุทธิที่ลูกค้าต้องจ่าย

4. **Select Delivery Address / เลือกที่อยู่จัดส่ง**
   - เลือกจากที่อยู่ที่บันทึกไว้ (บ้าน, ที่ทำงาน, อื่นๆ)
   - เพิ่มที่อยู่ใหม่ด้วย Pin on Map หรือพิมพ์ที่อยู่
   - เพิ่มหมายเหตุ: รหัสประตู, ชั้นที่, จุดนัดรับ, หมุดบนแผนที่
   - ตรวจสอบว่าที่อยู่อยู่ในรัศมีจัดส่งของร้าน

5. **Select Payment Method / เลือกวิธีชำระเงิน**
   - บัตรเครดิต/เดบิต (Tokenized, ไม่เก็บเลขบัตรจริง)
   - E-Wallet (TrueMoney, LINE Pay, PromptPay ฯลฯ)
   - Mobile Banking
   - เงินสด (Cash on Delivery - COD)

6. **Place Order & Confirmation / สั่งซื้อและยืนยัน**
   - ชำระเงินผ่าน Payment Gateway (สำหรับ Online Payment)
   - ถ้าชำระสำเร็จ → สร้าง Order Record, Status = PENDING
   - ส่ง Order ไปยังร้านอาหารผ่าน Real-time Channel (WebSocket/Push)
   - ส่ง Notification ยืนยันให้ลูกค้า (Push + In-App + Email)
   - เริ่มนับเวลา Order Timeout (ร้านต้องตอบรับภายใน X นาที)

---

### 4. Restaurant Order Management Flow / Flow การจัดการออร์เดอร์โดยร้านอาหาร

```
┌─────────────────┐
│  Receive Order  │
│  Notification   │
│  (Real-time)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review Order   │
│  Details        │
│  - Items        │
│  - Special Note │
│  - Customer Info│
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Accept│  │Reject│
└──┬───┘  └──┬───┘
   │         │
   │         ▼
   │    ┌─────────────────┐
   │    │  Select Reject  │
   │    │  Reason         │
   │    │  - Out of Stock │
   │    │  - Too Busy     │
   │    │  - Closing Soon │
   │    └────────┬────────┘
   │             │
   │             └──► Notify Customer
   │                  (Auto-refund)
   ▼
┌─────────────────┐
│  Set Estimated  │
│  Prep Time      │
│  - 15 / 20 / 30│
│    / 45 min     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Status:        │
│  PREPARING      │
│  (Start Cooking)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Progress│
│  (Optional)     │
│  - 50% Done     │
│  - Almost Ready │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Status:        │
│  READY FOR      │
│  PICKUP         │
│  (Ring Bell)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify Rider   │
│  to Pick Up     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Receive Order / รับออร์เดอร์**
   - ออร์เดอร์แสดงบน Tablet/App ร้านอาหารแบบ Real-time
   - เสียงแจ้งเตือนเมื่อมีออร์เดอร์ใหม่ (Auto-play Sound)
   - แสดงรายละเอียด: รายการอาหาร, จำนวน, Options, หมายเหตุพิเศษ
   - แสดงข้อมูลลูกค้า: ชื่อ, ที่อยู่จัดส่ง (สำหรับประเมินระยะทาง)

2. **Accept / Reject Order / ยอมรับ หรือ ปฏิเสธออร์เดอร์**
   - ร้านต้องตอบรับภายใน 5 นาที (Configurable Timeout)
   - ถ้าไม่ตอบภายในเวลา → Auto-reject + แจ้งลูกค้า
   - ถ้าปฏิเสธ → ต้องเลือกเหตุผล (วัตถุดิบหมด, ร้านยุ่งมาก, ใกล้ปิดร้าน)
   - ระบบ Auto-refund ให้ลูกค้าทันทีเมื่อร้านปฏิเสธ
   - ถ้า Reject Rate สูงเกินไป → แจ้งเตือน/ลดอันดับร้าน

3. **Set Estimated Prep Time / ตั้งเวลาเตรียมอาหาร**
   - ร้านเลือกเวลาเตรียม: 15 / 20 / 30 / 45 นาที (หรือกำหนดเอง)
   - ระบบใช้ข้อมูลนี้คำนวณ ETA และจัดสรร Rider
   - ถ้า Prep Time นาน → Rider จะถูก Assign ช้าลง (ไม่ให้ Rider รอนาน)

4. **Preparing / กำลังเตรียมอาหาร**
   - สถานะเปลี่ยนเป็น PREPARING
   - ลูกค้าเห็นสถานะ "ร้านกำลังเตรียมอาหาร" แบบ Real-time
   - ร้านสามารถอัปเดต Progress ได้ (Optional)
   - ระบบเริ่มค้นหา Rider ตาม Prep Time (ให้ Rider มาถึงพอดีกับอาหารเสร็จ)

5. **Ready for Pickup / อาหารพร้อมรับ**
   - ร้านกดปุ่ม "อาหารพร้อม" เมื่อเตรียมเสร็จ
   - สถานะเปลี่ยนเป็น READY_FOR_PICKUP
   - แจ้ง Rider ให้มารับอาหาร (ถ้า Rider มาถึงร้านแล้ว → ให้รับอาหารทันที)
   - เริ่มนับเวลารอ Rider (ถ้า Rider ไม่มาภายใน X นาที → Escalate)

---

### 5. Rider Assignment Flow / Flow การจัดสรร Rider

```
┌─────────────────┐
│  Order Accepted │
│  by Restaurant  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Optimal Pickup │
│  Time           │
│  (Based on Prep │
│   Time)         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Find Available │
│  Riders         │
│  - Online       │
│  - Not on Trip  │
│  - In Zone      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Proximity      │
│  Matching       │
│  - Distance to  │
│    Restaurant   │
│  - Rider Rating │
│  - Accept Rate  │
│  - Vehicle Type │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Offer     │
│  to Best Rider  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Accept│  │Decline│
└──┬───┘  └──┬───┘
   │         │
   │         ▼
   │    ┌─────────────────┐
   │    │  Offer to Next  │
   │    │  Best Rider     │
   │    └────────┬────────┘
   │             │
   │        (Repeat until │
   │         accepted or  │
   │         max retries) │
   │             │
   │    ┌────────┴────────┐
   │    │  No Rider Found │
   │    │  → Expand Radius│
   │    │  → Increase Pay │
   │    │  → Notify Ops   │
   │    └─────────────────┘
   │
   ▼
┌─────────────────┐
│  Rider Assigned │
│  - Rider Info   │
│  - ETA to       │
│    Restaurant   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Batch    │
│  Orders         │
│  - Same Route?  │
│  - Same Area?   │
│  - Stack Orders │
│    (Max 2-3)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify         │
│  Customer &     │
│  Restaurant     │
│  (Rider Details)│
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Calculate Optimal Pickup Time / คำนวณเวลารับอาหารที่เหมาะสม**
   - ใช้ Prep Time จากร้านเป็นตัวตั้ง
   - ถ้า Prep Time = 20 นาที → หา Rider ที่อยู่ห่างร้าน ~15 นาที (มาถึงพอดี)
   - หลีกเลี่ยงให้ Rider รอที่ร้านนาน (ลดต้นทุน, เพิ่ม Rider Satisfaction)

2. **Find Available Riders / ค้นหา Rider ว่าง**
   - Query Rider ที่สถานะ Online, ไม่อยู่ระหว่างจัดส่ง (หรือใกล้ส่งเสร็จ)
   - กรอง Rider ที่อยู่ใน Zone/Area เดียวกับร้าน
   - ใช้ Geospatial Index (Redis GEO / PostGIS) สำหรับ Query ตำแหน่ง

3. **Proximity Matching / จับคู่ตามระยะทาง**
   - คำนวณ Score จาก: ระยะทางถึงร้าน (Weight สูงสุด), Rating, Accept Rate, ประเภทรถ
   - จัดลำดับ Rider ตาม Score (สูง → ต่ำ)
   - พิจารณาประเภทรถ: มอเตอร์ไซค์ (เร็ว), รถยนต์ (ออร์เดอร์ใหญ่)
   - Incentive Boost: Rider ที่อยู่ในพื้นที่ที่ต้องการ Rider → ได้ค่าส่งเพิ่ม

4. **Accept / Decline / ยอมรับ หรือ ปฏิเสธ**
   - ส่ง Offer ให้ Rider อันดับ 1 → รอ 30 วินาที
   - ถ้า Decline หรือไม่ตอบ → ส่งให้ Rider อันดับ 2 (ซ้ำได้สูงสุด 5 รอบ)
   - ถ้าไม่มี Rider รับ → ขยายรัศมีค้นหา, เพิ่มค่าตอบแทน (Surge Bonus)
   - ถ้ายังไม่มี → แจ้ง Operations Team ให้จัดการ Manual

5. **Batch Orders / รวมออร์เดอร์**
   - ถ้ามีออร์เดอร์จากร้านเดียวกัน หรือร้านใกล้กัน ไปทิศทางเดียว → Stack ได้
   - Rider 1 คน ถือได้สูงสุด 2-3 ออร์เดอร์พร้อมกัน
   - ระบบคำนวณ Route Optimization ให้ Rider ส่งตามลำดับที่เหมาะสม
   - แจ้งลูกค้าว่า Rider กำลังส่งหลายออร์เดอร์ (อาจเพิ่มเวลาเล็กน้อย)

6. **Reassign / การจัดสรรใหม่**
   - ถ้า Rider ยกเลิกหลัง Accept → ระบบหา Rider ใหม่ทันที
   - ถ้า Rider ไม่เคลื่อนที่นาน → แจ้งเตือน Rider, ถ้าไม่ตอบ → Reassign
   - ถ้า Rider ประสบอุบัติเหตุ → Ops Team จัดการ Reassign + ช่วยเหลือ Rider

---

### 6. Real-time Tracking Flow / Flow การติดตามแบบเรียลไทม์

```
┌─────────────────┐
│  Rider GPS      │
│  Streaming      │
│  (Every 3-5s)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Location       │
│  Processing     │
│  - Validate GPS │
│  - Filter Noise │
│  - Snap to Road │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Rider   │
│  Position       │
│  (Redis GEO)    │
└────────┬────────┘
         │
    ┌────┴─────────────┐
    │                  │
    ▼                  ▼
┌──────────┐   ┌──────────┐
│ ETA      │   │ Order    │
│ Calculation│ │ Status   │
│ - Distance│  │ Update   │
│ - Traffic │  │ Engine   │
│ - History │  └────┬─────┘
└────┬─────┘        │
     │              ▼
     │    ┌─────────────────┐
     │    │  Status Events  │
     │    │  - RIDER_ASSIGNED│
     │    │  - HEADING_TO   │
     │    │    RESTAURANT   │
     │    │  - ARRIVED_REST │
     │    │  - PICKED_UP    │
     │    │  - HEADING_TO   │
     │    │    CUSTOMER     │
     │    │  - ARRIVING     │
     │    │  - DELIVERED    │
     │    └────────┬────────┘
     │             │
     └──────┬──────┘
            │
            ▼
┌─────────────────┐
│  Push to Client │
│  via WebSocket  │
│  - Live Map     │
│  - ETA Update   │
│  - Status Badge │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Push           │
│  Notifications  │
│  - Key Milestones│
│  - ETA Changes  │
│  - Delay Alerts │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Rider GPS Streaming / การส่งตำแหน่ง Rider**
   - Rider App ส่งตำแหน่ง GPS ทุก 3-5 วินาที (ปรับตาม Battery Level)
   - ใช้ GPS + Accelerometer + Gyroscope สำหรับ Dead Reckoning (เมื่อ GPS อ่อน)
   - Batch Upload เมื่อ Network ไม่เสถียร → ส่งย้อนหลังเมื่อ Reconnect
   - บันทึก Location History สำหรับ Audit Trail

2. **Location Processing / การประมวลผลตำแหน่ง**
   - Validate: ตรวจสอบ GPS Accuracy, Filter จุดที่ผิดปกติ (กระโดด)
   - Kalman Filter: ลด Noise จาก GPS Signal
   - Map Matching / Snap to Road: จัดตำแหน่งให้อยู่บนถนนจริง
   - อัปเดตตำแหน่ง Rider ใน Redis GEO (Low-latency Read/Write)

3. **ETA Calculation / คำนวณเวลาถึง**
   - ใช้ Distance + Real-time Traffic Data
   - Machine Learning Model: เรียนรู้จาก Historical Data (เส้นทาง, เวลา, สภาพอากาศ)
   - อัปเดต ETA ทุกครั้งที่ Rider เปลี่ยนตำแหน่ง
   - แจ้งลูกค้าเมื่อ ETA เปลี่ยนแปลงมากกว่า 5 นาที

4. **Order Status Updates / อัปเดตสถานะออร์เดอร์**
   - Status Flow: `RIDER_ASSIGNED` → `HEADING_TO_RESTAURANT` → `ARRIVED_AT_RESTAURANT` → `PICKED_UP` → `HEADING_TO_CUSTOMER` → `ARRIVING` → `DELIVERED`
   - บาง Status เปลี่ยนอัตโนมัติ (Geofencing: เข้าใกล้ร้าน → ARRIVED_AT_RESTAURANT)
   - บาง Status ต้อง Rider กด Manual (PICKED_UP, DELIVERED)
   - ทุก Status Change → Emit Event ผ่าน WebSocket + Push Notification

5. **Live Map & Push Notifications / แผนที่และการแจ้งเตือน**
   - แสดงตำแหน่ง Rider บนแผนที่ Real-time (WebSocket → Client Map SDK)
   - แสดงเส้นทาง Rider → ร้าน → ลูกค้า
   - Push Notification เฉพาะ Key Milestones: Rider รับอาหาร, กำลังมาหา, ใกล้ถึง
   - แจ้งเตือนเมื่อมีความล่าช้า (Delay > 10 นาทีจาก ETA เดิม)

---

### 7. Delivery Flow / Flow การจัดส่ง

```
┌─────────────────┐
│  Rider Arrives  │
│  at Restaurant  │
│  (Geofence      │
│   Trigger)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify Order   │
│  - Check Items  │
│  - Check Qty    │
│  - Check Sealed │
│    Packaging    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Pick Up Order  │
│  - Confirm in   │
│    App          │
│  - Show Order # │
│    to Staff     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Navigate to    │
│  Customer       │
│  - GPS Route    │
│  - Turn-by-Turn │
│  - Traffic Aware│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Arrive at      │
│  Customer       │
│  Location       │
│  (Geofence)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Contact        │
│  Customer       │
│  - Call / Chat  │
│  - "I'm here"  │
│    Notification │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Hand  │  │Customer  │
│Over  │  │Not       │
│      │  │Available │
└──┬───┘  └──┬───────┘
   │         │
   │         ▼
   │    ┌─────────────────┐
   │    │  Wait Timer     │
   │    │  (5-10 min)     │
   │    │  → Call Again   │
   │    │  → Contact      │
   │    │    Support      │
   │    └────────┬────────┘
   │             │
   │             └──► Mark as
   │                  Undeliverable
   ▼
┌─────────────────┐
│  Confirm        │
│  Delivery       │
│  - Customer Sign│
│  - Take Photo   │
│    (Proof)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Delivery       │
│  Complete!      │
│  - Status:      │
│    DELIVERED    │
│  - Trigger      │
│    Rating Flow  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Rider Arrives at Restaurant / Rider ถึงร้านอาหาร**
   - Geofence Trigger: เมื่อ Rider เข้าใกล้ร้าน (รัศมี ~100 เมตร) → Auto-update Status
   - Rider แสดง Order Number ให้พนักงานร้าน
   - ตรวจสอบรายการ: จำนวนถุง, รายการอาหารตรงกับออร์เดอร์
   - ตรวจสอบบรรจุภัณฑ์: ผนึกเรียบร้อย, ไม่รั่วซึม

2. **Pick Up Order / รับอาหาร**
   - Rider กดยืนยัน "รับอาหารแล้ว" ในแอป
   - สถานะเปลี่ยนเป็น PICKED_UP → แจ้งลูกค้าทันที
   - ระบบคำนวณ ETA ใหม่จากร้านไปยังจุดส่ง
   - ถ้า Rider รอนานเกิน (อาหารยังไม่เสร็จ) → บันทึก Wait Time

3. **Navigate to Customer / นำทางไปหาลูกค้า**
   - เปิด Navigation ในแอป (Google Maps / Mapbox)
   - Turn-by-turn Navigation พร้อม Voice Guide
   - Traffic-aware Route: เลือกเส้นทางที่เร็วที่สุดตามสภาพจราจร
   - ถ้า Rider เลือกเส้นทางอื่น → ระบบ Recalculate ETA

4. **Arrive & Hand Over / ถึงจุดหมายและส่งมอบ**
   - Geofence: เมื่อ Rider ใกล้ถึง → แจ้งลูกค้า "Rider ใกล้ถึงแล้ว"
   - Rider โทร/แชทหาลูกค้า หรือกด "ฉันถึงแล้ว"
   - ลูกค้ามารับอาหาร → Rider ส่งมอบ
   - ถ้าลูกค้าไม่ตอบ → รอ 5-10 นาที, โทรซ้ำ, ติดต่อ Support

5. **Confirm Delivery / ยืนยันการจัดส่ง**
   - Rider กดยืนยัน "ส่งมอบแล้ว" + ถ่ายรูปหลักฐาน (Photo Proof)
   - Photo Proof: ถ่ายรูปอาหารที่วางไว้ที่หน้าบ้าน (สำหรับ Contactless Delivery)
   - สถานะเปลี่ยนเป็น DELIVERED → แจ้งลูกค้า
   - Trigger Rating Flow → ขอให้ลูกค้าให้คะแนนและรีวิว
   - สำหรับ COD: Rider เก็บเงินสดแล้วบันทึกในระบบ

---

### 8. Payment & Settlement Flow / Flow การชำระเงินและการ Settlement

```
┌─────────────────┐
│  Customer       │
│  Payment        │
│  (Order Total)  │
└────────┬────────┘
         │
    ┌────┴────────────────┐
    │                     │
    ▼                     ▼
┌──────────┐      ┌──────────┐
│ Online   │      │ Cash on  │
│ Payment  │      │ Delivery │
│ (Card /  │      │ (COD)    │
│  Wallet) │      └────┬─────┘
└────┬─────┘           │
     │                 ▼
     │          ┌──────────────┐
     │          │ Rider Collects│
     │          │ Cash from    │
     │          │ Customer     │
     │          └──────┬───────┘
     │                 │
     └────────┬────────┘
              │
              ▼
┌─────────────────┐
│  Revenue        │
│  Breakdown      │
│  ┌────────────┐ │
│  │Order Total │ │
│  │= Subtotal  │ │
│  │+ Delivery  │ │
│  │+ Platform  │ │
│  │- Discount  │ │
│  └────────────┘ │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Split Payment  │
│  ┌────────────┐ │
│  │Restaurant: │ │
│  │ Subtotal   │ │
│  │ - Commission│ │
│  │ = Payout   │ │
│  ├────────────┤ │
│  │Platform:   │ │
│  │ Commission │ │
│  │ + Platform │ │
│  │   Fee      │ │
│  ├────────────┤ │
│  │Rider:      │ │
│  │ Base Pay   │ │
│  │ + Distance │ │
│  │ + Surge    │ │
│  │ + Tips     │ │
│  └────────────┘ │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Restaurant     │
│  Payout         │
│  - Daily /      │
│    Weekly       │
│  - Bank Transfer│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Rider Payment  │
│  - Per Delivery │
│    Earnings     │
│  - Daily Payout │
│  - Weekly Bonus │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Settlement     │
│  Complete       │
│  - Reconciliation│
│  - Tax Report   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Customer Payment / การชำระเงินของลูกค้า**
   - **Online Payment:** ชำระผ่าน Payment Gateway (ตัดเงินทันทีเมื่อสั่ง) → Hold ไว้ใน Escrow
   - **COD (Cash on Delivery):** Rider เก็บเงินสดจากลูกค้า ณ จุดส่ง
   - ทุก Transaction มี Idempotency Key ป้องกันการตัดเงินซ้ำ
   - ระบบ Hold เงินไว้จนกว่า Order จะ Complete (ไม่โอนให้ร้านทันที)

2. **Revenue Breakdown / การแจกแจงรายได้**
   - **Order Total** = Subtotal (ราคาอาหาร) + Delivery Fee + Platform Fee - Discount
   - ส่วนลดจาก Platform Promo → Platform รับภาระ
   - ส่วนลดจาก Restaurant Promo → ร้านรับภาระ
   - Delivery Fee อาจมี Surge Pricing ช่วง Peak Hour / ฝนตก

3. **Split Payment / การแบ่งเงิน**
   - **Restaurant:** Subtotal - Commission (25-35%) = Restaurant Payout
   - **Platform:** Commission + Platform Fee + Delivery Fee Margin
   - **Rider:** Base Pay + Distance Bonus + Surge Bonus + Tips
   - ทุกรายการถูกบันทึกใน Ledger สำหรับ Audit Trail

4. **Restaurant Payout / การจ่ายเงินให้ร้าน**
   - รอบการจ่าย: รายวัน (T+1) หรือรายสัปดาห์ (ตามข้อตกลง)
   - Aggregate ยอดขายทั้งหมดในรอบ → หักค่า Commission → โอนเข้าบัญชีธนาคาร
   - สร้าง Statement สรุป: จำนวนออร์เดอร์, ยอดขายรวม, Commission, ยอดจ่าย
   - สำหรับ COD: หัก Cash ที่ Rider เก็บไปแล้ว จากยอด Payout

5. **Rider Payment / การจ่ายเงินให้ Rider**
   - Earning per Delivery: Base Pay + Distance-based + Surge + Peak Hour Bonus
   - Tips จากลูกค้า → Rider ได้รับ 100%
   - Daily Payout: จ่ายทุกวันเข้า Rider Wallet → ถอนเข้าบัญชีธนาคาร
   - Weekly Bonus: Quest / Challenge (ส่งครบ X ออร์เดอร์ ได้โบนัสเพิ่ม)
   - สำหรับ COD: Rider ส่งเงินสดคืน Platform (หักจากรายได้รอบถัดไป)

6. **Settlement & Reconciliation / การ Settlement**
   - Reconcile ยอดทุกวัน: ยอด Payment Gateway = ยอด Orders + Refunds
   - Cross-check COD Cash Collection vs Rider Records
   - สร้าง Tax Report สำหรับร้าน (ภาษีหัก ณ ที่จ่าย) และ Rider
   - Audit Trail ครบถ้วนสำหรับทุก Transaction

---

### 9. Rating & Review Flow / Flow การให้คะแนนและรีวิว

```
┌─────────────────┐
│  Order          │
│  Delivered      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Prompt Rating  │
│  (After 30 min) │
└────────┬────────┘
         │
    ┌────┴──────────────┐
    │                   │
    ▼                   ▼
┌──────────┐     ┌──────────┐
│ Rate     │     │ Rate     │
│ Restaurant│    │ Rider    │
│ (1-5 ★)  │    │ (1-5 ★)  │
└────┬─────┘    └────┬─────┘
     │               │
     ▼               ▼
┌──────────┐     ┌──────────┐
│ Rate     │     │ Feedback │
│ Food     │     │ Tags     │
│ Items    │     │ - Polite │
│ (Thumbs  │     │ - Fast   │
│  Up/Down)│     │ - Careful│
└────┬─────┘     └────┬─────┘
     │               │
     └───────┬───────┘
             │
             ▼
┌─────────────────┐
│  Write Review   │
│  (Optional)     │
│  - Text         │
│  - Photos       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Content        │
│  Moderation     │
│  - Profanity    │
│  - Spam Check   │
│  - Photo Review │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Reject│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Notify User
   │              (Guideline Violation)
   ▼
┌─────────────────┐
│  Publish Review │
│  - Update Avg   │
│    Rating       │
│  - Show on Page │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Restaurant     │
│  Response       │
│  (Optional)     │
│  - Reply to     │
│    Review       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Prompt Rating / แจ้งให้ให้คะแนน**
   - หลังจัดส่งสำเร็จ ~30 นาที → ส่ง Push Notification ขอให้ลูกค้า Rate
   - ถ้าไม่ Rate → Remind อีกครั้งเมื่อเปิดแอปครั้งถัดไป
   - Rating Window: ภายใน 7 วันหลังจัดส่ง
   - ลูกค้าสามารถแก้ไข Rating ได้ภายใน 48 ชั่วโมง

2. **Rate Restaurant / ให้คะแนนร้าน**
   - ให้คะแนน 1-5 ดาว (Overall Experience)
   - Rate เมนูแต่ละรายการแบบ Thumbs Up / Thumbs Down
   - ระบบแนะนำ Quick Tags: "อร่อย", "คุ้มค่า", "ปริมาณเยอะ", "รสชาติดี"

3. **Rate Rider / ให้คะแนน Rider**
   - ให้คะแนน 1-5 ดาว
   - Feedback Tags: สุภาพ, รวดเร็ว, ระวังอาหาร, ตรงเวลา
   - Negative Tags: ช้า, อาหารหก, ไม่สุภาพ, ส่งผิดที่

4. **Write Review / เขียนรีวิว**
   - เขียนข้อความรีวิว (Optional, 10-1000 ตัวอักษร)
   - แนบรูปถ่ายอาหาร (Optional, สูงสุด 5 รูป)
   - Content Moderation: ตรวจสอบคำหยาบ, Spam, รูปไม่เหมาะสม (Auto + Manual)
   - ถ้า Reject → แจ้งลูกค้าพร้อมเหตุผล

5. **Publish & Restaurant Response / เผยแพร่และร้านตอบ**
   - เผยแพร่รีวิวบนหน้าร้าน
   - อัปเดตคะแนนเฉลี่ยของร้าน (Weighted Average ตามจำนวนรีวิว)
   - ร้านสามารถ Reply รีวิวได้ (โดยเฉพาะรีวิวเชิงลบ)
   - รีวิวที่ได้คะแนน ≤ 2 → แจ้งเตือนร้านทันที
   - ถ้า Rating เฉลี่ยต่ำกว่าเกณฑ์ → แจ้งเตือนร้าน / ลดอันดับ

---

### 10. Refund & Dispute Flow / Flow การคืนเงินและข้อพิพาท

```
┌─────────────────┐
│  Customer       │
│  Reports Issue  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Issue   │
│  Type           │
│  - Missing Item │
│  - Wrong Order  │
│  - Cold Food    │
│  - Late Delivery│
│  - Damaged Food │
│  - Never Arrived│
│  - Overcharged  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Upload Evidence│
│  (Optional)     │
│  - Photo        │
│  - Description  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auto-evaluate  │
│  Claim          │
│  - Order History│
│  - Customer     │
│    Trust Score  │
│  - Issue Type   │
│  - Amount       │
└────────┬────────┘
         │
    ┌────┴──────────┐
    │               │
    ▼               ▼
┌────────┐   ┌──────────┐
│ Auto   │   │ Manual   │
│ Approve│   │ Review   │
│ (Small │   │ (Large   │
│  Claim)│   │  Claim / │
│        │   │  Repeat) │
└──┬─────┘   └────┬─────┘
   │               │
   │          ┌────┴────┐
   │          │         │
   │          ▼         ▼
   │     ┌──────┐  ┌──────┐
   │     │Approve│ │Reject│
   │     └──┬───┘  └──┬───┘
   │        │         │
   │        │         └──► Notify Customer
   │        │              (Rejection Reason)
   │        │
   └────────┤
            │
            ▼
┌─────────────────┐
│  Process Refund │
│  - Full Refund  │
│  - Partial      │
│  - Credit       │
│    (App Wallet) │
│  - Re-delivery  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Determine      │
│  Liability      │
│  - Restaurant   │
│    Fault        │
│  - Rider Fault  │
│  - Platform     │
│    Fault        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify All     │
│  Parties        │
│  - Customer     │
│  - Restaurant   │
│  - Rider        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Refund         │
│  Completed      │
│  - Back to      │
│    Original     │
│    Payment      │
│  - or App Credit│
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Report Issue / รายงานปัญหา**
   - ลูกค้าเลือกออร์เดอร์ที่มีปัญหา → เลือกประเภทปัญหา
   - ประเภทปัญหา: อาหารขาด, ได้ผิดรายการ, อาหารเย็น, ส่งช้า, อาหารเสียหาย, ไม่ได้รับ, คิดเงินเกิน
   - อัปโหลดรูปถ่ายหลักฐาน (ไม่บังคับแต่ช่วยในการพิจารณา)
   - ระบุรายละเอียดเพิ่มเติม

2. **Auto-evaluate / การประเมินอัตโนมัติ**
   - ระบบประเมินจาก: ประวัติการ Claim ของลูกค้า, Customer Trust Score
   - ตรวจสอบ: Issue Type, จำนวนเงิน Claim, Frequency ของ Claims
   - **Auto-approve:** Claim เล็ก (< ฿200), ลูกค้า Trust Score สูง, First-time Claim
   - **Manual Review:** Claim ใหญ่, ลูกค้า Claim บ่อย, Suspicious Pattern

3. **Manual Review / การตรวจสอบด้วยคน**
   - Support Agent ตรวจสอบหลักฐาน
   - เทียบกับข้อมูล: GPS Rider (ส่งถูกที่ไหม), Delivery Photo, Order Details
   - ตรวจสอบกับร้าน: ส่งครบไหม, ถูกต้องไหม
   - ตัดสินใจ: Approve / Reject พร้อมเหตุผล

4. **Process Refund / ดำเนินการคืนเงิน**
   - **Full Refund:** คืนเต็มจำนวน (ไม่ได้รับอาหาร, ผิดทั้งออร์เดอร์)
   - **Partial Refund:** คืนบางส่วน (ขาดบางรายการ, อาหารบางจานไม่ดี)
   - **App Credit:** ให้ Credit ในแอปสำหรับสั่งครั้งถัดไป (เร็วกว่า Refund เงิน)
   - **Re-delivery:** ส่งใหม่ (กรณีอาหารผิดทั้งหมดและร้านยังเปิด)

5. **Determine Liability / กำหนดผู้รับผิดชอบ**
   - **Restaurant Fault:** อาหารขาด, ผิดรายการ, คุณภาพไม่ดี → หักจาก Restaurant Payout
   - **Rider Fault:** อาหารหก, ส่งช้ามาก, ส่งผิดที่ → หักจาก Rider Earnings / ลด Rating
   - **Platform Fault:** ระบบผิดพลาด, คำนวณราคาผิด → Platform รับภาระ
   - บันทึกทุก Dispute เป็น Record สำหรับ Analytics

---

### 11. Promotion & Coupon Flow / Flow โปรโมชันและคูปอง

```
┌─────────────────┐
│  Create         │
│  Promotion      │
└────────┬────────┘
         │
    ┌────┴────────────┐
    │                 │
    ▼                 ▼
┌──────────┐   ┌──────────┐
│ Platform │   │Restaurant│
│ Promo    │   │ Promo    │
│ (Funded  │   │ (Funded  │
│  by      │   │  by      │
│  Platform)│  │  Restaurant)│
└────┬─────┘   └────┬─────┘
     │               │
     └───────┬───────┘
             │
             ▼
┌─────────────────┐
│  Configure      │
│  Promo Rules    │
│  - Type (% /    │
│    Fixed / Free │
│    Delivery)    │
│  - Min Order    │
│  - Max Discount │
│  - Valid Period │
│  - Target Users │
│  - Usage Limit  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Budget     │
│  - Total Budget │
│  - Daily Cap    │
│  - Per-user Cap │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Activate       │
│  Promotion      │
│  - Promo Code   │
│  - Auto-apply   │
│  - Banner / Pop │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Customer       │
│  Applies at     │
│  Checkout       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Promo          │
│  - Code Valid?  │
│  - Conditions   │
│    Met?         │
│  - Budget Left? │
│  - User Eligible│
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Show Error
   │
   ▼
┌─────────────────┐
│  Apply Discount │
│  - Deduct from  │
│    Order Total  │
│  - Track Usage  │
│  - Debit Budget │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Budget         │
│  Tracking       │
│  - Real-time    │
│    Spend        │
│  - Alert at     │
│    80% / 100%   │
│  - Auto-pause   │
│    when Depleted│
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Promotion / สร้างโปรโมชัน**
   - **Platform Promo:** Platform เป็นผู้จ่ายส่วนลด (เพื่อดึงดูดลูกค้าใหม่, เพิ่ม GMV)
   - **Restaurant Promo:** ร้านเป็นผู้จ่าย (เพิ่มยอดขายร้านตัวเอง)
   - **Co-funded Promo:** Platform + ร้านร่วมจ่าย (เช่น Platform 50% + ร้าน 50%)
   - ผู้สร้างตั้งค่าผ่าน Dashboard (Restaurant Portal / Admin Portal)

2. **Configure Promo Rules / ตั้งค่ากฎโปรโมชัน**
   - **Discount Type:** ลด % (เช่น ลด 20%), ลดเป็นเงิน (เช่น ลด ฿50), Free Delivery
   - **Min Order:** ยอดสั่งขั้นต่ำ (เช่น สั่งขั้นต่ำ ฿200)
   - **Max Discount Cap:** ส่วนลดสูงสุด (เช่น ลดไม่เกิน ฿100)
   - **Valid Period:** ช่วงเวลาใช้ได้ (วันที่เริ่ม - วันที่สิ้นสุด)
   - **Target Users:** ลูกค้าใหม่เท่านั้น, ลูกค้าทั่วไป, ลูกค้า VIP, หรือ Segment เฉพาะ
   - **Usage Limit:** จำกัดจำนวนครั้งต่อคน, จำกัดจำนวนรวมทั้งหมด

3. **Set Budget / ตั้งงบประมาณ**
   - Total Budget: งบรวมทั้งหมดสำหรับ Promo นี้
   - Daily Cap: งบสูงสุดต่อวัน (ป้องกันใช้หมดเร็ว)
   - Per-user Cap: จำนวนครั้งสูงสุดที่ลูกค้า 1 คนใช้ได้

4. **Apply at Checkout / ใช้ที่หน้า Checkout**
   - ลูกค้าใส่ Promo Code หรือเลือกจาก Voucher ที่ได้รับ
   - ระบบ Auto-apply Promo ที่ดีที่สุดให้อัตโนมัติ (Optional)
   - Validate: เช็คทุกเงื่อนไข → ถ้าผ่าน → แสดงส่วนลดใน Order Summary
   - ถ้าไม่ผ่าน → แสดงเหตุผล (ยอดไม่ถึง, หมดอายุ, ใช้ครบแล้ว)

5. **Budget Tracking / การติดตามงบ**
   - ติดตามงบแบบ Real-time (Redis Counter + Async Persist to DB)
   - แจ้งเตือนเมื่อใช้งบถึง 80% → ให้ผู้สร้างตัดสินใจ
   - Auto-pause Promo เมื่องบหมด 100% (ไม่ Over-budget)
   - Dashboard แสดง: ยอดใช้, จำนวนครั้งที่ใช้, Conversion Rate, ROI
   - สรุปรายงานเมื่อ Promo สิ้นสุด: Total Spend, Orders Generated, New Customers Acquired

---

## 📝 Notes / หมายเหตุ

### Scalability / ความสามารถในการรองรับขนาด

- **Microservices Architecture:** แยก Service ตาม Domain (Order, Restaurant, Rider, Payment, Notification, Promotion) เพื่อ Scale อิสระ
- **Event-driven Architecture:** ใช้ Message Queue (Kafka/RabbitMQ) สำหรับ Communication ระหว่าง Service
- **Database Sharding:** Shard Order Table ตาม region/date สำหรับ High Write Volume
- **Read Replica:** ใช้ Read Replica สำหรับ Restaurant Listing, Menu Browsing (Read-heavy)
- **CQRS Pattern:** แยก Command (สั่งอาหาร, อัปเดตสถานะ) กับ Query (ค้นหาร้าน, ดูสถานะ)
- **Horizontal Scaling:** Auto-scale Service Instance ตาม Traffic (Kubernetes HPA)
- **CDN:** ใช้ CDN สำหรับ Static Assets (รูปเมนู, รูปร้าน) เพื่อลด Latency

### Peak Hour Handling / การจัดการช่วง Peak

- **Traffic Pattern:** Peak ช่วงเที่ยง (11:00-13:00) และเย็น (17:00-20:00) สูงกว่าปกติ 5-10 เท่า
- **Pre-scaling:** Auto-scale ล่วงหน้าตาม Schedule (รู้ Pattern ของ Peak)
- **Surge Pricing:** เพิ่มค่าจัดส่งช่วง Peak / ฝนตก เพื่อดึง Rider เข้าระบบ
- **Queue Management:** ถ้า Order ล้น → แจ้งลูกค้า "เวลาจัดส่งนานกว่าปกติ"
- **Restaurant Throttling:** ร้านสามารถ Pause รับออร์เดอร์ชั่วคราวเมื่อ Backlog สูง
- **Rider Incentive:** โบนัสพิเศษสำหรับ Rider ที่ Online ช่วง Peak (Peak Hour Bonus)
- **Graceful Degradation:** ลด Feature ที่ไม่จำเป็น (ลด Recommendation, ลด Animation) ช่วง Load สูง
- **Rate Limiting:** จำกัด Request ต่อ User เพื่อป้องกัน Overload

### Location Services / บริการระบุตำแหน่ง

- **GPS Provider:** Google Maps Platform / Mapbox / HERE Maps สำหรับ Geocoding + Routing
- **Geospatial Database:** PostGIS หรือ Redis GEO สำหรับ Query ร้านใกล้เคียง / Rider ใกล้ร้าน
- **Map Matching:** Snap GPS Points ลงบนถนนจริง (Valhalla / OSRM)
- **ETA Engine:** ML-based ETA Prediction ใช้ Historical Data + Real-time Traffic + Weather
- **Geofencing:** Virtual Boundaries สำหรับ Auto-trigger Events (Rider ถึงร้าน, ถึงลูกค้า)
- **Address Validation:** ตรวจสอบที่อยู่จัดส่งว่าถูกต้องและอยู่ในพื้นที่ให้บริการ
- **Offline Support:** Cache Map Tiles ใน Rider App สำหรับพื้นที่ที่ Internet ไม่เสถียร

### Performance / ประสิทธิภาพ

- **API Response Time:** < 200 ms (P95) สำหรับ Restaurant Listing / Menu Browsing
- **Order Placement:** < 2 วินาที End-to-end (จากกดสั่ง → ได้ Confirmation)
- **Real-time Updates:** Latency < 1 วินาที สำหรับ Location Update / Status Change (WebSocket)
- **Search Performance:** < 100 ms สำหรับ Restaurant Search (Elasticsearch)
- **Rider Assignment:** < 30 วินาที จาก Order Accept → Rider Assigned
- **Uptime SLA:** 99.95% (ไม่เกิน 4.38 ชั่วโมง downtime/ปี)
- **Caching Strategy:**
  - Restaurant/Menu Data → Redis (TTL: 5 นาที) + CDN
  - Rider Location → Redis GEO (TTL: 30 วินาที)
  - Promo Budget → Redis Counter (Atomic Increment)
  - User Session → Redis (TTL: 30 วัน)
- **Database Optimization:** Connection Pooling, Query Optimization, Proper Indexing (Geospatial + Composite)
- **Message Queue:** Kafka สำหรับ Order Events, Rider Location, Analytics Pipeline

### Integration / การเชื่อมต่อ

| ระบบที่เชื่อมต่อ | ลักษณะการเชื่อมต่อ | รายละเอียด |
| --- | --- | --- |
| Payment Gateway | REST API | ชำระเงิน, Refund, Settlement (Stripe/Omise/2C2P) |
| Maps Provider | REST API + SDK | Geocoding, Routing, ETA, Map Display (Google Maps/Mapbox) |
| Push Notification | REST API | FCM (Android), APNs (iOS) สำหรับ Real-time Alerts |
| SMS Provider | REST API | OTP Verification, Order Updates (Twilio/Vonage) |
| Email Service | REST API / SMTP | Order Confirmation, Receipt, Promo (SES/SendGrid) |
| Cloud Storage | SDK | รูปเมนู, รูปร้าน, Delivery Photo (S3/GCS) |
| Analytics | Event Streaming | Order Funnel, User Behavior, Business Metrics (Kafka → BigQuery/Redshift) |
| CRM System | REST API / Webhook | Customer Segmentation, Campaign Management |
| Fraud Detection | REST API / ML | ตรวจจับ Promo Abuse, Fake Orders, Account Fraud |
| Monitoring | Agent / SDK | Prometheus + Grafana (Metrics), ELK (Logs), Sentry (Errors), PagerDuty (Alerts) |

### Error Handling Strategy / กลยุทธ์การจัดการข้อผิดพลาด

- **Retry with Exponential Backoff:** สำหรับ External API Calls (Payment, Maps, Push)
- **Circuit Breaker:** ถ้า Downstream Service Down > 50% Error Rate → Circuit Open → Fallback
- **Dead Letter Queue (DLQ):** Order Events / Notifications ที่ Fail → เข้า DLQ สำหรับ Manual Review
- **Graceful Timeout:** Payment (30s), Maps API (5s), Push Notification (5s), Rider Offer (30s)
- **Idempotency:** ทุก Critical API (Place Order, Payment, Refund) ต้อง Idempotent ด้วย Idempotency Key
- **Saga Pattern:** สำหรับ Distributed Transaction (Order → Payment → Restaurant → Rider) ใช้ Compensating Transaction เมื่อ Step ใด Step หนึ่ง Fail

### Monitoring Metrics / เมตริกสำหรับตรวจสอบ

| Metric | คำอธิบาย | Alert Threshold |
| --- | --- | --- |
| Order Success Rate | อัตราการสั่งซื้อสำเร็จ (จนส่งถึงมือ) | < 90% |
| Avg Delivery Time | เวลาเฉลี่ยจากสั่ง → ส่งถึง | > 45 นาที |
| Rider Assignment Time | เวลาจาก Accept → Rider Assigned | > 3 นาที |
| Restaurant Accept Rate | อัตราร้านรับออร์เดอร์ | < 85% |
| Rider Accept Rate | อัตรา Rider รับงาน | < 70% |
| Customer Satisfaction (CSAT) | คะแนนความพึงพอใจ | < 4.0 / 5.0 |
| Refund Rate | อัตราการคืนเงิน | > 5% |
| API Latency (P99) | Response Time ของ API | > 500 ms |
| WebSocket Connection | จำนวน Active Connections | > 80% of Max |
| Payment Success Rate | อัตราชำระเงินสำเร็จ | < 95% |

---

**Last Updated:** February 24, 2026
