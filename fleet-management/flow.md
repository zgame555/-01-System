# Fleet Management System Flow / Flow ระบบจัดการยานพาหนะ

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ Fleet Management ครอบคลุมกระบวนการสำคัญตั้งแต่การลงทะเบียนยานพาหนะ การติดตาม GPS การจัดตารางซ่อมบำรุง การจัดการเชื้อเพลิง การจัดการคนขับ การวางแผนเที่ยววิ่ง การตรวจสอบมาตรฐาน และการวิเคราะห์ข้อมูลยานพาหนะ

---

## 🔄 Core Flows / Flow หลัก

### 1. Vehicle Registration Flow / Flow การลงทะเบียนยานพาหนะ

```
┌─────────────────┐
│  Vehicle        │
│  Acquisition    │
│  (Buy/Lease)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Enter Vehicle  │
│  Master Data    │
│  (VIN, Model)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Upload         │
│  Documents      │
│  (Registration, │
│  Insurance)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Install IoT    │
│  / Telematics   │
│  Device         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Configure      │
│  Device &       │
│  Alerts         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Initial        │
│  Inspection     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Schedule Repair
   │
   ▼
┌─────────────────┐
│  Activate       │
│  Vehicle        │
│  (Status=Active)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign to      │
│  Base/Depot     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Vehicle Acquisition / การจัดหายานพาหนะ**
   - ซื้อหรือเช่ายานพาหนะ
   - รับมอบจาก Dealer/Lessor
   - บันทึกข้อมูลการจัดหา (Cost, Lease Term)

2. **Enter Vehicle Master Data / บันทึกข้อมูลหลักยานพาหนะ**
   - VIN (Vehicle Identification Number)
   - ยี่ห้อ, รุ่น, ปี, สี
   - Engine Type, Fuel Type
   - Payload Capacity

3. **Upload Documents / อัปโหลดเอกสาร**
   - ทะเบียนรถ
   - ประกันภัย (พ.ร.บ. + ประกันภัยชั้น 1-3)
   - ใบอนุญาตขนส่ง (ถ้ามี)
   - สัญญาเช่า (ถ้าเป็น Lease)

4. **Install IoT/Telematics Device / ติดตั้งอุปกรณ์ IoT**
   - ติดตั้ง GPS Tracker
   - ติดตั้ง OBD-II Dongle
   - ติดตั้ง Dashcam (ถ้ามี)
   - ทดสอบการเชื่อมต่อ

5. **Configure Device & Alerts / ตั้งค่าอุปกรณ์และการแจ้งเตือน**
   - ตั้งค่า Geofence
   - ตั้งค่า Speed Alert Threshold
   - ตั้งค่า Idle Time Alert
   - ตั้งค่า Maintenance Reminder

6. **Initial Inspection / การตรวจสอบเบื้องต้น**
   - ตรวจสอบสภาพเครื่องยนต์
   - ตรวจสอบยาง, เบรก, ไฟ
   - บันทึก Odometer เริ่มต้น

7. **Activate Vehicle / เปิดใช้งานยานพาหนะ**
   - เปลี่ยนสถานะเป็น Active
   - พร้อมรับงาน

8. **Assign to Base/Depot / มอบหมายให้ศูนย์/คลัง**
   - กำหนด Home Base
   - กำหนด Operating Area

---

### 2. GPS Tracking Flow / Flow การติดตาม GPS

```
┌─────────────────┐
│  Telematics     │
│  Device Sends   │
│  Data           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Server         │
│  Receives &     │
│  Processes Data │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Store in       │
│  Time-series DB │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update         │
│  Real-time Map  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Geofence       │
│  Check          │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Inside│  │Outside│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Geofence Alert
   │
   ▼
┌─────────────────┐
│  Driving        │
│  Behavior       │
│  Analysis       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Normal│  │Unsafe│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Safety Alert
   │
   ▼
┌─────────────────┐
│  Generate       │
│  Trip History   │
│  & Reports      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Telematics Device Sends Data / อุปกรณ์ส่งข้อมูล**
   - ส่ง GPS Position (Lat/Lng) ทุก 30 วินาที
   - ส่ง Speed, Heading, Altitude
   - ส่ง Engine Data (RPM, Fuel Level, DTC Codes)
   - ส่ง Accelerometer Data (Harsh Braking/Acceleration)

