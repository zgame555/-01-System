# Hotel Booking System Flow / Flow ระบบจองโรงแรม

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบจองโรงแรม (Hotel Booking System) ครอบคลุมกระบวนการสำคัญต่างๆ ตั้งแต่การลงทะเบียนโรงแรม, การค้นหาห้องว่าง, การจอง, การจัดการ Channel, Check-in/Check-out, Revenue Management, การทำความสะอาด, การสื่อสารกับแขก และการยกเลิก/แก้ไข

---

## 🔄 Core Flows / Flow หลัก

### 1. Property Onboarding Flow / Flow การลงทะเบียนโรงแรม

```
┌─────────────────┐
│  Hotel          │
│  Registration   │
│  (Basic Info)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify         │
│  Business       │
│  License &      │
│  Documents      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Request Resubmission
   │
   ▼
┌─────────────────┐
│  Define Room    │
│  Types          │
│  (Standard/     │
│   Deluxe/Suite) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Amenities  │
│  (WiFi/Pool/    │
│   Gym/Spa/      │
│   Parking)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Upload Photos  │
│  (Room/Lobby/   │
│   Facilities)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Rate    │
│  Plans          │
│  (Standard/     │
│   Flexible/     │
│   Non-refund)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Setup          │
│  Availability   │
│  Calendar       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Quality Review │
│  & Approval     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Approve│  │Reject   │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Return with Feedback
   │
   ▼
┌─────────────────┐
│  Go Live on     │
│  Platform       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Hotel Registration / ลงทะเบียนโรงแรม**
   - กรอกข้อมูลพื้นฐาน: ชื่อ, ที่อยู่, ประเภท (Hotel/Resort/Hostel/Villa)
   - ระบุ Star Rating, Check-in/Check-out Time
   - กรอกข้อมูลติดต่อ, ข้อมูลการเงิน (Bank Account)

2. **Verify Business License / ตรวจสอบใบอนุญาตธุรกิจ**
   - อัปโหลดใบอนุญาตประกอบธุรกิจโรงแรม
   - ทะเบียนการค้า, ใบอนุญาต ท.ท.ท. (กรณีไทย)
   - ตรวจสอบเอกสารโดยทีมงาน

3. **Define Room Types / กำหนดประเภทห้อง**
   - Standard, Superior, Deluxe, Suite, Family, Connecting
   - ระบุจำนวนห้องแต่ละประเภท (Inventory)
   - กำหนดรายละเอียด: ขนาดห้อง, จำนวนเตียง, ผู้เข้าพักสูงสุด, วิว

4. **Set Amenities / กำหนดสิ่งอำนวยความสะดวก**
   - สิ่งอำนวยความสะดวกในห้อง: WiFi, TV, Mini-bar, Safe, Balcony
   - สิ่งอำนวยความสะดวกโรงแรม: Pool, Gym, Spa, Restaurant, Parking
   - บริการ: Room Service, Laundry, Airport Transfer, Concierge

5. **Upload Photos / อัปโหลดรูปภาพ**
   - รูปห้องพัก (อย่างน้อย 5 รูป/ประเภท)
   - รูป Lobby, สระว่ายน้ำ, ร้านอาหาร, สิ่งอำนวยความสะดวก
   - รูปมุมกว้าง (Exterior)
   - ตรวจสอบคุณภาพรูป (ขั้นต่ำ 1920x1080px)

6. **Create Rate Plans / สร้างแผนราคา**
   - Standard Rate: ยกเลิกฟรีภายใน 24-48 ชม.
   - Flexible Rate: ยกเลิกฟรีจนถึงวันก่อน Check-in
   - Non-refundable Rate: ราคาถูกกว่า ไม่คืนเงิน
   - กำหนดราคาตามฤดูกาล (Peak / Off-Peak)
   - กำหนดราคาตามวัน (Weekday / Weekend)

7. **Setup Availability Calendar / ตั้งค่าปฏิทินห้องว่าง**
   - กำหนดจำนวนห้องว่างแต่ละวัน
   - Block วันที่ไม่เปิดขาย
   - ตั้ง Minimum/Maximum Stay
   - ตั้ง Cut-off Time (ปิดรับจองล่วงหน้ากี่ชม.)

8. **Go Live / เปิดใช้งาน**
   - ทีม Quality Review ตรวจสอบข้อมูลและรูปภาพ
   - อนุมัติหรือส่งกลับแก้ไข
   - เมื่ออนุมัติ: โรงแรมปรากฏในผลค้นหา

---

### 2. Search & Availability Flow / Flow การค้นหาและตรวจสอบห้องว่าง

```
┌─────────────────┐
│  User Searches  │
│  (Location/     │
│   Date/Guests)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Query          │
│  Availability   │
│  Engine         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Room     │
│  Inventory      │
│  per Night      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply Filters  │
│  (Price/Star/   │
│   Amenity/      │
│   Review Score) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Sort Results   │
│  (Price/Rating/ │
│   Distance/     │
│   Popularity)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Display        │
│  Results        │
│  (List/Map View)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Show Rate      │
│  Calendar       │
│  (Price per     │
│   Night View)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Hotel   │
│  & View Details │
│  (Photos/       │
│   Reviews/Map)  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **User Searches / ผู้ใช้ค้นหา**
   - กรอก: สถานที่, วัน Check-in / Check-out, จำนวนผู้เข้าพัก, จำนวนห้อง
   - Autocomplete สำหรับชื่อเมือง, โรงแรม, สถานที่สำคัญ
   - รองรับ Flexible Dates (±3 วัน)

