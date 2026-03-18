# Freelance / Gig Platform Flow / Flow ระบบแพลตฟอร์มฟรีแลนซ์

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ Freelance / Gig Platform ครอบคลุมกระบวนการสำคัญตั้งแต่การสมัครสมาชิกฟรีแลนซ์ การโพสต์งาน การเสนอราคา การจ้างงาน การชำระเงินตาม Milestone การสื่อสาร การรีวิว การไกล่เกลี่ย และการจ่ายเงินออก

> **หมายเหตุ:** ระบบใช้ Escrow เพื่อปกป้องทั้งฝ่าย Client และ Freelancer โดยเงินจะถูกพักไว้จนกว่างานจะได้รับการอนุมัติ รวมถึงมีระบบ Trust & Safety สำหรับตรวจสอบความน่าเชื่อถือ

---

## 🔄 Core Flows / Flow หลัก

### 1. Freelancer Onboarding Flow / Flow การสมัครสมาชิกฟรีแลนซ์

```
┌─────────────────┐
│  Freelancer     │
│  Registration   │
│  - Email        │
│  - Password     │
│  - Role:        │
│    Freelancer   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Email          │
│  Verification   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Profile │
│  - Display Name │
│  - Photo        │
│  - Headline     │
│  - Bio          │
│  - Location     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Upload         │
│  Portfolio      │
│  - Projects     │
│  - Case Studies │
│  - Screenshots  │
│  - Links        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add Skills     │
│  - Skill Tags   │
│  - Proficiency  │
│  - Skill Test   │
│    (Optional)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Rate       │
│  - Hourly Rate  │
│  - Project-     │
│    based Rate   │
│  - Currency     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Identity       │
│  Verification   │
│  - ID Card      │
│  - Tax Info     │
│  - Bank Account │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Request Re-submission
   │
   ▼
┌─────────────────┐
│  Profile        │
│  Approved       │
│  + Badge:       │
│  "Verified"     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Profile Live   │
│  on Platform    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Registration / การลงทะเบียน**
   - สมัครสมาชิกด้วย Email หรือ Social Login (Google, LinkedIn)
   - เลือก Role เป็น Freelancer
   - ยอมรับ Terms of Service และ Freelancer Agreement
   - ยืนยันอีเมล

2. **Create Profile / สร้างโปรไฟล์**
   - กรอกชื่อที่แสดง, อัปโหลดรูปโปรไฟล์
   - เขียน Professional Headline (สั้นกระชับ บอกความเชี่ยวชาญ)
   - เขียน Bio / About Me (อธิบายประสบการณ์และจุดเด่น)
   - ระบุสถานที่ (Country, City, Timezone)

3. **Upload Portfolio / อัปโหลดผลงาน**
   - อัปโหลดผลงานที่ผ่านมา (Screenshots, Files, Links)
   - เขียนคำอธิบายโปรเจค (ปัญหา, โซลูชัน, ผลลัพธ์)
   - ระบุ Tools/Technologies ที่ใช้
   - แนบ Case Study (ถ้ามี)

4. **Add Skills & Rate / เพิ่มทักษะและราคา**
   - เลือก Skill Tags จากรายการ (เช่น React, UI/UX, Content Writing)
   - ระบุระดับความเชี่ยวชาญ (Beginner / Intermediate / Expert)
   - ทำ Skill Test เพื่อรับ Badge (ไม่บังคับ แต่ช่วยเพิ่มความน่าเชื่อถือ)
   - ตั้งราคา (Hourly Rate / Project-based)

5. **Verification / การยืนยันตัวตน**
   - อัปโหลดบัตรประจำตัว (ID Card / Passport)
   - กรอกข้อมูลภาษี (Tax ID / SSN)
   - ผูกบัญชีธนาคารสำหรับรับเงิน
   - เมื่อผ่าน → ได้รับ "Verified" Badge

---

### 2. Client Job Posting Flow / Flow การโพสต์งานโดย Client

```
┌─────────────────┐
│  Client Login   │
│  / Registration │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Project │
│  - Title        │
│  - Category     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Write          │
│  Description    │
│  - Scope        │
│  - Deliverables │
│  - Requirements │
│  - Attachments  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Budget     │
│  - Fixed Price  │
│  - Hourly       │
│  - Range        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define Skills  │
│  Required       │
│  - Skill Tags   │
│  - Experience   │
│    Level        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Deadline   │
│  - Start Date   │
│  - End Date     │
│  - Milestones   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set            │
│  Visibility     │
│  - Public       │
│  - Invite Only  │
│  - Featured     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review &       │
│  Publish        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Save  │  │Publish│
│Draft │  └──┬───┘
└──────┘     │
             ▼
