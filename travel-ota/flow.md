# Travel Agency / OTA System Flow / Flow ระบบตัวแทนท่องเที่ยว / OTA

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบตัวแทนท่องเที่ยวออนไลน์ (Online Travel Agency) ครอบคลุมกระบวนการสร้างแพ็คเกจ การค้นหาโรงแรม+เที่ยวบิน+กิจกรรม Dynamic Packaging การจอง การสร้าง Itinerary และการยกเลิก

> **หมายเหตุ:** ระบบต้องเชื่อมต่อ Supplier หลายราย (สายการบิน, โรงแรม, Activity Provider) และจัดการสกุลเงินหลายสกุล

---

## 🔄 Core Flows / Flow หลัก

### 1. Package Creation Flow / Flow การสร้างแพ็คเกจ

```
┌─────────────────┐
│  Tour Operator  │
│  Creates Package│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define Package │
│  - Destination  │
│  - Duration     │
│  - Theme        │
│    (Beach/Adv)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select         │
│  Components     │
│  - Flights      │
│  - Hotels       │
│  - Transfers    │
│  - Activities   │
│  - Meals        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Pricing    │
│  - Cost Price   │
│  - Markup %     │
│  - Selling Price│
│  - Early Bird   │
│  - Group Disc   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set            │
│  Availability   │
│  - Dates        │
│  - Pax Min/Max  │
│  - Allotments   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add Content    │
│  - Photos       │
│  - Description  │
│  - Itinerary    │
│  - T&C          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Publish        │
│  to Marketplace │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Package / สร้างแพ็คเกจ**
   - กำหนดจุดหมาย, จำนวนวัน, ธีม
   - เช่น "ญี่ปุ่น 5 วัน 3 คืน - ซากุระ"

2. **Select Components / เลือกส่วนประกอบ**
   - เที่ยวบิน: เจรจาราคากับสายการบิน (Contract Rate)
   - โรงแรม: จอง Allotment ล่วงหน้า
   - รถรับส่ง: Airport Transfer, Day Tour
   - กิจกรรม: Tickets, Tours, Experience
   - อาหาร: รวมมื้อเช้า/กลางวัน/เย็น

3. **Set Pricing / ตั้งราคา**
   - คำนวณต้นทุนทั้งหมด
   - เพิ่ม Markup (15-30%)
   - ตั้งราคาขาย + ส่วนลด Early Bird/กลุ่ม

4. **Set Availability / ตั้งค่าจำหน่าย**
   - วันที่ออกเดินทาง
   - จำนวนคนขั้นต่ำ/สูงสุด
   - Allotment จำนวน Seats/Rooms

5. **Add Content / เพิ่มเนื้อหา**
   - รูปภาพสถานที่ท่องเที่ยว
   - คำอธิบายแพ็คเกจ
   - Itinerary รายวัน
   - เงื่อนไข (T&C), นโยบายยกเลิก

6. **Publish / เผยแพร่**
   - เผยแพร่บนเว็บไซต์ OTA
   - แชร์ไป Affiliate / Sub-agent
   - SEO + Social Media Promotion

---

### 2. Search Hotel + Flight + Activity Flow / Flow การค้นหารวม

```
┌─────────────────┐
│  User Searches  │
│  - Destination  │
│  - Dates        │
│  - Travelers    │
└────────┬────────┘
         │
    ┌────┼──────────┬────────────┐
    │    │          │            │
    ▼    ▼          ▼            ▼
┌─────┐┌──────┐┌────────┐┌──────────┐
│Hotel││Flight││Activity││Package   │
│Search││Search││Search  ││Search    │
└──┬──┘└──┬───┘└───┬────┘└────┬─────┘
   │      │        │          │
   ▼      ▼        ▼          ▼
┌─────┐┌──────┐┌────────┐┌──────────┐
│Hotel││Flight││Activity││Pre-built │
│API  ││GDS/  ││API     ││Package   │
│     ││NDC   ││        ││Results   │
└──┬──┘└──┬───┘└───┬────┘└────┬─────┘
   │      │        │          │
   └──────┼────────┼──────────┘
          │        │
          ▼        ▼
