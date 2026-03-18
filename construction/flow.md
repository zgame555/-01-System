# Construction Management System Flow / Flow ระบบบริหารจัดการก่อสร้าง

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบบริหารจัดการก่อสร้าง ครอบคลุมกระบวนการวางแผนโครงการ พิมพ์เขียว/BIM ตารางงาน การประมาณราคา การจัดซื้อวัสดุ การตรวจสอบ ความปลอดภัย และรายงานความคืบหน้า

> **หมายเหตุ:** ระบบต้องรองรับโครงการหลายโครงการพร้อมกัน ติดตามงบประมาณแบบ Real-time และปฏิบัติตามมาตรฐานความปลอดภัยอาชีวอนามัย (OSHA/กฎหมายไทย)

---

## 🔄 Core Flows / Flow หลัก

### 1. Project Planning Flow / Flow การวางแผนโครงการ

```
┌─────────────────┐
│  New Project    │
│  Request        │
│  - Client Brief │
│  - Budget       │
│  - Timeline     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Feasibility    │
│  Study          │
│  - Site Survey  │
│  - Soil Test    │
│  - Legal Check  │
│  - Budget Est.  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Viable│  │Not   │
│      │  │Viable│
└──┬───┘  └──┬───┘
   │         └──► Report to Client
   ▼
┌─────────────────┐
│  Create Project │
│  - Project ID   │
│  - Phases       │
│  - Milestones   │
│  - Team Assign  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define Scope   │
│  - WBS (Work    │
│    Breakdown)   │
│  - Deliverables │
│  - Dependencies │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Risk           │
│  Assessment     │
│  - Identify     │
│  - Probability  │
│  - Mitigation   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Client         │
│  Approval       │
│  & Contract     │
│  Signing        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **New Project Request / คำขอโครงการใหม่**
   - รับ Brief จากลูกค้า (ประเภทอาคาร, งบ, กำหนดส่ง)
   - ประเมินเบื้องต้นว่ารับงานได้หรือไม่
   - นัดประชุม Kickoff

2. **Feasibility Study / ศึกษาความเป็นไปได้**
   - สำรวจสถานที่ (Site Survey)
   - ทดสอบดิน (Soil Investigation)
   - ตรวจสอบกฎหมาย (ข้อบัญญัติ, EIA)
   - ประมาณงบประมาณเบื้องต้น

3. **Create Project / สร้างโครงการ**
   - กำหนด Project ID และทีมงาน
   - แบ่ง Phase (Design, Foundation, Structure, Finishing)
   - ตั้ง Milestone หลัก

4. **Define Scope / กำหนดขอบเขต**
   - สร้าง WBS (Work Breakdown Structure)
   - ระบุ Deliverables แต่ละ Phase
   - กำหนด Dependencies ระหว่างงาน

5. **Risk Assessment / ประเมินความเสี่ยง**
   - ระบุความเสี่ยง (สภาพอากาศ, วัสดุขาด, แรงงาน)
   - ประเมินความน่าจะเป็นและผลกระทบ
   - วางแผน Mitigation

6. **Client Approval / ลูกค้าอนุมัติ**
   - นำเสนอแผนให้ลูกค้า
   - เจรจาและปรับแก้
   - ลงนามสัญญา

---

### 2. Blueprint & BIM Flow / Flow พิมพ์เขียวและ BIM

```
┌─────────────────┐
│  Architect      │
│  Creates Design │
│  - Concept      │
│  - Schematic    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create BIM     │
│  Model          │
│  - 3D Structure │
│  - MEP Systems  │
│  - Landscape    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Clash          │
│  Detection      │
│  (Auto-check    │
│   conflicts)    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│No    │  │Clashes   │
│Clash │  │Found     │
└──┬───┘  └────┬─────┘
   │           └──► Resolve & Re-check
   ▼
┌─────────────────┐
│  Generate       │
│  Drawings       │
│  - Floor Plans  │
│  - Sections     │
│  - Details      │
│  - BOQ          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review Cycle   │
│  - Client       │
│  - Engineer     │
│  - Authority    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Approve│ │Revise│
└──┬───┘  └──┬───┘
   │         └──► Update BIM & Drawings
   ▼