2. **Query Availability Engine / ค้นหาจากระบบ**
   - Query จาก Availability Database
   - ตรวจสอบห้องว่างแต่ละคืน (ต้องว่างทุกคืนในช่วง)
   - ดึงราคาจาก Rate Plan ที่ตรงกับเงื่อนไข

3. **Check Room Inventory / ตรวจสอบจำนวนห้อง**
   - ดึง Allotment / Inventory ของแต่ละ Room Type
   - หัก Rooms ที่จองแล้ว
   - ตรวจสอบ Overbooking Buffer (ถ้ามี)

4. **Apply Filters / ใช้ตัวกรอง**
   - ช่วงราคา, Star Rating, Review Score
   - ประเภทที่พัก (Hotel, Resort, Villa, Hostel)
   - สิ่งอำนวยความสะดวก (Pool, WiFi, Breakfast, Parking)
   - นโยบาย (Free Cancel, Pay at Hotel)

5. **Sort Results / เรียงลำดับผลลัพธ์**
   - ราคาต่ำสุด / สูงสุด
   - Review Score / Star Rating
   - ระยะทางจากจุดสำคัญ
   - Popularity (Booking Volume)
   - Best Value (Quality-Price Ratio)

6. **Display Results / แสดงผลลัพธ์**
   - List View: แสดงรายการโรงแรมพร้อมรูปภาพ, ราคา, Rating
   - Map View: แสดงตำแหน่งโรงแรมบนแผนที่
   - แสดง Deal Tags (Limited Time, Members Only, Free Breakfast)

7. **Show Rate Calendar / แสดงปฏิทินราคา**
   - แสดงราคาแต่ละคืนตลอดทั้งเดือน
   - ไฮไลท์วันที่ราคาถูก / แพง
   - แสดง Minimum Stay Requirements

8. **Select Hotel & View Details / เลือกโรงแรมและดูรายละเอียด**
   - Photo Gallery, Room Details, Amenities
   - Guest Reviews (Rating Breakdown)
   - Location Map, Nearby Attractions
   - ข้อมูลนโยบาย (Cancellation, Payment)

---

### 3. Booking Flow / Flow การจอง

