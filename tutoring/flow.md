# Tutoring/Coaching System Flow / Flow ระบบสอนพิเศษ/โค้ชชิ่ง

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบสอนพิเศษและโค้ชชิ่งออนไลน์ ครอบคลุมกระบวนการลงทะเบียนติวเตอร์ การจับคู่ การจองเรียน การชำระเงิน ไปจนถึงการติดตามความก้าวหน้า

---

## 🔄 Core Flows / Flow หลัก

### 1. Tutor Registration Flow / Flow การลงทะเบียนติวเตอร์

```
┌─────────────────┐
│  Tutor          │
│  Applies        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Fill Profile   │
│  - Subjects     │
│  - Experience   │
│  - Education    │
│  - Rate         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Upload         │
│  Documents      │
│  - ID Card      │
│  - Certificates │
│  - Degree       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Background     │
│  Check          │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Reject & Notify
   │
   ▼
┌─────────────────┐
│  Teaching       │
│  Demo /         │
│  Interview      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Feedback & Retry
   │
   ▼
┌─────────────────┐
│  Set            │
│  Availability   │
│  Schedule       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Profile        │
│  Published      │
│  & Searchable   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Tutor Applies / ติวเตอร์สมัคร**
   - สร้างบัญชีผ่าน Website/App
   - กรอก Email, Phone
   - ยอมรับ Terms & Conditions

2. **Fill Profile / กรอกโปรไฟล์**
   - วิชาที่สอน (หลายวิชาได้)
   - ระดับที่สอน (ประถม, มัธยม, มหาวิทยาลัย, สอบเข้า)
   - ประสบการณ์สอน
   - การศึกษา
   - อัตราค่าสอน (บาท/ชั่วโมง)
   - แนะนำตัว (Bio/Video)

3. **Upload Documents / อัปโหลดเอกสาร**
   - บัตรประชาชน
   - วุฒิการศึกษา
   - ใบรับรองความสามารถ (TOEFL, IELTS, etc.)
   - ประกาศนียบัตรอบรม

4. **Background Check / ตรวจสอบประวัติ**
   - ตรวจสอบประวัติอาชญากรรม
   - ตรวจสอบเอกสารจริง
   - ตรวจสอบ References

5. **Teaching Demo / Interview / สาธิตการสอน/สัมภาษณ์**
   - สอนสาธิต 15-30 นาที
   - ประเมินทักษะการสอน
   - ประเมินบุคลิกภาพ

6. **Set Availability Schedule / ตั้งตารางเวลาว่าง**
   - กำหนดวัน/เวลาที่สอนได้
   - กำหนด Timezone
   - กำหนด Maximum Sessions/Day

7. **Profile Published / เผยแพร่โปรไฟล์**
   - โปรไฟล์ปรากฏในการค้นหา
   - รับ Notification เมื่อมีนักเรียนสนใจ

---

### 2. Student Request Flow / Flow การขอเรียนของนักเรียน

```
┌─────────────────┐
│  Student        │
│  Registers      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Fill Learning  │
│  Profile        │
│  - Subject      │
│  - Level        │
│  - Goals        │
│  - Budget       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Take           │
│  Assessment     │
│  Test           │
│  (Optional)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Browse         │
│  Tutors         │
│  - Search       │
│  - Filter       │
│  - Reviews      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Tutor   │
│  & Send         │
│  Request        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Tutor          │
│  Reviews        │
│  Request        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Accept│  │Decline│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Suggest Alternative
   │
   ▼
┌─────────────────┐
│  Initial        │
│  Consultation   │
│  (Free/Paid)    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Student Registers / นักเรียนสมัครสมาชิก**
   - สร้างบัญชี
   - ผู้ปกครองสร้างบัญชี (ถ้าเป็นเด็ก)
   - เชื่อม Payment Method

2. **Fill Learning Profile / กรอกโปรไฟล์การเรียน**
   - วิชาที่ต้องการเรียน
   - ระดับชั้น/ระดับปัจจุบัน
   - เป้าหมาย (สอบเข้า, พัฒนาทักษะ, เรียนล่วงหน้า)
   - งบประมาณ