┌─────────────────┐
│  Issue for      │
│  Construction   │
│  (IFC)          │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Design / สร้างแบบ**
   - สถาปนิกออกแบบ Concept → Schematic → Detail
   - วิศวกรออกแบบโครงสร้าง/ระบบ
   - ประสานงานระหว่างสาขา

2. **Create BIM Model / สร้างโมเดล BIM**
   - สร้างโมเดล 3D (Revit, ArchiCAD)
   - รวมระบบ MEP (Mechanical, Electrical, Plumbing)
   - เพิ่ม Landscape และงานภายนอก

3. **Clash Detection / ตรวจจับการชน**
   - ตรวจอัตโนมัติว่าท่อ/สาย/โครงสร้างชนกันหรือไม่
   - รายงาน Clash พร้อมตำแหน่ง
   - แก้ไขแล้วตรวจซ้ำ

4. **Generate Drawings / สร้างแบบก่อสร้าง**
   - แปลง BIM เป็น 2D Drawings
   - สร้าง BOQ (Bill of Quantities)
   - กำหนด Version Control

5. **Review Cycle / วงจรตรวจสอบ**
   - ลูกค้าตรวจ Functional Design
   - วิศวกรตรวจ Structural Integrity
   - หน่วยงานรัฐตรวจ Building Code

6. **Issue for Construction / ส่งแบบก่อสร้าง**
   - ออกแบบ IFC (Issued for Construction)
   - แจกจ่ายให้ผู้รับเหมาทุกฝ่าย
   - บันทึก As-Built Changes ระหว่างก่อสร้าง

---

### 3. Schedule Management Flow / Flow การจัดการตารางงาน

```
┌─────────────────┐
│  Create Master  │
│  Schedule       │
│  (Gantt Chart)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define Tasks   │
│  - Duration     │
│  - Resources    │
│  - Dependencies │
│  - Critical Path│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign         │
│  Subcontractors │
│  & Workers      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Daily Progress │
│  Update         │
│  - % Complete   │
│  - Issues       │
│  - Photos       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Compare Plan   │
│  vs Actual      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│On    │  │Delayed   │
│Track │  └────┬─────┘
└──────┘       │
               ▼
         ┌──────────┐
         │Re-schedule│
         │& Mitigate│
         │- Crashing│
         │- Fast    │
         │  Tracking│
         └──────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Master Schedule / สร้างตารางงานหลัก**
   - สร้าง Gantt Chart จาก WBS
   - กำหนด Critical Path
   - ใช้ CPM (Critical Path Method) / PERT

2. **Define Tasks / กำหนดงาน**
   - ระยะเวลาแต่ละงาน
   - ทรัพยากรที่ต้องใช้ (คน, เครื่องจักร)
   - Dependencies (FS, FF, SS, SF)
   - Buffer / Float Time

3. **Assign Resources / มอบหมายทรัพยากร**
   - มอบหมายผู้รับเหมาช่วง/คนงาน
   - ตรวจสอบ Resource Availability
   - จัด Resource Leveling

4. **Daily Progress / อัปเดตรายวัน**
   - รายงาน % สำเร็จต่อ Task
   - แจ้งปัญหา/อุปสรรค
   - ถ่ายรูป Progress Photos

5. **Compare Plan vs Actual / เปรียบเทียบแผน**
   - Earned Value Analysis (EV, PV, AC)
   - SPI (Schedule Performance Index)
   - CPI (Cost Performance Index)

6. **Delay Mitigation / แก้ไขความล่าช้า**
   - Crashing: เพิ่มทรัพยากรเพื่อเร่งงาน
   - Fast Tracking: ทำงานคู่ขนาน
   - Re-schedule: ปรับตารางใหม่

---

### 4. Cost Estimation & Budget Flow / Flow การประมาณราคาและงบประมาณ

```
┌─────────────────┐
│  Quantity        │
│  Takeoff from   │
│  BIM / Drawings │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Unit Price     │
│  Database       │
│  - Material     │
│  - Labor        │
│  - Equipment    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Estimates      │
│  - Direct Cost  │
│  - Indirect Cost│
│  - Overhead     │
│  - Contingency  │
│  - Profit       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Budget  │
│  Baseline       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Track Actual   │
│  Costs          │
│  (Real-time)    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Within│  │Over      │
│Budget│  │Budget    │
└──────┘  └────┬─────┘
               │
               ▼
         ┌──────────┐
         │Alert PM  │
         │& Request │
         │Change    │
         │Order     │
         └──────────┘