```
┌─────────────────┐
│  Select Room    │
│  Type & Rate    │
│  Plan           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Enter Guest    │
│  Details        │
│  (Name/Email/   │
│   Phone)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Special        │
│  Requests       │
│  (High Floor/   │
│   Early Check-in│
│   /Extra Bed)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Price          │
│  Breakdown      │
│  (Room + Tax +  │
│   Fees + Add-on)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Payment │
│  Method         │
│  (Card/Wallet/  │
│   Pay at Hotel) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Process        │
│  Payment        │
│  (Charge/       │
│   Pre-auth)     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Success│  │Failed    │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Retry / Change Payment
   │
   ▼
┌─────────────────┐
│  Lock Room      │
│  Inventory      │
│  (Deduct Stock) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Booking        │
│  Confirmation   │
│  (Email + App)  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Select Room Type & Rate Plan / เลือกประเภทห้องและแผนราคา**
   - เลือก Room Type ที่ต้องการ
   - เลือก Rate Plan (Flexible, Non-refundable, Package)
   - เลือก Add-ons (Breakfast, Airport Transfer, Spa Package)
   - แสดง Total Price Preview

2. **Enter Guest Details / กรอกข้อมูลแขก**
   - ชื่อ-นามสกุล, อีเมล, เบอร์โทร
   - สัญชาติ, หมายเลขพาสปอร์ต (สำหรับต่างชาติ)
   - ข้อมูล Loyalty Member (ถ้ามี)
   - กรอกข้อมูลแขกเพิ่มเติม (กรณีหลายห้อง)

3. **Special Requests / คำขอพิเศษ**
   - ห้องชั้นสูง, ห้องติดกัน, เตียงเสริม
   - Early Check-in, Late Check-out
   - เปลที่นอนเด็ก, หมอนเพิ่ม
   - ความต้องการด้านอาหาร (Halal, Vegetarian)
   - Accessibility Requirements

4. **Price Breakdown / รายละเอียดราคา**
   - Room Rate × จำนวนคืน
   - Tax (VAT, City Tax, Tourism Tax)
   - Service Charge
   - Add-on Costs (Breakfast, Transfer)
   - Discount / Promo Code
   - แสดง Total Amount ที่ต้องชำระ

5. **Select Payment Method / เลือกวิธีชำระเงิน**
   - Credit/Debit Card (Pre-authorization)
   - Digital Wallet (PayPal, Apple Pay)
   - Pay at Hotel (Cash/Card upon arrival)
   - Bank Transfer (สำหรับ Group Booking)

6. **Process Payment / ดำเนินการชำระเงิน**
   - Full Charge: เรียกเก็บเต็มจำนวน (Non-refundable)
   - Pre-authorization: จองวงเงิน (Flexible)
   - Deposit: เก็บเงินมัดจำ (คืนเดือนแรก)
   - 3D Secure Authentication

7. **Lock Room Inventory / ล็อกห้องว่าง**
   - หักจำนวนห้องจาก Inventory ทันที
   - อัปเดตข้อมูลไปยัง Channel Manager
   - ซิงค์กับ PMS (Property Management System)

8. **Generate Booking Confirmation / สร้างยืนยันการจอง**
   - Booking Reference Number
   - ส่ง Confirmation Email พร้อมรายละเอียด
   - ส่ง Push Notification (ผ่าน App)
   - สร้าง Calendar Event (iCal)

---

### 4. Channel Manager Flow / Flow ระบบจัดการช่องทางขาย

```
┌─────────────────┐
│  Hotel Updates  │
│  Inventory/Rate │
│  in PMS         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Channel        │
│  Manager        │
│  Receives       │
│  Update         │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────┐
│  Sync to All Connected OTAs        │
│                                     │
│  ┌──────────┐  ┌──────────┐        │
│  │Booking   │  │Agoda     │        │
│  │.com      │  │          │        │
│  └──────────┘  └──────────┘        │
│  ┌──────────┐  ┌──────────┐        │
│  │Expedia   │  │Direct    │        │
│  │          │  │Website   │        │
│  └──────────┘  └──────────┘        │
└────────┬────────────────────────────┘
         │
         ▼
┌─────────────────┐
│  Rate Parity    │
│  Check          │
│  (Same Rate     │
│   Across OTAs)  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Parity│  │Violation │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Alert & Auto-adjust
   │
   ▼
┌─────────────────┐
│  Receive        │
│  Booking from   │
│  OTA            │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Import Booking │
│  to PMS         │
│  (Map Guest/    │
│   Room/Rate)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update         │
│  Availability   │
│  Across All     │
│  Channels       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Hotel Updates Inventory / โรงแรมอัปเดตข้อมูล**
   - โรงแรมปรับราคาหรือจำนวนห้องใน PMS
   - เปิด/ปิดห้องขายตามวันที่
   - ปรับ Restrictions (Min Stay, CTA, CTD)

2. **Channel Manager Receives Update / Channel Manager รับข้อมูล**
   - รับข้อมูลผ่าน API (Real-time)
   - Validate ข้อมูลก่อนส่งต่อ
   - Queue สำหรับ Batch Update (กรณี Bulk Changes)

3. **Sync to All Connected OTAs / ซิงค์ไปทุก OTA**
   - ส่ง Availability + Rate Update ไปยัง Booking.com, Agoda, Expedia
   - ส่งไปยัง Direct Booking Website
   - ส่งไปยัง GDS (Global Distribution System) สำหรับ Corporate
   - ใช้ API ของแต่ละ OTA (XML/JSON)

