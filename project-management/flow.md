# Project Management System Flow / Flow ระบบจัดการโครงการ

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ Project Management ครอบคลุมกระบวนการสำคัญตั้งแต่การสร้างโครงการ การจัดการงาน Sprint/Kanban การติดตามเวลา ไปจนถึงการรายงานผล รองรับ Agile/Scrum/Kanban methodology

---

## 🔄 Core Flows / Flow หลัก

### 1. Project Creation Flow / Flow การสร้างโครงการ

```
┌─────────────────┐
│  User Clicks    │
│  "New Project"  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Method  │
│  - Blank        │
│  - Template     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Blank │  │Template  │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Load Template Config
   │                 (Tasks, Milestones, Roles)
   │
   ▼
┌─────────────────┐
│  Fill Project   │
│  Details        │
│  - Name         │
│  - Description  │
│  - Category     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Timeline   │
│  - Start Date   │
│  - End Date     │
│  - Milestones   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Budget     │
│  - Total Budget │
│  - Cost Center  │
│  - Currency     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add Team       │
│  Members        │
│  - Select Users │
│  - Assign Roles │
│  (PM/Dev/QA)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Configure      │
│  Settings       │
│  - Methodology  │
│  - Permissions  │
│  - Integrations │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Project │
│  Status = Active│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify Team    │
│  Members        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **User Clicks "New Project" / ผู้ใช้คลิก "สร้างโครงการใหม่"**
   - เปิดหน้าสร้างโครงการ
   - ตรวจสอบสิทธิ์การสร้างโครงการ

2. **Select Method / เลือกวิธีสร้าง**
   - Blank: สร้างจากศูนย์
   - Template: เลือก Template ที่กำหนดไว้ (Software Dev, Marketing, Construction)
   - ถ้าเลือก Template จะโหลด Tasks, Milestones, Roles มาให้อัตโนมัติ

3. **Fill Project Details / กรอกรายละเอียดโครงการ**
   - ตั้งชื่อโครงการ
   - เขียน Description
   - เลือก Category/Department
   - กำหนด Project Key (เช่น PRJ-001)

4. **Set Timeline / กำหนดไทม์ไลน์**
   - กำหนด Start Date / End Date
   - สร้าง Milestones สำคัญ
   - กำหนด Phase ต่างๆ

5. **Set Budget / กำหนดงบประมาณ**
   - Total Budget
   - แบ่งตาม Cost Center
   - กำหนดสกุลเงิน
   - ตั้ง Budget Alert Threshold

6. **Add Team Members / เพิ่มสมาชิกทีม**
   - เลือกจาก User Directory
   - กำหนด Role (Project Manager, Developer, QA, Designer)
   - กำหนด Workload Allocation (%)
   - ส่ง Invitation ถ้าเป็น External Member

7. **Configure Settings / ตั้งค่าโครงการ**
   - เลือก Methodology (Agile/Scrum/Kanban/Waterfall)
   - ตั้งค่า Permission Level
   - เชื่อมต่อ Git Repository, Slack Channel, Calendar

8. **Create Project / สร้างโครงการ**
   - บันทึกข้อมูลทั้งหมด
   - ตั้ง Status = Active
   - สร้าง Project ID

9. **Notify Team Members / แจ้งเตือนสมาชิกทีม**
   - ส่ง Email/Push Notification
   - เพิ่ม Project ลง Dashboard ของสมาชิก

---

### 2. Task Management Flow / Flow การจัดการงาน

```
┌─────────────────┐
│  Create Task    │
│  (Manual/Import)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Task       │
│  Details        │
│  - Title        │
│  - Description  │
│  - Type         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Priority   │
│  (Critical/High │
│  /Medium/Low)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign to      │
│  Member(s)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Due Date   │
│  & Estimation   │
│  (Story Points  │
│  / Hours)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set            │
│  Dependencies   │
│  - Blocked By   │
│  - Blocks       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add Labels     │
│  & Attachments  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Task Created   │
│  Status = To Do │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assignee       │
│  Picks Up Task  │
│  Status =       │
│  In Progress    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Work on Task   │
│  - Log Time     │
│  - Add Comments │
│  - Update %     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Submit for     │
│  Review         │
│  Status =       │
│  In Review      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Reject│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Status = In Progress
   │                 (Add Review Comment)
   ▼
