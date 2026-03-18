# Event / Ticketing System Flow / Flow ระบบอีเวนต์และจำหน่ายตั๋ว

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ Event / Ticketing ครอบคลุมกระบวนการสำคัญตั้งแต่การสร้างอีเวนต์ การซื้อตั๋ว การจัดสรรที่นั่ง การเช็คอิน การโอน/ขายต่อตั๋ว การคืนเงิน Waitlist และ Analytics

> **หมายเหตุ:** ระบบ Ticketing ต้องรองรับ High-Traffic On-Sale (เปิดขายพร้อมกัน) และมีมาตรการ Anti-Bot เพื่อป้องกันการกว้านซื้อตั๋ว รวมถึงรองรับ Dynamic Pricing สำหรับตั๋วบางประเภท

---

## 🔄 Core Flows / Flow หลัก

### 1. Event Creation Flow / Flow การสร้างอีเวนต์

```
┌─────────────────┐
│  Organizer      │
│  Login          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Event   │
│  - Event Name   │
│  - Description  │
│  - Category     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Venue   │
│  - Venue Name   │
│  - Capacity     │
│  - Location     │
│  - Floor Plan   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Date/Time  │
│  - Start Date   │
│  - End Date     │
│  - Timezone     │
│  - Doors Open   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define Ticket  │
│  Types          │
│  - General      │
│  - VIP          │
│  - Early Bird   │
│  - Group        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Pricing    │
│  Tiers          │
│  - Base Price   │
│  - Surge Price  │
│  - Discount     │
│  - Tax/Fee      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Configure      │
│  Seat Map       │
│  - Zones        │
│  - Rows/Seats   │
│  - Pricing/Zone │
│  - Accessibility│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Upload Media   │
│  - Banner Image │
│  - Gallery      │
│  - Promo Video  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review &       │
│  Preview        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Save  │  │Publish│
│Draft │  │Event  │
└──────┘  └──┬───┘
              │
              ▼
┌─────────────────┐
│  Event Live     │
│  - Sales Open   │
│  - Notify       │
│    Subscribers  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Organizer Login / ผู้จัดเข้าสู่ระบบ**
   - ผู้จัดอีเวนต์เข้าสู่ระบบด้วยบัญชี Organizer
   - ตรวจสอบสิทธิ์และ Verification Status ของผู้จัด
   - ผู้จัดที่ผ่านการยืนยันตัวตนแล้วจึงจะสร้างอีเวนต์ได้

2. **Create Event / สร้างอีเวนต์**
   - กรอกข้อมูลพื้นฐาน (ชื่ออีเวนต์, คำอธิบาย, หมวดหมู่)
   - เลือกประเภทอีเวนต์ (Concert, Sports, Conference, Festival)
   - ตั้งค่า Tags เพื่อช่วยในการค้นหา
   - กำหนด Visibility (Public / Private / Unlisted)

3. **Select Venue / เลือกสถานที่**
   - ค้นหาสถานที่จาก Database หรือสร้างใหม่
   - ระบุความจุสูงสุด (Max Capacity)
   - แนบ Floor Plan / Blueprint ของสถานที่
   - ตั้งค่า Accessibility Options (ที่นั่งผู้พิการ, ทางลาด)

4. **Set Date/Time / กำหนดวันเวลา**
   - เลือกวันเริ่ม-สิ้นสุด (รองรับอีเวนต์หลายวัน)
   - กำหนดเวลาเปิดประตู (Doors Open) แยกจากเวลาเริ่มงาน
   - ตั้งค่า Timezone ให้ถูกต้อง
   - ตั้งวันเปิดขายตั๋ว (On-Sale Date)

5. **Define Ticket Types / กำหนดประเภทตั๋ว**
   - สร้างประเภทตั๋ว (General Admission, VIP, Early Bird, Group Package)
   - กำหนดจำนวนตั๋วต่อประเภท
   - ตั้งค่าจำนวนซื้อสูงสุดต่อคน (Max per Order)
   - กำหนดช่วงเวลาขาย (Sale Window) แต่ละประเภท

6. **Set Pricing Tiers / ตั้งราคาตั๋ว**
   - กำหนดราคาพื้นฐาน (Base Price) แต่ละประเภท
   - ตั้ง Dynamic Pricing Rules (ปรับราคาตามอุปสงค์)
   - กำหนดส่วนลด (Early Bird, Group Discount, Promo Code)
   - คำนวณค่าธรรมเนียม (Service Fee, Tax, Platform Fee)

7. **Configure Seat Map / ตั้งค่าแผนผังที่นั่ง**
   - สร้าง Interactive Seat Map ตาม Floor Plan
   - แบ่ง Zone และกำหนดราคาต่อ Zone
   - กำหนดที่นั่ง Accessible (ผู้พิการ)
   - ตั้งค่า Blocked Seats (ที่นั่งที่ไม่เปิดขาย)

8. **Publish Event / เผยแพร่อีเวนต์**
   - ตรวจสอบข้อมูลทั้งหมด (Validation)
   - เลือก Save Draft หรือ Publish ทันที
   - เมื่อ Publish แล้ว ระบบจะส่ง Notification ไปยังผู้ติดตาม
   - อีเวนต์ปรากฏบนหน้า Discovery / Search

---

### 2. Ticket Purchase Flow / Flow การซื้อตั๋ว

```
┌─────────────────┐
│  Browse Events  │
│  - Search       │
│  - Filter       │
│  - Recommend    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  View Event     │
│  Details        │
│  - Date/Venue   │
│  - Lineup       │
│  - Pricing      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Ticket  │
│  Type &         │
│  Quantity       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Seats   │
│  (if assigned   │
│   seating)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Anti-Bot       │
│  Challenge      │
│  (CAPTCHA /     │
│   Queue)        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Block & Log Attempt
   │
   ▼