```

**ขั้นตอนการทำงาน:**

1. **Quantity Takeoff / ถอดปริมาณ**
   - ดึงปริมาณวัสดุจาก BIM Model อัตโนมัติ
   - ตรวจสอบกับ BOQ
   - จัดหมวดหมู่ตามประเภทงาน

2. **Unit Price Database / ฐานราคาต่อหน่วย**
   - ราคาวัสดุ (ปรับตามตลาด)
   - ค่าแรง (ตามมาตรฐาน/ท้องถิ่น)
   - ค่าเครื่องจักร

3. **Calculate Estimates / คำนวณประมาณราคา**
   - Direct Cost: วัสดุ + แรงงาน + เครื่องจักร
   - Indirect Cost: สำนักงาน, ค่าน้ำไฟ, ประกัน
   - Overhead + Contingency (5-15%)
   - Profit Margin

4. **Budget Baseline / งบประมาณตั้งต้น**
   - อนุมัติงบประมาณรวม
   - แบ่งงบตาม Phase/Task
   - ตั้ง S-Curve (แผนการเบิกจ่าย)

5. **Track Costs / ติดตามค่าใช้จ่ายจริง**
   - บันทึกค่าใช้จ่ายจริงแบบ Real-time
   - เปรียบเทียบกับ Budget
   - คำนวณ Variance

6. **Over Budget Alert / แจ้งเตือนเกินงบ**
   - แจ้ง PM ทันทีเมื่อเกินเกณฑ์ (เช่น > 10%)
   - สร้าง Change Order Request
   - อนุมัติงบเพิ่มหรือปรับ Scope

---

### 5. Material Procurement Flow / Flow การจัดซื้อวัสดุ

```
┌─────────────────┐
│  Material       │
│  Requisition    │
│  from Site      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check          │
│  Inventory      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│In    │  │Need to   │
│Stock │  │Purchase  │
└──┬───┘  └────┬─────┘
   │           │
   │           ▼
   │     ┌──────────┐
   │     │Request   │
   │     │Quotations│
   │     │(RFQ) x3  │
   │     └────┬─────┘
   │          │
   │          ▼
   │     ┌──────────┐
   │     │Compare & │
   │     │Select    │
   │     │Vendor    │
   │     └────┬─────┘
   │          │
   │          ▼
   │     ┌──────────┐
   │     │Purchase  │
   │     │Order (PO)│
   │     └────┬─────┘
   │          │
   │          ▼
   │     ┌──────────┐
   │     │Delivery &│
   │     │Inspection│
   │     └────┬─────┘
   │     ┌────┴────┐
   │     │         │
   │     ▼         ▼
   │  ┌──────┐ ┌──────┐
   │  │Accept│ │Reject│
   │  └──┬───┘ └──┬───┘
   │     │        └──► Return to Vendor
   │     │
   └─────┘
         │
         ▼
┌─────────────────┐
│  Update         │
│  Inventory &    │
│  Issue to Site  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Material Requisition / ใบเบิกวัสดุ**
   - หน้างานส่งใบเบิกวัสดุที่ต้องการ
   - ระบุปริมาณ, Specification, วันที่ต้องการ
   - อนุมัติโดย Site Engineer

2. **Check Inventory / ตรวจสอบคลัง**
   - ตรวจว่ามีในคลังหรือไม่
   - ถ้ามี: เบิกจ่ายทันที
   - ถ้าไม่มี: เริ่มกระบวนการจัดซื้อ

3. **RFQ / ขอใบเสนอราคา**
   - ส่ง RFQ ไปอย่างน้อย 3 Vendor
   - ระบุ Specification, ปริมาณ, กำหนดส่ง
   - รอใบเสนอราคา

4. **Compare & Select / เปรียบเทียบและเลือก**
   - เปรียบเทียบราคา, คุณภาพ, เวลาส่ง
   - ตรวจสอบ Vendor Rating
   - เลือก Vendor ที่เหมาะสม

5. **Purchase Order / ใบสั่งซื้อ**
   - สร้าง PO พร้อมเงื่อนไข
   - อนุมัติตาม Authority Level
   - ส่ง PO ให้ Vendor

6. **Delivery & Inspection / รับของและตรวจสอบ**
   - ตรวจรับวัสดุที่ Site
   - ตรวจ Specification, ปริมาณ, คุณภาพ
   - ยอมรับ/ส่งคืน Vendor

