# Solar/Renewable Energy System Flow / Flow ระบบพลังงานหมุนเวียน

---

## 1. Panel Monitoring Flow / ขั้นตอนตรวจสอบแผงโซลาร์

```
┌─────────────────────────┐
│   Read Panel Sensors    │
│   อ่านค่าเซ็นเซอร์แผง     │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   Transmit Telemetry    │
│   ส่งข้อมูลเข้าระบบ       │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   Analyze Panel Health  │
│   วิเคราะห์สุขภาพแผง      │
└───────────┬─────────────┘
            │
       ┌────┴────┐
       │         │
       ▼         ▼
  ┌────────┐ ┌────────┐
  │ Normal │ │Degraded│
  │ ปกติ    │ │ เสื่อมสภาพ│
  └───┬────┘ └───┬────┘
      │          │
      │          └──► Create Alert / สร้างแจ้งเตือน
      │
      ▼
┌─────────────────────────┐
│   Update Monitoring     │
│   อัปเดตระบบตรวจสอบ      │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   Store Panel Metrics   │
│   บันทึกข้อมูลแผง         │
└─────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Read Panel Sensors / อ่านค่าเซ็นเซอร์แผง**
   - อ่านค่า Voltage, Current, Power จาก String-level Monitor
   - วัดอุณหภูมิแผง (Module Temperature) ผ่าน Thermal Sensor
   - เก็บข้อมูล Irradiance จาก Pyranometer ที่ติดตั้ง
   - Sampling Rate: ทุก 5 วินาที สำหรับ Inverter, ทุก 1 นาทีสำหรับ String

2. **Transmit & Analyze / ส่งข้อมูลและวิเคราะห์**
   - ส่งข้อมูลผ่าน RS485/Modbus ไปยัง Data Logger
   - Data Logger ส่งต่อไปยัง Cloud Platform ผ่าน 4G/Wi-Fi
   - วิเคราะห์ Performance Ratio (PR) เปรียบเทียบกับค่าคาดการณ์
   - ตรวจจับ Hot Spot, String Mismatch, Soiling ด้วย IV Curve Analysis

3. **Alert & Store / แจ้งเตือนและบันทึก**
   - สร้าง Alert เมื่อ PR ต่ำกว่าเกณฑ์ (เช่น <75%)
   - แจ้งเตือนเมื่อตรวจพบ String ที่มี Output ต่ำผิดปกติ
   - บันทึกข้อมูลลง Time-series Database
   - สร้าง Daily/Monthly Performance Report อัตโนมัติ

---

## 2. Generation Tracking Flow / ขั้นตอนติดตามการผลิตไฟฟ้า

```
┌─────────────────────────┐
│   Measure AC Output     │
│   วัดกำลังไฟฟ้า AC ขาออก  │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   Compare with Forecast │
│   เปรียบเทียบกับค่าพยากรณ์ │
└───────────┬─────────────┘
            │
       ┌────┴────┐
       │         │
       ▼         ▼
  ┌────────┐ ┌────────┐
  │On Track│ │  Below │
  │ ตามเป้า  │ │ ต่ำกว่า  │
  └───┬────┘ └───┬────┘
      │          │
      │          └──► Investigate Cause / ตรวจสอบสาเหตุ
      │
      ▼
┌─────────────────────────┐
│   Calculate Revenue     │
│   คำนวณรายได้            │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   Record Generation     │
│   บันทึกข้อมูลการผลิต     │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   Generate REC/I-REC    │
│   ออกใบรับรองพลังงานสะอาด  │
└─────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Measure AC Output / วัดกำลังไฟฟ้า AC ขาออก**
   - อ่านค่า kWh จาก Revenue Grade Meter (Accuracy Class 0.5)
   - วัดค่า Power Factor, Frequency, THD ที่จุดเชื่อมต่อ
   - บันทึกข้อมูลแยก Grid Export และ Self-consumption
   - เก็บข้อมูล 15-min Interval สำหรับ Settlement