┌─────────────────┐
│  Reserve Seats  │
│  + Start Timer  │
│  (10-15 min)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Enter Buyer    │
│  Details        │
│  - Name         │
│  - Email        │
│  - Phone        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply Promo    │
│  Code           │
│  (Optional)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Order Summary  │
│  - Tickets      │
│  - Fees         │
│  - Total        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Payment        │
│  - Credit Card  │
│  - Bank Transfer│
│  - E-Wallet     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Success│  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Release Reserved Seats
   │              Notify User
   ▼
┌─────────────────┐
│  Generate       │
│  E-Ticket       │
│  - QR Code      │
│  - Ticket ID    │
│  - Seat Info    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send           │
│  Confirmation   │
│  - Email        │
│  - SMS          │
│  - Push Notif   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Browse Events / ค้นหาอีเวนต์**
   - ผู้ใช้ค้นหาจาก Search Bar, Filter (วันที่, สถานที่, ประเภท, ราคา)
   - ระบบแนะนำอีเวนต์ตาม Preference และ Browsing History
   - แสดง Trending Events และ Upcoming Events
   - แสดงสถานะจำนวนตั๋วคงเหลือ (Available / Selling Fast / Sold Out)

2. **View Event Details / ดูรายละเอียดอีเวนต์**
   - แสดงข้อมูลครบถ้วน (วันเวลา, สถานที่, Lineup/Speaker, ราคา)
   - แสดง Seat Map แบบ Interactive (ถ้ามี)
   - แสดงราคาแต่ละ Zone / ประเภท
   - แสดงจำนวนตั๋วคงเหลือแบบ Real-time

3. **Select Tickets / เลือกตั๋ว**
   - เลือกประเภทตั๋วและจำนวน
   - ตรวจสอบ Max per Order
   - แสดงราคาสุทธิรวมค่าธรรมเนียม

4. **Anti-Bot Challenge / ตรวจสอบ Bot**
   - แสดง CAPTCHA สำหรับช่วง High-Demand
   - ใช้ Virtual Waiting Room Queue เมื่อมีคนเข้ามากพร้อมกัน
   - ตรวจจับพฤติกรรม Bot (Speed, Pattern, IP)
   - Block IP/User ที่ตรวจพบเป็น Bot