7. **Update Inventory / อัปเดตคลัง**
   - บันทึกเข้าคลังวัสดุ
   - เบิกจ่ายให้หน้างาน
   - ติดตามการใช้งาน vs ปริมาณที่ถอด

---

### 6. Inspection Flow / Flow การตรวจสอบงาน

```
┌─────────────────┐
│  Schedule       │
│  Inspection     │
│  - Milestone    │
│  - Periodic     │
│  - Authority    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Inspect Work   │
│  - Quality      │
│  - Specification│
│  - Measurement  │
│  - Compliance   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Pass  │  │Deficiency│
└──┬───┘  └────┬─────┘
   │           │
   │           ▼
   │     ┌──────────┐
   │     │Issue     │
   │     │NCR (Non- │
   │     │Conformanc│
   │     │Report)   │
   │     └────┬─────┘
   │          │
   │          ▼
   │     ┌──────────┐
   │     │Corrective│
   │     │Action    │
   │     └────┬─────┘
   │          │
   │          ▼
   │     ┌──────────┐
   │     │Re-inspect│
   │     └────┬─────┘
   │          │
   └──────────┘
         │
         ▼
┌─────────────────┐
│  Sign-off &     │
│  Approve        │
│  Payment        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Schedule Inspection / นัดตรวจ**
   - ตามแผน Milestone (เสร็จ Foundation, Structure, ...)
   - ตรวจระหว่างทำงาน (Periodic)
   - หน่วยงานราชการตรวจ (Building Inspector)

2. **Inspect Work / ตรวจงาน**
   - ตรวจคุณภาพตาม Specification
   - วัดขนาด/ระดับ (ตาม Drawing)
   - ตรวจ Compliance กับ Building Code

3. **NCR / รายงานความไม่สอดคล้อง**
   - ถ้าพบปัญหา: ออก NCR
   - ระบุปัญหา, ตำแหน่ง, ความรุนแรง
   - กำหนดเวลาแก้ไข

4. **Corrective Action / แก้ไข**
   - ผู้รับเหมาดำเนินการแก้ไข
   - ส่งเอกสาร/รูปถ่ายยืนยัน
   - รอตรวจซ้ำ

5. **Re-inspect & Sign-off / ตรวจซ้ำและอนุมัติ**
   - ตรวจว่าแก้ไขเรียบร้อย
   - ลงนามอนุมัติงวดงาน
   - อนุมัติการจ่ายเงินตามงวด

---

### 7. Safety Management Flow / Flow ความปลอดภัย

```
┌─────────────────┐
│  Safety Plan    │
│  Creation       │
│  - Risk Assess  │
│  - PPE Require  │
│  - Emergency    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Worker Safety  │
│  Orientation    │
│  - Training     │
│  - Certification│
│  - PPE Issue    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Daily Safety   │
│  Briefing       │
│  (Toolbox Talk) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Safety         │
│  Monitoring     │
│  - Patrol       │
│  - IoT Sensors  │
│  - CCTV         │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Safe  │  │Incident/ │
│      │  │Near Miss │
└──────┘  └────┬─────┘
               │
               ▼
         ┌──────────┐
         │Incident  │
         │Report    │
         │- Type    │
         │- Severity│
         │- Photos  │
         └────┬─────┘
              │
              ▼
         ┌──────────┐
         │Investiga-│
         │tion &    │
         │Root Cause│
         └────┬─────┘
              │
              ▼
         ┌──────────┐
         │Corrective│
         │& Prevent │
         │Actions   │
         └──────────┘
