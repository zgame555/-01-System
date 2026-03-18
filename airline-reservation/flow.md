# Airline Reservation System (GDS) Flow / Flow ระบบจองตั๋วเครื่องบิน

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบจองตั๋วเครื่องบิน (Global Distribution System) ครอบคลุมกระบวนการค้นหาเที่ยวบิน การคำนวณค่าโดยสาร การจอง (PNR) การเลือกที่นั่ง การชำระเงิน การออกตั๋ว การ Check-in และการ Boarding

> **หมายเหตุ:** ระบบต้องรองรับมาตรฐาน IATA (International Air Transport Association) รวมถึง NDC (New Distribution Capability) และ ONE Order

---

## 🔄 Core Flows / Flow หลัก

### 1. Flight Search Flow / Flow การค้นหาเที่ยวบิน

```
┌─────────────────┐
│  Passenger      │
│  Searches       │
│  - Origin       │
│  - Destination  │
│  - Date(s)      │
│  - Passengers   │
│  - Class        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Search Type    │
│  - One-way      │
│  - Round-trip   │
│  - Multi-city   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Query GDS /    │
│  Airline APIs   │
│  (Amadeus/Sabre/│
│   Travelport)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Aggregate &    │
│  Deduplicate    │
│  Results        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Display        │
│  Results        │
│  - Schedule     │
│  - Duration     │
│  - Stops        │
│  - Price        │
│  - Airline      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Filter & Sort  │
│  - Price        │
│  - Duration     │
│  - Departure    │
│  - Airline      │
│  - Stops        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Passenger Searches / ผู้โดยสารค้นหา**
   - ระบุต้นทาง-ปลายทาง (IATA Code: BKK, NRT)
   - เลือกวันเดินทาง (ขาไป/ขากลับ)
   - ระบุจำนวนผู้โดยสาร (ผู้ใหญ่/เด็ก/ทารก)
   - เลือกชั้นโดยสาร (Economy/Business/First)

2. **Search Type / ประเภทการค้นหา**
   - One-way: เที่ยวเดียว
   - Round-trip: ไป-กลับ
   - Multi-city: หลายเมือง

3. **Query GDS / สอบถาม GDS**
   - ส่ง Query ไปยัง Amadeus, Sabre, Travelport
   - หรือเชื่อมต่อ Airline NDC API โดยตรง
   - ค้นหาทั้งเที่ยวบินตรงและเชื่อมต่อ

4. **Aggregate Results / รวมผลลัพธ์**
   - รวมผลจากหลาย Source
   - ลบรายการซ้ำ
   - จัดรูปแบบเป็น Standard Format

5. **Display Results / แสดงผล**
   - ตารางบิน, ระยะเวลา, จำนวน Stop
   - ราคาแยกตาม Fare Class
   - สายการบินและ Alliance

6. **Filter & Sort / กรองและเรียง**
   - กรองตามราคา, ระยะเวลา, เวลาออก, สายการบิน
   - เรียงตามราคาต่ำสุด/เร็วสุด/แนะนำ

---

### 2. Fare Calculation Flow / Flow การคำนวณค่าโดยสาร

```
┌─────────────────┐
│  Select Flight  │
│  Option         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Fare     │
│  Rules          │
│  - Fare Class   │
│  - Availability │
│  - Min/Max Stay │
│  - Advance Purch│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Base Fare      │
│  Calculation    │
│  - Per Passenger│
│  - Per Segment  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add Taxes &    │
│  Surcharges     │
│  - Airport Tax  │
│  - Fuel Surchg  │
│  - VAT          │
│  - Insurance    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add Ancillary  │
│  (Optional)     │
│  - Baggage      │
│  - Meal         │
│  - Seat Select  │
│  - Lounge       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Total Price    │
│  Breakdown      │
│  ┌────────────┐ │
│  │Base:  5,000│ │
│  │Tax:   1,200│ │
│  │Bag:     500│ │
│  │Total: 6,700│ │
│  └────────────┘ │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Check Fare Rules / ตรวจสอบกฎค่าโดยสาร**
   - Fare Class (Y, B, M, H, ... สำหรับ Economy)
   - ตรวจที่นั่งว่าง (Availability) ใน Fare Class
   - เงื่อนไข Min/Max Stay
   - ต้องจองล่วงหน้ากี่วัน (Advance Purchase)

2. **Base Fare / ค่าโดยสารพื้นฐาน**
   - คำนวณต่อผู้โดยสาร (ผู้ใหญ่/เด็ก 75%/ทารก 10%)
   - คำนวณต่อ Segment (BKK→HKG, HKG→NRT)

