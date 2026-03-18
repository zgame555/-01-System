# MES (Manufacturing Execution System) Flow / Flow ระบบ MES

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ MES ครอบคลุมกระบวนการสำคัญตั้งแต่ Work Order, Scheduling, Material Tracking, Machine Monitoring, Quality Inspection, OEE, Production Report และ Traceability

---

## 🔄 Core Flows / Flow หลัก

### 1. Work Order Flow / Flow ใบสั่งผลิต

```
┌─────────────────┐
│  ERP Creates    │
│  Production     │
│  Order          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  MES Receives   │
│  Work Order     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate BOM   │
│  & Routing      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign to      │
│  Work Center    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Release to     │
│  Shop Floor     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Operator       │
│  Starts Work    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Report         │
│  Completion     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **ERP Order / คำสั่งจาก ERP**
   - รับ Production Order จาก ERP
   - ระบุ Product, Quantity, Due Date
   - ระบุ Priority Level

2. **Receive Work Order / รับใบสั่งผลิต**
   - แปลง Production Order เป็น Work Order
   - แตกเป็น Operations ตาม Routing
   - กำหนด Sequence

3. **Validate BOM / ตรวจสอบ BOM**
   - ตรวจ Bill of Materials ครบ
   - ตรวจวัตถุดิบมีในสต็อก
   - ตรวจ Routing ถูกต้อง

4. **Assign Work Center / มอบหมายสายการผลิต**
   - เลือก Work Center ที่เหมาะสม
   - ตรวจสอบ Machine Availability
   - ตรวจสอบ Tooling พร้อม

5. **Release / ปล่อยงาน**
   - ปล่อย Work Order ไปยัง Shop Floor
   - พิมพ์ Traveler/Job Sheet
   - แจ้ง Operator

6. **Start & Complete / เริ่มและเสร็จ**
   - Operator สแกน Barcode เริ่มงาน
   - บันทึก Start/Stop Time
   - รายงาน Quantity Produced

---

### 2. Scheduling Flow / Flow การจัดตารางการผลิต

```
┌─────────────────┐
│  Collect Work   │
│  Orders         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Resource │
│  Availability   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply          │
│  Scheduling     │
│  Algorithm      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Gantt Chart    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Optimize &     │
│  Balance Load   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Dispatch to    │
│  Shop Floor     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Collect Orders / รวม Work Orders**
   - รวม Work Orders ทั้งหมดที่รอ
   - จัดลำดับตาม Priority & Due Date
   - ตรวจสอบ Dependencies

2. **Check Resources / ตรวจทรัพยากร**
   - Machine Availability & Capacity
   - Operator Availability (กะ/ทักษะ)
   - Material Availability

3. **Scheduling Algorithm / อัลกอริทึม**
   - Forward Scheduling: เริ่มจากวันนี้
   - Backward Scheduling: ย้อนจาก Due Date
   - Finite Capacity: ไม่เกิน Machine Capacity

4. **Gantt Chart / แผนภูมิ Gantt**
   - แสดง Timeline ต่อ Work Center
   - แสดง Conflicts/Bottlenecks
   - Drag & Drop เพื่อปรับ

5. **Optimize / ปรับปรุง**
   - ลด Changeover Time
   - Balance Load ระหว่าง Work Center
   - ลด Idle Time

6. **Dispatch / ส่งงาน**
   - ส่ง Schedule ไปยัง Shop Floor
   - อัปเดต Operator Dashboard
   - แจ้งเตือนเมื่อถึงเวลาเริ่มงาน

---

### 3. Material Tracking Flow / Flow การติดตามวัตถุดิบ

```
┌─────────────────┐
│  Material       │
│  Issue Request  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Pick from      │
│  Warehouse      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Scan & Verify  │
│  (Barcode/RFID) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Deliver to     │
│  Work Center    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Consume &      │
│  Track Usage    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Scrap &        │
│  Return Record  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Issue Request / ขอเบิกวัตถุดิบ**
   - Auto-generate จาก BOM × Quantity
   - Manual Request สำหรับ Extra Materials
   - ตรวจสอบ Stock Availability

2. **Pick / หยิบจากคลัง**
   - Generate Pick List
   - FIFO / FEFO (First Expire First Out)
   - บันทึก Lot/Batch Number

3. **Scan & Verify / สแกนตรวจสอบ**
   - สแกน Barcode/QR Code
   - ตรวจสอบ Part Number ถูกต้อง
   - ตรวจสอบ Lot/Batch ถูกต้อง

4. **Deliver / ส่งไปยังสายผลิต**
   - ขนส่งไปยัง Work Center
   - อัปเดต WIP (Work-in-Process) Inventory
   - บันทึก Transfer Transaction

5. **Consume / ใช้วัตถุดิบ**
   - Backflush: หักอัตโนมัติเมื่อ Report Production
   - Manual: Operator บันทึกการใช้
   - Track Actual vs Standard Usage

6. **Scrap & Return / ของเสียและคืนคลัง**
   - บันทึก Scrap Quantity + Reason
   - คืนวัตถุดิบเหลือกลับคลัง
   - อัปเดต Material Balance

---

### 4. Machine Monitoring Flow / Flow การตรวจสอบเครื่องจักร

```
┌─────────────────┐
│  IoT Sensors    │
│  Data Collection│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Real-time      │
│  Dashboard      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Machine State  │
│  Tracking       │
│  (Run/Idle/Down)│
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Running│ │Downtime  │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Log Reason & Alert
   ▼