┌─────────────────────────┐
│  Aggregate Results      │
│  - Cross-match Dates    │
│  - Combine Components   │
│  - Calculate Bundle     │
│    Price                │
└────────┬────────────────┘
         │
         ▼
┌─────────────────┐
│  Display        │
│  Results        │
│  - Packages     │
│  - Mix & Match  │
│  - Savings      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **User Searches / ผู้ใช้ค้นหา**
   - ระบุจุดหมาย, วันเดินทาง, จำนวนคน
   - เลือกค้นทั้งหมดหรือเฉพาะประเภท

2. **Parallel Search / ค้นหาพร้อมกัน**
   - Hotel: เชื่อม Booking.com, Expedia, Direct Hotel API
   - Flight: เชื่อม GDS, NDC, LCC
   - Activity: เชื่อม Viator, GetYourGuide, Local API
   - Package: ค้นหาแพ็คเกจสำเร็จรูป

3. **Aggregate / รวมผลลัพธ์**
   - จับคู่วันที่ให้ตรงกัน
   - รวม Components เป็น Bundle
   - คำนวณราคา Bundle (ถูกกว่าซื้อแยก)

4. **Display / แสดงผล**
   - แสดงแพ็คเกจสำเร็จรูป
   - Mix & Match: ให้ผู้ใช้เลือกผสมเอง
   - แสดง Savings เมื่อซื้อรวม

---

### 3. Dynamic Packaging Flow / Flow Dynamic Packaging

```
┌─────────────────┐
│  User Selects   │
│  Components     │
│  (Mix & Match)  │
└────────┬────────┘
         │
    ┌────┼──────────┐
    │    │          │
    ▼    ▼          ▼
┌─────┐┌──────┐┌────────┐
│Pick ││Pick  ││Pick    │
│Hotel││Flight││Activity│
└──┬──┘└──┬───┘└───┬────┘
   │      │        │
   └──────┼────────┘
          │
          ▼
┌─────────────────┐
│  Check          │
│  Compatibility  │
│  - Date Match   │
│  - Location     │
│  - Timing       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Compat││ │Conflict  │
│ible  ││ └────┬─────┘
└──┬───┘       │
   │           └──► Suggest Alternatives
   ▼
┌─────────────────┐
│  Calculate      │
│  Dynamic Price  │
│  - Component $  │
│  - Bundle Disc  │
│  - Tax & Fee    │
│  - Service Fee  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Show Price     │
│  Comparison     │
│  ┌────────────┐ │
│  │Separate:10K│ │
│  │Bundle:  8.5K│ │
│  │Save:   1.5K│ │
│  └────────────┘ │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Proceed to     │
│  Booking        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Select Components / เลือกส่วนประกอบ**
   - ผู้ใช้เลือกโรงแรม, เที่ยวบิน, กิจกรรม ด้วยตนเอง
   - รองรับการเลือก/เปลี่ยนแปลงอิสระ

2. **Check Compatibility / ตรวจสอบความเข้ากัน**
   - วันที่ Hotel Check-in ตรงกับ Flight Arrival
   - Activity อยู่ในเมืองเดียวกับ Hotel
   - เวลาไม่ชนกัน (เช่น กิจกรรมเช้า vs เที่ยวบินเช้า)

3. **Dynamic Pricing / คำนวณราคาแบบ Dynamic**
   - รวมราคาทุก Component
   - ใช้ส่วนลด Bundle (ถูกกว่าซื้อแยก)
   - เพิ่มภาษีและ Service Fee

4. **Price Comparison / เปรียบเทียบราคา**
   - แสดงราคาซื้อแยก vs Bundle
   - แสดง Savings Amount
   - สร้างแรงจูงใจให้ซื้อรวม

---

### 4. Booking Flow / Flow การจอง

```
┌─────────────────┐
│  Traveler Info  │
│  - Lead Contact │
│  - All Travelers│
│  - Special Req  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Multi-supplier │
│  Booking        │
│  (Orchestrate)  │
│  ┌────────────┐ │
│  │1. Flight ✓ │ │
│  │2. Hotel  ✓ │ │
│  │3. Activity…│ │
│  └────────────┘ │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│All   │  │Partial   │
│OK    │  │Failure   │
└──┬───┘  └────┬─────┘
   │           │
   │           └──► Rollback / Alternatives
   ▼
