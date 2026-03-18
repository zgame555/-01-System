# HRM System Flow / Flow ระบบบริหารทรัพยากรบุคคล (HRMS)

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ HRM/HRMS ครอบคลุมกระบวนการสำคัญต่างๆ ตั้งแต่การสรรหาบุคลากร การปฐมนิเทศ การบันทึกเวลาทำงาน การลา การจ่ายเงินเดือน การประเมินผล การลาออก การฝึกอบรม และโครงสร้างองค์กร

---

## 🔄 Core Flows / Flow หลัก

### 1. Recruitment Flow / Flow การสรรหาบุคลากร

```
┌─────────────────┐
│  Manpower       │
│  Requisition    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Job Posting    │
│  Creation       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Publish to     │
│  Channels       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Application    │
│  Collection     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Resume         │
│  Screening      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Reject│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Send Rejection Email
   │
   ▼
┌─────────────────┐
│  Interview      │
│  Scheduling     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Interview      │
│  Evaluation     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Move to Talent Pool
   │
   ▼
┌─────────────────┐
│  Background     │
│  Check          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Offer Letter   │
│  Generation     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Accept│  │Reject│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Re-offer / Close Position
   │
   ▼
┌─────────────────┐
│  Trigger        │
│  Onboarding     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Manpower Requisition / การขออัตรากำลัง**
   - หัวหน้าแผนกส่งคำขออัตรากำลังคน (Headcount Request)
   - ระบุตำแหน่ง, แผนก, จำนวน, งบประมาณ
   - ผู้บริหาร HR อนุมัติคำขอ
   - อัปเดตสถานะ Requisition = Approved

2. **Job Posting Creation / การสร้างประกาศรับสมัครงาน**
   - สร้าง Job Description (JD) และ Job Specification (JS)
   - กำหนดคุณสมบัติ, ทักษะ, ประสบการณ์ที่ต้องการ
   - กำหนดช่วงเงินเดือน (Salary Range)
   - กำหนดวันเปิด-ปิดรับสมัคร

3. **Publish to Channels / เผยแพร่ไปยังช่องทางต่างๆ**
   - โพสต์บน Website บริษัท (Career Page)
   - โพสต์บน Job Board (JobThai, LinkedIn, Indeed)
   - แชร์ผ่าน Social Media
   - ส่งให้ Recruitment Agency (ถ้ามี)
   - เปิดรับ Internal Referral (Employee Referral Program)

4. **Application Collection / การรวบรวมใบสมัคร**
   - รับใบสมัครจากทุกช่องทาง
   - บันทึกข้อมูลผู้สมัครลงระบบ (Applicant Tracking System)
   - ส่ง Acknowledgment Email อัตโนมัติ
   - Tag แหล่งที่มาของผู้สมัคร (Source Tracking)

5. **Resume Screening / การคัดกรองเรซูเม่**
   - AI/Keyword Screening เบื้องต้น
   - HR Recruiter คัดกรองด้วยมือ
   - ให้คะแนน Candidate Score ตามเกณฑ์
   - แบ่ง Shortlist / Waitlist / Rejected

6. **Interview Scheduling / การนัดหมายสัมภาษณ์**
   - กำหนดรอบสัมภาษณ์ (Phone Screen, Technical, HR, Final)
   - ส่ง Calendar Invite ให้ผู้สมัครและกรรมการ
   - จัดห้องสัมภาษณ์หรือ Video Call Link
   - ส่ง Reminder ก่อนวันสัมภาษณ์

7. **Interview Evaluation / การประเมินผลสัมภาษณ์**
   - กรรมการแต่ละท่านให้คะแนนตามเกณฑ์ (Scorecard)
   - บันทึกข้อเสนอแนะ (Interview Feedback)
   - สรุปผลรวมและจัดอันดับ
   - ตัดสินใจ Pass / Fail / Hold

8. **Background Check / การตรวจสอบประวัติ**
   - ตรวจสอบประวัติอาชญากรรม
   - ยืนยันวุฒิการศึกษาและประสบการณ์ทำงาน
   - ตรวจสอบ Reference จากที่ทำงานเดิม
   - ตรวจสุขภาพก่อนเข้าทำงาน (ถ้ากำหนด)

9. **Offer Letter Generation / การสร้างจดหมายเสนองาน**
   - กำหนดเงินเดือน, สวัสดิการ, วันเริ่มงาน
   - สร้าง Offer Letter จาก Template
   - ส่งให้ผู้บริหารอนุมัติ
   - ส่ง Offer Letter ให้ผู้สมัครผ่าน Email / ระบบ

10. **Trigger Onboarding / เริ่มกระบวนการปฐมนิเทศ**
    - เมื่อผู้สมัครตอบรับ → สร้าง Employee Record
    - ส่งข้อมูลไปยัง Onboarding Flow
    - แจ้ง IT, Admin, หัวหน้าแผนก เตรียมอุปกรณ์

---

### 2. Employee Onboarding Flow / Flow การปฐมนิเทศพนักงานใหม่

```
┌─────────────────┐
│  Pre-boarding    │
│  Preparation    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Document       │
│  Collection     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Document       │
│  Verification   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Request Missing Documents
   │
   ▼
┌─────────────────┐
│  Account &      │
│  System Setup   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Orientation    │
│  Day-1 Program  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Training       │
│  Schedule       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Buddy / Mentor │
│  Assignment     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Probation      │
│  Tracking       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Pass  │  │Extend /  │
│      │  │Terminate │
└──┬───┘  └──────────┘
   │
   ▼
┌─────────────────┐
│  Confirm as     │
│  Permanent      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Pre-boarding Preparation / การเตรียมการก่อนเข้างาน**
   - ส่ง Welcome Email พร้อมรายละเอียดวันเริ่มงาน
   - ส่งรายการเอกสารที่ต้องเตรียม (Document Checklist)
   - IT เตรียม Account (Email, Slack, VPN, Software License)
   - Admin เตรียมอุปกรณ์ (โน้ตบุ๊ก, บัตรพนักงาน, โต๊ะทำงาน)
   - หัวหน้าแผนกเตรียมแผนงาน 30-60-90 วัน

