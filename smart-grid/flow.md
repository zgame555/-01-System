# Smart Grid System Flow / Flow ระบบ Smart Grid

---

## 1. Generation Monitoring Flow / ขั้นตอนตรวจสอบการผลิตไฟฟ้า

```
┌─────────────────────────┐
│   Collect Generator Data│
│   เก็บข้อมูลจากโรงไฟฟ้า   │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   Real-time Telemetry   │
│   ส่งข้อมูลแบบเรียลไทม์    │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   Validate Metrics      │
│   ตรวจสอบค่าพารามิเตอร์    │
└───────────┬─────────────┘
            │
       ┌────┴────┐
       │         │
       ▼         ▼
  ┌────────┐ ┌────────┐
  │ Normal │ │  Alert │
  │ ปกติ    │ │ แจ้งเตือน │
  └───┬────┘ └───┬────┘
      │          │
      │          └──► Trigger SCADA Alarm / ส่งสัญญาณเตือน SCADA
      │
      ▼
┌─────────────────────────┐
│   Update Dashboard      │
│   อัปเดตแดชบอร์ด         │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   Store Historical Data │
│   บันทึกข้อมูลย้อนหลัง     │
└─────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Collect Generator Data / เก็บข้อมูลจากโรงไฟฟ้า**
   - เก็บข้อมูล MW Output, Frequency, Voltage จาก SCADA/RTU
   - รับข้อมูลจากโรงไฟฟ้าทุกประเภท (Thermal/Hydro/Solar/Wind)
   - ใช้โปรโตคอล IEC 61850 / DNP3 / Modbus สำหรับสื่อสาร
   - Polling Interval: 2-4 วินาที สำหรับข้อมูลสำคัญ

2. **Real-time Telemetry & Validation / ส่งและตรวจสอบข้อมูล**
   - ส่งข้อมูลผ่าน Secure Communication Channel (VPN/TLS)
   - ตรวจสอบค่าอยู่ในช่วงปกติ (Voltage ±5%, Frequency 50Hz ±0.5Hz)
   - ตรวจจับ Bad Data และ Data Gap ด้วย State Estimation
   - กรณีผิดปกติ ส่ง Alarm ไปยัง Control Center ทันที

3. **Update Dashboard & Store / อัปเดตและบันทึก**
   - แสดงผลบน Real-time Dashboard (Generation Map, Trend Graph)
   - คำนวณ Generation Mix (สัดส่วนเชื้อเพลิงแต่ละประเภท)
   - บันทึกข้อมูลลง Time-series Database (InfluxDB/TimescaleDB)
   - เก็บข้อมูลละเอียด 1 ปี และข้อมูลรวม 10 ปี

---

## 2. Demand Response Flow / ขั้นตอนการตอบสนองด้านโหลด

```
┌─────────────────────────┐
│   Forecast Demand       │
│   พยากรณ์ความต้องการไฟฟ้า  │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   Detect Peak Event     │
│   ตรวจจับเหตุการณ์ Peak    │
└───────────┬─────────────┘
            │
       ┌────┴────┐
       │         │
       ▼         ▼
  ┌────────┐ ┌────────┐
  │ Normal │ │  Peak  │
  │ ปกติ    │ │ พีค     │
  └───┬────┘ └───┬────┘
      │          │
      │          ▼
      │   ┌─────────────────┐
      │   │  Send DR Signal │
      │   │  ส่งสัญญาณ DR    │
      │   └───────┬─────────┘
      │           │
      │           ▼
      │   ┌─────────────────┐
      │   │  Customer Action│
      │   │  ลูกค้าลดโหลด     │
      │   └───────┬─────────┘
      │           │
      ▼           ▼
┌─────────────────────────┐
│   Measure & Settle      │
│   วัดผลและคำนวณค่าตอบแทน  │
└─────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Forecast Demand / พยากรณ์ความต้องการไฟฟ้า**
   - ใช้ ML Model พยากรณ์โหลดล่วงหน้า 24-72 ชั่วโมง
   - ปัจจัยอินพุต: อุณหภูมิ, ความชื้น, วันหยุด, ข้อมูลย้อนหลัง
   - คำนวณ Reserve Margin (กำลังผลิตสำรอง)
   - ระบุช่วงเวลาที่มีความเสี่ยง Peak สูง

2. **Detect Peak & Send DR Signal / ตรวจจับ Peak และส่งสัญญาณ**
   - เมื่อโหลดใกล้ถึง Threshold (เช่น 90% ของกำลังผลิต)
   - ส่งสัญญาณ Demand Response ไปยังลูกค้าที่ลงทะเบียน
   - แจ้งเตือนผ่าน Smart Home Hub / Building Management System
   - ปรับ Thermostat, ลดแสงสว่าง, เลื่อน Non-critical Load อัตโนมัติ