┌─────────────────┐
│  Task Done      │
│  Status = Done  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Project │
│  Progress       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Task / สร้างงาน**
   - สร้างแบบ Manual จากหน้า Board/List
   - Import จาก CSV/Excel
   - สร้างจาก Template
   - สร้างจาก Email (Email-to-Task)

2. **Set Task Details / กำหนดรายละเอียดงาน**
   - Title: ชื่องานที่ชัดเจน
   - Description: รายละเอียดสิ่งที่ต้องทำ
   - Type: Bug / Feature / Task / Story / Epic
   - Sub-tasks: แตกงานย่อย

3. **Set Priority / กำหนดความสำคัญ**
   - Critical: ต้องทำทันที
   - High: สำคัญมาก
   - Medium: ปกติ
   - Low: ไม่เร่งด่วน

4. **Assign to Member(s) / มอบหมายให้สมาชิก**
   - เลือก Assignee หลัก
   - เพิ่ม Watchers
   - เพิ่ม Co-Assignees (ถ้างานต้องการหลายคน)

5. **Set Due Date & Estimation / กำหนดวันครบกำหนดและประมาณการ**
   - กำหนด Due Date
   - ประมาณ Story Points (Agile)
   - ประมาณชั่วโมงทำงาน (Time-based)

6. **Set Dependencies / กำหนด Dependencies**
   - Blocked By: งานที่ต้องเสร็จก่อน
   - Blocks: งานที่รอ Task นี้
   - Related To: งานที่เกี่ยวข้อง

7. **Add Labels & Attachments / เพิ่ม Labels และไฟล์แนบ**
   - Labels: frontend, backend, design, urgent
   - Attachments: ไฟล์, รูปภาพ, เอกสาร

8. **Task Created / สร้างงานสำเร็จ**
   - Status = To Do
   - เพิ่มเข้า Backlog/Sprint
   - ส่ง Notification ให้ Assignee

9. **Assignee Picks Up Task / ผู้รับงานเริ่มทำ**
   - Status เปลี่ยนเป็น In Progress
   - เริ่มนับเวลา (ถ้าใช้ Time Tracking)

10. **Work on Task / ทำงาน**
    - Log Time ที่ใช้ไป
    - เพิ่ม Comment/Update
    - อัปเดต % Complete

11. **Submit for Review / ส่งรีวิว**
    - Status เปลี่ยนเป็น In Review
    - แจ้ง Reviewer
    - Link ไปยัง Pull Request (ถ้าเป็น Dev Task)

12. **Pass/Reject / ผ่าน/ไม่ผ่าน**
    - Pass: Status = Done, ปิดงาน
    - Reject: Status กลับเป็น In Progress พร้อม Feedback

---

### 3. Sprint / Iteration Flow / Flow สปรินต์

