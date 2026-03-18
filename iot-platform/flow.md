# IoT Platform System Flow / Flow ระบบแพลตฟอร์ม IoT

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบแพลตฟอร์ม IoT ครอบคลุมกระบวนการตั้งแต่การลงทะเบียนอุปกรณ์ การรับส่งข้อมูล (MQTT) Rule Engine การแสดงผล Dashboard การแจ้งเตือน การอัปเดต OTA Device Twin และ Analytics

---

## 1. Device Registration Flow / Flow การลงทะเบียนอุปกรณ์

```
┌─────────────────────────┐
│  Create Device Profile   │
│  สร้างโปรไฟล์อุปกรณ์     │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Generate Credentials    │
│  สร้าง Credentials       │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Provision Device         │
│  จัดเตรียมอุปกรณ์        │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  First Connection         │
│  เชื่อมต่อครั้งแรก        │
└────────────┬────────────┘
             │
        ┌────┴────┐
        │         │
        ▼         ▼
┌───────────┐ ┌───────────┐
│  Success  │ │  Fail     │
│  สำเร็จ   │ │  ล้มเหลว   │
└─────┬─────┘ └─────┬─────┘
      │             │
      │             └──► Troubleshoot / แก้ไขปัญหา
      ▼
┌─────────────────────────┐
│  Activate & Monitor      │
│  เปิดใช้งานและติดตาม     │
└─────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Device Profile / สร้างโปรไฟล์อุปกรณ์**
   - กำหนดชื่ออุปกรณ์, Device Type, Model, Firmware Version
   - เลือก Device Template (กำหนด Telemetry Schema, Attributes)
   - กำหนด Organization/Tenant ที่เป็นเจ้าของ
   - สร้าง Device ID (UUID) อัตโนมัติ

2. **Generate Credentials / สร้าง Credentials**
   - เลือก Auth Method: Token, X.509 Certificate, TPM
   - สร้าง Access Token หรือ Client Certificate
   - บันทึก Device Secret ลง Secure Vault
   - สำหรับ Mass Provisioning: ใช้ Provisioning Key + Device Template

3. **Provision Device / จัดเตรียมอุปกรณ์**
   - Flash Firmware พร้อม Platform Endpoint URL
   - ฝัง Credentials ลง Secure Element ของอุปกรณ์
   - ตั้งค่า Data Reporting Interval (เช่น ทุก 30 วินาที)
   - ตั้งค่า Network (WiFi/LoRa/NB-IoT/4G)

4. **First Connection / เชื่อมต่อครั้งแรก**
   - อุปกรณ์เชื่อมต่อ MQTT Broker ด้วย Credentials
   - Platform ยืนยันตัวตนและอัปเดต Connection Status = Online
   - อุปกรณ์ส่ง Device Info (MAC, IP, FW Version) เป็น Attribute
   - Platform ส่ง Initial Configuration กลับไปยังอุปกรณ์

5. **Activate & Monitor / เปิดใช้งานและติดตาม**
   - อัปเดต Status = Active
   - เริ่มแสดง Telemetry Data บน Dashboard
   - ตั้ง Health Check: Heartbeat ทุก 60 วินาที
   - แจ้งเตือนเมื่อ Device Offline เกิน Threshold

---

## 2. Data Ingestion (MQTT) Flow / Flow การรับส่งข้อมูลผ่าน MQTT

```
┌─────────────────────────┐
│  Device Publish Telemetry│
│  อุปกรณ์ส่งข้อมูล        │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  MQTT Broker Receive     │
│  Broker รับข้อความ       │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Validate & Parse         │
│  ตรวจสอบและแปลงข้อมูล   │
└────────────┬────────────┘
             │
        ┌────┴────┐
        │         │
        ▼         ▼
┌───────────┐ ┌───────────┐
│  Valid    │ │  Invalid  │
│  ถูกต้อง   │ │  ไม่ถูกต้อง │
└─────┬─────┘ └─────┬─────┘
      │             │
      │             └──► Dead Letter Queue / คิวข้อมูลผิดพลาด
      ▼
┌─────────────────────────┐
│  Store in Time-Series DB │
│  บันทึกลง Time-Series DB│
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Forward to Rule Engine  │
│  ส่งต่อไปยัง Rule Engine │
└─────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Device Publish Telemetry / อุปกรณ์ส่งข้อมูล**
   - อุปกรณ์ Publish ไปยัง Topic: `v1/devices/{deviceId}/telemetry`
   - Payload: JSON `{"temperature": 25.3, "humidity": 65, "ts": 1708780800}`
   - QoS Level: 0 (At most once) หรือ 1 (At least once) ตามความสำคัญ
   - รองรับ Batch Publishing สำหรับ Offline Buffer