2. **Document Collection / การเก็บเอกสาร**
   - สำเนาบัตรประชาชน / หนังสือเดินทาง
   - สำเนาทะเบียนบ้าน
   - วุฒิการศึกษา / ใบรับรองผลการเรียน
   - หนังสือรับรองการทำงาน (จากที่เก่า)
   - ใบรับรองแพทย์
   - สำเนาบัญชีธนาคาร (สำหรับโอนเงินเดือน)
   - รูปถ่าย, แบบฟอร์มภาษี (ภ.ง.ด.), ประกันสังคม

3. **Document Verification / การตรวจสอบเอกสาร**
   - ตรวจความถูกต้องและครบถ้วน
   - Scan และจัดเก็บในระบบ Digital Filing
   - ตรวจสอบความถูกต้องกับข้อมูลที่สมัคร
   - ถ้าเอกสารไม่ครบ → ส่ง Reminder ให้ส่งเพิ่ม

4. **Account & System Setup / การตั้งค่าบัญชีและระบบ**
   - สร้าง Employee ID
   - สร้าง Email Account บริษัท
   - กำหนดสิทธิ์เข้าใช้ระบบต่างๆ (HRIS, ERP, CRM)
   - ตั้งค่า Fingerprint / Face Recognition สำหรับลงเวลา
   - ลงทะเบียนในระบบประกันสังคม
   - ลงทะเบียนสวัสดิการ (ประกันสุขภาพ, กองทุนสำรองเลี้ยงชีพ)

5. **Orientation Day-1 Program / โปรแกรมปฐมนิเทศวันแรก**
   - ต้อนรับและแนะนำบริษัท (Company Overview)
   - แนะนำวัฒนธรรมองค์กร (Culture & Values)
   - อธิบายกฎระเบียบและสวัสดิการ
   - พาทัวร์สำนักงาน
   - แนะนำทีมและเพื่อนร่วมงาน

6. **Training Schedule / กำหนดการฝึกอบรม**
   - จัดตาราง Mandatory Training (ความปลอดภัย, PDPA, จริยธรรม)
   - จัดตาราง Role-specific Training
   - กำหนด E-learning Courses ที่ต้องเรียน
   - ตั้ง Deadline สำหรับแต่ละหลักสูตร

7. **Buddy / Mentor Assignment / การมอบหมายพี่เลี้ยง**
   - เลือก Buddy จากทีมเดียวกัน
   - กำหนดระยะเวลา Mentoring (เช่น 3 เดือน)
   - สร้าง Check-in Schedule ระหว่าง Buddy กับ New Hire
   - บันทึก Feedback จาก Mentoring Session

8. **Probation Tracking / การติดตามช่วงทดลองงาน**
   - กำหนดระยะเวลาทดลองงาน (เช่น 120 วัน)
   - ตั้ง KPI/Goals สำหรับช่วงทดลองงาน
   - กำหนด Check-in Points (30, 60, 90 วัน)
   - หัวหน้าประเมินผลแต่ละรอบ
   - ส่ง Reminder อัตโนมัติก่อนครบกำหนด
   - ตัดสินใจ: ผ่านทดลองงาน / ขยายเวลา / เลิกจ้าง

---

### 3. Attendance & Time Tracking Flow / Flow การบันทึกเวลาและการเข้างาน

```
┌─────────────────┐
│  Employee       │
│  Clock In       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify         │
│  Identity       │
│  (Bio/GPS/PIN)  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Retry / Alert HR
   │
   ▼
┌─────────────────┐
│  Record         │
│  Timestamp      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check          │
│  Late / Early   │
└────────┬────────┘
         │
    ┌────┴────────┐
    │             │
    ▼             ▼
┌──────┐   ┌──────────┐
│On    │   │Late /    │
│Time  │   │Early Out │
└──┬───┘   └──┬───────┘
   │          │
   │          └──► Flag & Notify Manager
   │
   ▼
┌─────────────────┐
│  Employee       │
│  Clock Out      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Work Hours     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Overtime       │
│  Detection      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Normal│  │Overtime  │
│Hours │  │Detected  │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► OT Approval Workflow
   │
   ▼
┌─────────────────┐
│  Daily          │
│  Attendance     │
│  Summary        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Monthly        │
│  Timesheet      │
│  Report         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Employee Clock In / การลงเวลาเข้างาน**
   - พนักงานลงเวลาเข้าผ่านช่องทางที่กำหนด
   - รองรับหลายวิธี: Fingerprint, Face Recognition, GPS Mobile App, RFID Card, PIN
   - รองรับการลงเวลาหลายสาขา (Multi-location)

2. **Verify Identity / การยืนยันตัวตน**
   - Biometric Matching (ลายนิ้วมือ / ใบหน้า)
   - GPS Geofencing (ตรวจสอบว่าอยู่ในพื้นที่สำนักงาน)
   - IP Address Validation (สำหรับ Work From Home)
   - ถ้ายืนยันไม่ผ่าน → แจ้งเตือน HR / ให้ลองใหม่

3. **Record Timestamp / บันทึกเวลา**
   - บันทึก Clock-in Time พร้อม Location Data
   - บันทึกวิธีการลงเวลา (Method)
   - บันทึก Device Information
   - จัดเก็บใน Attendance Database

4. **Check Late / Early / ตรวจสอบสาย-ออกก่อน**
   - เทียบกับ Shift Schedule ของพนักงาน
   - Late: มาหลังเวลาเข้างาน (Grace Period 5-15 นาที)
   - Early Out: ออกก่อนเวลาเลิกงาน
   - Absent: ไม่มีบันทึกการเข้างานทั้งวัน
   - สถานะ Late/Early → Flag สีแดง + แจ้งหัวหน้า

5. **Employee Clock Out / การลงเวลาออกงาน**
   - ลงเวลาออกผ่านช่องทางเดียวกัน
   - ระบบบันทึก Clock-out Time
   - ถ้าลืม Clock Out → ส่ง Reminder / ให้กรอกเวลาย้อนหลัง

6. **Calculate Work Hours / คำนวณชั่วโมงทำงาน**
   - คำนวณจาก Clock-in ถึง Clock-out
   - หักเวลาพัก (Break Time)
   - รองรับ Flexible Hours / Shift Work
   - รองรับหลาย Clock-in/out ต่อวัน (Split Shift)

7. **Overtime Detection / ตรวจจับการทำงานล่วงเวลา**
   - เปรียบเทียบชั่วโมงจริงกับชั่วโมงมาตรฐาน
   - ตรวจจับ OT อัตโนมัติ (ทำงานเกิน 8 ชม./วัน)
   - แยกประเภท OT: วันธรรมดา (1.5x), วันหยุด (2x-3x)
   - ส่ง OT Request ให้หัวหน้าอนุมัติ

8. **Daily Attendance Summary / สรุปการเข้างานรายวัน**
   - สรุปสถานะรายวัน: Present, Late, Absent, Leave, WFH
   - Dashboard แสดง Real-time สำหรับ HR/Manager
   - แจ้งเตือนอัตโนมัติเมื่อมี Anomaly (เช่น ขาดงาน 3 วันติด)

9. **Monthly Timesheet Report / รายงาน Timesheet รายเดือน**
   - สรุปวันทำงาน, วันลา, วันหยุด, OT ต่อเดือน
   - พนักงาน Review และยืนยัน Timesheet
   - หัวหน้าอนุมัติ Timesheet
   - ส่งข้อมูลไปยัง Payroll Processing

---

### 4. Leave Management Flow / Flow การจัดการวันลา

```
┌─────────────────┐
│  Employee       │
│  Leave Request  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Leave    │
│  Balance        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Has   │  │No        │
│Balance│  │Balance   │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Reject / Suggest Unpaid Leave
   │
   ▼