┌─────────────────┐
│  Performance    │
│  Metrics        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Maintenance    │
│  Alert          │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Data Collection / เก็บข้อมูลเซ็นเซอร์**
   - อุณหภูมิ, แรงสั่นสะเทือน, ความดัน
   - Cycle Count, Speed (RPM)
   - Power Consumption

2. **Dashboard / แดชบอร์ด**
   - แสดง Machine Status แบบ Real-time
   - สีเขียว=Running, เหลือง=Idle, แดง=Down
   - Live Production Count

3. **State Tracking / ติดตามสถานะ**
   - Running: เครื่องทำงานปกติ
   - Idle: เครื่องว่าง (รอวัตถุดิบ, เปลี่ยนงาน)
   - Down: เครื่องเสีย (Planned/Unplanned)

4. **Downtime Logging / บันทึก Downtime**
   - บันทึก Start/End Time
   - ระบุ Reason Code (เครื่องเสีย, เปลี่ยน Mold)
   - จำแนก Planned vs Unplanned

5. **Performance Metrics / ตัวชี้วัด**
   - Cycle Time vs Standard
   - Output Rate
   - Reject Rate

6. **Maintenance Alert / แจ้งเตือนซ่อมบำรุง**
   - Alert เมื่อค่าเซ็นเซอร์ผิดปกติ
   - Preventive Maintenance Reminder
   - สร้าง Maintenance Work Order

---

### 5. Quality Inspection Flow / Flow การตรวจคุณภาพ

```
┌─────────────────┐
│  Trigger QC     │
│  Point          │
└────────┬────────┘
         │
    ┌────┴─────────┬────────────┐
    │              │            │
    ▼              ▼            ▼
┌──────┐   ┌──────────┐  ┌──────────┐
│IQC   │   │IPQC      │  │OQC      │
│(Incom│   │(In-Proc) │  │(Outgoing)│
│ing)  │   │          │  │         │
└──┬───┘   └──┬───────┘  └──┬───────┘
   │          │             │
   └────┬─────┴─────────────┘
        │
        ▼
┌─────────────────┐
│  Perform        │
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
   │         └──► NCR + Disposition
   ▼
┌─────────────────┐
│  Record Results │
│  & Release      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **QC Trigger / จุดตรวจ QC**
   - IQC: วัตถุดิบเข้า
   - IPQC: ระหว่างการผลิต (ทุก X ชิ้น)
   - OQC: สินค้าสำเร็จรูปก่อนส่ง

2. **Inspection / ตรวจสอบ**
   - Visual Inspection
   - Dimension Measurement (CMM, Gauge)
   - Functional Testing
   - Sampling Plan (AQL)

3. **Record / บันทึกผล**
   - บันทึก Measurement Data
   - เปรียบเทียบกับ Specification
   - SPC (Statistical Process Control) Charts

4. **Pass / ผ่าน**
   - Release สินค้า/วัตถุดิบ
   - อัปเดต Status = Passed

5. **Fail / ไม่ผ่าน**
   - สร้าง NCR (Non-Conformance Report)
   - Disposition: Rework, Use-as-is, Scrap, Return
   - Quarantine สินค้าไม่ผ่าน

6. **SPC / ควบคุมกระบวนการ**
   - Control Chart (X-bar, R, P)
   - Cpk/Ppk Calculation
   - Alert เมื่อ Out of Control

---

### 6. OEE (Overall Equipment Effectiveness) Flow / Flow การวัด OEE

```
┌─────────────────┐
│  Collect        │
│  Production Data│
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────┐
│  OEE Calculation                    │
│                                     │
│  ┌──────────┐                       │
│  │Availability│                     │
│  │Run Time/   │                     │
│  │Plan Time   │                     │
│  └──────────┘                       │
│       ×                             │
│  ┌──────────┐                       │
│  │Performance│                      │
│  │Actual/    │                      │
│  │Ideal Rate │                      │
│  └──────────┘                       │
│       ×                             │
│  ┌──────────┐                       │
│  │Quality    │                      │
│  │Good Parts/│                      │
│  │Total Parts│                      │
│  └──────────┘                       │
│       =                             │
│  ┌──────────┐                       │
│  │OEE %     │                       │
│  └──────────┘                       │
└─────────────────────────────────────┘
         │
         ▼
┌─────────────────┐
│  Dashboard &    │
│  Trend Analysis │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Identify       │
│  Losses &       │
│  Improvement    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Collect Data / เก็บข้อมูล**
   - Planned Production Time
   - Actual Run Time
   - Ideal Cycle Time vs Actual
   - Good Parts vs Total Parts