```
┌─────────────────┐
│  Product Owner  │
│  Grooms Backlog │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Prioritize     │
│  Backlog Items  │
│  (MoSCoW/WSJF) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Sprint         │
│  Planning       │
│  Meeting        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Items   │
│  for Sprint     │
│  (Capacity      │
│   Based)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Sprint  │
│  - Name         │
│  - Duration     │
│  - Sprint Goal  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Start Sprint   │
│  Status = Active│
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────┐
│  Daily Standup (Recurring)          │
│  ┌─────────┐ ┌─────────┐ ┌───────┐ │
│  │Yesterday│ │Today    │ │Blocker│ │
│  │Done     │ │Plan     │ │Issues │ │
│  └─────────┘ └─────────┘ └───────┘ │
└────────┬────────────────────────────┘
         │
         ▼
┌─────────────────┐
│  Team Works on  │
│  Sprint Items   │
│  (Track on      │
│   Board)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Sprint Review  │
│  - Demo Work    │
│  - Stakeholder  │
│    Feedback     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Sprint         │
│  Retrospective  │
│  - What Worked  │
│  - Improve      │
│  - Action Items │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Close Sprint   │
│  - Move Undone  │
│    to Backlog   │
│  - Calculate    │
│    Velocity     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Burndown│
│  & Velocity     │
│  Charts         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Product Owner Grooms Backlog / PO ดูแล Backlog**
   - Review Backlog Items
   - เขียน User Stories ให้ชัดเจน
   - กำหนด Acceptance Criteria
   - ประมาณ Story Points (Planning Poker)

2. **Prioritize Backlog Items / จัดลำดับความสำคัญ**
   - ใช้ MoSCoW (Must/Should/Could/Won't)
   - ใช้ WSJF (Weighted Shortest Job First)
   - พิจารณา Business Value vs Effort

3. **Sprint Planning Meeting / ประชุมวางแผนสปรินต์**
   - ทีมประชุมร่วมกัน
   - กำหนด Sprint Goal
   - ทบทวน Capacity ของทีม
   - ระยะเวลา: 2-4 ชั่วโมง (สำหรับ Sprint 2 สัปดาห์)

4. **Select Items for Sprint / เลือกงานเข้าสปรินต์**
   - เลือก Items จาก Backlog ตาม Priority
   - ตรวจสอบ Capacity (Velocity Average)
   - แตก Story เป็น Tasks ย่อย
   - ตกลงร่วมกันกับทีม

5. **Create Sprint / สร้างสปรินต์**
   - ตั้งชื่อ (Sprint 1, Sprint 2, ...)
   - กำหนด Duration (1-4 สัปดาห์)
   - เขียน Sprint Goal

6. **Start Sprint / เริ่มสปรินต์**
   - Status = Active
   - Lock Sprint Scope (ห้ามเพิ่มงานระหว่าง Sprint ยกเว้นจำเป็น)
   - เริ่มนับ Burndown

7. **Daily Standup / ประชุมประจำวัน**
   - ทุกวัน 15 นาที
   - เมื่อวานทำอะไร?
   - วันนี้จะทำอะไร?
   - มีอุปสรรคอะไรไหม?

8. **Team Works on Sprint Items / ทีมทำงาน**
   - ย้าย Task บน Board (To Do → In Progress → Done)
   - อัปเดต % Complete
   - Log Time

9. **Sprint Review / รีวิวสปรินต์**
   - Demo ผลงานให้ Stakeholders ดู
   - รับ Feedback
   - ตรวจสอบ Sprint Goal สำเร็จหรือไม่

10. **Sprint Retrospective / ย้อนดูสปรินต์**
    - What went well? อะไรดี?
    - What to improve? อะไรควรปรับปรุง?
    - Action Items สำหรับ Sprint ถัดไป

11. **Close Sprint / ปิดสปรินต์**
    - งานที่ไม่เสร็จ → ย้ายกลับ Backlog
    - คำนวณ Velocity (Story Points ที่ทำเสร็จ)
    - อัปเดต Burndown Chart

---

### 4. Kanban Board Flow / Flow คัมบัง

```
┌─────────────────────────────────────────────────────────────┐
│                      KANBAN BOARD                           │
│                                                             │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐      │
│  │ BACKLOG  │ │ TO DO    │ │ IN PROG  │ │ REVIEW   │      │
│  │          │ │ WIP: 5   │ │ WIP: 3   │ │ WIP: 2   │      │
│  │ ┌──────┐ │ │ ┌──────┐ │ │ ┌──────┐ │ │ ┌──────┐ │      │
│  │ │Card 1│ │ │ │Card 3│ │ │ │Card 5│ │ │ │Card 7│ │      │
│  │ └──────┘ │ │ └──────┘ │ │ └──────┘ │ │ └──────┘ │      │
│  │ ┌──────┐ │ │ ┌──────┐ │ │ ┌──────┐ │ │          │      │
│  │ │Card 2│ │ │ │Card 4│ │ │ │Card 6│ │ │          │      │
│  │ └──────┘ │ │ └──────┘ │ │ └──────┘ │ │          │      │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘      │
│                                                             │
│  ┌──────────┐                                              │
│  │ DONE     │  ◄── Swimlanes: Bug / Feature / Chore       │
│  │ ┌──────┐ │                                              │
│  │ │Card 8│ │                                              │
│  │ └──────┘ │                                              │
│  └──────────┘                                              │
└─────────────────────────────────────────────────────────────┘
```

```
┌─────────────────┐
│  Define Board   │
│  Columns        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set WIP Limits │
│  per Column     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Configure      │
│  Swimlanes      │
│  (By Type/      │
│   Priority/     │
│   Assignee)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add Cards      │
│  to Backlog     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Pull Card      │
│  to "To Do"     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Drag Card      │
│  to "In         │
│  Progress"      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check WIP      │
│  Limit          │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Under │  │Over Limit│
│Limit │  └──┬───────┘
└──┬───┘     │
   │         └──► Block Move
   │              ► Alert "WIP Exceeded"
   ▼
