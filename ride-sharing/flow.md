# Ride-Sharing / Ride-Hailing System Flow / Flow ระบบเรียกรถ

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ Ride-Sharing / Ride-Hailing ครอบคลุมกระบวนการสำคัญตั้งแต่การสมัครคนขับ การเรียกรถ การจับคู่คนขับ ระบบ Surge Pricing การติดตามแบบ Real-time การเดินทาง การชำระเงิน การให้คะแนนรีวิว ระบบความปลอดภัย รายได้คนขับ และการยกเลิก

> **หมายเหตุ:** ระบบ Ride-Sharing ต้องอาศัย Geospatial Database, Real-time Location Tracking และ Matching Algorithm ที่มีประสิทธิภาพสูง เพื่อรองรับผู้ใช้งานจำนวนมากพร้อมกัน

---

## 🔄 Core Flows / Flow หลัก

### 1. Driver Onboarding Flow / Flow การสมัครเป็นคนขับ

```
┌─────────────────┐
│  Driver         │
│  Registration   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Basic Info     │
│  - Full Name    │
│  - Phone        │
│  - Email        │
│  - City         │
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
│  Document       │
│  Upload         │
│  - Driver Lic.  │
│  - National ID  │
│  - Vehicle Reg. │
│  - Insurance    │
│  - Profile Photo│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Vehicle Info   │
│  Registration   │
│  - Make/Model   │
│  - Year         │
│  - Color        │
│  - License Plate│
│  - Vehicle Type │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Document       │
│  Verification   │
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
   │         └──► Request Re-upload
   │
   ▼
┌─────────────────┐
│  Background     │
│  Check          │
│  - Criminal Rec.│
│  - Driving Rec. │
│  - Sex Offender │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Clear │  │Flagged│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Reject Application
   │              └──► Notify Driver
   │
   ▼
┌─────────────────┐
│  Online         │
│  Training       │
│  - App Tutorial │
│  - Safety Rules │
│  - Service Std. │
│  - Quiz / Exam  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Allow Retake
   │
   ▼
┌─────────────────┐
│  Vehicle        │
│  Inspection     │
│  (If Required)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Activate       │
│  Driver Account │
│  - Status: Active│
│  - Assign Zone  │
│  - Set Commission│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Welcome   │
│  + First Trip   │
│  Bonus Info     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Driver Registration / การลงทะเบียนคนขับ**
   - รับข้อมูลพื้นฐาน (ชื่อ, เบอร์โทร, อีเมล, เมืองที่ให้บริการ)
   - ตรวจสอบ Duplicate Phone/Email
   - ส่ง OTP ยืนยันเบอร์โทร

2. **Document Upload / อัปโหลดเอกสาร**
   - ใบขับขี่ (ตรวจสอบวันหมดอายุ)
   - บัตรประชาชน/หนังสือเดินทาง
   - ทะเบียนรถ (ต้องตรงกับข้อมูลรถ)
   - ประกันภัยรถยนต์
   - รูปถ่ายโปรไฟล์ (Face Verification)

3. **Vehicle Info Registration / ลงทะเบียนข้อมูลรถ**
   - ยี่ห้อ/รุ่น/ปี/สี
   - หมายเลขทะเบียน
   - ประเภทรถ (Economy, Comfort, Premium, XL)
   - ตรวจสอบว่ารถผ่านเกณฑ์อายุรถ (เช่น ไม่เกิน 10 ปี)

4. **Document Verification / ตรวจสอบเอกสาร**
   - OCR อ่านข้อมูลจากเอกสาร
   - ตรวจสอบ Cross-reference ระหว่างเอกสาร
   - Manual Review สำหรับกรณีที่ไม่ชัดเจน

5. **Background Check / ตรวจสอบประวัติ**
   - ประวัติอาชญากรรม
   - ประวัติการขับขี่ (ใบสั่ง, อุบัติเหตุ)
   - ตรวจสอบ Sex Offender Registry
   - ตรวจสอบ Watchlist

6. **Online Training / อบรมออนไลน์**
   - วิธีใช้งานแอป (รับงาน, นำทาง, สิ้นสุดทริป)
   - กฎความปลอดภัย
   - มาตรฐานการให้บริการ
   - สอบผ่านแบบทดสอบ (คะแนนขั้นต่ำ 80%)

7. **Vehicle Inspection / ตรวจสภาพรถ** (ถ้าจำเป็น)
   - ตรวจสภาพรถ ณ ศูนย์บริการ
   - ตรวจความสะอาด, ระบบเบรก, ยาง, ไฟ

8. **Activate Driver Account / เปิดใช้งานบัญชีคนขับ**
   - ตั้งสถานะ Active
   - กำหนดโซนให้บริการ
   - ตั้งค่าอัตราคอมมิชชัน (เช่น 20-25%)
   - ส่งอีเมลต้อนรับพร้อมข้อมูลโบนัสเที่ยวแรก

---

### 2. Ride Request Flow / Flow การเรียกรถ

```
┌─────────────────┐
│  Rider Opens    │
│  App            │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Pickup     │
│  Location       │
│  - GPS Auto     │
│  - Manual Pin   │
│  - Search Addr  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Dropoff    │
│  Location       │
│  - Search Addr  │
│  - Saved Places │
│  - Recent Trips │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Ride    │
│  Type           │
│  - Economy      │
│  - Comfort      │
│  - Premium      │
│  - XL (6 seats) │
│  - Moto         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Show Fare      │
│  Estimate       │
│  - Base Fare    │
│  - Distance     │
│  - Duration     │
│  - Surge (if)   │
│  - ETA          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Payment │
│  Method         │
│  - Cash         │
│  - Card         │
│  - Wallet       │
│  - Corporate    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add Options    │
│  (Optional)     │
│  - Promo Code   │
│  - Add Stop     │
│  - Schedule     │
│  - Notes        │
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
┌──────┐  ┌──────────┐
│Valid │  │No Drivers│
│      │  │Available │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Show "No drivers nearby"
   │              └──► Suggest retry / schedule
   │
   ▼
