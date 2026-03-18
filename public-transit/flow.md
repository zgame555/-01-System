# Public Transit System Flow / Flow ระบบขนส่งสาธารณะ

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบขนส่งสาธารณะ ครอบคลุมกระบวนการจัดการเส้นทาง ตารางเดินรถ การติดตามแบบ Real-time การคำนวณค่าโดยสาร การชำระด้วยบัตร/QR และระบบข้อมูลผู้โดยสาร

> **หมายเหตุ:** ระบบต้องรองรับ Multi-modal (รถไฟฟ้า, รถเมล์, เรือ) และ GTFS (General Transit Feed Specification) สำหรับเชื่อมกับ Google Maps / Apple Maps

---

## 🔄 Core Flows / Flow หลัก

### 1. Route Management Flow / Flow การจัดการเส้นทาง

```
┌─────────────────┐
│  Define Route   │
│  - Route ID     │
│  - Name         │
│  - Type (Bus/   │
│    Rail/Ferry)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define Stops   │
│  / Stations     │
│  - Name         │
│  - GPS Coord    │
│  - Zone         │
│  - Facilities   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define Route   │
│  Patterns       │
│  - Outbound     │
│  - Inbound      │
│  - Express Skip │
│  - Short-turn   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Map Route on   │
│  GIS            │
│  - Path / Track │
│  - Interchange  │
│  - Walking Path │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign Fleet   │
│  - Vehicle Type │
│  - Capacity     │
│  - Frequency    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Publish GTFS   │
│  Feed           │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Define Route / กำหนดเส้นทาง**
   - สร้าง Route ID (เช่น BTS-สุขุมวิท, สาย 8)
   - ระบุประเภท (รถไฟฟ้า, รถเมล์, เรือ)
   - กำหนดระยะทางรวม

2. **Define Stops/Stations / กำหนดสถานี/ป้าย**
   - ชื่อสถานี (ไทย/อังกฤษ)
   - พิกัด GPS (Latitude/Longitude)
   - โซนค่าโดยสาร
   - สิ่งอำนวยความสะดวก (ลิฟต์, ห้องน้ำ, ที่จอดจักรยาน)

3. **Route Patterns / รูปแบบเส้นทาง**
   - Outbound (ขาไป) / Inbound (ขากลับ)
   - Express: ข้ามบางสถานี
   - Short-turn: วิ่งไม่ครบเส้นทาง (ชั่วโมงเร่งด่วน)

4. **Map on GIS / วาดบนแผนที่**
   - วาดเส้นทาง/รางบน GIS
   - ระบุจุดเชื่อมต่อ (Interchange)
   - ทางเดินเชื่อมระหว่างสถานี

5. **Assign Fleet / จัดสรรยานพาหนะ**
   - ประเภทรถ/ขบวน (ปรับอากาศ, ชานต่ำ)
   - ความจุผู้โดยสาร
   - ความถี่วิ่ง (ทุก 3-5 นาที ชั่วโมงเร่งด่วน)

6. **Publish GTFS / เผยแพร่ GTFS Feed**
   - สร้าง GTFS Static (เส้นทาง, ตาราง)
   - อัปเดต GTFS Realtime (ตำแหน่ง, ความล่าช้า)
   - เชื่อมกับ Google Maps, Apple Maps, Transit App

---

### 2. Schedule Management Flow / Flow การจัดตารางเดินรถ

```
┌─────────────────┐
│  Define Service │
│  Calendar       │
│  - Weekday      │
│  - Weekend      │
│  - Holiday      │
│  - Special Event│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create         │
│  Timetable      │
│  - First/Last   │
│    Service      │
│  - Frequency    │
│  - Headway      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign Trips   │
│  to Vehicles    │
│  & Drivers      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Publish        │
│  Schedule       │
│  - App / Web    │
│  - Station      │
│    Display      │
│  - GTFS Update  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Real-time      │
│  Adjustments    │
│  - Delay        │
│  - Cancellation │
│  - Extra Service│
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Service Calendar / ปฏิทินบริการ**
   - กำหนดตารางวันธรรมดา/วันหยุด/วันพิเศษ
   - วันหยุดนักขัตฤกษ์ใช้ตารางพิเศษ
   - งานเทศกาล/อีเวนต์: เพิ่มรอบบริการ