3. **Take Assessment Test / ทำแบบทดสอบประเมิน** (ถ้ามี)
   - ทดสอบระดับความรู้ปัจจุบัน
   - วิเคราะห์จุดแข็ง/จุดอ่อน
   - แนะนำระดับที่เหมาะสม

4. **Browse Tutors / ค้นหาติวเตอร์**
   - ค้นหาตามวิชา, พื้นที่, ราคา
   - กรองตาม Rating, ประสบการณ์
   - ดู Reviews จากนักเรียนอื่น
   - ดูวิดีโอแนะนำตัว

5. **Select Tutor & Send Request / เลือกติวเตอร์และส่งคำขอ**
   - เลือกติวเตอร์
   - ระบุรายละเอียด (วิชา, หัวข้อ, เป้าหมาย)
   - เลือก Timeslot ที่ต้องการ

6. **Tutor Reviews Request / ติวเตอร์ทบทวนคำขอ**
   - ดูโปรไฟล์นักเรียน
   - ดูเป้าหมายการเรียน
   - ตัดสินใจรับ/ปฏิเสธ

7. **Initial Consultation / ปรึกษาเบื้องต้น**
   - แนะนำตัวทั้ง 2 ฝ่าย
   - สอบถามความต้องการ
   - วางแผนการเรียนเบื้องต้น

---

### 3. Matching Flow / Flow การจับคู่ติวเตอร์-นักเรียน

```
┌─────────────────┐
│  Student        │
│  Requirements   │
│  Input          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Matching       │
│  Algorithm      │
│  - Subject      │
│  - Level        │
│  - Budget       │
│  - Schedule     │
│  - Location     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Rank           │
│  Candidates     │
│  (Score-based)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Present Top    │
│  Matches        │
│  (3-5 tutors)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Student        │
│  Selects /      │
│  Requests       │
│  More Options   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Confirm Match  │
│  & Proceed to   │
│  Booking        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Student Requirements Input / รับข้อมูลความต้องการ**
   - วิชา + หัวข้อเฉพาะ
   - ระดับ + เป้าหมาย
   - งบประมาณ
   - เวลาที่ว่าง
   - Online / In-person / ทั้งสองแบบ

2. **Matching Algorithm / Algorithm จับคู่**
   - Subject Match Score
   - Schedule Overlap Score
   - Price Range Match
   - Location/Mode Match
   - Rating & Review Score
   - Response Time Score

3. **Rank Candidates / จัดอันดับ**
   - คำนวณ Overall Match Score
   - จัดอันดับตาม Score
   - กรอง Unavailable Tutors

4. **Present Top Matches / แสดงผลจับคู่**
   - แสดง 3-5 ติวเตอร์ที่เหมาะสมที่สุด
   - แสดง Match Percentage
   - แสดง Key Highlights

5. **Student Selects / นักเรียนเลือก**
   - เลือกติวเตอร์
   - ขอดูตัวเลือกเพิ่ม (ถ้าไม่พอใจ)
   - เปรียบเทียบหลายคน

6. **Confirm Match / ยืนยันการจับคู่**
   - บันทึก Student-Tutor Pair
   - ส่ง Notification ทั้ง 2 ฝ่าย
   - ไปยังขั้นตอน Booking

---

### 4. Session Booking Flow / Flow การจองเรียน

```
┌─────────────────┐
│  Select         │
│  Session Type   │
│  - Single       │
│  - Package      │
│  - Subscription │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Choose         │
│  Date & Time    │
│  from Tutor     │
│  Availability   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Choose Mode    │
│  - Online       │
│  - In-person    │
│  - Hybrid       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review         │
│  Booking        │
│  Summary        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Payment        │
│  Processing     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Success│ │Failed│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Retry Payment
   │
   ▼
