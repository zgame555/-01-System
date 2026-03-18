# Smart Building / Facility Management System Flow / Flow ระบบอาคารอัจฉริยะ

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบจัดการอาคารอัจฉริยะ ครอบคลุมกระบวนการเชื่อมต่อ BMS การจัดการพลังงาน ระบบ HVAC ไฟฟ้า ความปลอดภัย การบำรุงรักษา และการวิเคราะห์ข้อมูล

---

## 🔄 Core Flows / Flow หลัก

### 1. BMS Integration Flow / Flow การเชื่อมต่อระบบ BMS

```
┌─────────────────┐
│  IoT Sensors    │
│  & Controllers  │
│  Data Input     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Protocol       │
│  Translation    │
│  (BACnet/Modbus/│
│   KNX/MQTT)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Edge Gateway   │
│  Processing     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Data           │
│  Normalization  │
│  & Validation   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Log Error & Alert
   │
   ▼
┌─────────────────┐
│  Store in       │
│  Time-series    │
│  Database       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Real-time      │
│  Dashboard      │
│  Update         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Trigger        │
│  Automation     │
│  Rules          │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **IoT Sensors & Controllers Data Input / อุปกรณ์ IoT ส่งข้อมูล**
   - Temperature Sensors
   - Humidity Sensors
   - CO2/Air Quality Sensors
   - Occupancy Sensors (PIR, Camera)
   - Energy Meters
   - Water Flow Meters

2. **Protocol Translation / แปลง Protocol**
   - BACnet (HVAC Systems)
   - Modbus (Power Meters)
   - KNX (Lighting)
   - MQTT (IoT Devices)
   - OPC UA (Industrial Equipment)

3. **Edge Gateway Processing / ประมวลผลที่ Edge**
   - Pre-processing ที่ Edge Device
   - ลด Data Volume
   - Local Decision Making
   - Buffer เมื่อ Cloud ไม่พร้อม

4. **Data Normalization & Validation / ทำให้ข้อมูลเป็นมาตรฐาน**
   - แปลงหน่วย (°F → °C)
   - ตรวจสอบ Range (อุณหภูมิ -10 ถึง 60°C)
   - ตรวจสอบ Timestamp
   - กรอง Noise/Outliers

5. **Store in Time-series Database / จัดเก็บใน Time-series DB**
   - InfluxDB / TimescaleDB
   - Retention Policy (Raw: 7 วัน, Aggregated: 1 ปี)
   - Downsampling สำหรับ Historical Data

6. **Real-time Dashboard Update / อัปเดต Dashboard แบบ Real-time**
   - WebSocket Push
   - Floor Plan Visualization
   - Live Sensor Values

7. **Trigger Automation Rules / เรียกใช้กฎอัตโนมัติ**
   - Rule Engine ประมวลผล
   - ส่งคำสั่งไปยัง Controllers
   - บันทึก Action Log

---

### 2. Energy Management Flow / Flow การจัดการพลังงาน

```
┌─────────────────┐
│  Energy Meters  │
│  Real-time      │
│  Reading        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Monitor        │
│  Consumption    │
│  by Zone/Floor  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Compare with   │
│  Baseline /     │
│  Budget         │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Normal│  │Over  │
│      │  │Budget│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Alert & Auto-optimize
   │
   ▼
┌─────────────────┐
│  Demand         │
│  Response       │
│  Management     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Peak Shaving   │
│  & Load         │
│  Balancing      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Energy Report  │
│  & Cost         │
│  Analysis       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Recommend      │
│  Optimization   │
│  Actions        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Energy Meters Real-time Reading / อ่านมิเตอร์แบบ Real-time**
   - Main Meter, Sub-meters ตาม Zone
   - อ่านทุก 15 นาที (Interval Metering)
   - บันทึก kWh, kVA, Power Factor

2. **Monitor Consumption by Zone/Floor / ติดตามการใช้พลังงานตาม Zone**
   - แยกตามชั้น/Zone
   - แยกตามประเภท (HVAC, Lighting, Plug Load)
   - แสดง Real-time Energy Use Intensity (EUI)

