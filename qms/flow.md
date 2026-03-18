# QMS (Quality Management System) Flow / Flow ระบบจัดการคุณภาพ

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ QMS ครอบคลุมกระบวนการสำคัญตั้งแต่ Document Control, NCR, CAPA, Audit Management, Training, Supplier Quality, Customer Complaint และ ISO Compliance

---

## 🔄 Core Flows / Flow หลัก

### 1. Document Control Flow / Flow การควบคุมเอกสาร

```
┌─────────────────┐
│  Create / Edit  │
│  Document       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Submit for     │
│  Review         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review &       │
│  Comment        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Approve│ │Reject│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Revise & Resubmit
   ▼
┌─────────────────┐
│  Publish &      │
│  Distribute     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Training       │
│  Acknowledgment │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Periodic       │
│  Review         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Document / สร้างเอกสาร**
   - SOP (Standard Operating Procedure)
   - Work Instruction, Policy, Form
   - กำหนด Document Number, Revision

2. **Review / ตรวจสอบ**
   - Reviewer ตรวจเนื้อหา
   - Subject Matter Expert ตรวจความถูกต้อง
   - Quality Team ตรวจ Format/Compliance

3. **Approval / อนุมัติ**
   - Electronic Signature
   - Multi-level Approval (ตาม Document Type)
   - Approval History Tracking

4. **Publish / เผยแพร่**
   - เปลี่ยนสถานะ Effective
   - ยกเลิก Revision เก่า (Obsolete)
   - แจ้ง Affected Personnel

5. **Training / อบรม**
   - แจ้งผู้เกี่ยวข้องให้อ่านเอกสาร
   - บันทึก Acknowledgment
   - Track ว่าใครยังไม่อ่าน

6. **Periodic Review / ทบทวนประจำ**
   - กำหนดรอบทบทวน (ทุก 1-2 ปี)
   - แจ้งเตือนเมื่อถึงรอบ
   - ยืนยันว่ายังคงใช้ได้ หรือต้องแก้ไข

---

### 2. NCR (Non-Conformance Report) Flow / Flow รายงานความไม่สอดคล้อง

```
┌─────────────────┐
│  Detect         │
│  Non-Conformance│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create NCR     │
│  Record         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Investigate    │
│  Root Cause     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Determine      │
│  Disposition    │
└────────┬────────┘
         │
    ┌────┴─────────┬────────────┐
    │              │            │
    ▼              ▼            ▼
┌──────┐   ┌──────────┐  ┌──────────┐
│Rework│   │Use As-Is │  │Scrap    │
│      │   │(Concession)│ │        │
└──┬───┘   └──┬───────┘  └──┬───────┘
   │          │             │
   └────┬─────┴─────────────┘
        │
        ▼
┌─────────────────┐
│  Execute        │
│  Disposition    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Close NCR &    │
│  Trigger CAPA   │
│  (if needed)    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Detect / ตรวจพบ**
   - พบจาก QC Inspection
   - Customer Complaint
   - Internal Audit Finding
   - Supplier Issue

2. **Create NCR / สร้าง NCR**
   - บันทึกรายละเอียดปัญหา
   - แนบรูปภาพ/หลักฐาน
   - ระบุ Product/Lot ที่ได้รับผลกระทบ
   - Quarantine สินค้า (ถ้าจำเป็น)

3. **Root Cause / วิเคราะห์สาเหตุ**
   - 5 Whys Analysis
   - Fishbone Diagram
   - Is/Is-Not Analysis

4. **Disposition / กำหนดแนวทาง**
   - Rework: แก้ไขและตรวจใหม่
   - Use As-Is: ใช้ได้ (มี Concession)
   - Scrap: ทิ้ง/ทำลาย
   - Return to Supplier

5. **Execute / ดำเนินการ**
   - ดำเนินการตาม Disposition
   - Re-inspect หลัง Rework
   - บันทึก Cost of Non-Quality

6. **Close / ปิด NCR**
   - ตรวจสอบว่าดำเนินการครบ
   - ถ้า Recurring ► เปิด CAPA
   - อัปเดต Quality Metrics

---

### 3. CAPA (Corrective and Preventive Action) Flow / Flow CAPA

