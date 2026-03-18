# Parking Management System Flow / Flow ระบบบริหารจัดการที่จอดรถ

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบบริหารจัดการที่จอดรถ ครอบคลุมกระบวนการตรวจจับช่องว่าง ระบบเข้า-ออก ANPR (ระบบอ่านป้ายทะเบียน) การชำระเงิน การจองล่วงหน้า บัตรรายเดือน และการวิเคราะห์ข้อมูล

> **หมายเหตุ:** ระบบต้องรองรับทั้งอาคารจอดรถ (Multi-level) และลานจอดรถ (Surface Lot) รวมถึงระบบ IoT Sensors สำหรับ Smart Parking

---

## 🔄 Core Flows / Flow หลัก

### 1. Slot Detection Flow / Flow การตรวจจับช่องจอด

```
┌─────────────────┐
│  IoT Sensors    │
│  Per Slot       │
│  - Ultrasonic   │
│  - Magnetic     │
│  - Camera (CV)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Detect         │
│  Occupancy      │
│  - Occupied     │
│  - Vacant       │
│  - Reserved     │
│  - Disabled     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Central │
│  Server         │
│  (Real-time)    │
└────────┬────────┘
         │
    ┌────┼──────────┐
    │    │          │
    ▼    ▼          ▼
┌─────┐┌──────┐┌────────┐
│LED  ││Mobile││Digital │
│Guide││App   ││Signage │
│Signs││Map   ││at Entry│
└─────┘└──────┘└────────┘
```

**ขั้นตอนการทำงาน:**

1. **IoT Sensors / เซ็นเซอร์ IoT**
   - Ultrasonic Sensor: ตรวจจับวัตถุด้านบนช่องจอด
   - Magnetic Sensor: ตรวจจับโลหะบนพื้น
   - Camera + Computer Vision: วิเคราะห์ภาพจากกล้อง
   - ส่งข้อมูลทุก 1-5 วินาที

2. **Detect Occupancy / ตรวจจับสถานะ**
   - Occupied (มีรถจอด) / Vacant (ว่าง)
   - Reserved (จองไว้) / Disabled (ช่องพิการ)
   - EV Charging (ช่อง EV)

3. **Update Server / อัปเดต Server**
   - ส่งข้อมูลสถานะแบบ Real-time
   - คำนวณจำนวนช่องว่างต่อชั้น/โซน
   - บันทึก Historical Data

4. **Display / แสดงผล**
   - LED Guide Signs: ไฟเขียว (ว่าง) / แดง (เต็ม) ที่ช่องจอด
   - Mobile App: แผนที่แสดงช่องว่าง Real-time
   - Digital Signage ที่ทางเข้า: แสดงจำนวนช่องว่างต่อชั้น

---

### 2. Entry Flow / Flow การเข้าอาคารจอดรถ

