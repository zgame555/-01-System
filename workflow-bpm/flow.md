# Workflow / BPM System Flow / Flow ระบบจัดการกระบวนการทางธุรกิจ

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ Workflow / BPM (Business Process Management) ครอบคลุมกระบวนการสำคัญตั้งแต่การออกแบบ Process, การ Trigger Workflow, การมอบหมายงาน, การอนุมัติ, การแยก Branch เงื่อนไข, การทำงานแบบขนาน, Escalation & SLA, Human Task, Error Handling, Process Monitoring และ Version Management

> **หมายเหตุ:** ระบบ Workflow / BPM ออกแบบตามมาตรฐาน BPMN 2.0 (Business Process Model and Notation) เพื่อให้สามารถแลกเปลี่ยน Process Definition กับระบบอื่นได้ และรองรับการขยายตัวในระดับ Enterprise

---

## 🔄 Core Flows / Flow หลัก

### 1. Process Design Flow / Flow การออกแบบกระบวนการ

```
┌─────────────────┐
│  Create New     │
│  Process        │
│  Definition     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Open BPMN      │
│  Visual Editor  │
│  (Drag & Drop)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define Steps   │
│  - Start Event  │
│  - User Task    │
│  - Service Task │
│  - End Event    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Conditions  │
│  & Gateways     │
│  - XOR Gateway  │
│  - AND Gateway  │
│  - OR Gateway   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign Roles   │
│  & Permissions  │
│  - Task Owner   │
│  - Candidate    │
│    Group        │
│  - Escalation   │
│    Target       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Configure      │
│  Forms & Fields │
│  - Input Form   │
│  - Output Map   │
│  - Validations  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Process        │
│  Definition     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Show Validation Errors
   │              (Missing Connection,
   │               Unreachable Node,
   │               Invalid Gateway)
   ▼
┌─────────────────┐
│  Save as Draft  │
│  Version        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Process Ready  │
│  for Testing /  │
│  Deployment     │
└─────────────────┘
```

**ขั้นตอนการทำงาน / Steps:**

1. **สร้าง Process Definition ใหม่ / Create New Process Definition**
   - ตั้งชื่อ Process, กำหนด Category, ระบุ Description
   - เลือก Template สำเร็จรูป หรือ สร้างจาก Blank

2. **เปิด Visual Editor แบบ Drag & Drop / Open BPMN Visual Editor**
   - แสดง Canvas พร้อม Palette ของ BPMN Elements
   - รองรับ Zoom, Pan, Undo/Redo, Grid Snap

3. **กำหนดขั้นตอน / Define Steps**
   - วาง Start Event, User Task, Service Task, Script Task, End Event
   - ลากเส้นเชื่อม (Sequence Flow) ระหว่าง Node

4. **ตั้ง Conditions & Gateways / Set Conditions**
   - ใส่ Expression ที่ Gateway เช่น `amount > 10000`
   - เลือกประเภท: XOR (เลือก 1), AND (ทุกทาง), OR (อย่างน้อย 1)

5. **มอบหมาย Roles & Permissions / Assign Roles**
   - กำหนด Assignee หรือ Candidate Group ในแต่ละ Task
   - ตั้ง Escalation Target เมื่อหมดเวลา

6. **ตั้งค่า Forms & Fields / Configure Forms**
   - สร้างฟอร์มรับข้อมูลสำหรับแต่ละ User Task
   - Map ข้อมูลระหว่าง Step (Input/Output Mapping)

7. **ตรวจสอบความถูกต้อง / Validate Process Definition**
   - ตรวจว่ามี Start Event และ End Event
   - ตรวจว่าทุก Node สามารถเข้าถึงได้ (No orphan)
   - ตรวจว่า Gateway มี Condition ครบทุก Path

8. **บันทึกเป็น Draft Version / Save as Draft**
   - บันทึก BPMN XML + Metadata
   - สร้าง Version Number อัตโนมัติ

---

### 2. Workflow Trigger Flow / Flow การเริ่มต้นกระบวนการ

```
┌─────────────────┐
│  Trigger        │
│  Source         │
└────────┬────────┘
         │
    ┌────┼─────────┬──────────┬──────────┐
    │    │         │          │          │
    ▼    ▼         ▼          ▼          ▼
┌──────┐┌──────┐┌───────┐┌───────┐┌───────┐
│Manual││Event ││Schedule││  API  ││Webhook│
│Trigger││Trigger││Trigger││Trigger││Trigger│
└──┬───┘└──┬───┘└──┬────┘└──┬────┘└──┬────┘
   │       │       │        │        │
   │       │       │        │        │
   └───────┴───────┴────┬───┴────────┘
                        │
                        ▼
               ┌─────────────────┐
               │  Resolve        │
               │  Process        │
               │  Definition     │
               │  (Latest Version)│
               └────────┬────────┘
                        │
                        ▼
               ┌─────────────────┐
               │  Validate       │
               │  Input Data     │
               │  & Permissions  │
               └────────┬────────┘
                        │
                   ┌────┴────┐
                   │         │
                   ▼         ▼
               ┌──────┐  ┌──────┐
               │Valid │  │Invalid│
               └──┬───┘  └──┬───┘
                  │         │
                  │         └──► Return Error
                  │              (Invalid Payload /
                  │               No Permission)
                  ▼
               ┌─────────────────┐
               │  Create Process │
               │  Instance       │
               │  (instanceId,   │
               │   status:       │
               │   RUNNING)      │
               └────────┬────────┘
                        │
                        ▼
               ┌─────────────────┐
               │  Initialize     │
               │  Variables &    │
               │  Context        │
               └────────┬────────┘
                        │
                        ▼
               ┌─────────────────┐
               │  Execute Start  │
               │  Event ► Move   │
               │  to First Step  │
               └─────────────────┘
```

