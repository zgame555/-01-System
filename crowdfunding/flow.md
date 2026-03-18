# Crowdfunding System Flow / Flow ระบบระดมทุน

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบระดมทุน (Crowdfunding) ครอบคลุมกระบวนการตั้งแต่การสร้างแคมเปญ การตรวจสอบและเผยแพร่ การบริจาค/ลงทุน การชำระเงิน การติดตามแคมเปญ การจัดส่งรางวัล การกระจายหุ้น ไปจนถึงการคืนเงินกรณีแคมเปญล้มเหลว

---

## 🔄 Core Flows / Flow หลัก

### 1. Campaign Creation Flow / Flow การสร้างแคมเปญ

```
┌─────────────────┐
│  Creator        │
│  Registration   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Identity &     │
│  Background     │
│  Verification   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select         │
│  Campaign Type  │
│  (Reward/Equity)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Fill Campaign  │
│  Details        │
│  (Story/Media)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Funding    │
│  Goal & Tiers   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define Rewards │
│  / Equity Terms │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Campaign   │
│  Duration       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Preview &      │
│  Submit for     │
│  Review         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Creator Registration / ลงทะเบียนผู้สร้างแคมเปญ**
   - สมัครบัญชีบนแพลตฟอร์ม
   - กรอกข้อมูลส่วนตัว/นิติบุคคล
   - ยอมรับเงื่อนไขและข้อตกลงของแพลตฟอร์ม
   - เชื่อมต่อบัญชีธนาคารสำหรับรับเงิน

2. **Identity & Background Verification / ตรวจสอบตัวตนและภูมิหลัง**
   - ยืนยันตัวตนด้วยบัตรประชาชน/หนังสือเดินทาง
   - ตรวจสอบ Background Check (ประวัติอาชญากรรม, ล้มละลาย)
   - ตรวจสอบประวัติแคมเปญก่อนหน้า (ถ้ามี)
   - ตรวจสอบ Social Media Presence

3. **Select Campaign Type / เลือกประเภทแคมเปญ**
   - **Reward-Based**: ระดมทุนแลกของรางวัล/ผลิตภัณฑ์
   - **Equity-Based**: ระดมทุนแลกหุ้น/ส่วนได้เสีย
   - **Donation-Based**: บริจาคเพื่อสังคม/การกุศล
   - **Debt-Based (P2P Lending)**: ระดมทุนแบบสินเชื่อ

4. **Fill Campaign Details / กรอกรายละเอียดแคมเปญ**
   - เขียน Campaign Story (เรื่องราว, ปัญหา, วิธีแก้)
   - อัปโหลดรูปภาพและวิดีโอ
   - อธิบาย Team / Creator Background
   - ระบุ Timeline การดำเนินงาน

5. **Set Funding Goal & Tiers / กำหนดเป้าหมายเงินทุนและระดับ**
   - กำหนด Funding Goal (All-or-Nothing vs Flexible)
   - กำหนด Stretch Goals
   - กำหนด Minimum Pledge Amount
   - กำหนด Maximum Pledge (ถ้ามี)

6. **Define Rewards / Equity Terms / กำหนดรางวัลหรือเงื่อนไขหุ้น**
   - **Reward**: กำหนดระดับรางวัล (Tier), ราคา, จำนวนจำกัด, วันจัดส่งคาดการณ์
   - **Equity**: กำหนด Valuation, Price per Share, Minimum Investment, Cap Table Impact

7. **Set Campaign Duration / กำหนดระยะเวลาแคมเปญ**
   - กำหนดวันเริ่ม-วันสิ้นสุด
   - แนะนำระยะเวลา 30-60 วัน
   - ตั้ง Early Bird Period (ถ้ามี)

8. **Preview & Submit for Review / ดูตัวอย่างและส่งตรวจสอบ**
   - ดู Campaign Page ก่อนเผยแพร่
   - ตรวจสอบความครบถ้วน
   - ส่งเข้าสู่กระบวนการตรวจสอบ

---

### 2. Campaign Review & Publish Flow / Flow การตรวจสอบและเผยแพร่แคมเปญ

```
┌─────────────────┐
│  Campaign       │
│  Submitted      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auto Content   │
│  Screening      │
│  (AI/Rules)     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Flag  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Manual Review Queue
   │
   ▼