```
┌─────────────────┐
│  Vehicle        │
│  Approaches     │
│  Entry Gate     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  ANPR Camera    │
│  Reads License  │
│  Plate          │
└────────┬────────┘
         │
    ┌────┴──────────┐
    │               │
    ▼               ▼
┌──────────┐  ┌──────────┐
│Recognized│  │Unknown   │
│(Monthly/ │  │Vehicle   │
│Reserved) │  └────┬─────┘
└────┬─────┘       │
     │              ▼
     │        ┌──────────┐
     │        │Issue     │
     │        │Ticket /  │
     │        │QR Code   │
     │        └────┬─────┘
     │             │
     └─────────────┘
              │
              ▼
┌─────────────────┐
│  Record Entry   │
│  - Plate No.    │
│  - Timestamp    │
│  - Photo        │
│  - Slot Assign  │
│    (if guided)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Barrier Opens  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Guide to Slot  │
│  - LED Signs    │
│  - App Navigate │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Vehicle Approaches / รถเข้าใกล้**
   - รถมาถึงทางเข้า
   - ตรวจจับยานพาหนะด้วย Loop Detector

2. **ANPR Camera / กล้องอ่านป้ายทะเบียน**
   - ถ่ายภาพป้ายทะเบียน
   - OCR อ่านหมายเลขทะเบียน
   - เปรียบเทียบกับฐานข้อมูล

3. **Recognized vs Unknown / รู้จักหรือไม่**
   - Recognized: สมาชิกรายเดือน/จองไว้ → เปิดไม้กั้นทันที
   - Unknown: ออก Ticket/QR Code → สแกนเก็บไว้
   - VIP: ระบุช่องจอดสำรอง

4. **Record Entry / บันทึกข้อมูลเข้า**
   - หมายเลขทะเบียน + Timestamp
   - ถ่ายรูปรถ
   - กำหนดช่องจอดแนะนำ (ถ้ามีระบบ Guided)

5. **Open Barrier / เปิดไม้กั้น**
   - ยกไม้กั้นอัตโนมัติ
   - แสดงข้อมูลบนจอ (ยินดีต้อนรับ, ชั้นที่แนะนำ)

6. **Guide to Slot / นำทางไปช่องจอด**
   - LED Signs แสดงทิศทาง + จำนวนว่างต่อชั้น
   - App นำทางไปช่องจอดที่ใกล้ที่สุด

---

### 3. Exit Flow / Flow การออกจากอาคารจอดรถ

```
┌─────────────────┐
│  Vehicle        │
│  Approaches     │
│  Exit Gate      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  ANPR Camera    │
│  Reads Plate    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Lookup Entry   │
│  Record         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Payment  │
│  Status         │
└────────┬────────┘
         │
    ┌────┴──────────┐
    │               │
    ▼               ▼
┌──────────┐  ┌──────────┐
│Paid /    │  │Not Paid  │
│Monthly   │  └────┬─────┘
└────┬─────┘       │
     │              ▼
     │        ┌──────────┐
     │        │Pay at    │
     │        │Exit      │
     │        │- Card    │
     │        │- QR      │
     │        │- Cash    │
     │        └────┬─────┘
     │             │
     └─────────────┘
              │
              ▼
┌─────────────────┐
│  Record Exit    │
│  - Timestamp    │
│  - Duration     │
│  - Amount Paid  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Barrier Opens  │
│  & Vehicle Exits│
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Vehicle at Exit / รถที่ทางออก**
   - ANPR อ่านป้ายทะเบียน
   - ค้นหา Entry Record

2. **Check Payment / ตรวจสอบการชำระ**
   - สมาชิกรายเดือน: ผ่านได้ทันที
   - จ่ายล่วงหน้าแล้ว (Pre-paid): ผ่านได้ทันที
   - ยังไม่จ่าย: ต้องชำระก่อนออก

3. **Pay at Exit / จ่ายที่ทางออก**
   - บัตรเครดิต/เดบิต Contactless
   - สแกน QR Code
   - เงินสด (เฉพาะช่องมีพนักงาน)
   - Grace Period (เช่น 15 นาทีฟรี)

4. **Record Exit / บันทึกข้อมูลออก**
   - Timestamp ออก
   - คำนวณ Duration
   - บันทึกจำนวนเงินที่ชำระ

5. **Open Barrier / เปิดไม้กั้น**
   - ยกไม้กั้นอัตโนมัติ
   - อัปเดตช่องจอดเป็น Vacant

---

### 4. ANPR (Automatic Number Plate Recognition) Flow / Flow ระบบอ่านป้ายทะเบียน