2. **Create Timetable / สร้างตาราง**
   - เวลาเที่ยวแรก/เที่ยวสุดท้าย
   - ความถี่ (Peak: ทุก 3 นาที, Off-peak: ทุก 8 นาที)
   - Headway (ระยะห่างระหว่างขบวน)

3. **Assign Vehicles & Drivers / มอบหมายรถและพนักงาน**
   - จัดรถ/ขบวนให้แต่ละ Trip
   - จัดตารางพนักงานขับ (Roster)
   - พิจารณาเวลาพัก/เปลี่ยนกะ

4. **Publish / เผยแพร่**
   - แสดงบน App และเว็บไซต์
   - จอแสดงผลที่สถานี (LED/LCD)
   - อัปเดต GTFS Feed

5. **Real-time Adjustments / ปรับแบบ Real-time**
   - เมื่อมีความล่าช้า: อัปเดต ETA
   - ยกเลิกเที่ยว: แจ้งผู้โดยสาร
   - เพิ่มรอบพิเศษ: ช่วงคนเยอะ

---

### 3. Real-time Tracking Flow / Flow การติดตามแบบ Real-time

```
┌─────────────────┐
│  Vehicle GPS    │
│  Beacon         │
│  (Every 5-15s)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Receive        │
│  Location Data  │
│  - Lat/Long     │
│  - Speed        │
│  - Heading      │
│  - Occupancy    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Process &      │
│  Map-Match      │
│  (Snap to Route)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate ETA  │
│  per Stop       │
│  - Distance     │
│  - Traffic      │
│  - Dwell Time   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update         │
│  GTFS Realtime  │
│  Feed           │
└────────┬────────┘
         │
    ┌────┼──────────┐
    │    │          │
    ▼    ▼          ▼
┌─────┐┌──────┐┌────────┐
│App  ││Station││3rd     │
│Map  ││Display││Party   │
│View ││       ││(Google)│
└─────┘└──────┘└────────┘
```

**ขั้นตอนการทำงาน:**

1. **GPS Beacon / สัญญาณ GPS**
   - ยานพาหนะส่งตำแหน่งทุก 5-15 วินาที
   - ผ่าน Cellular (4G/5G) หรือ Dedicated Radio
   - รวมข้อมูล Speed, Heading, Occupancy

2. **Receive Location / รับข้อมูลตำแหน่ง**
   - Server รับข้อมูลจากยานพาหนะทั้งหมด
   - ตรวจสอบ Data Quality (GPS Accuracy)
   - กรอง Outliers

3. **Map-Match / จับคู่กับเส้นทาง**
   - Snap ตำแหน่ง GPS ให้อยู่บนเส้นทาง
   - ระบุว่าอยู่ระหว่างสถานีไหน
   - คำนวณระยะทางจากสถานีก่อนหน้า/ถัดไป

4. **Calculate ETA / คำนวณเวลาถึง**
   - คำนวณ ETA ทุกสถานีข้างหน้า
   - พิจารณาสภาพจราจร (Real-time Traffic)
   - พิจารณา Dwell Time (เวลาจอดที่สถานี)

5. **Update Feed / อัปเดต Feed**
   - อัปเดต GTFS Realtime
   - Push ไป App, Station Display
   - ส่งให้ Third-party (Google Maps, Moovit)

---

### 4. Fare Calculation Flow / Flow การคำนวณค่าโดยสาร

```
┌─────────────────┐
│  Passenger Taps │
│  In             │
│  (Entry Station)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Record Entry   │
│  - Station      │
│  - Time         │
│  - Card/Token   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Passenger Taps │
│  Out            │
│  (Exit Station) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate Fare │
│  - Distance     │
│  - Zone-based   │
│  - Flat Rate    │
│  - Time-based   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply          │
│  Discounts      │
│  - Student      │
│  - Senior       │
│  - Transfer     │
│  - Monthly Pass │
│  - Promo        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Deduct from    │
│  Card / Wallet  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Enough│  │Insuffici-│
│Balance│ │ent       │
└──┬───┘  └────┬─────┘
   │           └──► Top-up Required
   ▼                (Allow Exit with
┌──────────┐         Negative Balance)
│Gate Opens│
│Exit OK   │
└──────────┘
```