5. **Reserve Seats / สำรองที่นั่ง**
   - Lock ที่นั่งที่เลือกไว้ชั่วคราว (10-15 นาที)
   - เริ่ม Countdown Timer
   - หากหมดเวลาโดยไม่ชำระเงิน → Release ที่นั่งกลับ Pool
   - แสดงเวลาที่เหลืออยู่บนหน้าจอ

6. **Enter Buyer Details / กรอกข้อมูลผู้ซื้อ**
   - กรอกชื่อ, อีเมล, เบอร์โทร
   - กรอกข้อมูลผู้เข้างาน (Attendee Name) ถ้าตั๋วเป็นแบบ Named
   - Validate ข้อมูลทุก Field

7. **Payment / ชำระเงิน**
   - เลือกช่องทางชำระเงิน (Credit Card, Bank Transfer, E-Wallet, PromptPay)
   - ระบบส่งไปยัง Payment Gateway
   - หากสำเร็จ → ยืนยันคำสั่งซื้อ
   - หากล้มเหลว → Release ที่นั่ง, แจ้ง Error

8. **Generate E-Ticket / สร้างตั๋วอิเล็กทรอนิกส์**
   - สร้าง Unique QR Code สำหรับแต่ละตั๋ว
   - ผูก QR Code กับ Ticket ID, Seat Info, Buyer Info
   - ส่ง E-Ticket ทางอีเมลและ Push Notification
   - ตั๋วสามารถเก็บใน Wallet (Apple Wallet / Google Wallet)

---

### 3. Seat Map / Allocation Flow / Flow แผนผังที่นั่งและการจัดสรร

```
┌─────────────────┐
│  Load           │
│  Interactive    │
│  Seat Map       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Display Zones  │
│  - VIP Zone     │
│  - Premium      │
│  - Standard     │
│  - Standing     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  User Selects   │
│  Zone           │
└────────┬────────┘
         │
    ┌────┴─────────┐
    │              │
    ▼              ▼
┌──────────┐  ┌──────────┐
│Manual    │  │Best      │
│Seat      │  │Available │
│Selection │  │(Auto)    │
└────┬─────┘  └────┬─────┘
     │              │
     ▼              ▼
┌─────────────────┐
│  Check Seat     │
│  Availability   │
│  (Real-time)    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Avail │  │Taken │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Suggest Nearby Seats
   │
   ▼
┌─────────────────┐
│  Lock Seat      │
│  (Temporary     │
│   Reservation)  │
│  TTL: 10-15 min │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Map     │
│  Real-time      │
│  (WebSocket)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Proceed to     │
│  Checkout       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Load Interactive Seat Map / โหลดแผนผังที่นั่ง**
   - โหลด Seat Map จาก Venue Configuration
   - แสดงสี / สถานะแต่ละที่นั่ง (Available, Reserved, Sold, Blocked)
   - Render SVG/Canvas แบบ Interactive (Zoom, Pan, Tap)
   - โหลดข้อมูลราคาแต่ละ Zone

2. **Display Zones / แสดง Zone**
   - แบ่ง Zone ตามราคาและตำแหน่ง (VIP, Premium, Standard, Standing)
   - แสดงราคาแต่ละ Zone
   - แสดงจำนวนที่นั่งว่างต่อ Zone
   - แสดง Accessibility Seats แยกต่างหาก

3. **Seat Selection / เลือกที่นั่ง**
   - **Manual Selection:** ผู้ใช้คลิกเลือกที่นั่งเองบนแผนที่
   - **Best Available:** ระบบเลือกที่นั่งที่ดีที่สุดให้อัตโนมัติ (พิจารณาจาก View, Distance, กลุ่มที่นั่งติดกัน)
   - ตรวจสอบว่าที่นั่งที่ต้องการยังว่างอยู่หรือไม่ (Real-time Check)

4. **Lock Seat / ล็อคที่นั่ง**
   - ล็อคที่นั่งชั่วคราวด้วย TTL 10-15 นาที
   - ใช้ Redis/In-memory Lock เพื่อป้องกัน Race Condition
   - ถ้าที่นั่งถูกล็อคอยู่แล้ว → แนะนำที่นั่งใกล้เคียง
   - ปล่อยล็อคอัตโนมัติเมื่อหมดเวลาหรือผู้ใช้ยกเลิก

5. **Update Map Real-time / อัปเดตแผนที่แบบ Real-time**
   - ใช้ WebSocket Broadcast อัปเดตสถานะที่นั่งทุกคนที่กำลังดูแผนที่
   - เมื่อมีคนล็อค/ซื้อ/ปล่อยที่นั่ง → อัปเดตทันที
   - ลดปัญหา "เลือกแล้วจ่ายไม่ได้" เพราะเห็นข้อมูลล่าสุดเสมอ

---

### 4. Check-in Flow / Flow การเช็คอิน

```
┌─────────────────┐
│  Attendee       │
│  Arrives at     │
│  Venue          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Present        │
│  QR Code        │
│  (E-Ticket /    │
│   Print)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Scan QR Code   │
│  (Staff App /   │
│   Kiosk)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Ticket         │
│  - Ticket ID    │
│  - Event Match  │
│  - Date Match   │
│  - Not Used     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Valid │  │Invalid   │
└──┬───┘  └────┬─────┘
   │           │
   │      ┌────┴─────────────┐
   │      │                  │
   │      ▼                  ▼
   │  ┌──────────┐   ┌──────────┐
   │  │Duplicate │   │Wrong     │
   │  │(Already  │   │Event/    │
   │  │ Used)    │   │Expired   │
   │  └────┬─────┘   └────┬─────┘
   │       │               │
   │       └──► Alert      └──► Deny Entry
   │           Security
   │
   ▼
