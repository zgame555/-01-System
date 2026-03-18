# PLM (Product Lifecycle Management) System Flow / Flow ระบบ PLM

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ PLM ครอบคลุมกระบวนการสำคัญตั้งแต่ Product Design, BOM Management, Engineering Change, Revision Control, Collaboration, Release และ End-of-Life

---

## 🔄 Core Flows / Flow หลัก

### 1. Product Design Flow / Flow การออกแบบผลิตภัณฑ์

```
┌─────────────────┐
│  Concept &      │
│  Requirements   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  CAD Design     │
│  (3D Model)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Simulation &   │
│  Analysis       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Prototype      │
│  & Testing      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Redesign
   ▼
┌─────────────────┐
│  Design Review  │
│  & Approval     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Release to     │
│  Manufacturing  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Concept / แนวคิดและข้อกำหนด**
   - รวบรวม Requirements (ลูกค้า, ตลาด)
   - Feasibility Study
   - กำหนด Design Specifications

2. **CAD Design / ออกแบบ 3D**
   - สร้าง 3D Model (SolidWorks, CATIA, NX)
   - สร้าง 2D Drawings
   - กำหนด Tolerances & Materials

3. **Simulation / จำลอง**
   - FEA (Finite Element Analysis): ความแข็งแรง
   - CFD: การไหลของของเหลว/อากาศ
   - Thermal Analysis
   - Motion Simulation

4. **Prototype / ต้นแบบ**
   - สร้าง Prototype (3D Printing, CNC)
   - ทดสอบฟังก์ชัน
   - ทดสอบความทนทาน

5. **Design Review / ทบทวนการออกแบบ**
   - Cross-functional Review (Engineering, Manufacturing, Quality)
   - DFM (Design for Manufacturing) Review
   - DFA (Design for Assembly) Review

6. **Release / ปล่อยแบบ**
   - สร้าง BOM
   - สร้าง Manufacturing Drawings
   - Release ไปยัง Production

---

### 2. BOM Management Flow / Flow จัดการ BOM

```
┌─────────────────┐
│  Create EBOM    │
│  (Engineering)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Structure      │
│  (Multi-level)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Convert to     │
│  MBOM (Mfg)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add Mfg        │
│  Specifics      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Approve &      │
│  Release BOM    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Sync to ERP    │
│  & MES          │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create EBOM / สร้าง Engineering BOM**
   - สร้างจาก CAD Assembly
   - ระบุ Part Number, Description
   - Quantity per Assembly

2. **Multi-level Structure / โครงสร้างหลายชั้น**
   - Finished Good ► Sub-assembly ► Components ► Raw Materials
   - Where-Used Analysis (ชิ้นส่วนใช้ที่ไหนบ้าง)
   - Phantom BOM สำหรับ Sub-assembly ที่ไม่ Stock

3. **Convert to MBOM / แปลงเป็น Manufacturing BOM**
   - เพิ่ม Manufacturing Process
   - เพิ่ม Alternate Parts
   - ปรับ Structure ตามการผลิตจริง

4. **Manufacturing Specifics / รายละเอียดการผลิต**
   - Routing (ลำดับกระบวนการ)
   - Work Center Assignment
   - Cycle Time & Setup Time
   - Tooling Requirements

5. **Approve / อนุมัติ**
   - Engineering Review
   - Manufacturing Review
   - Quality Review

6. **Sync / ส่งไปยังระบบอื่น**
   - ERP: สำหรับ Planning & Procurement
   - MES: สำหรับ Production Execution
   - Costing: สำหรับ Cost Calculation

---

### 3. Engineering Change Flow / Flow การเปลี่ยนแปลงทางวิศวกรรม

