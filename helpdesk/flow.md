# Help Desk / ITSM System Flow / Flow ระบบ Help Desk และ IT Service Management

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ Help Desk / ITSM ครอบคลุมกระบวนการจัดการ Ticket การมอบหมาย การแก้ไขปัญหา Knowledge Base การจัดการ SLA Change Management Incident Management และ Asset Management ออกแบบตาม ITIL Framework

---

## 🔄 Core Flows / Flow หลัก

### 1. Ticket Creation Flow / Flow การสร้าง Ticket

```
┌─────────────────────────────────────────┐
│  Customer Submits Issue via:            │
│  ┌───────┐ ┌───────┐ ┌───────┐ ┌─────┐ │
│  │ Email │ │ Chat  │ │ Phone │ │Portal│ │
│  └───┬───┘ └───┬───┘ └───┬───┘ └──┬──┘ │
│      └─────────┴─────────┴────────┘     │
└────────────────┬────────────────────────┘
                 │
                 ▼
┌─────────────────┐
│  Auto-Create    │
│  Ticket         │
│  - Generate ID  │
│  - Parse Content│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auto-Categorize│
│  (AI/Rules)     │
│  - Hardware     │
│  - Software     │
│  - Network      │
│  - Access       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Priority   │
│  (Auto/Manual)  │
│  - P1: Critical │
│  - P2: High     │
│  - P3: Medium   │
│  - P4: Low      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Match SLA      │
│  Policy         │
│  - Response Time│
│  - Resolution   │
│    Time         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send           │
│  Confirmation   │
│  to Customer    │
│  (Ticket #ID)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Route to       │
│  Assignment     │
│  Queue          │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Customer Submits Issue / ลูกค้าแจ้งปัญหา**
   - **Email**: ส่ง Email เข้า Support Address → ระบบแปลงเป็น Ticket อัตโนมัติ
   - **Chat**: แจ้งผ่าน Live Chat Widget → Agent สร้าง Ticket
   - **Phone**: โทรแจ้ง → Agent สร้าง Ticket ขณะรับสาย
   - **Portal**: Self-Service Portal → กรอกฟอร์มส่ง Ticket

2. **Auto-Create Ticket / สร้าง Ticket อัตโนมัติ**
   - Generate Ticket ID (เช่น TKT-20260001)
   - Parse เนื้อหาจาก Email/Form
   - แนบไฟล์/Screenshot ที่ส่งมา
   - Link กับ Customer Profile

3. **Auto-Categorize / จัดหมวดหมู่อัตโนมัติ**
   - ใช้ AI/ML วิเคราะห์เนื้อหา
   - ใช้ Keyword Rules
   - หมวด: Hardware / Software / Network / Access / Email / Printer
   - Sub-category: ระบุปัญหาเฉพาะ

4. **Set Priority / กำหนดลำดับความสำคัญ**
   - P1 Critical: ระบบ Production Down (Response: 15 นาที)
   - P2 High: ส่งผลกระทบต่อการทำงานหลัก (Response: 1 ชม.)
   - P3 Medium: ปัญหาทั่วไป (Response: 4 ชม.)
   - P4 Low: คำถาม/คำขอทั่วไป (Response: 8 ชม.)
   - ใช้ Impact × Urgency Matrix

5. **Match SLA Policy / จับคู่ SLA**
   - เลือก SLA ตาม Priority + Category + Customer Tier
   - กำหนด Response Time Target
   - กำหนด Resolution Time Target
   - เริ่มนับ SLA Clock

6. **Send Confirmation / ส่งยืนยัน**
   - ส่ง Email ยืนยันพร้อม Ticket Number
   - แจ้ง Estimated Response Time
   - ส่ง Link สำหรับติดตาม Status

---

### 2. Ticket Assignment Flow / Flow การมอบหมาย Ticket

```
┌─────────────────┐
│  New Ticket     │
│  in Queue       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check          │
│  Assignment     │
│  Rules          │
└────────┬────────┘
         │
    ┌────┴────────────┬─────────────┐
    │                 │             │
    ▼                 ▼             ▼
┌──────────┐  ┌───────────┐  ┌──────────┐
│Auto-Route│  │Skill-Based│  │Round     │
│(Rules)   │  │Routing    │  │Robin     │
└──┬───────┘  └──┬────────┘  └──┬───────┘
   │             │              │
   │  ┌──────────┘              │
   │  │  ┌─────────────────────┘
   │  │  │
   ▼  ▼  ▼
