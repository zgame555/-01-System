# Insurance System Flow / Flow ระบบประกันภัย

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบประกันภัย ครอบคลุมกระบวนการเสนอราคา การออกกรมธรรม์ การเคลมประกัน การต่ออายุ การสลักหลัง การประกันต่อ (Reinsurance) การจัดการตัวแทน/นายหน้า และการประเมินความเสี่ยงเชิงคณิตศาสตร์ (Actuarial)

> **หมายเหตุ:** ระบบประกันภัยต้องปฏิบัติตามกฎระเบียบของ คปภ. (สำนักงานคณะกรรมการกำกับและส่งเสริมการประกอบธุรกิจประกันภัย) และมาตรฐาน IFRS 17

---

## 🔄 Core Flows / Flow หลัก

### 1. Policy Quotation Flow / Flow การเสนอราคาเบี้ยประกัน

```
┌─────────────────┐
│  Customer       │
│  Inquiry        │
│  (Online/Agent) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Collect        │
│  Customer Info  │
│  - Personal Data│
│  - Age / Gender │
│  - Occupation   │
│  - Health Info  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Product │
│  Type           │
│  - Life         │
│  - Health       │
│  - Motor        │
│  - Property     │
│  - Travel       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Collect Risk   │
│  Information    │
│  - Sum Insured  │
│  - Coverage     │
│  - Deductible   │
│  - Add-ons      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Risk           │
│  Assessment     │
│  - Risk Score   │
│  - Risk Class   │
│  - Exclusions   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Accept││  │Decline   │
│able  ││  │(High Risk│
│Risk  ││  │/ Excluded│
└──┬───┘  └────┬─────┘
   │           │
   │           └──► Notify Customer (Cannot Quote)
   │
   ▼
┌─────────────────┐
│  Premium        │
│  Calculation    │
│  - Base Rate    │
│  - Loading      │
│  - Discount     │
│  - Tax / Duty   │
│  = Total Premium│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Quotation      │
│  - Quote No.    │
│  - Coverage     │
│  - Premium      │
│  - Valid 30 Days│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Quote     │
│  to Customer    │
│  (Email/App)    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Accept│  │Reject│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Archive Quote
   │
   └──► Proceed to Issuance (Flow 2)
```

**ขั้นตอนการทำงาน:**

1. **Customer Inquiry / ลูกค้าสอบถาม**
   - ลูกค้าติดต่อผ่านเว็บไซต์, แอปพลิเคชัน, ตัวแทน, หรือ Call Center
   - ระบบสร้าง Inquiry ID เพื่อติดตาม

2. **Collect Customer Info / เก็บข้อมูลลูกค้า**
   - ข้อมูลส่วนบุคคล (ชื่อ, เลขบัตรประชาชน, วันเกิด)
   - อายุ / เพศ / อาชีพ / รายได้
   - ข้อมูลสุขภาพ (ประวัติโรค, การสูบบุหรี่)
   - ข้อมูลทรัพย์สินที่ต้องการเอาประกัน (ถ้าเป็น Non-life)

3. **Select Product Type / เลือกประเภทผลิตภัณฑ์**
   - ประกันชีวิต (Life Insurance)
   - ประกันสุขภาพ (Health Insurance)
   - ประกันรถยนต์ (Motor Insurance) — ชั้น 1, 2+, 3+, 3
   - ประกันทรัพย์สิน (Property Insurance)
   - ประกันการเดินทาง (Travel Insurance)

4. **Collect Risk Information / เก็บข้อมูลความเสี่ยง**
   - ทุนประกัน (Sum Insured)
   - ความคุ้มครอง (Coverage Scope)
   - ค่าเสียหายส่วนแรก (Deductible)
   - ความคุ้มครองเพิ่มเติม (Riders/Add-ons)

5. **Risk Assessment / การประเมินความเสี่ยง**
   - คำนวณ Risk Score จากข้อมูลลูกค้า
   - จัดระดับความเสี่ยง (Preferred, Standard, Substandard)
   - ตรวจสอบข้อยกเว้น (Pre-existing Conditions, Hazardous Activities)
   - ถ้าความเสี่ยงสูงเกินไป → ปฏิเสธเสนอราคา