**ขั้นตอนการทำงาน / Steps:**

1. **รับ Trigger จากแหล่งต่างๆ / Receive Trigger from Source**
   - **Manual Trigger:** ผู้ใช้คลิก "Start Process" จาก UI
   - **Event Trigger:** ระบบอื่นส่ง Event เช่น `order.created`, `employee.onboarded`
   - **Schedule Trigger:** Cron-based เช่น ทุกวันจันทร์ 09:00 หรือ ทุกสิ้นเดือน
   - **API Trigger:** เรียกผ่าน REST API `POST /api/v1/workflows/{processId}/start`
   - **Webhook Trigger:** รับ HTTP callback จากระบบภายนอก

2. **หา Process Definition ที่ต้องใช้ / Resolve Process Definition**
   - ดึง Latest Deployed Version ของ Process
   - ตรวจว่า Process ยังเปิดใช้งานอยู่ (status = ACTIVE)

3. **ตรวจสอบข้อมูลและสิทธิ์ / Validate Input & Permissions**
   - ตรวจ Payload ตาม Schema ที่กำหนดใน Process
   - ตรวจว่า Trigger Source มีสิทธิ์เริ่ม Process นี้

4. **สร้าง Process Instance / Create Process Instance**
   - สร้าง Record ใน `process_instances` table
   - กำหนด `instanceId` (UUID), `status = RUNNING`

5. **เตรียมตัวแปรและ Context / Initialize Variables**
   - Set ค่า Input Variables จาก Trigger Payload
   - Set ค่า System Variables (triggeredBy, triggeredAt, instanceId)

6. **เริ่มทำงาน / Execute Start Event**
   - ย้ายไป Step แรกหลัง Start Event
   - Emit event `workflow.instance.started`

---

### 3. Task Assignment Flow / Flow การมอบหมายงาน

```
┌─────────────────┐
│  Task Created   │
│  (from Process  │
│   Engine)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Read Assignment│
│  Strategy from  │
│  Task Config    │
└────────┬────────┘
         │
    ┌────┼────────┬──────────┬──────────┐
    │    │        │          │          │
    ▼    ▼        ▼          ▼          ▼
┌──────┐┌──────┐┌────────┐┌────────┐┌────────┐
│Auto- ││Round ││  Load  ││Manual  ││Rule-   │
│Assign││Robin ││Balance ││Assign  ││Based   │
│by Rule│      ││        ││        ││        │
└──┬───┘└──┬───┘└──┬─────┘└──┬─────┘└──┬─────┘
   │       │       │         │         │
   └───────┴───────┴────┬────┴─────────┘
                        │
                        ▼
               ┌─────────────────┐
               │  Check          │
               │  Assignee       │
               │  Availability   │
               └────────┬────────┘
                        │
                   ┌────┴────┐
                   │         │
                   ▼         ▼
               ┌──────┐  ┌──────────┐
               │Avail-│  │Unavailable│
               │able  │  │(OOO/Full)│
               └──┬───┘  └──┬───────┘
                  │         │
                  │         └──► Reassign or
                  │              Queue Task
                  ▼
               ┌─────────────────┐
               │  Assign Task    │
               │  to User        │
               │  (assigneeId)   │
               └────────┬────────┘
                        │
                        ▼
               ┌─────────────────┐
               │  Send Task      │
               │  Notification   │
               │  - Push / Email │
               │  - In-App Inbox │
               └────────┬────────┘
                        │
                        ▼
               ┌─────────────────┐
               │  Start SLA      │
               │  Timer for Task │
               └────────┬────────┘
                        │
                        ▼
               ┌─────────────────┐
               │  Task Appears   │
               │  in Assignee's  │
               │  Task Inbox     │
               └─────────────────┘
```

**ขั้นตอนการทำงาน / Steps:**

1. **สร้าง Task จาก Process Engine / Task Created**
   - เมื่อ Workflow ถึง User Task Node จะสร้าง Task Record
   - บันทึก taskId, processInstanceId, taskDefinitionKey

2. **อ่าน Strategy การมอบหมาย / Read Assignment Strategy**
   - ดึง Config จาก Task Definition ว่าใช้วิธีไหน

3. **เลือกวิธีมอบหมาย / Select Assignment Method**
   - **Auto-Assign by Rule:** ใช้ Business Rule เช่น `department = 'Finance' AND level >= 3`
   - **Round Robin:** หมุนเวียนตามลำดับในกลุ่ม Candidate
   - **Load Balancing:** เลือกคนที่มี Active Task น้อยที่สุด
   - **Manual Assignment:** แสดงใน Group Inbox ให้คนใน Group Claim เอง
   - **Rule-Based:** ใช้ DMN (Decision Model) ตัดสินใจ

4. **ตรวจสอบความพร้อมของผู้รับงาน / Check Assignee Availability**
   - ตรวจ Out-of-Office, Workload Capacity
   - ถ้าไม่ว่าง → Reassign หรือ Queue ไว้

5. **มอบหมาย Task / Assign Task**
   - อัปเดต `assigneeId` ใน Task Record
   - เปลี่ยน Task Status → `ASSIGNED`

6. **ส่งแจ้งเตือน / Send Notification**
   - แจ้งผู้รับงานผ่าน Push, Email, In-App
   - แนบ Link ไปยังหน้า Task Detail

7. **เริ่มจับเวลา SLA / Start SLA Timer**
   - กำหนดเวลาสูงสุดที่ต้องเสร็จ
   - เริ่ม Timer นับจากเวลามอบหมาย