```
┌─────────────────┐
│  Camera Captures│
│  Vehicle Image  │
│  (HD / IR)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Detect Plate   │
│  Region         │
│  (AI / OpenCV)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  OCR            │
│  Extract Text   │
│  - Province     │
│  - Number       │
│  - Thai/Eng     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Format         │
│  (กก 1234       │
│   กรุงเทพฯ)    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Valid │  │Cannot    │
│      │  │Read      │
└──┬───┘  └────┬─────┘
   │           └──► Manual Entry / Ticket
   ▼
┌─────────────────┐
│  Query Database │
│  - Member?      │
│  - Blacklist?   │
│  - Reserved?    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Return Result  │
│  & Take Action  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Camera Capture / กล้องถ่ายภาพ**
   - กล้อง HD + IR (อ่านได้ทั้งกลางวัน/กลางคืน)
   - ถ่ายหลายเฟรมเพื่อเพิ่มความแม่นยำ
   - รองรับทั้งป้ายทะเบียนไทยและต่างชาติ

2. **Detect Plate Region / ตรวจจับตำแหน่งป้าย**
   - AI/Deep Learning ตรวจจับตำแหน่งป้ายในภาพ
   - Crop เฉพาะส่วนป้ายทะเบียน
   - แก้ไข Perspective (มุมเอียง)

3. **OCR / อ่านตัวอักษร**
   - อ่านตัวอักษรภาษาไทย/อังกฤษ
   - อ่านจังหวัด
   - อ่านหมายเลข

4. **Validate Format / ตรวจสอบรูปแบบ**
   - ตรวจรูปแบบป้ายทะเบียนไทย (เช่น กก 1234 กรุงเทพมหานคร)
   - Confidence Score > 95%: ใช้อัตโนมัติ
   - Confidence Score < 95%: ส่งให้คนตรวจสอบ

5. **Query Database / สอบถามฐานข้อมูล**
   - ตรวจว่าเป็นสมาชิกรายเดือนหรือไม่
   - ตรวจ Blacklist (ค้างชำระ, ห้ามเข้า)
   - ตรวจว่าจองไว้หรือไม่

6. **Take Action / ดำเนินการ**
   - สมาชิก: เปิดไม้กั้นทันที
   - ทั่วไป: ออก Ticket
   - Blacklist: แจ้งเตือนเจ้าหน้าที่

---

### 5. Payment Flow / Flow การชำระเงิน

```
┌─────────────────┐
│  Calculate      │
│  Parking Fee    │
│  - Entry Time   │
│  - Exit Time    │
│  - Duration     │
│  - Rate         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply Rate     │
│  - Hourly       │
│  - Daily Max    │
│  - Night Rate   │
│  - Event Rate   │
│  - Validation   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Payment Options│
└────────┬────────┘
         │
    ┌────┼──────────┬──────────┐
    │    │          │          │
    ▼    ▼          ▼          ▼
┌─────┐┌──────┐┌────────┐┌──────────┐
│Pay  ││Kiosk ││App     ││Contactlss│
│Station│(Self)││Payment ││(Tap&Go)  │
│(Cash)││      ││(QR)   ││          │
└──┬──┘└──┬───┘└───┬────┘└────┬─────┘
   │      │        │          │
   └──────┼────────┼──────────┘
          │        │
          ▼        ▼
┌─────────────────┐
│  Issue Receipt  │
│  (Digital/Print)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Mark as Paid   │
│  (Valid 15 min  │
│   to exit)      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Calculate Fee / คำนวณค่าจอด**
   - ดึงเวลาเข้า-ออก
   - คำนวณ Duration
   - ใช้ Rate ที่เหมาะสม

2. **Apply Rate / ใช้อัตราค่าจอด**
   - Hourly: ชั่วโมงละ X บาท
   - Daily Max: ไม่เกิน X บาท/วัน
   - Night Rate: อัตรากลางคืน (ถูกกว่า)
   - Event Rate: อัตราพิเศษช่วงงานอีเวนต์
   - Validation: ส่วนลดจากร้านค้า (Stamp 2 ชม. ฟรี)

3. **Payment Options / ช่องทางชำระ**
   - Pay Station (จ่ายก่อนออก): เงินสด/บัตร
   - Kiosk (Self-service): บัตร/QR
   - App Payment: จ่ายผ่าน Mobile App
   - Contactless (Tap & Go): แตะบัตรที่ทางออก

4. **Issue Receipt / ออกใบเสร็จ**
   - ใบเสร็จดิจิทัล (Email/App)
   - ใบเสร็จพิมพ์ (ที่ Kiosk)
   - ใบกำกับภาษี (สำหรับธุรกิจ)

5. **Mark as Paid / ทำเครื่องหมายจ่ายแล้ว**
   - มีเวลา 15 นาทีออกจากอาคาร
   - ถ้าเกิน 15 นาที: คิดเงินเพิ่ม

---

### 6. Reservation Flow / Flow การจองล่วงหน้า

