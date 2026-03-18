# Connected Vehicle / Telematics System Flow / Flow ระบบยานพาหนะเชื่อมต่อและเทเลเมติกส์

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบเทเลเมติกส์ ครอบคลุมกระบวนการเชื่อมต่อ OBD การติดตาม GPS การวินิจฉัยสภาพรถ การวิเคราะห์พฤติกรรมการขับขี่ การวิเคราะห์เชื้อเพลิง Geo-fence การตรวจจับอุบัติเหตุ และรายงานยานพาหนะ

---

## 1. OBD Connect Flow / Flow การเชื่อมต่อ OBD

```
┌─────────────────────────┐
│  Plug OBD-II Dongle       │
│  เสียบอุปกรณ์ OBD-II     │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Power On & Initialize   │
│  เปิดเครื่องและเริ่มต้น  │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Detect Vehicle Protocol │
│  ตรวจจับโปรโตคอลรถ      │
└────────────┬────────────┘
             │
        ┌────┴────┐
        │         │
        ▼         ▼
┌───────────┐ ┌───────────┐
│ Connected │ │  Error    │
│ เชื่อมต่อได้│ │ ไม่ได้     │
└─────┬─────┘ └─────┬─────┘
      │             │
      │             └──► Troubleshoot / แก้ไข
      ▼
┌─────────────────────────┐
│  Pair with App/Platform  │
│  จับคู่กับแอป/แพลตฟอร์ม │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Register Vehicle         │
│  ลงทะเบียนยานพาหนะ      │
└─────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Plug OBD-II Dongle / เสียบอุปกรณ์ OBD-II**
   - เสียบ Dongle เข้าพอร์ต OBD-II (ใต้พวงมาลัย)
   - รองรับ OBD-II Protocol: CAN, ISO 9141, KWP2000, J1850
   - อุปกรณ์รับไฟจากพอร์ต OBD (ไม่ต้องชาร์จแยก)
   - ไฟ LED แสดงสถานะ: กระพริบ = กำลังเชื่อมต่อ, ติด = พร้อม

2. **Detect Vehicle Protocol / ตรวจจับโปรโตคอล**
   - Auto-detect โปรโตคอลของรถ (ใช้เวลา 5-15 วินาที)
   - อ่าน VIN (Vehicle Identification Number) เพื่อระบุรุ่นรถ
   - ตรวจสอบ PIDs ที่รถรองรับ (Speed, RPM, Fuel, Temperature, etc.)
   - สร้าง Vehicle Profile จาก VIN Database

3. **Pair with Platform / จับคู่กับแพลตฟอร์ม**
   - เชื่อมต่อ Dongle กับ Phone ผ่าน BLE
   - หรือเชื่อม Dongle กับ Cloud โดยตรงผ่าน 4G/LTE (Cellular Dongle)
   - ยืนยันการจับคู่ด้วย Activation Code
   - ตั้งค่า Data Reporting Interval (1-30 วินาที)

4. **Register Vehicle / ลงทะเบียนรถ**
   - บันทึก: ทะเบียนรถ, ยี่ห้อ, รุ่น, ปี, สี, ผู้ขับ
   - กำหนด Fleet Group (ถ้าเป็นรถบริษัท)
   - ตั้งค่า Alert Preferences
   - เริ่มเก็บข้อมูลเมื่อสตาร์ทเครื่อง

---

## 2. GPS Tracking Flow / Flow การติดตาม GPS

```
┌─────────────────────────┐
│  GPS Module Fix Position │
│  GPS จับตำแหน่ง          │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Transmit to Cloud        │
│  ส่งข้อมูลไป Cloud       │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Plot on Live Map         │
│  แสดงบนแผนที่ Real-time  │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Store Trip History       │
│  บันทึกประวัติเส้นทาง    │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Playback & Analysis      │
│  เล่นย้อนหลังและวิเคราะห์│
└─────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **GPS Fix Position / จับตำแหน่ง GPS**
   - ใช้ GPS + GLONASS + Galileo สำหรับความแม่นยำ (± 2-5 เมตร)
   - Cold Start: 30-60 วินาที, Hot Start: 1-5 วินาที
   - ส่งตำแหน่งทุก 5-30 วินาทีขณะเคลื่อนที่
   - ใช้ Cell Tower Triangulation เมื่อ GPS Signal อ่อน (ในอุโมงค์/อาคาร)