┌─────────────────┐
│  Enter Matching │
│  Queue          │
│  ► Go to Flow 3 │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Rider Opens App / ผู้โดยสารเปิดแอป**
   - ดึง GPS Location ปัจจุบัน
   - แสดงแผนที่พร้อม Available Drivers บนแผนที่
   - โหลด Saved Places, Recent Trips

2. **Set Pickup Location / ตั้งจุดรับ**
   - Auto-detect จาก GPS
   - ลาก Pin บนแผนที่
   - พิมพ์ค้นหาที่อยู่ (Geocoding API)
   - Reverse Geocode เพื่อแสดงชื่อสถานที่

3. **Set Dropoff Location / ตั้งจุดหมาย**
   - ค้นหาจากชื่อสถานที่ / ที่อยู่
   - เลือกจาก Saved Places (บ้าน, ที่ทำงาน)
   - เลือกจากประวัติการเดินทาง
   - รองรับหลายจุดหมาย (Multi-stop)

4. **Select Ride Type / เลือกประเภทรถ**
   - แสดงประเภทรถที่พร้อมให้บริการ
   - แสดง ETA และราคาโดยประมาณของแต่ละประเภท
   - Highlight ตัวเลือกที่แนะนำ

5. **Show Fare Estimate / แสดงราคาโดยประมาณ**
   - คำนวณจาก Base Fare + (Distance × Rate/km) + (Duration × Rate/min)
   - รวม Surge Multiplier (ถ้ามี)
   - แสดงช่วงราคา (เช่น ฿85 - ฿110)
   - แสดง ETA สำหรับรถมาถึง

6. **Select Payment Method / เลือกวิธีชำระ**
   - เงินสด, บัตรเครดิต/เดบิต, E-Wallet, บัญชีองค์กร
   - ตรวจสอบว่าบัตร/Wallet มียอดเพียงพอ (Pre-authorization)

7. **Add Options / เพิ่มตัวเลือก** (ถ้าต้องการ)
   - ใส่โค้ดส่วนลด (Promo Code)
   - เพิ่มจุดจอดระหว่างทาง
   - จองล่วงหน้า (Scheduled Ride)
   - โน้ตถึงคนขับ

8. **Confirm Request / ยืนยันการเรียกรถ**
   - ตรวจสอบว่ามี Drivers ในพื้นที่
   - Pre-authorize Payment (กรณีบัตร/Wallet)
   - สร้าง Ride Request Record
   - ส่งเข้า Matching Queue

---

### 3. Driver Matching Flow / Flow การจับคู่คนขับ

```
┌─────────────────┐
│  Ride Request   │
│  Enters Queue   │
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
┌──────┐  ┌──────────┐
│Found │  │None Found│
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Expand Radius
   │              └──► Still None?
   │                   └──► Notify Rider
   │
   ▼
┌─────────────────┐
│  Rank Drivers   │
│  Algorithm      │
│  - Proximity    │
│  - Rating       │
│  - Acceptance % │
│  - Ride Type    │
│  - Heading Dir. │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Request   │
│  to Top Driver  │
│  (Push Notif.)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Driver         │
│  Response       │
│  Timer: 15 sec  │
└────────┬────────┘
         │
    ┌────┼────────┐
    │    │        │
    ▼    ▼        ▼
┌────┐┌──────┐┌───────┐
│Acpt││Decl. ││Timeout│
└─┬──┘└──┬───┘└──┬────┘
  │      │       │
  │      │       └──► Next Driver in Queue
  │      │            └──► Repeat Match
  │      │
  │      └──► Update Decline Count
  │           └──► Next Driver in Queue
  │
  ▼
┌─────────────────┐
│  Match          │
│  Confirmed      │
│  - Assign Trip  │
│  - Notify Rider │
│  - Share ETA    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Driver Heads   │
│  to Pickup      │
│  ► Go to Flow 6 │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Ride Request Enters Queue / คำขอเข้า Queue**
   - บันทึก Request พร้อม Pickup/Dropoff Coordinates
   - เริ่ม Matching Timer (timeout หลัง ~60 วินาที)
   - ตั้งสถานะ: `matching`

2. **Find Nearby Available Drivers / ค้นหาคนขับใกล้เคียง**
   - ค้นหาจาก Geospatial Index (เช่น Redis GEO, PostGIS, H3)
   - รัศมีเริ่มต้น 3 km ขยายได้ถึง 8 km
   - กรอง: Online, Available, Ride Type ตรง, ไม่อยู่ระหว่างทริป
   - กรอง: ไม่ถูก Block โดย Rider หรือ Rider ถูก Block โดย Driver

3. **Rank Drivers / จัดอันดับคนขับ**
   - **Proximity (40%):** ระยะทางจากจุดรับ
   - **Rating (20%):** คะแนนเฉลี่ย
   - **Acceptance Rate (20%):** อัตราการรับงาน
   - **Heading Direction (10%):** ทิศทางที่กำลังขับมาหาจุดรับ
   - **Completion Rate (10%):** อัตราการทำทริปสำเร็จ

4. **Send Request to Top Driver / ส่งคำขอไปคนขับอันดับ 1**
   - ส่ง Push Notification พร้อมเสียงแจ้งเตือน
   - แสดงข้อมูล: จุดรับ, จุดหมาย, ราคาประมาณ, ระยะทาง
   - ตั้ง Timer 15 วินาที

5. **Driver Response / การตอบรับของคนขับ**
   - **Accept:** จับคู่สำเร็จ → สร้าง Trip
   - **Decline:** บันทึก Decline → ส่งคำขอไปคนขับถัดไป
   - **Timeout:** ถือเป็น Decline → ส่งคำขอไปคนขับถัดไป
   - Decline มากเกินไปอาจลดลำดับความสำคัญใน Matching

6. **Match Confirmed / จับคู่สำเร็จ**
   - สร้าง Trip Record (status: `driver_assigned`)
   - ส่ง Push Notification ไป Rider พร้อมข้อมูลคนขับ (ชื่อ, รูป, ทะเบียนรถ, Rating)
   - แสดง ETA คนขับมาถึงจุดรับ
   - เริ่ม Real-time Tracking

---

### 4. Surge / Dynamic Pricing Flow / Flow ราคาแบบ Dynamic (Surge)

```
┌─────────────────┐
│  Monitor Zone   │
│  Demand vs      │
│  Supply         │
│  (Every 2 min)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  D/S Ratio      │
│  per Zone       │
│  (H3 Hex Grid)  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌────────┐
│Normal│  │High    │
│D/S   │  │Demand  │
└──┬───┘  └──┬─────┘
   │         │
   │         ▼
   │    ┌─────────────────┐
   │    │  Calculate      │
   │    │  Surge          │
   │    │  Multiplier     │
   │    │  (1.2x - 3.0x)  │
   │    └────────┬────────┘
   │             │
   │             ▼
   │    ┌─────────────────┐
   │    │  Apply Cap       │
   │    │  (Max 3.0x)      │
   │    │  + Smoothing     │
   │    └────────┬────────┘
   │             │
   ▼             ▼