3. **Taxes & Surcharges / ภาษีและค่าธรรมเนียม**
   - Airport Tax ขาออก/ขาเข้า
   - Fuel Surcharge (YQ/YR)
   - VAT
   - Travel Insurance (Optional)

4. **Ancillary / บริการเสริม**
   - กระเป๋าเพิ่ม (Extra Baggage)
   - อาหาร (Pre-order Meal)
   - เลือกที่นั่ง (Seat Selection Fee)
   - ห้องรับรอง (Lounge Access)

5. **Total Price / ราคารวม**
   - แสดง Breakdown ชัดเจน
   - แสดงสกุลเงิน (THB/USD)
   - แจ้งว่าราคาอาจเปลี่ยนจนกว่าจะชำระ

---

### 3. Booking (PNR) Flow / Flow การจอง

```
┌─────────────────┐
│  Passenger      │
│  Info Entry     │
│  - Full Name    │
│  - DOB / Gender │
│  - Passport No. │
│  - Contact      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate APIS  │
│  (Advance       │
│   Passenger     │
│   Info)         │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         └──► Correct Info
   ▼
┌─────────────────┐
│  Create PNR     │
│  (Passenger     │
│   Name Record)  │
│  - PNR Locator  │
│    (e.g. X7KP2M)│
│  - Itinerary    │
│  - Passenger(s) │
│  - Contact      │
│  - Ticketing TL │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Hold Seats     │
│  (Temporary     │
│   20-30 min)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add SSR        │
│  (Special       │
│   Service Req)  │
│  - Wheelchair   │
│  - Infant       │
│  - Dietary      │
│  - Unaccompanied│
│    Minor        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add Frequent   │
│  Flyer Number   │
│  (Optional)     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Passenger Info / กรอกข้อมูลผู้โดยสาร**
   - ชื่อ-สกุลตามหนังสือเดินทาง (SURNAME/GIVENNAME)
   - วันเกิด, เพศ
   - หมายเลขหนังสือเดินทาง + วันหมดอายุ
   - อีเมลและเบอร์โทร

2. **Validate APIS / ตรวจสอบข้อมูลผู้โดยสารล่วงหน้า**
   - ตรวจชื่อตรงกับ Passport
   - ตรวจ Passport ยังไม่หมดอายุ (6 เดือน)
   - ตรวจ Visa Requirement ปลายทาง

3. **Create PNR / สร้าง PNR**
   - สร้าง PNR Locator (6 ตัวอักษร เช่น X7KP2M)
   - บันทึก Itinerary ทั้งหมด
   - กำหนด Ticketing Time Limit (TL)

4. **Hold Seats / จองที่นั่งชั่วคราว**
   - ล็อคที่นั่งใน Inventory 20-30 นาที
   - ถ้าไม่ชำระภายในเวลา: ปล่อยที่นั่งคืน
   - Countdown Timer บนหน้าจอ

5. **Special Service Requests / คำขอพิเศษ**
   - รถเข็น (WCHR/WCHC)
   - ทารกบน Bassinet (INFT)
   - อาหารพิเศษ (VGML, KSML, ...)
   - เด็กเดินทางคนเดียว (UMNR)

6. **Frequent Flyer / สะสมไมล์**
   - ใส่หมายเลข Frequent Flyer
   - เชื่อม Alliance Partners (Star Alliance, oneworld, SkyTeam)

---

### 4. Seat Selection Flow / Flow การเลือกที่นั่ง

```
┌─────────────────┐
│  View Seat Map  │
│  - Aircraft Type│
│  - Configuration│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Seat Categories│
│  ┌────────────┐ │
│  │🟢 Free     │ │
│  │🟡 Extra Leg│ │
│  │🔵 Premium  │ │
│  │🔴 Occupied │ │
│  │⬜ Blocked  │ │
│  └────────────┘ │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Seat    │
│  per Passenger  │
│  per Segment    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Free  │  │Paid Seat │
│Seat  │  │(Extra    │
│      │  │ charge)  │
└──┬───┘  └────┬─────┘
   │           │
   └─────┬─────┘
         │
         ▼
┌─────────────────┐
│  Confirm Seat   │
│  Assignment     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **View Seat Map / ดูแผนผังที่นั่ง**
   - แสดง Seat Map ตามประเภทเครื่องบิน
   - สี/สัญลักษณ์แยกสถานะ
   - แสดงข้อมูลที่นั่ง (หน้าต่าง, ทางเดิน, Emergency Exit)