2. **Compare with Forecast / เปรียบเทียบกับค่าพยากรณ์**
   - ใช้ Weather-based Model พยากรณ์ Generation ล่วงหน้า
   - เปรียบเทียบ Actual vs Expected Generation
   - ค่าที่ต่ำกว่า 80% ของ Forecast จะถูก Flag ให้ตรวจสอบ
   - วิเคราะห์สาเหตุ: Cloud Cover / Equipment Fault / Soiling

3. **Calculate Revenue & Issue Certificate / คำนวณรายได้และออกใบรับรอง**
   - คำนวณรายได้จาก Feed-in Tariff หรือ Net Metering
   - คำนวณ Avoided Cost สำหรับ Self-consumption
   - ออก I-REC (International Renewable Energy Certificate) ต่อ MWh
   - สร้าง Monthly Generation Report สำหรับ Stakeholders

---

## 3. Inverter Management Flow / ขั้นตอนจัดการอินเวอร์เตอร์

```
┌─────────────────────────┐
│   Monitor Inverter      │
│   ตรวจสอบอินเวอร์เตอร์     │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   Check Parameters      │
│   ตรวจสอบพารามิเตอร์      │
└───────────┬─────────────┘
            │
       ┌────┴────┐
       │         │
       ▼         ▼
  ┌────────┐ ┌────────┐
  │ Normal │ │  Fault │
  │ ปกติ    │ │ ผิดปกติ │
  └───┬────┘ └───┬────┘
      │          │
      │          ▼
      │   ┌─────────────────┐
      │   │  Fault Diagnosis│
      │   │  วินิจฉัยปัญหา    │
      │   └───────┬─────────┘
      │           │
      │      ┌────┴────┐
      │      │         │
      │      ▼         ▼
      │ ┌────────┐ ┌────────┐
      │ │Auto Fix│ │Manual  │
      │ │ แก้อัตโนมัติ│ │ ต้องช่าง │
      │ └───┬────┘ └───┬────┘
      │     │          │
      │     │          └──► Dispatch Technician / ส่งช่าง
      │     │
      ▼     ▼
┌─────────────────────────┐
│   Resume Operation      │
│   กลับสู่การทำงานปกติ      │
└─────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Monitor Inverter / ตรวจสอบอินเวอร์เตอร์**
   - ตรวจวัด DC Input Voltage/Current จากแต่ละ MPPT
   - วัด AC Output Power, Efficiency, Temperature ภายใน
   - ตรวจสอบ Grid Frequency/Voltage สำหรับ Anti-islanding
   - รับ Status Code และ Error Code จาก Inverter Controller

2. **Fault Diagnosis / วินิจฉัยปัญหา**
   - วิเคราะห์ Error Code เพื่อระบุประเภทปัญหา
   - ปัญหาที่แก้ได้อัตโนมัติ: Grid Transient, Temp Derating, Arc Fault Reset
   - ปัญหาที่ต้องช่าง: Fan Failure, IGBT Fault, Ground Fault
   - บันทึก Fault History สำหรับ Predictive Maintenance

3. **Resume Operation / กลับสู่การทำงานปกติ**
   - Auto Restart หลัง Grid Fault Clear (ตาม Grid Code)
   - ช่างดำเนินการซ่อมและ Reset ด้วยตนเอง
   - ทดสอบการทำงานก่อนปล่อยกลับสู่ระบบ
   - อัปเดต Firmware ถ้ามีเวอร์ชันใหม่ที่แก้ Bug

---

## 4. Grid Feed-in Flow / ขั้นตอนจ่ายไฟเข้ากริด

```
┌─────────────────────────┐
│   Check Grid Status     │
│   ตรวจสอบสถานะกริด       │
└───────────┬─────────────┘
            │
       ┌────┴────┐
       │         │
       ▼         ▼
  ┌────────┐ ┌────────┐
  │Grid OK │ │Grid Out│
  │ กริดปกติ │ │ กริดดับ  │
  └───┬────┘ └───┬────┘
      │          │
      │          └──► Disconnect / ตัดการเชื่อมต่อ (Anti-islanding)
      │
      ▼