**ขั้นตอนการทำงาน:**

1. **Tap In / แตะเข้า**
   - แตะบัตร/QR ที่ประตูเข้า
   - บันทึกสถานีต้นทางและเวลา
   - ตรวจสอบยอดเงินเพียงพอ (Min Balance)

2. **Tap Out / แตะออก**
   - แตะบัตร/QR ที่ประตูออก
   - บันทึกสถานีปลายทาง

3. **Calculate Fare / คำนวณค่าโดยสาร**
   - Distance-based: คำนวณตามระยะทาง
   - Zone-based: คำนวณตามจำนวนโซน
   - Flat Rate: ค่าโดยสารเท่ากันทุกเที่ยว (รถเมล์)
   - Time-based: ค่าโดยสารตามเวลาที่ใช้

4. **Apply Discounts / ใช้ส่วนลด**
   - นักเรียน/นักศึกษา: ลด 50%
   - ผู้สูงอายุ: ลด 50% หรือฟรี
   - Transfer Discount: เปลี่ยนสายภายใน 30 นาที
   - Monthly Pass: ไม่จำกัดเที่ยว
   - Promo Code: ส่วนลดพิเศษ

5. **Deduct / หักเงิน**
   - หักจาก Stored Value (บัตร/Wallet)
   - ยอดไม่พอ: อนุญาตให้ออก (Negative Balance) แต่ต้องเติมก่อนเข้าครั้งต่อไป

---

### 5. Card / QR Payment Flow / Flow การชำระด้วยบัตร/QR

```
┌─────────────────┐
│  Payment Method │
└────────┬────────┘
         │
    ┌────┼──────────┬──────────┐
    │    │          │          │
    ▼    ▼          ▼          ▼
┌─────┐┌──────┐┌────────┐┌──────────┐
│Smart││EMV   ││QR Code ││Mobile    │
│Card ││(Visa/││(App /  ││NFC      │
│(MRT)││MC)   ││PromptPay│(Apple/  │
│     ││      ││)       ││Google)  │
└──┬──┘└──┬───┘└───┬────┘└────┬─────┘
   │      │        │          │
   └──────┼────────┼──────────┘
          │        │
          ▼        ▼
┌─────────────────┐
│  Gate Reader    │
│  Processes      │
│  (< 300ms)      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Accept│  │Reject    │
└──┬───┘  └────┬─────┘
   │           └──► Show Error on Display
   ▼
┌─────────────────┐
│  Gate Opens     │
│  Display Fare / │
│  Balance        │
└─────────────────┘

═══════════════════
     TOP-UP
═══════════════════

┌─────────────────┐
│  Top-up Options │
│  - TVM (Machine)│
│  - Counter      │
│  - App          │
│  - 7-Eleven     │
│  - Auto Top-up  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Amount  │
│  & Pay          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Card    │
│  Balance        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Payment Methods / วิธีชำระ**
   - Smart Card: บัตรเฉพาะระบบ (Rabbit, MRT, Mangmoom)
   - EMV Contactless: Visa/Mastercard Contactless
   - QR Code: สแกนจ่ายผ่าน App/PromptPay
   - Mobile NFC: Apple Pay, Google Pay

2. **Gate Processing / ประตูประมวลผล**
   - อ่านบัตร/QR ภายใน 300ms
   - ตรวจสอบ Validity, Balance, Blacklist
   - เปิดประตูหรือแสดง Error

3. **Display / แสดงผล**
   - แสดงค่าโดยสารที่หัก
   - แสดงยอดคงเหลือ
   - แสดง Error Message (ถ้ามี)

4. **Top-up / เติมเงิน**
   - ตู้ TVM (Ticket Vending Machine) ที่สถานี
   - เคาน์เตอร์ที่สถานี
   - ผ่าน App (Online Top-up)
   - ร้านสะดวกซื้อ (7-Eleven, ธนาคาร)
   - Auto Top-up เมื่อยอดต่ำกว่าที่กำหนด

---

### 6. Passenger Information Flow / Flow ระบบข้อมูลผู้โดยสาร

```
┌─────────────────┐
│  Information    │
│  Sources        │
│  - Schedule     │
│  - Real-time    │
│  - Disruptions  │
│  - Events       │
└────────┬────────┘
         │
    ┌────┼──────────┬──────────┐
    │    │          │          │
    ▼    ▼          ▼          ▼