```
┌─────────────────┐
│  CAPA Initiation│
│  (from NCR/     │
│   Audit/        │
│   Complaint)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Root Cause     │
│  Analysis       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define         │
│  Corrective &   │
│  Preventive     │
│  Actions        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign Owner   │
│  & Due Date     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Implement      │
│  Actions        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Effectiveness  │
│  Verification   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Effect│  │Not   │
│-ive  │  │Effect│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Re-analyze & New Actions
   ▼
┌─────────────────┐
│  Close CAPA     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Initiation / เริ่ม CAPA**
   - แหล่งที่มา: NCR, Audit Finding, Complaint, Trend
   - กำหนด Priority (High/Medium/Low)
   - Assign CAPA Owner

2. **Root Cause / วิเคราะห์สาเหตุรากเหง้า**
   - 5 Whys, Fishbone, Fault Tree
   - Data Analysis (Pareto, Trend)
   - Verify Root Cause (ไม่ใช่อาการ)

3. **Define Actions / กำหนดมาตรการ**
   - Corrective: แก้ไขปัญหาปัจจุบัน
   - Preventive: ป้องกันไม่ให้เกิดซ้ำ
   - Horizontal Deployment: ใช้กับจุดที่คล้ายกัน

4. **Assign / มอบหมาย**
   - กำหนดผู้รับผิดชอบ
   - กำหนด Due Date
   - ตั้ง Reminder

5. **Implement / ดำเนินการ**
   - ดำเนินการตาม Action Plan
   - อัปเดตเอกสาร (SOP, WI)
   - อบรมพนักงาน

6. **Verify Effectiveness / ตรวจสอบประสิทธิผล**
   - รอ 30-90 วันหลังดำเนินการ
   - ตรวจว่าปัญหาไม่เกิดซ้ำ
   - ตรวจจาก Data/Metrics

---

### 4. Audit Management Flow / Flow การจัดการ Audit

```
┌─────────────────┐
│  Annual Audit   │
│  Plan           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Schedule       │
│  Audit          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Prepare        │
│  Checklist      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Conduct Audit  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Findings &     │
│  Classification │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Audit Report   │
│  & CAPA         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Follow-up &    │
│  Close-out      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Annual Plan / แผน Audit ประจำปี**
   - กำหนด Audit ตามข้อกำหนด (ISO, GMP)
   - ครอบคลุมทุก Process/Department
   - Risk-based Scheduling

2. **Schedule / จัดตาราง**
   - แจ้ง Auditee ล่วงหน้า 2 สัปดาห์
   - จัด Audit Team
   - ส่ง Audit Plan

3. **Prepare / เตรียมการ**
   - สร้าง Checklist จาก Standard/SOP
   - ทบทวน Previous Audit Findings
   - ทบทวน NCR/CAPA Records

4. **Conduct / ดำเนินการ Audit**
   - Opening Meeting
   - Interview, Observe, Document Review
   - Closing Meeting (สรุปเบื้องต้น)

5. **Findings / สิ่งที่พบ**
   - Major NC: ข้อกำหนดหลักไม่ปฏิบัติตาม
   - Minor NC: ข้อกำหนดย่อยไม่ปฏิบัติตาม
   - Observation: จุดที่ควรปรับปรุง
   - Positive Finding: จุดที่ทำได้ดี

6. **Report & CAPA / รายงานและ CAPA**
   - สรุป Audit Report
   - เปิด CAPA สำหรับ Findings
   - กำหนด Due Date

7. **Follow-up / ติดตาม**
   - ตรวจว่า CAPA ดำเนินการครบ
   - Follow-up Audit (ถ้ามี Major)
   - ปิด Audit

---

### 5. Training Management Flow / Flow การจัดการอบรม

```
┌─────────────────┐
│  Identify       │
│  Training Need  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create         │
│  Training Plan  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Develop        │
│  Training       │
│  Material       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Conduct        │
│  Training       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assessment &   │
│  Competency     │
│  Evaluation     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Record &       │
│  Certification  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Identify Need / ระบุความต้องการ**
   - เอกสารใหม่/เปลี่ยนแปลง
   - พนักงานใหม่ (Onboarding)
   - CAPA ที่ต้องอบรม
   - Skill Gap Analysis

2. **Training Plan / แผนอบรม**
   - กำหนดหัวข้อและเนื้อหา
   - กำหนดผู้เข้าอบรม
   - กำหนดวิธีการ (Classroom, OJT, e-Learning)

3. **Material / เตรียมสื่อ**
   - สร้างเนื้อหาการอบรม
   - สร้างแบบทดสอบ
   - สร้าง Practical Assessment

4. **Conduct / ดำเนินการอบรม**
   - Classroom Training
   - On-the-Job Training
   - E-learning Module

5. **Assessment / ประเมินผล**
   - แบบทดสอบ (ผ่าน > 80%)
   - Practical Demonstration
   - Competency Sign-off โดย Supervisor

6. **Record / บันทึก**
   - Training Record ต่อคน
   - Certificate of Completion
   - Training Matrix Update

---

### 6. Supplier Quality Flow / Flow คุณภาพ Supplier

```
┌─────────────────┐
│  Supplier       │
│  Evaluation     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Approve        │
│  Supplier       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Incoming       │
│  Quality Check  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Track Supplier │
│  Performance    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Issue SCAR     │
│  (if needed)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Annual         │
│  Re-evaluation  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Evaluation / ประเมิน Supplier**
   - ประเมิน Quality System (ISO, GMP)
   - ตรวจ Facility (Supplier Audit)
   - ขอ Sample สำหรับ First Article

2. **Approve / อนุมัติ**
   - Qualified Supplier List (QSL)
   - กำหนด Inspection Level
   - Quality Agreement

3. **Incoming QC / ตรวจรับ**
   - ตรวจตาม Inspection Plan
   - บันทึก Pass/Fail
   - Lot Acceptance/Rejection