┌─────────────────┐
│  Conflict       │
│  Check          │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│No    │  │Conflict  │
│Conflict│ │Found     │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Warn: Team Overlap
   │
   ▼
┌─────────────────┐
│  Manager        │
│  Approval       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Approve│  │Reject│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Notify Employee (Reason)
   │
   ▼
┌─────────────────┐
│  HR Approval    │
│  (If Required)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Deduct Leave   │
│  Balance        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update         │
│  Calendar &     │
│  Attendance     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify Team    │
│  & Manager      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Employee Leave Request / การยื่นขอลา**
   - เลือกประเภทวันลา: ลาป่วย (Sick), ลาพักร้อน (Annual), ลากิจ (Personal), ลาคลอด (Maternity), ลาบวช (Ordination), อื่นๆ
   - ระบุวันเริ่มต้น-สิ้นสุด และจำนวนวัน
   - ลาครึ่งวัน (Half-day) รองรับ เช้า/บ่าย
   - แนบเอกสาร (ใบรับรองแพทย์, หลักฐานอื่นๆ)
   - ระบุเหตุผลการลา

2. **Check Leave Balance / ตรวจสอบวันลาคงเหลือ**
   - ตรวจสอบจำนวนวันลาคงเหลือตามประเภท
   - ตรวจสอบ Carry Over จากปีก่อน (ถ้ามี)
   - ถ้าวันลาไม่พอ → แนะนำลาไม่รับค่าจ้าง (Unpaid Leave) หรือปฏิเสธ

3. **Conflict Check / ตรวจสอบความขัดแย้ง**
   - ตรวจสอบว่ามีคนในทีมลาซ้อนกันหรือไม่
   - ตรวจสอบ Minimum Staffing ของแผนก
   - ตรวจสอบว่าตรงกับ Critical Period / Blackout Dates หรือไม่
   - ถ้าขัดแย้ง → แสดง Warning (แต่ยังส่งคำขอได้)

4. **Manager Approval / หัวหน้าอนุมัติ**
   - หัวหน้าได้รับ Notification ขอลา
   - ดูปฏิทินทีม (Team Calendar) ประกอบการตัดสินใจ
   - อนุมัติ / ปฏิเสธ / ขอข้อมูลเพิ่มเติม
   - ถ้าหัวหน้าไม่ตอบภายในเวลากำหนด → Auto Escalation

5. **HR Approval / HR อนุมัติ (ถ้าจำเป็น)**
   - บางประเภทวันลาต้องผ่าน HR เพิ่ม (เช่น ลาคลอด, ลาไม่รับค่าจ้างเกิน X วัน)
   - HR ตรวจสอบเอกสารประกอบ
   - Multi-level Approval สำหรับกรณีพิเศษ

6. **Deduct Leave Balance / หักวันลาคงเหลือ**
   - หักจำนวนวันลาจากยอดคงเหลือ
   - อัปเดต Leave Ledger
   - บันทึก Transaction Log

7. **Update Calendar & Attendance / อัปเดตปฏิทินและระบบเข้างาน**
   - เพิ่มวันลาในปฏิทินบริษัท / ทีม
   - อัปเดต Attendance Record เป็นสถานะ "On Leave"
   - Sync กับ Google Calendar / Outlook (ถ้าเชื่อมต่อ)

8. **Notify Team & Manager / แจ้งเตือนทีมและหัวหน้า**
   - ส่ง Email/Push Notification แจ้งผลอนุมัติให้พนักงาน
   - แจ้งเตือนทีมว่ามีสมาชิกลา
   - อัปเดตสถานะใน Team Dashboard

---

### 5. Payroll Processing Flow / Flow การประมวลผลเงินเดือน