4. **Rate Parity Check / ตรวจสอบราคาเท่ากัน**
   - ตรวจสอบว่าราคาเท่ากันทุกช่องทาง (ตามข้อตกลง)
   - ตรวจจับ Rate Violation อัตโนมัติ
   - แจ้งเตือนและปรับราคาอัตโนมัติ (ถ้าเปิดใช้)

5. **Receive Booking from OTA / รับ Booking จาก OTA**
   - รับ Booking Notification ผ่าน API / Webhook
   - Parse ข้อมูล Booking (Guest, Room, Rate, Dates)
   - ตรวจสอบว่ามีห้องว่างจริง (Double-check)

6. **Import Booking to PMS / นำเข้า Booking สู่ PMS**
   - Map ข้อมูล Guest, Room Type, Rate Plan
   - สร้าง Reservation ใน PMS
   - กำหนด Source (OTA Name) สำหรับ Reporting

7. **Update Availability Across Channels / อัปเดตห้องว่างทุกช่องทาง**
   - หักห้องว่างจาก Inventory ทุก Channel
   - ซิงค์แบบ Real-time เพื่อป้องกัน Overbooking
   - Log ทุก Transaction สำหรับ Audit

---

### 5. Check-in / Check-out Flow / Flow การเช็คอิน / เช็คเอาท์

```
┌─────────────────┐
│  Pre-arrival    │
│  Communication  │
│  (Email/App     │
│   3 days before)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Online         │
│  Pre-Check-in   │
│  (ID Upload/    │
│   Preferences)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Guest Arrives  │
│  at Hotel       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Room           │
│  Assignment     │
│  (Based on      │
│   Preference/   │
│   Availability) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Issue Key Card │
│  / Mobile Key   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  In-Stay        │
│  Services       │
│  (Mini-bar/     │
│   Room Service/ │
│   Spa Booking)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check-out      │
│  Request        │
│  (On-time/Late) │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────────┐ ┌──────────┐
│On-time   │ │Late      │
│Check-out │ │Check-out │
└──┬───────┘ └──┬───────┘
   │             │
   │             └──► Apply Late Fee
   │
   ▼
┌─────────────────┐
│  Generate Final │
│  Bill           │
│  (Room + Extra  │
│   Charges)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Process        │
│  Payment &      │
│  Issue Receipt  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Pre-arrival Communication / การสื่อสารก่อนเข้าพัก**
   - ส่งอีเมล 3 วันก่อน Check-in (ข้อมูลโรงแรม, แผนที่)
   - เสนอ Upgrade, Spa Package, Airport Transfer
   - ส่ง Link สำหรับ Online Pre-Check-in

2. **Online Pre-Check-in / เช็คอินล่วงหน้าออนไลน์**
   - อัปโหลดบัตรประชาชน / หนังสือเดินทาง
   - กรอก Registration Card ออนไลน์
   - เลือก Preferences (ชั้น, วิว, หมอน)
   - ลด Queue ตอน Check-in จริง

3. **Guest Arrives / แขกมาถึง**
   - ยืนยันตัวตน (ID Verification)
   - รับ Credit Card สำหรับ Incidental Charges
   - แจ้งข้อมูลสำคัญ (WiFi, อาหารเช้า, สิ่งอำนวยความสะดวก)

4. **Room Assignment / จัดห้อง**
   - จัดห้องตาม Preference ที่ขอไว้
   - ตรวจสอบว่าห้อง Clean & Inspected
   - กรณี Upgrade: แจ้งแขกพร้อมเหตุผล
   - กรณี Overbooking: Walk-out Protocol (หาโรงแรมใกล้เคียง)

5. **Issue Key Card / Mobile Key / ออกบัตรห้อง**
   - สร้าง Key Card ที่เข้ารหัส
   - เปิดใช้ Mobile Key ผ่าน App (BLE/NFC)
   - กำหนดสิทธิ์เข้าถึง (ห้องพัก, ลิฟต์, Pool Area)

6. **In-Stay Services / บริการระหว่างเข้าพัก**
   - สั่ง Room Service ผ่าน App / โทร
   - บันทึก Mini-bar Consumption
   - จอง Spa, Restaurant, กิจกรรม
   - Charge ค่าบริการเข้า Folio ของแขก

7. **Check-out Request / ขอเช็คเอาท์**
   - Check-out ตามเวลา (ปกติ 12:00 น.)
   - Late Check-out: ตรวจสอบห้องว่างและคิดค่าบริการเพิ่ม
   - Express Check-out: Bill ส่งทางอีเมล, Key Drop

8. **Generate Final Bill / สร้างบิลสุดท้าย**
   - Room Charges (ตามจำนวนคืน)
   - Extra Charges (Mini-bar, Room Service, Spa)
   - Tax & Service Charge
   - หัก Deposit ที่จ่ายไว้ล่วงหน้า

9. **Process Payment & Issue Receipt / ชำระเงินและออกใบเสร็จ**
   - เรียกเก็บจาก Credit Card ที่ Pre-authorized
   - ชำระเงินสด / โอนเงิน (กรณี Pay at Hotel)
   - ออก Tax Invoice / Receipt
   - ส่ง Electronic Receipt ทางอีเมล

---

### 6. Revenue Management Flow / Flow การจัดการรายได้

```
┌─────────────────┐
│  Collect        │
│  Historical     │
│  Data           │
│  (Occupancy/    │
│   ADR/RevPAR)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Demand         │
│  Forecast       │
│  (ML Model)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Analyze        │
│  Market         │
│  Conditions     │
│  (Events/       │
│   Season/       │
│   Competitor)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Dynamic        │
│  Pricing        │
│  Calculation    │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────┐
│  Rate Adjustment Strategy           │
│                                     │
│  ┌──────────┐  ┌──────────┐        │
│  │High      │  │Low       │        │
│  │Demand    │  │Demand    │        │
│  │► Raise   │  │► Lower   │        │
│  │  Rate    │  │  Rate    │        │
│  └──────────┘  └──────────┘        │
│  ┌──────────┐  ┌──────────┐        │
│  │Last      │  │Long-term │        │
│  │Minute    │  │Advance   │        │
│  │► Discount│  │► Premium │        │
│  └──────────┘  └──────────┘        │
└────────┬────────────────────────────┘
         │
         ▼
