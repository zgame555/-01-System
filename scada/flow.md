# SCADA/Industrial Control System Flow / Flow ระบบควบคุมอุตสาหกรรม

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ SCADA (Supervisory Control and Data Acquisition) ครอบคลุมกระบวนการตั้งแต่การเชื่อมต่อ Sensor การเก็บข้อมูล การแสดงผล Real-time การสั่งควบคุม การแจ้งเตือน Historical Trending และ Reporting

---

## 🔄 Core Flows / Flow หลัก

### 1. Sensor Connection Flow / Flow การเชื่อมต่อ Sensor

```
┌─────────────────┐
│  Physical       │
│  Sensor/Device  │
│  (PLC/RTU/IoT)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Protocol       │
│  Configuration  │
│  (Modbus/OPC-UA/│
│   MQTT/BACnet)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Connection     │
│  Test &         │
│  Handshake      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Conn- │  │Fail  │
│ected │  │      │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Retry / Alert Technician
   ▼
┌─────────────────┐
│  Register       │
│  Data Points    │
│  (Tags)         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Polling    │
│  Interval       │
│  (1s/5s/60s)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Health         │
│  Monitoring     │
│  Active         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Physical Sensor/Device / เซ็นเซอร์/อุปกรณ์**
   - เชื่อมต่อ PLC (Programmable Logic Controller), RTU (Remote Terminal Unit), IoT Sensor
   - รองรับหลากหลายประเภท (Temperature, Pressure, Flow, Level)
   - ตรวจสอบ Wiring และ Physical Connection

2. **Protocol Configuration / ตั้งค่า Protocol**
   - Modbus TCP/RTU สำหรับอุปกรณ์อุตสาหกรรม
   - OPC-UA สำหรับ Interoperability
   - MQTT สำหรับ IoT
   - BACnet สำหรับ Building Automation

3. **Connection Test / ทดสอบการเชื่อมต่อ**
   - ส่ง Handshake Request
   - ตรวจสอบ Response Time
   - Verify Data Integrity

4. **Register Data Points / ลงทะเบียน Data Points**
   - กำหนด Tag Name, Address, Data Type
   - ตั้งค่า Engineering Units (°C, bar, m³/h)
   - กำหนด Scale Factor

5. **Set Polling Interval / ตั้งค่าช่วงเวลาอ่าน**
   - กำหนดความถี่ในการอ่านข้อมูล (1s, 5s, 60s)
   - พิจารณา Bandwidth และ Processing Load
   - ตั้งค่า Dead-band สำหรับลดข้อมูลซ้ำ

6. **Health Monitoring / ตรวจสอบสุขภาพ**
   - ตรวจสอบ Connection Status ตลอดเวลา
   - แจ้งเตือนเมื่อ Communication Lost
   - Auto-reconnect เมื่อ Connection กลับมา

---

### 2. Data Acquisition Flow / Flow การเก็บข้อมูล

```
┌─────────────────┐
│  Poll Sensor    │
│  Data           │
│  (Cyclic)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Raw Data       │
│  Reception      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Data           │
│  Validation     │
│  (Range/Quality)│
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Good  │  │Bad   │
│Data  │  │Data  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Mark Quality Flag
   ▼
┌─────────────────┐
│  Engineering    │
│  Conversion     │
│  (Raw → Eng.    │
│   Units)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Store in       │
│  Real-time DB   │
│  & Historian    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Poll Sensor Data / อ่านข้อมูลจาก Sensor**
   - อ่านข้อมูลตาม Polling Interval
   - รองรับ Event-driven (Change of State)
   - จัดการ Communication Timeout

2. **Raw Data Reception / รับข้อมูลดิบ**
   - รับ Raw Values จาก PLC/RTU
   - บันทึก Timestamp (ความแม่นยำระดับ ms)
   - จัดการ Byte Ordering (Big/Little Endian)

3. **Data Validation / ตรวจสอบข้อมูล**
   - ตรวจสอบ Range (Min/Max)
   - ตรวจสอบ Rate of Change
   - กำหนด Quality Flag (Good/Bad/Uncertain)

4. **Engineering Conversion / แปลงหน่วย**
   - แปลง Raw Value เป็น Engineering Units
   - ใช้ Linear Scaling หรือ Lookup Table
   - คำนวณ Derived Values (Flow Rate, Efficiency)

5. **Store Data / จัดเก็บข้อมูล**
   - บันทึกใน Real-time Database (ข้อมูลปัจจุบัน)
   - บันทึกใน Historian (ข้อมูลย้อนหลัง)
   - ใช้ Compression Algorithm ลดขนาดข้อมูล

---

### 3. Real-time Display Flow / Flow การแสดงผล Real-time