┌─────────────────┐
│  Check Agent    │
│  Availability   │
│  - Online?      │
│  - Capacity?    │
│  - Workload?    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Avail │  │Not Avail │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Try Next Agent
   │              or Manual Queue
   ▼
┌─────────────────┐
│  Assign Ticket  │
│  to Agent       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify Agent   │
│  (Push/Email)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  SLA Clock      │
│  Starts/Running │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check SLA      │
│  Breach Risk    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│On    │  │At Risk   │
│Track │  └──┬───────┘
└──────┘     │
             └──► Escalation
                  ► Notify Manager
                  ► Reassign
```

**ขั้นตอนการทำงาน:**

1. **New Ticket in Queue / Ticket ใหม่ใน Queue**
   - Ticket เข้า Assignment Queue
   - เรียงตาม Priority + SLA Urgency

2. **Check Assignment Rules / ตรวจสอบกฎการมอบหมาย**
   - **Auto-Route**: มอบหมายตาม Category → Team (เช่น Network Issues → Network Team)
   - **Skill-Based Routing**: มอบหมายตามความเชี่ยวชาญ (เช่น SAP Issues → SAP Specialist)
   - **Round Robin**: หมุนเวียนให้ Agent ทีละคน
   - **Load Balancing**: มอบหมายให้คนที่มี Workload น้อยสุด

3. **Check Agent Availability / ตรวจสอบความพร้อมของ Agent**
   - ตรวจสอบว่า Online หรือไม่
   - ตรวจสอบ Capacity (จำนวน Ticket ที่ถืออยู่)
   - ตรวจสอบ Schedule (ช่วงเวลาทำงาน)

4. **Assign Ticket / มอบหมาย Ticket**
   - ผูก Ticket กับ Agent
   - อัปเดต Status = Assigned
   - บันทึก Assignment Time

5. **Notify Agent / แจ้งเตือน Agent**
   - Push Notification
   - Email Notification
   - Dashboard Alert

6. **SLA Monitoring / ติดตาม SLA**
   - นับเวลา Response Time
   - นับเวลา Resolution Time
   - หยุดนับเมื่อรอ Customer Response (Paused)

7. **Escalation / ส่งต่อ**
   - ถ้า SLA ใกล้ Breach → แจ้งเตือน Agent
   - ถ้า SLA Breach → แจ้ง Manager + Reassign
   - Escalation Levels: L1 → L2 → L3 → Manager

---

### 3. Ticket Resolution Flow / Flow การแก้ไข Ticket

```
┌─────────────────┐
│  Agent Picks    │
│  Up Ticket      │
│  Status =       │
│  In Progress    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Investigate    │
│  Issue          │
│  - Read History │
│  - Check KB     │
│  - Remote Access│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add Internal   │
│  Notes          │
│  (Not visible   │
│   to Customer)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Need More      │
│  Info from      │
│  Customer?      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Yes   │  │No    │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Proceed to Fix
   ▼
┌─────────────────┐
│  Request Info   │
│  Status =       │
│  Waiting on     │
│  Customer       │
│  (SLA Paused)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Customer       │
│  Responds       │
│  (SLA Resumes)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply Fix      │
│  - Config Change│
│  - Software Fix │
│  - Replacement  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify Fix     │
│  Works          │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Fixed │  │Not   │
│      │  │Fixed │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Back to Investigate
   │              or Escalate to L2/L3
   ▼
┌─────────────────┐
│  Update         │
│  Resolution     │
│  Notes          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Status =       │
│  Resolved       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Customer       │
│  Verifies       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│OK    │  │Not OK│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Reopen Ticket
   ▼
┌─────────────────┐
│  Status = Closed│
│  Send CSAT      │
│  Survey         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Agent Picks Up Ticket / Agent รับ Ticket**
   - เปิด Ticket จาก Queue
   - Status เปลี่ยนเป็น In Progress
   - เริ่ม Response Time Clock (ถ้ายังไม่ Response)

2. **Investigate Issue / ตรวจสอบปัญหา**
   - อ่าน Ticket Description และ Customer History
   - ค้นหา Knowledge Base สำหรับ Known Issues
   - ใช้ Remote Access ตรวจสอบเครื่อง (ถ้าจำเป็น)
   - ดู Related Tickets / Similar Cases