┌─────────────────┐
│  Set Zone       │
│  Multiplier     │
│  (1.0x or Nx)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Rider Requests │
│  Ride           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Show Updated   │
│  Price with     │
│  Surge Notice   │
│  "1.5x higher   │
│   than usual"   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Accept│  │Decline│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Offer Notification
   │              "We'll notify you
   │               when price drops"
   │
   ▼
┌─────────────────┐
│  Confirm Ride   │
│  at Surge Price │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Monitor Zone Demand vs Supply / ตรวจสอบ Demand-Supply ตามโซน**
   - แบ่งพื้นที่เป็น Hexagonal Grid (H3 Resolution ~7)
   - นับจำนวน Active Requests (Demand) ในแต่ละ Hex
   - นับจำนวน Available Drivers (Supply) ในแต่ละ Hex
   - คำนวณทุก 2 นาที

2. **Calculate D/S Ratio / คำนวณอัตราส่วน Demand/Supply**
   - Ratio = Active Requests / Available Drivers
   - Ratio < 1.5 → Normal Pricing (1.0x)
   - Ratio 1.5-2.0 → Light Surge (1.2x - 1.5x)
   - Ratio 2.0-3.0 → Moderate Surge (1.5x - 2.0x)
   - Ratio > 3.0 → Heavy Surge (2.0x - 3.0x)

3. **Calculate Surge Multiplier / คำนวณตัวคูณ Surge**
   - ใช้ Sigmoid Function เพื่อให้เปลี่ยนแปลงอย่างนุ่มนวล
   - พิจารณาปัจจัยเสริม: สภาพอากาศ, อีเวนต์, ช่วงเวลา
   - Smoothing: ค่อยๆ ขึ้น/ลง ไม่กระโดดฉับพลัน
   - Hard Cap: ไม่เกิน 3.0x (หรือตามกฎหมายท้องถิ่น)

4. **Show Updated Price / แสดงราคาที่ปรับแล้ว**
   - แสดงราคาใหม่ที่รวม Surge
   - แสดงข้อความชัดเจน เช่น "ราคาสูงกว่าปกติ 1.5 เท่า"
   - แสดงแผนที่ Heat Map ของ Surge Zones
   - ถ้า Rider ปฏิเสธ: เสนอแจ้งเตือนเมื่อราคาลดลง

5. **Rider Accepts/Declines / ผู้โดยสารยอมรับ/ปฏิเสธ**
   - Accept: ล็อกราคา Surge ณ เวลานั้น (ราคาจะไม่เพิ่มขึ้นอีก)
   - Decline: เสนอ Notification เมื่อราคาลดลง
   - ราคาที่ล็อกมีอายุ 5 นาที

---

### 5. Real-time Tracking Flow / Flow การติดตามแบบเรียลไทม์

```
┌─────────────────┐
│  Driver App     │
│  GPS Update     │
│  (Every 3-5 sec)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate &     │
│  Filter GPS     │
│  - Accuracy     │
│  - Speed Check  │
│  - Jitter Filter│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Driver  │
│  Location       │
│  (Redis GEO)    │
└────────┬────────┘
         │
    ┌────┴────────────┐
    │                 │
    ▼                 ▼
┌──────────┐  ┌───────────┐
│ Calculate│  │ Broadcast │
│ ETA      │  │ to Rider  │
│ (Routing │  │ (WebSocket│
│  Engine) │  │  / SSE)   │
└──┬───────┘  └───────────┘
   │
   ▼
┌─────────────────┐
│  Update Route   │
│  Display        │
│  on Rider Map   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Status         │
│  Updates        │
│  - "Driver is   │
│    on the way"  │
│  - "Arriving    │
│    in 3 min"    │
│  - "Driver has  │
│    arrived"     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Push           │
│  Notifications  │
│  at Milestones  │
│  - Accepted     │
│  - Near Pickup  │
│  - Arrived      │
│  - Trip Started │
│  - Near Dropoff │
│  - Trip Ended   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Driver App GPS Update / แอปคนขับส่ง GPS**
   - ส่งพิกัด GPS ทุก 3-5 วินาที
   - Payload: lat, lng, heading, speed, accuracy, timestamp
   - ใช้ Battery-efficient Location Provider
   - Switch ไป Foreground Location เมื่ออยู่ระหว่างทริป

2. **Validate & Filter GPS / ตรวจสอบและกรอง GPS**
   - ตรวจ Accuracy (ตัดข้อมูลที่ accuracy > 50m)
   - ตรวจ Speed (ตัดข้อมูลที่ speed ผิดปกติ เช่น > 200 km/h)
   - Kalman Filter สำหรับลด Jitter
   - ตรวจจับ GPS Spoofing

3. **Update Driver Location / อัปเดตตำแหน่งคนขับ**
   - เก็บใน Redis GEO (GEOADD) สำหรับ Real-time Query
   - เก็บใน TimeSeries DB สำหรับ Trip History
   - อัปเดต Geospatial Index สำหรับ Matching

4. **Calculate ETA / คำนวณ ETA**
   - ใช้ Routing Engine (OSRM / Google Directions API)
   - พิจารณาสภาพจราจร Real-time
   - Recalculate เมื่อคนขับออกนอกเส้นทาง
   - อัปเดต ETA ทุก 30 วินาที

5. **Broadcast to Rider / ส่งข้อมูลไป Rider**
   - WebSocket Connection สำหรับ Live Updates
   - ส่งพิกัดคนขับ, ETA, เส้นทาง
   - Fallback ไป SSE ถ้า WebSocket ไม่ได้

6. **Status Updates / อัปเดตสถานะ**
   - `driver_assigned` → "คนขับกำลังมาหาคุณ"
   - `driver_arriving` → "คนขับจะถึงใน 3 นาที" (ETA < 3 min)
   - `driver_arrived` → "คนขับถึงจุดรับแล้ว"
   - `trip_started` → "เริ่มการเดินทาง"
   - `near_dropoff` → "ใกล้ถึงจุดหมายแล้ว"
   - `trip_ended` → "ถึงจุดหมายแล้ว"

7. **Push Notifications / การแจ้งเตือน**
   - ส่ง Push Notification ที่ Milestone สำคัญ
   - รองรับ Silent Push สำหรับอัปเดต Background
   - ส่ง SMS Fallback กรณีไม่ได้รับ Push

---

### 6. Trip Flow / Flow การเดินทาง

```
┌─────────────────┐
│  Driver Heading │
│  to Pickup      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Driver Arrives │
│  at Pickup      │
│  (Geo-fence     │
│   ~100m radius) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Wait for Rider │
│  Timer: 5 min   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌────────┐
│Rider │  │No-Show │
│Boards│  │Timeout │
└──┬───┘  └──┬─────┘
   │         │
   │         └──► Cancel Trip
   │              └──► Charge No-Show Fee
   │                   └──► ► Go to Flow 11
   │
   ▼
