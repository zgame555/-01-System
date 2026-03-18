# CRM System Flow / Flow ระบบ CRM

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ CRM ครอบคลุมกระบวนการสำคัญต่างๆ ตั้งแต่การจัดการ Lead การขาย การบริการลูกค้า และการวิเคราะห์ข้อมูล

---

## 🔄 Core Flows / Flow หลัก

### 1. Lead Management Flow / Flow การจัดการ Lead

```
┌─────────────────┐
│  Lead Capture   │
│  (Website/Form) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Lead    │
│  Record         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Duplicate      │
│  Detection      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│New   │ │Duplicate│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Merge with Existing
   │
   ▼
┌─────────────────┐
│  Lead Scoring   │
│  Calculation    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auto Assign    │
│  Lead           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send           │
│  Notification   │
│  to Owner       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Trigger        │
│  Workflow       │
│  (Email/SMS)    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Lead Capture / การจับ Lead**
   - รับข้อมูลจาก Website Form
   - รับข้อมูลจาก Landing Page
   - รับข้อมูลจาก Event/Exhibition
   - รับข้อมูลจาก Social Media

2. **Create Lead Record / สร้างบันทึก Lead**
   - บันทึกข้อมูลส่วนตัว (ชื่อ, อีเมล, เบอร์โทร)
   - บันทึก Lead Source
   - ตั้งค่า Lead Status = New

3. **Duplicate Detection / ตรวจจับ Lead ซ้ำ**
   - ตรวจสอบ Email ซ้ำ
   - ตรวจสอบ Phone ซ้ำ
   - ตรวจสอบชื่อ-นามสกุลซ้ำ

4. **Lead Scoring Calculation / การคำนวณคะแนน Lead**
   - คำนวณจาก Lead Source
   - คำนวณจากข้อมูลที่กรอก
   - คำนวณจากพฤติกรรม (Website Visit, Email Open)
   - กำหนด Lead Quality (Hot/Warm/Cold)

5. **Auto Assign Lead / มอบหมาย Lead อัตโนมัติ**
   - ใช้ Assignment Rules
   - มอบหมายตาม Territory
   - มอบหมายตาม Round Robin
   - มอบหมายตาม Lead Source

6. **Send Notification / ส่งการแจ้งเตือน**
   - ส่ง Email แจ้งเตือน Owner
   - ส่ง Push Notification
   - ส่ง SMS (ถ้าเป็น Hot Lead)

7. **Trigger Workflow / เรียกใช้ Workflow**
   - ส่ง Welcome Email
   - ส่ง Drip Campaign
   - สร้าง Follow-up Task

---

### 2. Lead to Opportunity Conversion Flow / Flow การแปลง Lead เป็น Opportunity

```
┌─────────────────┐
│  Sales Rep      │
│  Qualifies Lead │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Lead     │
│  Status         │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Qualified│ │Not   │
│         │ │Qualified│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Update Status = Disqualified
   │
   ▼
┌─────────────────┐
│  Convert Lead   │
│  to Contact     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create/Find    │
│  Account        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create         │
│  Opportunity    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Initial    │
│  Stage          │
│  (Qualification)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Link Contact   │
│  to Account     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Initial │
│  Activity       │
│  (Call/Meeting) │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Sales Rep Qualifies Lead / พนักงานขายคัดกรอง Lead**
   - ตรวจสอบความต้องการ
   - ตรวจสอบ Budget
   - ตรวจสอบ Authority
   - ตรวจสอบ Timeline (BANT Framework)

2. **Check Lead Status / ตรวจสอบสถานะ Lead**
   - ตรวจสอบว่า Lead ยังไม่ถูก Convert
   - ตรวจสอบว่า Lead ไม่ถูก Disqualify

3. **Convert Lead to Contact / แปลง Lead เป็น Contact**
   - สร้าง Contact Record
   - คัดลอกข้อมูลจาก Lead
   - ตั้งค่า Contact Status = Active

4. **Create/Find Account / สร้าง/ค้นหาบัญชี**
   - ค้นหาว่ามี Account อยู่แล้วหรือไม่
   - สร้าง Account ใหม่ถ้าไม่มี
   - Link Contact กับ Account