┌─────────────────┐
│  Overbooking    │
│  Strategy       │
│  (Buffer 2-5%)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply Rates    │
│  to All         │
│  Channels       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Monitor &      │
│  Adjust         │
│  (Daily Review) │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Collect Historical Data / เก็บข้อมูลย้อนหลัง**
   - Occupancy Rate (อัตราเข้าพัก), ADR (Average Daily Rate)
   - RevPAR (Revenue Per Available Room)
   - Booking Lead Time, Cancellation Rate
   - ข้อมูลย้อนหลัง 2-3 ปี

2. **Demand Forecast / คาดการณ์ความต้องการ**
   - ใช้ ML Model วิเคราะห์ Pattern
   - คำนึงถึง: ฤดูกาล, วันหยุด, เทศกาล, Event ในพื้นที่
   - คาดการณ์ล่วงหน้า 30-90-365 วัน
   - ปรับ Forecast ตาม Booking Pace

3. **Analyze Market Conditions / วิเคราะห์สภาพตลาด**
   - ราคาคู่แข่ง (Competitor Rate Shopping)
   - Event ในพื้นที่ (Conference, Concert, Sport)
   - สภาพเศรษฐกิจ, Exchange Rate (สำหรับ International)
   - Flight/Airline Data

4. **Dynamic Pricing / ราคาแบบ Dynamic**
   - คำนวณราคาที่เหมาะสมตาม Demand-Supply
   - ใช้ Algorithm: Revenue Optimization, Yield Management
   - ปรับราคาอัตโนมัติหรือแนะนำให้ Revenue Manager

5. **Rate Adjustment Strategy / กลยุทธ์ปรับราคา**
   - High Demand: ขึ้นราคา, ปิด Discount, เพิ่ม Min Stay
   - Low Demand: ลดราคา, เสนอ Package, Flash Sale
   - Last Minute: ลดราคาเพื่อเติมห้องว่าง
   - Advance Booking: ราคาพิเศษสำหรับจองล่วงหน้า

6. **Overbooking Strategy / กลยุทธ์ Overbooking**
   - รับจองเกิน 2-5% ของ Inventory (ตาม Cancellation Rate)
   - คำนวณ Walk-out Cost vs Empty Room Cost
   - เตรียม Compensation สำหรับ Walk-out Guest

7. **Apply Rates to All Channels / ปรับราคาทุกช่องทาง**
   - ส่งราคาใหม่ผ่าน Channel Manager
   - ตรวจสอบ Rate Parity
   - อัปเดต Website, OTAs, GDS