2. **Availability / ความพร้อมใช้**
   - (Planned Time - Downtime) / Planned Time
   - ลด: เครื่องเสีย, เปลี่ยน Setup, ขาดวัตถุดิบ

3. **Performance / ประสิทธิภาพ**
   - (Actual Output × Ideal Cycle Time) / Run Time
   - ลด: ความเร็วต่ำ, หยุดสั้นๆ

4. **Quality / คุณภาพ**
   - Good Parts / Total Parts
   - ลด: ของเสีย, Rework

5. **OEE Dashboard / แดชบอร์ด**
   - World Class OEE: 85%
   - แสดงแยก Availability, Performance, Quality
   - Trend Over Time (Day, Week, Month)

6. **Improvement / ปรับปรุง**
   - Pareto Analysis: Top Loss Reasons
   - Six Big Losses Analysis
   - Action Plan สำหรับแต่ละ Loss

---

### 7. Production Report Flow / Flow รายงานการผลิต

```
┌─────────────────┐
│  Shift End      │
│  Trigger        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Collect Shift  │
│  Data           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Shift Report   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Daily Roll-up  │
│  Report         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send to ERP    │
│  (Sync Back)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Management     │
│  Dashboard      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Shift End / สิ้นสุดกะ**
   - Auto-trigger เมื่อจบกะ
   - Supervisor ยืนยันข้อมูล

2. **Collect Data / รวบรวมข้อมูล**
   - Quantity Produced (Good + Reject)
   - Machine Hours (Run, Idle, Down)
   - Material Consumed
   - Labor Hours

3. **Shift Report / รายงานกะ**
   - Production vs Plan
   - Downtime Summary
   - Quality Summary (Reject %)
   - Safety Incidents

4. **Daily Report / รายงานรายวัน**
   - รวมทุกกะ
   - OEE per Machine / Line
   - WIP Status

5. **Sync to ERP / ส่งกลับ ERP**
   - รายงาน Production Quantity
   - Material Consumption
   - Labor Hours
   - Scrap/Waste

6. **Management Dashboard / แดชบอร์ดผู้บริหาร**
   - Plant-wide KPIs
   - Production vs Plan %
   - Quality Trend
   - Cost per Unit

---

### 8. Traceability Flow / Flow การตรวจสอบย้อนกลับ

```
┌─────────────────┐
│  Product Serial │
│  / Lot Number   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Trace Forward  │
│  (Where did     │
│   it go?)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Trace Backward │
│  (What was it   │
│   made from?)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Genealogy Tree │
│  (Full History) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Recall         │
│  Management     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Compliance     │
│  Report         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Serial/Lot Number / หมายเลข**
   - ทุกสินค้ามี Unique Identifier
   - Lot-based: วัตถุดิบ, สินค้ากึ่งสำเร็จ
   - Serial-based: สินค้าสำเร็จรูป

2. **Trace Forward / ตรวจสอบไปข้างหน้า**
   - สินค้าถูกส่งไปไหน?
   - ลูกค้าไหนได้รับ?
   - อยู่ใน Inventory ไหน?

3. **Trace Backward / ตรวจสอบย้อนหลัง**
   - ผลิตจากวัตถุดิบ Lot ไหน?
   - ผลิตด้วยเครื่องไหน?
   - Operator ใครเป็นคนทำ?

4. **Genealogy / ประวัติ**
   - แสดง Full Production History
   - Materials Used + Lot Numbers
   - Process Parameters
   - QC Results

5. **Recall / เรียกคืนสินค้า**
   - ระบุ Lot ที่ได้รับผลกระทบ
   - ค้นหาสินค้าที่ส่งแล้ว
   - แจ้ง Distributors/Customers

6. **Compliance / การปฏิบัติตามกฎ**
   - FDA / GMP Compliance Report
   - Audit Trail Report
   - Electronic Batch Record (EBR)

---

## 📝 Notes / หมายเหตุ

### Error Handling / การจัดการข้อผิดพลาด

- Machine Down: Auto-reschedule Work Orders
- Material Shortage: Alert Procurement
- Quality Failure: Auto-hold + NCR
- Data Collection Failure: Offline Mode + Auto-sync

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- Real-time Data Collection (< 1 sec latency)
- Edge Computing สำหรับ IoT Data Processing
- Batch Sync กับ ERP (ทุก 5-15 นาที)
- Time-series DB สำหรับ Sensor Data

### Security Considerations / ข้อควรพิจารณาด้านความปลอดภัย

- Audit Trail (21 CFR Part 11 Compliance)
- Electronic Signature สำหรับ Critical Operations
- Role-based Access (Operator, Supervisor, QA, Manager)
- Network Segmentation (OT/IT)

### Integration Points / จุดเชื่อมต่อ

- ERP: SAP, Oracle (Production Order, Material, BOM)
- SCADA/PLC: Machine Data Collection
- QMS: Quality Management System
- WMS: Warehouse Management
- CMMS: Maintenance Management

---

**Last Updated:** February 24, 2026