6. **Premium Calculation / คำนวณเบี้ยประกัน**
   - Base Rate (อัตราพื้นฐานตามตารางคณิตศาสตร์ประกันภัย)
   - Loading (เพิ่มเบี้ยสำหรับความเสี่ยงสูง)
   - Discount (ส่วนลด No-claim, กลุ่ม, ระยะยาว)
   - อากร / ภาษี (Stamp Duty, VAT)
   - Total Premium = (Base + Loading - Discount) + Tax

7. **Generate Quotation / ออกใบเสนอราคา**
   - สร้างเลขที่ใบเสนอราคา (Quote Number)
   - ระบุรายละเอียดความคุ้มครอง
   - ระบุเบี้ยประกันและงวดชำระ
   - กำหนดอายุใบเสนอราคา (30 วัน)

8. **Send Quote / ส่งใบเสนอราคา**
   - ส่งผ่านอีเมล / แอปพลิเคชัน / ตัวแทน
   - ลูกค้ายอมรับ → ไปยัง Flow ที่ 2 (Issuance)
   - ลูกค้าปฏิเสธ → เก็บ Quote ใน Archive

---

### 2. Policy Issuance Flow / Flow การออกกรมธรรม์

```
┌─────────────────┐
│  Customer       │
│  Accepts Quote  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Application    │
│  Form           │
│  - Declaration  │
│  - Beneficiary  │
│  - Consent      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Document       │
│  Collection     │
│  - ID Card      │
│  - Health Cert  │
│  - Vehicle Reg  │
│  - Photos       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Underwriting   │
│  Review         │
│  - Auto UW      │
│  - Manual UW    │
│  - Medical UW   │
└────────┬────────┘
         │
    ┌────┼────────┐
    │    │        │
    ▼    ▼        ▼
┌──────┐┌────┐┌──────┐
│Appro-││Cond││Reject│
│ve    ││itio││      │
│      ││nal ││      │
└──┬───┘└──┬─┘└──┬───┘
   │       │     │
   │       ▼     └──► Notify Rejection + Reason
   │  ┌────────┐
   │  │Counter │
   │  │Offer   │
   │  │(Higher │
   │  │Premium)│
   │  └───┬────┘
   │  ┌───┴───┐
   │  │       │
   │  ▼       ▼
   │┌──────┐┌──────┐
   ││Accept││Reject│
   │└──┬───┘└──┬───┘
   │   │       │
   │   │       └──► Close Application
   └───┘
         │
         ▼
┌─────────────────┐
│  Payment        │
│  First Premium  │
│  - Card / Bank  │
│  - Installment  │
│  - Auto-debit   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Paid  │  │Failed│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Retry / Cancel
   │
   ▼
┌─────────────────┐
│  Issue Policy   │
│  - Policy No.   │
│  - Start Date   │
│  - End Date     │
│  - Coverage     │
│  - Premium Sched│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Documents      │
│  - Policy Doc   │
│  - Schedule     │
│  - Terms & Cond │
│  - Insurance    │
│    Certificate  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Deliver to     │
│  Customer       │
│  (Email/Post)   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Application Form / กรอกใบสมัคร**
   - คำถามสุขภาพ / คำแถลง (Declaration)
   - ระบุผู้รับผลประโยชน์ (Beneficiary)
   - ลงนามยินยอม (Consent) PDPA + เงื่อนไขประกัน

2. **Document Collection / รวบรวมเอกสาร**
   - สำเนาบัตรประชาชน / หนังสือเดินทาง
   - ใบรับรองแพทย์ (กรณีประกันสุขภาพ/ชีวิต ทุนสูง)
   - สำเนาทะเบียนรถ (กรณีประกันรถยนต์)
   - รูปถ่ายทรัพย์สิน (กรณีประกันทรัพย์สิน)

3. **Underwriting Review / การพิจารณารับประกัน**
   - Auto Underwriting: ระบบพิจารณาอัตโนมัติตาม Rule Engine
   - Manual Underwriting: เจ้าหน้าที่พิจารณากรณีซับซ้อน
   - Medical Underwriting: แพทย์พิจารณาข้อมูลสุขภาพ
   - ผลลัพธ์: Approve / Conditional (Counter Offer) / Reject

4. **Counter Offer / เสนอเงื่อนไขพิเศษ** (ถ้า Conditional)
   - เสนอเบี้ยสูงกว่าปกติ (Substandard Rate)
   - เพิ่มข้อยกเว้น (Exclusion Clause)
   - ลดความคุ้มครอง
   - ลูกค้ายอมรับ → ดำเนินการต่อ / ปฏิเสธ → ปิดใบสมัคร

5. **Payment First Premium / ชำระเบี้ยงวดแรก**
   - ชำระผ่านบัตรเครดิต / โอนธนาคาร
   - รองรับผ่อนชำระ (Installment)
   - ตั้ง Auto-debit สำหรับงวดถัดไป
   - ชำระสำเร็จ → ออกกรมธรรม์ / ล้มเหลว → ลองใหม่หรือยกเลิก

6. **Issue Policy / ออกกรมธรรม์**
   - สร้างเลขที่กรมธรรม์ (Policy Number)
   - กำหนดวันเริ่มต้น/สิ้นสุดความคุ้มครอง
   - บันทึก Coverage Detail, Sum Insured, Deductible
   - บันทึก Premium Schedule (ตารางชำระเบี้ย)

7. **Generate & Deliver Documents / สร้างและจัดส่งเอกสาร**
   - กรมธรรม์ (Policy Document)
   - ตารางกรมธรรม์ (Policy Schedule)
   - เงื่อนไขทั่วไป/เฉพาะ (Terms & Conditions)
   - ใบรับรองประกันภัย (Insurance Certificate)
   - จัดส่งผ่านอีเมล / ไปรษณีย์

---

### 3. Claims Processing Flow / Flow การเคลมประกัน

```
┌─────────────────┐
│  Incident       │
│  Occurs         │
│  (Accident,     │
│   Illness, etc.)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  File Claim     │
│  (FNOL - First  │
│   Notice of     │
│   Loss)         │
│  - Policy No.   │
│  - Incident Date│
│  - Description  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Policy         │
│  - Active?      │
│  - Coverage?    │
│  - Within Term? │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Reject Claim (Not Covered)
   │
   ▼