8. **Monitor & Adjust / ติดตามและปรับปรุง**
   - Review Daily: Pickup (จำนวน Booking ใหม่)
   - วิเคราะห์ Conversion Rate ต่อ Channel
   - ปรับราคาตาม Real-time Data

---

### 7. Housekeeping Flow / Flow การทำความสะอาดห้องพัก

```
┌─────────────────┐
│  Guest          │
│  Check-out      │
│  Notification   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Room    │
│  Status to      │
│  "Dirty"        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign to      │
│  Housekeeper    │
│  (Auto/Manual)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Cleaning       │
│  Process        │
│  (Bed/Bath/     │
│   Amenities/    │
│   Vacuum)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Report         │
│  Issues         │
│  (Damage/       │
│   Missing/      │
│   Maintenance)  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│No    │  │Issue     │
│Issue │  │Found     │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Create Maintenance
   │              Request
   ▼
┌─────────────────┐
│  Supervisor     │
│  Inspection     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Pass  │  │Fail      │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Re-clean
   │
   ▼
┌─────────────────┐
│  Update Room    │
│  Status to      │
│  "Clean/Ready"  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Room Available │
│  for Next Guest │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Guest Check-out Notification / แจ้งเตือนแขกเช็คเอาท์**
   - PMS แจ้งเตือนอัตโนมัติเมื่อแขก Check-out
   - แจ้ง Early Departure (ออกก่อนกำหนด)
   - แจ้ง Stay-over (ต่อคืน ► ทำความสะอาดแบบ Turn-down)

2. **Update Room Status / อัปเดตสถานะห้อง**
   - Dirty: ต้องทำความสะอาด
   - In Progress: กำลังทำความสะอาด
   - Inspected: ตรวจสอบแล้ว
   - Clean/Ready: พร้อมรับแขก
   - Out of Order: ซ่อมบำรุง

3. **Assign to Housekeeper / มอบหมายให้แม่บ้าน**
   - Auto-assign ตาม Zone, Floor, Workload
   - Priority: Check-in วันนี้ > VIP > ทั่วไป
   - แสดง Task List บน Mobile App ของแม่บ้าน
   - ประมาณเวลาทำ: Checkout Room 30-45 นาที, Stay-over 15-20 นาที

4. **Cleaning Process / ขั้นตอนทำความสะอาด**
   - เปลี่ยนผ้าปูที่นอน, ปลอกหมอน, ผ้าเช็ดตัว
   - ทำความสะอาดห้องน้ำ
   - เติม Amenities (สบู่, แชมพู, กาแฟ)
   - ดูดฝุ่น, ถูพื้น, เช็ดกระจก
   - จัดเรียงเฟอร์นิเจอร์ตาม Standard

5. **Report Issues / รายงานปัญหา**
   - รายงานความเสียหาย (ผ้าม่าน, เฟอร์นิเจอร์)
   - รายงานของหาย (ผ้าขนหนู, รีโมท)
   - รายงาน Lost & Found ของแขก
   - สร้าง Maintenance Request อัตโนมัติ

6. **Supervisor Inspection / หัวหน้าตรวจสอบ**
   - ตรวจสอบ Spot Check (สุ่มตรวจ 20-30%)
   - ตรวจ VIP Rooms 100%
   - ใช้ Checklist มาตรฐาน
   - ถ้าไม่ผ่าน: ส่งกลับทำใหม่

7. **Update Room Status / อัปเดตสถานะ**
   - เปลี่ยนเป็น "Clean/Ready" ใน PMS
   - ห้องพร้อมสำหรับ Check-in ถัดไป
   - คำนวณ Turnaround Time (สำหรับ KPI)

---

### 8. Guest Communication Flow / Flow การสื่อสารกับแขก

```
┌─────────────────┐
│  Booking        │
│  Confirmed      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Pre-arrival    │
│  Email          │
│  (3-7 days      │
│   before)       │
│  ► Directions   │
│  ► Upsell       │
│  ► Pre-Check-in │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Day-of-Arrival │
│  Reminder       │
│  (Check-in Time/│
│   Contact Info) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Welcome        │
│  Message        │
│  (After         │
│   Check-in)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  In-Stay        │
│  Messaging      │
│  (Chat/         │
│   Concierge/    │
│   Request)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Mid-Stay       │
│  Satisfaction   │
│  Check          │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Happy │  │Issue     │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Service Recovery
   │              (Resolve + Compensate)
   ▼