┌─────────────────┐
│  Collect        │
│  Payment        │
│  (Single Charge)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Issue          │
│  Confirmations  │
│  per Supplier   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Master Booking │
│  Reference      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Traveler Info / กรอกข้อมูลนักท่องเที่ยว**
   - ข้อมูลผู้ติดต่อหลัก (Lead Traveler)
   - ข้อมูลผู้เดินทางทุกคน
   - คำขอพิเศษ (ห้อง Non-smoking, อาหารพิเศษ)

2. **Multi-supplier Booking / จองหลาย Supplier**
   - Orchestrate การจองแบบ Sequential
   - จองเที่ยวบิน → โรงแรม → กิจกรรม
   - ตรวจสอบสถานะทุกขั้นตอน

3. **Handle Failures / จัดการความผิดพลาด**
   - ถ้าจอง Flight สำเร็จแต่ Hotel ไม่ว่าง:
     - เสนอ Hotel ทางเลือก
     - หรือ Rollback ทั้งหมด
   - ใช้ Saga Pattern สำหรับ Distributed Transaction

4. **Single Payment / ชำระเงินครั้งเดียว**
   - รวมยอดทั้งหมดเป็นรายการเดียว
   - ชำระเงินครั้งเดียว
   - OTA จ่ายให้ Supplier แยก

5. **Issue Confirmations / ออกยืนยัน**
   - Confirmation ของแต่ละ Supplier
   - E-Ticket, Hotel Voucher, Activity Ticket
   - รวมใน Master Booking

6. **Master Booking Reference / อ้างอิงการจองรวม**
   - Booking ID เดียวสำหรับทั้ง Trip
   - ดูและจัดการทั้งหมดได้จาก Dashboard

---

### 5. Itinerary Generation Flow / Flow การสร้าง Itinerary

```
┌─────────────────┐
│  Booking        │
│  Confirmed      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auto-Generate  │
│  Day-by-Day     │
│  Itinerary      │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────┐
│  Day 1: Bangkok → Tokyo        │
│  ┌──────────────────────────┐   │
│  │ 07:00 Depart BKK (TG660)│   │
│  │ 15:00 Arrive NRT         │   │
│  │ 16:30 Transfer to Hotel  │   │
│  │ 17:00 Check-in Hotel     │   │
│  └──────────────────────────┘   │
│  Day 2: Tokyo                   │
│  ┌──────────────────────────┐   │
│  │ 09:00 Tsukiji Fish Mkt  │   │
│  │ 12:00 Lunch              │   │
│  │ 14:00 Asakusa Temple     │   │
│  │ 18:00 Free Time          │   │
│  └──────────────────────────┘   │
└────────┬────────────────────────┘
         │
         ▼
┌─────────────────┐
│  Add Details    │
│  - Map Links    │
│  - Tips         │
│  - Emergency    │
│  - Weather      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Share          │
│  Itinerary      │
│  - PDF          │
│  - App          │
│  - Share Link   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Auto-Generate / สร้างอัตโนมัติ**
   - สร้าง Itinerary จากข้อมูล Booking อัตโนมัติ
   - จัดเรียงกิจกรรมตามเวลา
   - เพิ่มเวลาเดินทางระหว่างจุด

2. **Day-by-Day / รายละเอียดรายวัน**
   - แต่ละวันแสดง: เวลา, กิจกรรม, สถานที่
   - รวมเที่ยวบิน, โรงแรม, กิจกรรม
   - แสดงแผนที่เส้นทาง

3. **Add Details / เพิ่มรายละเอียด**
   - Google Maps Link ทุกสถานที่
   - Tips & ข้อแนะนำ
   - เบอร์ฉุกเฉิน/สถานทูต
   - พยากรณ์อากาศ

4. **Share / แชร์**
   - ดาวน์โหลด PDF
   - ดูใน App (รองรับ Offline)
   - แชร์ Link ให้เพื่อนร่วมทาง

---

### 6. Cancellation Flow / Flow การยกเลิก

```
┌─────────────────┐
│  User Requests  │
│  Cancellation   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Policy   │
│  per Component  │
│  - Flight       │
│  - Hotel        │
│  - Activity     │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────┐
│  Cancellation Details           │
│  ┌──────────┬───────┬────────┐  │
│  │Component │Policy │Refund  │  │
│  ├──────────┼───────┼────────┤  │
│  │Flight    │Flex   │90%     │  │
│  │Hotel     │Free   │100%    │  │
│  │Activity  │Non-ref│0%      │  │
│  │OTA Fee   │       │0%      │  │
│  └──────────┴───────┴────────┘  │
└────────┬────────────────────────┘
         │
         ▼