3. **Measure & Settle / วัดผลและคำนวณค่าตอบแทน**
   - วัดปริมาณโหลดที่ลดได้จริง (Baseline vs Actual)
   - คำนวณค่าตอบแทน Demand Response ตามสัญญา
   - ออก Settlement Report รายเดือน
   - ปรับปรุง ML Model จากข้อมูลจริง

---

## 3. Distribution Automation Flow / ขั้นตอนระบบจ่ายไฟฟ้าอัตโนมัติ

```
┌─────────────────────────┐
│   Monitor Feeder Status │
│   ตรวจสอบสถานะสายป้อน     │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   Detect Fault          │
│   ตรวจจับความผิดปกติ      │
└───────────┬─────────────┘
            │
       ┌────┴────┐
       │         │
       ▼         ▼
  ┌────────┐ ┌────────┐
  │ Normal │ │ Fault  │
  │ ปกติ    │ │ ผิดปกติ │
  └───┬────┘ └───┬────┘
      │          │
      │          ▼
      │   ┌─────────────────┐
      │   │  Isolate Fault  │
      │   │  แยกจุดผิดปกติ    │
      │   └───────┬─────────┘
      │           │
      │           ▼
      │   ┌─────────────────┐
      │   │  Restore Power  │
      │   │  จ่ายไฟเส้นทางอื่น  │
      │   └───────┬─────────┘
      │           │
      ▼           ▼
┌─────────────────────────┐
│   Log & Report          │
│   บันทึกและรายงาน        │
└─────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Monitor Feeder Status / ตรวจสอบสถานะสายป้อน**
   - ตรวจวัด Current, Voltage, Power Factor แบบเรียลไทม์
   - ใช้ Fault Current Indicator (FCI) ตรวจจับจุดผิดปกติ
   - รับข้อมูลจาก Intelligent Electronic Device (IED)
   - แสดงสถานะ One-line Diagram บน SCADA/DMS

2. **Detect & Isolate Fault / ตรวจจับและแยกจุดผิดปกติ**
   - ระบบ FLISR (Fault Location, Isolation, Service Restoration) ทำงานอัตโนมัติ
   - ระบุตำแหน่งจุด Fault ด้วย Fault Distance Calculation
   - สั่งเปิด Sectionalizer เพื่อแยกส่วนที่เสียหาย
   - ดำเนินการภายใน 3-5 วินาที (Self-healing Grid)

3. **Restore Power & Log / จ่ายไฟเส้นทางอื่นและบันทึก**
   - สั่งปิด Tie Switch เพื่อจ่ายไฟจากเส้นทางสำรอง
   - ตรวจสอบว่าไม่เกิด Overload บนเส้นทางใหม่
   - บันทึกเหตุการณ์ในระบบ OMS (Outage Management System)
   - คำนวณ SAIDI/SAIFI สำหรับรายงานคุณภาพไฟฟ้า

---

## 4. Outage Management Flow / ขั้นตอนจัดการไฟฟ้าดับ

```
┌─────────────────────────┐
│   Detect Outage         │
│   ตรวจจับไฟฟ้าดับ         │
└───────────┬─────────────┘
            │
       ┌────┴─────────┐
       │              │
       ▼              ▼
  ┌─────────┐  ┌──────────┐
  │  AMI    │  │ Customer │
  │ Last Gasp│  │  Report  │
  └────┬────┘  └────┬─────┘
       │            │
       ▼            ▼
┌─────────────────────────┐
│   Correlate & Identify  │
│   วิเคราะห์สาเหตุ        │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   Dispatch Crew         │
│   ส่งทีมซ่อม             │
└───────────┬─────────────┘
            │
       ┌────┴────┐
       │         │
       ▼         ▼
  ┌────────┐ ┌────────┐
  │ Fixed  │ │Ongoing │
  │ แก้ไขแล้ว │ │ ยังซ่อมอยู่│
  └───┬────┘ └───┬────┘
      │          │
      │          └──► Escalate / ยกระดับทีม
      │
      ▼
┌─────────────────────────┐
│   Restore & Verify      │
│   จ่ายไฟและตรวจสอบ       │
└─────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Detect Outage / ตรวจจับไฟฟ้าดับ**
   - รับ Last Gasp Signal จาก Smart Meter เมื่อไฟดับ
   - รับแจ้งจากลูกค้าผ่าน IVR / Mobile App / Social Media
   - ตรวจจับอัตโนมัติจาก SCADA/DMS เมื่อ Feeder Trip
   - รวบรวมข้อมูลเพื่อระบุขอบเขตพื้นที่ไฟดับ