2. **Transmit & Store / ส่งข้อมูลและจัดเก็บ**
   - ส่งข้อมูล: Lat, Lng, Speed, Heading, Altitude, Timestamp
   - ใช้ Cellular (4G) หรือ LoRa สำหรับ Low-power Tracker
   - Offline Buffer: เก็บ 72 ชั่วโมงถ้าไม่มี Network
   - Data Compression: ลด Bandwidth 40-60%

3. **Live Map / แสดงบนแผนที่ Real-time**
   - แสดงตำแหน่งรถทั้ง Fleet บนแผนที่
   - สถานะ: เคลื่อนที่ (เขียว), จอดติดเครื่อง (เหลือง), จอดดับเครื่อง (เทา)
   - แสดงความเร็วปัจจุบัน, ทิศทาง, ที่อยู่ (Reverse Geocoding)
   - Cluster View เมื่อมีรถจำนวนมาก

4. **Trip History & Playback / ประวัติเส้นทางและเล่นย้อน**
   - บันทึก Trip: จุดเริ่ม, จุดหยุด, ระยะทาง, เวลา, ความเร็วเฉลี่ย/สูงสุด
   - Auto Trip Detection: Ignition ON = เริ่ม, Ignition OFF > 5 นาที = จบ
   - Playback: เล่นเส้นทางย้อนหลังพร้อม Speed Animation
   - ค้นหา Trip ตามวันที่, ผู้ขับ, ยานพาหนะ

---

## 3. Diagnostics Flow / Flow การวินิจฉัยสภาพรถ

```
┌─────────────────────────┐
│  Read OBD-II PIDs         │
│  อ่านข้อมูลจาก OBD-II   │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Monitor Engine Parameters│
│  เฝ้าดูค่าเครื่องยนต์    │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Check DTC Codes          │
│  ตรวจสอบรหัสข้อผิดพลาด  │
└────────────┬────────────┘
             │
        ┌────┴────┐
        │         │
        ▼         ▼
┌───────────┐ ┌───────────┐
│  No DTC   │ │  DTC Found│
│  ปกติ     │ │  พบปัญหา   │
└───────────┘ └─────┬─────┘
                    │
                    ▼
┌─────────────────────────┐
│  Alert & Recommend        │
│  แจ้งเตือนและแนะนำ      │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Maintenance Schedule     │
│  ตารางบำรุงรักษา         │
└─────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Read OBD-II PIDs / อ่านข้อมูลจาก OBD-II**
   - อ่าน Real-time PIDs: RPM, Speed, Coolant Temp, Intake Air Temp
   - อ่าน Fuel System: Fuel Level, Fuel Consumption Rate, Fuel Trim
   - อ่าน Emission: O2 Sensor, Catalyst Temp, EGR
   - อ่านทุก 1-5 วินาที ขณะเครื่องยนต์ทำงาน

2. **Monitor Engine Parameters / เฝ้าดูค่าเครื่องยนต์**
   - Dashboard แสดง Gauge: RPM, Speed, Coolant Temp, Battery Voltage
   - ตรวจจับค่าผิดปกติ: อุณหภูมิสูงเกิน, แรงดันน้ำมันต่ำ, แบตต่ำ
   - บันทึก Engine Running Hours สะสม
   - เปรียบเทียบค่ากับ Baseline ของรุ่นรถ

3. **DTC (Diagnostic Trouble Codes) / รหัสข้อผิดพลาด**
   - สแกน DTC อัตโนมัติเมื่อ Check Engine Light ติด
   - แปลรหัส DTC เป็นภาษาที่เข้าใจ เช่น P0301 = "สูบ 1 จุดระเบิดพลาด"
   - จัดระดับความรุนแรง: Info / Warning / Critical
   - แนะนำ: "ควรนำรถเข้าศูนย์ภายใน 7 วัน"

4. **Maintenance Schedule / ตารางบำรุงรักษา**
   - คำนวณจาก Mileage + Engine Hours + Time
   - แจ้งเตือน: เปลี่ยนน้ำมันเครื่อง (ทุก 10,000 km), เช็คยาง, เช็คเบรก
   - บันทึกประวัติการซ่อมบำรุง
   - คาดการณ์ Predictive Maintenance จาก Sensor Pattern

---

## 4. Driver Behavior Flow / Flow การวิเคราะห์พฤติกรรมการขับขี่

```
┌─────────────────────────┐
│  Collect Driving Data     │
│  เก็บข้อมูลการขับขี่     │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Detect Events            │
│  ตรวจจับเหตุการณ์        │
└────────────┬────────────┘
             │
    ┌────────┼────────┐
    │        │        │
    ▼        ▼        ▼