┌─────────────────┐
│  User Confirms  │
│  Cancellation   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Process Cancel │
│  per Supplier   │
│  (Orchestrate)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Process Refund │
│  - Full / Part  │
│  - Credit / Cash│
│  (5-14 biz days)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Cancel    │
│  Confirmation   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Request Cancellation / ขอยกเลิก**
   - ผู้ใช้เลือกยกเลิกทั้งหมดหรือบางส่วน
   - แสดงเงื่อนไขยกเลิกก่อนยืนยัน

2. **Check Policy / ตรวจนโยบาย**
   - ตรวจนโยบายยกเลิกของแต่ละ Supplier
   - คำนวณค่าปรับ/ยอดคืนเงิน
   - แสดง Breakdown ชัดเจน

3. **Confirm / ยืนยันยกเลิก**
   - ผู้ใช้ยืนยันหลังเห็นยอดคืนเงิน
   - บันทึกเหตุผลการยกเลิก

4. **Process per Supplier / ยกเลิกกับ Supplier**
   - ส่งคำขอยกเลิกทีละ Supplier
   - รอ Confirmation จากทุกราย
   - จัดการ Partial Cancel (ยกเลิกเฉพาะบางส่วน)

5. **Process Refund / คืนเงิน**
   - คืนเงินเต็มหรือบางส่วน
   - คืนเป็นเงินหรือ Credit
   - ใช้เวลา 5-14 วันทำการ

---

## 📝 Notes / หมายเหตุ

### Error Handling / การจัดการข้อผิดพลาด

- ทุก Flow ต้องมี Error Handling ครบถ้วน
- Multi-supplier Booking: ใช้ Saga Pattern + Compensating Transaction
- Supplier API Down: Queue + Retry + Manual Fallback
- Price Change ระหว่าง Search → Book: แจ้ง User ทันที
- Currency Rate Change: Lock Rate เมื่อ Checkout

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- Parallel API Calls สำหรับ Multi-supplier Search
- Cache สำหรับ Flight/Hotel ยอดนิยม (TTL สั้น)
- CDN สำหรับรูปภาพโรงแรม/สถานที่
- Queue สำหรับ Booking Confirmation
- Pre-compute Popular Routes & Packages

### Security Considerations / ข้อควรพิจารณาด้านความปลอดภัย

- PCI DSS สำหรับ Payment
- Passport Data เป็น PII ต้อง Encrypt
- Supplier API Keys ต้อง Secure Vault
- PDPA สำหรับข้อมูลนักท่องเที่ยว
- Fraud Detection สำหรับ Booking ปลอม

### Integration Points / จุดเชื่อมต่อกับระบบอื่น

- GDS (Amadeus, Sabre, Travelport) สำหรับ Flight
- Hotel Aggregators (Booking.com, Expedia, Agoda)
- Activity Providers (Viator, GetYourGuide, KKday)
- Payment Gateway
- Currency Exchange API
- Google Maps / Weather API
- Email/SMS Service สำหรับ Confirmation

---

**Last Updated:** February 24, 2026