2. **Seat Categories / ประเภทที่นั่ง**
   - Free: ที่นั่งปกติ (ฟรี)
   - Extra Legroom: ที่นั่งขาขยาย (เพิ่มเงิน)
   - Premium: ที่นั่งพิเศษ (แถวหน้า, Exit Row)
   - Occupied/Blocked: ไม่สามารถเลือกได้

3. **Select per Segment / เลือกต่อ Segment**
   - เลือกให้ผู้โดยสารแต่ละคน
   - เลือกแต่ละ Segment (ขาไป/ขากลับ)
   - ระบบแนะนำที่นั่งติดกัน (กลุ่ม/ครอบครัว)

4. **Confirm / ยืนยัน**
   - ยืนยันที่นั่ง
   - เพิ่มค่าที่นั่งเข้ายอดรวม (ถ้ามี)
   - อัปเดต PNR

---

### 5. Payment & Ticketing Flow / Flow การชำระเงินและออกตั๋ว

```
┌─────────────────┐
│  Review Booking │
│  Summary        │
│  - Flights      │
│  - Passengers   │
│  - Seats        │
│  - Total Price  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Payment │
│  - Credit Card  │
│  - Bank Transfer│
│  - Installment  │
│  - Miles Redeem │
│  - Travel Agent │
│    Credit       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Process        │
│  Payment        │
│  (3D Secure)    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Success│ │Failed    │
└──┬───┘  └────┬─────┘
   │           └──► Retry / Change Method
   ▼
┌─────────────────┐
│  Issue E-Ticket │
│  - Ticket No.   │
│    (13-digit)   │
│  - Coupon per   │
│    Segment      │
│  - Fare Basis   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send           │
│  Confirmation   │
│  - Email        │
│  - SMS          │
│  - App          │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Review Booking / ตรวจสอบการจอง**
   - แสดงสรุปเที่ยวบิน, ผู้โดยสาร, ที่นั่ง
   - แสดง Price Breakdown
   - ยืนยันก่อนชำระ

2. **Payment / ชำระเงิน**
   - บัตรเครดิต/เดบิต (3D Secure)
   - โอนเงินผ่านธนาคาร
   - ผ่อนชำระ (Installment)
   - แลกไมล์ (Miles + Cash)
   - เครดิตตัวแทนท่องเที่ยว

3. **Issue E-Ticket / ออก E-Ticket**
   - สร้าง Ticket Number (13 หลัก: 217-1234567890)
   - สร้าง Coupon ต่อ Segment
   - บันทึก Fare Basis Code

4. **Send Confirmation / ส่งยืนยัน**
   - E-Ticket Itinerary Receipt ทาง Email
   - SMS ยืนยัน PNR
   - บันทึกใน App (Manage Booking)

---

### 6. Online Check-in Flow / Flow การ Check-in ออนไลน์

```
┌─────────────────┐
│  Check-in Opens │
│  (24-48 hrs     │
│   before depart)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Passenger      │
│  Enters PNR /   │
│  Ticket No.     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify         │
│  Travel Docs    │
│  - Passport     │
│  - Visa         │
│  - Health Cert  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│ OK   │  │Missing   │
│      │  │Documents │
└──┬───┘  └────┬─────┘
   │           └──► Alert & Guide
   ▼
┌─────────────────┐
│  Confirm / Change│
│  Seat           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add Baggage    │
│  (Last Chance)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Boarding Pass  │
│  - QR Code      │
│  - Gate Info    │
│  - Sequence No. │
└────────┬────────┘
         │
    ┌────┴──────────┐
    │               │
    ▼               ▼
