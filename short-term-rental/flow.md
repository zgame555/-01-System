# Short-term Rental System Flow / Flow ระบบเช่าที่พักระยะสั้น (Airbnb-style)

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบเช่าที่พักระยะสั้น (แบบ Airbnb) ครอบคลุมกระบวนการลงประกาศของ Host การค้นหาของผู้เข้าพัก การจอง การชำระเงิน/Escrow การ Check-in/Check-out ระบบรีวิว การจ่ายเงินให้ Host และการจัดการทำความสะอาด

> **หมายเหตุ:** ระบบต้องมี Trust & Safety เป็นหลัก ทั้ง Identity Verification, Escrow Payment, Insurance Coverage และ Dispute Resolution

---

## 🔄 Core Flows / Flow หลัก

### 1. Host Listing Flow / Flow การลงประกาศของ Host

```
┌─────────────────┐
│  Host Signs Up  │
│  & Verifies     │
│  Identity       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Listing │
│  Step 1: Type   │
│  - Entire Place │
│  - Private Room │
│  - Shared Room  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Step 2: Details│
│  - Location     │
│  - Guests Max   │
│  - Bedrooms     │
│  - Bathrooms    │
│  - Amenities    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Step 3: Photos │
│  - Cover Photo  │
│  - Room Photos  │
│  - Min 5 Photos │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Step 4: Pricing│
│  - Nightly Rate │
│  - Weekly/Monthly│
│  - Cleaning Fee │
│  - Smart Pricing│
│    (AI-suggest) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Step 5: Rules  │
│  - House Rules  │
│  - Check-in Time│
│  - Cancellation │
│    Policy       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Step 6: Avail  │
│  - Calendar     │
│  - Min/Max Stay │
│  - Blocked Dates│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review &       │
│  Publish        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Host Signs Up / Host สมัครสมาชิก**
   - ลงทะเบียนและยืนยันตัวตน (ID + Selfie)
   - ยืนยันเบอร์โทรและอีเมล
   - ยอมรับเงื่อนไข Host Agreement

2. **Property Type / ประเภทที่พัก**
   - Entire Place: เช่าทั้งหลัง
   - Private Room: ห้องส่วนตัวในบ้าน Host
   - Shared Room: ห้องร่วมกับผู้อื่น

3. **Details / รายละเอียด**
   - ที่อยู่ (แสดงเป็นพื้นที่โดยประมาณ จนกว่าจะจอง)
   - จำนวนผู้เข้าพักสูงสุด, ห้องนอน, ห้องน้ำ
   - สิ่งอำนวยความสะดวก (WiFi, แอร์, สระว่ายน้ำ, ครัว)

4. **Photos / รูปภาพ**
   - อย่างน้อย 5 รูป (Cover + ห้องต่างๆ)
   - AI ตรวจคุณภาพรูป (ไม่เบลอ, มีแสงเพียงพอ)
   - แนะนำให้ถ่ายรูป Professional

5. **Pricing / การตั้งราคา**
   - ราคาต่อคืน + ค่าทำความสะอาด
   - ส่วนลดรายสัปดาห์/รายเดือน
   - Smart Pricing: AI แนะนำราคาตามอุปสงค์/เทศกาล

6. **Rules & Availability / กฎและปฏิทิน**
   - กฎบ้าน (สูบบุหรี์, สัตว์เลี้ยง, ปาร์ตี้)
   - เวลา Check-in/Check-out
   - นโยบายยกเลิก (Flexible/Moderate/Strict)
   - ตั้งค่าปฏิทินและวันที่บล็อค

---

### 2. Guest Search & Booking Flow / Flow การค้นหาและจอง

```
┌─────────────────┐
│  Guest Searches │
│  - Destination  │
│  - Dates        │
│  - Guests       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Filter Results │
│  - Price Range  │
│  - Type         │
│  - Amenities    │
│  - Superhost    │
│  - Rating       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  View Listing   │
│  - Photos       │
│  - Reviews      │
│  - Map Location │
│  - Price Detail │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Request to     │
│  Book / Instant │
│  Book           │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────────┐┌──────────┐
│Instant   ││Request   │
│Book      ││Booking   │
└────┬─────┘└────┬─────┘
     │           │
     │           ▼
     │     ┌──────────┐
     │     │Host      │
     │     │Approves/ │
     │     │Declines  │
     │     │(24 hrs)  │
     │     └────┬─────┘
     │     ┌────┴────┐
     │     │         │
     │     ▼         ▼
     │  ┌──────┐ ┌──────┐
     │  │Accept│ │Decline│
     │  └──┬───┘ └──┬───┘
     │     │        └──► Suggest Alternatives
     └─────┘
           │
           ▼