┌──────┐ ┌──────┐ ┌──────┐
│Harsh │ │Speed │ │Idle  │
│Brake │ │ ing  │ │ Time │
│เบรกแรง│ │เร็วเกิน│ │จอดติดเครื่อง│
└──┬───┘ └──┬───┘ └──┬───┘
   │        │        │
   └────────┼────────┘
             │
             ▼
┌─────────────────────────┐
│  Calculate Driver Score  │
│  คำนวณคะแนนผู้ขับ       │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Coaching & Report        │
│  คำแนะนำและรายงาน       │
└─────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Collect Driving Data / เก็บข้อมูลการขับขี่**
   - Accelerometer: ตรวจจับ G-force ทุกแกน (X, Y, Z)
   - GPS: ความเร็ว, การเร่ง, การหยุด
   - OBD: RPM, Throttle Position, Brake Signal
   - Gyroscope: การเลี้ยว, การเปลี่ยนเลน

2. **Detect Driving Events / ตรวจจับเหตุการณ์**
   - **Harsh Braking**: Deceleration > 0.4g
   - **Harsh Acceleration**: Acceleration > 0.35g
   - **Harsh Cornering**: Lateral G > 0.3g
   - **Speeding**: ความเร็วเกินกำหนดของถนน (Speed Limit + 10%)
   - **Idling**: จอดติดเครื่องยนต์ > 3 นาที
   - **Phone Usage**: Accelerometer Pattern (ยกโทรศัพท์ขณะขับ)

3. **Calculate Driver Score / คำนวณคะแนนผู้ขับ**
   - คะแนนเริ่มต้น 100 คะแนน
   - หักคะแนนตาม Event: Harsh Brake -3, Speeding -5, Phone -10
   - คำนวณ Score รายเที่ยว / รายวัน / รายเดือน
   - จัดอันดับผู้ขับใน Fleet (Leaderboard)

4. **Coaching & Report / คำแนะนำและรายงาน**
   - Real-time Audio Alert: "คุณขับเร็วเกินกำหนด"
   - Post-trip Report: สรุป Event ทั้งหมดพร้อมแผนที่
   - คำแนะนำ: "ลดความเร็วก่อนเข้าโค้ง 200 เมตร"
   - Monthly Report สำหรับ Fleet Manager

---

## 5. Fuel Analytics Flow / Flow การวิเคราะห์เชื้อเพลิง

