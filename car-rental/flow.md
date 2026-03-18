# Car Rental System Flow / Flow ระบบเช่ารถยนต์

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบเช่ารถยนต์ ครอบคลุมกระบวนการตั้งค่าฝูงรถ การค้นหา/ตรวจสอบสถานะรถ การจอง การรับรถ การคืนรถ การตรวจสอบความเสียหาย ประกันภัย และการเรียกเก็บเงิน

> **หมายเหตุ:** ระบบต้องรองรับหลายสาขา (Multi-location), One-way Rental (รับ-คืนต่างที่) และ Fleet Utilization Optimization

---

## 🔄 Core Flows / Flow หลัก

### 1. Fleet Setup Flow / Flow การตั้งค่าฝูงรถ

```
┌─────────────────┐
│  Add Vehicle    │
│  to Fleet       │
│  - VIN          │
│  - Model / Year │
│  - License Plate│
│  - Color        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Categorize     │
│  - Economy      │
│  - Compact      │
│  - Midsize      │
│  - SUV          │
│  - Luxury       │
│  - Van / Truck  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Features   │
│  - Seats        │
│  - Transmission │
│  - Fuel Type    │
│  - GPS / Camera │
│  - Child Seat   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Pricing    │
│  - Daily Rate   │
│  - Weekly Rate  │
│  - Monthly Rate │
│  - Seasonal Adj │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign to      │
│  Location /     │
│  Branch         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Upload Photos  │
│  & Inspection   │
│  Report         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Status: Active │
│  Ready to Rent  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Add Vehicle / เพิ่มรถเข้าระบบ**
   - VIN (Vehicle Identification Number)
   - รุ่น/ปี/สี/ทะเบียน
   - เลขไมล์เริ่มต้น
   - บันทึก พ.ร.บ./ประกัน/ภาษี

2. **Categorize / จัดหมวดหมู่**
   - ACRISS Code (มาตรฐานสากล)
   - Economy (Eco), Compact (CCAR), SUV, Luxury
   - เพิ่ม Custom Category ได้

3. **Set Features / ระบุคุณสมบัติ**
   - จำนวนที่นั่ง, ประเภทเกียร์
   - ประเภทเชื้อเพลิง (เบนซิน/ดีเซล/EV)
   - อุปกรณ์เสริม (GPS, กล้องหลัง, Car Seat)

4. **Set Pricing / ตั้งราคา**
   - ราคารายวัน/สัปดาห์/เดือน
   - ปรับราคาตามฤดูกาล (Peak/Off-peak)
   - ราคาพิเศษ (Early Bird, Last Minute)

5. **Assign Location / มอบหมายสาขา**
   - จัดรถไปยังสาขา/จุดรับ-คืน
   - สนามบิน, สถานีรถไฟ, สาขาในเมือง
   - Balance Fleet ระหว่างสาขา

6. **Photos & Inspection / รูปภาพและรายงาน**
   - ถ่ายรูปรอบคันก่อนให้เช่า
   - บันทึกสภาพเริ่มต้น (Condition Report)
   - Status: Active / พร้อมให้เช่า

---

### 2. Search & Availability Flow / Flow การค้นหาและตรวจสอบสถานะ

```
┌─────────────────┐
│  Customer       │
│  Searches       │
│  - Pickup Loc   │
│  - Return Loc   │
│  - Pickup Date  │
│  - Return Date  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Fleet    │
│  Availability   │
│  per Location   │
│  per Date Range │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Display        │
│  Available Cars │
│  - Category     │
│  - Price/Day    │
│  - Features     │
│  - Photos       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Filter & Sort  │
│  - Category     │
│  - Price        │
│  - Transmission │
│  - Fuel Type    │
│  - Rating       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Vehicle │
│  & Extras       │
│  - GPS          │
│  - Insurance    │
│  - Child Seat   │
│  - Extra Driver │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Customer Searches / ลูกค้าค้นหา**
   - ระบุจุดรับรถ (สนามบิน, สาขา)
   - ระบุจุดคืนรถ (อาจต่างที่ = One-way)
   - วันเวลารับ-คืน