```
┌─────────────────┐
│  Payroll        │
│  Cycle Start    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Collect        │
│  Attendance     │
│  Data           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Collect Leave  │
│  & OT Data      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Gross Earnings │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Deductions     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Tax (WHT)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Social Security│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Provident Fund │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Net Pay        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Payroll        │
│  Review &       │
│  Approval       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Approve│ │Reject│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Fix & Recalculate
   │
   ▼
┌─────────────────┐
│  Generate       │
│  Payslip        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Bank Transfer  │
│  (Batch)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Payslip   │
│  to Employee    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Statutory      │
│  Filing         │
│  (Tax/SSO)      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Payroll Cycle Start / เริ่มรอบการจ่ายเงินเดือน**
   - กำหนดรอบเงินเดือน (Monthly: วันที่ 1-สิ้นเดือน)
   - ล็อค Cut-off Date สำหรับรับข้อมูล
   - แจ้ง HR/Manager ส่งข้อมูลภายใน Deadline

2. **Collect Attendance Data / รวบรวมข้อมูลการเข้างาน**
   - ดึงข้อมูลจาก Time Tracking System
   - สรุปวันทำงาน, วันขาด, วันสาย
   - สรุป Timesheet ที่หัวหน้าอนุมัติแล้ว

3. **Collect Leave & OT Data / รวบรวมข้อมูลวันลาและ OT**
   - ดึงข้อมูลวันลาจาก Leave Management
   - ดึงข้อมูล OT ที่อนุมัติแล้ว
   - รวบรวม Allowances พิเศษ (เบี้ยเลี้ยง, ค่าเดินทาง, ค่ากะ)

4. **Calculate Gross Earnings / คำนวณรายได้รวม**
   - เงินเดือนฐาน (Base Salary)
   - ค่า OT (OT 1.5x, 2x, 3x ตามกฎหมายแรงงาน)
   - เบี้ยเลี้ยง (Allowances: ค่าตำแหน่ง, ค่าวิชาชีพ, ค่าครองชีพ)
   - Commission / Bonus (ถ้ามี)
   - ค่ากะ (Shift Allowance)

5. **Calculate Deductions / คำนวณรายการหัก**
   - หักขาดงาน / สาย (ตามนโยบายบริษัท)
   - หักเงินกู้ยืม (Loan Deduction)
   - หักค่าสวัสดิการ (ค่าที่พัก, ค่าอาหาร)
   - หักอื่นๆ (เช่น สหกรณ์ออมทรัพย์)

6. **Calculate Tax (WHT) / คำนวณภาษีหัก ณ ที่จ่าย**
   - คำนวณรายได้สะสมตั้งแต่ต้นปี (Year-to-Date)
   - คำนวณตามอัตราภาษีก้าวหน้า (Progressive Tax Rate)
   - หักค่าลดหย่อน (ค่าลดหย่อนส่วนตัว, คู่สมรส, บุตร, ประกันชีวิต, LTF/RMF)
   - คำนวณภาษีที่ต้องหักในเดือนนี้

7. **Calculate Social Security / คำนวณประกันสังคม**
   - คำนวณเงินสมทบ 5% ของเงินเดือน (ฐานไม่เกิน 15,000 บาท)
   - เพดานสูงสุด 750 บาท/เดือน
   - นายจ้างสมทบเท่ากัน

8. **Calculate Provident Fund / คำนวณกองทุนสำรองเลี้ยงชีพ**
   - หักตามอัตราที่พนักงานเลือก (3-15%)
   - นายจ้างสมทบตามนโยบาย
   - บันทึกยอดสะสม

9. **Calculate Net Pay / คำนวณเงินได้สุทธิ**
   - Net Pay = Gross Earnings - Deductions - Tax - SSO - PVD
   - ตรวจสอบความถูกต้อง (Validation)
   - เปรียบเทียบกับเดือนก่อนหน้า (Variance Check)

10. **Payroll Review & Approval / ตรวจสอบและอนุมัติ Payroll**
    - HR Manager ตรวจสอบ Payroll Summary
    - ตรวจดู Outlier / ค่าผิดปกติ
    - Finance Manager อนุมัติยอดจ่าย
    - ถ้าพบข้อผิดพลาด → แก้ไขและคำนวณใหม่

11. **Generate Payslip / สร้างสลิปเงินเดือน**
    - สร้าง Payslip PDF สำหรับพนักงานแต่ละคน
    - แสดงรายละเอียด: รายได้, รายหัก, ภาษี, SSO, Net Pay
    - แสดงยอดสะสม Year-to-Date

12. **Bank Transfer (Batch) / โอนเงินเข้าบัญชีธนาคาร**
    - สร้าง Bank Transfer File (Format ตามธนาคาร)
    - อัปโหลดไฟล์ไปยังระบบธนาคาร (Internet Banking)
    - รองรับหลายธนาคาร
    - บันทึก Transaction Reference

13. **Send Payslip to Employee / ส่งสลิปให้พนักงาน**
    - ส่ง Payslip ผ่าน Email / แอปพลิเคชัน HRIS
    - พนักงานดาวน์โหลดสลิปได้ตลอด
    - เก็บ Archive สลิปย้อนหลัง

14. **Statutory Filing / ยื่นเอกสารต่อหน่วยงานรัฐ**
    - ยื่นแบบ ภ.ง.ด. 1 (รายเดือน) ต่อกรมสรรพากร
    - ยื่นแบบ สปส. 1-10 ต่อสำนักงานประกันสังคม
    - ยื่นแบบ ภ.ง.ด. 1ก (รายปี)
    - ออก 50 ทวิ ให้พนักงาน (สิ้นปี)

---

### 6. Performance Review Flow / Flow การประเมินผลการปฏิบัติงาน

```
┌─────────────────┐
│  Set Review     │
│  Period & Cycle │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define KPI     │
│  / OKR          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Manager        │
│  Approve Goals  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Mid-year       │
│  Check-in       │
│  (Optional)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Self           │
│  Assessment     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Manager        │
│  Review &       │
│  Rating         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  360° Feedback  │
│  (Optional)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calibration    │
│  Session        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Final Rating   │
│  & Feedback     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Employee       │
│  Acknowledgment │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Link to        │
│  Compensation   │
│  & Development  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Set Review Period & Cycle / กำหนดรอบการประเมิน**
   - กำหนดรอบประเมิน (รายไตรมาส / ครึ่งปี / รายปี)
   - กำหนดกำหนดการ (Timeline) สำหรับแต่ละขั้นตอน
   - ส่ง Notification เปิดรอบประเมินไปยังทุกคน

2. **Define KPI / OKR / กำหนดเป้าหมาย**
   - พนักงานกำหนด KPI / OKR ร่วมกับหัวหน้า
   - กำหนด Key Results / Target ที่วัดผลได้
   - กำหนด Weight ของแต่ละ KPI
   - แบ่งเป็น: Performance Goals, Development Goals, Value/Behavior Goals