┌─────────────────┐
│  Job Live       │
│  + Notify       │
│  Matching       │
│  Freelancers    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Project / สร้างโปรเจค**
   - ตั้งชื่อโปรเจค (ชัดเจน, สื่อความหมาย)
   - เลือกหมวดหมู่ (Web Development, Design, Writing, Marketing ฯลฯ)

2. **Write Description / เขียนรายละเอียด**
   - อธิบาย Scope of Work อย่างละเอียด
   - ระบุ Deliverables ที่ต้องการ
   - แนบไฟล์อ้างอิง (Mockup, Wireframe, Spec Document)
   - ระบุ Technical Requirements

3. **Set Budget / กำหนดงบประมาณ**
   - **Fixed Price:** กำหนดราคาเหมาทั้งโปรเจค
   - **Hourly:** กำหนดราคาต่อชั่วโมง + ชั่วโมงสูงสุด
   - **Range:** กำหนดช่วงราคา (Min-Max)
   - แสดง Estimated Cost ตาม Market Rate

4. **Skills & Deadline / ทักษะและกำหนดส่ง**
   - เลือก Skill Tags ที่ต้องการ
   - ระบุระดับประสบการณ์ที่ต้องการ
   - กำหนดวันเริ่ม-สิ้นสุดโปรเจค
   - กำหนด Milestones (ถ้ามี)

5. **Publish / เผยแพร่**
   - ตรวจสอบข้อมูลก่อนเผยแพร่
   - เลือก Visibility (Public / Invite Only / Featured)
   - เมื่อ Publish → ระบบแจ้งเตือนฟรีแลนซ์ที่มีทักษะตรง (Smart Matching)
   - โปรเจคปรากฏบนหน้า Job Board

---

### 3. Proposal / Bidding Flow / Flow การเสนอราคา

```
┌─────────────────┐
│  Freelancer     │
│  Views Job      │
│  Listing        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check          │
│  Eligibility    │
│  - Skills Match │
│  - Availability │
│  - Connects/    │
│    Credits      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Elig- │  │Not   │
│ible  │  │Elig. │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Cannot Submit Proposal
   │
   ▼
┌─────────────────┐
│  Write Cover    │
│  Letter         │
│  - Why Me       │
│  - Approach     │
│  - Relevant     │
│    Experience   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Price      │
│  - Fixed Price  │
│    Bid          │
│  - Hourly Rate  │
│  - Breakdown    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Timeline   │
│  - Estimated    │
│    Duration     │
│  - Milestones   │
│  - Delivery     │
│    Date         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Attach         │
│  Samples        │
│  (Optional)     │
│  - Portfolio    │
│  - Demo         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Submit         │
│  Proposal       │
│  (Deduct        │
│   Connects)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify Client  │
│  "New Proposal" │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Wait for       │
│  Client         │
│  Response       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **View Job / ดูรายละเอียดงาน**
   - ฟรีแลนซ์เข้าดูรายละเอียดงานจาก Job Board หรือ Notification
   - ดู Client Profile (Rating, จำนวนงานที่เคยจ้าง, อัตราการจ้าง)
   - ดูจำนวนผู้เสนอราคาแล้ว

2. **Check Eligibility / ตรวจสอบสิทธิ์**
   - ตรวจสอบว่ามี Skill Tags ตรงกับที่ต้องการ
   - ตรวจสอบ Availability (ไม่ติดงานอื่นจนเต็ม)
   - ตรวจสอบ Connects/Credits (ค่าส่ง Proposal)

3. **Write Cover Letter / เขียนจดหมายแนะนำตัว**
   - อธิบายว่าทำไม Client ควรเลือกเรา
   - อธิบาย Approach/วิธีการทำงาน
   - ยกตัวอย่างผลงานที่เกี่ยวข้อง
   - ตอบคำถามเฉพาะของ Client (ถ้ามี)

4. **Set Price & Timeline / กำหนดราคาและระยะเวลา**
   - เสนอราคา (อาจต่ำกว่า/สูงกว่า Budget ที่ Client ตั้งไว้)
   - แจกแจงค่าใช้จ่าย (Breakdown) ถ้าเป็น Fixed Price
   - กำหนดระยะเวลาและ Milestones
   - ระบุวัน Delivery

5. **Submit Proposal / ส่ง Proposal**
   - หัก Connects/Credits สำหรับการส่ง Proposal
   - ส่ง Notification ไปยัง Client
   - Proposal เข้าคิวในรายการให้ Client พิจารณา
   - ฟรีแลนซ์สามารถแก้ไข Proposal ได้จนกว่า Client จะตอบรับ

---

### 4. Hiring / Contract Flow / Flow การจ้างงาน

```
┌─────────────────┐
│  Client Reviews │
│  Proposals      │
│  - Cover Letter │
│  - Price        │
│  - Portfolio    │
│  - Rating       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Shortlist      │
│  Candidates     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Interview /    │
│  Chat           │
│  - Text Chat    │
│  - Video Call   │
│  - Clarify      │
│    Scope        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select         │
│  Freelancer     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create         │
│  Contract       │
│  - Scope        │
│  - Price        │
│  - Timeline     │
│  - Milestones   │
│  - Terms        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Fund Escrow    │
│  (Client        │
│   Deposits)     │
│  - Full Amount  │
│  - Or 1st       │
│    Milestone    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Funded│  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Payment Failed
   │              Retry / Cancel
   ▼
