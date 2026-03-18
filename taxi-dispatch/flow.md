# Taxi Dispatch System Flow / Flow ระบบเรียกแท็กซี่

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบเรียกแท็กซี่ ครอบคลุมกระบวนการตั้งแต่การเรียกรถ การจัดส่ง การติดตาม GPS การคำนวณค่าโดยสาร ไปจนถึงการวิเคราะห์ข้อมูล

---

## 🔄 Core Flows / Flow หลัก

### 1. Call/App Request Flow / Flow การเรียกแท็กซี่ผ่านโทรศัพท์/แอป

```
┌─────────────────┐
│  Passenger      │
│  Opens App /    │
│  Calls Center   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Pickup     │
│  Location       │
│  (GPS / Manual) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set            │
│  Destination    │
│  (Optional)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select         │
│  Vehicle Type   │
│  - Standard     │
│  - Premium      │
│  - XL/Van       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Estimate       │
│  Fare &         │
│  ETA            │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Confirm        │
│  Request        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Confirm│ │Cancel│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Cancel & Record
   │
   ▼
┌─────────────────┐
│  Enter          │
│  Dispatch       │
│  Queue          │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Passenger Opens App / ผู้โดยสารเปิดแอป**
   - เปิดแอปและ Login
   - ระบบขอ Location Permission
   - แสดงแผนที่บริเวณใกล้เคียง

2. **Set Pickup Location / กำหนดจุดรับ**
   - GPS Auto-detect
   - วางหมุดบนแผนที่
   - พิมพ์ที่อยู่
   - เลือก Saved Location (บ้าน, ที่ทำงาน)

3. **Set Destination / กำหนดจุดหมาย** (ไม่บังคับ)
   - พิมพ์ที่อยู่ปลายทาง
   - เลือกจาก Saved/Recent Locations
   - ไม่ระบุ (ใช้มิเตอร์)

4. **Select Vehicle Type / เลือกประเภทรถ**
   - Standard Taxi: รถแท็กซี่ปกติ
   - Premium: รถหรู
   - XL/Van: รถใหญ่ 7 ที่นั่ง
   - แสดง Surge Pricing (ถ้ามี)

5. **Estimate Fare & ETA / ประเมินค่าโดยสารและเวลา**
   - คำนวณจาก Distance + Time
   - แสดงช่วงราคา (Min-Max)
   - แสดง ETA ของรถที่ใกล้สุด

6. **Confirm Request / ยืนยันคำขอ**
   - ยืนยัน Pickup/Destination
   - เลือก Payment Method
   - กดยืนยัน

---

### 2. Dispatch Flow / Flow การจัดส่งรถ

```
┌─────────────────┐
│  Request        │
│  Enters         │
│  Dispatch       │
│  Engine         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Find Nearby    │
│  Available      │
│  Drivers        │
│  (Radius Search)│
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Found │  │None  │
│      │  │Available│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Expand Radius / Wait
   │
   ▼
┌─────────────────┐
│  Rank Drivers   │
│  - Distance     │
│  - Rating       │
│  - Acceptance   │
│    Rate         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Request   │
│  to Top Driver  │
│  (15 sec timer) │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Accept│  │Decline│
│      │  │/Timeout│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Send to Next Driver
   │
   ▼
┌─────────────────┐
│  Driver         │
│  Assigned       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify         │
│  Passenger      │
│  (Driver Info   │
│   + ETA)        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Request Enters Dispatch Engine / คำขอเข้า Dispatch Engine**
   - จัดลำดับตามเวลาส่ง
   - ตรวจสอบ Surge Pricing Zone
   - จัดกลุ่มตาม Vehicle Type

2. **Find Nearby Available Drivers / ค้นหาคนขับใกล้เคียง**
   - ค้นหาภายในรัศมี 3 กม.
   - กรองเฉพาะ Status = Available
   - กรองตาม Vehicle Type
   - ใช้ Geospatial Index (R-tree)

3. **Rank Drivers / จัดอันดับคนขับ**
   - Distance to Pickup (น้ำหนัก 50%)
   - Driver Rating (น้ำหนัก 20%)
   - Acceptance Rate (น้ำหนัก 15%)
   - Completion Rate (น้ำหนัก 15%)

4. **Send Request to Top Driver / ส่งคำขอให้คนขับอันดับ 1**
   - ส่ง Push Notification
   - แสดง Pickup Location + ระยะทาง
   - Timer 15 วินาที
   - แสดง Fare Estimate

5. **Driver Assigned / มอบหมายคนขับ**
   - อัปเดต Driver Status = Busy
   - สร้าง Trip Record
   - บันทึก Assignment Time