3. **Manager Approve Goals / หัวหน้าอนุมัติเป้าหมาย**
   - หัวหน้า Review เป้าหมายว่าสอดคล้องกับเป้าหมายทีม/องค์กร
   - แก้ไขหรือเพิ่มเติม (ถ้าจำเป็น)
   - อนุมัติเป้าหมาย → Lock Goals

4. **Mid-year Check-in / ประเมินกลางรอบ (ถ้ามี)**
   - พนักงานอัปเดตความคืบหน้า
   - หัวหน้าให้ Feedback เบื้องต้น
   - ปรับเป้าหมาย (ถ้าจำเป็น เช่น เปลี่ยนโปรเจค)
   - บันทึก Check-in Notes

5. **Self Assessment / การประเมินตนเอง**
   - พนักงานประเมินผลงานตาม KPI แต่ละข้อ
   - ให้คะแนนตนเอง (Rating Scale: 1-5)
   - เขียนหลักฐานประกอบ (Evidence / Achievements)
   - ระบุจุดแข็งและจุดที่ต้องพัฒนา

6. **Manager Review & Rating / หัวหน้าประเมินและให้คะแนน**
   - หัวหน้า Review Self Assessment ของพนักงาน
   - ให้คะแนนแต่ละ KPI จากมุมมองหัวหน้า
   - เขียน Manager Comments / Justification
   - คำนวณคะแนนรวมถ่วงน้ำหนัก (Weighted Score)

7. **360° Feedback / การประเมินรอบด้าน (ถ้ามี)**
   - เลือกผู้ประเมิน: เพื่อนร่วมงาน, ลูกน้อง, คนข้ามแผนก
   - ส่งแบบประเมินให้ผู้ประเมินแต่ละท่าน
   - รวบรวม Feedback แบบ Anonymous
   - สรุปผล 360° เป็นรายงาน

8. **Calibration Session / การปรับเทียบคะแนน**
   - ผู้บริหารระดับแผนก/ฝ่ายประชุมร่วมกัน
   - เปรียบเทียบคะแนนข้ามทีมเพื่อความเป็นธรรม
   - ปรับคะแนนตาม Bell Curve / Forced Ranking (ถ้ามี)
   - ตกลง Final Rating สำหรับแต่ละคน

9. **Final Rating & Feedback / คะแนนสุดท้ายและ Feedback**
   - หัวหน้านัดประชุม 1-on-1 กับพนักงาน
   - แจ้ง Final Rating และเหตุผลประกอบ
   - ให้ Constructive Feedback
   - กำหนด Development Plan สำหรับรอบถัดไป

10. **Employee Acknowledgment / พนักงานรับทราบผล**
    - พนักงาน Review ผลประเมินในระบบ
    - ลงนามรับทราบ (Digital Signature)
    - สามารถเขียน Comment / Appeal ได้ (ถ้าไม่เห็นด้วย)

11. **Link to Compensation & Development / เชื่อมโยงค่าตอบแทนและการพัฒนา**
    - ส่งผลประเมินไปยัง Compensation Review (ปรับเงินเดือนประจำปี)
    - ส่งผลไปยัง Bonus Calculation
    - ส่งผลไปยัง Promotion Committee (ถ้าเข้าเกณฑ์)
    - สร้าง Individual Development Plan (IDP)

---

### 7. Employee Offboarding Flow / Flow การลาออก/พ้นสภาพพนักงาน