2. **Correlate & Dispatch / วิเคราะห์และส่งทีมซ่อม**
   - ใช้ OMS วิเคราะห์ Network Topology เพื่อระบุอุปกรณ์ที่เสีย
   - ประมาณจำนวนลูกค้าที่ได้รับผลกระทบ
   - จัดลำดับความสำคัญ (โรงพยาบาล/โรงงาน > บ้านพักอาศัย)
   - ส่ง Work Order ไปยังทีมซ่อมบำรุงพร้อม GPS Location

3. **Restore & Verify / จ่ายไฟและตรวจสอบ**
   - ทีมภาคสนามแก้ไขปัญหาและรายงานผ่าน Mobile App
   - ระบบ SCADA ยืนยันว่าจ่ายไฟสำเร็จ
   - Smart Meter ส่ง Power Restoration Signal
   - แจ้งลูกค้าผ่าน SMS/App ว่าไฟฟ้ากลับมาแล้ว

---

## 5. Meter Data Management Flow / ขั้นตอนจัดการข้อมูลมิเตอร์

```
┌─────────────────────────┐
│   Collect Interval Data │
│   เก็บข้อมูลรายช่วงเวลา   │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   VEE Processing        │
│   ตรวจสอบ/แก้ไข/ประมาณค่า │
└───────────┬─────────────┘
            │
       ┌────┴────┐
       │         │
       ▼         ▼
  ┌────────┐ ┌────────┐
  │  Pass  │ │  Fail  │
  │ ผ่าน    │ │ ไม่ผ่าน  │
  └───┬────┘ └───┬────┘
      │          │
      │          └──► Estimate / ประมาณค่า
      │
      ▼
┌─────────────────────────┐
│   Data Aggregation      │
│   รวบรวมข้อมูล           │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   Publish to Systems    │
│   ส่งข้อมูลไปยังระบบอื่น   │
└─────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Collect Interval Data / เก็บข้อมูลรายช่วงเวลา**
   - เก็บข้อมูล 15-min / 30-min Interval จาก Smart Meter
   - รับข้อมูลผ่าน AMI Network (RF Mesh / PLC / Cellular)
   - รองรับ Meter Events: Tamper, Outage, Voltage Sag/Swell
   - จัดเก็บ Raw Data ก่อนประมวลผล

2. **VEE Processing / ตรวจสอบ แก้ไข ประมาณค่า**
   - **Validation:** ตรวจสอบค่าอยู่ในช่วงที่เหมาะสม
   - **Editing:** แก้ไขค่าที่ผิดพลาดตามกฎที่กำหนด
   - **Estimation:** ประมาณค่าสำหรับช่วงที่ขาดหายไป (Linear Interpolation / Similar Day)
   - บันทึก Audit Trail สำหรับทุกการแก้ไข

3. **Aggregate & Publish / รวบรวมและส่งข้อมูล**
   - รวมข้อมูลรายช่วงเป็นรายวัน/รายเดือน
   - ส่งข้อมูลไปยัง Billing System สำหรับออกบิล
   - ส่งข้อมูลไปยัง Analytics Platform สำหรับวิเคราะห์
   - เปิด API สำหรับลูกค้าดูข้อมูลการใช้ไฟแบบละเอียด

---

## 6. Load Balancing Flow / ขั้นตอนกระจายโหลด

```
┌─────────────────────────┐
│   Monitor Grid Load     │
│   ตรวจสอบโหลดในระบบ      │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   Analyze Load Profile  │
│   วิเคราะห์รูปแบบโหลด     │
└───────────┬─────────────┘
            │
       ┌────┴────┐
       │         │
       ▼         ▼
  ┌────────┐ ┌─────────┐
  │Balance │ │Imbalance│
  │ สมดุล   │ │ ไม่สมดุล  │
  └───┬────┘ └───┬─────┘
      │          │
      │          ▼
      │   ┌─────────────────┐
      │   │  Optimize       │
      │   │  ปรับสมดุลโหลด    │
      │   └───────┬─────────┘
      │           │
      │           ▼
      │   ┌─────────────────┐
      │   │  Execute Switch │
      │   │  สั่งสับสวิตช์     │
      │   └───────┬─────────┘
      │           │
      ▼           ▼
┌─────────────────────────┐
│   Verify & Log          │
│   ตรวจสอบผลและบันทึก      │
└─────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Monitor Grid Load / ตรวจสอบโหลดในระบบ**
   - ตรวจวัดโหลดที่ Substation และ Feeder แบบเรียลไทม์
   - แสดง Loading (%) ของ Transformer แต่ละตัว
   - ตรวจสอบ Voltage Profile ตลอดทั้งสายป้อน
   - ระบุจุดที่มี Loss สูงผิดปกติ

2. **Analyze & Optimize / วิเคราะห์และปรับสมดุล**
   - ใช้ Power Flow Analysis คำนวณโหลดที่เหมาะสม
   - ระบุ Feeder ที่ Overload และ Feeder ที่มี Capacity เหลือ
   - คำนวณ Switching Plan ที่ลด Loss สูงสุด
   - จำลองผลก่อนดำเนินการจริง (What-if Analysis)