```
┌─────────────────────────┐
│  Read Fuel Level/Rate    │
│  อ่านระดับ/อัตราเชื้อเพลิง│
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Calculate Consumption   │
│  คำนวณอัตราสิ้นเปลือง   │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Detect Anomalies         │
│  ตรวจจับความผิดปกติ      │
└────────────┬────────────┘
             │
        ┌────┴────┐
        │         │
        ▼         ▼
┌───────────┐ ┌───────────┐
│  Normal   │ │ Anomaly   │
│  ปกติ     │ │  ผิดปกติ   │
└─────┬─────┘ └─────┬─────┘
      │             │
      │             └──► Fuel Theft Alert / แจ้งเตือนน้ำมันหาย
      ▼
┌─────────────────────────┐
│  Cost Analysis & Report  │
│  วิเคราะห์ต้นทุนและรายงาน│
└─────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Read Fuel Data / อ่านข้อมูลเชื้อเพลิง**
   - OBD PID: Fuel Level (%), Fuel Rate (L/h), MAF (Mass Air Flow)
   - External Fuel Sensor (Capacitive) สำหรับรถบรรทุก
   - บันทึกทุก 5 วินาทีขณะเครื่องยนต์ทำงาน
   - บันทึก Fuel Level ก่อน/หลังเติม

2. **Calculate Consumption / คำนวณอัตราสิ้นเปลือง**
   - คำนวณ km/L (หรือ L/100km) ต่อเที่ยว
   - คำนวณ Idling Fuel Cost
   - เปรียบเทียบกับ Manufacturer Spec
   - เปรียบเทียบระหว่างผู้ขับที่ใช้รถคันเดียวกัน

3. **Detect Anomalies / ตรวจจับความผิดปกติ**
   - Fuel Level ลดลงมากผิดปกติขณะจอด (ขโมยน้ำมัน)
   - Consumption สูงกว่าปกติ > 20% (ปัญหาเครื่องยนต์)
   - เติมน้ำมันไม่ตรงกับใบเสร็จ (Fuel Card Fraud)
   - สร้าง Alert ทันทีพร้อม Timestamp + Location

4. **Cost Analysis / วิเคราะห์ต้นทุน**
   - สรุปค่าเชื้อเพลิงรายเดือนต่อรถ / ต่อผู้ขับ / ต่อ Fleet
   - Fuel Cost per km
   - Idling Cost (% ของ Total Fuel)
   - แนวโน้มรายเดือน + Forecast

---

## 6. Geo-fence Flow / Flow การกำหนดขอบเขตพื้นที่

```
┌─────────────────────────┐
│  Create Geo-fence         │
│  สร้าง Geo-fence         │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Define Zone & Rules      │
│  กำหนดโซนและกฎ          │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Monitor Vehicle Position│
│  เฝ้าดูตำแหน่งรถ        │
└────────────┬────────────┘
             │
        ┌────┴────┐
        │         │
        ▼         ▼
┌───────────┐ ┌───────────┐
│  Inside   │ │  Outside  │
│  ในพื้นที่  │ │  นอกพื้นที่ │
└───────────┘ └─────┬─────┘
                    │
                    ▼
┌─────────────────────────┐
│  Trigger Alert            │
│  ส่งการแจ้งเตือน         │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Log & Report             │
│  บันทึกและรายงาน        │
└─────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Geo-fence / สร้าง Geo-fence**
   - วาดขอบเขตบนแผนที่: วงกลม (Center + Radius) หรือ Polygon
   - ตั้งชื่อ: "สำนักงานใหญ่", "เส้นทางส่งของ Zone A", "พื้นที่ห้ามเข้า"
   - กำหนดประเภท: Inclusion (ต้องอยู่ในพื้นที่) / Exclusion (ห้ามเข้า)
   - รองรับ Geo-fence หลายชั้นซ้อนกัน

2. **Define Rules / กำหนดกฎ**
   - Entry Alert: แจ้งเมื่อรถเข้าพื้นที่
   - Exit Alert: แจ้งเมื่อรถออกจากพื้นที่
   - Dwell Time Alert: แจ้งเมื่อรถอยู่ในพื้นที่นานกว่ากำหนด
   - Time-based: ใช้กฎเฉพาะช่วงเวลา (เช่น หลัง 22:00 ห้ามออกนอก Route)

3. **Monitor & Alert / เฝ้าดูและแจ้งเตือน**
   - ตรวจสอบตำแหน่ง Real-time กับ Geo-fence ทุกครั้งที่ได้รับ GPS
   - ใช้ Point-in-Polygon Algorithm สำหรับ Polygon Geo-fence
   - Hysteresis: ป้องกัน Alert ซ้ำเมื่อรถอยู่ขอบเขต
   - ส่ง Alert: Push Notification, Email, SMS, Webhook