3. **Compare with Baseline/Budget / เปรียบเทียบกับค่าฐาน**
   - เทียบกับ Historical Baseline
   - เทียบกับ Budget/Target
   - เทียบกับ Degree Day Normalization

4. **Demand Response Management / จัดการ Demand Response**
   - รับสัญญาณ DR จากการไฟฟ้า
   - ลดโหลดอัตโนมัติ
   - Shift Load ไปช่วง Off-peak

5. **Peak Shaving & Load Balancing / ลด Peak และปรับสมดุลโหลด**
   - กระจาย Chiller Start-up
   - ลด Lighting Level ช่วง Peak
   - ใช้ Battery Storage (ถ้ามี)
   - ใช้ Solar Energy Priority

6. **Generate Energy Report / สร้างรายงานพลังงาน**
   - รายงานรายวัน/สัปดาห์/เดือน
   - ค่าใช้จ่ายพลังงาน
   - Carbon Footprint
   - Energy Star Score

7. **Recommend Optimization Actions / แนะนำการปรับปรุง**
   - AI Recommendations
   - Schedule Optimization
   - Equipment Replacement ROI
   - Retrofit Suggestions

---

### 3. HVAC Control Flow / Flow การควบคุมระบบ HVAC

```
┌─────────────────┐
│  Read Zone      │
│  Conditions     │
│  - Temperature  │
│  - Humidity     │
│  - CO2          │
│  - Occupancy    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Compare with   │
│  Setpoints      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Within│  │Outside│
│Range │  │Range │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Adjust HVAC Output
   │
   ▼
┌─────────────────┐
│  Occupancy-     │
│  based          │
│  Adjustment     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Schedule-      │
│  based          │
│  Control        │
│  (Work/Non-work)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Optimize       │
│  Chiller/AHU    │
│  Operation      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Monitor        │
│  Comfort Index  │
│  (PMV/PPD)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Log &          │
│  Report         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Read Zone Conditions / อ่านสภาพ Zone**
   - อุณหภูมิ (ทุก 1 นาที)
   - ความชื้นสัมพัทธ์
   - ค่า CO2 (PPM)
   - จำนวนคนใน Zone (Occupancy)

2. **Compare with Setpoints / เปรียบเทียบกับค่าตั้ง**
   - Cooling Setpoint: 24°C (±1°C)
   - Humidity: 40-60% RH
   - CO2: < 1000 PPM
   - Ventilation Rate ตาม ASHRAE 62.1

3. **Occupancy-based Adjustment / ปรับตามจำนวนคน**
   - ไม่มีคน: ปรับ Setback (28°C)
   - คนน้อย: ลด Capacity
   - คนเต็ม: Full Capacity
   - Demand-controlled Ventilation

4. **Schedule-based Control / ควบคุมตามตาราง**
   - Pre-cooling ก่อนเข้างาน 30 นาที
   - ลด Capacity หลังเลิกงาน
   - Night Setback
   - Weekend/Holiday Schedule

5. **Optimize Chiller/AHU Operation / ปรับ Chiller/AHU ให้เหมาะสม**
   - Chiller Staging (เปิด/ปิดตามโหลด)
   - Variable Frequency Drive (VFD) Control
   - Economizer Mode (ใช้ลมภายนอก)
   - Reset Supply Air Temperature

6. **Monitor Comfort Index / ตรวจสอบดัชนีความสบาย**
   - PMV (Predicted Mean Vote)
   - PPD (Predicted Percentage Dissatisfied)
   - Thermal Comfort Survey
   - Complaint Tracking

---

### 4. Lighting Control Flow / Flow การควบคุมระบบไฟฟ้าแสงสว่าง

```
┌─────────────────┐
│  Detect         │
│  Conditions     │
│  - Occupancy    │
│  - Daylight     │
│  - Time         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply          │
│  Lighting       │
│  Profile        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Daylight       │
│  Harvesting     │
│  (Dim near      │
│   windows)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Occupancy      │
│  Control        │
│  (Auto On/Off)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Task Tuning    │
│  (Lux Level     │
│   per Zone)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Circadian      │
│  Lighting       │
│  (Color Temp    │
│   by Time)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Override       │
│  Management     │
│  (Manual Ctrl)  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Detect Conditions / ตรวจจับสภาพแวดล้อม**
   - Occupancy Sensor (PIR/Ultrasonic)
   - Daylight Sensor (Lux Level)
   - Time Schedule
   - Calendar Integration