┌─────────────────┐
│  Freelancer     │
│  Accepts        │
│  Contract       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Contract       │
│  Active         │
│  "Work Begins"  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Review Proposals / พิจารณา Proposal**
   - Client ดู Proposal ทั้งหมด (เรียงตาม Relevance, Price, Rating)
   - ดู Cover Letter, ราคา, Portfolio, Rating ของแต่ละฟรีแลนซ์
   - กรองตามเงื่อนไข (ราคา, Rating, ประสบการณ์)

2. **Shortlist & Interview / คัดเลือกและสัมภาษณ์**
   - Shortlist ฟรีแลนซ์ที่สนใจ
   - เริ่ม Chat สอบถามรายละเอียดเพิ่มเติม
   - นัด Video Call สัมภาษณ์ (ถ้าจำเป็น)
   - Clarify Scope of Work ให้ชัดเจน

3. **Create Contract / สร้างสัญญา**
   - ระบุ Scope of Work ที่ตกลงกัน
   - ระบุราคาสุดท้าย
   - กำหนด Timeline และ Milestones
   - ระบุ Terms & Conditions (Revision Policy, IP Rights, NDA)

4. **Fund Escrow / ฝากเงินเข้า Escrow**
   - Client ฝากเงินเข้า Escrow Account
   - สามารถฝากทั้งจำนวน (Fixed Price) หรือ Milestone แรก
   - เงินพักอยู่ใน Escrow จนกว่างานจะได้รับอนุมัติ
   - ช่วยสร้างความมั่นใจให้ Freelancer ว่าจะได้รับเงิน

5. **Contract Active / เริ่มงาน**
   - Freelancer ยอมรับสัญญา
   - สถานะเปลี่ยนเป็น Active
   - เริ่มนับ Timeline
   - ทั้งสองฝ่ายเข้าถึง Project Workspace ได้

---

### 5. Milestone & Payment Flow / Flow การจ่ายเงินตาม Milestone