┌─────────────────┐
│  Verify Rider   │
│  (Optional)     │
│  - PIN Code     │
│  - Name Confirm │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Start Trip     │
│  - Start Meter  │
│  - Start Route  │
│  - Share Trip   │
│    Link Active  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Navigate to    │
│  Dropoff        │
│  - Turn-by-turn │
│  - Alt Routes   │
│  - Traffic Info │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  In-Trip Safety │
│  Monitoring     │
│  - Speed Alert  │
│  - Route Deviate│
│  - Long Stop    │
│  - SOS Active   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Arrive at      │
│  Dropoff        │
│  (Geo-fence     │
│   ~200m radius) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  End Trip       │
│  - Stop Meter   │
│  - Calc Fare    │
│  - Show Summary │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  ► Go to Flow 7 │
│  (Payment)      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Driver Heading to Pickup / คนขับมุ่งหน้าไปจุดรับ**
   - แสดงเส้นทางไปจุดรับ (Turn-by-turn Navigation)
   - อัปเดต ETA ให้ Rider ตลอดเวลา
   - Rider สามารถส่งข้อความ/โทรหาคนขับได้

2. **Driver Arrives at Pickup / คนขับถึงจุดรับ**
   - ตรวจจับอัตโนมัติด้วย Geo-fence (รัศมี ~100m)
   - หรือคนขับกด "I've Arrived"
   - ส่ง Push Notification ให้ Rider
   - เริ่มนับ Wait Timer (5 นาที)

3. **Wait for Rider / รอผู้โดยสาร**
   - แสดง Countdown Timer ให้คนขับ
   - Rider ได้รับแจ้ง "คนขับถึงแล้ว รอรับ"
   - ถ้าครบ 5 นาที Rider ไม่มา → No-Show
   - คนขับสามารถ Cancel ได้หลัง 5 นาที (ไม่โดนปรับ)

4. **Verify Rider / ตรวจสอบผู้โดยสาร** (ตามนโยบาย)
   - Rider แจ้ง PIN Code 4 หลักให้คนขับ
   - หรือคนขับยืนยันชื่อ Rider
   - ป้องกันการขึ้นรถผิดคัน

5. **Start Trip / เริ่มทริป**
   - คนขับกด "Start Trip"
   - เริ่มนับ Distance + Duration (Meter)
   - บันทึกจุดเริ่มต้นจริง (อาจต่างจาก Pickup ที่ตั้งไว้)
   - ลิงก์แชร์ทริปพร้อมใช้งาน

6. **Navigate to Dropoff / นำทางไปจุดหมาย**
   - Turn-by-turn Navigation
   - เส้นทางทางเลือก (ถ้ารถติด)
   - แสดงสภาพจราจร Real-time
   - รองรับการเปลี่ยนจุดหมายระหว่างทาง

7. **In-Trip Safety Monitoring / ตรวจสอบความปลอดภัยระหว่างทริป**
   - แจ้งเตือนเมื่อขับเร็วเกินกำหนด
   - ตรวจจับเมื่อออกนอกเส้นทาง (Route Deviation Alert)
   - ตรวจจับเมื่อหยุดนานผิดปกติ
   - ปุ่ม SOS พร้อมใช้งานตลอดเวลา

8. **Arrive at Dropoff / ถึงจุดหมาย**
   - ตรวจจับ Geo-fence (รัศมี ~200m จากจุดหมาย)
   - หรือคนขับกด "End Trip"
   - หยุด Meter
   - บันทึกจุดสิ้นสุดจริง

9. **End Trip / สิ้นสุดทริป**
   - คำนวณ Final Fare (Distance + Duration + Surge + Tolls - Promo)
   - แสดง Trip Summary (เส้นทาง, ระยะทาง, เวลา, ค่าโดยสาร)
   - บันทึก Trip Route (Polyline) สำหรับ Audit

---

### 7. Payment Flow / Flow การชำระเงิน