5. **Create Opportunity / สร้าง Opportunity**
   - ตั้งชื่อ Opportunity
   - กำหนด Amount
   - กำหนด Close Date
   - กำหนด Probability

6. **Set Initial Stage / ตั้งค่า Stage เริ่มต้น**
   - Stage = Qualification
   - Probability = 20%

7. **Link Contact to Account / เชื่อม Contact กับ Account**
   - ตั้งค่า Primary Contact
   - Link Relationships

8. **Create Initial Activity / สร้างกิจกรรมเริ่มต้น**
   - สร้าง Call Log
   - สร้าง Meeting
   - สร้าง Follow-up Task

---

### 3. Sales Pipeline Flow / Flow ไปป์ไลน์การขาย

```
┌─────────────────┐
│  Opportunity    │
│  Created        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Stage:         │
│  Qualification  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Activities:    │
│  - Needs        │
│    Analysis     │
│  - Demo         │
│  - Proposal     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Move to Next   │
│  Stage          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Stage:         │
│  Proposal       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Activities:    │
│  - Negotiation  │
│  - Contract     │
│    Review       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Won   │ │Lost   │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Update Status = Closed Lost
   │                └──► Record Loss Reason
   │
   ▼
┌─────────────────┐
│  Stage:         │
│  Closed Won     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Quote   │
│  / Order        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Account │
│  Revenue        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create         │
│  Renewal        │
│  Opportunity    │
│  (if applicable)│
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Opportunity Created / สร้าง Opportunity**
   - Stage = Qualification
   - Probability = 20%
   - กำหนด Owner

2. **Stage: Qualification / ขั้นตอนการคัดกรอง**
   - วิเคราะห์ความต้องการ
   - ตรวจสอบ Budget
   - ตรวจสอบ Decision Makers
   - กำหนด Timeline

3. **Activities / กิจกรรม**
   - Needs Analysis Meeting
   - Product Demo
   - Proposal Presentation

4. **Move to Next Stage / ย้ายไป Stage ถัดไป**
   - อัปเดต Stage
   - อัปเดต Probability
   - อัปเดต Expected Revenue

5. **Stage: Proposal / ขั้นตอนเสนอราคา**
   - ส่ง Proposal
   - Negotiation
   - Contract Review

6. **Won/Lost / ชนะ/แพ้**
   - ถ้า Won: อัปเดต Status = Closed Won
   - ถ้า Lost: อัปเดต Status = Closed Lost, บันทึก Loss Reason

7. **Create Quote/Order / สร้างใบเสนอราคา/คำสั่งซื้อ**
   - สร้าง Quote
   - Convert เป็น Order
   - ส่ง Invoice

8. **Update Account Revenue / อัปเดตรายได้บัญชี**
   - อัปเดต Total Revenue
   - อัปเดต Last Purchase Date

9. **Create Renewal Opportunity / สร้าง Opportunity ต่ออายุ**
   - สร้าง Opportunity ใหม่สำหรับ Renewal
   - กำหนด Close Date = Contract End Date

---

### 4. Case/Ticket Management Flow / Flow การจัดการ Case/Ticket

```
┌─────────────────┐
│  Customer       │
│  Creates Case   │
│  (Email/Chat)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auto Create    │
│  Ticket         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Categorize     │
│  Ticket         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Priority   │
│  (Auto/Manual)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auto Assign    │
│  to Agent       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Agent          │
│  Responds       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Status  │
│  = In Progress  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Resolution     │
│  Process        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Resolved│ │Escalate│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Assign to Senior Agent
   │
   ▼
┌─────────────────┐
│  Customer       │
│  Confirms       │
│  Resolution     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Yes   │ │No     │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Reopen Ticket
   │
   ▼
┌─────────────────┐
│  Close Ticket   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Survey    │
│  (CSAT)         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Customer Creates Case / ลูกค้าสร้าง Case**
   - ผ่าน Email
   - ผ่าน Live Chat
   - ผ่าน Phone
   - ผ่าน Portal

2. **Auto Create Ticket / สร้าง Ticket อัตโนมัติ**
   - สร้าง Ticket Number
   - ตั้งค่า Status = New
   - Link กับ Contact/Account