┌─────────────────┐
│  Payment        │
│  Processing     │
│  (Hold in       │
│   Escrow)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Booking        │
│  Confirmed!     │
│  - Confirm Code │
│  - Address      │
│  - Host Contact │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Guest Searches / ผู้เข้าพักค้นหา**
   - ระบุจุดหมาย, วันที่เข้า-ออก, จำนวนผู้เข้าพัก
   - แสดงผลบนแผนที่พร้อมราคา
   - รองรับ Flexible Dates (± 3 วัน)

2. **Filter / กรอง**
   - ช่วงราคา, ประเภทที่พัก, สิ่งอำนวยความสะดวก
   - Superhost Only, Minimum Rating
   - Instant Book Available

3. **View Listing / ดูรายละเอียด**
   - ภาพถ่าย, รีวิว, ตำแหน่งบนแผนที่
   - Price Breakdown (ค่าที่พัก + ค่าทำความสะอาด + Service Fee)
   - ปฏิทินว่างและวิธี Check-in

4. **Booking Type / ประเภทการจอง**
   - Instant Book: จองได้ทันทีไม่ต้องรอ Host อนุมัติ
   - Request: ส่งคำขอ → Host มี 24 ชม. ตอบรับ/ปฏิเสธ

5. **Payment / ชำระเงิน**
   - หักเงินจากบัตร แต่ Hold ไว้ใน Escrow
   - ยังไม่จ่ายให้ Host จนกว่า Guest Check-in
   - รองรับ Split Payment (จ่ายครึ่ง/เต็ม)

6. **Booking Confirmed / ยืนยันการจอง**
   - ได้รับ Confirmation Code
   - เปิดเผยที่อยู่แน่นอน
   - เปิดช่อง Chat ระหว่าง Host-Guest

---

### 3. Payment & Escrow Flow / Flow การชำระเงินและ Escrow

```
┌─────────────────┐
│  Guest Books    │
│  & Pays         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Charge Guest   │
│  - Room Total   │
│  - Cleaning Fee │
│  - Service Fee  │
│  - Tax          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Hold in Escrow │
│  (Platform      │
│   Account)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Guest Checks   │
│  In             │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  24 hrs After   │
│  Check-in:      │
│  Release to Host│
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│No    │  │Dispute   │
│Issue │  │Filed     │
└──┬───┘  └────┬─────┘
   │           └──► Hold Until Resolved
   ▼
┌─────────────────┐
│  Release to     │
│  Host Payout    │
│  Account        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Charge Guest / เรียกเก็บเงิน**
   - คำนวณ: ค่าห้อง × จำนวนคืน + Cleaning Fee + Service Fee + ภาษี
   - หักจากบัตรเครดิต/PayPal/E-Wallet
   - ส่ง Invoice ทาง Email

2. **Escrow / เก็บไว้ในบัญชีกลาง**
   - เงินเข้า Platform Escrow Account
   - ยังไม่ส่งให้ Host
   - ป้องกันการฉ้อโกงทั้งสองฝ่าย

3. **Check-in Trigger / เมื่อ Guest Check-in**
   - ยืนยันว่า Guest เข้าพักจริง
   - เริ่มนับ 24 ชม. Dispute Window

4. **Release / ปล่อยเงิน**
   - ไม่มี Dispute: ปล่อยเงินให้ Host
   - มี Dispute: Hold ไว้จนกว่าจะตกลงกันได้
   - หัก Platform Commission (เช่น 3% จาก Host)

---

### 4. Check-in / Check-out Flow / Flow การ Check-in และ Check-out

```
┌─────────────────┐
│  Before Check-in│
│  (Day Before)   │
│  - Reminder     │
│  - Directions   │
│  - WiFi/Code    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check-in       │
│  Method         │
│  - Self (Keybox)│
│  - Smart Lock   │
│  - Meet Host    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Guest Arrives  │
│  & Confirms     │
│  Check-in       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│All   │  │Issue     │
│Good  │  │Found     │
└──┬───┘  └────┬─────┘
   │           └──► Report to Host/Support
   ▼
┌─────────────────┐
│  Stay Duration  │
│  - Support 24/7 │
│  - Messaging    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check-out      │
│  - Follow       │
│    Instructions │
│  - Lock Up      │
│  - Return Keys  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Host Inspects  │
│  Property       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Good  │  │Damage    │
└──┬───┘  └────┬─────┘
   │           └──► File Damage Claim
   ▼
┌─────────────────┐
│  Trigger        │
│  Cleaning &     │
│  Review Prompt  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Before Check-in / ก่อน Check-in**
   - ส่ง Reminder 24 ชม. ก่อน
   - ส่งเส้นทาง, รหัสเข้า, WiFi Password
   - House Manual ดิจิทัล