2. **MQTT Broker Receive / Broker รับข้อความ**
   - Broker (EMQX/Mosquitto/HiveMQ) รับและ Queue ข้อความ
   - ตรวจสอบ ACL: อุปกรณ์มีสิทธิ์ Publish ใน Topic นี้หรือไม่
   - Rate Limiting: จำกัดจำนวน Message ต่อวินาทีต่ออุปกรณ์
   - Cluster Mode: กระจาย Load ข้าม Broker Nodes

3. **Validate & Parse / ตรวจสอบและแปลงข้อมูล**
   - ตรวจ Schema ตรงกับ Device Template
   - แปลงหน่วย (ถ้าจำเป็น): Fahrenheit → Celsius
   - ตรวจ Range: ค่าอยู่ในช่วงที่เป็นไปได้ (เช่น อุณหภูมิ -50 ถึง 100)
   - ข้อมูลผิดรูปแบบ → Dead Letter Queue สำหรับ Debug

4. **Store & Forward / บันทึกและส่งต่อ**
   - บันทึกลง Time-Series DB (InfluxDB/TimescaleDB/QuestDB)
   - ส่งต่อไปยัง Rule Engine สำหรับ Real-time Processing
   - ส่ง Copy ไปยัง Message Queue (Kafka) สำหรับ Downstream Services
   - อัปเดต Latest Value ใน Device Twin

---

## 3. Rule Engine Flow / Flow เครื่องมือกฎการทำงาน

```
┌─────────────────────────┐
│  Receive Telemetry Event │
│  รับ Event ข้อมูล        │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Evaluate Rule Conditions│
│  ประเมินเงื่อนไขกฎ      │
└────────────┬────────────┘
             │
        ┌────┴────┐
        │         │
        ▼         ▼
┌───────────┐ ┌───────────┐
│  Match    │ │  No Match │
│  ตรงเงื่อนไข│ │ ไม่ตรง    │
└─────┬─────┘ └───────────┘
      │
      ▼
┌─────────────────────────┐
│  Execute Actions          │
│  ดำเนินการตาม Action     │
└────────────┬────────────┘
             │
    ┌────────┼────────┐
    │        │        │
    ▼        ▼        ▼
┌──────┐ ┌──────┐ ┌──────┐
│Alert │ │Command│ │Forward│
│แจ้งเตือน│ │สั่งงาน │ │ส่งต่อ  │
└──────┘ └──────┘ └──────┘
```

**ขั้นตอนการทำงาน:**

1. **Receive Telemetry Event / รับ Event ข้อมูล**
   - รับ Telemetry Data จาก Message Queue แบบ Real-time
   - แนบ Device Metadata (Type, Location, Group) กับ Event
   - รองรับ Complex Event Processing (CEP) หลาย Event รวมกัน
   - ดึง Device Twin State เพื่อใช้ประกอบการตัดสินใจ

2. **Evaluate Rule Conditions / ประเมินเงื่อนไข**
   - Simple Threshold: `temperature > 40`
   - Duration-based: `temperature > 40 FOR 5 minutes`
   - Aggregation: `AVG(temperature) OVER 1 hour > 35`
   - Cross-device: `device_A.temp > 40 AND device_B.temp > 40`

3. **Execute Actions / ดำเนินการตาม Action**
   - **Alert**: ส่ง Push Notification, Email, SMS, Webhook
   - **Command**: สั่งอุปกรณ์อื่น (เช่น เปิดพัดลมเมื่ออุณหภูมิสูง)
   - **Forward**: ส่งข้อมูลไปยัง External System (REST API, Kafka, Database)
   - **Transform**: แปลง/คำนวณค่าใหม่แล้วบันทึก (Derived Telemetry)

4. **Rule Management / การจัดการกฎ**
   - สร้าง/แก้ไข Rules ผ่าน Visual Rule Builder (Drag & Drop)
   - Version Control สำหรับ Rule Changes
   - ทดสอบ Rule ด้วย Simulation Data ก่อน Deploy
   - ติดตาม Rule Execution Statistics (Trigger Count, Latency)

---

## 4. Dashboard Flow / Flow การแสดงผล Dashboard