```
┌─────────────────┐
│  Resignation    │
│  / Termination  │
│  Request        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Manager        │
│  Acknowledgment │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  HR Process     │
│  & Last Day     │
│  Calculation    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Knowledge      │
│  Transfer       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Exit           │
│  Interview      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Asset Return   │
│  Checklist      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│All   │  │Incomplete│
│Done  │  │          │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Follow-up / Deduct from Final Pay
   │
   ▼
┌─────────────────┐
│  Revoke Access  │
│  & Accounts     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Final Pay      │
│  Calculation    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Issue          │
│  Documents      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Archive        │
│  Employee       │
│  Record         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Resignation / Termination Request / การยื่นลาออก-เลิกจ้าง**
   - พนักงานยื่นใบลาออกผ่านระบบหรือเป็นลายลักษณ์อักษร
   - ระบุวันลาออกมีผล (Effective Date)
   - ระยะเวลาแจ้งล่วงหน้าตามกฎหมาย/สัญญา (30 วัน)
   - กรณีเลิกจ้าง: HR สร้าง Termination Record พร้อมเหตุผล

2. **Manager Acknowledgment / หัวหน้ารับทราบ**
   - หัวหน้าได้รับแจ้งและรับทราบการลาออก
   - พูดคุยกับพนักงาน (Retention Discussion ถ้าเหมาะสม)
   - ยืนยันวันทำงานวันสุดท้าย (Last Working Day)
   - แจ้ง HR เพื่อดำเนินการ

3. **HR Process & Last Day Calculation / HR ดำเนินการ**
   - คำนวณวันทำงานวันสุดท้าย
   - คำนวณวันลาคงเหลือที่ต้องจ่ายเงินชดเชย
   - ตรวจสอบ Notice Period ว่าครบหรือไม่
   - กำหนด Offboarding Checklist

4. **Knowledge Transfer / การถ่ายโอนความรู้**
   - พนักงานส่งมอบงานให้ผู้รับช่วง (Successor)
   - จัดทำเอกสาร Handover Notes
   - ส่งมอบ Password, Access, Files สำคัญ
   - ฝึกอบรมผู้รับช่วงงาน (ถ้าจำเป็น)

5. **Exit Interview / การสัมภาษณ์ก่อนลาออก**
   - HR นัดสัมภาษณ์พนักงาน (Face-to-face หรือ Online Form)
   - ถามเหตุผลการลาออก
   - ถามความคิดเห็นเกี่ยวกับบริษัท, หัวหน้า, สวัสดิการ
   - บันทึกข้อมูลเพื่อวิเคราะห์ Turnover Insights

6. **Asset Return Checklist / การคืนทรัพย์สินบริษัท**
   - คืนโน้ตบุ๊ก / คอมพิวเตอร์
   - คืนบัตรพนักงาน (ID Card, Access Card)
   - คืนโทรศัพท์มือถือบริษัท (ถ้ามี)
   - คืนกุญแจ, Uniform, อุปกรณ์อื่นๆ
   - Checklist ต้องลงนามโดย IT, Admin, หัวหน้า

7. **Revoke Access & Accounts / ยกเลิกสิทธิ์การเข้าถึง**
   - ปิด Email Account บริษัท
   - ยกเลิกสิทธิ์ VPN, ระบบภายใน, Cloud Services
   - ลบ Fingerprint/Face จากระบบลงเวลา
   - ปิดสิทธิ์ Physical Access (ประตู, ตึก)
   - ดำเนินการในวันทำงานวันสุดท้ายหรือวันถัดไป

8. **Final Pay Calculation / คำนวณเงินงวดสุดท้าย**
   - เงินเดือนที่ค้างจ่าย (Pro-rata)
   - เงินชดเชยวันลาพักร้อนที่ไม่ได้ใช้
   - เงินชดเชยตามกฎหมายแรงงาน (กรณีเลิกจ้าง)
   - ค่าแจ้งเตือนล่วงหน้า (ถ้าไม่ได้แจ้งตามกำหนด)
   - หักค่าทรัพย์สินที่ไม่ได้คืน (ถ้ามี)
   - คำนวณภาษีสิ้นปี

9. **Issue Documents / ออกเอกสาร**
   - หนังสือรับรองการทำงาน (Certificate of Employment)
   - หนังสือผ่านงาน (Service Certificate)
   - ใบ 50 ทวิ (Tax Certificate)
   - หนังสือแจ้งออกจากประกันสังคม (สปส.6-09)
   - เอกสารกองทุนสำรองเลี้ยงชีพ (PVD Transfer/Withdrawal)

10. **Archive Employee Record / เก็บบันทึกพนักงาน**
    - อัปเดตสถานะ Employee = Inactive / Terminated
    - เก็บบันทึกวันลาออก, เหตุผล, Exit Interview
    - Retain ข้อมูลตามกฎหมาย (ขั้นต่ำ 2 ปี สำหรับข้อมูลภาษี, 10 ปีสำหรับข้อมูลบางประเภท)
    - ย้ายข้อมูลไปยัง Archive Storage

---

### 8. Training & Development Flow / Flow การฝึกอบรมและพัฒนาบุคลากร

```
┌─────────────────┐
│  Training       │
│  Needs          │
│  Analysis       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Annual         │
│  Training Plan  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Course / Event │
│  Creation       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Publish &      │
│  Open           │
│  Enrollment     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Employee       │
│  Enrollment     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Manager        │
│  Approval       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Approve│  │Reject│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Notify Employee (Reason)
   │
   ▼
┌─────────────────┐
│  Training       │
│  Delivery       │
│  (Online/       │
│   Classroom)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Attendance &   │
│  Completion     │
│  Tracking       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Pass  │  │Incomplete│
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Re-enroll / Follow-up
   │
   ▼
┌─────────────────┐
│  Assessment &   │
│  Evaluation     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Certificate    │
│  Issuance       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update         │
│  Employee       │
│  Skills Profile │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Training Needs Analysis / การวิเคราะห์ความต้องการฝึกอบรม**
   - วิเคราะห์จาก Performance Review (Skill Gaps)
   - วิเคราะห์จาก Competency Assessment
   - รับ Request จากหัวหน้าแผนก
   - วิเคราะห์จากการเปลี่ยนแปลงทางธุรกิจ/เทคโนโลยี
   - สำรวจความต้องการจากพนักงาน (Training Survey)

2. **Annual Training Plan / แผนฝึกอบรมประจำปี**
   - จัดทำแผนฝึกอบรมประจำปี
   - กำหนดงบประมาณ Training Budget
   - กำหนดหลักสูตร Mandatory vs Optional
   - แบ่งตาม Category: Technical, Soft Skills, Leadership, Compliance

3. **Course / Event Creation / สร้างหลักสูตร/กิจกรรม**
   - สร้างหลักสูตร: ชื่อ, คำอธิบาย, วัตถุประสงค์การเรียนรู้
   - กำหนดรูปแบบ: Classroom, Online (Live), E-learning, Workshop, On-the-Job
   - กำหนดวิทยากร (Internal / External Trainer)
   - กำหนดสถานที่, วันเวลา, จำนวนที่นั่ง
   - สร้างสื่อการเรียนรู้ (Course Material)

4. **Publish & Open Enrollment / เผยแพร่และเปิดรับสมัคร**
   - ประกาศหลักสูตรผ่าน HRIS / Email / Intranet
   - เปิดลงทะเบียน (Self-enrollment หรือ Manager Nomination)
   - กำหนด Enrollment Deadline
   - Mandatory Course → Auto-enroll พนักงานที่เกี่ยวข้อง

5. **Employee Enrollment / พนักงานลงทะเบียน**
   - พนักงานเลือกหลักสูตรที่สนใจ
   - ตรวจสอบ Prerequisite (ถ้ามี)
   - ตรวจสอบที่นั่งว่าง (Capacity Check)
   - บันทึก Enrollment Status = Pending Approval

6. **Manager Approval / หัวหน้าอนุมัติ**
   - หัวหน้าได้รับ Notification ขออนุมัติ
   - ตรวจสอบว่าไม่กระทบงาน
   - อนุมัติ / ปฏิเสธ พร้อมเหตุผล
   - Mandatory Course → อนุมัติอัตโนมัติ

7. **Training Delivery / จัดฝึกอบรม**
   - Classroom: จัดห้อง, อุปกรณ์, เอกสาร
   - Online Live: ส่ง Meeting Link (Zoom/Teams)
   - E-learning: เปิด Access ให้เข้าเรียน LMS
   - บันทึกการเข้าเรียน (Check-in/Check-out)