┌─────────────────┐
│  Confirm        │
│  Booking        │
│  (Both Parties) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Calendar  │
│  Invite &       │
│  Reminder       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Select Session Type / เลือกประเภทการเรียน**
   - Single Session: ครั้งเดียว
   - Package: 5/10/20 ครั้ง (ส่วนลด)
   - Subscription: รายเดือน (ไม่จำกัดครั้ง)

2. **Choose Date & Time / เลือกวันเวลา**
   - ดูตาราง Availability ของติวเตอร์
   - เลือก Duration (30/60/90/120 นาที)
   - Recurring Booking (ทุกสัปดาห์)

3. **Choose Mode / เลือกรูปแบบ**
   - Online: Video Call (Zoom/Google Meet/ในแอป)
   - In-person: ที่บ้าน/คาเฟ่/ห้องสมุด
   - Hybrid: สลับไปมา

4. **Review Booking Summary / ทบทวนสรุปการจอง**
   - วิชา, หัวข้อ
   - วันเวลา, ระยะเวลา
   - ราคารวม
   - นโยบายยกเลิก

5. **Payment Processing / ชำระเงิน**
   - Credit/Debit Card
   - QR Payment / PromptPay
   - E-Wallet
   - เงินจาก Package Credit

6. **Confirm Booking / ยืนยันการจอง**
   - ส่ง Confirmation ทั้ง 2 ฝ่าย
   - สร้าง Session Record
   - อัปเดต Tutor Calendar

7. **Send Calendar Invite & Reminder / ส่ง Calendar และแจ้งเตือน**
   - ส่ง Calendar Invite
   - Reminder 24 ชม. ก่อน
   - Reminder 1 ชม. ก่อน
   - แนบ Meeting Link (ถ้า Online)

---

### 5. Online/In-person Session Flow / Flow การเรียนออนไลน์/ตัวต่อตัว

```
┌─────────────────┐
│  Session        │
│  Start Time     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Join Session   │
│  (Video Call /  │
│   Meet Up)      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Both  │  │No-   │
│Join  │  │Show  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Wait 15 min
   │              └──► Cancel / Reschedule
   │
   ▼
┌─────────────────┐
│  Teaching       │
│  Session        │
│  - Whiteboard   │
│  - Screen Share │
│  - File Share   │
│  - Chat         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Record         │
│  Session        │
│  (Optional)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Session Ends   │
│  (Auto/Manual)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Tutor Writes   │
│  Session Notes  │
│  & Homework     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Both Rate      │
│  & Review       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Session Start Time / เวลาเริ่มเรียน**
   - ระบบส่ง Notification เตือน
   - เตรียม Virtual Classroom (ถ้า Online)

2. **Join Session / เข้าร่วมเรียน**
   - Online: กดลิงก์เข้า Video Call
   - In-person: เช็คอินที่สถานที่
   - ระบบบันทึกเวลาเข้า

3. **Teaching Session / การสอน**
   - Interactive Whiteboard
   - Screen Sharing
   - File/Document Sharing
   - Real-time Chat
   - Quiz/Exercise ระหว่างเรียน

4. **Record Session / บันทึกการเรียน** (ถ้าต้องการ)
   - บันทึก Video
   - บันทึก Whiteboard
   - บันทึก Chat Log

5. **Session Ends / จบการเรียน**
   - จบอัตโนมัติตามเวลา
   - ขยายเวลาได้ (คิดเงินเพิ่ม)
   - บันทึก Actual Duration

6. **Tutor Writes Session Notes / ติวเตอร์เขียนบันทึก**
   - สรุปเนื้อหาที่สอน
   - จุดที่ต้องปรับปรุง
   - มอบ Homework/แบบฝึกหัด
   - วางแผน Session ถัดไป

7. **Both Rate & Review / ทั้ง 2 ฝ่ายให้คะแนน**
   - นักเรียนให้ Rating (1-5 ดาว)
   - นักเรียนเขียน Review
   - ติวเตอร์ให้ Feedback เรื่อง Progress

---

### 6. Payment Flow / Flow การชำระเงิน

```
┌─────────────────┐
│  Session        │
│  Completed      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Session Fee    │
│  - Base Rate    │
│  - Duration     │
│  - Package Disc │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Platform       │
│  Commission     │
│  Deduction      │
│  (15-25%)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Hold Payment   │
│  in Escrow      │
│  (24-48 hrs)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Dispute        │
│  Window         │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│No    │  │Dispute│
│Dispute│ │Raised│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Resolve Dispute
   │
   ▼