```
┌─────────────────────────┐
│  Create Dashboard         │
│  สร้าง Dashboard         │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Add Widgets              │
│  เพิ่ม Widget             │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Configure Data Source   │
│  ตั้งค่าแหล่งข้อมูล      │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Real-time Data Binding  │
│  ผูกข้อมูล Real-time     │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Publish & Share          │
│  เผยแพร่และแชร์          │
└─────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Dashboard / สร้าง Dashboard**
   - เลือก Template หรือสร้างจาก Blank
   - กำหนดชื่อ, กลุ่มอุปกรณ์ที่แสดง, Layout (Grid/Free-form)
   - ตั้งค่า Default Time Range (Last 1h / 24h / 7d)
   - กำหนด Refresh Rate (Real-time / 5s / 30s / Manual)

2. **Add Widgets / เพิ่ม Widget**
   - เลือกประเภท: Line Chart, Gauge, Map, Table, Heatmap, Status
   - กำหนดขนาดและตำแหน่งบน Grid
   - ตั้งค่า Visual: สี, Range, Threshold Lines, Legend
   - รองรับ Custom Widget (HTML/JS)

3. **Configure Data Source / ตั้งค่าแหล่งข้อมูล**
   - เลือก Device หรือ Device Group
   - เลือก Telemetry Key (temperature, humidity, etc.)
   - กำหนด Aggregation: None, AVG, MAX, MIN, SUM, COUNT
   - กำหนด Time Window และ Grouping Interval

4. **Real-time & Publish / ผูกข้อมูลและเผยแพร่**
   - ใช้ WebSocket ส่งข้อมูลแบบ Real-time ไปยัง Browser
   - รองรับ Auto-scroll Timeline
   - แชร์ Dashboard ผ่าน Public Link หรือ Embed iFrame
   - กำหนดสิทธิ์: View Only / Edit / Admin

---

## 5. Alert Flow / Flow การแจ้งเตือน

```
┌─────────────────────────┐
│  Rule Engine Triggers    │
│  Rule Engine ทริกเกอร์    │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Create Alert Record     │
│  สร้างบันทึกแจ้งเตือน    │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Classify Severity        │
│  จัดระดับความรุนแรง      │
└────────────┬────────────┘
             │
    ┌────────┼────────┐
    │        │        │
    ▼        ▼        ▼
┌──────┐ ┌──────┐ ┌──────┐
│ Info │ │Warning│ │Critical│
│ ข้อมูล │ │เตือน  │ │วิกฤต  │
└──┬───┘ └──┬───┘ └──┬───┘
   │        │        │
   └────────┼────────┘
             │
             ▼
┌─────────────────────────┐
│  Dispatch Notification   │
│  ส่งการแจ้งเตือน         │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Acknowledge & Resolve   │
│  ตอบรับและแก้ไข          │
└─────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Rule Engine Triggers / Rule Engine ทริกเกอร์**
   - ข้อมูลที่ตรงเงื่อนไข Rule → สร้าง Alert Event
   - ป้องกัน Alert Storm ด้วย Deduplication (ไม่ส่งซ้ำใน X นาที)
   - รองรับ Alert Suppression ในช่วง Maintenance Window
   - Correlation: รวม Alert จากหลายอุปกรณ์เป็น Incident เดียว

2. **Classify Severity / จัดระดับความรุนแรง**
   - INFO: แจ้งข้อมูลทั่วไป (เช่น Device Online/Offline)
   - WARNING: ค่าใกล้เกินเกณฑ์ (เช่น อุณหภูมิ 38°C จากเกณฑ์ 40°C)
   - CRITICAL: ค่าเกินเกณฑ์วิกฤต (เช่น อุณหภูมิ > 50°C)
   - กำหนด Escalation Policy ตามระดับ

3. **Dispatch Notification / ส่งการแจ้งเตือน**
   - ตาม Severity: INFO → Dashboard Only, WARNING → Email, CRITICAL → SMS + Call
   - ส่งไปยัง On-call Person ตาม Rotation Schedule
   - Escalation: ถ้าไม่ Acknowledge ภายใน X นาที → ส่งให้ Manager
   - บันทึก Delivery Status (Sent/Delivered/Read)

4. **Acknowledge & Resolve / ตอบรับและแก้ไข**
   - ผู้รับ Acknowledge Alert เพื่อหยุด Escalation
   - บันทึก Root Cause และ Resolution
   - ปิด Alert เมื่อค่ากลับเข้าสู่ปกติ (Auto-clear) หรือ Manual Close
   - สร้าง Alert Report: MTTR, Alert Frequency, Top Devices