```
┌─────────────────┐
│  User Opens     │
│  Parking App    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Search Parking │
│  - Location     │
│  - Date/Time    │
│  - Duration     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  View Available │
│  Lots/Garages   │
│  - Distance     │
│  - Price        │
│  - Rating       │
│  - Amenities    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select & Pay   │
│  (Pre-pay)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Reservation    │
│  Confirmed      │
│  - QR Code      │
│  - Directions   │
│  - Time Window  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Arrive &       │
│  Scan QR at     │
│  Entry          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Reserved Slot  │
│  Highlighted    │
│  (LED Green)    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Search Parking / ค้นหาที่จอด**
   - ระบุตำแหน่ง (ใกล้ห้าง, สนามบิน, โรงพยาบาล)
   - เลือกวัน-เวลา-ระยะเวลา
   - แสดงผลบนแผนที่

2. **View Options / ดูตัวเลือก**
   - ระยะทางจากจุดหมาย
   - ราคา/ชั่วโมง
   - Rating จากผู้ใช้
   - สิ่งอำนวยความสะดวก (EV Charger, ห้องน้ำ, Security)

3. **Select & Pay / เลือกและจ่าย**
   - จองและชำระล่วงหน้า
   - ได้รับ QR Code สำหรับเข้า
   - กำหนด Time Window (เช่น จอง 10:00-18:00)

4. **Confirmation / ยืนยัน**
   - QR Code สำหรับสแกนเข้า
   - เส้นทางไปที่จอดรถ (Google Maps)
   - แจ้ง Time Window ที่จองไว้

5. **Arrive & Scan / มาถึงและสแกน**
   - สแกน QR ที่ทางเข้า → ไม้กั้นเปิด
   - หรือ ANPR จำป้ายทะเบียน (ถ้าลงทะเบียนไว้)

6. **Guided to Slot / นำทางไปช่องจอด**
   - LED ช่องจองแสดงสีเขียวกะพริบ
   - App นำทางไปช่องที่จอง

---

### 7. Monthly Pass Flow / Flow บัตรรายเดือน

```
┌─────────────────┐
│  Customer       │
│  Applies for    │
│  Monthly Pass   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Plan    │
│  - Standard     │
│  - Reserved Spot│
│  - Night Only   │
│  - Weekend Only │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Register       │
│  Vehicle        │
│  - License Plate│
│  - Make / Model │
│  - Color        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Pay Monthly    │
│  Fee            │
│  - One-time     │
│  - Auto-renew   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  ANPR Whitelist │
│  Updated        │
│  (Auto Entry/   │
│   Exit)         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Monthly        │
│  Usage Report   │
│  - Entry/Exit   │
│  - Duration     │
│  - Avg Stay     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Apply / สมัครบัตรรายเดือน**
   - กรอกข้อมูลส่วนบุคคล
   - เลือกอาคารจอดรถ/สาขา

2. **Select Plan / เลือกแผน**
   - Standard: เข้า-ออกไม่จำกัด (ไม่สำรองช่อง)
   - Reserved Spot: มีช่องจอดประจำ
   - Night Only: 18:00-08:00 (ราคาถูกกว่า)
   - Weekend Only: เสาร์-อาทิตย์

3. **Register Vehicle / ลงทะเบียนรถ**
   - ป้ายทะเบียน, ยี่ห้อ/รุ่น, สี
   - รองรับหลายคัน (Extra Fee)
   - เพิ่ม/ลบรถได้ผ่าน App

4. **Pay / ชำระ**
   - ชำระครั้งเดียว (รายเดือน)
   - Auto-renew (หักบัตรอัตโนมัติ)
   - ออกใบเสร็จ/ใบกำกับภาษี

5. **ANPR Whitelist / เข้าระบบ ANPR**
   - เพิ่มป้ายทะเบียนลง Whitelist
   - เข้า-ออกไม่ต้องหยิบ Ticket
   - ไม้กั้นเปิดอัตโนมัติ

6. **Usage Report / รายงานการใช้งาน**
   - สรุปจำนวนครั้งเข้า-ออก
   - เวลาเฉลี่ยที่จอด
   - ส่งรายงานรายเดือนให้สมาชิก

---