┌─────────────────┐
│  Mark Ticket    │
│  as USED        │
│  + Timestamp    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Display        │
│  Attendee Info  │
│  - Name         │
│  - Seat Number  │
│  - Ticket Type  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Guest   │
│  Count          │
│  (Real-time)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Entry          │
│  Granted ✓      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Present QR Code / แสดง QR Code**
   - ผู้เข้างานแสดง QR Code จากอีเมล, แอป, หรือตั๋วที่พิมพ์มา
   - รองรับ Apple Wallet / Google Wallet Pass
   - QR Code ประกอบด้วย Encrypted Ticket ID

2. **Scan QR Code / สแกน QR Code**
   - พนักงานใช้ Staff App หรือ Kiosk สแกน QR Code
   - รองรับ Offline Mode (เก็บข้อมูลตั๋วไว้ในเครื่อง)
   - สแกนได้เร็ว (< 1 วินาที)

3. **Validate Ticket / ตรวจสอบตั๋ว**
   - ตรวจสอบ Ticket ID ว่ามีอยู่จริงในระบบ
   - ตรวจสอบว่าตรงกับอีเวนต์และวันที่ปัจจุบัน
   - ตรวจสอบสถานะตั๋ว (Active, Used, Cancelled, Transferred)
   - ตรวจสอบ Duplicate Usage (ป้องกันใช้ซ้ำ)

4. **Duplicate Detection / ตรวจจับการใช้ซ้ำ**
   - หากตั๋วถูก Mark as Used แล้ว → แจ้งเตือน Alert
   - แสดงข้อมูลเวลาที่เช็คอินครั้งก่อน
   - แจ้ง Security ทันทีกรณีสงสัยตั๋วปลอม
   - Log ทุกครั้งที่มีการ Scan (ทั้งสำเร็จและไม่สำเร็จ)

5. **Mark as Used / บันทึกการใช้ตั๋ว**
   - เปลี่ยนสถานะตั๋วเป็น USED พร้อม Timestamp
   - บันทึกจุดเข้า (Gate Number)
   - อัปเดต Guest Count แบบ Real-time

6. **Update Guest Count / อัปเดตจำนวนผู้เข้างาน**
   - แสดง Dashboard จำนวนผู้เข้างาน Real-time
   - แสดง Check-in Rate (คนต่อนาที)
   - แสดง Capacity vs Checked-in
   - แจ้งเตือนเมื่อใกล้เต็ม Capacity