3. **Add Internal Notes / เพิ่มบันทึกภายใน**
   - บันทึกที่ Customer มองไม่เห็น
   - ใช้แลกเปลี่ยนข้อมูลระหว่าง Agent
   - บันทึกขั้นตอนที่ทดลองแล้ว

4. **Request More Info / ขอข้อมูลเพิ่มเติม**
   - ส่ง Email/Chat ถามลูกค้า
   - Status = Waiting on Customer
   - SLA Clock หยุดชั่วคราว
   - ตั้ง Auto-Reminder ถ้าลูกค้าไม่ตอบใน 24 ชม.

5. **Apply Fix / แก้ไขปัญหา**
   - Config Change: เปลี่ยนการตั้งค่า
   - Software Fix: ติดตั้ง/อัปเดต Software
   - Hardware Replacement: เปลี่ยนอุปกรณ์
   - บันทึกสิ่งที่ทำลง Resolution Notes

6. **Verify Fix / ตรวจสอบการแก้ไข**
   - ทดสอบว่าปัญหาหายไปจริง
   - ถ้าไม่หาย → กลับไปตรวจสอบ หรือ Escalate
   - ถ้าหาย → ดำเนินการต่อ

7. **Customer Verifies / ลูกค้ายืนยัน**
   - แจ้งลูกค้าว่าแก้ไขแล้ว
   - ลูกค้ายืนยัน OK → Close
   - ลูกค้าแจ้งยังไม่ OK → Reopen

8. **Close & Survey / ปิดและส่งแบบสำรวจ**
   - Status = Closed
   - บันทึก Resolution Time
   - ส่ง CSAT Survey
   - อัปเดต Knowledge Base (ถ้าเป็นปัญหาใหม่)

---

### 4. Knowledge Base Flow / Flow ฐานความรู้

```
┌─────────────────┐
│  Identify Need  │
│  for Article    │
│  - Repeated     │
│    Issues       │
│  - New Solution │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Article │
│  - Title        │
│  - Problem      │
│  - Solution     │
│  - Steps        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Categorize     │
│  & Tag          │
│  - Category     │
│  - Tags         │
│  - Audience     │
│  (Internal/     │
│   Customer)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review &       │
│  Approve        │
│  (SME/Manager)  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Approve│ │Reject│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Revision Required
   ▼
┌─────────────────┐
│  Publish        │
│  Article        │
│  Status = Live  │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────┐
│  Usage & Discovery                  │
│  ┌─────────┐ ┌─────────┐ ┌───────┐ │
│  │Agent    │ │Customer │ │Chatbot│ │
│  │Search   │ │Self-    │ │Suggest│ │
│  │         │ │Service  │ │       │ │
│  └─────────┘ └─────────┘ └───────┘ │
└────────────────┬────────────────────┘
         │
         ▼
┌─────────────────┐
│  Track Metrics  │
│  - Views        │
│  - Helpfulness  │
│  - Deflection   │
│    Rate         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review &       │
│  Update         │
│  Periodically   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Identify Need for Article / ระบุความจำเป็นในการสร้างบทความ**
   - ปัญหาที่พบบ่อย (Top 10 Repeated Issues)
   - วิธีแก้ไขปัญหาใหม่
   - FAQ ที่ลูกค้าถามบ่อย
   - Process/Procedure Documentation

2. **Create Article / สร้างบทความ**
   - Title: ชื่อที่ค้นหาง่าย
   - Problem: อธิบายปัญหา
   - Solution: วิธีแก้ไขทีละขั้นตอน
   - Screenshots/Video (ถ้าจำเป็น)
   - Related Articles

3. **Categorize & Tag / จัดหมวดหมู่**
   - Category: Hardware, Software, Network, etc.
   - Tags: Keywords สำหรับค้นหา
   - Audience: Internal (Agent Only) หรือ Customer (Self-Service)
   - Difficulty Level: Basic, Intermediate, Advanced

4. **Review & Approve / ทบทวนและอนุมัติ**
   - Subject Matter Expert (SME) ตรวจสอบความถูกต้อง
   - Manager อนุมัติการเผยแพร่
   - ตรวจสอบ Grammar/Format

5. **Publish Article / เผยแพร่บทความ**
   - Status = Live
   - Visible ใน Knowledge Base
   - Index สำหรับ Full-Text Search

6. **Usage & Discovery / การใช้งาน**
   - Agent ค้นหาระหว่างแก้ Ticket (Auto-Suggest)
   - Customer ค้นหาจาก Self-Service Portal
   - Chatbot แนะนำบทความอัตโนมัติ

7. **Track Metrics / ติดตามผล**
   - Views: จำนวนการเข้าชม
   - Helpfulness Rating: ให้คะแนนว่ามีประโยชน์ไหม
   - Deflection Rate: จำนวน Ticket ที่ลดลงเพราะ KB

8. **Review & Update / ทบทวนและอัปเดต**
   - ทบทวนบทความเป็นระยะ (ทุก 3-6 เดือน)
   - อัปเดตข้อมูลที่เปลี่ยนแปลง
   - Archive บทความที่ไม่ใช้แล้ว

---

### 5. SLA Management Flow / Flow การจัดการ SLA

```
┌─────────────────┐
│  Define SLA     │
│  Policies       │
│  - Gold/Silver/ │
│    Bronze       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Response   │
│  & Resolution   │
│  Times per      │
│  Priority       │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────────┐
│  SLA MATRIX                             │
│                                         │
│  Priority │ Gold    │ Silver  │ Bronze  │
│  ─────────┼─────────┼─────────┼──────── │
│  P1       │ 15m/2h  │ 30m/4h  │ 1h/8h  │
│  P2       │ 30m/4h  │ 1h/8h   │ 2h/16h │
│  P3       │ 1h/8h   │ 2h/16h  │ 4h/24h │
│  P4       │ 4h/24h  │ 8h/48h  │ 8h/72h │
│  (Response Time / Resolution Time)      │
└────────────────┬────────────────────────┘
         │
         ▼
