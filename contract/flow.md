# Contract Management System Flow / Flow ระบบจัดการสัญญา

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบจัดการสัญญา (Contract Management) ครอบคลุมกระบวนการสำคัญต่างๆ ตั้งแต่การสร้าง Template, การร่างสัญญา, การเจรจา, การอนุมัติ, การลงลายมือชื่ออิเล็กทรอนิกส์, การบังคับใช้, การติดตามภาระผูกพัน และการต่อสัญญา/หมดอายุ

---

## 🔄 Core Flows / Flow หลัก

### 1. Contract Template Flow / Flow การจัดการ Template สัญญา

```
┌─────────────────┐
│  Create New      │
│  Template        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define          │
│  Template Type   │
│  (NDA/MSA/SLA/   │
│   Employment)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Design          │
│  Clause Library  │
│  & Sections      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add Variable    │
│  Fields          │
│  (Placeholders)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Legal Review    │
│  & Approval      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│OK    │  │Revise│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Edit & Resubmit
   │
   ▼
┌─────────────────┐
│  Publish         │
│  Template        │
│  (Version Tag)   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create New Template / สร้าง Template ใหม่**
   - เลือกสร้างจาก Blank หรือ Clone จาก Template เดิม
   - ตั้งชื่อ Template และ Description
   - กำหนด Category (Sales/HR/Procurement/Legal)

2. **Define Template Type / กำหนดประเภท Template**
   - NDA (Non-Disclosure Agreement)
   - MSA (Master Service Agreement)
   - SLA (Service Level Agreement)
   - Employment Contract
   - Lease Agreement

3. **Design Clause Library / ออกแบบ Clause**
   - สร้าง Standard clauses (ข้อสัญญามาตรฐาน)
   - สร้าง Optional clauses (ข้อสัญญาเสริม)
   - จัดลำดับ Sections
   - กำหนด Fallback clauses (ข้อสัญญาสำรอง)

4. **Add Variable Fields / เพิ่ม Placeholder**
   - กำหนด {{party_name}}, {{effective_date}}, {{amount}}
   - ตั้งค่า Validation rules สำหรับแต่ละ Field
   - กำหนด Default values

5. **Legal Review & Approval / ตรวจสอบทางกฎหมาย**
   - ส่งให้ Legal team ตรวจสอบ
   - ตรวจสอบ Compliance กับกฎหมายที่เกี่ยวข้อง
   - แก้ไขตาม Feedback

6. **Publish Template / เผยแพร่ Template**
   - กำหนด Version number
   - บันทึก Change log
   - เผยแพร่ให้ผู้ใช้งาน

---

### 2. Contract Drafting Flow / Flow การร่างสัญญา

```
┌─────────────────┐
│  Initiate        │
│  Contract        │
│  Request         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select          │
│  Template        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Fill Contract   │
│  Details         │
│  (Parties/Terms) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auto-populate   │
│  from CRM/ERP    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Customize       │
│  Clauses         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  AI Review       │
│  (Risk Analysis) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate        │
│  Draft           │
│  Document        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Initiate Contract Request / เริ่มคำขอสัญญา**
   - ผู้ขอสร้าง Request ในระบบ
   - ระบุวัตถุประสงค์ของสัญญา
   - ระบุคู่สัญญา (Counterparty)
   - กำหนด Urgency level

2. **Select Template / เลือก Template**
   - เลือก Template ที่เหมาะสม
   - ระบบแนะนำ Template จาก Contract type
   - ตรวจสอบ Template version (ใช้ล่าสุดเสมอ)

3. **Fill Contract Details / กรอกรายละเอียดสัญญา**
   - กรอกชื่อคู่สัญญา
   - กำหนดวันที่เริ่มต้น/สิ้นสุด
   - กำหนดมูลค่าสัญญา
   - กำหนดเงื่อนไขการชำระเงิน

4. **Auto-populate from CRM/ERP / ดึงข้อมูลอัตโนมัติ**
   - ดึงข้อมูลคู่สัญญาจาก CRM
   - ดึงข้อมูล Product/Service จาก ERP
   - ดึง Pricing จาก Price list