┌─────────────────┐
│  Human Review   │
│  (Quality &     │
│   Compliance)   │
└────────┬────────┘
         │
    ┌────┼────────┐
    │    │        │
    ▼    ▼        ▼
┌────┐┌─────┐┌──────┐
│Appr││Revise││Reject│
│oved││     ││      │
└──┬─┘└──┬──┘└──┬───┘
   │     │      │
   │     │      └──► Send Rejection Reason
   │     │
   │     └──► Return to Creator for Revision
   │
   ▼
┌─────────────────┐
│  Equity Due     │
│  Diligence      │
│  (Equity Only)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Publish        │
│  Campaign       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify Creator │
│  & Start        │
│  Countdown      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Campaign Submitted / แคมเปญถูกส่งเข้าระบบ**
   - บันทึกสถานะ = Pending Review
   - แจ้ง Creator ว่ากำลังตรวจสอบ
   - เข้าคิวรอตรวจ

2. **Auto Content Screening / คัดกรองเนื้อหาอัตโนมัติ**
   - ตรวจสอบเนื้อหาที่ไม่เหมาะสม (Hate Speech, Adult Content)
   - ตรวจสอบ Copyright/Trademark Issues
   - ตรวจสอบ Prohibited Categories
   - ตรวจสอบ Spam/Duplicate Campaign

3. **Human Review / ตรวจสอบโดยเจ้าหน้าที่**
   - ตรวจสอบความน่าเชื่อถือของ Campaign
   - ตรวจสอบ Feasibility ของโปรเจค
   - ตรวจสอบ Reward Fulfillment Plan
   - ตรวจสอบความถูกต้องของข้อมูลทางการเงิน

4. **Equity Due Diligence / ตรวจสอบสำหรับ Equity** (เฉพาะ Equity Crowdfunding)
   - ตรวจสอบงบการเงินของบริษัท
   - ตรวจสอบ Valuation Methodology
   - ตรวจสอบ Legal Structure
   - ตรวจสอบ Shareholder Agreement
   - ตรวจสอบการปฏิบัติตาม ก.ล.ต.

5. **Publish Campaign / เผยแพร่แคมเปญ**
   - เปิดหน้า Campaign Page
   - เริ่มนับถอยหลัง
   - แสดงบน Featured/Category Page
   - เปิดรับ Pledge/Investment

6. **Notify Creator & Start Countdown / แจ้งเตือนและเริ่มนับถอยหลัง**
   - ส่ง Email/Notification แจ้ง Creator
   - แนะนำ Marketing Tips
   - เริ่ม Campaign Timer

---

### 3. Pledge / Investment Flow / Flow การบริจาค/ลงทุน