┌─────────────────┐
│  Document       │
│  Upload         │
│  - Police Report│
│  - Medical Bill │
│  - Photos       │
│  - Repair Est.  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign         │
│  Claims Handler │
│  (Auto-assign   │
│   by Category)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Investigation  │
│  - Verify Facts │
│  - Site Visit   │
│  - 3rd Party    │
│    Report       │
│  - Fraud Check  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Legit │  │Suspected │
│imate │  │Fraud     │
└──┬───┘  └────┬─────┘
   │           │
   │           └──► SIU (Special Investigation)
   │
   ▼
┌─────────────────┐
│  Loss           │
│  Assessment     │
│  - Surveyor     │
│  - Adjuster     │
│  - Medical Adv. │
│  - Calculate    │
│    Claim Amount │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Approval       │
│  Decision       │
│  - Authority    │
│    Level Check  │
└────────┬────────┘
         │
    ┌────┼────────┐
    │    │        │
    ▼    ▼        ▼
┌──────┐┌────┐┌──────┐
│Appro-││Part││Deny  │
│ve    ││ial ││      │
│Full  ││    ││      │
└──┬───┘└──┬─┘└──┬───┘
   │       │     │
   │       │     └──► Notify + Appeal Option
   │       │
   └───┴───┘
         │
         ▼
┌─────────────────┐
│  Process Payout │
│  - Bank Transfer│
│  - Cheque       │
│  - Direct to    │
│    Hospital/    │
│    Repair Shop  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Close Claim    │
│  - Final Letter │
│  - Update Loss  │
│    History      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **File Claim (FNOL) / แจ้งเคลม**
   - ลูกค้าแจ้งเหตุผ่าน App / Call Center / ตัวแทน
   - ระบุเลขกรมธรรม์, วันเกิดเหตุ, รายละเอียดเหตุการณ์
   - ระบบสร้าง Claim Number