```
┌─────────────────┐
│  ECR (Change    │
│  Request)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Impact         │
│  Assessment     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Approve│ │Reject│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Close ECR
   ▼
┌─────────────────┐
│  ECN (Change    │
│  Notice)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Implement      │
│  Changes        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Docs    │
│  & BOM          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Effectivity    │
│  Date / Lot     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **ECR / ขอเปลี่ยนแปลง**
   - ระบุปัญหา/เหตุผล
   - ระบุ Parts ที่เกี่ยวข้อง
   - ประเภท: Design, Material, Process

2. **Impact Assessment / ประเมินผลกระทบ**
   - Cost Impact (Tooling, Material, Labor)
   - Schedule Impact
   - Quality Impact
   - ผลกระทบต่อ Parts อื่น (Where-Used)

3. **Approve / อนุมัติ**
   - Change Review Board (CRB)
   - Cross-functional Approval
   - Priority Classification (Emergency, Standard)

4. **ECN / ออก Change Notice**
   - สร้าง ECN พร้อมรายละเอียดการเปลี่ยน
   - ระบุ Revision ใหม่
   - แจ้งทุกฝ่ายที่เกี่ยวข้อง

5. **Implement / ดำเนินการ**
   - แก้ไข CAD/Drawings
   - อัปเดต BOM
   - อัปเดต Routing

6. **Effectivity / กำหนดวันมีผลบังคับ**
   - Date Effectivity: มีผลตั้งแต่วันที่ X
   - Lot Effectivity: มีผลตั้งแต่ Lot Y
   - Serial Effectivity: มีผลตั้งแต่ Serial Z
   - จัดการ Existing Inventory (Use-up, Rework, Scrap)

---

### 4. Revision Control Flow / Flow การควบคุม Revision

```
┌─────────────────┐
│  Check-out      │
│  Document/CAD   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Edit &         │
│  Modify         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check-in       │
│  New Version    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Submit for     │
│  Release        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Approve New    │
│  Revision       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Obsolete Old   │
│  Revision       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Check-out / เช็คเอาท์**
   - Lock File เพื่อป้องกันการแก้ไขซ้อน
   - ดาวน์โหลด Latest Version
   - บันทึกใครเช็คเอาท์

2. **Edit / แก้ไข**
   - แก้ไข CAD/Document
   - บันทึก Working Copy
   - สามารถ Undo ได้

3. **Check-in / เช็คอิน**
   - อัปโหลด Version ใหม่
   - เพิ่ม Minor Version (1.0 ► 1.1)
   - Unlock File

4. **Submit / ส่งขอ Release**
   - ส่งเพื่อ Review/Approval
   - เปลี่ยน Major Version (1.x ► 2.0) เมื่อ Release

5. **Approve / อนุมัติ**
   - Electronic Signature
   - Multi-level Approval

6. **Obsolete / ทำให้ล้าสมัย**
   - Revision เก่าเปลี่ยนเป็น Obsolete
   - ยังคงเข้าถึงได้ (Read-only) สำหรับ Reference
   - Retention Policy ตามข้อกำหนด

---

### 5. Collaboration Flow / Flow การทำงานร่วมกัน

```
┌─────────────────┐
│  Create Project │
│  Workspace      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Invite Team    │
│  Members        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Share Design   │
│  Data           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review &       │
│  Markup         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Discussion &   │
│  Decision       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Action Items   │
│  Tracking       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Workspace / สร้าง Workspace**
   - Project-based Workspace
   - กำหนด Access Level
   - เชื่อมกับ Product Data

2. **Invite / เชิญทีม**
   - Engineering, Manufacturing, Quality, Supplier
   - กำหนดสิทธิ์ (View, Edit, Approve)

3. **Share / แชร์ข้อมูล**
   - 3D Model Viewing (ไม่ต้องมี CAD License)
   - Document Sharing
   - BOM Visibility

4. **Review / ทบทวน**
   - 3D Markup & Annotation
   - Red-line Drawing
   - Comment & Discussion Thread

5. **Decision / ตัดสินใจ**
   - Voting/Polling
   - Meeting Minutes
   - Design Decision Log

6. **Action Items / ติดตามงาน**
   - Assign Tasks
   - Due Date Tracking
   - Status Updates

---

### 6. Product Release Flow / Flow การ Release ผลิตภัณฑ์

```
┌─────────────────┐
│  Design         │
│  Complete       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Release        │
│  Checklist      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Cross-function │
│  Approval       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Release to     │
│  Production     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Sync to ERP    │
│  & Supply Chain │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Pilot Run &    │
│  Validation     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Design Complete / ออกแบบเสร็จ**
   - CAD, Drawings, BOM, Specifications ครบ
   - Testing/Validation ผ่าน
   - All ECN/ECR Closed