---

## 6. OTA Update Flow / Flow การอัปเดตเฟิร์มแวร์ทางอากาศ

```
┌─────────────────────────┐
│  Upload Firmware Package │
│  อัปโหลดแพ็กเกจ FW      │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Create Update Campaign  │
│  สร้างแคมเปญอัปเดต      │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Target Device Selection │
│  เลือกอุปกรณ์เป้าหมาย   │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Push Update to Devices  │
│  ส่งอัปเดตไปยังอุปกรณ์   │
└────────────┬────────────┘
             │
        ┌────┴────┐
        │         │
        ▼         ▼
┌───────────┐ ┌───────────┐
│  Success  │ │  Failed   │
│  สำเร็จ   │ │  ล้มเหลว   │
└─────┬─────┘ └─────┬─────┘
      │             │
      │             └──► Rollback / ย้อนกลับเวอร์ชัน
      ▼
┌─────────────────────────┐
│  Verify & Report          │
│  ตรวจสอบและรายงาน       │
└─────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Upload Firmware Package / อัปโหลดแพ็กเกจ Firmware**
   - อัปโหลดไฟล์ FW (.bin/.hex) พร้อม Version, Changelog, Checksum
   - ตรวจสอบ Digital Signature ของ Firmware
   - ทดสอบกับ Test Device Group ก่อน Mass Rollout
   - เก็บ FW Package ใน Object Storage (S3)

2. **Create Update Campaign / สร้างแคมเปญอัปเดต**
   - ตั้งชื่อ Campaign, Target FW Version, Source FW Version (Delta Update)
   - กำหนด Rollout Strategy: All at once / Phased (10%, 50%, 100%)
   - กำหนด Maintenance Window (เช่น 02:00-05:00)
   - ตั้ง Failure Threshold: หยุดอัปเดตถ้า Fail Rate > X%

3. **Push Update / ส่งอัปเดต**
   - Platform ส่ง Command ผ่าน MQTT: `v1/devices/{id}/firmware`
   - อุปกรณ์ดาวน์โหลด FW จาก CDN/Pre-signed URL
   - Verify Checksum ก่อนติดตั้ง
   - ติดตั้งและ Reboot อุปกรณ์

4. **Verify & Rollback / ตรวจสอบและย้อนกลับ**
   - อุปกรณ์รายงาน FW Version ใหม่หลัง Reboot
   - Platform ตรวจสอบ: Device Online + Telemetry Normal
   - ถ้าอุปกรณ์ไม่กลับมา Online → Auto-rollback (ถ้ารองรับ Dual Partition)
   - สรุป Campaign Report: Success/Failed/Pending Count

---

## 7. Device Twin Flow / Flow ตัวแทนอุปกรณ์เสมือน

```
┌─────────────────────────┐
│  Create Device Twin       │
│  สร้าง Device Twin       │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Reported State (Device) │
│  สถานะจากอุปกรณ์จริง     │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Desired State (Cloud)   │
│  สถานะที่ต้องการจาก Cloud│
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Sync & Reconcile         │
│  ซิงค์และปรับให้ตรงกัน   │
└────────────┬────────────┘
             │
        ┌────┴────┐
        │         │
        ▼         ▼
┌───────────┐ ┌───────────┐
│  In Sync  │ │ Out of Sync│
│  ตรงกัน   │ │  ไม่ตรง    │
└───────────┘ └─────┬─────┘
                    │
                    └──► Retry Command / ส่งคำสั่งซ้ำ