```
┌─────────────────┐
│  Backer Visits  │
│  Campaign Page  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Reward  │
│  Tier / Equity  │
│  Amount         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Investor       │
│  Suitability    │
│  Check          │
│  (Equity Only)  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Show Investment Limit Info
   │
   ▼
┌─────────────────┐
│  Enter Payment  │
│  Details        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Payment        │
│  Authorization  │
│  (Hold/Charge)  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Succ. │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Retry / Use Different Method
   │
   ▼
┌─────────────────┐
│  Confirm Pledge │
│  & Send Receipt │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Backer Visits Campaign Page / ผู้สนับสนุนเยี่ยมชมหน้าแคมเปญ**
   - ดูรายละเอียดแคมเปญ
   - ดู Funding Progress
   - ดู Comments / Updates
   - ตรวจสอบ Creator Profile

2. **Select Reward Tier / Equity Amount / เลือกระดับรางวัลหรือจำนวนลงทุน**
   - **Reward**: เลือก Tier ที่ต้องการ + Add-ons
   - **Equity**: กำหนดจำนวนเงินลงทุน (ตาม Minimum)
   - กรอกที่อยู่จัดส่ง (Reward)
   - เลือกตัวเลือกสี/ขนาด (ถ้ามี)

3. **Investor Suitability Check / ตรวจสอบคุณสมบัตินักลงทุน** (Equity เท่านั้น)
   - ตรวจสอบวงเงินลงทุนรวมปี (Annual Investment Limit)
   - ตรวจสอบประเภทนักลงทุน (Retail vs Accredited)
   - ตรวจสอบ Risk Acknowledgment
   - แสดง Investment Risk Warning

4. **Enter Payment Details / กรอกข้อมูลการชำระ**
   - เลือกวิธีชำระ (Credit Card, Debit Card, Bank Transfer)
   - กรอกข้อมูลบัตร/บัญชี
   - ยืนยัน OTP (ถ้าจำเป็น)

5. **Payment Authorization / การอนุมัติการชำระ**
   - **All-or-Nothing Campaign**: Hold (Pre-authorize) เงิน → จะ Capture เมื่อถึงเป้าหมาย
   - **Flexible Campaign**: Charge ทันที
   - บันทึกรายการใน Escrow Account
   - แจ้ง Payment Gateway

6. **Confirm Pledge & Send Receipt / ยืนยันและส่งใบเสร็จ**
   - บันทึก Pledge/Investment Record
   - ส่ง Email ยืนยัน + Receipt
   - อัปเดต Funding Progress
   - อัปเดต Backer Count

---

### 4. Payment Processing Flow / Flow การประมวลผลการชำระเงิน

```
┌─────────────────┐
│  Campaign       │
│  Deadline       │
│  Reached        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Funding  │
│  Goal Status    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Goal  │  │Goal  │
│Met   │  │Not   │
│      │  │Met   │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Trigger Refund Flow
   │
   ▼
┌─────────────────┐
│  Capture Held   │
│  Payments       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Deduct         │
│  Platform Fee   │
│  (5-10%)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Deduct         │
│  Payment        │
│  Processing Fee │
│  (2-3%)         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Transfer to    │
│  Creator        │
│  Account        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Financial      │
│  Report         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Campaign Deadline Reached / ครบกำหนดแคมเปญ**
   - ปิดการรับ Pledge ใหม่
   - สรุปยอดระดมทุนทั้งหมด
   - ตรวจสอบ Stretch Goals ที่ถึง

2. **Check Funding Goal Status / ตรวจสอบสถานะเป้าหมาย**
   - **Goal Met**: ยอดรวม ≥ เป้าหมาย → ดำเนินการต่อ
   - **Goal Not Met** (All-or-Nothing): → Release Hold, คืนเงินทั้งหมด
   - **Flexible Goal**: → ดำเนินการต่อไม่ว่ายอดเท่าไร

3. **Capture Held Payments / ตัดเงินที่ Hold ไว้**
   - ส่งคำสั่ง Capture ไปยัง Payment Gateway
   - ตรวจสอบ Failed Captures (บัตรหมดอายุ, ยอดไม่พอ)
   - Retry Failed Payments
   - บันทึก Successful/Failed ใน Ledger

4. **Deduct Platform Fee / หักค่าธรรมเนียมแพลตฟอร์ม**
   - คำนวณค่าธรรมเนียมแพลตฟอร์ม (5-10%)
   - บันทึกรายได้แพลตฟอร์ม
   - ออกใบกำกับภาษี (ถ้าจำเป็น)

5. **Deduct Payment Processing Fee / หักค่าธรรมเนียม Payment**
   - หักค่าธรรมเนียม Payment Gateway (2-3%)
   - บันทึกค่าใช้จ่าย

6. **Transfer to Creator Account / โอนเงินให้ผู้สร้าง**
   - โอนยอดสุทธิเข้าบัญชี Creator
   - อาจโอนเป็นงวด (Milestone-Based Payout)
   - ส่งหลักฐานการโอน

7. **Generate Financial Report / สร้างรายงานการเงิน**
   - สรุปยอดระดมทุนทั้งหมด
   - สรุปค่าธรรมเนียม
   - สรุปยอดสุทธิที่โอน
   - สร้างรายงานภาษี