┌──────────┐  ┌──────────┐
│Mobile    │  │Print     │
│Boarding  │  │at Kiosk/ │
│Pass      │  │Home      │
└──────────┘  └──────────┘
```

**ขั้นตอนการทำงาน:**

1. **Check-in Opens / เปิด Check-in**
   - เปิดก่อนเดินทาง 24-48 ชม. (แล้วแต่สายการบิน)
   - แจ้งเตือนผู้โดยสารอัตโนมัติ
   - ปิดก่อนเดินทาง 1-3 ชม.

2. **Enter PNR / กรอก PNR**
   - ใส่ PNR Locator + นามสกุล
   - หรือ Ticket Number
   - หรือล็อกอินผ่าน Account

3. **Verify Travel Documents / ตรวจเอกสารเดินทาง**
   - ตรวจ Passport ตาม TIMATIC Database
   - ตรวจ Visa Requirement
   - ตรวจเอกสารสุขภาพ (ถ้าจำเป็น)

4. **Seat Confirmation / ยืนยันที่นั่ง**
   - ยืนยันที่นั่งที่เลือกไว้
   - หรือเปลี่ยนที่นั่ง (ถ้ามีว่าง)
   - Upgrade Offer (ถ้ามี)

5. **Baggage / กระเป๋า**
   - ซื้อ Baggage เพิ่ม (โอกาสสุดท้าย)
   - ได้ราคาถูกกว่าซื้อที่สนามบิน

6. **Boarding Pass / บัตรผ่านขึ้นเครื่อง**
   - สร้าง QR Code / Barcode
   - ระบุ Gate, Boarding Time, Sequence Number
   - Mobile Boarding Pass หรือพิมพ์

---

### 7. Boarding Flow / Flow การ Boarding

```
┌─────────────────┐
│  Gate Opens     │
│  (30-45 min     │
│   before depart)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Boarding       │
│  Sequence       │
│  1. First/Biz   │
│  2. Priority    │
│  3. Zone 1-5    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Scan Boarding  │
│  Pass at Gate   │
│  (QR / Barcode) │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Valid │  │Invalid   │
└──┬───┘  └────┬─────┘
   │           └──► Manual Check / Rebook
   ▼
┌─────────────────┐
│  Verify         │
│  Identity       │
│  (ID / Passport)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Boarded        │
│  - Update       │
│    Manifest     │
│  - Coupon Used  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Final Count    │
│  & Door Close   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Gate Opens / เปิด Gate**
   - เปิดก่อนออกเดินทาง 30-45 นาที
   - ประกาศ Boarding Call
   - แจ้งเตือนผ่าน App

2. **Boarding Sequence / ลำดับ Boarding**
   - First/Business Class, CIP
   - Priority (Elite Member, Families with Children)
   - Economy Zone 1-5 (แถวหลังก่อน)

3. **Scan Boarding Pass / สแกนบัตรผ่านขึ้นเครื่อง**
   - สแกน QR Code / Barcode ที่ Gate
   - ตรวจสอบ Flight, Date, Name ตรง
   - Red Flag ถ้าข้อมูลไม่ตรง

4. **Verify Identity / ตรวจสอบตัวตน**
   - ตรวจ ID/Passport ตรงกับ Boarding Pass
   - Biometric Boarding (Face Recognition) ที่บางสนามบิน

5. **Boarded / ขึ้นเครื่อง**
   - อัปเดต Passenger Manifest
   - ใช้ E-Ticket Coupon สำหรับ Segment นี้
   - บันทึก Mileage สำหรับ Frequent Flyer

6. **Final Count / นับจำนวนสุดท้าย**
   - นับผู้โดยสารจริง vs Manifest
   - ตรวจ No-show → ถอด Baggage
   - ปิดประตูเครื่องบิน

---

## 📝 Notes / หมายเหตุ

### Error Handling / การจัดการข้อผิดพลาด

- ทุก Flow ต้องมี Error Handling ครบถ้วน
- GDS Timeout: Retry + Fallback to Secondary Source
- Double Booking: ใช้ Pessimistic Locking บน Inventory
- Payment Failed: Hold PNR และให้ Ticketing Time Limit
- Overbooking: มี Involuntary Denied Boarding Process

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- ใช้ Cache สำหรับ Flight Schedule (เปลี่ยนไม่บ่อย)
- ใช้ Cache สำหรับ Fare Rules (TTL สั้น เพราะที่นั่งเปลี่ยนเร็ว)
- Flight Search ต้อง < 3 วินาที (User Expectation)
- ใช้ Queue สำหรับ Ticket Issuance
- Seat Map ควร Cache + Real-time Update
- Check-in Surge: เตรียม Auto-scaling ก่อนเที่ยวบิน

### Security Considerations / ข้อควรพิจารณาด้านความปลอดภัย

- PCI DSS Compliance สำหรับ Payment
- PNR Data เป็น PII ต้อง Encrypt
- APIS Data ต้องส่งให้รัฐบาลปลายทาง (ล่วงหน้า)
- 3D Secure สำหรับ Card Payment
- Fraud Detection สำหรับการจองปลอม
- Boarding Pass Barcode ต้อง Signed ป้องกันปลอมแปลง

### Integration Points / จุดเชื่อมต่อกับระบบอื่น

- GDS (Amadeus, Sabre, Travelport)
- Airline NDC API
- TIMATIC (Travel Document Verification)
- Payment Gateway
- DCS (Departure Control System) สำหรับ Check-in & Boarding
- Loyalty/FFP System
- IATA BSP (Billing and Settlement Plan)

---

**Last Updated:** February 24, 2026