```
┌─────────────────┐
│  Define         │
│  Milestones     │
│  - Name         │
│  - Description  │
│  - Amount       │
│  - Due Date     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Freelancer     │
│  Works on       │
│  Milestone      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Submit Work    │
│  - Deliverables │
│  - Description  │
│  - Files        │
│  - Demo Link    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Client         │
│  Reviews Work   │
└────────┬────────┘
         │
    ┌────┴──────┬──────────┐
    │           │          │
    ▼           ▼          ▼
┌───────┐ ┌────────┐ ┌────────┐
│Approve│ │Request │ │Dispute │
│       │ │Revision│ │        │
└───┬───┘ └───┬────┘ └───┬────┘
    │         │          │
    │         ▼          └──► Go to Dispute
    │   ┌──────────┐         Resolution Flow
    │   │Freelancer│
    │   │Revises   │
    │   │Work      │
    │   └────┬─────┘
    │        │
    │        └──► Re-submit
    │
    ▼
┌─────────────────┐
│  Release        │
│  Milestone      │
│  Payment from   │
│  Escrow         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Freelancer     │
│  Receives       │
│  Payment        │
│  (- Platform    │
│     Fee)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Next Milestone │
│  or Contract    │
│  Complete       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Define Milestones / กำหนด Milestone**
   - แบ่งงานเป็นช่วง (เช่น Design → Development → Testing → Launch)
   - กำหนดจำนวนเงินต่อ Milestone
   - กำหนดกำหนดส่ง (Due Date)
   - Client ฝากเงินเข้า Escrow ตาม Milestone

2. **Submit Work / ส่งงาน**
   - Freelancer ส่ง Deliverables เมื่อทำเสร็จ
   - แนบไฟล์, Link, Description ของงาน
   - แจ้ง Client ว่าส่งงานแล้ว

3. **Client Review / Client ตรวจงาน**
   - **Approve:** งานผ่าน → ปล่อยเงินจาก Escrow
   - **Request Revision:** ต้องแก้ไข → Freelancer แก้แล้วส่งใหม่ (จำกัดจำนวน Revision ตาม Contract)
   - **Dispute:** ไม่เห็นด้วย → เข้าสู่ Dispute Resolution

4. **Release Payment / ปล่อยเงิน**
   - เมื่อ Approve → เงินถูกปล่อยจาก Escrow ไปยัง Freelancer
   - หัก Platform Fee (เช่น 10-20%)
   - บันทึก Transaction
   - หาก Client ไม่ตอบภายใน X วัน → Auto-release

5. **Contract Complete / สิ้นสุดสัญญา**
   - เมื่อ Milestone สุดท้ายได้รับอนุมัติ → Contract สิ้นสุด
   - ทั้งสองฝ่ายเข้าสู่ Review Flow
   - ส่งสรุป Contract (Timeline, Payment Summary)

---

### 6. Communication Flow / Flow การสื่อสาร

```
┌─────────────────┐
│  Project        │
│  Workspace      │
│  (Chat Room)    │
└────────┬────────┘
         │
    ┌────┴──────┬──────────┬──────────┐
    │           │          │          │
    ▼           ▼          ▼          ▼
┌───────┐ ┌────────┐ ┌────────┐ ┌────────┐
│Text   │ │File    │ │Video   │ │Activity│
│Chat   │ │Sharing │ │Call    │ │Log     │
└───┬───┘ └───┬────┘ └───┬────┘ └───┬────┘
    │         │          │          │
    ▼         ▼          ▼          ▼
┌───────┐ ┌────────┐ ┌────────┐ ┌────────┐
│Message│ │Upload  │ │Schedule│ │Auto    │
│+ @men-│ │Files   │ │Call    │ │Track   │
│tion   │ │Docs    │ │Join    │ │Changes │
│+ Emoji│ │Images  │ │Record  │ │Status  │
│       │ │Zip     │ │(Opt.)  │ │Updates │
└───┬───┘ └───┬────┘ └───┬────┘ └───┬────┘
    │         │          │          │
    └────┬────┘──────────┘──────────┘
         │
         ▼
┌─────────────────┐
│  All Messages   │
│  Logged &       │
│  Searchable     │
│  (Dispute       │
│   Evidence)     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Project Workspace / พื้นที่ทำงาน**
   - ทุก Contract มี Workspace (Chat Room) แยก
   - รวม Tools สื่อสารไว้ที่เดียว
   - ข้อมูลทั้งหมดถูก Log ไว้ (ใช้เป็นหลักฐาน Dispute ได้)

2. **Text Chat / แชทข้อความ**
   - ส่งข้อความ Real-time
   - รองรับ @mention, Emoji, Code Block, Rich Text
   - แจ้งเตือนผ่าน Email/Push เมื่อมีข้อความใหม่
   - ค้นหาข้อความย้อนหลังได้

3. **File Sharing / แชร์ไฟล์**
   - อัปโหลดไฟล์ทุกประเภท (Documents, Images, Code, Zip)
   - Version Control สำหรับไฟล์ (ดูเวอร์ชันก่อนหน้า)
   - กำหนด Max File Size
   - File Preview ในแชท