2. **Check Availability / ตรวจสอบสถานะ**
   - ตรวจรถที่ว่างตาม Location + Date
   - พิจารณารถที่กำลังจะคืน (Buffer Time)
   - คำนวณ One-way Fee (ถ้ารับ-คืนต่างที่)

3. **Display Results / แสดงผล**
   - แสดงรถตามหมวดหมู่
   - ราคาต่อวัน + ราคารวม
   - คุณสมบัติและรูปภาพ

4. **Filter & Sort / กรองและเรียง**
   - หมวดหมู่, ราคา, เกียร์, เชื้อเพลิง
   - Rating จากผู้เช่าก่อนหน้า

5. **Select & Extras / เลือกรถและอุปกรณ์เสริม**
   - เลือกรถที่ต้องการ
   - เพิ่มอุปกรณ์ (GPS, Car Seat, ประกันเพิ่ม)
   - เพิ่มผู้ขับเพิ่มเติม (Additional Driver)

---

### 3. Reservation Flow / Flow การจอง

```
┌─────────────────┐
│  Customer Info  │
│  - Name         │
│  - License No.  │
│  - ID/Passport  │
│  - Phone/Email  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify Driver  │
│  License        │
│  - Valid?       │
│  - Age >= 21    │
│  - Experience   │
│    >= 1 year    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         └──► Reject with Reason
   ▼
┌─────────────────┐
│  Review Booking │
│  Summary        │
│  - Vehicle      │
│  - Dates        │
│  - Extras       │
│  - Insurance    │
│  - Total Price  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Payment        │
│  - Pre-auth     │
│    (Deposit)    │
│  - Full Prepay  │
│  - Pay at Pickup│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Reservation    │
│  Confirmed      │
│  - Booking Ref  │
│  - Pickup Info  │
│  - Cancellation │
│    Policy       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Customer Info / กรอกข้อมูลลูกค้า**
   - ชื่อ-สกุล, เลขใบขับขี่, บัตรประชาชน/Passport
   - เบอร์โทร, อีเมล
   - ข้อมูล Additional Driver (ถ้ามี)

2. **Verify License / ตรวจสอบใบขับขี่**
   - ใบขับขี่ยังไม่หมดอายุ
   - อายุ >= 21 ปี (บางหมวดรถ >= 25 ปี)
   - ประสบการณ์ขับ >= 1 ปี
   - International Driving Permit (ชาวต่างชาติ)

3. **Review Summary / ตรวจสอบสรุป**
   - รถ, วันที่, อุปกรณ์เสริม, ประกัน
   - Price Breakdown ชัดเจน
   - เงื่อนไขการยกเลิก

4. **Payment / ชำระเงิน**
   - Pre-authorization (Hold บัตร) สำหรับ Deposit
   - Full Prepay: จ่ายเต็มล่วงหน้า (ราคาถูกกว่า)
   - Pay at Pickup: จ่ายเมื่อรับรถ

5. **Confirmation / ยืนยัน**
   - Booking Reference Number
   - ข้อมูลจุดรับรถ + เวลา
   - ส่ง Email/SMS ยืนยัน

---

### 4. Pickup Flow / Flow การรับรถ

```
┌─────────────────┐
│  Customer       │
│  Arrives at     │
│  Pickup Location│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify Identity│
│  - Booking Ref  │
│  - License      │
│  - Credit Card  │
│  - ID / Passport│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Sign Rental    │
│  Agreement      │
│  - T&C          │
│  - Insurance    │
│  - Fuel Policy  │
│  - Mileage Limit│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Vehicle        │
│  Inspection     │
│  (Walk-around)  │
│  - Exterior     │
│  - Interior     │
│  - Fuel Level   │
│  - Mileage      │
│  - Photos       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Customer Signs │
│  Condition      │
│  Report         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Hand Over Keys │
│  / Smart Access  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Rental Started │
│  (Timer Begins) │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Arrive & Verify / มาถึงและยืนยัน**
   - แสดง Booking Reference
   - ตรวจใบขับขี่ตัวจริง
   - ตรวจบัตรเครดิต (ตรงชื่อผู้เช่า)

2. **Sign Agreement / ลงนามสัญญา**
   - เงื่อนไขการเช่า (T&C)
   - รายละเอียดประกัน (CDW, Liability, PAI)
   - นโยบายน้ำมัน (Full-to-Full / Prepay)
   - จำกัดระยะทาง (ถ้ามี)