┌─────────────────┐
│  Move Through   │
│  Columns        │
│  (Drag & Drop)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Card Reaches   │
│  "Done"         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Cycle Time     │
│  & Lead Time    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Define Board Columns / กำหนดคอลัมน์**
   - Backlog → To Do → In Progress → Review → Testing → Done
   - สามารถ Customize ได้ตามกระบวนการทีม
   - สามารถเพิ่ม Sub-columns (เช่น Waiting for Review)

2. **Set WIP Limits / กำหนดขีดจำกัด WIP**
   - WIP = Work In Progress
   - กำหนดจำนวนสูงสุดต่อ Column
   - ป้องกัน Overload ของทีม
   - แนะนำ: จำนวนสมาชิก × 1.5

3. **Configure Swimlanes / ตั้งค่า Swimlanes**
   - แบ่งตาม Type: Bug / Feature / Chore
   - แบ่งตาม Priority: High / Medium / Low
   - แบ่งตาม Assignee
   - แบ่งตาม Epic

4. **Add Cards to Backlog / เพิ่มการ์ดเข้า Backlog**
   - สร้าง Card พร้อมรายละเอียด
   - กำหนด Labels, Priority, Assignee
   - เพิ่ม Attachments

5. **Pull Card / ดึงการ์ด**
   - ระบบ Pull-based (ดึงงานเมื่อพร้อม)
   - ไม่ Push งานให้ทีม
   - ตรวจสอบ WIP Limit ก่อนดึง

6. **Drag & Drop / ลากและวาง**
   - ลากการ์ดข้ามคอลัมน์
   - ระบบตรวจสอบ WIP Limit อัตโนมัติ
   - บันทึก Timestamp ทุกครั้งที่ย้าย

7. **Check WIP Limit / ตรวจสอบ WIP Limit**
   - Under Limit: อนุญาตให้ย้าย
   - Over Limit: บล็อกการย้าย + แจ้งเตือน

8. **Calculate Cycle Time & Lead Time / คำนวณเวลา**
   - Cycle Time: เวลาตั้งแต่เริ่มทำจนเสร็จ
   - Lead Time: เวลาตั้งแต่สร้างจนเสร็จ
   - Throughput: จำนวนงานที่เสร็จต่อสัปดาห์

---

### 5. Gantt Chart Flow / Flow แกนต์ชาร์ต