2. **Apply Lighting Profile / ใช้โปรไฟล์แสงสว่าง**
   - Office: 500 Lux
   - Corridor: 150 Lux
   - Parking: 75 Lux
   - Meeting Room: 300-500 Lux (ปรับได้)

3. **Daylight Harvesting / ใช้แสงธรรมชาติ**
   - หรี่ไฟใกล้หน้าต่าง
   - เปิดเต็มที่ Zone ลึก
   - ปรับ Blinds อัตโนมัติ

4. **Occupancy Control / ควบคุมตามจำนวนคน**
   - เปิดอัตโนมัติเมื่อมีคนเข้า
   - ปิดหลังไม่มีคน 15 นาที
   - Vacancy Sensing (ต้องเปิดเอง, ปิดอัตโนมัติ)

5. **Task Tuning / ปรับระดับแสงตามงาน**
   - ปรับ Lux ตามประเภทพื้นที่
   - ปรับตาม User Preference
   - ลด Over-illumination

6. **Circadian Lighting / แสงตามจังหวะชีวภาพ**
   - เช้า: Cool White (5000K)
   - กลางวัน: Neutral (4000K)
   - บ่าย-เย็น: Warm White (3000K)

7. **Override Management / การควบคุมด้วยตนเอง**
   - ผู้ใช้ปรับผ่าน App/Switch
   - Override Timeout (กลับ Auto หลัง 2 ชม.)
   - Priority Levels (Manual > Schedule > Auto)

---

### 5. Access & Security Flow / Flow ระบบควบคุมการเข้า-ออกและรักษาความปลอดภัย

```
┌─────────────────┐
│  Person         │
│  Approaches     │
│  Access Point   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Credential     │
│  Presented      │
│  - Card/Fob     │
│  - Biometric    │
│  - Mobile       │
│  - PIN          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify         │
│  Credential     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Deny & Log
   │              └──► Alert if Repeated
   │
   ▼
┌─────────────────┐
│  Check Access   │
│  Rules          │
│  - Time Zone    │
│  - Floor/Area   │
│  - Anti-passback│
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Allow │  │Deny  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Log Denial Reason
   │
   ▼
┌─────────────────┐
│  Grant Access   │
│  & Log Entry    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update         │
│  Occupancy      │
│  Count          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  CCTV           │
│  Integration    │
│  (Record Event) │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Person Approaches Access Point / บุคคลเข้าใกล้จุดเข้าออก**
   - ประตูหลัก, ลิฟต์, ห้องเซิร์ฟเวอร์
   - Turnstile, Barrier Gate
   - เวลาและสถานที่ถูกบันทึก

2. **Credential Presented / แสดงหลักฐานตัวตน**
   - บัตร RFID / Smart Card
   - ลายนิ้วมือ / Face Recognition
   - Mobile Credential (BLE/NFC)
   - PIN Code (เสริม)

3. **Verify Credential / ตรวจสอบหลักฐาน**
   - ตรวจสอบกับ Database
   - ตรวจสอบ Card Status (Active/Suspended)
   - Multi-factor Authentication (MFA) สำหรับ High-security Zone

4. **Check Access Rules / ตรวจสอบกฎการเข้าถึง**
   - Time Zone: เข้าได้เฉพาะเวลางาน
   - Floor/Area Permission
   - Anti-passback: ต้อง Tap-out ก่อน Tap-in ใหม่
   - Mustering: ห้ามเข้าระหว่าง Emergency

5. **Grant Access & Log / อนุญาตและบันทึก**
   - ปลดล็อคประตู
   - บันทึก Entry/Exit Event
   - บันทึก Timestamp, Location, Person

6. **Update Occupancy Count / อัปเดตจำนวนคน**
   - นับจำนวนคนในอาคาร
   - นับจำนวนคนต่อ Floor/Zone
   - ใช้สำหรับ Emergency Evacuation

7. **CCTV Integration / เชื่อมต่อกล้อง CCTV**
   - บันทึกภาพ Access Event
   - Link กับ Access Log
   - Face Matching (ถ้ามี)

---

### 6. Maintenance Flow / Flow การบำรุงรักษา

```
┌─────────────────┐
│  Maintenance    │
│  Trigger        │
│  - Scheduled    │
│  - Condition    │
│  - Reactive     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create         │
│  Work Order     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign         │
│  Technician     │
│  (Auto/Manual)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Technician     │
│  Dispatched     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Perform        │
│  Maintenance    │
│  - Inspect      │
│  - Repair       │
│  - Replace      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update         │
│  Asset Record   │
│  & Parts Used   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Close          │
│  Work Order     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Analyze        │
│  Maintenance    │
│  KPIs           │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Maintenance Trigger / สิ่งที่ทำให้เกิด Maintenance**
   - Scheduled: PM (Preventive Maintenance) ตามตาราง
   - Condition-based: เมื่อ Sensor ตรวจพบ Anomaly
   - Reactive: รายงานจากผู้ใช้อาคาร/พัง