┌─────────────────┐
│  Post-stay      │
│  Review Request │
│  (1 day after   │
│   Check-out)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Loyalty        │
│  Program        │
│  Invitation     │
│  & Future Offer │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Booking Confirmed / ยืนยันการจอง**
   - ส่ง Confirmation Email ทันที
   - รายละเอียดการจอง: วันที่, ห้อง, ราคา, นโยบายยกเลิก
   - แนบ Calendar Invite

2. **Pre-arrival Email / อีเมลก่อนเข้าพัก**
   - ส่ง 3-7 วันก่อน Check-in
   - แผนที่และวิธีเดินทาง
   - เสนอ Room Upgrade, Early Check-in, Airport Transfer
   - Link สำหรับ Online Pre-Check-in

3. **Day-of-Arrival Reminder / เตือนวันเข้าพัก**
   - ส่งเช้าวันที่ Check-in
   - แจ้งเวลา Check-in, ข้อมูลติดต่อ
   - แจ้งสถานะห้อง (พร้อม/กำลังเตรียม)

4. **Welcome Message / ข้อความต้อนรับ**
   - ส่งหลัง Check-in เสร็จ
   - รหัส WiFi, ข้อมูลอาหารเช้า
   - ข้อมูลสิ่งอำนวยความสะดวก
   - ช่องทางติดต่อ (Chat, Phone)

5. **In-Stay Messaging / ข้อความระหว่างเข้าพัก**
   - Real-time Chat ผ่าน App / WhatsApp
   - สั่ง Room Service, ขอบริการ
   - จองร้านอาหาร, กิจกรรม
   - แจ้งปัญหาและ Feedback

6. **Mid-Stay Satisfaction Check / สำรวจความพึงพอใจระหว่างพัก**
   - ส่ง Quick Survey (Rating 1-5) วันที่ 2
   - ถ้าได้คะแนนต่ำ: แจ้ง Duty Manager ทันที
   - Service Recovery: แก้ปัญหา + ชดเชย (Upgrade, F&B Credit)

7. **Post-stay Review Request / ขอรีวิวหลังเข้าพัก**
   - ส่ง 1 วันหลัง Check-out
   - ขอ Rating และ Written Review
   - แสดงบน Platform + ส่งไปยัง TripAdvisor, Google

8. **Loyalty & Future Offer / โปรแกรมสมาชิกและข้อเสนอ**
   - เชิญเข้าร่วม Loyalty Program
   - ส่ง Special Offer สำหรับ Repeat Booking
   - Birthday / Anniversary Promotion
   - Seasonal Campaign

---

### 9. Cancellation & Modification Flow / Flow การยกเลิกและแก้ไขการจอง