┌─────┐┌──────┐┌────────┐┌──────────┐
│Station│Mobile│Digital  ││Website   │
│Display│App   │Signage  ││& Social  │
│(LED/ ││      │(Platform││Media     │
│LCD)  ││      │Screen)  ││          │
└──┬──┘└──┬───┘└───┬────┘└────┬─────┘
   │      │        │          │
   └──────┼────────┼──────────┘
          │        │
          ▼        ▼
┌─────────────────┐
│  Display Info   │
│  - Next Train   │
│    in 3 min     │
│  - Service      │
│    Status       │
│  - Alerts       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Disruption     │
│  Management     │
│  - Delay Notice │
│  - Alt Routes   │
│  - Shuttle Bus  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Information Sources / แหล่งข้อมูล**
   - ตาราง: เวลาเดินรถตามกำหนด
   - Real-time: ตำแหน่งจริง + ETA
   - การหยุดให้บริการ: อุบัติเหตุ, ซ่อมบำรุง
   - อีเวนต์: เพิ่มรอบ/ปรับตาราง

2. **Channels / ช่องทางแสดงผล**
   - จอ LED/LCD ที่สถานี (เวลาขบวนถัดไป)
   - Mobile App (แผนที่ Real-time + ETA)
   - Digital Signage บนชานชาลา
   - เว็บไซต์ + Social Media (Twitter, LINE)

3. **Display Info / แสดงข้อมูล**
   - "ขบวนถัดไปอีก 3 นาที"
   - สถานะบริการ (ปกติ/ล่าช้า/หยุดให้บริการ)
   - แจ้งเตือนสถานการณ์พิเศษ

4. **Disruption Management / จัดการเหตุขัดข้อง**
   - แจ้งเตือนความล่าช้าพร้อมสาเหตุ
   - แนะนำเส้นทางทางเลือก
   - จัดรถ Shuttle Bus (กรณีรถไฟฟ้าหยุดวิ่ง)

---

## 📝 Notes / หมายเหตุ

### Error Handling / การจัดการข้อผิดพลาด

- ทุก Flow ต้องมี Error Handling ครบถ้วน
- GPS Lost: ใช้ Dead Reckoning จนได้สัญญาณ
- Gate Reader Failure: เปิดประตูฉุกเฉิน + Record Manually
- Server Down: Gate ทำงาน Offline ได้ (Store & Forward)
- Negative Balance: อนุญาตออก แต่ล็อคเข้าจนกว่าจะเติม

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- Gate Transaction ต้อง < 300ms
- GPS Processing: ต้องรองรับ 1000+ Vehicles Real-time
- ใช้ Time-series DB (InfluxDB) สำหรับ Location Data
- ใช้ Cache + Pub/Sub สำหรับ Real-time Feed
- Message Queue สำหรับ Transaction Processing
- Offline-capable Gate Controller

### Security Considerations / ข้อควรพิจารณาด้านความปลอดภัย

- บัตรโดยสารต้องมี Anti-cloning Protection
- EMV: ปฏิบัติตามมาตรฐาน PCI DSS
- QR Code: Signed + Time-limited
- ป้องกัน Fare Evasion (Piggybacking, Tailgating)
- CCTV Integration สำหรับ Security
- Data Privacy สำหรับ Travel Pattern Data (PDPA)

### Integration Points / จุดเชื่อมต่อกับระบบอื่น

- GTFS / GTFS-RT สำหรับ Third-party Apps
- EMV Payment Network (Visa/MC)
- PromptPay / Mobile Payment
- Traffic Management System
- CCTV & Security System
- Fleet Management / Depot System
- Government Transportation Authority

---

**Last Updated:** February 24, 2026