3. **Categorize Ticket / จัดหมวดหมู่ Ticket**
   - Technical Issue
   - Billing Question
   - Feature Request
   - Complaint

4. **Set Priority / ตั้งค่าความสำคัญ**
   - Low/Normal/High/Urgent
   - ใช้ Priority Rules
   - ใช้ SLA Rules

5. **Auto Assign to Agent / มอบหมายให้ Agent อัตโนมัติ**
   - ใช้ Assignment Rules
   - Round Robin
   - Skill-based Routing
   - Load Balancing

6. **Agent Responds / Agent ตอบกลับ**
   - อ่าน Ticket
   - ตรวจสอบ History
   - ตอบกลับลูกค้า

7. **Update Status = In Progress / อัปเดตสถานะ = กำลังดำเนินการ**
   - อัปเดต Status
   - เริ่มนับเวลา Response Time

8. **Resolution Process / กระบวนการแก้ปัญหา**
   - วิเคราะห์ปัญหา
   - หาทางแก้ไข
   - ทดสอบการแก้ไข

9. **Resolved/Escalate / แก้ไขแล้ว/ส่งต่อ**
   - ถ้า Resolved: อัปเดต Status = Resolved
   - ถ้า Escalate: ส่งต่อให้ Senior Agent

10. **Customer Confirms Resolution / ลูกค้ายืนยันการแก้ไข**
    - ส่งการยืนยันให้ลูกค้า
    - รอการตอบกลับ

11. **Close Ticket / ปิด Ticket**
    - อัปเดต Status = Closed
    - บันทึก Resolution Time
    - อัปเดต SLA Metrics

12. **Send Survey (CSAT) / ส่งแบบสำรวจความพึงพอใจ**
    - ส่ง CSAT Survey
    - บันทึก Customer Satisfaction Score

---

### 5. Campaign Management Flow / Flow การจัดการแคมเปญ

```
┌─────────────────┐
│  Create         │
│  Campaign       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define Target  │
│  Audience       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Email   │
│  Template       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Schedule       │
│  Campaign       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Test Send      │
│  (Optional)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Launch         │
│  Campaign       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Emails    │
│  to Audience    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Track          │
│  Performance    │
│  - Open Rate    │
│  - Click Rate   │
│  - Bounce Rate  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Report         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Campaign / สร้างแคมเปญ**
   - ตั้งชื่อแคมเปญ
   - กำหนด Campaign Type
   - กำหนด Start/End Date

2. **Define Target Audience / กำหนดกลุ่มเป้าหมาย**
   - เลือกจาก Segment
   - ใช้ Filters (Industry, Location, etc.)
   - กำหนดจำนวนผู้รับ

3. **Create Email Template / สร้างเทมเพลตอีเมล**
   - ใช้ Email Builder
   - เพิ่ม Personalization
   - เพิ่ม CTA Button

4. **Schedule Campaign / กำหนดเวลาแคมเปญ**
   - กำหนด Send Date/Time
   - กำหนด Timezone
   - ตั้งค่า Recurrence (ถ้ามี)

5. **Test Send / ทดสอบส่ง** (ถ้าต้องการ)
   - ส่งทดสอบให้ทีม
   - ตรวจสอบ Format
   - ตรวจสอบ Links

6. **Launch Campaign / เปิดแคมเปญ**
   - อนุมัติแคมเปญ
   - เริ่มส่งอีเมล

7. **Send Emails to Audience / ส่งอีเมลให้กลุ่มเป้าหมาย**
   - ส่งตาม Schedule
   - ใช้ Email Service Provider
   - Handle Bounces

8. **Track Performance / ติดตามผลการดำเนินงาน**
   - Open Rate
   - Click Rate
   - Bounce Rate
   - Unsubscribe Rate
   - Conversion Rate

9. **Generate Report / สร้างรายงาน**
   - Campaign Performance Report
   - ROI Analysis
   - Engagement Metrics

---

### 6. Activity Management Flow / Flow การจัดการกิจกรรม

```
┌─────────────────┐
│  Create         │
│  Activity       │
│  (Call/Meeting) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Link to        │
│  Record         │
│  (Lead/Opp)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Reminder   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send           │
│  Invitation     │
│  (if Meeting)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Reminder       │
│  Notification   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Activity       │
│  Occurs         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Log Results    │
│  - Notes        │
│  - Outcome      │
│  - Next Steps   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create         │
│  Follow-up      │
│  Activity       │
│  (if needed)    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Activity / สร้างกิจกรรม**
   - เลือก Activity Type (Call/Email/Meeting/Task)
   - กำหนด Subject
   - กำหนด Date/Time