8. **Attendance & Completion Tracking / ติดตามการเข้าเรียนและเรียนจบ**
   - บันทึกเวลาเข้า-ออกการฝึกอบรม
   - E-learning: Track Progress (% completion)
   - กำหนดเกณฑ์ผ่าน (เช่น เข้าเรียน ≥ 80%, ทำแบบทดสอบผ่าน)
   - ถ้าไม่ครบ → Incomplete Status → นัดเรียนเพิ่ม/เรียนซ้ำ

9. **Assessment & Evaluation / ประเมินผล**
   - Pre-test / Post-test เพื่อวัดความรู้ก่อน-หลัง
   - แบบประเมินความพึงพอใจ (Training Satisfaction Survey)
   - ประเมินวิทยากร (Trainer Evaluation)
   - ประเมินการนำไปใช้งานจริง (Post-training Application - หลัง 1-3 เดือน)

10. **Certificate Issuance / ออกใบรับรอง**
    - ออก Certificate of Completion (Digital / PDF)
    - บันทึกใน Employee Training Record
    - External Certification → บันทึก Expiry Date สำหรับ Renewal Reminder

11. **Update Employee Skills Profile / อัปเดตโปรไฟล์ทักษะพนักงาน**
    - เพิ่ม Skill / Competency ที่ผ่านการอบรม
    - อัปเดต Skill Level (Beginner → Intermediate → Advanced)
    - เชื่อมโยงกับ Career Path / Succession Planning
    - คำนวณ Training Hours สะสมต่อคนต่อปี

---

### 9. Organization Structure Flow / Flow โครงสร้างองค์กร