2. **Server Receives & Processes Data / เซิร์ฟเวอร์รับและประมวลผล**
   - รับข้อมูลผ่าน MQTT/TCP
   - Parse & Validate Data
   - Enrich ด้วย Map Matching

3. **Store in Time-series DB / จัดเก็บใน Time-series Database**
   - บันทึกใน InfluxDB/TimescaleDB
   - Retention Policy (Raw: 90 วัน, Aggregated: 2 ปี)

4. **Update Real-time Map / อัปเดตแผนที่ Real-time**
   - แสดงตำแหน่งปัจจุบันบนแผนที่
   - แสดง Speed, Direction
   - แสดง Status (Moving/Idle/Stopped)

5. **Geofence Check / ตรวจสอบ Geofence**
   - ตรวจสอบว่าอยู่ใน/นอก Zone ที่กำหนด
   - แจ้งเตือน Enter/Exit Geofence
   - บันทึก Dwell Time

6. **Driving Behavior Analysis / วิเคราะห์พฤติกรรมการขับ**
   - ตรวจจับ Harsh Braking
   - ตรวจจับ Rapid Acceleration
   - ตรวจจับ Speeding
   - คำนวณ Driver Score

7. **Generate Trip History & Reports / สร้างประวัติเที่ยววิ่งและรายงาน**
   - สร้าง Trip Log (Start/End Time, Distance, Duration)
   - สร้าง Idle Report
   - สร้าง Mileage Report

---

### 3. Maintenance Scheduling Flow / Flow การจัดตารางซ่อมบำรุง

```
┌─────────────────┐
│  Maintenance    │
│  Trigger        │
│  (Mileage/Time/ │
│  Engine Hours)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Work Order     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Schedule       │
│  Appointment    │
│  (Internal/     │
│  External Shop) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Vehicle        │
│  Check-in       │
│  (Status=       │
│  In Maintenance)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Perform        │
│  Maintenance    │
│  / Repair       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Record Parts   │
│  & Labor Cost   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Quality Check  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Rework
   │
   ▼
┌─────────────────┐
│  Vehicle        │
│  Check-out      │
│  (Status=Active)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Next       │
│  Maintenance    │
│  Schedule       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Maintenance Trigger / ตัวกระตุ้นการซ่อมบำรุง**
   - Mileage-based: ทุก 10,000 km
   - Time-based: ทุก 3/6/12 เดือน
   - Engine Hours-based: ทุก 500 ชั่วโมง
   - Condition-based: จาก DTC Codes / Sensor Data

2. **Generate Work Order / สร้างใบสั่งงาน**
   - สร้าง Work Order อัตโนมัติ
   - ระบุ Service Items (Oil Change, Tire Rotation, etc.)
   - ประมาณ Parts & Labor Cost

3. **Schedule Appointment / นัดหมายซ่อม**
   - เลือก Internal Shop หรือ External Vendor
   - เลือกวันเวลาที่ว่าง
   - แจ้งเตือน Driver/Fleet Manager

4. **Vehicle Check-in / เช็คอินยานพาหนะ**
   - อัปเดตสถานะ = In Maintenance
   - บันทึก Odometer ปัจจุบัน
   - จัดรถสำรอง (ถ้าจำเป็น)

5. **Perform Maintenance / ดำเนินการซ่อมบำรุง**
   - ทำตาม Checklist
   - เปลี่ยนอะไหล่ที่จำเป็น
   - บันทึกผลการซ่อม

6. **Record Parts & Labor Cost / บันทึกค่าอะไหล่และค่าแรง**
   - บันทึก Parts Used
   - บันทึก Labor Hours
   - คำนวณ Total Cost

7. **Quality Check / ตรวจสอบคุณภาพ**
   - ทดสอบหลังซ่อม
   - ตรวจสอบตาม Checklist
   - Sign-off

8. **Vehicle Check-out / เช็คเอาท์ยานพาหนะ**
   - อัปเดตสถานะ = Active
   - อัปเดต Maintenance History

9. **Set Next Maintenance Schedule / ตั้งค่าการซ่อมบำรุงครั้งถัดไป**
   - คำนวณ Next Service Date/Mileage
   - ตั้ง Reminder

---

### 4. Fuel Management Flow / Flow การจัดการเชื้อเพลิง

```
┌─────────────────┐
│  Fuel           │
│  Transaction    │
│  (Card/Receipt) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Capture        │
│  Transaction    │
│  Data           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Match to       │
│  Vehicle &      │
│  Driver         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Fuel           │
│  Efficiency     │
│  (km/L)         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Anomaly        │
│  Detection      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Normal│  │Anomaly│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Alert & Investigation
   │
   ▼