4. **Performance Tracking / ติดตามผล**
   - Quality Score (PPM Defect Rate)
   - On-time Delivery Rate
   - Responsiveness Score
   - Scorecard รายเดือน/ไตรมาส

5. **SCAR / ออก SCAR**
   - Supplier Corrective Action Request
   - เมื่อคุณภาพไม่ผ่านเกณฑ์
   - Supplier ต้องตอบภายใน 30 วัน

6. **Re-evaluation / ประเมินซ้ำ**
   - ทุกปีหรือตามความถี่ที่กำหนด
   - ปรับ Inspection Level (ลด/เพิ่ม)
   - ถ้าไม่ผ่าน ► Disqualify

---

### 7. Customer Complaint Flow / Flow ข้อร้องเรียนลูกค้า

```
┌─────────────────┐
│  Receive        │
│  Complaint      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Log & Classify │
│  Complaint      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Immediate      │
│  Containment    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Investigation  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Response to    │
│  Customer       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  CAPA &         │
│  Prevention     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Close          │
│  Complaint      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Receive / รับเรื่องร้องเรียน**
   - จาก Sales, Customer Service, Email
   - จาก Field Return / RMA
   - จาก Regulatory Agency

2. **Log & Classify / บันทึกและจำแนก**
   - บันทึกรายละเอียดปัญหา
   - จำแนก Severity (Critical, Major, Minor)
   - กำหนด Response Time ตาม Severity

3. **Containment / ควบคุมเบื้องต้น**
   - Hold สินค้าใน Inventory
   - เปลี่ยน/คืนเงินให้ลูกค้า
   - แจ้งเตือน Production ถ้ายังผลิตอยู่

4. **Investigation / สืบสวน**
   - ตรวจสอบ Traceability (Lot, Serial)
   - Root Cause Analysis
   - ตรวจว่ามีผลกระทบวงกว้างหรือไม่

5. **Response / ตอบลูกค้า**
   - ส่ง Investigation Report
   - แนวทางแก้ไข/ชดเชย
   - Timeline สำหรับ Long-term Fix

6. **CAPA / แก้ไขถาวร**
   - เปิด CAPA สำหรับ Root Cause
   - ป้องกันไม่ให้เกิดซ้ำ
   - ปิด Complaint เมื่อ CAPA Complete

---

### 8. ISO Compliance Flow / Flow การปฏิบัติตาม ISO

```
┌─────────────────┐
│  Gap Analysis   │
│  (Current vs    │
│   Standard)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Implementation │
│  Plan           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Document       │
│  Quality System │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Internal Audit │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Management     │
│  Review         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  External       │
│  Certification  │
│  Audit          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Surveillance   │
│  Audit (Annual) │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Gap Analysis / วิเคราะห์ช่องว่าง**
   - เปรียบเทียบระบบปัจจุบันกับข้อกำหนด
   - ระบุจุดที่ขาด
   - กำหนด Action Plan

2. **Implementation / ดำเนินการ**
   - สร้าง/แก้ไขเอกสาร
   - อบรมพนักงาน
   - ดำเนินการตาม Plan

3. **Document QMS / จัดทำเอกสาร**
   - Quality Manual
   - Procedures & SOPs
   - Records & Forms

4. **Internal Audit / Audit ภายใน**
   - Audit ตรวจทุกกระบวนการ
   - ตรวจว่าปฏิบัติตามเอกสาร
   - ปิด Findings ก่อน External Audit

5. **Management Review / ทบทวนโดยผู้บริหาร**
   - สรุปผลการดำเนินงาน
   - Quality Objectives Achievement
   - Continual Improvement Plans

6. **Certification Audit / Audit รับรอง**
   - Stage 1: Document Review
   - Stage 2: Implementation Audit
   - ได้รับ Certificate (ถ้าผ่าน)

7. **Surveillance / ตรวจรักษา**
   - Audit ทุกปี
   - Re-certification ทุก 3 ปี
   - Continual Improvement

---

## 📝 Notes / หมายเหตุ

### Error Handling / การจัดการข้อผิดพลาด

- Overdue CAPA: Auto-escalate ถึงผู้บริหาร
- Document Expiry: Auto-lock จนกว่าจะ Review
- Audit Finding ไม่ Close: Block Next Audit
- Complaint SLA Breach: Alert Management

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- Document Search Full-text Index
- Dashboard Pre-computation สำหรับ KPIs
- Workflow Engine สำหรับ Approval Process
- Email Queue สำหรับ Notifications

### Security Considerations / ข้อควรพิจารณาด้านความปลอดภัย

- Electronic Signature (21 CFR Part 11)
- Audit Trail ทุกการเปลี่ยนแปลง
- Role-based Access (QA, Production, Management)
- Document Version Control (ไม่สามารถลบได้)

### Integration Points / จุดเชื่อมต่อ

- ERP: Production Data, Material Data
- MES: Quality Inspection Data
- HR: Training Records, Employee Data
- Supplier Portal: SCAR, Quality Data
- Customer Portal: Complaint Submission

---

**Last Updated:** February 24, 2026