2. **Validate Policy / ตรวจสอบกรมธรรม์**
   - กรมธรรม์ Active อยู่หรือไม่
   - เหตุการณ์อยู่ในความคุ้มครองหรือไม่
   - เกิดเหตุในระหว่างระยะเวลาคุ้มครองหรือไม่
   - ตรวจสอบระยะเวลารอคอย (Waiting Period)

3. **Document Upload / อัปโหลดเอกสาร**
   - ใบแจ้งความ (Police Report) — กรณีอุบัติเหตุ/ขโมย
   - ใบเสร็จค่ารักษา (Medical Bills)
   - รูปถ่ายความเสียหาย
   - ใบประเมินค่าซ่อม (Repair Estimate)

4. **Investigation / การสอบสวน**
   - ตรวจสอบข้อเท็จจริง (Fact Verification)
   - ลงพื้นที่สำรวจ (Site Visit) — กรณีใหญ่
   - รายงานจากบุคคลภายนอก (3rd Party Report)
   - ตรวจสอบการฉ้อโกง (Fraud Detection)
   - สงสัยฉ้อโกง → ส่งหน่วย SIU (Special Investigation Unit)

5. **Loss Assessment / การประเมินความเสียหาย**
   - Surveyor ประเมิน (ทรัพย์สิน/รถ)
   - Adjuster คำนวณ (ปรับมูลค่า)
   - Medical Advisor ให้ความเห็น (สุขภาพ/ชีวิต)
   - คำนวณจำนวนเงินเคลม - ค่าเสียหายส่วนแรก (Deductible)

6. **Approval Decision / การอนุมัติ**
   - ตรวจสอบ Authority Level (วงเงินอนุมัติตามตำแหน่ง)
   - Approve Full → จ่ายเต็มจำนวน
   - Approve Partial → จ่ายบางส่วน (พร้อมเหตุผล)
   - Deny → แจ้งเหตุผลปฏิเสธ + สิทธิ์อุทธรณ์

7. **Process Payout / ดำเนินการจ่าย**
   - โอนเงินเข้าบัญชีลูกค้า
   - จ่ายตรงไปโรงพยาบาล (Cashless Claim)
   - จ่ายตรงไปอู่ซ่อม (Direct Claim)

8. **Close Claim / ปิดเคลม**
   - ส่งจดหมายแจ้งผลสิ้นสุด
   - อัปเดตประวัติเคลม (Loss History)
   - ใช้ประกอบการพิจารณาต่ออายุ (Flow 4)

---

### 4. Policy Renewal Flow / Flow การต่ออายุกรมธรรม์