┌─────────────────┐
│  Release        │
│  Payment to     │
│  Tutor          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Invoice /      │
│  Receipt        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Session Completed / เรียนเสร็จ**
   - ยืนยันการเรียนจบทั้ง 2 ฝ่าย
   - บันทึก Actual Duration

2. **Calculate Session Fee / คำนวณค่าเรียน**
   - Base Rate × Duration
   - หักส่วนลด Package (ถ้ามี)
   - บวกค่าเดินทาง (ถ้า In-person)

3. **Platform Commission Deduction / หักค่าคอมมิชชั่นแพลตฟอร์ม**
   - ติวเตอร์ใหม่: 25%
   - ติวเตอร์ปกติ: 20%
   - ติวเตอร์ระดับสูง: 15%

4. **Hold Payment in Escrow / พักเงินใน Escrow**
   - เก็บเงินไว้ 24-48 ชม.
   - ป้องกัน Fraud
   - ให้เวลา Dispute

5. **Dispute Window / ช่วง Dispute**
   - นักเรียนสามารถขอ Refund
   - ให้เหตุผล (No-show, Poor Quality)
   - ทีม Support ตรวจสอบ

6. **Release Payment to Tutor / จ่ายเงินให้ติวเตอร์**
   - โอนเข้าบัญชีธนาคาร
   - Payout รายสัปดาห์/รายเดือน
   - หัก ภาษี ณ ที่จ่าย (ถ้ามี)

7. **Generate Invoice/Receipt / ออกใบแจ้งหนี้/ใบเสร็จ**
   - ใบเสร็จสำหรับนักเรียน/ผู้ปกครอง
   - ใบแจ้งรายได้สำหรับติวเตอร์
   - สรุปรายเดือน

---

### 7. Review Flow / Flow การรีวิวและให้คะแนน

```
┌─────────────────┐
│  Session        │
│  Completed      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Prompt         │
│  Student for    │
│  Review         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Rate Tutor     │
│  (1-5 Stars)    │
│  - Teaching     │
│  - Patience     │
│  - Knowledge    │
│  - Punctuality  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Write          │
│  Review Text    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Content        │
│  Moderation     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Approve│ │Reject│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Notify & Request Edit
   │
   ▼
┌─────────────────┐
│  Publish        │
│  Review         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Tutor   │
│  Overall Rating │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Prompt Student for Review / เชิญชวนนักเรียนรีวิว**
   - ส่ง Notification หลังเรียนจบ 1 ชม.
   - Reminder ถ้ายังไม่รีวิวใน 24 ชม.
   - ให้ Incentive (Points/Discount)

2. **Rate Tutor / ให้คะแนนติวเตอร์**
   - Overall Rating (1-5 ดาว)
   - Sub-ratings: การสอน, ความอดทน, ความรู้, ตรงเวลา
   - Would Recommend? (Yes/No)

3. **Write Review Text / เขียนรีวิว**
   - เขียนความเห็น (ไม่บังคับ)
   - แนบรูป/วิดีโอ (ถ้ามี)

4. **Content Moderation / ตรวจสอบเนื้อหา**
   - AI Filter คำหยาบ/Spam
   - ตรวจสอบ Personal Information
   - ตรวจสอบ Fake Reviews

5. **Publish Review / เผยแพร่รีวิว**
   - แสดงบนโปรไฟล์ติวเตอร์
   - ติวเตอร์สามารถตอบกลับ
   - แสดง Verified Badge

6. **Update Tutor Overall Rating / อัปเดต Rating รวม**
   - คำนวณ Weighted Average
   - อัปเดต Search Ranking
   - Badge สำหรับ Top-rated Tutors

---

### 8. Progress Tracking Flow / Flow การติดตามความก้าวหน้า

```
┌─────────────────┐
│  After Each     │
│  Session        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Tutor Records  │
│  Progress       │
│  - Topics       │
│  - Mastery %    │
│  - Notes        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Student        │
│  Completes      │
│  Homework /     │
│  Practice       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assessment     │
│  Tests          │
│  (Periodic)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Progress       │
│  Report         │
│  - Charts       │
│  - Comparison   │
│  - Milestones   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Share with     │
│  Parent /       │
│  Student        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Adjust         │
│  Learning Plan  │
│  (if needed)    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **After Each Session / หลังเรียนแต่ละครั้ง**
   - บันทึกอัตโนมัติใน System
   - ลิงก์กับ Session Record