```
┌─────────────────┐
│  Trip Ended     │
│  Calculate      │
│  Final Fare     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Fare           │
│  Breakdown      │
│  - Base Fare    │
│  - Distance     │
│  - Duration     │
│  - Surge        │
│  - Tolls/Fees   │
│  - Promo Disc.  │
│  = Total        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Payment  │
│  Method         │
└────────┬────────┘
         │
    ┌────┼────────┐
    │    │        │
    ▼    ▼        ▼
┌────┐┌──────┐┌──────┐
│Cash││Card  ││Wallet│
└─┬──┘└──┬───┘└──┬───┘
  │      │       │
  │      ▼       ▼
  │  ┌──────────────┐
  │  │Process       │
  │  │Digital       │
  │  │Payment       │
  │  └──────┬───────┘
  │         │
  │    ┌────┴────┐
  │    │         │
  │    ▼         ▼
  │ ┌──────┐ ┌──────┐
  │ │Success│ │Failed│
  │ └──┬───┘ └──┬───┘
  │    │        │
  │    │        └──► Retry / Alt Method
  │    │
  ▼    ▼
┌─────────────────┐
│  Check Split    │
│  Fare?          │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│No    │  │Yes   │
│Split │  │Split │
└──┬───┘  └──┬───┘
   │         │
   │         ▼
   │    ┌─────────────────┐
   │    │  Calculate      │
   │    │  Each Share      │
   │    │  Charge Each    │
   │    │  Rider          │
   │    └────────┬────────┘
   │             │
   ▼             ▼
┌─────────────────┐
│  Deduct         │
│  Commission     │
│  (20-25%)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Credit Driver  │
│  Earnings       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Receipt        │
│  - Trip Details │
│  - Fare Details │
│  - Route Map    │
│  - Send Email   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Calculate Final Fare / คำนวณค่าโดยสารสุดท้าย**
   - Base Fare (ค่าเริ่มต้น)
   - Distance Fare = ระยะทาง × อัตรา/km
   - Duration Fare = เวลา × อัตรา/นาที
   - Surge Multiplier (ถ้ามี)
   - ค่าผ่านทาง / ค่าธรรมเนียมพิเศษ
   - หัก Promo Code / Discount
   - ค่าโดยสารขั้นต่ำ (Minimum Fare)

2. **Fare Breakdown / รายละเอียดค่าโดยสาร**
   - แสดงให้ Rider เห็นทุกรายการ
   - เปรียบเทียบราคาประมาณ vs ราคาจริง
   - ถ้าต่างกันมาก (> 20%) → แจ้ง Fare Review

3. **Process Payment / ดำเนินการชำระ**
   - **Cash:** แจ้งคนขับรับเงินสด → บันทึกว่ารับแล้ว
   - **Card:** Capture Pre-authorized Amount / Charge ใหม่
   - **Wallet:** หักยอด E-Wallet
   - **Corporate:** Charge ไปบัญชีองค์กร

4. **Split Fare / แบ่งจ่ายค่าโดยสาร** (ถ้ามี)
   - Rider เชิญเพื่อนแบ่งจ่ายก่อนเริ่มทริป
   - คำนวณส่วนแบ่งเท่าๆ กัน หรือตามที่กำหนด
   - Charge แต่ละคนแยกกัน
   - ถ้าคนใดจ่ายไม่ได้ → Rider หลักรับผิดชอบ

5. **Deduct Commission / หักค่าคอมมิชชัน**
   - หักค่า Platform Commission (20-25%)
   - บวก Bonus/Incentive (ถ้ามี)
   - คำนวณ Net Earnings สำหรับคนขับ

6. **Credit Driver Earnings / เครดิตรายได้คนขับ**
   - เพิ่มยอดใน Driver Wallet
   - กรณี Cash: หัก Commission จาก Wallet แทน (เพราะคนขับรับเงินสดไปแล้ว)
   - บันทึก Earnings Record

7. **Generate Receipt / สร้างใบเสร็จ**
   - สร้างใบเสร็จ Digital (ใน App + Email)
   - แสดง: รายละเอียดทริป, ค่าโดยสาร, เส้นทาง, วิธีชำระ
   - เก็บ Receipt สำหรับ Rider ดาวน์โหลด/พิมพ์

---

### 8. Rating & Review Flow / Flow การให้คะแนนและรีวิว

```
┌─────────────────┐
│  Trip Completed │
│  + Payment Done │
└────────┬────────┘
         │
    ┌────┴────────────┐
    │                 │
    ▼                 ▼
┌──────────┐  ┌───────────┐
│ Rider    │  │ Driver    │
│ Rates    │  │ Rates     │
│ Driver   │  │ Rider     │
│ (1-5 ★)  │  │ (1-5 ★)   │
└──┬───────┘  └──┬────────┘
   │             │
   ▼             ▼
┌──────────┐  ┌───────────┐
│ Optional │  │ Optional  │
│ Comment  │  │ Tags      │
│ + Tags   │  │ "Great    │
│ "Clean   │  │  convo"   │
│  car"    │  │ "Polite"  │
└──┬───────┘  └──┬────────┘
   │             │
   ▼             ▼
┌─────────────────┐
│  Save Ratings   │
│  (Double-blind) │
│  Neither sees   │
│  until both     │
│  submit         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Average │
│  Ratings        │
│  (Rolling 500   │
│   trips)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Low      │
│  Rating?        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Normal│  │Low (≤3★) │
└──────┘  └──┬───────┘
             │
             ▼
┌─────────────────┐
│  Trigger        │
│  Follow-up      │
│  - Ask Reason   │
│  - Report Issue │
│  - Auto-flag    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Driver   │
│  Avg Rating     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│≥ 4.6 │  │< 4.6     │
│OK    │  │Warning   │
└──────┘  └──┬───────┘
             │
             ▼
┌─────────────────┐
│  Improvement    │
│  Plan           │
│  - Training     │
│  - Probation    │
│  - Deactivate   │
│    (if < 4.2)   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Trip Completed / ทริปเสร็จสิ้น**
   - แสดงหน้าจอให้คะแนนทันทีหลังจบทริป
   - Rider ให้คะแนนคนขับ (1-5 ดาว)
   - Driver ให้คะแนน Rider (1-5 ดาว)