2. **Check-in Method / วิธี Check-in**
   - Self Check-in: Lockbox / Keypad Code
   - Smart Lock: ปลดล็อคผ่าน App
   - Meet Host: Host มาต้อนรับ

3. **Guest Confirms / Guest ยืนยัน**
   - ยืนยันเข้าพักผ่าน App
   - แจ้งปัญหาทันทีถ้าไม่ตรงตามที่ประกาศ
   - Support 24/7 สำหรับปัญหาเร่งด่วน

4. **Stay Duration / ระหว่างเข้าพัก**
   - Chat กับ Host ได้ตลอดเวลา
   - แจ้งปัญหาผ่าน App
   - ขอ Late Check-out (ถ้า Host อนุญาต)

5. **Check-out / เช็คเอาท์**
   - ทำตามคำแนะนำ (ทิ้งขยะ, ปิดไฟ, ล็อคประตู)
   - คืนกุญแจ/บัตร (ถ้ามี)
   - ยืนยัน Check-out ผ่าน App

6. **Host Inspection / Host ตรวจสอบ**
   - ตรวจสอบทรัพย์สินภายใน 24-48 ชม.
   - ถ้ามีความเสียหาย: เปิด Damage Claim
   - เรียกค่าเสียหายจาก Guest/ประกัน

---

### 5. Review Flow / Flow ระบบรีวิว

```
┌─────────────────┐
│  After Checkout │
│  (Both Prompted)│
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────────┐┌──────────┐
│Guest     ││Host      │
│Reviews   ││Reviews   │
│Host      ││Guest     │
└────┬─────┘└────┬─────┘
     │           │
     ▼           ▼
┌──────────┐┌──────────┐
│Rate 1-5  ││Rate 1-5  │
│- Clean   ││- Communic│
│- Accuracy││- Clean   │
│- Communic││- Rules   │
│- Location││          │
│- Value   ││          │
│+ Comment ││+ Comment │
└────┬─────┘└────┬─────┘
     │           │
     └─────┬─────┘
           │
           ▼
┌─────────────────┐
│  Both Reviews   │
│  Hidden Until   │
│  Both Submit    │
│  (or 14 days)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Publish        │
│  Simultaneously │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update         │
│  Average Rating │
│  & Superhost    │
│  Eligibility    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Prompt Review / เชิญให้รีวิว**
   - ทั้ง Guest และ Host ได้รับแจ้งเตือนหลัง Check-out
   - มีเวลา 14 วันในการเขียนรีวิว
   - Reminder วันที่ 3, 7, 12

2. **Guest Reviews Host / Guest รีวิว Host**
   - ให้คะแนน 1-5 ดาว (Cleanliness, Accuracy, Communication, Location, Value)
   - เขียน Comment
   - รีวิวส่วนตัวถึง Host (ไม่เผยแพร่)

3. **Host Reviews Guest / Host รีวิว Guest**
   - ให้คะแนน 1-5 ดาว (Communication, Cleanliness, House Rules)
   - เขียน Comment
   - แนะนำ/ไม่แนะนำ Guest

4. **Double-Blind / ซ่อนจนกว่าทั้งคู่รีวิว**
   - ทั้ง 2 รีวิวซ่อนจนกว่าทั้งคู่จะส่ง (หรือครบ 14 วัน)
   - ป้องกัน Retaliation Reviews
   - เปิดเผยพร้อมกัน

5. **Update Ratings / อัปเดตคะแนน**
   - คำนวณ Average Rating ใหม่
   - อัปเดตสถานะ Superhost (>= 4.8, >= 10 reviews, ...)
   - แสดงบน Listing

---

### 6. Host Payout Flow / Flow การจ่ายเงินให้ Host

```
┌─────────────────┐
│  Guest          │
│  Checks In      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  24 hrs After   │
│  Check-in       │
│  (No Dispute)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Host Earnings  │
│  - Room Revenue │
│  - Cleaning Fee │
│  - Host Fee (3%)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Deduct         │
│  - Host Service │
│    Fee          │
│  - Tax (WHT)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Transfer to    │
│  Host Payout    │
│  Method         │
│  - Bank Transfer│
│  - PayPal       │
│  - E-Wallet     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Payout         │
│  Completed      │
│  (1-5 biz days) │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Trigger / เงื่อนไขจ่าย**
   - 24 ชม. หลัง Guest Check-in
   - ไม่มี Dispute จาก Guest

2. **Calculate Earnings / คำนวณรายได้**
   - รายได้ค่าห้อง × จำนวนคืน
   - บวกค่าทำความสะอาด (100% ให้ Host)
   - หัก Host Service Fee (เช่น 3%)