2. **Create Work Order / สร้างใบสั่งงาน**
   - ระบุ Asset/Equipment
   - ระบุ Priority (Emergency/High/Normal/Low)
   - ระบุ Description
   - แนบ Photos/Documents

3. **Assign Technician / มอบหมายช่าง**
   - ดู Technician Availability
   - Skill-based Assignment
   - Location-based Assignment
   - ส่ง Notification

4. **Technician Dispatched / ส่งช่างไปทำงาน**
   - เช็คอินที่หน้างาน
   - ตรวจสอบ Safety Requirements
   - เตรียมอะไหล่/เครื่องมือ

5. **Perform Maintenance / ดำเนินการบำรุงรักษา**
   - Inspect: ตรวจสอบสภาพ
   - Repair: ซ่อมแซม
   - Replace: เปลี่ยนชิ้นส่วน
   - ถ่ายรูป Before/After

6. **Update Asset Record / อัปเดตประวัติอุปกรณ์**
   - บันทึกงานที่ทำ
   - บันทึกอะไหล่ที่ใช้
   - อัปเดต Equipment Hours
   - อัปเดต Next PM Date

7. **Close Work Order / ปิดใบสั่งงาน**
   - ยืนยันการเสร็จงาน
   - ผู้ขอ Sign-off (ถ้ามี)
   - บันทึก Actual Time & Cost

8. **Analyze Maintenance KPIs / วิเคราะห์ KPIs**
   - MTTR (Mean Time To Repair)
   - MTBF (Mean Time Between Failures)
   - PM Compliance Rate
   - Cost per Work Order

---

### 7. Space Utilization Flow / Flow การใช้ประโยชน์พื้นที่