---

### 5. Campaign Tracking Flow / Flow การติดตามแคมเปญ

```
┌─────────────────┐
│  Campaign       │
│  Goes Live      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Real-time      │
│  Funding        │
│  Dashboard      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Creator Posts  │
│  Updates        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Backer         │
│  Comments &     │
│  Q&A            │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Milestone      │
│  Tracking       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Social Sharing │
│  & Referral     │
│  Analytics      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Campaign End   │
│  Summary        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Campaign Goes Live / แคมเปญเริ่มต้น**
   - เปิดหน้าแคมเปญ
   - เริ่ม Countdown Timer
   - ส่ง Notification ให้ Followers

2. **Real-time Funding Dashboard / แดชบอร์ดระดมทุนแบบเรียลไทม์**
   - แสดง Funding Progress Bar
   - แสดง Total Pledged / # of Backers
   - แสดง Pledge Distribution by Tier
   - แสดง Daily/Hourly Funding Trend

3. **Creator Posts Updates / ผู้สร้างโพสต์อัปเดต**
   - โพสต์ Progress Updates
   - แชร์ Behind-the-Scenes
   - ประกาศ Stretch Goals ที่ปลดล็อค
   - ส่ง Email ถึง Backers ทุกครั้งที่อัปเดต

4. **Backer Comments & Q&A / ความคิดเห็นและถามตอบ**
   - Backers แสดงความคิดเห็น
   - Creator ตอบคำถาม
   - Moderation สำหรับเนื้อหาที่ไม่เหมาะสม
   - Pin สำคัญไว้ด้านบน

5. **Milestone Tracking / ติดตาม Milestone**
   - แสดง Milestone Timeline
   - อัปเดตสถานะแต่ละ Milestone
   - แจ้งเตือน Backers เมื่อ Milestone สำเร็จ
   - อัปโหลดหลักฐานการดำเนินงาน

6. **Social Sharing & Referral Analytics / การแชร์และวิเคราะห์ Referral**
   - ติดตาม Share Count (Facebook, Twitter, LINE)
   - ติดตาม Referral Traffic
   - ให้ Referral Reward (ถ้ามี)
   - วิเคราะห์ Top Referrers

7. **Campaign End Summary / สรุปเมื่อแคมเปญจบ**
   - สรุปยอดระดมทุนทั้งหมด
   - สรุปจำนวน Backers
   - สรุป Stretch Goals ที่ถึง
   - ประกาศขั้นตอนถัดไป

---

### 6. Reward Fulfillment Flow / Flow การจัดส่งรางวัล

```
┌─────────────────┐
│  Campaign       │
│  Funded         │
│  Successfully   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Survey         │
│  Backers        │
│  (Address/Pref) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Production /   │
│  Manufacturing  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Quality        │
│  Control        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Ship Rewards   │
│  & Tracking     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Delivery       │
│  Confirmation   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Recv'd│  │Issue │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Handle Complaint / Reship
   │
   └──► Close Fulfillment