---

### 4. Approval Workflow Flow / Flow กระบวนการอนุมัติ

```
┌─────────────────┐
│  Submit         │
│  Approval       │
│  Request        │
│  - Requestor    │
│  - Data/Form    │
│  - Attachments  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Determine      │
│  Approval Type  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌────────┐ ┌────────┐
│Sequen- │ │Parallel│
│tial    │ │        │
└──┬─────┘ └──┬─────┘
   │          │
   ▼          ▼
┌────────┐ ┌──────────────┐
│Approver│ │All Approvers │
│  #1    │ │Simultaneously│
└──┬─────┘ └──────┬───────┘
   │              │
   ▼              ▼
┌─────────────────┐
│  Approver       │
│  Reviews        │
│  Request        │
│  - View Data    │
│  - View History │
│  - Add Comment  │
└────────┬────────┘
         │
    ┌────┼─────────┐
    │    │         │
    ▼    ▼         ▼
┌──────┐┌───────┐┌────────┐
│Approve││Reject ││Request │
│      ││       ││Changes │
└──┬───┘└──┬────┘└──┬─────┘
   │       │        │
   │       │        └──► Notify Requestor
   │       │             ► Return to Edit
   │       │
   │       └──► Set Status = REJECTED
   │            ► Notify Requestor
   │            ► End Process
   │
   ▼
┌─────────────────┐
│  Check: More    │
│  Approvers?     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│ Yes  │  │  No  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Status = APPROVED
   │              ► Execute Post-Approval
   │              ► Notify Requestor
   ▼
┌─────────────────┐
│  Move to Next   │
│  Approver       │
│  (Sequential)   │
│  or Wait for    │
│  Remaining      │
│  (Parallel)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  SLA Timer      │
│  Running        │
│  - Warning at   │
│    80% elapsed  │
│  - Escalate at  │
│    100% elapsed │
└─────────────────┘
```

**ขั้นตอนการทำงาน / Steps:**

1. **ส่งคำขออนุมัติ / Submit Approval Request**
   - ผู้ขอกรอกฟอร์ม แนบเอกสาร กดส่ง
   - สร้าง Approval Record (requestId, requestorId, data, status = PENDING)

2. **กำหนดประเภทการอนุมัติ / Determine Approval Type**
   - **Sequential:** อนุมัติเรียงตามลำดับ เช่น หัวหน้าทีม → ผู้จัดการ → ผู้อำนวยการ
   - **Parallel:** ทุกคนอนุมัติพร้อมกัน เช่น ฝ่ายการเงิน + ฝ่ายกฎหมาย

3. **ผู้อนุมัติรีวิวคำขอ / Approver Reviews Request**
   - ดูข้อมูล, ประวัติการอนุมัติก่อนหน้า
   - เพิ่ม Comment หรือข้อสังเกต

4. **ตัดสินใจ / Decision**
   - **Approve:** ผ่าน → ตรวจว่ามีคนอนุมัติลำดับถัดไปหรือไม่
   - **Reject:** ไม่ผ่าน → จบ Process แจ้งผู้ขอ
   - **Request Changes:** ขอแก้ไข → ส่งกลับผู้ขอพร้อม Comment

5. **ตรวจผู้อนุมัติที่เหลือ / Check Remaining Approvers**
   - Sequential: ส่งต่อไปคนถัดไป
   - Parallel: รอจนทุกคนตอบ (หรือใช้ Policy เช่น Majority)

6. **SLA Timer / จับเวลา**
   - แจ้งเตือนเมื่อใกล้หมดเวลา (80%)
   - Auto-Escalate เมื่อหมดเวลา (100%)

---

### 5. Conditional Branching Flow / Flow การแยกเส้นทางตามเงื่อนไข

```
┌─────────────────┐
│  Previous Step  │
│  Completed      │
│  (Output Data)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Evaluate       │
│  Condition      │
│  Expression     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Gateway Type?  │
└────────┬────────┘
         │
    ┌────┼────────┬──────────┐
    │    │        │          │
    ▼    ▼        ▼          ▼
┌──────┐┌──────┐┌──────┐┌────────┐
│ XOR  ││ AND  ││  OR  ││If/Else │
│(เลือก││(ทุก  ││(อย่าง││(2 ทาง) │
│ 1ทาง)││ ทาง) ││น้อย1)││        │
└──┬───┘└──┬───┘└──┬───┘└──┬─────┘
   │       │       │       │
   │       │       │       │
   └───────┴───────┴───┬───┘
                       │
                       ▼
              ┌─────────────────┐
              │  XOR Gateway    │
              │  Example:       │
              │                 │
              │  amount > 50000 │
              │    ► Path A     │
              │  amount > 10000 │
              │    ► Path B     │
              │  else           │
              │    ► Path C     │
              │  (Default Path) │
              └────────┬────────┘
                       │
          ┌────────────┼────────────┐
          │            │            │
          ▼            ▼            ▼
     ┌────────┐  ┌────────┐  ┌────────┐
     │ Path A │  │ Path B │  │ Path C │
     │ (High  │  │ (Med   │  │ (Low   │
     │  Value)│  │  Value)│  │  Value)│
     └──┬─────┘  └──┬─────┘  └──┬─────┘
        │            │            │
        └────────────┼────────────┘
                     │
                     ▼
              ┌─────────────────┐
              │  Converging     │
              │  Gateway        │
              │  (Merge Paths)  │
              └────────┬────────┘
                       │
                       ▼
              ┌─────────────────┐
              │  Continue to    │
              │  Next Step      │
              └─────────────────┘
```

**ขั้นตอนการทำงาน / Steps:**