2. **Tutor Records Progress / ติวเตอร์บันทึกความก้าวหน้า**
   - หัวข้อที่สอน
   - Mastery Level (%) ต่อหัวข้อ
   - จุดแข็ง/จุดที่ต้องปรับปรุง
   - Mood/Engagement Level

3. **Student Completes Homework / นักเรียนทำการบ้าน**
   - ส่ง Homework ผ่านระบบ
   - ติวเตอร์ตรวจและให้ Feedback
   - บันทึก Completion Rate

4. **Assessment Tests / แบบทดสอบประเมิน**
   - ทดสอบก่อนเรียน (Pre-test)
   - ทดสอบระหว่างเรียน (Progress Test)
   - ทดสอบหลังเรียน (Post-test)
   - Mock Exam (ถ้าเตรียมสอบ)

5. **Generate Progress Report / สร้างรายงานความก้าวหน้า**
   - กราฟ Score Trend
   - เปรียบเทียบ Pre-test vs Post-test
   - Milestone Achievements
   - Attendance Record

6. **Share with Parent/Student / แชร์ให้ผู้ปกครอง/นักเรียน**
   - ส่ง Report ผ่าน App/Email
   - ผู้ปกครองดูผ่าน Dashboard
   - รายงานรายสัปดาห์/รายเดือน

7. **Adjust Learning Plan / ปรับแผนการเรียน**
   - ปรับหัวข้อตามความก้าวหน้า
   - เพิ่ม/ลดความยาก
   - เปลี่ยน Approach ถ้าจำเป็น

---

## 📝 Notes / หมายเหตุ

### Quality Assurance / การรับรองคุณภาพ

- ตรวจสอบคุณภาพติวเตอร์เป็นประจำ
- ลบติวเตอร์ที่ Rating ต่ำกว่า 3.0 ติดต่อกัน 3 เดือน
- สุ่มตรวจ Session Recording
- ติดตาม Student Satisfaction Score

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- ใช้ WebRTC สำหรับ Low-latency Video Call
- ใช้ CDN สำหรับ Recorded Session Playback
- ใช้ Recommendation Engine สำหรับ Matching
- ใช้ Elasticsearch สำหรับ Tutor Search

### Security Considerations / ข้อควรพิจารณาด้านความปลอดภัย

- Background Check ติวเตอร์ทุกคน
- เข้ารหัส Video Call (End-to-End)
- บันทึก Session เพื่อความปลอดภัย (ได้รับความยินยอม)
- Child Safety Policy (COPPA Compliance)
- Payment Data Encryption (PCI-DSS)

### Cancellation Policy / นโยบายการยกเลิก

- ยกเลิกก่อน 24 ชม.: คืนเงินเต็ม
- ยกเลิกก่อน 6 ชม.: คืน 50%
- ยกเลิกน้อยกว่า 6 ชม.: ไม่คืนเงิน
- No-show โดยติวเตอร์: คืนเงินเต็ม + Credit เพิ่ม

---

**Last Updated:** February 24, 2026