```

**ขั้นตอนการทำงาน:**

1. **Campaign Funded Successfully / แคมเปญระดมทุนสำเร็จ**
   - ยืนยันยอดเงินที่ได้รับ
   - สรุปจำนวนรางวัลที่ต้องจัดส่ง
   - Creator วางแผน Production Timeline

2. **Survey Backers / สำรวจข้อมูล Backers**
   - ส่ง Survey ถามที่อยู่จัดส่ง
   - ถาม Preference (สี/ขนาด/ตัวเลือก)
   - กำหนด Deadline การตอบ Survey
   - Follow-up สำหรับ Backers ที่ยังไม่ตอบ

3. **Production / Manufacturing / การผลิต**
   - เริ่มผลิตตามจำนวนที่สั่ง
   - อัปเดตความคืบหน้าให้ Backers
   - จัดการ Production Delay (ถ้ามี)
   - ถ่ายภาพ/วิดีโอกระบวนการผลิต

4. **Quality Control / ควบคุมคุณภาพ**
   - ตรวจสอบคุณภาพสินค้า
   - ตรวจสอบความตรงกับ Specification
   - จัดการสินค้าชำรุด/ไม่ผ่าน
   - บรรจุและเตรียมส่ง

5. **Ship Rewards & Tracking / จัดส่งรางวัลและติดตาม**
   - พิมพ์ Shipping Labels
   - ส่งผ่าน Courier/ไปรษณีย์
   - ส่ง Tracking Number ให้ Backers
   - อัปเดต Fulfillment Status ในระบบ

6. **Delivery Confirmation / ยืนยันการรับ**
   - Backers ยืนยันว่าได้รับ
   - รวบรวม Feedback
   - จัดการกรณีส่งไม่ถึง/สินค้าเสียหาย
   - ส่งซ้ำ (Reship) ถ้าจำเป็น

---

### 7. Equity Distribution Flow / Flow การกระจายหุ้น

```
┌─────────────────┐
│  Equity         │
│  Campaign       │
│  Closes         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Finalize       │
│  Cap Table      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Legal          │
│  Document       │
│  Preparation    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Investor       │
│  Agreement      │
│  Signing        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Share          │
│  Certificate    │
│  Issuance       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Register with  │
│  Authorities    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Investor       │
│  Portal Access  │
│  & Reporting    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Equity Campaign Closes / ปิดแคมเปญระดมทุนหุ้น**
   - สรุปยอดเงินลงทุนทั้งหมด
   - สรุปจำนวนนักลงทุน
   - ยืนยัน Minimum Funding Threshold

2. **Finalize Cap Table / สรุปตาราง Cap Table**
   - คำนวณสัดส่วนหุ้นแต่ละนักลงทุน
   - คำนวณ Post-money Valuation
   - อัปเดต Cap Table ของบริษัท
   - คำนวณ Dilution ของ Existing Shareholders

3. **Legal Document Preparation / จัดเตรียมเอกสารทางกฎหมาย**
   - ร่าง Shareholder Agreement
   - ร่าง Investment Agreement
   - ร่าง Articles of Association (ฉบับแก้ไข)
   - เตรียม Share Subscription Form

4. **Investor Agreement Signing / ลงนามสัญญานักลงทุน**
   - ส่งเอกสารให้นักลงทุนลงนาม (E-Signature)
   - ยืนยันตัวตนนักลงทุนอีกครั้ง
   - บันทึกสัญญาที่ลงนามแล้ว
   - กำหนด Cooling-off Period (ถ้ามี)

5. **Share Certificate Issuance / ออกใบหุ้น**
   - ออก Digital Share Certificate
   - บันทึกใน Share Registry
   - ส่งใบหุ้นให้นักลงทุน (Digital/Physical)

6. **Register with Authorities / จดทะเบียนกับหน่วยงาน**
   - จดทะเบียนเพิ่มทุนกับ DBD (กรมพัฒนาธุรกิจการค้า)
   - รายงาน ก.ล.ต. (ถ้าจำเป็น)
   - อัปเดตเอกสารบริษัท

7. **Investor Portal Access & Reporting / เข้าถึง Portal และรายงาน**
   - เปิดสิทธิ์เข้า Investor Portal
   - รายงานผลประกอบการรายไตรมาส
   - แจ้ง AGM / EGM
   - แจ้งเรื่อง Dividend (ถ้ามี)

---

### 8. Refund / Failed Campaign Flow / Flow การคืนเงินกรณีแคมเปญล้มเหลว