2. **Rating Submission / ส่งคะแนน**
   - ใช้ระบบ Double-blind (ไม่เห็นคะแนนอีกฝ่ายจนกว่าทั้งสองให้คะแนน)
   - เพิ่ม Comment (ข้อความ) ได้
   - เลือก Predefined Tags (เช่น "รถสะอาด", "ขับดี", "สุภาพ")
   - ถ้าไม่ให้คะแนนภายใน 24 ชม. → Auto-rate 5 ดาว

3. **Update Average Ratings / อัปเดตคะแนนเฉลี่ย**
   - คำนวณ Rolling Average จาก 500 ทริปล่าสุด
   - ให้น้ำหนักกับทริปล่าสุดมากกว่า (Weighted Moving Average)
   - แสดงคะแนนเฉลี่ยบน Profile

4. **Low Rating Follow-up / ติดตามคะแนนต่ำ**
   - คะแนน ≤ 3 ดาว → ถาม Rider เหตุผล (Predefined Options)
   - คะแนน ≤ 2 ดาว → Auto-flag สำหรับ Review
   - คะแนน 1 ดาว → Immediate Review + Contact Rider

5. **Driver Rating Threshold / เกณฑ์คะแนนคนขับ**
   - ≥ 4.8 → Excellent: ได้ Bonus/Priority Matching
   - 4.6 - 4.8 → Good: ปกติ
   - 4.2 - 4.6 → Warning: ส่งคำเตือน + แนะนำปรับปรุง
   - < 4.2 → Probation: จำกัดจำนวนทริป + บังคับอบรม
   - < 4.0 → Deactivation: ปิดบัญชีชั่วคราว / ถาวร

---

### 9. Safety & Emergency Flow / Flow ความปลอดภัยและฉุกเฉิน

```
┌─────────────────┐
│  Safety         │
│  Features       │
│  (Always Active)│
└────────┬────────┘
         │
    ┌────┼────────────────┐
    │    │                │
    ▼    ▼                ▼
┌──────┐┌────────┐┌───────────┐
│SOS   ││Share   ││Emergency  │
│Button││Trip    ││Contact    │
└──┬───┘└──┬─────┘└──┬────────┘
   │       │         │
   │       ▼         ▼
   │  ┌─────────┐ ┌──────────┐
   │  │Generate │ │Auto-Send │
   │  │Live Link│ │Updates to│
   │  │to Share │ │Emergency │
   │  │w/ Anyone│ │Contacts  │
   │  └─────────┘ └──────────┘
   │
   ▼
┌─────────────────┐
│  SOS Activated  │
│  by Rider or    │
│  Driver         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Collect Data   │
│  - Live Location│
│  - Trip Details │
│  - Audio Record │
│  - Both Profiles│
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────────┐ ┌────────────┐
│Contact   │ │Notify      │
│Local     │ │Safety Team │
│Emergency │ │(In-app     │
│(911/191) │ │Response)   │
└──────────┘ └──────┬─────┘
                    │
                    ▼
             ┌─────────────────┐
             │  Safety Agent   │
             │  Responds       │
             │  - Call User    │
             │  - Assess Sit.  │
             │  - Coordinate   │
             └────────┬────────┘
                      │
                      ▼
             ┌─────────────────┐
             │  Create         │
             │  Incident       │
             │  Report         │
             └────────┬────────┘
                      │
                      ▼
             ┌─────────────────┐
             │  Follow-up      │
             │  - Investigation│
             │  - Insurance    │
             │  - Account Act. │
             │  - Law Enforce. │
             └─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Safety Features (Always Active) / ฟีเจอร์ความปลอดภัย (ทำงานตลอด)**
   - ปุ่ม SOS แสดงตลอดเวลาระหว่างทริป
   - Share Trip Link สำหรับแชร์ให้คนรู้จักติดตาม
   - Emergency Contact ที่ตั้งไว้ล่วงหน้า
   - ระบบ Detect อัตโนมัติ (เช่น รถหยุดนานผิดปกติ, ออกนอกเส้นทาง)

2. **Share Trip / แชร์ทริป**
   - สร้าง Live Tracking Link (ไม่ต้องมีแอป)
   - แชร์ผ่าน SMS, LINE, WhatsApp ฯลฯ
   - แสดง: คนขับ, ทะเบียนรถ, เส้นทาง, ETA
   - Auto-share ได้ (ส่งอัตโนมัติทุกทริป)

3. **Emergency Contact / ผู้ติดต่อฉุกเฉิน**
   - ตั้งค่าผู้ติดต่อฉุกเฉินได้สูงสุด 5 คน
   - Auto-notify เมื่อเกิดเหตุ SOS
   - ส่ง Real-time Location ให้ผู้ติดต่อ

4. **SOS Activated / กดปุ่ม SOS**
   - เก็บข้อมูลทันที: Live Location, Trip Details, Audio Recording
   - แสดงตัวเลือก: โทร 191 (ตำรวจ), โทร 1669 (กู้ชีพ), ติดต่อ Safety Team
   - แจ้ง Emergency Contacts อัตโนมัติ
   - เริ่มบันทึกเสียงอัตโนมัติ

5. **Safety Team Response / ทีมความปลอดภัยตอบสนอง**
   - Safety Agent โทรหาผู้ใช้ภายใน 60 วินาที
   - ประเมินสถานการณ์
   - ประสานงานกับตำรวจ/กู้ชีพถ้าจำเป็น
   - สร้าง Incident Report

6. **Incident Report / รายงานเหตุการณ์**
   - บันทึกรายละเอียดเหตุการณ์
   - แนบหลักฐาน (Audio, GPS Trail, Screenshots)
   - ส่งให้ทีมสอบสวน

7. **Follow-up / การติดตามผล**
   - สอบสวนเหตุการณ์
   - ดำเนินการกับบัญชี (Suspend/Deactivate ถ้าจำเป็น)
   - ประสานงานประกันภัย
   - ส่งต่อหน่วยงานบังคับใช้กฎหมาย (ถ้าจำเป็น)
   - ติดตามผลกับผู้เสียหาย

---

### 10. Driver Earnings & Payout Flow / Flow รายได้และการจ่ายเงินคนขับ

```
┌─────────────────┐
│  Trip Completed │
│  Calculate      │
│  Earnings       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Trip Earnings  │
│  = Fare         │
│  - Commission   │
│  + Tips         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Bonus    │
│  & Incentives   │
│  - Quest Bonus  │
│  - Peak Hours   │
│  - Streak Bonus │
│  - Referral     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│No    │  │Bonus     │
│Bonus │  │Earned    │
└──┬───┘  └──┬───────┘
   │         │
   │         ▼
   │    ┌─────────────────┐
   │    │  Add Bonus to   │
   │    │  Earnings       │
   │    └────────┬────────┘
   │             │
   ▼             ▼