```
┌─────────────────┐
│  Open Gantt     │
│  View           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Load Tasks     │
│  with Timeline  │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────────────────┐
│  GANTT CHART VIEW                               │
│                                                 │
│  Task        │ W1  │ W2  │ W3  │ W4  │ W5     │
│  ────────────┼─────┼─────┼─────┼─────┼─────   │
│  Epic 1      │████████████│     │     │        │
│   ├ Task A   │█████│     │     │     │        │
│   ├ Task B   │     │█████│     │     │        │
│   └ Task C   │     │ ████████──┤     │        │
│  ◆ Milestone │     │     │  ◆  │     │        │
│  Epic 2      │     │     │ ██████████████     │
│   ├ Task D   │     │     │█████│     │        │
│   └ Task E   │     │     │     │██████████    │
│                                                 │
│  ──── Dependency Link                           │
│  ◆    Milestone                                 │
│  ████ Task Duration                             │
└────────┬────────────────────────────────────────┘
         │
         ▼
┌─────────────────┐
│  Set Task       │
│  Dependencies   │
│  - FS (Finish   │
│    to Start)    │
│  - SS (Start    │
│    to Start)    │
│  - FF (Finish   │
│    to Finish)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Critical Path  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Milestones │
│  (Key Dates)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Resource       │
│  Allocation     │
│  - Assign People│
│  - Check Overload│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Drag to Adjust │
│  Timeline       │
│  (Auto-update   │
│   Dependencies) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Track Progress │
│  vs Baseline    │
│  (Planned vs    │
│   Actual)       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Open Gantt View / เปิดมุมมอง Gantt**
   - สลับจาก Board/List มาเป็น Gantt View
   - รองรับ Zoom (Day/Week/Month/Quarter)

2. **Load Tasks with Timeline / โหลดงานพร้อมไทม์ไลน์**
   - แสดงงานทั้งหมดเป็นแถบบนแกนเวลา
   - จัดกลุ่มตาม Epic/Phase
   - แสดง % Complete บนแถบ

3. **Set Task Dependencies / กำหนดความสัมพันธ์ระหว่างงาน**
   - Finish-to-Start (FS): งาน A เสร็จก่อน งาน B เริ่ม
   - Start-to-Start (SS): งาน A เริ่มพร้อม งาน B
   - Finish-to-Finish (FF): งาน A เสร็จพร้อม งาน B
   - ลากเส้นเชื่อมระหว่างงาน

4. **Calculate Critical Path / คำนวณเส้นทางวิกฤต**
   - หาลำดับงานที่ยาวที่สุด
   - งานบน Critical Path = ถ้าล่าช้าจะกระทบ End Date
   - แสดงด้วยสีแดงบน Chart

5. **Set Milestones / กำหนด Milestones**
   - เป็นจุดตรวจสอบสำคัญ (ไม่มี Duration)
   - แสดงเป็นเครื่องหมาย ◆ บน Chart
   - เช่น "MVP Release", "UAT Complete"

6. **Resource Allocation / จัดสรรทรัพยากร**
   - กำหนดคนรับผิดชอบแต่ละงาน
   - ตรวจสอบ Overallocation (คนถูก Assign มากเกินไป)
   - แสดง Resource Utilization Chart

7. **Drag to Adjust Timeline / ลากปรับไทม์ไลน์**
   - ลากแถบเพื่อเลื่อนวัน
   - Auto-update งานที่ Dependent
   - แจ้งเตือนถ้ากระทบ Milestone

8. **Track Progress vs Baseline / ติดตามความคืบหน้า**
   - เปรียบเทียบ Planned vs Actual
   - แสดง Baseline (แผนเดิม) กับ Current (ปัจจุบัน)
   - คำนวณ Schedule Variance

---

### 6. Time Tracking Flow / Flow การติดตามเวลา

```
┌─────────────────┐
│  Select Task    │
│  to Track       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Start Timer    │
│  (Click Start)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Timer Running  │
│  [00:45:30]     │
│  - Can Pause    │
│  - Can Switch   │
│    Task         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Stop Timer     │
│  (Click Stop)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review Time    │
│  Entry          │
│  - Duration     │
│  - Description  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Classify       │
│  Billable /     │
│  Non-Billable   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Billable│ │Non-Bill  │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Internal Hours
   │
   ▼
┌─────────────────┐
│  Link to        │
│  Invoice        │
│  (Optional)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Manager        │
│  Approves       │
│  Time Entry     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Timesheet      │
│  Report         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Select Task to Track / เลือกงานที่จะจับเวลา**
   - เลือกจาก Task List
   - เลือกจาก Board
   - เลือกจาก Recent Tasks

2. **Start Timer / เริ่มจับเวลา**
   - กด Start Timer
   - เริ่มนับเวลาอัตโนมัติ
   - แสดง Timer บน Toolbar/Widget

3. **Timer Running / ตัวจับเวลาทำงาน**
   - แสดงเวลาที่ผ่านไป
   - สามารถ Pause/Resume
   - สามารถสลับ Task ได้ (Timer เดิมหยุดอัตโนมัติ)

4. **Stop Timer / หยุดจับเวลา**
   - กด Stop Timer
   - บันทึกเวลาที่ใช้ไป
   - สามารถ Manual Entry (ถ้าลืมกด)