3. **Vehicle Inspection / ตรวจสอบสภาพรถ**
   - เดินรอบรถตรวจภายนอก (รอยขีดข่วน, บุบ)
   - ตรวจภายใน (ที่นั่ง, พวงมาลัย, อุปกรณ์)
   - บันทึก Fuel Level, เลขไมล์
   - ถ่ายรูปทุกมุม (หลักฐาน)

4. **Sign Condition Report / ลงนามรายงานสภาพ**
   - ทั้งสองฝ่ายเห็นด้วยกับสภาพรถ
   - บันทึก Pre-existing Damage
   - ลงนาม E-Signature

5. **Hand Over / มอบรถ**
   - มอบกุญแจ / Smart Access (App)
   - แนะนำการใช้งานอุปกรณ์ในรถ
   - เริ่มนับเวลาเช่า

---

### 5. Return & Damage Inspection Flow / Flow การคืนรถและตรวจสอบความเสียหาย

```
┌─────────────────┐
│  Customer       │
│  Returns Vehicle│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Return         │
│  Inspection     │
│  - Exterior     │
│  - Interior     │
│  - Fuel Level   │
│  - Mileage      │
│  - Photos       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Compare with   │
│  Pickup Report  │
└────────┬────────┘
         │
    ┌────┴──────────┐
    │               │
    ▼               ▼
┌──────────┐  ┌──────────┐
│No New    │  │New       │
│Damage    │  │Damage    │
└────┬─────┘  └────┬─────┘
     │              │
     │              ▼
     │        ┌──────────┐
     │        │Document  │
     │        │Damage    │
     │        │- Photo   │
     │        │- Location│
     │        │- Severity│
     │        └────┬─────┘
     │             │
     │             ▼
     │        ┌──────────┐
     │        │Estimate  │
     │        │Repair    │
     │        │Cost      │
     │        └────┬─────┘
     │             │
     └─────────────┘
              │
              ▼
┌─────────────────┐
│  Check Fuel     │
│  & Mileage      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│OK    │  │Shortage/ │
│      │  │Overage   │
└──┬───┘  └────┬─────┘
   │           └──► Add Fuel/Mileage Fee
   ▼
┌─────────────────┐
│  Final Billing  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Return / คืนรถ**
   - ลูกค้านำรถคืนที่สาขา
   - ตรวจสอบเวลาคืน (ตรงเวลา / เกินเวลา)

2. **Inspection / ตรวจสอบสภาพ**
   - ตรวจภายนอกและภายใน
   - ถ่ายรูปทุกมุม
   - บันทึก Fuel Level + เลขไมล์

3. **Compare Reports / เปรียบเทียบรายงาน**
   - เปรียบเทียบกับ Condition Report ตอนรับ
   - ระบุความเสียหายใหม่ (ถ้ามี)

4. **Document Damage / บันทึกความเสียหาย**
   - ถ่ายรูปรอยเสียหาย
   - ระบุตำแหน่งบน Diagram
   - ประเมินความรุนแรง

5. **Estimate Repair / ประเมินค่าซ่อม**
   - คำนวณค่าซ่อมตามราคาตลาด
   - หัก Excess (ส่วนที่ลูกค้ารับผิดชอบตามประกัน)
   - เปรียบเทียบกับ Insurance Coverage

6. **Fuel & Mileage / น้ำมันและระยะทาง**
   - Fuel: เติมไม่เต็ม → คิดค่าน้ำมัน + ค่า Service
   - Mileage: เกิน Free KM → คิดค่าระยะทางเกิน

---

### 6. Insurance & Billing Flow / Flow ประกันภัยและการเรียกเก็บ

```
┌─────────────────┐
│  Calculate      │
│  Final Bill     │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────┐
│  Bill Breakdown                 │
│  ┌──────────────┬─────────┐     │
│  │Item          │Amount   │     │
│  ├──────────────┼─────────┤     │
│  │Rental (5 day)│5,000    │     │
│  │GPS           │  250    │     │
│  │Insurance CDW │  750    │     │
│  │Fuel (Short)  │  350    │     │
│  │Late Return 2h│  500    │     │
│  │Damage Excess │2,000    │     │
│  ├──────────────┼─────────┤     │
│  │Total         │8,850    │     │
│  │Pre-auth      │-5,000   │     │
│  │Balance Due   │3,850    │     │
│  └──────────────┴─────────┘     │
└────────┬────────────────────────┘
         │
         ▼