┌─────────────────┐
│  Ticket Created │
│  ► Match SLA    │
│  ► Start Clock  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Monitor SLA    │
│  Progress       │
│  - % Time Used  │
│  - Countdown    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  75% Time Used  │
│  ► Warning      │
│  Alert          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  90% Time Used  │
│  ► Critical     │
│  Alert          │
│  ► Auto-Escalate│
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Met   │  │Breached  │
│SLA   │  └──┬───────┘
└──┬───┘     │
   │         └──► Log Breach
   │              ► Notify Manager
   │              ► Penalty Calc
   ▼
┌─────────────────┐
│  SLA Dashboard  │
│  & Reporting    │
│  - % Met        │
│  - Avg Time     │
│  - Breaches     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Define SLA Policies / กำหนดนโยบาย SLA**
   - สร้าง SLA Tiers: Gold (Premium), Silver (Standard), Bronze (Basic)
   - กำหนดตาม Customer Tier / Contract
   - กำหนด Business Hours vs 24/7

2. **Set Response & Resolution Times / กำหนดเวลาตอบสนอง**
   - Response Time: เวลาที่ Agent ต้อง First Reply
   - Resolution Time: เวลาที่ต้องแก้ปัญหาเสร็จ
   - กำหนดแยกตาม Priority Level

3. **Match SLA to Ticket / จับคู่ SLA กับ Ticket**
   - ตรวจ Customer Tier
   - ตรวจ Priority
   - ตรวจ Category
   - เลือก SLA Policy ที่เหมาะสม

4. **Monitor SLA Progress / ติดตาม SLA**
   - แสดง Countdown Timer บน Ticket
   - แสดง % Time Used
   - สี Green → Yellow → Red

5. **Warning Alert (75%) / แจ้งเตือน**
   - แจ้งเตือน Agent
   - แสดงบน Dashboard
   - Email Alert

6. **Critical Alert (90%) / แจ้งเตือนวิกฤต**
   - แจ้งเตือน Agent + Manager
   - Auto-Escalate ถ้ามีกฎ
   - พิจารณา Reassign

7. **SLA Met/Breached / SLA สำเร็จ/ไม่สำเร็จ**
   - Met: บันทึกว่าทำได้ตามกำหนด
   - Breached: บันทึก Breach, แจ้ง Manager, คำนวณ Penalty (ถ้ามี)

8. **SLA Dashboard / แดชบอร์ด SLA**
   - % SLA Met (เป้าหมาย > 95%)
   - Average Response Time
   - Average Resolution Time
   - จำนวน Breaches ต่อเดือน

---

### 6. Change Management Flow / Flow การจัดการการเปลี่ยนแปลง