1. **รับผลลัพธ์จาก Step ก่อนหน้า / Receive Output from Previous Step**
   - อ่าน Process Variables ที่ถูก Set ไว้

2. **ประเมิน Expression / Evaluate Condition**
   - ใช้ Expression Engine (เช่น FEEL, JUEL, SpEL)
   - ประเมินค่าตามตัวแปร เช่น `request.amount > 50000`

3. **เลือกประเภท Gateway / Determine Gateway Type**
   - **XOR (Exclusive):** เลือก 1 เส้นทางที่ตรงเงื่อนไขก่อน
   - **AND (Parallel):** แยกทำทุกเส้นทางพร้อมกัน
   - **OR (Inclusive):** แยกทำเฉพาะเส้นทางที่ตรงเงื่อนไข (≥1)
   - **If/Else:** เงื่อนไข 2 ทาง True/False

4. **เดินตาม Path ที่ถูกเลือก / Route to Selected Path**
   - สร้าง Execution Token สำหรับแต่ละ Path
   - Path ที่ไม่ถูกเลือกจะถูกข้าม

5. **รวม Path ที่ Converging Gateway / Merge at Converging Gateway**
   - XOR Merge: รอ Token ตัวแรก
   - AND Merge: รอ Token ทุกตัว
   - OR Merge: รอ Token ทุกตัวที่ถูกสร้าง

6. **ดำเนินการต่อ / Continue**
   - ส่ง Merged Context ไปยัง Step ถัดไป

---

### 6. Parallel Execution Flow / Flow การทำงานแบบขนาน

```
┌─────────────────┐
│  Reach Parallel │
│  Gateway (Fork) │
│  [AND Split]    │
└────────┬────────┘
         │
    ┌────┼────────┬──────────┐
    │    │        │          │
    ▼    ▼        ▼          ▼
┌──────┐┌──────┐┌──────┐┌──────┐
│Task A││Task B││Task C││Task D│
│(User ││(Svc  ││(User ││(Svc  │
│ Task)││ Task)││ Task)││ Task)│
└──┬───┘└──┬───┘└──┬───┘└──┬───┘
   │       │       │       │
   │       │       │       │
   ▼       ▼       ▼       ▼
┌──────┐┌──────┐┌──────┐┌──────┐
│Done ✓││Done ✓││Wait..││Done ✓│
└──┬───┘└──┬───┘└──┬───┘└──┬───┘
   │       │       │       │
   └───────┴───────┴───┬───┘
                       │
                       ▼
              ┌─────────────────┐
              │  Join Gateway   │
              │  (Merge)        │
              └────────┬────────┘
                       │
                       ▼
              ┌─────────────────┐
              │  Join Policy?   │
              └────────┬────────┘
                       │
                  ┌────┴────┐
                  │         │
                  ▼         ▼
            ┌────────┐ ┌────────┐
            │Wait for│ │Wait for│
            │  ALL   │ │  ANY   │
            │Complete│ │Complete│
            └──┬─────┘ └──┬─────┘
               │          │
               └────┬─────┘
                    │
                    ▼
              ┌─────────────────┐
              │  Merge Results  │
              │  from All       │
              │  Branches       │
              └────────┬────────┘
                       │
                       ▼
              ┌─────────────────┐
              │  Continue to    │
              │  Next Step      │
              └─────────────────┘
```

**ขั้นตอนการทำงาน / Steps:**

1. **ถึง Parallel Gateway (Fork) / Reach AND Split**
   - Process Engine ตรวจพบ AND Gateway
   - สร้าง Execution Token สำหรับแต่ละ Branch

2. **ทำงานแต่ละ Branch พร้อมกัน / Execute Tasks in Parallel**
   - แต่ละ Branch ทำงานอิสระจากกัน
   - อาจเป็น User Task, Service Task, Sub-Process

3. **รอผลลัพธ์ / Wait for Completion**
   - **Wait for ALL:** รอจนทุก Branch เสร็จ → ใช้กับงานที่ต้องครบทุกส่วน
   - **Wait for ANY:** รอแค่ Branch ใด Branch หนึ่งเสร็จ → ใช้กับ Race Condition

4. **รวมผลลัพธ์ / Merge Results**
   - รวม Output Variables จากทุก Branch
   - จัดการ Conflict ถ้ามีตัวแปรชื่อเดียวกัน (ใช้ Merge Strategy)

5. **ดำเนินการต่อ / Continue**
   - ส่ง Merged Context ไปยัง Step ถัดไป
   - ยกเลิก Branch ที่ยังไม่เสร็จ (กรณี Wait for ANY)

---

### 7. Escalation & SLA Flow / Flow การ Escalate และ SLA