4. **Log & Report / บันทึกและรายงาน**
   - บันทึกทุก Entry/Exit Event: เวลา, ระยะเวลาอยู่ใน Zone
   - รายงาน: จำนวนครั้งที่เข้า/ออก, ระยะเวลาเฉลี่ย
   - ตรวจจับ Route Deviation: รถออกนอกเส้นทางที่กำหนด
   - Compliance Report สำหรับ Fleet Manager

---

## 7. Crash Detection Flow / Flow การตรวจจับอุบัติเหตุ

```
┌─────────────────────────┐
│  Accelerometer Monitoring│
│  เฝ้าดู Accelerometer    │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Impact Detection         │
│  ตรวจจับแรงกระแทก       │
└────────────┬────────────┘
             │
        ┌────┴────┐
        │         │
        ▼         ▼
┌───────────┐ ┌───────────┐
│  Normal   │ │  Crash    │
│  ปกติ     │ │  ชนเกิดขึ้น │
└───────────┘ └─────┬─────┘
                    │
                    ▼
┌─────────────────────────┐
│  Confirm with Driver     │
│  ยืนยันกับผู้ขับ (30 วิ) │
└────────────┬────────────┘
             │
        ┌────┴────┐
        │         │
        ▼         ▼
┌───────────┐ ┌───────────┐
│ Dismissed │ │ No Response│
│ ยกเลิก    │ │ ไม่ตอบ     │
└───────────┘ └─────┬─────┘
                    │
                    ▼
┌─────────────────────────┐
│  Emergency Alert          │
│  แจ้งเหตุฉุกเฉิน        │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Record Incident Data     │
│  บันทึกข้อมูลเหตุการณ์   │
└─────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Accelerometer Monitoring / เฝ้าดู Accelerometer**
   - วัด G-force ทุกแกน (X, Y, Z) ที่ 100+ Hz
   - ตรวจจับ Impact Pattern: แรงกระแทกสูง + หยุดกะทันหัน
   - เกณฑ์ Crash Detection: > 4g Impact + Speed Drop to 0
   - แยก Crash จาก Pothole/Speed Bump ด้วย ML Model

2. **Confirm with Driver / ยืนยันกับผู้ขับ**
   - แสดง Alert บน App/อุปกรณ์: "ตรวจพบแรงกระแทก คุณโอเคไหม?"
   - เปิดเสียง Alarm + Vibrate 30 วินาที
   - ผู้ขับกด "ฉันโอเค" → ยกเลิก Alert
   - ผู้ขับไม่ตอบ 30 วินาที → ถือว่าเกิดอุบัติเหตุ

3. **Emergency Alert / แจ้งเหตุฉุกเฉิน**
   - ส่ง SMS + Location ไปยัง Emergency Contacts
   - โทรหาหมายเลขฉุกเฉิน (1669) อัตโนมัติ (ถ้าตั้งค่าไว้)
   - ส่ง Alert ไปยัง Fleet Manager พร้อมตำแหน่ง
   - แชร์ Live Location เป็นเวลา 1 ชั่วโมง

4. **Record Incident Data / บันทึกข้อมูลเหตุการณ์**
   - บันทึก: Timestamp, GPS Location, Impact G-force, Speed at Impact
   - เก็บข้อมูล 30 วินาทีก่อน-หลังเหตุการณ์ (Black Box)
   - บันทึก: Direction of Impact, Number of Impacts, Rollover Detection
   - สร้าง Incident Report สำหรับประกันภัย + ตำรวจ

---

## 8. Fleet Report Flow / Flow รายงานยานพาหนะ

```
┌─────────────────────────┐
│  Aggregate Fleet Data     │
│  รวมข้อมูลทั้ง Fleet     │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Generate KPI Dashboard  │
│  สร้าง Dashboard KPI     │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Vehicle Utilization      │
│  Report                   │
│  รายงานการใช้งานรถ       │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Driver Performance       │
│  Report                   │
│  รายงานผลงานผู้ขับ       │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Cost & TCO Analysis      │
│  วิเคราะห์ต้นทุน         │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Schedule & Email Report │
│  ตั้งเวลาส่งรายงาน      │
└─────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Aggregate Fleet Data / รวมข้อมูลทั้ง Fleet**
   - รวมข้อมูลจากรถทุกคัน: ระยะทาง, เวลาขับ, น้ำมัน, Events
   - คำนวณ Fleet-level Metrics
   - แยกตาม: รถ, ผู้ขับ, แผนก, เส้นทาง, ช่วงเวลา
   - รวมข้อมูลค่าใช้จ่าย: น้ำมัน, ซ่อมบำรุง, ประกัน, ค่าทางด่วน