```
┌─────────────────┐
│  Policy Nearing │
│  Expiry         │
│  (60 days before│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Renewal   │
│  Notice         │
│  - Email / SMS  │
│  - Agent Notify │
│  - App Push     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review Current │
│  Coverage       │
│  - Claims Hist. │
│  - Loss Ratio   │
│  - Risk Changes │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Recalculate    │
│  Premium        │
│  - NCB Discount │
│  - Claims Load  │
│  - Age Factor   │
│  - Inflation Adj│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Renewal Offer  │
│  - New Premium  │
│  - Coverage Adj │
│  - Compare Old  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Customer       │
│  Decision       │
└────────┬────────┘
         │
    ┌────┼────────┐
    │    │        │
    ▼    ▼        ▼
┌──────┐┌────┐┌──────┐
│Accept││Modi││Lapse │
│      ││fy  ││      │
└──┬───┘└──┬─┘└──┬───┘
   │       │     │
   │       ▼     └──► Policy Expired
   │  ┌────────┐       (Grace Period 30d)
   │  │Adjust  │
   │  │Coverage│
   │  │& Recalc│
   │  └───┬────┘
   │      │
   └──────┘
         │
         ▼
┌─────────────────┐
│  Payment        │
│  Renewal Premium│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Issue Renewed  │
│  Policy         │
│  - New Term     │
│  - Updated Docs │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Renewal        │
│  Complete       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Policy Nearing Expiry / กรมธรรม์ใกล้หมดอายุ**
   - ระบบตรวจสอบอัตโนมัติ 60 วันก่อนหมดอายุ
   - จัดคิวกรมธรรม์ที่ต้องต่ออายุ

2. **Send Renewal Notice / ส่งหนังสือแจ้งต่ออายุ**
   - ส่งอีเมล / SMS ถึงลูกค้า
   - แจ้งตัวแทนขายที่ดูแลลูกค้า
   - ส่ง Push Notification ผ่าน App

3. **Review Current Coverage / ทบทวนความคุ้มครองปัจจุบัน**
   - ตรวจสอบประวัติเคลม (Claims History)
   - คำนวณ Loss Ratio
   - ตรวจสอบการเปลี่ยนแปลงความเสี่ยง (เช่น อายุเพิ่ม, ย้ายที่อยู่)

4. **Recalculate Premium / คำนวณเบี้ยใหม่**
   - NCB Discount (No Claim Bonus) — ส่วนลดไม่มีเคลม
   - Claims Loading — เพิ่มเบี้ยถ้ามีเคลมปีก่อน
   - Age Factor — ปรับตามอายุที่เพิ่มขึ้น
   - Inflation Adjustment — ปรับตามเงินเฟ้อ

5. **Customer Decision / ลูกค้าตัดสินใจ**
   - Accept → ต่ออายุตามเดิม
   - Modify → ปรับความคุ้มครอง (เพิ่ม/ลด)
   - Lapse → ปล่อยให้หมดอายุ (Grace Period 30 วัน)

6. **Payment & Issue / ชำระเบี้ยและออกกรมธรรม์ใหม่**
   - ชำระเบี้ยต่ออายุ
   - ออกกรมธรรม์ที่ต่ออายุแล้ว
   - อัปเดตเอกสาร

---

### 5. Policy Endorsement Flow / Flow การสลักหลังกรมธรรม์

```
┌─────────────────┐
│  Customer       │
│  Change Request │
│  - Add/Remove   │
│    Coverage     │
│  - Update Info  │
│  - Add Insured  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Request        │
│  - Policy Active│
│  - Change Type  │
│  - Eligibility  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Reject Request
   │
   ▼
┌─────────────────┐
│  Underwriting   │
│  Review         │
│  (if needed)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Premium        │
│  Adjustment     │
│  - Additional   │
│    Premium      │
│  - Refund       │
│    Premium      │
│  - Pro-rata     │
│    Calculation  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Customer       │
│  Approve Change │
│  + Payment (if) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Issue          │
│  Endorsement    │
│  - Endorse No.  │
│  - Change Detail│
│  - Effective Dt │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Policy  │
│  Document       │
│  - Amended      │
│    Schedule     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Customer Change Request / ลูกค้าขอเปลี่ยนแปลง**
   - เพิ่ม/ลดความคุ้มครอง
   - อัปเดตข้อมูลส่วนตัว (ที่อยู่, อาชีพ)
   - เพิ่มผู้เอาประกันร่วม (Additional Insured)
   - เปลี่ยนผู้รับผลประโยชน์

2. **Validate Request / ตรวจสอบคำขอ**
   - กรมธรรม์ Active อยู่หรือไม่
   - ประเภทการเปลี่ยนแปลงถูกต้องหรือไม่
   - เป็นไปตามเงื่อนไขกรมธรรม์หรือไม่

3. **Underwriting Review / การพิจารณา** (ถ้าจำเป็น)
   - การเพิ่มความคุ้มครอง → ต้อง Underwrite ใหม่
   - การลดความคุ้มครอง → อนุมัติอัตโนมัติ
   - การเปลี่ยนข้อมูล → ตรวจสอบผลกระทบต่อ Risk

4. **Premium Adjustment / ปรับเบี้ยประกัน**
   - เพิ่มความคุ้มครอง → เก็บเบี้ยเพิ่มเติม (Pro-rata)
   - ลดความคุ้มครอง → คืนเบี้ย (Pro-rata Refund)
   - คำนวณตามสัดส่วนระยะเวลาที่เหลือ

5. **Issue Endorsement / ออกสลักหลัง**
   - สร้างเลขที่สลักหลัง (Endorsement Number)
   - ระบุรายละเอียดการเปลี่ยนแปลง
   - กำหนดวันที่มีผลบังคับ
   - อัปเดตตารางกรมธรรม์

---

### 6. Reinsurance Flow / Flow การประกันต่อ