┌─────────────────┐
│  Generate       │
│  Fuel Report    │
│  & Cost Analysis│
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Fuel Transaction / ธุรกรรมเชื้อเพลิง**
   - เติมเชื้อเพลิงด้วย Fuel Card
   - สแกน QR / ใช้ RFID ที่ปั๊ม
   - บันทึก Receipt (Manual/Automatic)

2. **Capture Transaction Data / บันทึกข้อมูลธุรกรรม**
   - บันทึก Liters, Price, Total Cost
   - บันทึก Station, Date/Time
   - บันทึก Odometer ขณะเติม

3. **Match to Vehicle & Driver / จับคู่กับยานพาหนะและคนขับ**
   - จับคู่ Fuel Card กับ Vehicle
   - จับคู่กับ Driver ที่กำลังขับ
   - ตรวจสอบ Location (ตรงกับ GPS หรือไม่)

4. **Calculate Fuel Efficiency / คำนวณประสิทธิภาพเชื้อเพลิง**
   - คำนวณ km/L หรือ L/100km
   - เปรียบเทียบกับ Benchmark ของรุ่นรถ
   - ติดตาม Trend

5. **Anomaly Detection / ตรวจจับความผิดปกติ**
   - ตรวจจับ Fuel Theft (ปริมาณลดลงผิดปกติ)
   - ตรวจจับ Excessive Consumption
   - ตรวจจับ Location Mismatch

6. **Generate Fuel Report & Cost Analysis / สร้างรายงานเชื้อเพลิงและวิเคราะห์ต้นทุน**
   - รายงาน Fuel Cost ต่อยานพาหนะ/คนขับ
   - รายงาน Cost per km
   - รายงาน Fuel Efficiency Ranking

---

### 5. Driver Management Flow / Flow การจัดการคนขับ

```
┌─────────────────┐
│  Driver         │
│  Onboarding     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  License &      │
│  Qualification  │
│  Verification   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Reject / Pending
   │
   ▼
┌─────────────────┐
│  Training &     │
│  Certification  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign Vehicle │
│  & Route        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Hours of       │
│  Service (HOS)  │
│  Tracking       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Driver         │
│  Behavior       │
│  Scoring        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Performance    │
│  Review &       │
│  Incentive      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Driver Onboarding / การรับคนขับเข้าทำงาน**
   - บันทึกข้อมูลส่วนตัว
   - บันทึกที่อยู่, ติดต่อฉุกเฉิน
   - ถ่ายรูปบัตรประชาชน

2. **License & Qualification Verification / ตรวจสอบใบขับขี่และคุณสมบัติ**
   - ตรวจสอบใบขับขี่ (ประเภท, วันหมดอายุ)
   - ตรวจสอบประวัติอุบัติเหตุ
   - ตรวจสอบสุขภาพ

3. **Training & Certification / การอบรมและรับรอง**
   - อบรมความปลอดภัย
   - อบรมการใช้ App/อุปกรณ์
   - อบรม Defensive Driving
   - ออกใบรับรอง

4. **Assign Vehicle & Route / มอบหมายรถและเส้นทาง**
   - กำหนดรถประจำ
   - กำหนดเส้นทางประจำ
   - ตรวจรับรถ (Pre-trip Inspection)

5. **Hours of Service (HOS) Tracking / ติดตามชั่วโมงทำงาน**
   - บันทึก Driving Time
   - บันทึก Rest Time
   - แจ้งเตือนเมื่อใกล้ครบเวลาทำงาน
   - ตรวจสอบ Compliance กับกฎหมาย

6. **Driver Behavior Scoring / คะแนนพฤติกรรมการขับ**
   - คำนวณจาก Speeding Events
   - คำนวณจาก Harsh Braking/Acceleration
   - คำนวณจาก Fuel Efficiency
   - คำนวณ Overall Safety Score

7. **Performance Review & Incentive / ทบทวนผลงานและแรงจูงใจ**
   - ทบทวนผลงานรายเดือน
   - ให้โบนัสตาม Safety Score
   - จัด Refresher Training ถ้าคะแนนต่ำ

---

### 6. Trip Planning Flow / Flow การวางแผนเที่ยววิ่ง

```
┌─────────────────┐
│  Receive        │
│  Trip Request   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Vehicle  │
│  Availability   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Avail │  │Not   │
│      │  │Avail │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Wait / Rent External
   │
   ▼