2. **Release Checklist / ตรวจสอบ**
   - Document Complete & Approved
   - BOM Verified
   - Regulatory Compliance ผ่าน

3. **Approval / อนุมัติ**
   - Engineering Sign-off
   - Quality Sign-off
   - Manufacturing Sign-off
   - Regulatory Sign-off (ถ้ามี)

4. **Release / ปล่อย**
   - เปลี่ยน Status: In Development ► Released
   - Lock Revision
   - Archive Source Files

5. **Sync / ส่งข้อมูล**
   - BOM ► ERP
   - Routing ► MES
   - Specifications ► QMS

6. **Pilot Run / ทดลองผลิต**
   - ผลิตจำนวนน้อย
   - ตรวจสอบ Quality
   - Validate Process

---

### 7. End-of-Life (EOL) Flow / Flow การยุติผลิตภัณฑ์

```
┌─────────────────┐
│  EOL Decision   │
│  (Business)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Impact         │
│  Assessment     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify         │
│  Stakeholders   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Last-time Buy  │
│  (LTB)          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Service &      │
│  Spare Parts    │
│  Planning       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Archive        │
│  Product Data   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **EOL Decision / ตัดสินใจยุติ**
   - ยอดขายลดลง
   - เทคโนโลยีล้าสมัย
   - กฎระเบียบเปลี่ยน
   - มีรุ่นใหม่ทดแทน

2. **Impact Assessment / ประเมินผลกระทบ**
   - ลูกค้าที่ยังใช้อยู่
   - Service/Warranty Obligations
   - ชิ้นส่วนที่ Unique (ไม่ใช้กับรุ่นอื่น)

3. **Notify / แจ้ง**
   - แจ้งลูกค้า (6-12 เดือนล่วงหน้า)
   - แจ้ง Suppliers
   - แจ้ง Sales/Service Team

4. **Last-time Buy / สั่งซื้อครั้งสุดท้าย**
   - คำนวณ Spare Parts ที่ต้องเก็บ
   - สั่งซื้อชิ้นส่วน LTB
   - แจ้ง Customers สำหรับ LTB

5. **Service Planning / วางแผน Service**
   - กำหนดระยะเวลา Support (5-10 ปี)
   - Spare Parts Inventory
   - แนะนำ Migration Path

6. **Archive / จัดเก็บ**
   - Archive ข้อมูลทั้งหมด
   - เก็บ Drawings, BOM, Test Data
   - Retention Period ตามกฎหมาย

---

## 📝 Notes / หมายเหตุ

### Error Handling / การจัดการข้อผิดพลาด

- BOM Circular Reference Prevention
- Revision Conflict Resolution (Check-out Lock)
- ECN Impact Analysis ก่อน Approve
- Data Migration Error Recovery

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- Large Assembly Visualization (Lightweight Display)
- BOM Explosion Cache
- Full-text Search Index สำหรับ Part Search
- File Storage (Object Storage สำหรับ CAD Files)

### Security Considerations / ข้อควรพิจารณาด้านความปลอดภัย

- IP Protection (Intellectual Property)
- Export Control (ITAR, EAR)
- Role-based Access (Designer, Engineer, Viewer)
- Watermark สำหรับ Controlled Documents

### Integration Points / จุดเชื่อมต่อ

- CAD: SolidWorks, CATIA, NX, Creo
- ERP: SAP, Oracle (BOM, Routing)
- MES: Manufacturing Execution
- QMS: Quality Management
- Supplier Portal: Collaboration with Suppliers

---

**Last Updated:** February 24, 2026