```
┌─────────────────┐
│  Define SLA     │
│  Timer          │
│  - Duration     │
│  - Warning %    │
│  - Escalation   │
│    Target       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Task Assigned  │
│  ► Start SLA    │
│  Timer          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Monitor        │
│  Elapsed Time   │
│  (Background    │
│   Job)          │
└────────┬────────┘
         │
    ┌────┴──────────────────┐
    │                       │
    ▼                       ▼
┌──────────┐          ┌──────────┐
│Completed │          │Still     │
│Before SLA│          │Running   │
└──┬───────┘          └──┬───────┘
   │                     │
   │                     ▼
   │              ┌─────────────────┐
   │              │  Check: 50%     │
   │              │  Elapsed?       │
   │              └────────┬────────┘
   │                       │
   │                  ┌────┴────┐
   │                  │Yes      │No
   │                  ▼         └──► Continue
   │              ┌──────────┐      Monitoring
   │              │ Reminder │
   │              │ to       │
   │              │ Assignee │
   │              └──┬───────┘
   │                 │
   │                 ▼
   │              ┌─────────────────┐
   │              │  Check: 80%     │
   │              │  Elapsed?       │
   │              └────────┬────────┘
   │                       │
   │                  ┌────┴────┐
   │                  │Yes      │No
   │                  ▼         └──► Continue
   │              ┌──────────┐      Monitoring
   │              │ Warning  │
   │              │ Alert    │
   │              │ to       │
   │              │ Assignee │
   │              │ + Manager│
   │              └──┬───────┘
   │                 │
   │                 ▼
   │              ┌─────────────────┐
   │              │  Check: 100%    │
   │              │  Elapsed?       │
   │              │  (SLA Breached) │
   │              └────────┬────────┘
   │                       │
   │                       ▼
   │              ┌─────────────────┐
   │              │  Auto-Escalate  │
   │              │  - Reassign to  │
   │              │    Manager      │
   │              │  - Notify all   │
   │              │    Stakeholders │
   │              │  - Mark SLA     │
   │              │    BREACHED     │
   │              └────────┬────────┘
   │                       │
   │                       ▼
   │              ┌─────────────────┐
   │              │  Level 2        │
   │              │  Escalation     │
   │              │  (if still not  │
   │              │   completed)    │
   │              │  ► Director /   │
   │              │    VP Level     │
   │              └──────────────── ┘
   │
   └──► Record SLA Metrics
        (completionTime,
         withinSLA: true)
```

**ขั้นตอนการทำงาน / Steps:**

1. **กำหนด SLA Timer / Define SLA Timer**
   - ระบุระยะเวลาสูงสุด เช่น 24 ชั่วโมง, 3 วันทำการ
   - ตั้ง Warning Threshold (50%, 80%)
   - กำหนด Escalation Target (Manager, Director)

2. **เริ่ม Timer เมื่อมอบหมายงาน / Start Timer on Assignment**
   - สร้าง Timer Record (taskId, startTime, dueTime, status)
   - Background Job ตรวจสอบทุก 1 นาที

3. **ตรวจสอบเวลาที่ผ่านไป / Monitor Elapsed Time**
   - คำนวณ % ของเวลาที่ผ่านไป
   - ไม่นับวันหยุดและนอกเวลาทำการ (Business Hours)

4. **Reminder (50%) / แจ้งเตือนครั้งแรก**
   - ส่ง Reminder ให้ Assignee ว่าเหลือเวลาครึ่งหนึ่ง

5. **Warning Alert (80%) / แจ้งเตือนเร่งด่วน**
   - ส่ง Alert ให้ Assignee + Manager
   - บันทึก Warning Event

6. **Auto-Escalate (100%) / Escalate อัตโนมัติ**
   - Reassign Task ไปให้ Manager
   - แจ้ง Stakeholder ทุกคน
   - Mark SLA = BREACHED

7. **Level 2 Escalation / Escalate ระดับ 2**
   - ถ้า Manager ไม่จัดการภายในเวลาที่กำหนด
   - Escalate ขึ้นไปอีกระดับ (Director / VP)

---

### 8. Human Task Flow / Flow งานที่ต้องทำโดยคน

```
┌─────────────────┐
│  Process Engine │
│  Creates        │
│  Human Task     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Task Appears   │
│  in User's      │
│  Task Inbox     │
│  (status:       │
│   CREATED)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Claim Task     │
│  (if Group Task)│
│  or Auto-       │
│  Assigned       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  status:        │
│  IN_PROGRESS    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  User Opens     │
│  Task Detail    │
│  - Instructions │
│  - Context Data │
│  - Form         │
│  - Attachments  │
│  - History      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Complete Form  │
│  - Fill Fields  │
│  - Upload Files │
│  - Add Comments │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Form Data      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Show Validation
   │              Errors ► Re-Edit
   ▼
┌─────────────────┐
│  Submit Task    │
│  (status:       │
│   COMPLETED)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Task Output    │
│  Mapped to      │
│  Process        │
│  Variables      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Trigger Next   │
│  Step in        │
│  Process        │
└─────────────────┘
```

**ขั้นตอนการทำงาน / Steps:**

1. **Process Engine สร้าง Human Task / Create Human Task**
   - สร้าง Task Record (taskId, name, description, formKey)
   - ส่งเข้า Task Inbox ของผู้รับผิดชอบ

2. **Task ปรากฏใน Inbox / Task Appears in Inbox**
   - แสดงรายการ Task พร้อม Priority, Due Date
   - สามารถ Filter, Sort, Search ได้

3. **Claim Task (กรณี Group Task) / Claim Task**
   - ถ้าเป็น Group Task → ผู้ใช้ใน Group เลือก Claim
   - Claim แล้วคนอื่นจะมองไม่เห็น (ป้องกันทำซ้ำ)
   - สามารถ Unclaim คืนกลับ Group ได้

4. **เปิดดูรายละเอียด / Open Task Detail**
   - แสดงคำแนะนำ, ข้อมูลจาก Process Context
   - แสดงฟอร์มที่ต้องกรอก, ไฟล์แนบ

5. **กรอกฟอร์ม / Complete Form**
   - กรอกข้อมูลตาม Field ที่กำหนด
   - แนบไฟล์, เพิ่ม Comment

6. **ตรวจสอบข้อมูล / Validate Form Data**
   - ตรวจ Required Fields, Format, Business Rules
   - ถ้าไม่ผ่าน → แสดง Error ให้แก้ไข

7. **ส่งงาน / Submit Task**
   - เปลี่ยน Status → COMPLETED
   - บันทึก completedAt, completedBy