3. **Execute & Verify / สั่งสับสวิตช์และตรวจสอบ**
   - ส่งคำสั่ง Open/Close ไปยัง Remote-controlled Switch
   - ตรวจสอบว่าโหลดกระจายตัวตามแผน
   - ยืนยัน Voltage อยู่ในเกณฑ์หลังปรับ
   - บันทึก Switching Event และผลลัพธ์

---

## 7. Renewable Integration Flow / ขั้นตอนเชื่อมต่อพลังงานหมุนเวียน

```
┌─────────────────────────┐
│   DER Registration      │
│   ลงทะเบียนแหล่งผลิตกระจาย │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   Monitor DER Output    │
│   ตรวจสอบกำลังผลิต DER    │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   Grid Impact Analysis  │
│   วิเคราะห์ผลกระทบต่อกริด  │
└───────────┬─────────────┘
            │
       ┌────┴────┐
       │         │
       ▼         ▼
  ┌────────┐ ┌────────┐
  │ Stable │ │Unstable│
  │ เสถียร   │ │ ไม่เสถียร │
  └───┬────┘ └───┬────┘
      │          │
      │          └──► Curtailment / ลดกำลังผลิต
      │
      ▼
┌─────────────────────────┐
│   Dispatch & Settle     │
│   จัดสรรและชำระค่าไฟ      │
└─────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **DER Registration / ลงทะเบียนแหล่งผลิตกระจาย**
   - ลงทะเบียน Solar Rooftop, Wind Farm, Battery Storage
   - ตรวจสอบมาตรฐานอุปกรณ์ (IEEE 1547 / Grid Code)
   - กำหนด Interconnection Agreement และ Feed-in Tariff
   - ติดตั้ง Smart Inverter พร้อมระบบสื่อสาร

2. **Monitor & Analyze Impact / ตรวจสอบและวิเคราะห์ผลกระทบ**
   - ตรวจวัด Active/Reactive Power จาก DER แบบเรียลไทม์
   - วิเคราะห์ Reverse Power Flow ในสายป้อน
   - ตรวจสอบ Voltage Rise ที่ปลายสาย
   - ประเมิน Hosting Capacity ของแต่ละ Feeder

3. **Dispatch & Settle / จัดสรรและชำระค่าไฟ**
   - ส่งคำสั่ง Curtailment เมื่อกริดไม่เสถียร
   - สั่ง Smart Inverter ปรับ Reactive Power (Volt-VAR)
   - คำนวณพลังงานที่รับซื้อตาม Net Metering / Feed-in Tariff
   - ออก Settlement Report ให้ Prosumer รายเดือน

---

## Notes / หมายเหตุ

### Compliance & Standards / มาตรฐานและข้อกำหนด
- มาตรฐาน IEC 61850 สำหรับ Substation Automation
- มาตรฐาน IEC 61968/61970 (CIM) สำหรับ Data Exchange
- IEEE 1547 สำหรับการเชื่อมต่อ Distributed Energy Resources
- มาตรฐาน NERC CIP สำหรับ Cybersecurity ในระบบไฟฟ้า
- ข้อกำหนด Grid Code ของ กฟผ./กฟน./กฟภ.

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ
- SCADA Scan Rate ไม่เกิน 4 วินาที สำหรับ Critical Data
- FLISR Operation Time ไม่เกิน 5 วินาที
- Meter Data Collection ภายใน 4 ชั่วโมงหลังสิ้นวัน (>99%)
- Time-series Database รองรับ Write Throughput สูง (ล้าน data points/วินาที)
- Event Processing Latency ไม่เกิน 100ms สำหรับ Protection Event

### Integration Points / จุดเชื่อมต่อระบบ
- SCADA/EMS สำหรับ Generation and Transmission Monitoring
- DMS (Distribution Management System) สำหรับ Distribution Automation
- OMS (Outage Management System) สำหรับ Outage Management
- MDMS (Meter Data Management System) สำหรับ Meter Data
- DERMS (DER Management System) สำหรับ Renewable Integration
- GIS สำหรับ Network Topology และ Asset Location
- Weather Service สำหรับ Renewable Forecast

### Best Practices / แนวทางปฏิบัติที่ดี
- ใช้ Redundant Communication Path (Primary + Backup) สำหรับ SCADA
- ทำ Cybersecurity Assessment ตาม IEC 62351 ทุก 6 เดือน
- ตั้ง N-1 Contingency Analysis รันอัตโนมัติทุก 5 นาที
- ใช้ Digital Twin สำหรับจำลองสถานการณ์ก่อนสั่งงานจริง
- เก็บ Disturbance Recording (COMTRADE) สำหรับ Post-event Analysis