```
┌─────────────────┐
│  Occupancy      │
│  Sensors        │
│  Collect Data   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Map Data to    │
│  Zones /        │
│  Meeting Rooms  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Utilization    │
│  Metrics        │
│  - Peak Usage   │
│  - Avg Usage    │
│  - No-show Rate │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Meeting Room   │
│  Booking        │
│  Integration    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auto-release   │
│  Unused Rooms   │
│  (No-show 15min)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Utilization    │
│  Heatmap &      │
│  Report         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Recommend      │
│  Space          │
│  Optimization   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Occupancy Sensors Collect Data / Sensor เก็บข้อมูลผู้ใช้**
   - People Counting (ทางเข้าออก)
   - Desk Occupancy Sensor
   - Wi-Fi/BLE Positioning
   - Camera-based Counting (Anonymous)

2. **Map Data to Zones/Meeting Rooms / จับคู่ข้อมูลกับ Zone**
   - ระบุ Zone/Floor/Room
   - นับจำนวนคนต่อ Zone
   - คำนวณ Density

3. **Calculate Utilization Metrics / คำนวณตัวชี้วัด**
   - Peak Utilization: ช่วงที่ใช้มากสุด
   - Average Utilization: ค่าเฉลี่ย
   - No-show Rate: ห้องที่จองแต่ไม่ใช้
   - Desk Utilization: โต๊ะที่ใช้งานจริง

4. **Meeting Room Booking Integration / เชื่อมต่อระบบจองห้อง**
   - เชื่อมกับ Outlook/Google Calendar
   - แสดงสถานะห้อง (ว่าง/ไม่ว่าง)
   - จองผ่าน Panel หน้าห้อง/App

5. **Auto-release Unused Rooms / ปล่อยห้องที่ไม่ใช้อัตโนมัติ**
   - ตรวจจับ No-show หลัง 15 นาที
   - ปล่อยห้องให้คนอื่นจอง
   - แจ้งผู้จองเดิม

6. **Generate Utilization Report / สร้างรายงานการใช้พื้นที่**
   - Heatmap ตาม Floor
   - Trend Analysis
   - Comparison ระหว่าง Zone

7. **Recommend Space Optimization / แนะนำการปรับปรุง**
   - ปรับขนาดห้องประชุม
   - เพิ่ม/ลด Hot Desk
   - ปรับ Layout ตาม Usage Pattern
   - ROI ของ Space Reconfiguration

---

### 8. Analytics & Reporting Flow / Flow การวิเคราะห์และรายงาน

```
┌─────────────────┐
│  Aggregate      │
│  All Building   │
│  Data           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  AI/ML          │
│  Analysis       │
│  - Anomaly      │
│  - Prediction   │
│  - Optimization │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  KPI            │
│  Dashboards     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Benchmarking   │
│  (vs Industry   │
│   Standards)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Executive      │
│  Reports        │
│  (Monthly/      │
│   Quarterly)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Sustainability │
│  Reporting      │
│  (ESG/LEED)     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Aggregate All Building Data / รวมข้อมูลอาคารทั้งหมด**
   - Energy, HVAC, Lighting, Access, Maintenance
   - External Data: Weather, Utility Rates
   - Financial Data: OpEx, CapEx

2. **AI/ML Analysis / วิเคราะห์ด้วย AI/ML**
   - Anomaly Detection: ตรวจจับความผิดปกติ
   - Predictive Maintenance: คาดการณ์การพัง
   - Energy Optimization: แนะนำการประหยัด
   - Occupancy Prediction

3. **Generate KPI Dashboards / สร้าง Dashboard KPIs**
   - EUI (Energy Use Intensity)
   - Comfort Satisfaction Score
   - Maintenance Response Time
   - Space Utilization Rate
   - Carbon Emissions

4. **Benchmarking / เปรียบเทียบ**
   - เทียบกับ Industry Standards
   - เทียบกับอาคารอื่นในองค์กร
   - Energy Star Rating
   - NABERS Rating

5. **Executive Reports / รายงานผู้บริหาร**
   - Monthly Operations Summary
   - Cost Analysis
   - Incident Summary
   - Improvement Recommendations

6. **Sustainability Reporting / รายงานความยั่งยืน**
   - ESG Reporting
   - Carbon Footprint Calculation
   - LEED/WELL Compliance
   - Green Building Certification

---

## 📝 Notes / หมายเหตุ

### Standards & Protocols / มาตรฐานและ Protocol

- **BACnet**: Building Automation and Control Networks
- **Modbus**: Serial Communication Protocol
- **KNX**: European Building Automation Standard
- **MQTT**: Lightweight IoT Messaging
- **ASHRAE 90.1**: Energy Standard for Buildings
- **ASHRAE 62.1**: Ventilation Standard

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- ใช้ Edge Computing สำหรับ Real-time Control
- ใช้ Time-series DB สำหรับ Sensor Data
- ใช้ Data Compression สำหรับ Historical Data
- ใช้ WebSocket สำหรับ Real-time Dashboard
- ใช้ Digital Twin สำหรับ Simulation

### Security Considerations / ข้อควรพิจารณาด้านความปลอดภัย

- แยก IT/OT Network (Network Segmentation)
- เข้ารหัส IoT Communication (TLS/DTLS)
- Firmware Update Management
- Access Control สำหรับ BMS Interface
- Cybersecurity Audit เป็นประจำ

### Disaster Recovery / การกู้คืนจากภัยพิบัติ

- Failover สำหรับ Critical Systems (HVAC, Fire, Access)
- UPS สำหรับ BMS Controller
- Local Fallback Mode (เมื่อ Cloud ไม่พร้อม)
- Emergency Override Procedures

---

**Last Updated:** February 24, 2026