8. **ส่งผลลัพธ์กลับ Process / Map Output to Process Variables**
   - Map ข้อมูลจากฟอร์มไปเป็น Process Variables
   - Trigger Step ถัดไปใน Process

---

### 9. Error Handling & Retry Flow / Flow การจัดการข้อผิดพลาดและลองใหม่

```
┌─────────────────┐
│  Step Execution │
│  (Service Task, │
│   Script Task)  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Success│  │FAIL  │
└──┬───┘  └──┬───┘
   │         │
   │         ▼
   │    ┌─────────────────┐
   │    │  Capture Error  │
   │    │  - Error Code   │
   │    │  - Message      │
   │    │  - Stack Trace  │
   │    │  - Timestamp    │
   │    └────────┬────────┘
   │             │
   │             ▼
   │    ┌─────────────────┐
   │    │  Check Retry    │
   │    │  Policy         │
   │    │  - maxRetries   │
   │    │  - currentRetry │
   │    │  - backoffType  │
   │    └────────┬────────┘
   │             │
   │        ┌────┴────┐
   │        │         │
   │        ▼         ▼
   │   ┌────────┐ ┌──────────┐
   │   │Retry   │ │Max Retries│
   │   │Available│ │Exceeded  │
   │   └──┬─────┘ └──┬───────┘
   │      │          │
   │      ▼          ▼
   │   ┌────────┐ ┌─────────────────┐
   │   │Wait    │ │  Error Handler  │
   │   │Backoff │ │  Strategy       │
   │   │        │ └────────┬────────┘
   │   │Exp:    │          │
   │   │1s,2s,  │     ┌────┼────────┐
   │   │4s,8s.. │     │    │        │
   │   └──┬─────┘     ▼    ▼        ▼
   │      │      ┌──────┐┌──────┐┌──────┐
   │      │      │Compen││Skip  ││Abort │
   │      │      │sate  ││Step  ││Process│
   │      │      └──┬───┘└──┬───┘└──┬───┘
   │      │         │       │       │
   │      │         ▼       │       ▼
   │      │   ┌──────────┐  │  ┌──────────┐
   │      │   │Run Compen│  │  │Terminate │
   │      │   │sation    │  │  │Instance  │
   │      │   │Logic     │  │  │+ Notify  │
   │      │   │(Rollback)│  │  │Admin     │
   │      │   └──┬───────┘  │  └──────────┘
   │      │      │          │
   │      └──► Retry Step   │
   │           (Back to     │
   │            Execution)  │
   │                        │
   └─── Continue to ◄───────┘
        Next Step
```

**ขั้นตอนการทำงาน / Steps:**

1. **Step ทำงานผิดพลาด / Step Execution Fails**
   - Service Task หรือ Script Task throw Error
   - บันทึก Error ใน Execution Log

2. **บันทึกข้อผิดพลาด / Capture Error**
   - เก็บ Error Code, Message, Stack Trace
   - บันทึก Timestamp และ Context ณ จุดที่ Error

3. **ตรวจ Retry Policy / Check Retry Policy**
   - อ่าน Config: maxRetries, backoffType (fixed, exponential, linear)
   - ตรวจ currentRetry vs maxRetries

4. **Retry ได้ → รอแล้วลองใหม่ / Retry with Backoff**
   - **Exponential Backoff:** 1s → 2s → 4s → 8s → 16s
   - **Fixed:** ทุก 5 วินาที
   - **Linear:** 1s → 2s → 3s → 4s → 5s
   - ลองทำ Step เดิมอีกครั้ง

5. **Retry หมด → Error Handler / Max Retries Exceeded**
   - เลือก Strategy ตาม Configuration:
   - **Compensate:** รัน Compensation Logic เพื่อ Rollback สิ่งที่ทำไปแล้ว
   - **Skip Step:** ข้าม Step นี้ ดำเนินการต่อ
   - **Abort Process:** ยกเลิก Process Instance ทั้งหมด

6. **แจ้งเตือน / Alert**
   - ส่ง Alert ถึง Admin / Process Owner
   - บันทึกใน Error Dashboard สำหรับ Monitoring

---

### 10. Process Monitoring / Dashboard Flow / Flow การติดตามกระบวนการ

```
┌─────────────────┐
│  Dashboard      │
│  Home           │
│  (Overview)     │
└────────┬────────┘
         │
    ┌────┼────────┬──────────┬──────────┐
    │    │        │          │          │
    ▼    ▼        ▼          ▼          ▼
┌──────┐┌──────┐┌───────┐┌────────┐┌────────┐
│Active││Bottle││  SLA  ││Process ││Error   │
│Instan││neck  ││Compli-││Analy-  ││Report  │
│ces   ││Detect││ance   ││tics    ││        │
└──┬───┘└──┬───┘└──┬────┘└──┬─────┘└──┬─────┘
   │       │       │        │         │
   ▼       ▼       ▼        ▼         ▼
┌──────┐┌──────┐┌───────┐┌────────┐┌────────┐
│List  ││Heat  ││SLA %  ││Through-││Error   │
│View  ││Map   ││Chart  ││put     ││Rate    │
│+Filter│of    ││Green/ ││Charts  ││by Step │
│+Search│Slow  ││Yellow/││Avg     ││& Type  │
│      ││Steps ││Red    ││Duration││        │
└──┬───┘└──┬───┘└──┬────┘└──┬─────┘└──┬─────┘
   │       │       │        │         │
   └───────┴───────┴────┬───┴─────────┘
                        │
                        ▼
               ┌─────────────────┐
               │  Drill Down     │
               │  - Click on     │
               │    Instance     │
               │  - View Token   │
               │    Position     │
               │  - View Audit   │
               │    Trail        │
               └────────┬────────┘
                        │
                        ▼
               ┌─────────────────┐
               │  Actions        │
               │  - Retry Failed │
               │  - Suspend      │
               │  - Terminate    │
               │  - Reassign     │
               │  - Add Comment  │
               └────────┬────────┘
                        │
                        ▼
               ┌─────────────────┐
               │  Export Report  │
               │  - PDF / CSV   │
               │  - Scheduled   │
               │    Reports     │
               └─────────────────┘
```