```
┌─────────────────┐
│  Submit Change  │
│  Request (RFC)  │
│  - Description  │
│  - Reason       │
│  - Impact       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Change Manager │
│  Reviews RFC    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Impact         │
│  Assessment     │
│  - Risk Level   │
│  - Affected     │
│    Systems      │
│  - Rollback Plan│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Classify       │
│  Change Type    │
└────────┬────────┘
         │
    ┌────┴──────────┬─────────────┐
    │               │             │
    ▼               ▼             ▼
┌──────────┐  ┌──────────┐  ┌──────────┐
│Standard  │  │Normal    │  │Emergency │
│(Pre-     │  │(CAB      │  │(Fast     │
│Approved) │  │Approval) │  │Track)    │
└──┬───────┘  └──┬───────┘  └──┬───────┘
   │             │              │
   │             ▼              │
   │   ┌─────────────────┐     │
   │   │  CAB Review     │     │
   │   │  (Change        │     │
   │   │  Advisory Board)│     │
   │   └────────┬────────┘     │
   │            │              │
   │       ┌────┴────┐        │
   │       │         │        │
   │       ▼         ▼        │
   │   ┌──────┐  ┌──────┐    │
   │   │Approve│ │Reject│    │
   │   └──┬───┘  └──┬───┘    │
   │      │         │         │
   │      │    Return to      │
   │      │    Requester      │
   │      │                   │
   ▼      ▼                   ▼
┌─────────────────┐
│  Schedule       │
│  Implementation │
│  - Date/Time    │
│  - Maintenance  │
│    Window       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Implement      │
│  Change         │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Success│ │Failed│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Execute Rollback Plan
   ▼
┌─────────────────┐
│  Post-          │
│  Implementation │
│  Review (PIR)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Close Change   │
│  Record         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Submit Change Request / ส่งคำขอเปลี่ยนแปลง**
   - กรอก RFC (Request for Change) Form
   - อธิบายการเปลี่ยนแปลง
   - ระบุเหตุผลและประโยชน์
   - ระบุ Impact/Risk

2. **Change Manager Reviews / ผู้จัดการทบทวน**
   - ตรวจสอบความสมบูรณ์ของ RFC
   - ตรวจสอบ Conflict กับ Change อื่น
   - กำหนด Risk Level

3. **Impact Assessment / ประเมินผลกระทบ**
   - Risk Level: Low / Medium / High / Critical
   - ระบุระบบที่ได้รับผลกระทบ
   - เตรียม Rollback Plan
   - ประเมินเวลาที่ใช้

4. **Classify Change Type / จำแนกประเภท**
   - Standard: Pre-Approved (เช่น Routine Maintenance)
   - Normal: ต้องผ่าน CAB Approval
   - Emergency: Fast Track สำหรับเหตุฉุกเฉิน

5. **CAB Review / CAB ทบทวน**
   - CAB (Change Advisory Board) ประชุม
   - ทบทวน Risk, Impact, Rollback Plan
   - Vote: Approve / Reject / Defer

6. **Schedule Implementation / วางแผนดำเนินการ**
   - กำหนดวันเวลา (ควรเป็น Maintenance Window)
   - แจ้ง Stakeholders
   - เตรียม Resources

7. **Implement Change / ดำเนินการเปลี่ยนแปลง**
   - ทำตามแผนที่กำหนด
   - ถ้าสำเร็จ → ดำเนินต่อ
   - ถ้าล้มเหลว → Execute Rollback Plan

8. **Post-Implementation Review / ทบทวนหลังดำเนินการ**
   - ตรวจสอบว่า Change ทำงานถูกต้อง
   - บันทึก Lessons Learned
   - อัปเดต CMDB (Configuration Management Database)

---

### 7. Incident Management Flow / Flow การจัดการ Incident

```
┌─────────────────┐
│  Detect         │
│  Incident       │
│  - Monitoring   │
│  - User Report  │
│  - Auto-Alert   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Log Incident   │
│  - Description  │
│  - Time Detected│
│  - Affected     │
│    Services     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Classify       │
│  Severity       │
│  - SEV1: Major  │
│    Outage       │
│  - SEV2: Partial│
│    Outage       │
│  - SEV3: Minor  │
│  - SEV4: Warning│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assemble       │
│  Incident Team  │
│  (based on      │
│   Severity)     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────────┐  ┌──────────┐
│SEV1/SEV2 │  │SEV3/SEV4 │
│War Room  │  │Normal    │
│Activated │  │Process   │
└──┬───────┘  └──┬───────┘
   │             │
   └──────┬──────┘
          │
          ▼