4. **Video Call / วิดีโอคอล**
   - นัด Schedule Call ล่วงหน้า
   - Join Call ผ่าน Browser (ไม่ต้องติดตั้ง App)
   - บันทึกการประชุม (Optional, ต้องได้รับอนุญาตทั้งสองฝ่าย)
   - Screen Sharing สำหรับ Demo

5. **Activity Log / บันทึกกิจกรรม**
   - ติดตามทุกการเปลี่ยนแปลง (Milestone Submit, Payment, Status Change)
   - แสดง Timeline ของโปรเจค
   - ใช้เป็นหลักฐานกรณี Dispute

---

### 7. Review & Rating Flow / Flow การรีวิวและให้คะแนน

```
┌─────────────────┐
│  Contract       │
│  Completed      │
└────────┬────────┘
         │
    ┌────┴─────────┐
    │              │
    ▼              ▼
┌──────────┐  ┌──────────┐
│Client    │  │Freelancer│
│Reviews   │  │Reviews   │
│Freelancer│  │Client    │
└────┬─────┘  └────┬─────┘
     │              │
     ▼              ▼
┌──────────┐  ┌──────────┐
│Rate 1-5  │  │Rate 1-5  │
│Stars     │  │Stars     │
│- Quality │  │- Communi-│
│- Communi-│  │  cation  │
│  cation  │  │- Payment │
│- Deadline│  │  Speed   │
│- Coopera-│  │- Clarity │
│  tion    │  │- Coopera-│
│- Recommend│ │  tion    │
└────┬─────┘  └────┬─────┘
     │              │
     ▼              ▼
┌──────────┐  ┌──────────┐
│Write     │  │Write     │
│Review    │  │Review    │
│Text      │  │Text      │
│(Optional)│  │(Optional)│
└────┬─────┘  └────┬─────┘
     │              │
     └──────┬───────┘
            │
            ▼
┌─────────────────┐
│  Both Reviews   │
│  Published      │
│  Simultaneously │
│  (Blind Review) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update         │
│  Profile        │
│  Ratings        │
│  (Average)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Display on     │
│  Public Profile │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Trigger Review / เปิดให้รีวิว**
   - เมื่อ Contract สิ้นสุด → ระบบเปิดให้ทั้งสองฝ่ายรีวิว
   - มีระยะเวลาจำกัดในการเขียนรีวิว (เช่น 14 วัน)
   - ส่ง Reminder ถ้ายังไม่ได้รีวิว

2. **Client Reviews Freelancer / Client รีวิว Freelancer**
   - ให้คะแนน 1-5 ดาว แยกหมวด (Quality, Communication, Deadline, Cooperation)
   - คะแนน "Would you recommend?" (Yes/No)
   - เขียนข้อความรีวิว (ไม่บังคับ)

3. **Freelancer Reviews Client / Freelancer รีวิว Client**
   - ให้คะแนน 1-5 ดาว แยกหมวด (Communication, Payment Speed, Clarity, Cooperation)
   - เขียนข้อความรีวิว (ไม่บังคับ)

4. **Blind Review / รีวิวแบบไม่เปิดเผย**
   - ใช้ระบบ Blind Review → ไม่เห็นรีวิวอีกฝ่ายจนกว่าทั้งคู่จะรีวิวเสร็จ
   - ป้องกัน Retaliation (การแก้แค้นด้วยรีวิวลบ)
   - เผยแพร่พร้อมกันเมื่อทั้งสองฝ่ายส่งแล้ว (หรือหมดเวลา)

5. **Update Profile / อัปเดตโปรไฟล์**
   - คำนวณ Average Rating ใหม่
   - แสดงรีวิวบน Public Profile
   - Rating มีผลต่อ Search Ranking
   - รีวิวที่ละเมิด Policy → สามารถ Report ได้

---

### 8. Dispute Resolution Flow / Flow การไกล่เกลี่ย

```
┌─────────────────┐
│  Open Dispute   │
│  (Client or     │
│   Freelancer)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select         │
│  Dispute Reason │
│  - Quality      │
│  - Scope Change │
│  - Non-delivery │
│  - Payment      │
│  - Communication│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Submit         │
│  Evidence       │
│  - Chat Logs    │
│  - Files        │
│  - Screenshots  │
│  - Contract     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Other Party    │
│  Responds       │
│  (Counter-      │
│   Evidence)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Negotiation    │
│  Period         │
│  (3-5 Days)     │
│  Direct         │
│  Resolution     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Resol-│  │Escalate  │
│ved   │  │to        │
│      │  │Mediator  │
└──┬───┘  └────┬─────┘
   │           │
   │           ▼
   │   ┌──────────────┐
   │   │  Mediator     │
   │   │  Reviews      │
   │   │  Evidence     │
   │   │  + Makes      │
   │   │  Decision     │
   │   └──────┬───────┘
   │          │
   └──┬───────┘
      │
      ▼