---

### 5. Ticket Transfer / Resale Flow / Flow การโอนและขายต่อตั๋ว

```
┌─────────────────┐
│  Ticket Owner   │
│  Initiates      │
│  Transfer/Resale│
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Trans-│  │Resale    │
│fer   │  │Market-   │
│      │  │place     │
└──┬───┘  └────┬─────┘
   │           │
   ▼           ▼
┌─────────┐ ┌─────────────┐
│Enter    │ │Set Resale   │
│Recipient│ │Price        │
│Email /  │ │(Price Cap   │
│Phone    │ │Enforced)    │
└────┬────┘ └──────┬──────┘
     │              │
     ▼              ▼
┌─────────────────┐
│  Verify         │
│  Transfer       │
│  Eligibility    │
│  - Event Policy │
│  - Transfer     │
│    Limit        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Allow │  │Denied│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Notify: Transfer Not Allowed
   │
   ▼
┌─────────────────┐
│  Deactivate     │
│  Original       │
│  QR Code        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  New QR Code    │
│  for Recipient  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Process        │
│  Payment        │
│  (Resale Only)  │
│  - Buyer Pays   │
│  - Seller Gets  │
│  - Platform Fee │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify Both    │
│  Parties        │
│  - Confirmation │
│  - New E-Ticket │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update         │
│  Ownership      │
│  Record         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Initiate Transfer / เริ่มโอนตั๋ว**
   - เจ้าของตั๋วเลือก Transfer (โอนให้เพื่อน) หรือ Resale (ขายต่อ)
   - Transfer: กรอก Email/Phone ของผู้รับ
   - Resale: ลงขายบน Marketplace พร้อมตั้งราคา

2. **Price Cap (Resale) / เพดานราคาขายต่อ**
   - ระบบบังคับ Price Cap (เช่น ไม่เกิน 120% ของราคาหน้าตั๋ว)
   - ป้องกันการเก็งกำไร (Scalping)
   - ผู้จัดสามารถกำหนด Policy ได้เอง (ห้ามขายต่อ / อนุญาตมีเงื่อนไข)

3. **Verify Eligibility / ตรวจสอบสิทธิ์โอน**
   - ตรวจสอบ Event Policy ว่าอนุญาตโอน/ขายต่อหรือไม่
   - ตรวจสอบจำนวนครั้งที่โอนแล้ว (Transfer Limit)
   - ตรวจสอบว่าตั๋วไม่ถูก Check-in แล้ว
   - ตรวจสอบว่าอีเวนต์ยังไม่ผ่านไป

4. **Deactivate & Generate New QR / ยกเลิก QR เดิม สร้าง QR ใหม่**
   - QR Code เดิมถูก Invalidate ทันที
   - สร้าง QR Code ใหม่ผูกกับเจ้าของใหม่
   - บันทึก Transfer History สำหรับ Audit Trail
   - ส่ง E-Ticket ใหม่ให้ผู้รับ

5. **Process Payment (Resale) / ชำระเงิน (กรณีขายต่อ)**
   - ผู้ซื้อชำระเงินผ่านระบบ
   - ระบบหัก Platform Fee แล้วโอนให้ผู้ขาย
   - ใช้ Escrow เพื่อความปลอดภัย
   - ออกใบเสร็จให้ทั้งสองฝ่าย

---

### 6. Refund & Cancellation Flow / Flow การคืนเงินและยกเลิก

```
┌─────────────────┐
│  Refund         │
│  Request        │
│  Initiated      │
└────────┬────────┘
         │
    ┌────┴─────────┐
    │              │
    ▼              ▼
┌──────────┐  ┌──────────┐
│User      │  │Event     │
│Requests  │  │Cancelled │
│Refund    │  │by        │
│          │  │Organizer │
└────┬─────┘  └────┬─────┘
     │              │
     ▼              ▼