┌─────────────────────────┐
│   Synchronize Output    │
│   ซิงค์กำลังผลิตกับกริด    │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   Power Quality Check   │
│   ตรวจสอบคุณภาพไฟฟ้า     │
└───────────┬─────────────┘
            │
       ┌────┴────┐
       │         │
       ▼         ▼
  ┌────────┐ ┌────────┐
  │  Pass  │ │  Fail  │
  │ ผ่านเกณฑ์ │ │ ไม่ผ่าน  │
  └───┬────┘ └───┬────┘
      │          │
      │          └──► Reduce Output / ลดกำลังผลิต
      │
      ▼
┌─────────────────────────┐
│   Meter & Record        │
│   วัดและบันทึกหน่วย       │
└─────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Check Grid Status / ตรวจสอบสถานะกริด**
   - ตรวจวัด Grid Voltage และ Frequency แบบต่อเนื่อง
   - กรณี Grid Loss ระบบ Anti-islanding ตัดการเชื่อมต่อภายใน 2 วินาที
   - ตรวจสอบคำสั่งจาก Utility (Curtailment Signal)
   - ยืนยันสถานะ Protection Relay ก่อนจ่ายไฟ

2. **Synchronize & Quality Check / ซิงค์และตรวจคุณภาพ**
   - Smart Inverter ซิงค์ Phase, Frequency, Voltage กับกริด
   - ควบคุม Ramp Rate ตามข้อกำหนด (เช่น ไม่เกิน 10%/นาที)
   - ตรวจสอบ THD (Total Harmonic Distortion) ไม่เกิน 5%
   - ปรับ Power Factor ตามคำสั่งจาก Utility (Volt-VAR / Volt-Watt)

3. **Meter & Record / วัดและบันทึกหน่วย**
   - บันทึก kWh Export/Import ผ่าน Bidirectional Meter
   - แยกข้อมูล Self-consumption vs Grid Export
   - คำนวณ Net Metering Balance รายเดือน
   - ส่งข้อมูลไปยัง Utility สำหรับ Settlement

---

## 5. Battery Storage Management Flow / ขั้นตอนจัดการแบตเตอรี่

```
┌─────────────────────────┐
│   Monitor Battery State │
│   ตรวจสอบสถานะแบตเตอรี่    │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   Evaluate SOC/SOH      │
│   ประเมิน SOC และ SOH    │
└───────────┬─────────────┘
            │
       ┌────┴────┐
       │         │
       ▼         ▼
  ┌────────┐ ┌────────┐
  │Healthy │ │Warning │
  │ สมบูรณ์  │ │ เตือน   │
  └───┬────┘ └───┬────┘
      │          │
      │          └──► Limit Charge/Discharge / จำกัดชาร์จ-จ่าย
      │
      ▼
┌─────────────────────────┐
│   Execute Charge/       │
│   Discharge Strategy    │
│   ดำเนินกลยุทธ์ชาร์จ/จ่าย  │
└───────────┬─────────────┘
            │
       ┌────┴─────────┐
       │              │
       ▼              ▼
  ┌─────────┐  ┌──────────┐
  │ Charge  │  │Discharge │
  │ ชาร์จ    │  │ จ่ายไฟ    │
  └────┬────┘  └────┬─────┘
       │            │
       ▼            ▼
┌─────────────────────────┐
│   Update BMS Log        │
│   อัปเดตบันทึก BMS       │
└─────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Monitor Battery State / ตรวจสอบสถานะแบตเตอรี่**
   - BMS อ่านค่า Cell Voltage, Current, Temperature ทุก Cell
   - คำนวณ State of Charge (SOC) แบบเรียลไทม์
   - ประเมิน State of Health (SOH) จาก Cycle Count และ Capacity Fade
   - ตรวจจับ Cell Imbalance และ Thermal Runaway Risk

2. **Evaluate & Limit / ประเมินและจำกัด**
   - กรณี SOH < 80% แจ้งเตือนให้วางแผนเปลี่ยนแบตเตอรี่
   - จำกัด Charge/Discharge Rate เมื่ออุณหภูมิสูงเกินเกณฑ์
   - ป้องกัน Deep Discharge (SOC < 10%) และ Overcharge (SOC > 95%)
   - Cell Balancing อัตโนมัติเพื่อยืดอายุการใช้งาน

3. **Execute Strategy / ดำเนินกลยุทธ์ชาร์จ/จ่าย**
   - **Self-consumption:** ชาร์จตอนกลางวัน จ่ายตอนกลางคืน
   - **Peak Shaving:** จ่ายไฟช่วง On-Peak เพื่อลดค่า Demand
   - **Arbitrage:** ชาร์จตอนค่าไฟถูก จ่ายตอนค่าไฟแพง
   - บันทึก Cycle Count, Energy Throughput, Round-trip Efficiency

---

## 6. Performance Analytics Flow / ขั้นตอนวิเคราะห์ประสิทธิภาพ

```
┌─────────────────────────┐
│   Collect Plant Data    │
│   รวบรวมข้อมูลโรงไฟฟ้า    │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   Calculate KPIs        │
│   คำนวณ KPI              │
└───────────┬─────────────┘
            │
       ┌────┴────┐
       │         │
       ▼         ▼
  ┌────────┐ ┌────────┐
  │  Meet  │ │  Miss  │
  │ บรรลุเป้า │ │ ต่ำกว่า  │
  └───┬────┘ └───┬────┘
      │          │
      │          └──► Root Cause Analysis / วิเคราะห์สาเหตุ
      │
      ▼