```
┌─────────────────┐
│  HMI/SCADA      │
│  Client         │
│  (Web/Desktop)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Subscribe to   │
│  Data Tags      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Real-time      │
│  Data Push      │
│  (WebSocket/    │
│   OPC-UA Sub)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Render         │
│  Process        │
│  Diagram        │
│  (P&ID/Mimic)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Dynamic        │
│  Elements       │
│  (Gauges/Bars/  │
│   Colors)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Alarm Status   │
│  Overlay        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **HMI/SCADA Client / หน้าจอควบคุม**
   - เปิดหน้าจอ HMI (Human Machine Interface)
   - รองรับ Web-based และ Desktop Application
   - Multi-screen Support

2. **Subscribe to Tags / สมัครรับข้อมูล**
   - สมัครรับ Data Tags ที่ต้องการแสดง
   - กำหนด Update Rate ต่อหน้าจอ
   - Optimize จำนวน Tag ที่ Subscribe

3. **Real-time Data Push / ส่งข้อมูล Real-time**
   - ใช้ WebSocket หรือ OPC-UA Subscription
   - Push เฉพาะ Changed Values
   - Latency < 1 วินาที

4. **Render Process Diagram / แสดงแผนผังกระบวนการ**
   - แสดง P&ID (Piping & Instrumentation Diagram)
   - แสดง Mimic Diagram ของโรงงาน
   - แสดงสถานะ Equipment (Running/Stopped)

5. **Dynamic Elements / องค์ประกอบแบบไดนามิก**
   - Gauges แสดงค่า Analog (Temperature, Pressure)
   - Bar Charts แสดง Level
   - เปลี่ยนสีตามสถานะ (Green/Yellow/Red)

6. **Alarm Overlay / แสดงสถานะ Alarm**
   - แสดง Active Alarms บนแผนผัง
   - กระพริบสำหรับ Unacknowledged Alarms
   - แสดง Alarm Priority (Low/Medium/High/Critical)

---

### 4. Control Command Flow / Flow การสั่งควบคุม

```
┌─────────────────┐
│  Operator       │
│  Issues Command │
│  (Start/Stop/   │
│   Setpoint)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Authorization  │
│  Check          │
│  (Role/Access)  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Auth- │  │Denied│
│orized│  │      │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Log & Alert
   ▼
┌─────────────────┐
│  Interlock      │
│  & Safety       │
│  Check          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Command   │
│  to PLC/RTU     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify         │
│  Execution      │
│  (Feedback)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Log Command    │
│  & Result       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Operator Command / คำสั่งจาก Operator**
   - Start/Stop Equipment
   - เปลี่ยน Setpoint (Temperature, Speed, Pressure)
   - เปิด/ปิด Valve, Switch

2. **Authorization Check / ตรวจสอบสิทธิ์**
   - ตรวจสอบ Role ของ Operator
   - ตรวจสอบ Access Level สำหรับ Equipment
   - ยืนยันด้วย Password หรือ 2FA (สำหรับ Critical Commands)

3. **Interlock & Safety / ตรวจสอบ Interlock**
   - ตรวจสอบ Safety Interlock ก่อนดำเนินการ
   - ตรวจสอบ Pre-conditions
   - ป้องกันการสั่งการที่อันตราย

4. **Send Command / ส่งคำสั่ง**
   - ส่งคำสั่งไปยัง PLC/RTU
   - ใช้ Write Command ผ่าน Protocol
   - รอ Acknowledgement

5. **Verify Execution / ตรวจสอบผลลัพธ์**
   - ตรวจสอบว่า Equipment ตอบสนอง
   - เปรียบเทียบ Feedback กับ Command
   - แจ้ง Timeout ถ้าไม่ตอบสนอง

6. **Log / บันทึก**
   - บันทึกทุก Command (Who, What, When)
   - บันทึกผลลัพธ์ (Success/Failure)
   - สำหรับ Audit Trail และ Compliance

---

### 5. Alarm Management Flow / Flow การจัดการ Alarm