### 8. Analytics Flow / Flow การวิเคราะห์ข้อมูล

```
┌─────────────────┐
│  Collect Data   │
│  - Entry/Exit   │
│  - Occupancy    │
│  - Revenue      │
│  - Duration     │
│  - Peak Hours   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Process &      │
│  Aggregate      │
│  - Hourly       │
│  - Daily        │
│  - Monthly      │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────┐
│  Dashboard                      │
│  ┌──────────────────────────┐   │
│  │ Occupancy Rate: 78%      │   │
│  │ Revenue Today: ฿45,230   │   │
│  │ Avg Duration: 3.2 hrs    │   │
│  │ Peak Hour: 17:00-18:00   │   │
│  │ Monthly Pass: 120 active │   │
│  └──────────────────────────┘   │
└────────┬────────────────────────┘
         │
         ▼
┌─────────────────┐
│  Insights &     │
│  Optimization   │
│  - Dynamic Price│
│  - Capacity Plan│
│  - Maintenance  │
│    Schedule     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Collect Data / เก็บข้อมูล**
   - ข้อมูลเข้า-ออกทุกคัน
   - อัตราการครองพื้นที่ (Occupancy Rate)
   - รายได้รายวัน/เดือน
   - ระยะเวลาจอดเฉลี่ย
   - ชั่วโมงพีค

2. **Process & Aggregate / ประมวลผล**
   - รวบรวมเป็นรายชั่วโมง/วัน/เดือน
   - คำนวณ KPI หลัก
   - สร้าง Heatmap การใช้งาน

3. **Dashboard / แดชบอร์ด**
   - Occupancy Rate: อัตราการใช้งาน
   - Revenue: รายได้
   - Average Duration: เวลาจอดเฉลี่ย
   - Peak Hours: ชั่วโมงเร่งด่วน
   - Monthly Pass: จำนวนสมาชิก

4. **Insights & Optimization / ข้อมูลเชิงลึก**
   - Dynamic Pricing: ปรับราคาตามอุปสงค์
   - Capacity Planning: วางแผนขยายที่จอด
   - Maintenance Schedule: วางแผนซ่อมบำรุงช่วง Off-peak
   - Revenue Optimization: วิเคราะห์ช่องทางรายได้

---

## 📝 Notes / หมายเหตุ

### Error Handling / การจัดการข้อผิดพลาด

- ทุก Flow ต้องมี Error Handling ครบถ้วน
- ANPR อ่านไม่ได้: Fallback เป็น Ticket/QR Code
- Sensor Failure: ใช้ Camera Backup / Mark as Unknown
- Payment Failed: อนุญาตให้จ่ายที่ Counter
- Barrier Malfunction: เปิดค้าง + Alert เจ้าหน้าที่
- Power Outage: UPS สำรองไฟ + Gate Manual Override

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- ANPR ต้องประมวลผล < 500ms
- Sensor Data: ใช้ MQTT Protocol (Lightweight)
- ใช้ Time-series DB สำหรับ Occupancy Data
- ใช้ Cache + Pub/Sub สำหรับ Real-time Display
- Edge Computing ที่ Gate (ลด Latency)
- Dashboard ใช้ Pre-aggregated Data

### Security Considerations / ข้อควรพิจารณาด้านความปลอดภัย

- PCI DSS สำหรับ Payment
- ANPR Data (ป้ายทะเบียน) เป็น PII ต้อง Encrypt
- CCTV Integration สำหรับ Security
- Tamper Detection สำหรับ Sensors
- PDPA: กำหนดระยะเก็บข้อมูล (เช่น 90 วัน)
- Access Control สำหรับ Staff Portal

### Integration Points / จุดเชื่อมต่อกับระบบอื่น

- Payment Gateway (Contactless, QR, Mobile)
- Google Maps / Waze สำหรับ Navigation
- ระบบ Building Management (BMS)
- CCTV / Security System
- EV Charger Management
- ระบบ Retail (Validation/Stamp จากร้านค้า)
- Parking Aggregator Apps (ParkMobile, SpotHero)
- Traffic Police / Fine System (กรณีจอดผิดที่)

---

**Last Updated:** February 24, 2026