┌─────────────────────────┐
│   Generate Reports      │
│   สร้างรายงาน            │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   Financial Analysis    │
│   วิเคราะห์ผลตอบแทน      │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   Optimize Strategy     │
│   ปรับกลยุทธ์การผลิต      │
└─────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Collect Data & Calculate KPIs / รวบรวมข้อมูลและคำนวณ KPI**
   - รวม Generation Data, Weather Data, Meter Data
   - คำนวณ Performance Ratio (PR) = Actual / Expected × 100%
   - คำนวณ Capacity Factor = Actual Generation / (Capacity × Hours)
   - คำนวณ Specific Yield (kWh/kWp) รายวัน/เดือน/ปี

2. **Evaluate & Analyze / ประเมินและวิเคราะห์**
   - เปรียบเทียบ PR กับเป้าหมายสัญญา (เช่น PR > 80%)
   - วิเคราะห์ Loss Breakdown: Soiling / Shading / Clipping / Downtime
   - ใช้ ML ตรวจจับ Degradation Trend ของแผง
   - ระบุ Underperforming String หรือ Inverter

3. **Generate Reports & Optimize / สร้างรายงานและปรับกลยุทธ์**
   - สร้าง Monthly Performance Report ตามมาตรฐาน IEC 61724
   - คำนวณ ROI, IRR, Payback Period
   - วิเคราะห์ LCOE (Levelized Cost of Energy)
   - เสนอแผนปรับปรุง: ล้างแผง / เปลี่ยน Inverter / เพิ่ม Tracker

---

## 7. Maintenance Scheduling Flow / ขั้นตอนวางแผนบำรุงรักษา