```
┌─────────────────┐
│  Insurer Writes │
│  Policy         │
│  (Original Risk)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Evaluate       │
│  Retention      │
│  - Net Retention│
│  - Excess Risk  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Within│  │Exceeds   │
│Reten-│  │Retention │
│tion  │  └────┬─────┘
└──┬───┘       │
   │           ▼
   │    ┌──────────────┐
   │    │  Cede Risk   │
   │    │  to Reinsurer│
   │    └──────┬───────┘
   │           │
   │      ┌────┴────┐
   │      │         │
   │      ▼         ▼
   │ ┌────────┐┌────────┐
   │ │Treaty  ││Faculta-│
   │ │(Auto)  ││tive    │
   │ │        ││(Manual)│
   │ └───┬────┘└───┬────┘
   │     │         │
   │     │         ▼
   │     │    ┌────────┐
   │     │    │Reinsurer│
   │     │    │Reviews &│
   │     │    │Accepts  │
   │     │    └───┬────┘
   │     │        │
   │     └────────┘
   │           │
   │           ▼
   │    ┌──────────────┐
   │    │  Premium     │
   │    │  Split       │
   │    │  - Ceded %   │
   │    │  - Retained %│
   │    │  - Commission│
   │    └──────┬───────┘
   │           │
   │           ▼
   │    ┌──────────────┐
   │    │  Bordereau   │
   │    │  Report      │
   │    │  (Monthly)   │
   │    └──────┬───────┘
   │           │
   └───────────┘
         │
         ▼
┌─────────────────┐
│  Claims         │
│  Recovery       │
│  (if Claim      │
│   Filed)        │
│  - Calculate    │
│    Reinsurer's  │
│    Share        │
│  - Submit to    │
│    Reinsurer    │
│  - Receive      │
│    Recovery     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Evaluate Retention / ประเมินการรับความเสี่ยง**
   - กำหนด Net Retention (วงเงินที่บริษัทรับเอง)
   - ความเสี่ยงส่วนเกิน (Excess Risk) → ส่งต่อ Reinsurer

2. **Cede Risk / โอนความเสี่ยง**
   - **Treaty Reinsurance (สัญญาอัตโนมัติ):** โอนอัตโนมัติตามสัญญาที่ทำไว้
   - **Facultative Reinsurance (เฉพาะราย):** เจรจาทีละราย
   - Proportional (Quota Share, Surplus) / Non-Proportional (Excess of Loss)

3. **Premium Split / แบ่งเบี้ยประกัน**
   - Ceded Premium → ส่วนที่จ่ายให้ Reinsurer
   - Retained Premium → ส่วนที่บริษัทเก็บไว้
   - Ceding Commission → ค่าคอมมิชชั่นที่ Reinsurer จ่ายคืน

4. **Bordereau Report / รายงานประจำเดือน**
   - ส่งรายงานรายละเอียดกรมธรรม์ที่ Cede ไป
   - รายงานยอดเบี้ย, เคลม, Commission

5. **Claims Recovery / เรียกคืนเคลม**
   - เมื่อมีเคลม → คำนวณส่วนแบ่งของ Reinsurer
   - ส่ง Claim Recovery Request ไปยัง Reinsurer
   - รับเงินคืนจาก Reinsurer

---

### 7. Agent / Broker Management Flow / Flow การจัดการตัวแทน/นายหน้า

```
┌─────────────────┐
│  Agent / Broker │
│  Application    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Onboarding     │
│  - License Check│
│  - Background   │
│  - Training     │
│  - Contract     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Reject Application
   │
   ▼
┌─────────────────┐
│  Setup Account  │
│  - Agent Code   │
│  - Portal Access│
│  - Commission   │
│    Structure    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Sales Activity │
│  - Quote        │
│  - Issue Policy │
│  - Track Leads  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Commission     │
│  Calculation    │
│  - First Year   │
│  - Renewal      │
│  - Override     │
│  - Bonus        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Commission     │
│  Payout         │
│  - Monthly Cycle│
│  - Bank Transfer│
│  - Withholding  │
│    Tax          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Performance    │
│  Dashboard      │
│  - Sales Volume │
│  - Persistency  │
│  - Ranking      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Onboarding / การรับตัวแทนใหม่**
   - ตรวจสอบใบอนุญาตตัวแทน/นายหน้า (คปภ.)
   - ตรวจสอบประวัติอาชญากรรม
   - ฝึกอบรมผลิตภัณฑ์และระบบ
   - ลงนามสัญญาตัวแทน