┌─────────────────┐
│  Charge Balance │
│  to Card        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│No    │  │Has       │
│Damage│  │Damage    │
│Claim │  │Claim     │
└──┬───┘  └────┬─────┘
   │           │
   │           ▼
   │     ┌──────────┐
   │     │Process   │
   │     │Insurance │
   │     │Claim     │
   │     └────┬─────┘
   │          │
   └──────────┘
         │
         ▼
┌─────────────────┐
│  Release        │
│  Pre-auth Hold  │
│  (Remaining)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Invoice & │
│  Receipt        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Calculate Final Bill / คำนวณบิลสุดท้าย**
   - ค่าเช่า × จำนวนวัน
   - ค่าอุปกรณ์เสริม
   - ค่าประกัน (CDW, SCDW, PAI)
   - ค่าน้ำมัน (ถ้าเติมไม่เต็ม)
   - ค่าคืนช้า (Late Return)
   - ค่าเสียหาย/Excess

2. **Charge Balance / เรียกเก็บเงิน**
   - หักจาก Pre-authorization ที่ Hold ไว้
   - เรียกเก็บส่วนที่เกิน
   - คืนเงิน Hold ที่ไม่ได้ใช้

3. **Insurance Claim / เคลมประกัน**
   - ถ้ามีความเสียหายเกิน Excess
   - ส่งเรื่องให้ Insurance Company
   - ติดตาม Claim Status

4. **Release Pre-auth / ปล่อย Pre-auth**
   - ปล่อยเงิน Hold ที่เหลือกลับบัตร
   - อาจใช้เวลา 7-14 วัน (ขึ้นอยู่กับธนาคาร)

5. **Invoice & Receipt / ใบแจ้งหนี้และใบเสร็จ**
   - ส่ง Invoice รายละเอียด
   - ส่ง Receipt เมื่อชำระครบ
   - สำหรับ Business: ออกใบกำกับภาษี

---

## 📝 Notes / หมายเหตุ

### Error Handling / การจัดการข้อผิดพลาด

- ทุก Flow ต้องมี Error Handling ครบถ้วน
- No-show: ยกเลิกอัตโนมัติหลังรอ 2 ชม. + คิด No-show Fee
- Late Return: แจ้งเตือนก่อนครบกำหนด + ต่อสัญญาอัตโนมัติ
- Accident: Emergency Hotline 24/7 + Roadside Assistance
- Vehicle Breakdown: จัดรถทดแทนภายใน 2 ชม.

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- Fleet Availability ตรวจสอบ Real-time (Inventory ต้อง Accurate)
- ใช้ Cache สำหรับ Pricing Matrix
- ใช้ Queue สำหรับ Reservation Processing
- Condition Report Photos: Compress + CDN
- Mobile App Offline: สำหรับ Pickup/Return ที่สัญญาณไม่ดี

### Security Considerations / ข้อควรพิจารณาด้านความปลอดภัย

- PCI DSS สำหรับ Card Pre-auth & Payment
- Driver License Verification (ตรวจของปลอม)
- PDPA สำหรับข้อมูลลูกค้า
- GPS Tracking ต้องแจ้งลูกค้า + Consent
- Fraud Detection: บัตรเครดิตปลอม, ใบขับขี่ปลอม
- Stolen Vehicle Protocol: GPS Lock + Alert

### Integration Points / จุดเชื่อมต่อกับระบบอื่น

- Payment Gateway สำหรับ Pre-auth & Charge
- Insurance Company API สำหรับ Claim
- GPS/Telematics สำหรับติดตามรถ
- Traffic Fine Authority สำหรับค่าปรับจราจร
- Airport Authority สำหรับ Counter/Parking
- OTA/Travel Agent สำหรับ Booking Channel
- Accounting System (ERP)

---

**Last Updated:** February 24, 2026