**ขั้นตอนการทำงาน / Steps:**

1. **เปิด Dashboard / Open Dashboard**
   - แสดงภาพรวม: จำนวน Instance ทั้งหมด, Running, Completed, Failed
   - แสดง KPI Cards: Avg Completion Time, SLA Compliance %, Error Rate

2. **Active Instances / ดู Instance ที่กำลังทำงาน**
   - รายการ Instance พร้อม Status, Current Step, Assignee
   - Filter ตาม Process, Status, Date Range, Assignee
   - Search ตาม Instance ID, Business Key

3. **Bottleneck Detection / ตรวจจับคอขวด**
   - Heat Map แสดง Step ที่ใช้เวลานาน
   - แสดง Average Wait Time ของแต่ละ Step
   - Highlight Step ที่มี Queue ยาว

4. **SLA Compliance / การปฏิบัติตาม SLA**
   - แสดง % ที่เสร็จภายใน SLA
   - กราฟแบ่ง: Green (ทัน), Yellow (ใกล้), Red (เลย)
   - Trend Line เปรียบเทียบรายสัปดาห์/เดือน

5. **Process Analytics / วิเคราะห์กระบวนการ**
   - Throughput: จำนวน Instance ที่เสร็จต่อวัน/สัปดาห์
   - Avg Duration: เวลาเฉลี่ยตั้งแต่เริ่มจนจบ
   - Comparison: เปรียบเทียบ Version ต่างๆ

6. **Drill Down / ดูรายละเอียด**
   - คลิก Instance → เห็น BPMN Diagram + Token Position
   - ดู Audit Trail: ใครทำอะไร เมื่อไหร่
   - ดู Variable Values ณ แต่ละจุด

7. **Actions / การดำเนินการ**
   - Retry Failed Instance
   - Suspend / Resume Instance
   - Terminate Instance
   - Reassign Current Task
   - Export Report เป็น PDF / CSV

---

### 11. Version Management Flow / Flow การจัดการเวอร์ชัน

```
┌─────────────────┐
│  Current        │
│  Deployed       │
│  Version (v1)   │
│  [ACTIVE]       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create New     │
│  Draft Version  │
│  (v2-draft)     │
│  - Clone from   │
│    v1 or Blank  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Edit Process   │
│  Definition     │
│  - Modify Steps │
│  - Change Rules │
│  - Update Forms │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Changes        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Fix Validation Errors
   │              ► Re-validate
   ▼
┌─────────────────┐
│  Test in        │
│  Sandbox        │
│  Environment    │
│  - Run Test     │
│    Instances    │
│  - Verify Paths │
│  - Check SLAs   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Tests │  │Tests │
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Fix & Re-test
   │
   ▼
┌─────────────────┐
│  Deploy v2      │
│  - Set v2       │
│    [ACTIVE]     │
│  - Set v1       │
│    [DEPRECATED] │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Migration      │
│  Strategy for   │
│  Running        │
│  Instances      │
└────────┬────────┘
         │
    ┌────┼────────┐
    │    │        │
    ▼    ▼        ▼
┌──────┐┌──────┐┌────────┐
│Let   ││Migrate││Terminate│
│Finish││to v2 ││& Restart│
│on v1 ││      ││on v2    │
└──┬───┘└──┬───┘└──┬─────┘
   │       │       │
   └───────┴───┬───┘
               │
               ▼
      ┌─────────────────┐
      │  Monitor v2     │
      │  Performance    │
      └────────┬────────┘
               │
          ┌────┴────┐
          │         │
          ▼         ▼
      ┌──────┐  ┌──────┐
      │  OK  │  │Issues│
      └──┬───┘  └──┬───┘
         │         │
         │         └──► Rollback to v1
         │              - Set v1 [ACTIVE]
         │              - Set v2 [DISABLED]
         │              - Migrate Instances
         │                back to v1
         ▼
      ┌─────────────────┐
      │  v2 Stable      │
      │  Archive v1     │
      └─────────────────┘
```

**ขั้นตอนการทำงาน / Steps:**

1. **สร้าง Draft Version ใหม่ / Create New Draft Version**
   - Clone จาก Version ปัจจุบัน หรือเริ่มจาก Blank
   - ตั้งเลข Version (Semantic Versioning: major.minor.patch)

2. **แก้ไข Process Definition / Edit Process Definition**
   - เพิ่ม/ลบ/แก้ไข Steps, Rules, Forms
   - ทุกการเปลี่ยนแปลงถูกบันทึกเป็น Change Log

3. **ตรวจสอบความถูกต้อง / Validate Changes**
   - Automated Validation: Syntax, Structure, Completeness
   - Compatibility Check: ตรวจว่า Compatible กับ Running Instances

4. **ทดสอบใน Sandbox / Test in Sandbox**
   - สร้าง Test Instance ด้วย Mock Data
   - ตรวจทุก Path, Condition, SLA Config
   - รัน Automated Test Suite

5. **Deploy Version ใหม่ / Deploy New Version**
   - Set Version ใหม่เป็น ACTIVE
   - Set Version เก่าเป็น DEPRECATED
   - Instance ใหม่จะใช้ Version ล่าสุด