```
┌─────────────────────────┐
│   Assess Equipment      │
│   ประเมินสภาพอุปกรณ์      │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   Determine Maint. Type │
│   กำหนดประเภทการบำรุงรักษา │
└───────────┬─────────────┘
            │
       ┌────┴─────────┐
       │              │
       ▼              ▼
  ┌─────────┐  ┌──────────┐
  │Preventive│  │Corrective│
  │ เชิงป้องกัน │  │ เชิงแก้ไข  │
  └────┬────┘  └────┬─────┘
       │            │
       ▼            ▼
┌─────────────────────────┐
│   Schedule Work Order   │
│   จัดตาราง Work Order    │
└───────────┬─────────────┘
            │
       ┌────┴────┐
       │         │
       ▼         ▼
  ┌────────┐ ┌────────┐
  │  Done  │ │Pending │
  │ เสร็จสิ้น │ │ รอดำเนินการ│
  └───┬────┘ └───┬────┘
      │          │
      │          └──► Reschedule / จัดตารางใหม่
      │
      ▼
┌─────────────────────────┐
│   Update Asset Record   │
│   อัปเดตประวัติอุปกรณ์     │
└─────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Assess Equipment / ประเมินสภาพอุปกรณ์**
   - ตรวจสอบ Runtime Hours ของ Inverter และอุปกรณ์สำคัญ
   - วิเคราะห์ข้อมูลจาก Monitoring เพื่อตรวจจับ Degradation
   - ใช้ Drone + Thermal Camera ตรวจ Hot Spot บนแผง
   - ประเมิน IV Curve เพื่อระบุ Module ที่เสื่อมสภาพ

2. **Determine & Schedule / กำหนดประเภทและจัดตาราง**
   - **Preventive:** ล้างแผง (ทุก 3-6 เดือน), ตรวจสาย (รายปี), Torque Check
   - **Corrective:** เปลี่ยน Inverter Fan, ซ่อม String Cable, เปลี่ยน Module
   - จัดตารางให้กระทบการผลิตน้อยสุด (ช่วง Low Irradiance)
   - สร้าง Work Order พร้อม Parts List และ SOP

3. **Execute & Record / ดำเนินการและบันทึก**
   - ช่างดำเนินการตาม Work Order และถ่ายรูปก่อน/หลัง
   - ทดสอบการทำงานหลังซ่อม (Commissioning Test)
   - อัปเดตประวัติบำรุงรักษาในระบบ CMMS
   - คำนวณ Availability หลังบำรุงรักษา

---

## Notes / หมายเหตุ

### Compliance & Standards / มาตรฐานและข้อกำหนด
- มาตรฐาน IEC 61724 สำหรับ PV System Performance Monitoring
- มาตรฐาน IEC 62446 สำหรับ PV System Testing & Documentation
- มาตรฐาน IEC 62109 สำหรับ Inverter Safety
- ข้อกำหนด IEEE 1547 สำหรับ Grid Interconnection
- มาตรฐาน I-REC Standard สำหรับ Renewable Energy Certificates
- ระเบียบ กกพ. สำหรับ Solar Rooftop และ Net Metering

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ
- Data Logger Buffer อย่างน้อย 72 ชั่วโมง กรณี Communication Loss
- Cloud Platform รองรับ 10,000+ Sites พร้อมกัน
- Dashboard Refresh Rate ไม่เกิน 30 วินาที
- Historical Data Retention: Raw 2 ปี, Aggregated 25 ปี (อายุโครงการ)
- Battery BMS Scan Rate ไม่เกิน 1 วินาที ต่อ Cell

### Integration Points / จุดเชื่อมต่อระบบ
- Weather API สำหรับ Irradiance Forecast (Solcast/SolarAnywhere)
- Utility SCADA/DERMS สำหรับ Grid Interconnection Control
- CMMS (Computerized Maintenance Management System) สำหรับ Work Order
- Financial System สำหรับ Revenue Tracking และ ROI Calculation
- I-REC Registry สำหรับ Renewable Energy Certificate Issuance
- ERP System สำหรับ Spare Parts Inventory Management

### Best Practices / แนวทางปฏิบัติที่ดี
- ตั้ง Performance Ratio Guarantee ในสัญญา O&M (เช่น PR ≥ 80%)
- ทำ Thermographic Inspection อย่างน้อยปีละ 2 ครั้ง
- เก็บ As-built Drawing และ String Configuration ให้เป็นปัจจุบัน
- ใช้ Predictive Maintenance จาก ML Model แทนการซ่อมเมื่อเสีย
- ทำ Annual Degradation Assessment เปรียบเทียบกับ Warranty Curve
- ตั้ง Automated Alert สำหรับ Inverter Clipping เพื่อวางแผน Expansion