6. **Notify Passenger / แจ้งผู้โดยสาร**
   - ชื่อคนขับ, รูปถ่าย
   - ทะเบียนรถ, สีรถ, ยี่ห้อ
   - Rating ของคนขับ
   - ETA ถึงจุดรับ

---

### 3. GPS Tracking Flow / Flow การติดตาม GPS

```
┌─────────────────┐
│  Driver App     │
│  Sends GPS      │
│  (Every 3-5 sec)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Server         │
│  Receives       │
│  Location       │
│  Update         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  GPS Data       │
│  (Accuracy,     │
│   Speed)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update         │
│  Real-time      │
│  Map            │
│  (Passenger App)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Updated ETA    │
│  (Traffic-aware)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Geofence       │
│  Detection      │
│  (Near Pickup/  │
│   Destination)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Store Trip     │
│  Route          │
│  History        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Driver App Sends GPS / แอปคนขับส่ง GPS**
   - ส่งทุก 3-5 วินาที (ระหว่างเดินทาง)
   - ส่งทุก 30 วินาที (รอรับงาน)
   - ข้อมูล: Lat, Lng, Speed, Bearing, Accuracy

2. **Server Receives Location Update / เซิร์ฟเวอร์รับข้อมูล**
   - รับผ่าน WebSocket/MQTT
   - บันทึกใน Memory (Redis)
   - Queue สำหรับ Persistence

3. **Validate GPS Data / ตรวจสอบข้อมูล GPS**
   - Accuracy Filter (ไม่รับ Accuracy > 50m)
   - Speed Validation (ไม่เกิน 200 km/h)
   - Jump Detection (ไม่กระโดดไกลเกินไป)
   - Kalman Filter สำหรับ Smoothing

4. **Update Real-time Map / อัปเดตแผนที่แบบ Real-time**
   - Push ไปยังแอปผู้โดยสาร
   - แสดง Car Icon Animation
   - แสดง Route Line

5. **Calculate Updated ETA / คำนวณ ETA ใหม่**
   - ใช้ Real-time Traffic Data
   - ปรับ ETA ทุก 30 วินาที
   - แจ้งเตือนถ้า ETA เปลี่ยนมาก

6. **Geofence Detection / ตรวจจับ Geofence**
   - Near Pickup (200m): แจ้ง "รถใกล้ถึงแล้ว"
   - At Pickup: แจ้ง "รถถึงแล้ว" + เริ่มรอ
   - Near Destination: เตรียม End Trip

7. **Store Trip Route History / เก็บประวัติเส้นทาง**
   - บันทึก GPS Points ทั้งหมด
   - ใช้สำหรับ Dispute Resolution
   - ใช้สำหรับ Route Optimization

---

### 4. Meter Calculation Flow / Flow การคำนวณค่าโดยสาร

```
┌─────────────────┐
│  Trip Started   │
│  (Meter On)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Base Fare      │
│  Applied        │
│  (35 THB)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Distance       │
│  Component      │
│  (per km rate)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Time           │
│  Component      │
│  (per min when  │
│   speed < 6km/h)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply          │
│  Surcharges     │
│  - Night        │
│  - Airport      │
│  - Expressway   │
│  - Surge        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply          │
│  Discounts      │
│  - Promo Code   │
│  - Loyalty      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Final Fare     │
│  Calculation    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Trip Started / เริ่มเดินทาง**
   - คนขับกด "Start Trip"
   - บันทึก Start Time, Start Location
   - เริ่ม Meter

2. **Base Fare Applied / ค่าเริ่มต้น**
   - ค่าเริ่มต้น (Flag Drop): 35 บาท
   - ครอบคลุม 1 กม. แรก

3. **Calculate Distance Component / คำนวณส่วนระยะทาง**
   - 1-10 กม.: 5.50 บาท/กม.
   - 10-20 กม.: 6.50 บาท/กม.
   - 20-40 กม.: 7.50 บาท/กม.
   - 40-60 กม.: 8.00 บาท/กม.
   - > 60 กม.: 8.50 บาท/กม.

4. **Calculate Time Component / คำนวณส่วนเวลา**
   - เมื่อความเร็ว < 6 กม./ชม. (รถติด/หยุดนิ่ง)
   - อัตรา: 2 บาท/นาที
   - คำนวณจาก GPS Speed

5. **Apply Surcharges / เพิ่มค่าธรรมเนียม**
   - Night Surcharge (00:00-05:00): +20%
   - Airport Surcharge: +50 บาท
   - Expressway Toll: ตามจริง
   - Surge Pricing: 1.2x - 3.0x (ตาม Demand)