5. **Customize Clauses / ปรับแต่งข้อสัญญา**
   - เพิ่ม/ลบ Optional clauses
   - แก้ไข Terms ตามที่ตกลง
   - เพิ่ม Special conditions

6. **AI Review / ตรวจสอบด้วย AI**
   - วิเคราะห์ Risk score
   - ตรวจหา Unusual terms
   - เปรียบเทียบกับ Standard terms
   - แนะนำ Missing clauses

7. **Generate Draft Document / สร้างเอกสารร่าง**
   - สร้าง Draft ในรูปแบบ PDF/Word
   - ใส่ Watermark "DRAFT"
   - บันทึกใน Contract repository

---

### 3. Negotiation Flow / Flow การเจรจาต่อรอง

```
┌─────────────────┐
│  Send Draft      │
│  to Counterparty │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Counterparty    │
│  Review          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Receive         │
│  Redline /       │
│  Comments        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Accept│  │Counter-  │
│      │  │Propose   │
└──┬───┘  └──┬───────┘
   │         │
   │         ▼
   │   ┌─────────────┐
   │   │ Internal     │
   │   │ Review       │
   │   └──────┬──────┘
   │          │
   │          ▼
   │   ┌─────────────┐
   │   │ Revise &     │
   │   │ Re-send      │
   │   └──────┬──────┘
   │          │
   │          └──► (loop back to Counterparty Review)
   │
   ▼
┌─────────────────┐
│  Finalize        │
│  Agreed Terms    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Lock Document   │
│  for Signing     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Send Draft / ส่งร่างสัญญา**
   - ส่ง Draft ให้คู่สัญญาทาง Email / Portal
   - ตั้ง Deadline สำหรับ Review
   - เปิด Collaboration mode

2. **Counterparty Review / คู่สัญญาตรวจสอบ**
   - คู่สัญญาอ่านและตรวจสอบ Draft
   - ใช้ Track changes / Redline
   - เพิ่ม Comments ในส่วนที่ต้องการแก้ไข

3. **Receive Redline / รับ Redline**
   - ระบบ Highlight การเปลี่ยนแปลง
   - แยกประเภท: Minor edit / Major change / New clause
   - สร้าง Comparison view (Original vs Redline)

4. **Internal Review / ตรวจสอบภายใน**
   - Legal team ตรวจสอบ Redlines
   - ประเมิน Risk ของการเปลี่ยนแปลง
   - ให้ความเห็น Accept / Reject / Counter

5. **Revise & Re-send / แก้ไขและส่งกลับ**
   - แก้ไขตามที่ตกลง
   - อัปเดต Version number
   - ส่งกลับให้คู่สัญญา (Negotiation loop)

6. **Finalize Agreed Terms / สรุปเงื่อนไขที่ตกลงร่วมกัน**
   - ยืนยัน Final version
   - ตรวจสอบว่าทุก Redlines ได้รับการแก้ไข
   - สร้าง Clean version (ไม่มี Track changes)

7. **Lock Document / ล็อกเอกสาร**
   - ล็อกเอกสารไม่ให้แก้ไข
   - สร้าง Hash สำหรับ Document integrity
   - พร้อมสำหรับ Signing

---

### 4. Approval Workflow Flow / Flow กระบวนการอนุมัติ

```
┌─────────────────┐
│  Submit for      │
│  Approval        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Approval  │
│  Rules           │
│  (Amount/Type)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Route to        │
│  Approver(s)     │
│  (Sequential/    │
│   Parallel)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Approver        │
│  Reviews         │
└────────┬────────┘
         │
    ┌────┴─────────┐
    │      │       │
    ▼      ▼       ▼
┌──────┐┌──────┐┌──────┐
│Approve││Reject││Request│
│      ││      ││Change │
└──┬───┘└──┬───┘└──┬───┘
   │       │       │
   │       │       └──► Return to Drafter
   │       │
   │       └──► Notify Requester
   │
   ▼