┌─────────────────┐
│  Update Driver  │
│  Wallet Balance │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Cash Trip?     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│No    │  │Yes       │
│      │  │Deduct    │
│      │  │Commission│
│      │  │from      │
│      │  │Wallet    │
└──┬───┘  └──┬───────┘
   │         │
   ▼         ▼
┌─────────────────┐
│  Weekly Payout  │
│  Schedule       │
│  (Every Monday) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Payout Amount  │
│  = Wallet Bal.  │
│  - Pending Fees │
│  - Adjustments  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Transfer to    │
│  Bank Account   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Succ. │  │Failed│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Retry Next Day
   │              └──► Notify Driver
   │
   ▼
┌─────────────────┐
│  Generate       │
│  Earnings       │
│  Statement      │
│  + Tax Report   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Trip Earnings / รายได้ต่อทริป**
   - Gross Fare (ค่าโดยสารรวม)
   - หัก Platform Commission (20-25%)
   - บวก Tips จาก Rider (ถ้ามี)
   - Net Earnings = Gross - Commission + Tips

2. **Bonus & Incentives / โบนัสและแรงจูงใจ**
   - **Quest Bonus:** ทำครบ X ทริปใน Y ชั่วโมง ได้โบนัส
   - **Peak Hour Bonus:** ขับช่วงชั่วโมงเร่งด่วนได้เพิ่ม
   - **Streak Bonus:** รับงานติดต่อกัน X ทริปไม่ปฏิเสธ
   - **Referral Bonus:** แนะนำคนขับ/Rider ใหม่
   - **Area Bonus:** ขับในพื้นที่ที่ต้องการคนขับเพิ่ม

3. **Update Driver Wallet / อัปเดต Wallet คนขับ**
   - เพิ่มยอด Net Earnings + Bonus
   - กรณี Cash Trip: คนขับรับเงินสดไปแล้ว → หัก Commission จาก Wallet
   - ถ้า Wallet ติดลบ: หักจาก Payout ครั้งถัดไป

4. **Weekly Payout / จ่ายเงินรายสัปดาห์**
   - จ่ายทุกวันจันทร์ (หรือตามที่กำหนด)
   - รองรับ Instant Payout (จ่ายทันที, มีค่าธรรมเนียม)
   - คำนวณยอดจ่าย = Wallet Balance - Pending Fees - Adjustments

5. **Transfer to Bank / โอนเงินเข้าบัญชี**
   - โอนผ่านระบบ Direct Debit / Bank Transfer
   - ถ้าโอนไม่สำเร็จ → Retry วันถัดไป + แจ้งคนขับ
   - ตรวจสอบข้อมูลบัญชีธนาคาร

6. **Earnings Statement & Tax Report / ใบแจ้งรายได้และรายงานภาษี**
   - สร้าง Weekly / Monthly Earnings Statement
   - แสดง: จำนวนทริป, รายได้, Commission, Bonus, Tips, Payout
   - สร้างรายงานภาษีประจำปี (สำหรับยื่นภาษี)
   - ดาวน์โหลดเป็น PDF / CSV

---

### 11. Cancellation Flow / Flow การยกเลิก