2. **Setup Account / ตั้งค่าบัญชี**
   - ออกรหัสตัวแทน (Agent Code)
   - เปิดสิทธิ์เข้า Agent Portal
   - ตั้งค่าโครงสร้างค่าคอมมิชชั่น
   - ตั้งค่า Hierarchy (ถ้ามีหัวหน้าทีม)

3. **Sales Tracking / ติดตามการขาย**
   - ออกใบเสนอราคาผ่าน Portal
   - ออกกรมธรรม์ + ลิงก์กับ Agent Code
   - ติดตาม Leads / Prospects

4. **Commission Calculation / คำนวณค่าคอมมิชชั่น**
   - First Year Commission (ค่าคอม ปีแรก) — อัตราสูง (20-40%)
   - Renewal Commission (ค่าคอม ต่ออายุ) — อัตราต่ำ (5-10%)
   - Override Commission — สำหรับหัวหน้าทีม
   - Bonus — จากยอดขายถึงเป้า

5. **Commission Payout / จ่ายค่าคอมมิชชั่น**
   - รอบจ่าย: รายเดือน
   - โอนเข้าบัญชีธนาคาร
   - หัก ณ ที่จ่าย (Withholding Tax)
   - ออกใบแจ้งยอดค่าคอมมิชชั่น

6. **Performance Dashboard / แดชบอร์ดผลงาน**
   - ยอดขาย (Premium Volume)
   - Persistency Ratio (อัตราการรักษากรมธรรม์)
   - อันดับการขาย (Ranking)
   - เป้าหมาย vs ผลงานจริง

---

### 8. Actuarial / Risk Assessment Flow / Flow การประเมินความเสี่ยงเชิงคณิตศาสตร์