┌─────────────────┐
│  Next Approver   │
│  (if Multi-level)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Final Approval  │
│  Granted         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Submit for Approval / ส่งขออนุมัติ**
   - ผู้ร่างส่งสัญญาเข้าระบบอนุมัติ
   - แนบเอกสารประกอบ
   - ระบุ Justification

2. **Check Approval Rules / ตรวจสอบกฎอนุมัติ**
   - ตรวจสอบมูลค่าสัญญาเพื่อกำหนดระดับอนุมัติ
   - < 100K: Manager
   - 100K-1M: Director
   - > 1M: VP / CEO
   - ตรวจสอบ Contract type (บางประเภทต้อง Legal approval)

3. **Route to Approver(s) / ส่งไปยังผู้อนุมัติ**
   - Sequential: ส่งทีละคนตามลำดับ
   - Parallel: ส่งพร้อมกันหลายคน
   - ส่ง Notification แจ้งเตือนผู้อนุมัติ

4. **Approver Reviews / ผู้อนุมัติตรวจสอบ**
   - อ่านรายละเอียดสัญญา
   - ตรวจสอบ Risk assessment
   - ตรวจสอบ Budget availability

5. **Approval Decision / การตัดสินใจ**
   - Approve: อนุมัติและส่งต่อ
   - Reject: ปฏิเสธพร้อมเหตุผล
   - Request Change: ขอแก้ไขก่อนอนุมัติ

6. **Next Approver / ผู้อนุมัติลำดับถัดไป**
   - ส่งต่อยังผู้อนุมัติระดับถัดไป (ถ้ามี)
   - รวม Approval history
   - ตั้ง SLA สำหรับ Response time

7. **Final Approval / อนุมัติสุดท้าย**
   - บันทึก Approval chain
   - เปลี่ยนสถานะเป็น "Approved"
   - แจ้งเตือนทุกฝ่ายที่เกี่ยวข้อง

---

### 5. E-Signature Flow / Flow การลงลายมือชื่ออิเล็กทรอนิกส์

```
┌─────────────────┐
│  Prepare         │
│  Document for    │
│  Signing         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define          │
│  Signatories     │
│  & Order         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Place           │
│  Signature       │
│  Fields          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Signing    │
│  Request         │
│  (Email/SMS)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Identity        │
│  Verification    │
│  (OTP/KYC)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Signatory       │
│  Signs           │
│  Document        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply Digital   │
│  Certificate     │
│  & Timestamp     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Distribute      │
│  Signed Copy     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Prepare Document / เตรียมเอกสาร**
   - อัปโหลดเอกสารที่อนุมัติแล้ว
   - ตรวจสอบ Document integrity
   - แปลงเป็น PDF (ถ้ายังไม่ใช่)

2. **Define Signatories / กำหนดผู้ลงนาม**
   - ระบุรายชื่อผู้ลงนามทุกฝ่าย
   - กำหนดลำดับการลงนาม (Sequential / Parallel)
   - กำหนด Role (Signer / Witness / Approver)

3. **Place Signature Fields / วาง Signature fields**
   - วาง Signature box ในตำแหน่งที่ต้องการ
   - เพิ่ม Initial fields, Date fields
   - เพิ่ม Custom fields (ถ้าต้องการ)

4. **Send Signing Request / ส่งคำขอลงนาม**
   - ส่ง Email/SMS ให้ผู้ลงนาม
   - แนบ Link เข้าสู่ Signing portal
   - ตั้ง Expiry date สำหรับ Signing request

5. **Identity Verification / ยืนยันตัวตน**
   - ยืนยันด้วย OTP (Email/SMS)
   - ยืนยันด้วยบัตรประชาชน (ถ้าต้องการ)
   - บันทึก IP address และ Device info

6. **Sign Document / ลงนามเอกสาร**
   - ลงลายมือชื่อ (Draw / Type / Upload)
   - ใส่ Initials ในหน้าที่กำหนด
   - ยืนยันการลงนาม

7. **Apply Digital Certificate / ใส่ Digital Certificate**
   - ใส่ Timestamp (TSA)
   - ใส่ Digital Certificate
   - สร้าง Audit trail
   - Seal document (ป้องกันแก้ไข)

8. **Distribute Signed Copy / แจกจ่ายสำเนา**
   - ส่งสำเนาให้ทุกฝ่าย
   - เก็บ Original ใน Contract repository
   - บันทึก Signing completion

---

### 6. Contract Execution Flow / Flow การบังคับใช้สัญญา

```
┌─────────────────┐
│  Activate        │
│  Contract        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Up          │
│  Milestones &    │
│  Deliverables    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Track           │
│  Performance     │
│  (SLA/KPI)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Process         │
│  Payments /      │
│  Invoices        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Handle          │
│  Amendments      │
│  (Change Orders) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Dispute         │
│  Resolution      │
│  (if any)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Regular         │
│  Compliance      │
│  Review          │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Activate Contract / เปิดใช้สัญญา**
   - เปลี่ยนสถานะเป็น "Active"
   - บันทึก Effective date
   - แจ้งเตือนทุกฝ่ายที่เกี่ยวข้อง
   - สร้าง Contract calendar events