```
┌─────────────────┐
│  Define         │
│  Organization   │
│  Chart          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create         │
│  Department     │
│  / Division     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define         │
│  Positions &    │
│  Job Grades     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Reporting  │
│  Line           │
│  (Hierarchy)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign         │
│  Employees to   │
│  Positions      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Handle         │
│  Transfer       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────────┐  ┌──────────┐
│Internal  │  │Cross-    │
│Transfer  │  │Dept      │
│(Same Dept)│ │Transfer  │
└──┬───────┘  └──┬───────┘
   │             │
   └──────┬──────┘
          │
          ▼
┌─────────────────┐
│  Approval       │
│  Workflow       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Handle         │
│  Promotion /    │
│  Demotion       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Org     │
│  Chart &        │
│  Records        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify         │
│  Stakeholders   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Define Organization Chart / กำหนดผังองค์กร**
   - กำหนดโครงสร้างระดับบน: Company → Business Unit → Division → Department → Section
   - กำหนด Cost Center สำหรับแต่ละหน่วยงาน
   - กำหนด Location / Branch (ถ้ามีหลายสาขา)

2. **Create Department / Division / สร้างแผนก-ฝ่าย**
   - กำหนด Department Code, ชื่อแผนก
   - กำหนด Department Head (หัวหน้าแผนก)
   - กำหนดงบประมาณ Headcount
   - กำหนดวันที่มีผล (Effective Date)

3. **Define Positions & Job Grades / กำหนดตำแหน่งและระดับงาน**
   - สร้าง Position Title (เช่น Software Engineer, HR Manager)
   - กำหนด Job Grade / Job Level (เช่น Junior, Senior, Lead, Manager)
   - กำหนด Salary Band ต่อ Grade
   - สร้าง Job Description (JD) สำหรับแต่ละตำแหน่ง
   - กำหนด Competency Requirements ต่อตำแหน่ง

4. **Set Reporting Line / กำหนดสายบังคับบัญชา**
   - กำหนด Direct Report (หัวหน้าตรง)
   - กำหนด Dotted Line Report (หัวหน้าเส้นประ - ถ้ามี)
   - กำหนด Skip Level Manager
   - สร้าง Hierarchy Tree

5. **Assign Employees to Positions / มอบหมายพนักงานเข้าตำแหน่ง**
   - เชื่อม Employee Record กับ Position
   - กำหนด Effective Date ที่เข้าตำแหน่ง
   - ตรวจสอบว่า Position ว่างอยู่หรือไม่
   - อัปเดต Organization Chart อัตโนมัติ

6. **Handle Transfer / การโอนย้าย**
   - **Internal Transfer (โอนย้ายในแผนก):** เปลี่ยน Position ภายในแผนกเดิม
   - **Cross-Department Transfer (โอนย้ายข้ามแผนก):** ย้ายไปแผนกอื่น
   - ต้องได้รับการอนุมัติจากหัวหน้าแผนกต้นทางและปลายทาง
   - กำหนด Transfer Effective Date
   - อัปเดต Reporting Line ใหม่

7. **Approval Workflow / กระบวนการอนุมัติ**
   - หัวหน้าแผนกต้นทางอนุมัติ
   - หัวหน้าแผนกปลายทางอนุมัติ
   - HR อนุมัติ
   - ผู้บริหารระดับสูงอนุมัติ (กรณีข้ามฝ่าย/ข้ามสาขา)

8. **Handle Promotion / Demotion / การเลื่อน-ลดตำแหน่ง**
   - **Promotion:** เลื่อนตำแหน่ง + ปรับ Job Grade + ปรับเงินเดือน
   - **Demotion:** ลดตำแหน่ง (กรณีผลงานไม่ผ่านเกณฑ์)
   - อ้างอิงผลจาก Performance Review
   - ต้องผ่านอนุมัติจาก Promotion Committee / HR
   - กำหนด Effective Date + New Salary

9. **Update Org Chart & Records / อัปเดตผังองค์กรและบันทึก**
   - อัปเดตผังองค์กรอัตโนมัติ
   - อัปเดต Employee Record (ตำแหน่ง, แผนก, เงินเดือน)
   - บันทึก Employment History (Transfer/Promotion Log)
   - อัปเดต Approval Workflow ตาม Reporting Line ใหม่

10. **Notify Stakeholders / แจ้งเตือนผู้เกี่ยวข้อง**
    - แจ้งพนักงานเกี่ยวกับการเปลี่ยนแปลง
    - แจ้งหัวหน้าเก่าและใหม่
    - แจ้ง IT เพื่ออัปเดตสิทธิ์ระบบ (ถ้าจำเป็น)
    - แจ้ง Payroll เพื่ออัปเดตข้อมูลเงินเดือน (กรณี Promotion)
    - ประกาศภายในองค์กร (ถ้าเป็นตำแหน่งสำคัญ)

---

## 📝 Notes / หมายเหตุ

### Best Practices / แนวปฏิบัติที่ดี

- **Self-Service Portal:** ให้พนักงานจัดการข้อมูลส่วนตัว, ยื่นใบลา, ดูสลิปเงินเดือน ด้วยตนเอง (Employee Self-Service / ESS)
- **Mobile First:** รองรับการใช้งานผ่านมือถือ (ลงเวลา, ยื่นลา, ดูสลิป)
- **Workflow Automation:** ใช้ Approval Workflow อัตโนมัติลดงาน Manual
- **Data-Driven HR:** ใช้ Dashboard & Analytics ประกอบการตัดสินใจ (Turnover Rate, Time-to-Hire, Training Hours)
- **Audit Trail:** บันทึกทุกการเปลี่ยนแปลงเพื่อตรวจสอบย้อนหลัง
- **Document Management:** จัดเก็บเอกสารแบบ Digital ลดการใช้กระดาษ
- **Multi-language:** รองรับหลายภาษาสำหรับองค์กรข้ามชาติ

### Integration Points / จุดเชื่อมต่อระบบ

- **ERP System:** เชื่อมต่อ Payroll กับระบบบัญชี (GL Posting)
- **Accounting:** ส่ง Journal Entry สำหรับค่าใช้จ่ายด้านบุคลากร
- **Banking:** เชื่อมต่อ Bank API สำหรับโอนเงินเดือนอัตโนมัติ
- **Government Portal:** เชื่อมต่อ e-Filing กรมสรรพากร, ประกันสังคม
- **Email & Calendar:** Sync กับ Google Workspace / Microsoft 365
- **Chat & Collaboration:** เชื่อมต่อ Slack / Teams สำหรับ Notification
- **LMS (Learning Management System):** เชื่อมกับระบบ E-learning
- **ATS (Applicant Tracking System):** เชื่อมกับ Job Board (LinkedIn, JobThai)
- **Biometric Devices:** เชื่อมต่อเครื่องสแกนนิ้ว/ใบหน้า
- **SSO (Single Sign-On):** เชื่อมระบบ Login กลางขององค์กร

### Legal Compliance / การปฏิบัติตามกฎหมาย

- **พ.ร.บ. คุ้มครองแรงงาน พ.ศ. 2541:** วันลา, ชั่วโมงทำงาน, ค่าล่วงเวลา, เงินชดเชย
- **พ.ร.บ. ประกันสังคม พ.ศ. 2533:** เงินสมทบ, สิทธิประโยชน์
- **ประมวลรัษฎากร (Revenue Code):** ภาษีหัก ณ ที่จ่าย, ค่าลดหย่อน
- **พ.ร.บ. คุ้มครองข้อมูลส่วนบุคคล (PDPA) พ.ศ. 2562:** การเก็บ/ใช้/เปิดเผยข้อมูลพนักงาน, Consent, Data Retention
- **พ.ร.บ. กองทุนสำรองเลี้ยงชีพ พ.ศ. 2530:** เงินสมทบ PVD, การจ่ายคืน
- **พ.ร.บ. แรงงานสัมพันธ์ พ.ศ. 2518:** สหภาพแรงงาน, ข้อพิพาทแรงงาน
- **กฎกระทรวงเรื่อง Minimum Wage:** อัตราค่าจ้างขั้นต่ำตามพื้นที่

### Security Considerations / ข้อควรพิจารณาด้านความปลอดภัย

- **Role-Based Access Control (RBAC):** กำหนดสิทธิ์ตามบทบาท (Admin, HR Manager, Manager, Employee)
- **Data Encryption:** เข้ารหัสข้อมูลส่วนบุคคลและข้อมูลเงินเดือน (At-rest & In-transit)
- **Audit Log:** บันทึกทุกการเข้าถึงและแก้ไขข้อมูลพนักงาน
- **Two-Factor Authentication:** บังคับ 2FA สำหรับ HR Admin และ Payroll Users
- **Data Masking:** ซ่อนข้อมูลละเอียดอ่อน (เลขบัตรประชาชน, เงินเดือน) ในหน้าจอแสดงผล
- **IP Whitelisting:** จำกัด IP สำหรับ Payroll Module
- **Session Timeout:** กำหนดเวลา Session หมดอายุ
- **Backup & Disaster Recovery:** สำรองข้อมูลเป็นประจำ, มี Recovery Plan
- **PDPA Compliance:** ขอ Consent ก่อนเก็บข้อมูล, ลบข้อมูลเมื่อหมดความจำเป็น, แจ้งเตือน Data Breach ภายใน 72 ชั่วโมง

### Error Handling / การจัดการข้อผิดพลาด

- ทุก Flow ต้องมี Error Handling ที่ชัดเจน
- ใช้ Database Transaction สำหรับการคำนวณ Payroll
- Rollback ทันทีเมื่อเกิด Error ระหว่างการประมวลผลเงินเดือน
- Log ทุก Error สำหรับ Audit และ Troubleshooting
- ส่ง Alert ให้ Admin เมื่อเกิด Critical Error (เช่น Bank Transfer ล้มเหลว)
- Retry Mechanism สำหรับ External API Calls (Bank, Government Portal)

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- ใช้ Cache สำหรับข้อมูลที่เข้าถึงบ่อย (Organization Chart, Leave Balance)
- ใช้ Queue สำหรับงานหนัก (Payroll Calculation, Report Generation)
- ใช้ Batch Processing สำหรับ Payroll และ Bank Transfer
- ใช้ Index สำหรับ Fields ที่ Query บ่อย (Employee ID, Department, Date)
- ใช้ Pagination สำหรับรายงานที่มีข้อมูลจำนวนมาก
- ใช้ Connection Pooling สำหรับ Database
- รองรับ Concurrent Users (พนักงานลงเวลาพร้อมกันตอนเช้า)

---

**Last Updated:** February 24, 2026