```
┌─────────────────┐
│  Campaign       │
│  Deadline       │
│  Reached        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Goal NOT Met   │
│  (All-or-Nothing│
│   Model)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Release All    │
│  Payment Holds  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Process        │
│  Refunds        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Succ. │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Retry / Manual Refund
   │
   ▼
┌─────────────────┐
│  Notify Backers │
│  of Refund      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify Creator │
│  & Close        │
│  Campaign       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Archive        │
│  Campaign Data  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Campaign Deadline Reached / ครบกำหนดแคมเปญ**
   - ระบบตรวจสอบเป้าหมายอัตโนมัติ
   - ปิดการรับ Pledge เพิ่ม

2. **Goal NOT Met / ไม่ถึงเป้าหมาย**
   - ยืนยันว่ายอดรวม < เป้าหมาย
   - เปลี่ยนสถานะเป็น Failed
   - บันทึกเหตุผล

3. **Release All Payment Holds / ปล่อย Hold ทั้งหมด**
   - ส่งคำสั่ง Release/Void ไปยัง Payment Gateway
   - ยกเลิก Pre-authorization ทั้งหมด
   - ตรวจสอบว่าไม่มี Capture ที่ค้างอยู่

4. **Process Refunds / ดำเนินการคืนเงิน**
   - คืนเงินเข้าบัตร/บัญชีเดิม
   - ดำเนินการภายใน 5-10 วันทำการ
   - จัดการกรณีที่ Refund ล้มเหลว (บัตรหมดอายุ)
   - Refund ด้วยวิธีอื่นถ้าจำเป็น (Bank Transfer)

5. **Notify Backers of Refund / แจ้ง Backers เรื่องคืนเงิน**
   - ส่ง Email แจ้งว่าแคมเปญล้มเหลว
   - แจ้งยอด Refund และระยะเวลาที่คาดว่าจะได้รับ
   - ให้ช่องทางติดต่อหากมีปัญหา
   - แนะนำแคมเปญที่คล้ายกัน (ถ้ามี)

6. **Notify Creator & Close Campaign / แจ้ง Creator และปิดแคมเปญ**
   - แจ้ง Creator ว่าไม่ถึงเป้าหมาย
   - ให้คำแนะนำสำหรับการลองใหม่
   - ปิดสถานะแคมเปญ

7. **Archive Campaign Data / เก็บข้อมูลแคมเปญ**
   - เก็บข้อมูลทั้งหมดสำหรับ Audit
   - เก็บ Financial Transaction Records
   - จัดเก็บตาม Data Retention Policy

---

## 📝 Notes / หมายเหตุ

### Regulatory Compliance / การปฏิบัติตามกฎระเบียบ
- **Reward-Based**: ข้อจำกัดทางกฎหมายน้อยกว่า แต่ต้องปฏิบัติตามกฎหมายคุ้มครองผู้บริโภค
- **Equity-Based**: ต้องได้รับอนุญาตจาก ก.ล.ต. เป็น Funding Portal
- กำหนดวงเงินระดมทุนสูงสุดต่อปี (เช่น 20 ล้านบาท สำหรับ SME)
- กำหนดวงเงินลงทุนสูงสุดต่อคนต่อปี (เช่น 100,000 บาท สำหรับ Retail Investor)
- ต้องเปิดเผยข้อมูลตาม Disclosure Requirements

### Escrow Management / การจัดการ Escrow
- เงินทั้งหมดต้องเข้า Escrow Account ก่อน (ไม่ส่งตรงให้ Creator)
- ปล่อยเงินเมื่อถึงเป้าหมาย / ตาม Milestone
- ต้องมี Escrow Agreement กับธนาคาร
- ดอกเบี้ยจาก Escrow เป็นของแพลตฟอร์มหรือแบ่งตามข้อตกลง

### Trust & Transparency / ความน่าเชื่อถือและความโปร่งใส
- แสดง Creator Verification Badge
- แสดง Track Record ของ Creator
- บังคับ Creator โพสต์ Update อย่างน้อยเดือนละครั้ง
- ระบบแจ้งเตือนเมื่อ Creator ไม่อัปเดตนาน
- เปิดเผยค่าธรรมเนียมทั้งหมดอย่างชัดเจน

### Compliance / การปฏิบัติตามกฎ
- ปฏิบัติตาม พ.ร.บ.คุ้มครองข้อมูลส่วนบุคคล (PDPA)
- ปฏิบัติตาม AML/CFT สำหรับ Equity Crowdfunding
- เก็บบันทึก Transaction ตามที่กฎหมายกำหนด
- รายงานภาษี (หัก ณ ที่จ่าย สำหรับ Equity Dividend)
- จัดทำ Annual Report สำหรับ ก.ล.ต.