```

**ขั้นตอนการทำงาน:**

1. **Safety Plan / แผนความปลอดภัย**
   - ประเมินความเสี่ยงต่อประเภทงาน
   - กำหนดอุปกรณ์ PPE ที่ต้องใช้
   - วางแผนฉุกเฉิน (อพยพ, ปฐมพยาบาล)

2. **Worker Orientation / ปฐมนิเทศคนงาน**
   - อบรมความปลอดภัยก่อนเข้างาน
   - ตรวจสอบใบรับรองช่าง (ช่างไฟฟ้า, ช่างเชื่อม)
   - แจก PPE (หมวก, รองเท้า, เสื้อสะท้อน)

3. **Toolbox Talk / ประชุมหน้างานรายวัน**
   - ประชุมสั้น 10-15 นาทีก่อนเริ่มงาน
   - แจ้งงานวันนี้และข้อควรระวัง
   - ตรวจสอบ PPE ครบถ้วน

4. **Safety Monitoring / ตรวจตราความปลอดภัย**
   - เจ้าหน้าที่ Safety ตรวจหน้างาน
   - IoT Sensor ตรวจจับ (ฝุ่น, เสียง, ก๊าซ)
   - CCTV ตรวจสอบพื้นที่เสี่ยง

5. **Incident Report / รายงานอุบัติเหตุ**
   - รายงานทุกเหตุการณ์ (Incident + Near Miss)
   - ถ่ายรูป, ระบุตำแหน่ง, ความรุนแรง
   - แจ้ง PM และ Safety Officer ทันที

6. **Investigation / สืบสวนสาเหตุ**
   - หาสาเหตุราก (Root Cause Analysis)
   - ออก Corrective Action
   - ป้องกันไม่ให้เกิดซ้ำ (Preventive Action)

---

### 8. Progress Report Flow / Flow รายงานความคืบหน้า

```
┌─────────────────┐
│  Collect Data   │
│  - Task Progress│
│  - Cost Actual  │
│  - Photos/Video │
│  - Issues       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Reports        │
│  - Daily Report │
│  - Weekly Report│
│  - Monthly Rpt  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Dashboard      │
│  ┌────────────┐ │
│  │Progress 68%│ │
│  │Budget  72% │ │
│  │Safety   ✓  │ │
│  │Quality  ✓  │ │
│  └────────────┘ │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Distribute to  │
│  Stakeholders   │
│  - Client       │
│  - Management   │
│  - Authorities  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Collect Data / เก็บข้อมูล**
   - ความคืบหน้างานจาก Site (% Complete)
   - ค่าใช้จ่ายจริง
   - ภาพ/วิดีโอ Progress
   - ปัญหาและอุปสรรค

2. **Generate Reports / สร้างรายงาน**
   - Daily: สรุปงานวันนี้ + แรงงาน + อุปกรณ์
   - Weekly: สรุปสัปดาห์ + แผน vs จริง
   - Monthly: สรุปเดือน + S-Curve + EV Analysis

3. **Dashboard / แดชบอร์ด**
   - Overall Progress (%)
   - Budget Utilization (%)
   - Safety Record (LTI-Free Days)
   - Quality Metrics (NCR Count)

4. **Distribute / แจกจ่าย**
   - ส่งให้ลูกค้า, ผู้บริหาร, หน่วยงานรัฐ
   - รองรับ PDF, Online Dashboard, Presentation
   - Archive ทุกรายงานสำหรับ Audit

---

## 📝 Notes / หมายเหตุ

### Error Handling / การจัดการข้อผิดพลาด

- ทุก Flow ต้องมี Error Handling ครบถ้วน
- BIM File: Version Control ป้องกันการ Overwrite
- Schedule: Alert เมื่อ Critical Path เลื่อน
- Procurement: Fallback Vendor สำรอง
- Safety Incident: Auto-escalation ไม่เกิน 15 นาที

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- BIM Model ขนาดใหญ่: ใช้ Cloud-based BIM Viewer
- ใช้ CDN สำหรับ Progress Photos/Videos
- ใช้ Queue สำหรับ Report Generation
- Mobile-first สำหรับ App หน้างาน (Offline Support)
- Dashboard Real-time ด้วย WebSocket

### Security Considerations / ข้อควรพิจารณาด้านความปลอดภัย

- ข้อมูลโครงการเป็นความลับทางธุรกิจ
- Role-Based Access: PM, Engineer, Foreman, Client, Authority
- ลายเซ็นดิจิทัลสำหรับ Inspection Sign-off
- Audit Trail ทุก Change Order และ Payment
- Encrypt เอกสารสัญญาและแบบก่อสร้าง

### Integration Points / จุดเชื่อมต่อกับระบบอื่น

- BIM Software (Autodesk Revit, Navisworks)
- Project Management (Primavera P6, MS Project)
- ระบบ ERP สำหรับ Finance & Procurement
- IoT Platform สำหรับ Safety Sensors
- Drone Mapping สำหรับ Site Survey
- Weather API สำหรับวางแผนงาน

---

**Last Updated:** February 24, 2026