┌──────────┐  ┌──────────┐
│Check     │  │Trigger   │
│Cancel    │  │Mass      │
│Policy    │  │Refund    │
│- Days    │  │for All   │
│  Before  │  │Tickets   │
│- Refund %│  └────┬─────┘
└────┬─────┘       │
     │              │
     ▼              │
┌──────────┐       │
│Calculate │       │
│Refund    │◄──────┘
│Amount    │
│- Full    │
│- Partial │
│- None    │
└────┬─────┘
     │
     ▼
┌─────────────────┐
│  Approve        │
│  Refund         │
│  (Auto/Manual)  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Auto  │  │Manual│
│Refund│  │Review│
└──┬───┘  └──┬───┘
   │         │
   └────┬────┘
        │
        ▼
┌─────────────────┐
│  Process        │
│  Refund via     │
│  Payment Gateway│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Deactivate     │
│  Ticket         │
│  + QR Code      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Release Seat   │
│  Back to Pool   │
│  (or Waitlist)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Refund    │
│  Confirmation   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Refund Request / ขอคืนเงิน**
   - **User Initiated:** ผู้ซื้อร้องขอคืนเงินผ่านระบบ
   - **Event Cancelled:** ผู้จัดยกเลิกอีเวนต์ → Trigger Mass Refund
   - **Event Postponed:** ผู้จัดเลื่อนอีเวนต์ → เปิดให้เลือกรับ Refund หรือใช้ตั๋ววันใหม่

2. **Check Cancellation Policy / ตรวจสอบนโยบายยกเลิก**
   - คืนเงินเต็ม (Full Refund): ยกเลิกก่อนอีเวนต์ X วัน
   - คืนเงินบางส่วน (Partial Refund): ยกเลิกในช่วงใกล้อีเวนต์
   - ไม่คืนเงิน (No Refund): ยกเลิกน้อยกว่า X วัน หรือหลังอีเวนต์
   - Policy กำหนดโดยผู้จัดแต่ละอีเวนต์

3. **Calculate Refund Amount / คำนวณจำนวนเงินคืน**
   - คำนวณตาม Cancellation Policy
   - หักค่าธรรมเนียม (Service Fee อาจคืนหรือไม่คืน ขึ้นกับ Policy)
   - กรณี Event Cancelled → คืนเต็มจำนวนรวมค่าธรรมเนียม

4. **Process Refund / ดำเนินการคืนเงิน**
   - Auto Refund สำหรับกรณีตรงตาม Policy
   - Manual Review สำหรับกรณีพิเศษ
   - คืนเงินผ่าน Payment Gateway ตามช่องทางเดิมที่ชำระ
   - ระยะเวลาคืนเงิน 3-14 วันทำการ

5. **Deactivate & Release / ยกเลิกตั๋วและปล่อยที่นั่ง**
   - ยกเลิกตั๋วและ QR Code ทันที
   - ปล่อยที่นั่งกลับ Pool (ขายได้อีก)
   - หากมี Waitlist → แจ้ง Waitlist ว่ามีตั๋วว่าง

---

### 7. Waitlist Flow / Flow รายชื่อรอ