6. **Apply Discounts / ใช้ส่วนลด**
   - Promo Code
   - Loyalty Points
   - Package/Subscription Credit

7. **Final Fare Calculation / คำนวณค่าโดยสารสุดท้าย**
   - Base + Distance + Time + Surcharges - Discounts
   - ปัดเศษ (ขึ้น/ลง)
   - แสดงรายละเอียด Breakdown

---

### 5. Payment Flow / Flow การชำระเงิน

```
┌─────────────────┐
│  Trip Ends      │
│  (Meter Off)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Display        │
│  Final Fare     │
│  to Passenger   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select         │
│  Payment Method │
│  - Cash         │
│  - Credit Card  │
│  - QR/PromptPay │
│  - Wallet       │
└────────┬────────┘
         │
    ┌────┴──────────┐
    │    │          │
    ▼    ▼          ▼
┌──────┐┌──────┐ ┌──────┐
│Cash  ││Card  │ │Digital│
└──┬───┘└──┬───┘ └──┬───┘
   │       │        │
   ▼       ▼        ▼
┌──────┐┌──────┐ ┌──────┐
│Driver││Process│ │Process│
│Confirms││Payment│ │Payment│
│Cash  ││Gateway│ │       │
└──┬───┘└──┬───┘ └──┬───┘
   │       │        │
   └───────┼────────┘
           │
           ▼
┌─────────────────┐
│  Generate       │
│  Receipt        │
│  (Digital)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Rate Trip      │
│  & Driver       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Trip Ends / เดินทางเสร็จ**
   - คนขับกด "End Trip"
   - บันทึก End Time, End Location
   - หยุด Meter

2. **Display Final Fare / แสดงค่าโดยสาร**
   - แสดงทั้งในแอปผู้โดยสารและคนขับ
   - แสดง Breakdown (Distance, Time, Surcharge)
   - แสดง Route Map

3. **Select Payment Method / เลือกวิธีชำระเงิน**
   - Cash: จ่ายเงินสด
   - Credit/Debit Card: ตัดบัตร
   - QR Payment / PromptPay
   - In-app Wallet

4. **Process Payment / ประมวลผลการชำระ**
   - Cash: คนขับยืนยันรับเงิน
   - Card: ส่งไป Payment Gateway
   - Digital: ตัดจาก Wallet/Bank

5. **Generate Receipt / ออกใบเสร็จ**
   - ส่ง Digital Receipt ทาง Email/App
   - แสดง Trip Summary
   - รวม Fare Breakdown + Route

6. **Rate Trip & Driver / ให้คะแนน**
   - Rating 1-5 ดาว
   - ความคิดเห็น (ไม่บังคับ)
   - Report ปัญหา (ถ้ามี)
   - Tips (ทิปเพิ่มเติม)

---

### 6. Driver Assignment Flow / Flow การจัดการคนขับ

```
┌─────────────────┐
│  Driver         │
│  Registers      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Document       │
│  Verification   │
│  - License      │
│  - Vehicle Reg  │
│  - Insurance    │
│  - Background   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Reject & Notify
   │
   ▼
┌─────────────────┐
│  Vehicle        │
│  Inspection     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Training /     │
│  Onboarding     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Driver Goes    │
│  Online         │
│  (Start Shift)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Available      │
│  for Dispatch   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Monitor        │
│  Performance    │
│  KPIs           │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Driver Registers / คนขับสมัคร**
   - กรอกข้อมูลส่วนตัว
   - ข้อมูลรถ
   - บัญชีธนาคาร

2. **Document Verification / ตรวจสอบเอกสาร**
   - ใบขับขี่สาธารณะ
   - ทะเบียนรถ (สีเขียว-เหลือง)
   - พ.ร.บ. + ประกันภัยรถ
   - ตรวจประวัติอาชญากรรม

3. **Vehicle Inspection / ตรวจสภาพรถ**
   - ตรวจสภาพรถตามมาตรฐาน
   - ตรวจ Meter Calibration
   - ตรวจ GPS Device
   - ตรวจ Camera (ถ้ามี)

4. **Training / Onboarding / อบรม**
   - อบรมการใช้แอป
   - อบรม Service Standard
   - อบรมความปลอดภัย
   - ทดสอบก่อนเริ่มงาน

5. **Driver Goes Online / คนขับเปิดรับงาน**
   - เปิดแอปและกด "Go Online"
   - ส่ง GPS Location
   - Status = Available

6. **Monitor Performance KPIs / ติดตาม KPIs**
   - Acceptance Rate (> 85%)
   - Cancellation Rate (< 5%)
   - Rating Score (> 4.0)
   - Trips per Day
   - Revenue per Trip

---