┌─────────────────┐
│  Check Driver   │
│  Availability   │
│  & HOS          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign Vehicle │
│  & Driver       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Pre-trip       │
│  Inspection     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Assign Alternate Vehicle
   │
   ▼
┌─────────────────┐
│  Dispatch       │
│  Trip           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Trip           │
│  Execution &    │
│  Monitoring     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Trip           │
│  Completion     │
│  & Post-trip    │
│  Inspection     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Receive Trip Request / รับคำขอเที่ยววิ่ง**
   - รับจาก TMS / Dispatcher
   - ระบุ Origin, Destination, Cargo
   - กำหนด Required Date/Time

2. **Check Vehicle Availability / ตรวจสอบรถว่าง**
   - ตรวจสอบ Vehicle Schedule
   - ตรวจสอบสถานะ (Active, Not in Maintenance)
   - เลือกรถที่เหมาะสม (Type, Capacity)

3. **Check Driver Availability & HOS / ตรวจสอบคนขับว่างและชั่วโมงทำงาน**
   - ตรวจสอบ Driver Schedule
   - ตรวจสอบ Remaining HOS
   - ตรวจสอบ License ยังไม่หมดอายุ

4. **Assign Vehicle & Driver / มอบหมายรถและคนขับ**
   - จับคู่ Vehicle + Driver
   - ส่ง Trip Details ให้ Driver
   - อัปเดต Schedule

5. **Pre-trip Inspection / ตรวจสอบก่อนออกเดินทาง**
   - ตรวจสภาพรถตาม Checklist (ยาง, เบรก, ไฟ, น้ำมัน)
   - ถ่ายรูปสภาพรถ
   - ลงนามรับรถ

6. **Dispatch Trip / จัดส่งเที่ยววิ่ง**
   - อนุมัติ Trip
   - ส่ง Route ให้ Driver
   - เริ่มติดตาม GPS

7. **Trip Execution & Monitoring / ดำเนินการเที่ยววิ่งและติดตาม**
   - ติดตาม Real-time
   - ตรวจสอบ Route Adherence
   - แจ้งเตือน Delay/Deviation

8. **Trip Completion & Post-trip Inspection / เสร็จสิ้นเที่ยววิ่งและตรวจสอบหลังวิ่ง**
   - บันทึก End Odometer
   - ตรวจสภาพรถหลังวิ่ง
   - บันทึก Trip Summary

---

### 7. Compliance & Inspection Flow / Flow การตรวจสอบมาตรฐานและความปลอดภัย

```
┌─────────────────┐
│  Compliance     │
│  Calendar       │
│  (Annual/Semi)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Schedule       │
│  Inspection     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Prepare        │
│  Vehicle &      │
│  Documents      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Perform        │
│  Inspection     │
│  (Internal/     │
│  Government)    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Suspend Vehicle
   │                └──► Schedule Repair
   │                      └──► Re-inspect
   │
   ▼
┌─────────────────┐
│  Update         │
│  Compliance     │
│  Records        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Renew          │
│  Permits &      │
│  Insurance      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Next       │
│  Inspection     │
│  Reminder       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Compliance Calendar / ปฏิทินการตรวจสอบ**
   - ตรวจสอบ พ.ร.บ. ประจำปี
   - ตรวจสภาพรถ (ตรอ.) ทุก 1-2 ปี
   - ตรวจมาตรฐาน กรมขนส่ง
   - ต่อภาษีรถ

2. **Schedule Inspection / นัดตรวจ**
   - เลือกวันที่ตรวจ
   - จองศูนย์ตรวจ
   - แจ้ง Driver/Fleet Manager

3. **Prepare Vehicle & Documents / เตรียมรถและเอกสาร**
   - ตรวจสภาพเบื้องต้น
   - เตรียมเอกสาร (สำเนาทะเบียน, พ.ร.บ.)
   - ซ่อมแซมก่อนตรวจ (ถ้าจำเป็น)

4. **Perform Inspection / ดำเนินการตรวจ**
   - ตรวจตามมาตรฐาน
   - บันทึกผลตรวจ
   - ออกใบรับรอง (ถ้าผ่าน)

5. **Update Compliance Records / อัปเดตบันทึกการตรวจ**
   - บันทึกผลตรวจในระบบ
   - อัปโหลดเอกสารใบรับรอง
   - อัปเดตวันหมดอายุ

6. **Renew Permits & Insurance / ต่ออายุใบอนุญาตและประกัน**
   - ต่อ พ.ร.บ.
   - ต่อประกันภัย
   - ต่อใบอนุญาตขนส่ง

7. **Set Next Inspection Reminder / ตั้งเตือนตรวจครั้งถัดไป**
   - คำนวณวันตรวจครั้งต่อไป
   - ตั้ง Reminder ล่วงหน้า 30 วัน

---

### 8. Fleet Analytics Flow / Flow การวิเคราะห์ข้อมูลยานพาหนะ

```
┌─────────────────┐
│  Collect        │
│  Fleet Data     │
│  (All Sources)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Data           │
│  Aggregation    │
│  & Processing   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Fleet KPIs     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  TCO (Total     │
│  Cost of        │
│  Ownership)     │
│  Analysis       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Utilization    │
│  Analysis       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Replacement    │
│  Planning       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Keep  │  │Replace│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Initiate Disposal/Procurement
   │
   ▼