```
┌─────────────────┐
│  Event          │
│  SOLD OUT       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  User Joins     │
│  Waitlist       │
│  - Email        │
│  - Ticket Type  │
│  - Quantity     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign         │
│  Queue Position │
│  (FIFO)         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Monitor        │
│  Ticket Pool    │
│  (Release /     │
│   Cancellation) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Ticket         │
│  Released       │
│  (Cancel/       │
│   Transfer Fail)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify Next    │
│  in Waitlist    │
│  (Email/Push/   │
│   SMS)          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auto-Purchase  │
│  Timer Start    │
│  (30 min)       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│User  │  │Timer     │
│Confi-│  │Expired   │
│rms   │  │(No       │
│      │  │ Action)  │
└──┬───┘  └────┬─────┘
   │           │
   │           └──► Move to Next
   │                in Waitlist
   ▼
┌─────────────────┐
│  Process        │
│  Payment        │
│  (Pre-auth /    │
│   Charge)       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Success│  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Move to Next
   │              in Waitlist
   ▼
┌─────────────────┐
│  Issue Ticket   │
│  + Remove from  │
│  Waitlist       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Join Waitlist / เข้าร่วม Waitlist**
   - แสดงปุ่ม "Join Waitlist" เมื่อตั๋วหมด (Sold Out)
   - ผู้ใช้กรอก Email, เลือกประเภทตั๋ว, จำนวนที่ต้องการ
   - ระบบอาจขอ Pre-authorization บัตรเครดิต (เพื่อจ่ายอัตโนมัติ)
   - แจ้งตำแหน่งในคิว (Queue Position)

2. **Queue Management / จัดการคิว**
   - ใช้ FIFO (First In, First Out)
   - แสดงตำแหน่งปัจจุบันในคิว
   - อนุญาตให้ออกจาก Waitlist ได้ทุกเวลา
   - แจ้ง Estimated Wait Time (ถ้าคำนวณได้)

3. **Ticket Released / มีตั๋วว่าง**
   - ตั๋วว่างเมื่อมีการ Cancel, Refund, หรือ Transfer Failed
   - ระบบ Match ตั๋วว่างกับ Waitlist ตามลำดับ
   - ตรวจสอบว่า Ticket Type ตรงกับที่ Waitlister ต้องการ

4. **Notify & Auto-Purchase Timer / แจ้งเตือนและจับเวลาซื้อ**
   - ส่ง Notification (Email + Push + SMS) ไปยังผู้ที่ได้คิว
   - เริ่ม Timer 30 นาทีสำหรับการตัดสินใจ
   - หาก Pre-auth อยู่แล้ว → ตัดเงินอัตโนมัติ (ถ้าผู้ใช้ตั้งค่าไว้)
   - หากไม่ตอบรับภายในเวลา → ส่งต่อไปยังคนถัดไปในคิว

5. **Issue Ticket / ออกตั๋ว**
   - เมื่อชำระเงินสำเร็จ → ออก E-Ticket พร้อม QR Code
   - ลบออกจาก Waitlist
   - อัปเดตตำแหน่งคิวสำหรับคนที่เหลือ

---

### 8. Event Analytics Flow / Flow การวิเคราะห์อีเวนต์

```
┌─────────────────┐
│  Collect        │
│  Event Data     │
│  - Sales        │
│  - Check-ins    │
│  - Traffic      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Sales          │
│  Dashboard      │
│  - Total Sold   │
│  - Revenue      │
│  - By Type      │
│  - By Zone      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Revenue        │
│  Analytics      │
│  - Gross Rev    │
│  - Net Rev      │
│  - Refunds      │
│  - Fees         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Attendance     │
│  Rate           │
│  - Check-in %   │
│  - No-show %    │
│  - Peak Time    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Demographics   │
│  - Age Group    │
│  - Location     │
│  - Repeat       │
│    Attendees    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Marketing      │
│  ROI            │
│  - Channel      │
│    Performance  │
│  - Promo Code   │
│    Usage        │
│  - Conversion   │
│    Rate         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Export Report  │
│  - PDF          │
│  - CSV          │
│  - API          │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Collect Event Data / เก็บข้อมูลอีเวนต์**
   - รวบรวมข้อมูลจาก Transaction Log, Check-in Log, Traffic Log
   - เก็บข้อมูลแบบ Real-time ผ่าน Event Stream
   - รวมข้อมูลจากหลาย Source (Sales, Marketing, Check-in)

2. **Sales Dashboard / แดชบอร์ดยอดขาย**
   - แสดงจำนวนตั๋วที่ขายได้ vs เป้าหมาย
   - แยกตามประเภทตั๋ว (VIP, General, Early Bird)
   - แยกตาม Zone
   - แสดง Sales Trend (รายวัน, รายสัปดาห์)
   - แสดง Sell-through Rate (% ของตั๋วที่ขายได้)