3. **Deduct / หักค่าธรรมเนียม**
   - Host Service Fee
   - ภาษีหัก ณ ที่จ่าย (Withholding Tax)
   - หักหนี้ค้าง (ถ้ามี)

4. **Transfer / โอนเงิน**
   - โอนเข้าบัญชีธนาคาร, PayPal, หรือ E-Wallet
   - ใช้เวลา 1-5 วันทำการ
   - แจ้ง Host เมื่อโอนสำเร็จ

---

### 7. Cleaning Management Flow / Flow การจัดการทำความสะอาด

```
┌─────────────────┐
│  Guest Checks   │
│  Out            │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auto-Notify    │
│  Cleaning Team  │
│  or Cleaner     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Cleaner        │
│  Accepts Job    │
│  & Arrives      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Clean & Restock│
│  - Deep Clean   │
│  - Linens       │
│  - Amenities    │
│  - Inspect      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Photo Evidence │
│  Checklist Done │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Mark as Ready  │
│  for Next Guest │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Pay Cleaner    │
│  (Per Job)      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Auto-Notify / แจ้งอัตโนมัติ**
   - ระบบแจ้งทีมทำความสะอาดเมื่อ Guest Check-out
   - ระบุเวลาต้องเสร็จ (ก่อน Guest ถัดไป Check-in)
   - แสดง Turnaround Time

2. **Accept & Arrive / รับงานและเดินทาง**
   - Cleaner รับงานผ่าน App
   - รายงานเวลาเดินทางถึง
   - เข้าถึงด้วยรหัส/กุญแจ

3. **Clean & Restock / ทำความสะอาดและเติมของ**
   - ทำตาม Checklist มาตรฐาน
   - เปลี่ยนผ้าปูที่นอน, ผ้าขนหนู
   - เติม Amenities (สบู่, แชมพู, กาแฟ)
   - ตรวจสอบอุปกรณ์ทำงานปกติ

4. **Photo Evidence / ถ่ายรูปหลักฐาน**
   - ถ่ายรูปทุกห้องหลังทำเสร็จ
   - ติ๊ก Checklist ครบทุกรายการ
   - แจ้งปัญหาที่พบ (ถ้ามี)

5. **Mark Ready / ทำเครื่องหมายพร้อม**
   - อัปเดตสถานะเป็น "Ready"
   - แจ้ง Host ว่าพร้อมรับ Guest ถัดไป

6. **Pay Cleaner / จ่ายเงิน Cleaner**
   - จ่ายตามงาน (Per Job/Per Hour)
   - คำนวณอัตโนมัติตาม Cleaning Fee
   - จ่ายรายสัปดาห์/รายเดือน

---

## 📝 Notes / หมายเหตุ

### Error Handling / การจัดการข้อผิดพลาด

- ทุก Flow ต้องมี Error Handling ครบถ้วน
- Payment Failed: Retry + แจ้ง Guest ให้เปลี่ยนวิธีชำระ
- Double Booking: ป้องกันด้วย Optimistic Locking + Conflict Resolution
- Host No-show: Rebook ให้ Guest ฟรี + ลงโทษ Host
- Guest No-show: ไม่คืนเงิน (ตามนโยบายยกเลิก)

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- ใช้ Elasticsearch + Geo-spatial สำหรับ Search
- ใช้ CDN สำหรับรูปภาพ Listing
- ใช้ Cache สำหรับ Search Results ยอดนิยม
- ใช้ Calendar Sync (iCal) ป้องกัน Double Booking
- Real-time Messaging ผ่าน WebSocket
- Queue สำหรับ Payment Processing และ Notifications

### Security Considerations / ข้อควรพิจารณาด้านความปลอดภัย

- Identity Verification สำหรับทั้ง Host และ Guest
- Escrow Payment ป้องกันการฉ้อโกง
- PCI DSS Compliance สำหรับ Payment
- ไม่เปิดเผยที่อยู่จนกว่าจะจองสำเร็จ
- Trust Score ตาม Verified Status + Reviews
- Insurance Coverage สำหรับ Host (Host Protection)
- Content Moderation สำหรับ Listing และ Reviews

### Integration Points / จุดเชื่อมต่อกับระบบอื่น

- Payment Gateway (Stripe, PayPal, Omise)
- Map/Location Service (Google Maps, Mapbox)
- Smart Lock API (August, Yale, Igloohome)
- Calendar Sync (Google Calendar, iCal, Airbnb, Booking.com)
- Insurance Provider API
- Tax Authority สำหรับ Tax Reporting
- Cleaning Service Platform

---

**Last Updated:** February 24, 2026