┌─────────────────┐
│  Resolution     │
│  - Full Refund  │
│  - Partial      │
│    Refund       │
│  - Release      │
│    Payment      │
│  - Split        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Execute        │
│  Resolution     │
│  (Move Escrow   │
│   Funds)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Close Dispute  │
│  + Log Record   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Open Dispute / เปิด Dispute**
   - ฝ่ายใดฝ่ายหนึ่งเปิด Dispute ผ่านระบบ
   - เลือกเหตุผล (คุณภาพงาน, เปลี่ยน Scope, ไม่ส่งงาน, ปัญหาชำระเงิน)
   - Escrow Funds ถูก Freeze ทันที

2. **Submit Evidence / ส่งหลักฐาน**
   - ส่งหลักฐานสนับสนุน (Chat Logs, ไฟล์, Screenshots, Contract)
   - ระบบดึง Chat History และ Activity Log อัตโนมัติ
   - อีกฝ่ายมีโอกาสตอบและส่ง Counter-evidence

3. **Negotiation Period / ช่วงเจรจา**
   - ให้เวลาทั้งสองฝ่ายเจรจาโดยตรง 3-5 วัน
   - สามารถตกลงกันเองได้ (เช่น Partial Refund)
   - หากตกลงกันได้ → ปิด Dispute

4. **Mediator Review / Mediator พิจารณา**
   - หากไม่สามารถตกลงกันได้ → ส่งให้ Mediator ของแพลตฟอร์ม
   - Mediator ดูหลักฐานทั้งสองฝ่าย
   - Mediator ตัดสินใจ (Full Refund / Partial Refund / Release Payment / Split)
   - การตัดสินของ Mediator เป็นที่สิ้นสุด

5. **Execute Resolution / ดำเนินการ**
   - ย้ายเงินจาก Escrow ตาม Resolution
   - บันทึก Dispute Record สำหรับ Trust Score
   - ปิด Dispute และแจ้งทั้งสองฝ่าย

---

### 9. Payout Flow / Flow การจ่ายเงินออก