3. **Revenue Analytics / วิเคราะห์รายได้**
   - Gross Revenue (รายได้รวม)
   - Net Revenue (หลังหักค่าธรรมเนียม, Refunds)
   - Average Ticket Price
   - Revenue by Ticket Type / Zone
   - Refund Amount และ Refund Rate

4. **Attendance Rate / อัตราการเข้าร่วม**
   - Check-in Rate: % ของผู้ที่ซื้อตั๋วแล้วมาจริง
   - No-show Rate: % ของผู้ที่ไม่มา
   - Peak Check-in Time: ช่วงเวลาที่มีคนเช็คอินมากที่สุด
   - Check-in Velocity: จำนวนคนเช็คอินต่อนาที

5. **Demographics / ข้อมูลเชิงประชากร**
   - กลุ่มอายุ (Age Group Distribution)
   - พื้นที่ที่มา (Geographic Distribution)
   - Repeat Attendees: ผู้ที่เคยเข้าร่วมอีเวนต์ก่อนหน้า
   - First-time vs Returning

6. **Marketing ROI / ผลตอบแทนการตลาด**
   - วัดผลแต่ละช่องทางการตลาด (Social Media, Email, Paid Ads)
   - วิเคราะห์การใช้ Promo Code (จำนวนใช้, ยอดส่วนลด)
   - Conversion Rate: ดูหน้าอีเวนต์ → ซื้อตั๋ว
   - Cost per Acquisition (CPA)

7. **Export Report / ส่งออกรายงาน**
   - รองรับ PDF, CSV, Excel
   - Scheduled Report (ส่งรายงานอัตโนมัติ)
   - API สำหรับ Integration กับ BI Tools (Tableau, Power BI)

---

## 📝 Notes / หมายเหตุเพิ่มเติม

### Scalability (High-Traffic On-Sale) / การรองรับปริมาณสูง

- ใช้ **Virtual Waiting Room** (คิวออนไลน์) เมื่อมีผู้เข้าถึงมากกว่า Threshold
- ใช้ **CDN** สำหรับ Static Content (Event Page, Images)
- ใช้ **Redis Cluster** สำหรับ Seat Lock และ Inventory Count
- ใช้ **Auto-scaling** Server สำหรับช่วง On-Sale
- ใช้ **Database Read Replicas** เพื่อกระจาย Load
- ออกแบบ **Eventual Consistency** สำหรับ Seat Map (ยอมรับ Delay เล็กน้อย)

### Anti-Bot / มาตรการป้องกัน Bot

- **CAPTCHA** (reCAPTCHA v3 / hCaptcha) สำหรับขั้นตอนสำคัญ
- **Rate Limiting** ต่อ IP, User, Device Fingerprint
- **Behavioral Analysis** วิเคราะห์พฤติกรรม (Click Speed, Mouse Movement)
- **Device Fingerprinting** ตรวจจับอุปกรณ์เดียวกันหลายบัญชี
- **Queue Randomization** สุ่มลำดับคิวเพื่อลดความได้เปรียบของ Bot
- **Proof of Work** บังคับให้ Client ทำ Computational Challenge

### Dynamic Pricing / ราคาแบบยืดหยุ่น

- ปรับราคาตาม **Demand** (ความต้องการสูง → ราคาสูงขึ้น)
- กำหนด **Price Floor** และ **Price Ceiling**
- ใช้ Algorithm พิจารณา: เวลาที่เหลือก่อนอีเวนต์, % ตั๋วที่ขายแล้ว, Historical Data
- แสดง **Price Transparency** ให้ผู้ซื้อเห็นว่าราคาอาจเปลี่ยนแปลง

### Integration / การเชื่อมต่อ

- **Venue System:** ข้อมูลสถานที่, Seat Map, Capacity
- **Payment Gateway:** Stripe, PayPal, PromptPay, TrueMoney
- **Notification:** Email (SendGrid), SMS (Twilio), Push (FCM/APNs)
- **Marketing:** Google Analytics, Facebook Pixel, UTM Tracking
- **Wallet:** Apple Wallet, Google Wallet สำหรับเก็บตั๋ว
- **Access Control:** Turnstile, RFID Wristband Integration