5. **Review Time Entry / ตรวจสอบ Time Entry**
   - ตรวจ Duration ว่าถูกต้อง
   - เพิ่ม Description ว่าทำอะไร
   - แก้ไขเวลาได้ (ถ้ามีสิทธิ์)

6. **Classify Billable/Non-Billable / จัดประเภทเวลา**
   - Billable: เวลาที่คิดค่าบริการลูกค้าได้
   - Non-Billable: เวลาภายในองค์กร (ประชุม, Training)
   - กำหนด Hourly Rate (ถ้า Billable)

7. **Link to Invoice / เชื่อมกับใบแจ้งหนี้**
   - Billable Hours → สร้าง Invoice
   - คำนวณ Amount = Hours × Rate
   - Track Invoice Status

8. **Manager Approves / ผู้จัดการอนุมัติ**
   - ตรวจสอบ Time Entry ที่ส่งมา
   - Approve / Reject พร้อมเหตุผล
   - Lock Time Entry หลังอนุมัติ

9. **Generate Timesheet Report / สร้างรายงาน Timesheet**
   - รายงานรายวัน/สัปดาห์/เดือน
   - รายงานตาม Project / Task / Member
   - Export PDF / Excel

---

### 7. File & Document Flow / Flow เอกสารและไฟล์

```
┌─────────────────┐
│  Upload File    │
│  - Drag & Drop  │
│  - Browse       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate File  │
│  - Size Limit   │
│  - File Type    │
│  - Virus Scan   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Show Error
   │              (File too large/
   │               Type not allowed)
   ▼
┌─────────────────┐
│  Store File     │
│  (S3/GCS)       │
│  Version = 1    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Link to Task   │
│  / Project      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add Metadata   │
│  - Tags         │
│  - Description  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Team Members   │
│  Can:           │
│  - View         │
│  - Comment      │
│  - Download     │
│  - Edit         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Upload New     │
│  Version        │
│  Version = N+1  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Version        │
│  History        │
│  - Compare      │
│  - Rollback     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Upload File / อัปโหลดไฟล์**
   - Drag & Drop ลง Task หรือ Project
   - Browse จาก Computer
   - Upload จาก Cloud Drive (Google Drive, Dropbox)

2. **Validate File / ตรวจสอบไฟล์**
   - ตรวจ Size Limit (เช่น Max 100MB)
   - ตรวจ File Type ที่อนุญาต
   - Virus/Malware Scan

3. **Store File / จัดเก็บไฟล์**
   - Upload ไปยัง Object Storage (S3/GCS)
   - สร้าง Version = 1
   - Generate Thumbnail (สำหรับรูปภาพ)

4. **Link to Task/Project / เชื่อมกับงาน/โครงการ**
   - เชื่อม File กับ Task ที่เกี่ยวข้อง
   - เชื่อมกับ Project
   - เชื่อมกับ Comment

5. **Add Metadata / เพิ่ม Metadata**
   - Tags สำหรับค้นหา
   - Description อธิบายไฟล์
   - Category หมวดหมู่

6. **Team Members Interact / สมาชิกทีมใช้งาน**
   - View: ดูไฟล์ Preview
   - Comment: แสดงความเห็นบนไฟล์
   - Download: ดาวน์โหลดไฟล์
   - Edit: แก้ไข (ตามสิทธิ์)

7. **Upload New Version / อัปโหลดเวอร์ชันใหม่**
   - อัปโหลดไฟล์ใหม่ทับ
   - Version เพิ่มอัตโนมัติ
   - เก็บ Version เก่าไว้

8. **Version History / ประวัติเวอร์ชัน**
   - ดูรายการ Version ทั้งหมด
   - Compare ความแตกต่าง
   - Rollback กลับไป Version เดิม

---

### 8. Reporting Flow / Flow การรายงาน

```
┌─────────────────┐
│  Open Reports   │
│  Dashboard      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Report  │
│  Type           │
│  - Burndown     │
│  - Velocity     │
│  - Resource     │
│  - Budget       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Filters    │
│  - Project      │
│  - Sprint       │
│  - Date Range   │
│  - Team Member  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Query Data     │
│  from Database  │
└────────┬────────┘
         │
         ▼