2. **Link to Record / เชื่อมกับ Record**
   - Link กับ Lead
   - Link กับ Opportunity
   - Link กับ Contact/Account

3. **Set Reminder / ตั้งการแจ้งเตือน**
   - กำหนดเวลา Reminder
   - ตั้งค่า Notification

4. **Send Invitation / ส่งคำเชิญ** (ถ้าเป็น Meeting)
   - ส่ง Calendar Invite
   - ส่ง Email Invitation

5. **Reminder Notification / การแจ้งเตือน**
   - ส่ง Push Notification
   - ส่ง Email Reminder
   - ส่ง SMS (ถ้าตั้งค่า)

6. **Activity Occurs / กิจกรรมเกิดขึ้น**
   - ทำการ Call
   - จัด Meeting
   - ส่ง Email

7. **Log Results / บันทึกผลลัพธ์**
   - บันทึก Notes
   - บันทึก Outcome
   - บันทึก Next Steps

8. **Create Follow-up Activity / สร้างกิจกรรมติดตาม**
   - สร้าง Follow-up Task
   - กำหนด Due Date

---

## 📊 Reporting & Analytics Flows / Flow การรายงานและการวิเคราะห์

### Sales Report Generation Flow / Flow การสร้างรายงานการขาย

```
┌─────────────────┐
│  User Requests  │
│  Report         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Report  │
│  Type           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Filters    │
│  - Date Range   │
│  - Owner        │
│  - Stage        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Query          │
│  Database       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Metrics        │
│  - Revenue      │
│  - Win Rate     │
│  - Pipeline     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Report         │
│  (Chart/Table)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Export         │
│  (PDF/Excel)    │
└─────────────────┘
```

---

## 🔄 Workflow Automation Flow / Flow การทำงานอัตโนมัติ

### Workflow Trigger Flow / Flow การเรียกใช้ Workflow

```
┌─────────────────┐
│  Event Occurs   │
│  (Record Create │
│  / Update)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check          │
│  Workflow Rules │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Evaluate       │
│  Conditions     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Match │ │No Match│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Do Nothing
   │
   ▼
┌─────────────────┐
│  Execute        │
│  Actions        │
│  - Send Email   │
│  - Create Task  │
│  - Update Field │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Log Workflow   │
│  Execution      │
└─────────────────┘
```

---

## 📝 Notes / หมายเหตุ

### Best Practices / วิธีปฏิบัติที่ดี

- **Lead Scoring**: อัปเดตคะแนน Lead อย่างสม่ำเสมอ
- **Pipeline Management**: ตรวจสอบ Pipeline เป็นประจำ
- **Activity Tracking**: บันทึกทุกกิจกรรมที่เกี่ยวข้อง
- **Follow-up**: สร้าง Follow-up Tasks ทันทีหลังกิจกรรม

### Integration Points / จุดเชื่อมต่อ

- **Email Integration**: เชื่อมต่อกับ Email Provider
- **Calendar Integration**: เชื่อมต่อกับ Google Calendar/Outlook
- **Phone Integration**: เชื่อมต่อกับ Phone System
- **Marketing Automation**: เชื่อมต่อกับ Marketing Tools

### Performance Optimization / การเพิ่มประสิทธิภาพ

- ใช้ Cache สำหรับข้อมูลที่เข้าถึงบ่อย
- ใช้ Index สำหรับ Database Queries
- ใช้ Pagination สำหรับรายการยาว
- ใช้ Background Jobs สำหรับงานที่ใช้เวลานาน

---

**Last Updated:** January 21, 2025