```
┌─────────────────┐
│  Cancellation   │
│  Request        │
└────────┬────────┘
         │
    ┌────┴────────────┐
    │                 │
    ▼                 ▼
┌──────────┐  ┌───────────┐
│ Rider    │  │ Driver    │
│ Cancels  │  │ Cancels   │
└──┬───────┘  └──┬────────┘
   │             │
   ▼             ▼
┌──────────┐  ┌───────────┐
│Check     │  │Check      │
│Timing    │  │Reason     │
└──┬───────┘  └──┬────────┘
   │             │
   ▼             ▼
┌──────────────┐ ┌────────────────┐
│Before Match: │ │Valid Reason:   │
│ Free Cancel  │ │ - Rider no-show│
│              │ │ - Safety       │
│After Match:  │ │ - Emergency    │
│ < 2 min Free │ │ ► No Penalty   │
│ > 2 min Fee  │ │                │
│              │ │Invalid Reason: │
│Driver En     │ │ ► Warning /    │
│Route:        │ │   Penalty      │
│ Cancel Fee   │ └────────┬───────┘
└──────┬───────┘          │
       │                  │
       ▼                  ▼
┌─────────────────┐
│  Apply          │
│  Cancellation   │
│  Fee?           │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Yes   │  │No    │
│Fee   │  │Free  │
└──┬───┘  └──┬───┘
   │         │
   ▼         │
┌──────────┐ │
│Charge    │ │
│Cancel Fee│ │
│(฿20-50)  │ │
└──┬───────┘ │
   │         │
   ▼         ▼
┌─────────────────┐
│  Update Trip    │
│  Status:        │
│  "Cancelled"    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  No-Show Policy │
│  (If Applicable)│
│  - Driver waited│
│    5+ min       │
│  - Charge Rider │
│    No-Show Fee  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Driver  │
│  Availability   │
│  ► Back to      │
│    Available    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Log Cancel     │
│  Reason         │
│  + Update Stats │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Rider Cancels / Rider ยกเลิก**
   - **ก่อนจับคู่:** ยกเลิกฟรีเสมอ
   - **หลังจับคู่ < 2 นาที:** ยกเลิกฟรี
   - **หลังจับคู่ > 2 นาที:** เสียค่ายกเลิก (฿20-50)
   - **คนขับ En Route / Arrived:** เสียค่ายกเลิก
   - Rider ต้องเลือกเหตุผลการยกเลิก

2. **Driver Cancels / คนขับยกเลิก**
   - **เหตุผลที่ยอมรับ (No Penalty):**
     - Rider ไม่มาที่จุดรับ (No-Show หลังรอ 5 นาที)
     - ปัญหาความปลอดภัย
     - เหตุฉุกเฉิน
     - Rider ขอเปลี่ยนจุดหมายไกลเกิน
   - **เหตุผลที่ไม่ยอมรับ (Penalty):**
     - ยกเลิกบ่อยเกินไป → ลดลำดับ Matching
     - ยกเลิกโดยไม่มีเหตุผล → Warning

3. **Cancellation Fee / ค่ายกเลิก**
   - คิดค่ายกเลิก ฿20-50 (ตามเงื่อนไข)
   - Charge จากวิธีชำระที่เลือกไว้
   - ค่ายกเลิกส่วนหนึ่งจ่ายให้คนขับ (ชดเชยเวลา)

4. **No-Show Policy / นโยบาย No-Show**
   - คนขับรอที่จุดรับ ≥ 5 นาที
   - โทรหา Rider อย่างน้อย 1 ครั้ง
   - กด "Rider No-Show" → ยกเลิกทริป + คิด No-Show Fee จาก Rider
   - No-Show Fee: ฿30-60

5. **Update Availability / อัปเดตสถานะพร้อมรับงาน**
   - คนขับกลับสถานะ Available ทันที
   - กลับเข้า Matching Pool
   - Rider สามารถเรียกรถใหม่ได้ทันที

6. **Log & Stats / บันทึกและสถิติ**
   - บันทึกเหตุผลการยกเลิก
   - อัปเดต Cancellation Rate ของทั้ง Rider และ Driver
   - Cancellation Rate สูงเกินไป → แจ้งเตือน / จำกัดการใช้งาน

---

## 📝 Notes / หมายเหตุ

### Geospatial / ระบบ Geospatial

- **Geospatial Index:** ใช้ H3 Hexagonal Grid (Uber H3) หรือ PostGIS สำหรับ Spatial Queries
- **Driver Location Store:** Redis GEO (GEOADD/GEOSEARCH) สำหรับ Real-time Driver Location
- **Geocoding:** Google Maps / Mapbox / HERE Maps สำหรับ Address ↔ Coordinates
- **Routing Engine:** OSRM (Open Source) หรือ Google Directions API สำหรับ ETA / Route
- **Map Tiles:** Mapbox GL / Google Maps SDK สำหรับแสดงแผนที่บน Client
- **Geofencing:** ใช้สำหรับ Airport Zones, Restricted Areas, Pickup/Dropoff Detection

### Scalability / ความสามารถในการรองรับ

- **Matching Service:** Horizontally Scalable, Partition by City/Zone
- **Location Updates:** ใช้ Message Queue (Kafka / Redis Streams) รับ GPS Updates จากคนขับหลักแสนคนพร้อมกัน
- **WebSocket Connections:** ใช้ Redis Pub/Sub สำหรับ Fan-out Location Updates
- **Database:** Read Replica สำหรับ Read-heavy Queries, Sharding by City
- **Caching:** Redis Cache สำหรับ Surge Pricing, Driver Profiles, Ride Config
- **CDN:** Cache Static Assets (Map Tiles, Images)
- **Peak Handling:** Auto-scaling based on Active Rides metric, Pre-warm ช่วงเทศกาล

### Safety / ความปลอดภัย

- **SOS Integration:** เชื่อมต่อกับหมายเลขฉุกเฉินท้องถิ่น (191, 1669)
- **Audio Recording:** บันทึกเสียงระหว่างทริปเมื่อเปิดใช้งาน (ทั้ง 2 ฝ่ายต้องยินยอม)
- **Driver Verification:** Face Recognition ยืนยันตัวตนคนขับก่อนเริ่มงานแต่ละวัน (Random Check)
- **Ride Check:** AI ตรวจจับเมื่อทริปหยุดนานผิดปกติ, ออกนอกเส้นทาง, หรือเกิดอุบัติเหตุ (Crash Detection)
- **Background Re-check:** ตรวจสอบประวัติคนขับซ้ำทุกปี
- **Insurance:** ประกันอุบัติเหตุสำหรับทุกทริป (Rider + Driver)
- **Data Privacy:** ซ่อนเบอร์โทรจริง (Number Masking), ลบ GPS Trail หลัง 90 วัน

### Compliance / การปฏิบัติตามกฎหมาย

- **PDPA / GDPR:** ปฏิบัติตามกฎหมายคุ้มครองข้อมูลส่วนบุคคล
- **Transport Regulations:** ปฏิบัติตามกฎหมายขนส่งสาธารณะของแต่ละเมือง/ประเทศ
- **Tax Compliance:** คนขับเป็น Independent Contractor, ออกรายงานภาษีสำหรับยื่นภาษีเงินได้
- **Accessibility:** รองรับผู้โดยสารพิการ (Wheelchair Accessible Vehicles)
- **Price Transparency:** แสดงราคาชัดเจนก่อนจอง, แจ้ง Surge Pricing ชัดเจน
- **Driver Working Hours:** จำกัดชั่วโมงขับรถ (เช่น ไม่เกิน 12 ชม./วัน) เพื่อป้องกัน Fatigue

### Performance / ประสิทธิภาพ

- **Matching Latency:** จับคู่คนขับภายใน 10 วินาที (P95)
- **Location Update Processing:** < 100 ms per update
- **ETA Calculation:** < 500 ms
- **API Response Time:** < 300 ms (P95)
- **Push Notification Delivery:** < 2 วินาที
- **Uptime SLA:** 99.95% (ไม่เกิน 4.4 ชั่วโมง downtime/ปี)
- **Concurrent Active Trips:** รองรับ 100,000+ ทริปพร้อมกัน
- **GPS Update Throughput:** รองรับ 500,000+ updates/sec

---

**Last Updated:** February 24, 2026