┌─────────────────┐
│  Diagnose       │
│  Root Cause     │
│  - Log Analysis │
│  - Metric Check │
│  - Timeline     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply Fix /    │
│  Workaround     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify         │
│  Service        │
│  Restored       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Communicate    │
│  Resolution     │
│  to Stakeholders│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Close Incident │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Post-Mortem    │
│  - Root Cause   │
│  - Timeline     │
│  - Action Items │
│  - Prevention   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Detect Incident / ตรวจพบ Incident**
   - Monitoring System แจ้งเตือน (Prometheus, Datadog)
   - User รายงาน
   - Auto-Alert จาก Health Check
   - APM ตรวจจับ Anomaly

2. **Log Incident / บันทึก Incident**
   - บรรยาย Incident
   - บันทึกเวลาที่ตรวจพบ
   - ระบุ Services ที่ได้รับผลกระทบ
   - สร้าง Incident ID

3. **Classify Severity / จัดระดับความรุนแรง**
   - SEV1: ระบบหลัก Down ทั้งหมด (เช่น Production Down)
   - SEV2: ระบบหลักทำงานผิดปกติบางส่วน
   - SEV3: ปัญหาเล็กน้อยไม่กระทบหลัก
   - SEV4: Warning/Informational

4. **Assemble Incident Team / รวมทีม**
   - SEV1/SEV2: เปิด War Room, แจ้ง On-Call + Managers
   - SEV3/SEV4: มอบหมายให้ Agent ที่เกี่ยวข้อง
   - กำหนด Incident Commander

5. **Diagnose Root Cause / วินิจฉัยสาเหตุ**
   - วิเคราะห์ Logs
   - ตรวจสอบ Metrics/Dashboards
   - สร้าง Timeline ของเหตุการณ์
   - ระบุ Root Cause เบื้องต้น

6. **Apply Fix/Workaround / แก้ไข**
   - Workaround: แก้ชั่วคราวให้ใช้งานได้ก่อน
   - Permanent Fix: แก้ถาวร (อาจเป็น Change Request)

7. **Verify Service Restored / ยืนยันกลับมาปกติ**
   - ตรวจสอบ Service Health
   - ตรวจสอบ Metrics กลับสู่ปกติ
   - ทดสอบ End-to-End

8. **Post-Mortem / ทบทวนหลังเหตุการณ์**
   - เขียน Root Cause Analysis
   - สร้าง Timeline สมบูรณ์
   - กำหนด Action Items ป้องกัน
   - แชร์ให้ทีมเรียนรู้ (Blameless Post-Mortem)

---

### 8. Asset Management Flow / Flow การจัดการทรัพย์สิน IT