┌───────────────────────────────────────┐
│  REPORT EXAMPLES                      │
│                                       │
│  Burndown Chart    Velocity Chart     │
│  SP│               SP│                │
│  30│╲               │    ┌──┐        │
│  20│  ╲  ╲         │┌──┐│  │        │
│  10│    ╲  ╲       ││  ││  │┌──┐    │
│   0│──────╲─►      │└──┘└──┘└──┘    │
│    └──────────      └──────────      │
│    Day 1→10         Sprint 1→3       │
│                                       │
│  Resource %        Budget vs Actual   │
│  100│████│         │  Plan  Actual   │
│   75│████│████│    │ $100K  $85K     │
│   50│████│████│    │  ██    ██       │
│    0└─────────     │  ██    ██       │
│     Alice  Bob     └──────────       │
└───────────────────────────────────────┘
         │
         ▼
┌─────────────────┐
│  Export Report   │
│  - PDF           │
│  - Excel         │
│  - Share Link    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Schedule Auto   │
│  Report          │
│  (Weekly/Monthly)│
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Open Reports Dashboard / เปิดหน้ารายงาน**
   - เข้าถึงจาก Project Menu
   - แสดง Dashboard พร้อม Widget
   - Custom Dashboard ได้

2. **Select Report Type / เลือกประเภทรายงาน**
   - **Burndown Chart**: แสดงงานที่เหลือ vs เวลา
   - **Velocity Chart**: Story Points ที่ทำเสร็จต่อ Sprint
   - **Resource Utilization**: % การใช้ทรัพยากรของแต่ละคน
   - **Budget vs Actual**: งบประมาณ vs ค่าใช้จ่ายจริง
   - **Cumulative Flow Diagram**: สถานะงานรวมตามเวลา

3. **Set Filters / ตั้งค่าตัวกรอง**
   - เลือก Project
   - เลือก Sprint
   - กำหนด Date Range
   - เลือก Team Member

4. **Query Data / ดึงข้อมูล**
   - Query จาก Database
   - Aggregate ข้อมูลตาม Filter
   - คำนวณ Metrics

5. **Generate Charts / สร้างกราฟ**
   - Burndown: เส้นกราฟแสดง Remaining Work
   - Velocity: Bar Chart แสดง Sprint Performance
   - Resource: Stacked Bar แสดง Allocation
   - Budget: เปรียบเทียบ Planned vs Actual Cost

6. **Export Report / ส่งออกรายงาน**
   - Export PDF (พร้อมกราฟ)
   - Export Excel (ข้อมูลดิบ)
   - สร้าง Share Link (View Only)
   - ส่ง Email ให้ Stakeholders

7. **Schedule Auto Report / ตั้งเวลารายงานอัตโนมัติ**
   - กำหนดส่งรายงานรายสัปดาห์/เดือน
   - กำหนดผู้รับ
   - กำหนด Format

---

## 📝 Notes / หมายเหตุ

### Agile/Scrum/Kanban Best Practices / แนวปฏิบัติที่ดี

- **Sprint Length**: แนะนำ 2 สัปดาห์สำหรับทีมใหม่
- **WIP Limits**: เริ่มจาก จำนวนสมาชิก × 1.5 แล้วปรับตามจริง
- **Velocity**: ใช้ค่าเฉลี่ย 3 Sprint ย้อนหลัง
- **Definition of Done**: กำหนดร่วมกันทั้งทีม

### Integration Points / จุดเชื่อมต่อ

- **Git Integration**: เชื่อม Task กับ Branch/Commit/PR
- **Slack Integration**: แจ้งเตือน Task Update, Sprint Events
- **Calendar Integration**: ซิงค์ Meetings, Due Dates
- **CI/CD Integration**: อัปเดต Task Status จาก Build/Deploy

### Performance Optimization / การเพิ่มประสิทธิภาพ

- ใช้ WebSocket สำหรับ Real-time Board Updates
- ใช้ Lazy Loading สำหรับ Gantt Chart ขนาดใหญ่
- ใช้ Redis Cache สำหรับ Dashboard Metrics
- ใช้ Background Jobs สำหรับ Report Generation
- ใช้ Pagination สำหรับ Task List ที่มีจำนวนมาก

---

**Last Updated:** February 24, 2026