┌─────────────────┐
│  Generate       │
│  Management     │
│  Reports        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Collect Fleet Data / รวบรวมข้อมูลยานพาหนะ**
   - ข้อมูลจาก Telematics (GPS, OBD)
   - ข้อมูลจาก Fuel System
   - ข้อมูลจาก Maintenance Records
   - ข้อมูลจาก Trip/Driver Data

2. **Data Aggregation & Processing / รวมและประมวลผลข้อมูล**
   - Aggregate ข้อมูลรายวัน/สัปดาห์/เดือน
   - คำนวณ Metrics
   - Clean & Validate Data

3. **Calculate Fleet KPIs / คำนวณ KPI ยานพาหนะ**
   - Vehicle Utilization Rate (%)
   - Average km per Day
   - Fuel Efficiency (km/L)
   - Maintenance Cost per km
   - Downtime (%)

4. **TCO Analysis / วิเคราะห์ต้นทุนรวมการเป็นเจ้าของ**
   - Acquisition Cost (ซื้อ/เช่า)
   - Fuel Cost
   - Maintenance & Repair Cost
   - Insurance & Tax
   - Depreciation

5. **Utilization Analysis / วิเคราะห์การใช้งาน**
   - ระบุรถที่ใช้งานน้อย (Under-utilized)
   - ระบุรถที่ใช้งานมากเกิน (Over-utilized)
   - แนะนำ Right-sizing

6. **Replacement Planning / การวางแผนเปลี่ยนรถ**
   - วิเคราะห์ Lifecycle Cost
   - กำหนด Replacement Threshold (อายุ, ระยะทาง, ค่าซ่อม)
   - วางแผนจัดซื้อ/จำหน่าย

7. **Generate Management Reports / สร้างรายงานผู้บริหาร**
   - Fleet Summary Dashboard
   - Cost Breakdown Report
   - Safety & Compliance Report
   - Recommendation Report

---

## 📝 Notes / หมายเหตุ

### IoT / Telematics / ระบบ IoT และเทเลเมติกส์

- Telematics Box รับข้อมูลจาก OBD-II Port + GPS + Accelerometer
- ส่งข้อมูลผ่าน Cellular (4G/5G) หรือ Satellite
- ข้อมูลที่เก็บ: Position, Speed, Engine Data, Fuel Level, Driver Behavior
- Protocol: MQTT, CoAP, HTTP

### GPS Tracking / ระบบติดตาม GPS

- ความแม่นยำ GPS: ±3-5 เมตร
- Map Matching เพื่อจัดตำแหน่งให้ตรงกับถนน
- Geofencing: Polygon-based / Circle-based
- รองรับ Multi-map Provider (Google, HERE, OSM)

### Maintenance Strategy / กลยุทธ์การซ่อมบำรุง

- **Preventive**: ซ่อมตามรอบ (เวลา/ระยะทาง)
- **Predictive**: ซ่อมตาม Data/Condition (AI-based)
- **Corrective**: ซ่อมเมื่อเสีย (Breakdown)
- เป้าหมาย: เพิ่ม Uptime, ลด Unplanned Downtime

### Compliance / การปฏิบัติตามกฎระเบียบ

- พ.ร.บ. การขนส่งทางบก
- กฎกระทรวงว่าด้วยความปลอดภัย
- มาตรฐานไอเสีย (Euro 4/5)
- Hours of Service Regulation

---

**Last Updated:** February 24, 2026