```
┌─────────────────┐
│  Guest Requests │
│  Cancel or      │
│  Modify         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Identify       │
│  Booking &      │
│  Rate Plan      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Cancel   │
│  Policy         │
└────────┬────────┘
         │
    ┌────┴──────────┐
    │               │
    ▼               ▼
┌──────────┐  ┌──────────────┐
│Free      │  │Charged       │
│Cancel    │  │Cancel        │
│(Within   │  │(Past         │
│ Policy)  │  │ Deadline)    │
└──┬───────┘  └──┬───────────┘
   │              │
   │              ▼
   │         ┌──────────────┐
   │         │ Calculate    │
   │         │ Cancellation │
   │         │ Fee          │
   │         │ (1 Night /   │
   │         │  Full Stay)  │
   │         └──┬───────────┘
   │            │
   └──────┬─────┘
          │
          ▼
┌─────────────────────────────────────┐
│  Action Type                        │
│                                     │
│  ┌──────────────┐ ┌──────────────┐  │
│  │ Cancel       │ │ Modify       │  │
│  │ ► Release    │ │ ► Change     │  │
│  │   Room       │ │   Dates/Room │  │
│  │ ► Refund     │ │ ► Recalculate│  │
│  └──────────────┘ └──────────────┘  │
└────────┬────────────────────────────┘
         │
         ▼
┌─────────────────┐
│  Process        │
│  Refund         │
│  (Full/Partial/ │
│   No Refund)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update         │
│  Inventory &    │
│  Notify Hotel   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send           │
│  Confirmation   │
│  (Cancel/       │
│   Modify)       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Guest Requests Cancel or Modify / แขกขอยกเลิกหรือแก้ไข**
   - ผ่าน App, Website, Email, หรือ Call Center
   - ระบุ Booking Reference Number
   - เลือก: ยกเลิก / เปลี่ยนวันที่ / เปลี่ยนห้อง / เปลี่ยนจำนวนแขก

2. **Identify Booking & Rate Plan / ระบุการจองและแผนราคา**
   - ดึงข้อมูล Booking จาก PMS
   - ตรวจสอบ Rate Plan ที่จองไว้ (Flexible / Non-refundable)
   - ตรวจสอบ Source (Direct / OTA)

3. **Check Cancel Policy / ตรวจสอบนโยบายยกเลิก**
   - **Free Cancellation**: ยกเลิกก่อนถึง Deadline (เช่น 48 ชม. ก่อน Check-in)
   - **Charged Cancellation**: ยกเลิกหลัง Deadline ► มีค่าปรับ
   - **Non-refundable**: ไม่คืนเงินไม่ว่ากรณีใด
   - ตรวจสอบ Force Majeure Policy (เหตุสุดวิสัย)

4. **Calculate Cancellation Fee / คำนวณค่าปรับ**
   - 1 คืนแรก (ค่าปรับมาตรฐาน)
   - เต็มจำนวน (Non-refundable / No Show)
   - ตามสัดส่วน (ยกเลิกบางคืน)

5. **Cancel or Modify / ยกเลิกหรือแก้ไข**
   - **ยกเลิก**: ปล่อยห้อง (Release Inventory), ดำเนินการ Refund
   - **แก้ไขวันที่**: ตรวจสอบห้องว่างในวันใหม่, คำนวณราคาใหม่
   - **แก้ไขห้อง**: ตรวจสอบ Availability, ปรับราคาตามห้องใหม่
   - **แก้ไขจำนวนแขก**: อาจเปลี่ยนประเภทห้อง

6. **Process Refund / ดำเนินการคืนเงิน**
   - Full Refund: คืนเต็มจำนวน (Free Cancellation)
   - Partial Refund: คืนบางส่วน (หักค่าปรับ)
   - No Refund: ไม่คืน (Non-refundable)
   - Refund ผ่านช่องทางเดิมที่ชำระ (3-14 วันทำการ)

7. **Update Inventory & Notify Hotel / อัปเดตห้องว่างและแจ้งโรงแรม**
   - เพิ่มห้องกลับเข้า Inventory
   - ซิงค์กับ Channel Manager
   - แจ้งโรงแรมเรื่องการยกเลิก/แก้ไข

8. **Send Confirmation / ส่งการยืนยัน**
   - ส่ง Cancellation Confirmation Email
   - ระบุ Refund Amount และ Timeline
   - อัปเดตสถานะใน App

---

## 📝 Notes / หมายเหตุ

### OTA Integration

| OTA | API Type | Sync Method |
|-----|----------|-------------|
| Booking.com | XML/JSON | Push + Pull |
| Agoda | XML | Push |
| Expedia | JSON | Push + Pull |
| Trip.com | JSON | Push |
| Airbnb | JSON/REST | Push + Webhook |

- ใช้ 2-Way Sync เพื่อรับ Booking และส่ง Availability
- Retry Mechanism สำหรับ Failed Sync (Max 5 Attempts)
- Monitor Sync Lag (ต้องน้อยกว่า 5 นาที)

### PMS (Property Management System)

- เป็นศูนย์กลางข้อมูลทั้งหมดของโรงแรม
- จัดการ: Reservations, Room Status, Guest Profile, Billing
- เชื่อมต่อกับ: Channel Manager, POS, Key Card System, Housekeeping App
- ข้อมูล Real-time สำหรับ Front Desk

### Channel Manager

- เป็นตัวกลางระหว่าง PMS กับ OTAs
- ป้องกัน Overbooking ด้วย Real-time Inventory Sync
- รองรับ Rate Plans หลายแบบ (BAR, Package, Member Rate)
- Pooled Inventory Model: ขายห้องเดียวกันทุก Channel

### Performance Considerations

- **Search Response Time**: < 2 วินาที (ใช้ Cache สำหรับ Popular Searches)
- **Booking Processing**: < 5 วินาที (ใช้ Async Payment Processing)
- **Availability Sync**: < 1 นาที (ใช้ Event-Driven Architecture)
- **Database**: PostgreSQL (Bookings) + Redis (Availability Cache) + Elasticsearch (Search)
- **Scalability**: Horizontal Scaling สำหรับ Search + Booking Services
- **Peak Handling**: Auto-scaling ช่วง High Season / Flash Sale