```
┌─────────────────┐
│  Procure /      │
│  Receive Asset  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Register Asset │
│  in CMDB        │
│  - Asset Tag    │
│  - Serial Number│
│  - Model/Specs  │
│  - Purchase Date│
│  - Warranty     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign Asset   │
│  to User /      │
│  Location       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  User           │
│  Acknowledges   │
│  Receipt        │
│  (Digital Sign) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Asset In Use   │
│  Status = Active│
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────┐
│  Lifecycle Tracking                 │
│  ┌─────────┐ ┌─────────┐ ┌───────┐ │
│  │Software │ │Hardware │ │Warranty│ │
│  │Updates  │ │Maint.   │ │Track  │ │
│  └─────────┘ └─────────┘ └───────┘ │
└────────────────┬────────────────────┘
         │
         ▼
┌─────────────────┐
│  Scheduled      │
│  Maintenance    │
│  - Update SW    │
│  - Check HW     │
│  - Audit        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Asset Transfer │
│  (Change User / │
│   Location)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  End of Life    │
│  Decision       │
└────────┬────────┘
         │
    ┌────┴────────────┐
    │                 │
    ▼                 ▼
┌──────────┐  ┌───────────┐
│Recycle / │  │Decommission│
│Repurpose │  │& Dispose   │
└──┬───────┘  └──┬────────┘
   │             │
   └──────┬──────┘
          │
          ▼
┌─────────────────┐
│  Data Wipe      │
│  (Certified)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update CMDB    │
│  Status =       │
│  Decommissioned │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Procure/Receive Asset / จัดซื้อ/รับทรัพย์สิน**
   - จัดซื้อผ่านระบบ Procurement
   - รับอุปกรณ์ตรวจสอบตาม PO
   - ตรวจสอบสภาพสินค้า

2. **Register Asset / ลงทะเบียนทรัพย์สิน**
   - ติด Asset Tag (Barcode/QR Code)
   - บันทึก Serial Number, Model, Specs
   - บันทึก Purchase Date, Price, Vendor
   - บันทึก Warranty Period
   - เพิ่มใน CMDB (Configuration Management Database)

3. **Assign Asset / มอบหมายทรัพย์สิน**
   - มอบหมายให้ User หรือ Location
   - บันทึก Assignment Date
   - สร้าง Assignment Record

4. **User Acknowledges / ผู้ใช้รับทราบ**
   - ผู้ใช้ลงนามรับอุปกรณ์ (Digital Signature)
   - ยอมรับเงื่อนไขการใช้งาน

5. **Asset In Use / ทรัพย์สินใช้งาน**
   - Status = Active
   - Track Software Installed
   - Track Hardware Health

6. **Lifecycle Tracking / ติดตามตลอดอายุการใช้งาน**
   - Software Updates: ติดตั้ง Patch/Update
   - Hardware Maintenance: ตรวจเช็คเป็นระยะ
   - Warranty Tracking: แจ้งเตือนก่อน Warranty หมด

7. **Scheduled Maintenance / บำรุงรักษาตามกำหนด**
   - Update Software/Firmware
   - ตรวจสอบ Hardware
   - Asset Audit (ตรวจนับ)

8. **Asset Transfer / โอนย้ายทรัพย์สิน**
   - เปลี่ยน User ผู้ถือครอง
   - ย้าย Location
   - บันทึกประวัติการโอนย้าย

9. **End of Life / สิ้นสุดอายุการใช้งาน**
   - Recycle/Repurpose: นำไปใช้ใหม่
   - Decommission & Dispose: ปลดระวางและทำลาย
   - Data Wipe: ลบข้อมูลอย่างปลอดภัย (Certified)

10. **Update CMDB / อัปเดตฐานข้อมูล**
    - Status = Decommissioned
    - บันทึก Disposal Date และ Method
    - เก็บ Certificate of Destruction

---

## 📝 Notes / หมายเหตุ

### ITIL Framework / กรอบ ITIL

- **Incident Management**: จัดการเหตุการณ์ที่กระทบบริการ
- **Problem Management**: หาสาเหตุรากเหง้าเพื่อป้องกัน
- **Change Management**: ควบคุมการเปลี่ยนแปลง
- **Service Level Management**: จัดการ SLA
- **Asset & Configuration Management**: จัดการทรัพย์สิน IT

### Self-Service Portal Best Practices / แนวปฏิบัติ Self-Service

- ออกแบบ Portal ให้ใช้ง่าย
- รวม Knowledge Base เข้ากับ Portal
- ให้ Customer ติดตามสถานะ Ticket ได้
- แนะนำบทความก่อนสร้าง Ticket (Ticket Deflection)

### Automation Opportunities / โอกาสทำ Automation

- Auto-Categorize Ticket ด้วย AI/ML
- Auto-Response สำหรับปัญหาที่พบบ่อย
- Auto-Escalation ตาม SLA Rules
- Chatbot สำหรับ L0 Support
- Auto-Reset Password

### Integration Points / จุดเชื่อมต่อ

- **Email**: รับ/ส่ง Ticket ผ่าน Email
- **Chat**: Live Chat, Microsoft Teams, Slack
- **Monitoring**: Prometheus, Datadog, PagerDuty
- **CMDB**: ServiceNow, JIRA Service Management
- **SSO**: Active Directory, LDAP, SAML

### Performance Optimization / การเพิ่มประสิทธิภาพ

- ใช้ Full-Text Search สำหรับ Knowledge Base (Elasticsearch)
- ใช้ Redis Cache สำหรับ SLA Countdown
- ใช้ WebSocket สำหรับ Real-time Ticket Updates
- ใช้ Background Jobs สำหรับ SLA Monitoring
- ใช้ Database Index สำหรับ Ticket Query ที่ใช้บ่อย

---

**Last Updated:** February 24, 2026