```
┌─────────────────┐
│  Data           │
│  Collection     │
│  - Claims Data  │
│  - Demographic  │
│  - Mortality    │
│  - Morbidity    │
│  - Market Data  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Data Cleaning  │
│  & Validation   │
│  - Outliers     │
│  - Missing Data │
│  - Consistency  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Statistical    │
│  Modeling       │
│  - GLM          │
│  - Survival     │
│    Analysis     │
│  - Machine      │
│    Learning     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Risk Scoring   │
│  - Factor       │
│    Analysis     │
│  - Risk Groups  │
│  - Credibility  │
│    Weighting    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Premium Pricing│
│  - Pure Premium │
│  - Expense Load │
│  - Profit Margin│
│  - Risk Load    │
│  = Gross Premium│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Reserve        │
│  Calculation    │
│  - IBNR         │
│  - Case Reserve │
│  - Claims Dev.  │
│    Triangle     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Regulatory     │
│  Filing         │
│  - Rate Filing  │
│  - Actuarial    │
│    Opinion      │
│  - คปภ. Report  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Periodic       │
│  Review &       │
│  Adjustment     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Data Collection / เก็บรวบรวมข้อมูล**
   - ข้อมูลเคลม (Claims Data) — ความถี่, ความรุนแรง
   - ข้อมูลประชากร (Demographic) — อายุ, เพศ, อาชีพ
   - ตารางมรณะ (Mortality Table)
   - อัตราป่วย (Morbidity Rate)
   - ข้อมูลตลาด (Market Data) — อัตราดอกเบี้ย, เงินเฟ้อ

2. **Data Cleaning & Validation / ล้างและตรวจสอบข้อมูล**
   - กำจัดค่าผิดปกติ (Outliers)
   - จัดการข้อมูลที่ขาดหาย (Missing Data)
   - ตรวจสอบความสอดคล้อง (Consistency Check)

3. **Statistical Modeling / สร้างแบบจำลองทางสถิติ**
   - GLM (Generalized Linear Model)
   - Survival Analysis (การวิเคราะห์การรอดชีพ)
   - Machine Learning (Gradient Boosting, Neural Network)
   - Monte Carlo Simulation

4. **Risk Scoring / ให้คะแนนความเสี่ยง**
   - วิเคราะห์ปัจจัยความเสี่ยง (Factor Analysis)
   - จัดกลุ่มความเสี่ยง (Risk Grouping)
   - Credibility Weighting (ถ่วงน้ำหนักความน่าเชื่อถือ)

5. **Premium Pricing / กำหนดเบี้ยประกัน**
   - Pure Premium (เบี้ยบริสุทธิ์ = Expected Loss)
   - Expense Loading (ค่าใช้จ่ายดำเนินการ)
   - Profit Margin (กำไรเป้าหมาย)
   - Risk Loading (ค่าความเสี่ยง)
   - Gross Premium = Pure Premium + Loadings

6. **Reserve Calculation / คำนวณเงินสำรอง**
   - IBNR (Incurred But Not Reported) — เคลมที่เกิดแล้วแต่ยังไม่แจ้ง
   - Case Reserve — เคลมที่อยู่ระหว่างดำเนินการ
   - Claims Development Triangle — วิเคราะห์แนวโน้มเคลม

7. **Regulatory Filing / ยื่นหน่วยงานกำกับ**
   - Rate Filing — ขออนุมัติอัตราเบี้ย
   - Actuarial Opinion — ความเห็นนักคณิตศาสตร์ประกันภัย
   - รายงานต่อ คปภ. (ตามรอบกำหนด)

---

## 📝 Notes / หมายเหตุ

### Regulatory Compliance / การปฏิบัติตามกฎระเบียบ

| กฎระเบียบ | คำอธิบาย |
| --- | --- |
| คปภ. (OIC) | สำนักงานคณะกรรมการกำกับและส่งเสริมการประกอบธุรกิจประกันภัย |
| IFRS 17 | มาตรฐานการรายงานทางการเงินสำหรับสัญญาประกันภัย |
| RBC (Risk Based Capital) | เกณฑ์เงินกองทุนตามระดับความเสี่ยง |
| AML / CFT | ป้องกันการฟอกเงินและสนับสนุนทางการเงินแก่การก่อการร้าย |
| PDPA | พ.ร.บ. คุ้มครองข้อมูลส่วนบุคคล |

### Fraud Detection / การตรวจจับการฉ้อโกง

- **Rule-based:** ตรวจจับรูปแบบเคลมที่ผิดปกติ (ความถี่สูง, จำนวนเงินสูง)
- **ML-based:** ใช้ Machine Learning จับ Pattern ผิดปกติ
- **Network Analysis:** วิเคราะห์ความสัมพันธ์ระหว่างผู้เคลม/ตัวแทน/โรงพยาบาล
- **SIU (Special Investigation Unit):** หน่วยสอบสวนเฉพาะกิจ
- **Red Flags:** เคลมในช่วง Waiting Period, เคลมซ้ำ, เอกสารปลอม

### Data Privacy / ความเป็นส่วนตัวของข้อมูล

- เก็บข้อมูลสุขภาพต้องได้ Explicit Consent
- ข้อมูลทางการแพทย์ต้อง Encrypt ระดับสูง
- Retention Period ตามกฎหมาย (10 ปีหลังกรมธรรม์สิ้นสุด)
- Data Minimization — เก็บเฉพาะข้อมูลที่จำเป็น
- Right to Access / Right to Erasure ตาม PDPA

### Integration / การเชื่อมต่อกับระบบภายนอก

| ระบบ | คำอธิบาย |
| --- | --- |
| Hospital Network | เชื่อมต่อโรงพยาบาลคู่สัญญาสำหรับ Cashless Claim |
| Motor Garage Network | อู่ซ่อมรถคู่สัญญา |
| Government DB | ตรวจสอบข้อมูลบัตรประชาชน, ทะเบียนรถ |
| Payment Gateway | รับชำระเบี้ยประกัน |
| Reinsurer Systems | แลกเปลี่ยนข้อมูลกับบริษัทประกันต่อ |
| Agent Portal | ระบบสำหรับตัวแทนขาย |
| คปภ. Reporting | ส่งรายงานตามเกณฑ์กำกับ |