2. **KPI Dashboard / Dashboard ตัวชี้วัด**
   - Fleet Utilization Rate (% เวลาที่ใช้งาน)
   - Average km/L ทั้ง Fleet
   - Average Driver Score
   - Maintenance Compliance Rate
   - Incident/Accident Rate

3. **Vehicle Utilization Report / รายงานการใช้งานรถ**
   - ระยะทางรวมต่อรถ (รายวัน/เดือน)
   - ชั่วโมงเครื่องยนต์ทำงาน vs จอดติดเครื่อง
   - รถที่ใช้งานน้อย (Under-utilized) → แนะนำลดจำนวนรถ
   - รถที่ใช้งานหนัก (Over-utilized) → แนะนำเพิ่มรถ

4. **Cost & TCO / ต้นทุนและ Total Cost of Ownership**
   - ค่าน้ำมัน / ค่าซ่อม / ค่าประกัน / ค่าเสื่อมราคา ต่อรถ
   - Cost per km ต่อรถ
   - เปรียบเทียบ TCO ระหว่างรุ่นรถ
   - แนะนำ: เวลาที่เหมาะสมในการขาย/เปลี่ยนรถใหม่ (Replacement Analysis)

---

## 📝 Notes / หมายเหตุ

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ
- ใช้ Edge Processing บน OBD Dongle สำหรับ Event Detection (ลด Data Upload)
- Adaptive Reporting: ส่งบ่อยเมื่อเคลื่อนที่ (5 วินาที), ห่างเมื่อจอด (5 นาที)
- ใช้ Time-Series DB (TimescaleDB/InfluxDB) สำหรับ GPS + Sensor Data
- Geo-fence Check ใช้ R-tree Index สำหรับ Fleet > 10,000 คัน

### Security / ความปลอดภัย
- เข้ารหัส OBD Data ทั้ง In-transit (TLS) และ At-rest (AES-256)
- ป้องกัน OBD Dongle Spoofing ด้วย Device Certificate
- Role-based Access: Driver เห็นเฉพาะรถตัวเอง, Manager เห็นทั้ง Fleet
- Audit Log ทุกการเข้าถึง GPS Data (Privacy Compliance)

### Compliance / การปฏิบัติตามกฎหมาย
- ปฏิบัติตาม พ.ร.บ.ขนส่งทางบก: บันทึกชั่วโมงขับ (4+2+4 ชม.)
- ปฏิบัติตาม PDPA สำหรับ GPS Tracking ของพนักงาน
- Driving Hours Compliance: แจ้งเตือนเมื่อใกล้เกินเวลาขับต่อเนื่อง
- เก็บข้อมูล Black Box ย้อนหลัง 90 วัน สำหรับกรณีอุบัติเหตุ

### Best Practices / แนวทางปฏิบัติที่ดี
- ใช้ Gamification สำหรับ Driver Score (Rewards สำหรับคะแนนสูง)
- ทำ Fuel Benchmark ระหว่างรถรุ่นเดียวกันเพื่อหา Outlier
- ตั้ง Maintenance Alert ตาม Actual Usage ไม่ใช่แค่เวลา
- ใช้ AI Dashcam ร่วมกับ Telematics สำหรับ Context ของ Events