```
┌─────────────────┐
│  Freelancer     │
│  Earnings       │
│  (Available     │
│   Balance)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  - Gross        │
│    Earnings     │
│  - Platform Fee │
│    (10-20%)     │
│  - Net Earnings │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Tax            │
│  Withholding    │
│  (if applicable)│
│  - W-8BEN       │
│  - Tax Rate     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Payout  │
│  Method         │
│  - Bank Transfer│
│  - PayPal       │
│  - Wise         │
│  - Payoneer     │
│  - Crypto       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Payout         │
│  Schedule       │
│  - On-demand    │
│  - Weekly       │
│  - Bi-weekly    │
│  - Monthly      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Process        │
│  Payout         │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Success│  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Retry / Notify
   │              Check Bank Info
   ▼
┌─────────────────┐
│  Generate       │
│  Invoice /      │
│  Payment Slip   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send           │
│  Confirmation   │
│  + Receipt      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Freelancer Earnings / รายได้ฟรีแลนซ์**
   - แสดง Available Balance (จาก Milestone ที่ได้รับอนุมัติ)
   - แสดง Pending Balance (จาก Milestone ที่ส่งแล้วรออนุมัติ)
   - แยกแสดง Earnings ตาม Contract/Client

2. **Calculate Net Earnings / คำนวณรายได้สุทธิ**
   - Gross Earnings: รายได้รวม
   - Platform Fee: ค่าธรรมเนียมแพลตฟอร์ม (เช่น 10-20% ขึ้นกับ Tier)
   - Fee Tier: ค่าธรรมเนียมลดลงตามยอดสะสม (เช่น $0-$500: 20%, $500+: 10%)
   - Net Earnings: จำนวนที่ได้รับจริง

3. **Tax Withholding / หัก ณ ที่จ่าย**
   - ตรวจสอบข้อมูลภาษีของ Freelancer (W-8BEN, Tax ID)
   - หักภาษี ณ ที่จ่ายตามกฎหมาย (ถ้ามี)
   - ออก Tax Statement ประจำปี

4. **Payout Method & Schedule / ช่องทางและรอบการจ่าย**
   - เลือกช่องทาง: Bank Transfer, PayPal, Wise, Payoneer, Crypto
   - เลือกรอบการจ่าย: On-demand (ขอเมื่อไหร่ก็ได้), Weekly, Bi-weekly, Monthly
   - Minimum Payout Amount (เช่น $50 ขั้นต่ำ)

5. **Process & Confirm / ดำเนินการและยืนยัน**
   - ระบบประมวลผลตาม Schedule
   - หากสำเร็จ → ส่ง Confirmation + Receipt
   - หากล้มเหลว → Retry + แจ้ง Freelancer ตรวจสอบข้อมูลธนาคาร
   - ระยะเวลาเงินเข้า: 1-5 วันทำการ (ขึ้นกับช่องทาง)

---

## 📝 Notes / หมายเหตุเพิ่มเติม

### Escrow / ระบบ Escrow

- เงินทั้งหมดผ่าน **Escrow Account** (บัญชีพักเงิน)
- Client ฝากเงินก่อนเริ่มงาน → Freelancer มั่นใจว่าจะได้เงิน
- เงินปล่อยเมื่อ Client Approve Milestone → Client มั่นใจว่าได้งานตามต้องการ
- กรณี Dispute → เงินถูก Freeze จนกว่า Resolution
- ดอกเบี้ยจาก Escrow → Platform Revenue

### Trust & Safety / ความน่าเชื่อถือและความปลอดภัย

- **Identity Verification:** ยืนยันตัวตนทุกผู้ใช้ (ID Card, Selfie Check)
- **Fraud Detection:** ตรวจจับพฤติกรรมผิดปกติ (Fake Reviews, Shill Bidding)
- **Content Moderation:** ตรวจสอบเนื้อหา Job Post และ Profile ที่ไม่เหมาะสม
- **Account Suspension:** ระงับบัญชีที่ละเมิดกฎ
- **Reporting System:** ให้ผู้ใช้ Report พฤติกรรมไม่เหมาะสม
- **NDA / IP Protection:** รองรับ NDA (Non-Disclosure Agreement) ใน Contract

### Talent Matching / การจับคู่ผู้มีทักษะ

- ใช้ **AI/ML** จับคู่ Job กับ Freelancer ที่มีทักษะตรง
- พิจารณา: Skills, Experience, Rating, Availability, Price Range
- **Recommendation Engine:** แนะนำ Freelancer/Job ตามพฤติกรรม
- **Search Algorithm:** Search & Filter ที่ให้ผลลัพธ์ตรงจุด

### Performance / ประสิทธิภาพ

- **Job Success Score (JSS):** คะแนนสำเร็จจากงานที่ผ่านมา
- **Response Time:** ความเร็วในการตอบ Client
- **On-time Delivery Rate:** อัตราส่งงานตรงเวลา
- **Repeat Hire Rate:** อัตราที่ Client จ้างซ้ำ
- **Top Rated Badge:** สำหรับ Freelancer ที่ผลงานยอดเยี่ยม

### Commission Model / โมเดลค่าคอมมิชชัน

- **Tiered Fee:** ค่าธรรมเนียมลดตามยอด (20% → 10% → 5%)
- **Client Fee:** ค่าธรรมเนียมฝั่ง Client (เช่น 3-5% ของ Contract Value)
- **Featured Listing:** ค่า Promote Job Post ให้โดดเด่น
- **Connects/Credits:** ค่าส่ง Proposal (ซื้อเพิ่มได้)
- **Premium Membership:** สมาชิกรายเดือน (ลดค่าธรรมเนียม, Connects ฟรี, Priority Support)