6. **จัดการ Running Instances / Migration Strategy**
   - **Let Finish:** ปล่อยให้ Instance เดิมทำงานจนจบบน v1
   - **Migrate:** ย้าย Instance ที่กำลังทำงานไปใช้ v2 (ต้อง Compatible)
   - **Terminate & Restart:** ยกเลิก Instance เดิม แล้วเริ่มใหม่บน v2

7. **ตรวจสอบและ Rollback / Monitor & Rollback**
   - เฝ้าดู Error Rate, Performance ของ v2
   - ถ้ามีปัญหา → Rollback กลับ v1 ทันที
   - ถ้าปกติ → Archive v1

---

## 📝 Notes / หมายเหตุ

### Best Practices / แนวปฏิบัติที่ดี

1. **Process Design**
   - ออกแบบ Process ให้เรียบง่าย หลีกเลี่ยง Nested Gateway ลึกเกินไป
   - ใช้ Sub-Process แยก Flow ที่ซับซ้อนออกเป็นส่วนย่อย
   - กำหนด Default Path ทุก XOR Gateway เสมอ
   - ตั้งชื่อ Task และ Event ให้สื่อความหมายชัดเจน

2. **Task Assignment**
   - ใช้ Candidate Group แทน Assign ตรงไปที่คนเดียว
   - ออกแบบ Escalation Path ทุก Task ที่มี SLA
   - รองรับ Delegation และ Task Transfer

3. **Error Handling**
   - กำหนด Retry Policy ทุก Service Task
   - เขียน Compensation Logic สำหรับ Critical Steps
   - บันทึก Audit Trail ทุก Error เพื่อ Troubleshoot

4. **Version Management**
   - ทดสอบใน Sandbox ก่อน Deploy เสมอ
   - วางแผน Migration Strategy ก่อน Deploy Version ใหม่
   - เก็บ Version เก่าไว้สำหรับ Rollback อย่างน้อย 3 Versions

### Performance / ประสิทธิภาพ

1. **Process Engine**
   - ใช้ Async Execution สำหรับ Service Task ที่ใช้เวลานาน
   - ใช้ Message Queue สำหรับ Event-based Communication
   - จำกัด Parallel Branch ไม่เกิน 10 Branches ต่อ Gateway

2. **Database**
   - Index: `process_instances(status, processDefinitionId)`
   - Index: `tasks(assigneeId, status)`
   - Index: `tasks(candidateGroup, status)`
   - Partition `audit_logs` ตาม Date Range
   - Archive Completed Instances ที่เก่ากว่า 90 วัน

3. **Scalability**
   - Process Engine รองรับ Horizontal Scaling
   - ใช้ Distributed Lock สำหรับ Task Claiming
   - ใช้ Redis สำหรับ Timer และ SLA Monitoring
   - แยก Read/Write Database สำหรับ Dashboard Queries

### BPMN 2.0 Compliance / มาตรฐาน BPMN 2.0

1. **Supported Elements**
   - Events: Start, End, Timer, Message, Signal, Error
   - Tasks: User Task, Service Task, Script Task, Send Task, Receive Task
   - Gateways: Exclusive (XOR), Parallel (AND), Inclusive (OR), Event-based
   - Sub-Process: Embedded, Call Activity
   - Artifacts: Text Annotation, Data Object, Group

2. **Execution Semantics**
   - Token-based Execution ตามมาตรฐาน BPMN
   - Process Variables สามารถเป็น JSON, XML, หรือ Primitive Types
   - Expression Language: FEEL (Friendly Enough Expression Language)

3. **Interoperability**
   - Export/Import Process Definition เป็น BPMN XML
   - Compatible กับ Camunda, Flowable, jBPM
   - REST API เป็นไปตาม BPMN REST Standard

### Integration / การเชื่อมต่อระบบ

1. **External Systems**
   - REST Connector: เรียก External API จาก Service Task
   - Message Connector: ส่ง/รับ Message ผ่าน Message Queue (RabbitMQ, Kafka)
   - Email Connector: ส่ง Email แจ้งเตือนจาก Process
   - Database Connector: Query/Update Database ตรงจาก Script Task

2. **Internal Systems**
   - IAM Integration: ดึง User, Role, Permission จากระบบ IAM
   - Notification System: ส่งแจ้งเตือนผ่าน Push, Email, SMS
   - Document Management: แนบเอกสารใน Process / Task
   - Audit & Logging: บันทึก Audit Trail ไปยัง Central Log System

3. **Webhook & Events**
   - Emit Events เมื่อ Process/Task เปลี่ยน State
   - รับ Webhook จากระบบภายนอกเพื่อ Trigger หรือ Continue Process
   - Support Event Correlation (จับคู่ Event กับ Waiting Instance)

### Security / ความปลอดภัย

1. **Access Control**
   - RBAC (Role-Based Access Control) สำหรับ Process Design
   - ABAC (Attribute-Based Access Control) สำหรับ Task Assignment
   - Process Owner สามารถกำหนดสิทธิ์ระดับ Step ได้

2. **Data Protection**
   - Encrypt Sensitive Variables (PII, Financial Data)
   - Mask Sensitive Data ใน Audit Trail
   - Data Retention Policy: ลบข้อมูลเมื่อครบกำหนด

3. **Audit & Compliance**
   - บันทึกทุก Action: ใครทำอะไร เมื่อไหร่ ผลลัพธ์อะไร
   - Immutable Audit Trail ไม่สามารถแก้ไขย้อนหลัง
   - Support SOX, GDPR Compliance
   - Digital Signature สำหรับ Approval Steps ที่สำคัญ