2. **Set Up Milestones / ตั้งค่า Milestone**
   - กำหนด Deliverables แต่ละช่วง
   - ตั้ง Due dates
   - กำหนด Acceptance criteria
   - ตั้ง Payment schedule

3. **Track Performance / ติดตามผลการดำเนินงาน**
   - ติดตาม SLA compliance
   - วัด KPIs ที่กำหนดในสัญญา
   - สร้าง Performance reports
   - แจ้งเตือนเมื่อใกล้ Deadline

4. **Process Payments / จัดการการชำระเงิน**
   - ตรวจสอบ Invoice กับ Contract terms
   - จับคู่ Invoice กับ Milestones
   - อนุมัติการชำระเงิน
   - บันทึก Payment history

5. **Handle Amendments / จัดการการแก้ไขสัญญา**
   - รับ Change order request
   - ประเมิน Impact (Cost/Timeline)
   - ทำ Amendment approval workflow
   - อัปเดต Contract document

6. **Dispute Resolution / แก้ไขข้อพิพาท**
   - บันทึก Dispute details
   - เริ่ม Escalation process
   - ดำเนิน Mediation/Arbitration
   - บันทึก Resolution outcome

7. **Compliance Review / ตรวจสอบ Compliance**
   - ตรวจสอบ Regulatory compliance ตามกำหนด
   - Audit contract execution
   - สร้าง Compliance report

---

### 7. Obligation Tracking Flow / Flow การติดตามภาระผูกพัน

```
┌─────────────────┐
│  Extract         │
│  Obligations     │
│  from Contract   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Categorize      │
│  (Financial/     │
│   Operational/   │
│   Reporting)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign Owner    │
│  & Due Date      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Reminders   │
│  & Escalation    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Monitor         │
│  Progress        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│On    │  │Over  │
│Track │  │Due   │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Escalate & Alert
   │
   ▼
┌─────────────────┐
│  Mark Complete   │
│  & Record        │
│  Evidence        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Extract Obligations / ดึงภาระผูกพันจากสัญญา**
   - AI อ่านสัญญาและดึง Obligations อัตโนมัติ
   - แยกประเภท (ฝ่ายเรา vs คู่สัญญา)
   - ระบุ Due dates และเงื่อนไข

2. **Categorize / จัดประเภท**
   - Financial: การชำระเงิน, ค่าปรับ
   - Operational: การส่งมอบงาน, SLA
   - Reporting: การส่งรายงาน, การแจ้ง
   - Compliance: การปฏิบัติตามกฎหมาย

3. **Assign Owner / มอบหมายผู้รับผิดชอบ**
   - กำหนดผู้รับผิดชอบแต่ละ Obligation
   - กำหนด Due date
   - กำหนด Priority

4. **Set Reminders / ตั้งการแจ้งเตือน**
   - แจ้งเตือนก่อน Due date (7 วัน, 3 วัน, 1 วัน)
   - ตั้ง Escalation rules (ถ้าไม่ดำเนินการ)
   - กำหนด Escalation chain

5. **Monitor Progress / ติดตามความคืบหน้า**
   - Dashboard แสดง Obligation status
   - ตรวจสอบ Completion percentage
   - แสดง Risk indicators

6. **Mark Complete / บันทึกเสร็จสิ้น**
   - ผู้รับผิดชอบ Mark complete
   - แนบ Evidence (เอกสารหลักฐาน)
   - Reviewer ตรวจสอบและ Confirm

---

### 8. Renewal & Expiry Flow / Flow การต่อสัญญาและหมดอายุ

```
┌─────────────────┐
│  Expiry Alert    │
│  (90/60/30 days) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review          │
│  Contract        │
│  Performance     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Renewal         │
│  Decision        │
└────────┬────────┘
         │
    ┌────┴─────────┐
    │      │       │
    ▼      ▼       ▼