```
┌─────────────────┐
│  Data Value     │
│  Exceeds        │
│  Threshold      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Alarm          │
│  Detection      │
│  (HiHi/Hi/Lo/  │
│   LoLo/Rate)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Alarm          │
│  Prioritization │
│  (Critical/High/│
│   Medium/Low)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notification   │
│  (Sound/Visual/ │
│   SMS/Email)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Operator       │
│  Acknowledge    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Corrective     │
│  Action         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Alarm          │
│  Clear          │
│  (Return to     │
│   Normal)       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Threshold Exceeded / ค่าเกิน Threshold**
   - ค่าวัดเกินขอบเขตที่กำหนด
   - ค่าเปลี่ยนแปลงเร็วเกินไป (Rate of Change)
   - อุปกรณ์เปลี่ยนสถานะผิดปกติ

2. **Alarm Detection / ตรวจจับ Alarm**
   - HiHi (สูงมาก), Hi (สูง), Lo (ต่ำ), LoLo (ต่ำมาก)
   - Rate of Change Alarm
   - Dead-band เพื่อป้องกัน Alarm Chattering

3. **Prioritization / จัดลำดับความสำคัญ**
   - Critical: อันตรายต่อชีวิตหรือทรัพย์สิน
   - High: อาจเกิดความเสียหาย
   - Medium: ต้องดำเนินการเร็ว
   - Low: ควรทราบ

4. **Notification / แจ้งเตือน**
   - เสียง Alarm ที่ Control Room
   - Visual Alert บน HMI
   - SMS/Email สำหรับ Remote Notification

5. **Acknowledge / รับทราบ**
   - Operator กด Acknowledge
   - บันทึกเวลาและผู้รับทราบ
   - Alarm ยังคงอยู่จนกว่าจะแก้ไข

6. **Corrective Action & Clear / แก้ไขและเคลียร์**
   - ดำเนินการแก้ไข
   - Alarm Clear เมื่อค่ากลับสู่ปกติ
   - บันทึกใน Alarm Log

---

### 6. Historical Trending Flow / Flow การดู Trend ย้อนหลัง

```
┌─────────────────┐
│  Select Tags    │
│  & Time Range   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Query          │
│  Historian      │
│  Database       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Data           │
│  Retrieval &    │
│  Aggregation    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Render         │
│  Trend Chart    │
│  (Line/Area)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Interactive    │
│  Analysis       │
│  (Zoom/Pan/     │
│   Compare)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Export         │
│  (CSV/PDF/      │
│   Image)        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Select Tags & Time / เลือก Tag และช่วงเวลา**
   - เลือก Data Tags ที่ต้องการดู
   - กำหนดช่วงเวลา (1 ชม., 1 วัน, 1 เดือน)
   - เลือก Aggregation (Raw, Average, Min, Max)

2. **Query Historian / Query ข้อมูลย้อนหลัง**
   - Query จาก Historian Database
   - ใช้ Compression เพื่อเร็วขึ้น
   - จัดการ Large Dataset (Downsampling)

3. **Data Aggregation / รวมข้อมูล**
   - คำนวณ Average, Min, Max, Sum
   - จัดการ Data Gaps
   - Interpolation สำหรับ Missing Data

4. **Render Trend / แสดง Trend**
   - แสดง Line Chart หรือ Area Chart
   - Multi-axis สำหรับหลาย Tags
   - แสดง Alarm Events บน Trend

5. **Interactive Analysis / วิเคราะห์**
   - Zoom In/Out ดูรายละเอียด
   - Pan เลื่อนดูช่วงเวลาต่างๆ
   - Compare หลาย Tags

6. **Export / ส่งออก**
   - Export เป็น CSV สำหรับวิเคราะห์เพิ่มเติม
   - Export เป็น PDF สำหรับรายงาน
   - บันทึก Trend View สำหรับใช้ซ้ำ

---

### 7. Reporting Flow / Flow การสร้างรายงาน

```
┌─────────────────┐
│  Report         │
│  Template       │
│  Selection      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Data           │
│  Collection     │
│  (Historian/    │
│   Alarm/Event)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  KPI            │
│  Calculation    │
│  (OEE/Uptime/  │
│   Production)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Report         │
│  Generation     │
│  (Charts/Tables)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review &       │
│  Approval       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Distribution   │
│  (Email/Print/  │
│   Dashboard)    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Report Template / เทมเพลตรายงาน**
   - เลือกเทมเพลต (Daily, Weekly, Monthly, Shift)
   - กำหนดช่วงเวลาของรายงาน
   - ตั้ง Schedule สำหรับ Auto-generate

2. **Data Collection / เก็บข้อมูล**
   - ดึงข้อมูลจาก Historian Database
   - รวม Alarm Events
   - รวม Operator Log

3. **KPI Calculation / คำนวณ KPI**
   - OEE (Overall Equipment Effectiveness)
   - Uptime/Downtime
   - Production Output
   - Energy Consumption

4. **Report Generation / สร้างรายงาน**
   - สร้าง Charts และ Tables
   - สร้าง Summary Section
   - เพิ่ม Comments/Annotations

5. **Review & Approval / ตรวจสอบและอนุมัติ**
   - Supervisor ตรวจสอบรายงาน
   - เพิ่ม Notes/Comments
   - อนุมัติรายงาน

6. **Distribution / แจกจ่าย**
   - ส่งอัตโนมัติทาง Email
   - พิมพ์สำหรับ Control Room
   - แสดงบน Dashboard

---

## 📝 Notes / หมายเหตุ

- **Cybersecurity:** ระบบ SCADA ต้องแยก Network (OT/IT Segregation) และใช้ Firewall
- **Redundancy:** ควรมี Redundant Server และ Communication Path สำหรับ Critical Systems
- **ISA-18.2:** ปฏิบัติตามมาตรฐาน Alarm Management ISA-18.2
- **IEC 62443:** ปฏิบัติตามมาตรฐานความปลอดภัยไซเบอร์ IEC 62443
- **Response Time:** Control Command ต้องมี Response Time < 1 วินาที
- **Data Retention:** เก็บข้อมูล Historical อย่างน้อย 1-5 ปี ตามข้อกำหนด
- **Failsafe:** ระบบต้องเข้าสู่สถานะปลอดภัยเมื่อเกิดข้อผิดพลาด (Fail-safe Design)