### 7. Receipt & Trip History Flow / Flow ใบเสร็จและประวัติการเดินทาง

```
┌─────────────────┐
│  Trip           │
│  Completed      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Trip Record    │
│  - Route        │
│  - Duration     │
│  - Distance     │
│  - Fare         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Store          │
│  Trip Data      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Digital   │
│  Receipt        │
│  (Email/App)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Trip           │
│  Accessible in  │
│  History Tab    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Dispute /      │
│  Report Option  │
│  (within 7 days)│
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Generate Trip Record / สร้างบันทึกการเดินทาง**
   - Route Map (เส้นทางจริง)
   - ระยะเวลา (Start-End)
   - ระยะทาง (กม.)
   - ค่าโดยสาร Breakdown

2. **Store Trip Data / จัดเก็บข้อมูล**
   - บันทึกใน Database
   - เก็บ GPS Trail
   - เก็บ Payment Info

3. **Send Digital Receipt / ส่งใบเสร็จดิจิทัล**
   - Email/In-app Receipt
   - PDF สำหรับ Download
   - รองรับใบกำกับภาษี

4. **Trip Accessible in History / ดูได้ในประวัติ**
   - ค้นหาตามวันที่
   - กรองตามสถานะ
   - Re-book จาก History

5. **Dispute / Report Option / ร้องเรียน/รายงาน**
   - ร้องเรียนค่าโดยสาร
   - รายงานคนขับ
   - รายงานของหาย
   - ภายใน 7 วัน

---

### 8. Analytics & Reporting Flow / Flow การวิเคราะห์ข้อมูล

```
┌─────────────────┐
│  Collect        │
│  Trip Data      │
│  (All Sources)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Demand         │
│  Forecasting    │
│  (by Area/Time) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Supply-Demand  │
│  Heatmap        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Dynamic        │
│  Pricing        │
│  Adjustment     │
│  (Surge)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Driver         │
│  Performance    │
│  Dashboard      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Business       │
│  Intelligence   │
│  Reports        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Collect Trip Data / รวบรวมข้อมูลการเดินทาง**
   - ข้อมูล Trip ทั้งหมด
   - GPS Data
   - Payment Data
   - Rating Data

2. **Demand Forecasting / คาดการณ์ Demand**
   - ML Model ทำนาย Demand ตามพื้นที่/เวลา
   - พิจารณา: วันหยุด, สภาพอากาศ, Event
   - แจ้ง Driver ให้ไปรอบริเวณที่มี Demand สูง

3. **Supply-Demand Heatmap / แผนที่ Supply-Demand**
   - แสดง Hotspot ที่มี Demand สูง
   - แสดง Driver Availability
   - แสดง Surge Zone

4. **Dynamic Pricing Adjustment / ปรับราคาอัตโนมัติ**
   - Surge Multiplier ตาม Supply/Demand Ratio
   - Maximum Cap (3.0x)
   - Notify ผู้โดยสารก่อนยืนยัน

5. **Driver Performance Dashboard / Dashboard คนขับ**
   - รายได้วันนี้/สัปดาห์/เดือน
   - จำนวน Trip
   - Rating Trend
   - Acceptance/Cancellation Rate

6. **Business Intelligence Reports / รายงาน BI**
   - Revenue Report
   - Market Share Analysis
   - Customer Retention Rate
   - Operational Efficiency

---

## 📝 Notes / หมายเหตุ

### Safety Features / ฟีเจอร์ด้านความปลอดภัย

- **Emergency Button**: ผู้โดยสารกด SOS แจ้งตำรวจ
- **Trip Sharing**: แชร์เส้นทางให้คนรู้จัก
- **In-car Camera**: บันทึกภาพในรถ
- **Speed Alert**: แจ้งเตือนเมื่อขับเร็วเกินกำหนด
- **Driver Verification**: Face Recognition ก่อนเริ่มงาน

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- ใช้ Redis/Memcached สำหรับ Driver Location Cache
- ใช้ WebSocket สำหรับ Real-time Updates
- ใช้ Geospatial Index (PostGIS/H3) สำหรับ Nearby Search
- ใช้ Message Queue (Kafka) สำหรับ GPS Data Stream
- ใช้ CDN สำหรับ Map Tiles

### Regulatory Compliance / การปฏิบัติตามกฎหมาย

- พ.ร.บ. รถยนต์ (ใบอนุญาตขับรถสาธารณะ)
- อัตราค่าโดยสารตามที่กำหนด (กรมการขนส่งทางบก)
- ประกันภัยภาคบังคับ
- กฎหมายคุ้มครองข้อมูลส่วนบุคคล (PDPA)

---

**Last Updated:** February 24, 2026