┌──────┐┌──────┐┌──────┐
│Renew ││Amend ││Expire│
│      ││& Renew│      │
└──┬───┘└──┬───┘└──┬───┘
   │       │       │
   │       │       └──► Close Contract
   │       │
   │       └──► Negotiation Flow
   │
   ▼
┌─────────────────┐
│  Auto-Renew or   │
│  New Contract    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Records  │
│  & Notify        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Expiry Alert / แจ้งเตือนหมดอายุ**
   - ระบบแจ้งเตือนอัตโนมัติก่อนหมดอายุ
   - แจ้งเตือน 90 วัน, 60 วัน, 30 วัน
   - ส่งให้ Contract owner และ Stakeholders

2. **Review Contract Performance / ทบทวนผลการดำเนินงาน**
   - สรุป KPI / SLA performance
   - สรุป Financial summary (ค่าใช้จ่าย vs งบประมาณ)
   - สรุปปัญหาที่เกิดขึ้นระหว่างสัญญา
   - ประเมินความพึงพอใจ

3. **Renewal Decision / ตัดสินใจต่อสัญญา**
   - Renew: ต่อสัญญาเดิม
   - Amend & Renew: แก้ไขเงื่อนไขแล้วต่อ
   - Expire: ปล่อยให้หมดอายุ

4. **Auto-Renew or New Contract / ต่อสัญญาอัตโนมัติ**
   - Auto-renew: ต่อตามเงื่อนไขเดิม
   - New contract: สร้างสัญญาใหม่
   - อัปเดต Effective dates

5. **Update Records / อัปเดตข้อมูล**
   - อัปเดตสถานะสัญญา
   - อัปเดต Financial records
   - แจ้งเตือนทุกฝ่ายที่เกี่ยวข้อง
   - Archive สัญญาเดิม (ถ้าหมดอายุ)

---

## 📝 Notes / หมายเหตุ

### Legal Compliance / การปฏิบัติตามกฎหมาย
- รองรับ พ.ร.บ.ว่าด้วยธุรกรรมทางอิเล็กทรอนิกส์ พ.ศ. 2544
- รองรับ eIDAS (EU Electronic Signatures)
- เก็บ Audit trail ครบถ้วนสำหรับ Legal disputes
- Digital Certificate ต้องเป็น Qualified Electronic Signature

### Security / ความปลอดภัย
- เข้ารหัสเอกสารสัญญาด้วย AES-256
- ใช้ Digital Certificate สำหรับ Document integrity
- Role-Based Access Control (RBAC) สำหรับแต่ละสัญญา
- Audit log ทุกการเข้าถึงและแก้ไข

### Integration / การเชื่อมต่อ
- เชื่อมต่อกับ CRM สำหรับข้อมูลลูกค้า
- เชื่อมต่อกับ ERP สำหรับ Financial data
- เชื่อมต่อกับ E-Signature providers (DocuSign, Adobe Sign)
- เชื่อมต่อกับ Document Management System (DMS)

### Best Practices / แนวทางปฏิบัติที่ดี
- ใช้ Clause library เพื่อลดเวลาร่างสัญญา
- ทำ Risk scoring อัตโนมัติสำหรับทุกสัญญา
- ตั้ง SLA สำหรับ Approval process (เช่น ไม่เกิน 3 วันทำการ)
- จัดทำ Contract analytics dashboard สำหรับ Management