```

**ขั้นตอนการทำงาน:**

1. **Create Device Twin / สร้าง Device Twin**
   - สร้าง JSON Document เป็นตัวแทนอุปกรณ์บน Cloud
   - แบ่งเป็น: Reported Properties, Desired Properties, Metadata
   - ตัวอย่าง: `{"desired": {"reportInterval": 30}, "reported": {"reportInterval": 60}}`
   - Device Twin สร้างอัตโนมัติเมื่อลงทะเบียนอุปกรณ์

2. **Reported State / สถานะจากอุปกรณ์จริง**
   - อุปกรณ์ส่ง Reported Properties: FW Version, Config ปัจจุบัน, Sensor Status
   - อัปเดตเมื่อ Config เปลี่ยน หรือตามรอบ Heartbeat
   - ใช้ MQTT Topic: `v1/devices/{id}/attributes`
   - Cloud บันทึก Last Reported State + Timestamp

3. **Desired State / สถานะที่ต้องการจาก Cloud**
   - Admin ตั้ง Desired Properties ผ่าน API/Dashboard
   - เช่น: เปลี่ยน Report Interval, เปิด/ปิด Feature, ปรับ Threshold
   - Cloud ส่ง Desired State ไปยังอุปกรณ์ผ่าน MQTT
   - อุปกรณ์ Offline → Queue ไว้ส่งเมื่อ Online

4. **Sync & Reconcile / ซิงค์และปรับให้ตรงกัน**
   - เปรียบเทียบ Reported vs Desired → หา Delta
   - อุปกรณ์รับ Desired → ปรับ Config → อัปเดต Reported
   - ถ้า Reported ≠ Desired หลัง Timeout → Retry หรือ Alert
   - ทุก State Change ถูกบันทึกเป็น Audit Log

---

## 8. Analytics Flow / Flow การวิเคราะห์ข้อมูล

```
┌─────────────────────────┐
│  Collect Raw Telemetry   │
│  รวบรวมข้อมูลดิบ         │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  ETL / Stream Processing │
│  แปลงและประมวลผลข้อมูล  │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Aggregation & Storage   │
│  รวมข้อมูลและจัดเก็บ     │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  ML Model Inference      │
│  วิเคราะห์ด้วย ML Model │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Visualization & Insight │
│  แสดงผลและข้อมูลเชิงลึก │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Report Generation        │
│  สร้างรายงาน             │
└─────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Collect Raw Telemetry / รวบรวมข้อมูลดิบ**
   - ดึงข้อมูลจาก Time-Series DB
   - รวมข้อมูลจากหลาย Device Type/Location
   - กำหนด Time Range และ Granularity
   - รองรับ Historical + Real-time Data

2. **ETL / Stream Processing / แปลงและประมวลผล**
   - ใช้ Apache Kafka Streams / Apache Flink สำหรับ Real-time
   - ใช้ Apache Spark สำหรับ Batch Processing
   - Downsampling: ลดความละเอียดข้อมูลเก่า (1s → 1min → 1hr)
   - Data Enrichment: เพิ่ม Location, Device Group, Metadata

3. **ML Model Inference / วิเคราะห์ด้วย ML Model**
   - Anomaly Detection: ตรวจจับค่าผิดปกติจาก Pattern
   - Predictive Maintenance: ทำนายการเสียของอุปกรณ์
   - Demand Forecasting: พยากรณ์ปริมาณการใช้งาน
   - Model ทำงานบน Edge (TinyML) หรือ Cloud

4. **Visualization & Report / แสดงผลและรายงาน**
   - สร้าง Interactive Dashboard (Grafana/Custom)
   - Drill-down: Fleet → Group → Device → Sensor
   - Scheduled Report (PDF/Excel) ส่ง Email รายสัปดาห์/เดือน
   - Export Data ผ่าน API สำหรับ External BI Tools

---

## 📝 Notes / หมายเหตุ

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ
- ใช้ MQTT Broker Cluster (EMQX) รองรับ 1M+ concurrent connections
- ใช้ Time-Series DB ที่รองรับ High Write Throughput (InfluxDB/TimescaleDB)
- ทำ Data Retention Policy: Raw (7d) → 1min (30d) → 1hr (1y) → 1d (5y)
- ใช้ Edge Computing ลด Bandwidth: ส่งเฉพาะ Aggregated/Changed Data

### Security / ความปลอดภัย
- ใช้ TLS 1.3 สำหรับ MQTT Connection เสมอ
- X.509 Certificate สำหรับ Device Authentication (ไม่ใช้ Username/Password)
- Firmware Signing ด้วย Code Signing Certificate
- Network Segmentation: แยก IoT Network จาก Corporate Network

### Scalability / ความสามารถในการขยาย
- Horizontal Scaling สำหรับ MQTT Broker และ Rule Engine
- Sharding Time-Series DB ตาม Device Group หรือ Time Range
- ใช้ Kafka สำหรับ Decoupling ระหว่าง Ingestion → Processing → Storage
- CDN สำหรับ OTA Firmware Distribution

### Best Practices / แนวทางปฏิบัติที่ดี
- ใช้ Device Template/Profile เพื่อ Standardize การจัดการ
- ทำ Canary Deployment สำหรับ OTA Update (1% → 10% → 100%)
- ตั้ง Dead Letter Queue สำหรับทุก Data Pipeline
- Monitor MQTT Broker Metrics: Connection Count, Message Rate, Latency
