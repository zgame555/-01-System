# Health Insurance Claims System Flow / Flow ระบบเคลมประกันสุขภาพ

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ Health Insurance Claims ครอบคลุมกระบวนการสำคัญตั้งแต่การลงทะเบียนสมาชิก การขออนุมัติล่วงหน้า การยื่นเคลม การพิจารณาเคลม การชำระเงิน/EOB การอุทธรณ์ และการจัดการเครือข่ายผู้ให้บริการ

---

## 🔄 Core Flows / Flow หลัก

### 1. Member Enrollment Flow / Flow การลงทะเบียนสมาชิก

```
┌─────────────────┐
│  Applicant      │
│  Submits        │
│  Application    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify         │
│  Identity &     │
│  Eligibility    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Eligible│ │Not   │
│        │ │Eligible│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Reject & Notify
   │
   ▼
┌─────────────────┐
│  Medical        │
│  Underwriting   │
│  (Health        │
│  Assessment)    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Accept│  │Decline│
│      │  │/Excl. │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Offer with Exclusions / Higher Premium
   │
   ▼
┌─────────────────┐
│  Assign Member  │
│  ID & Plan      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Issue          │
│  Insurance Card │
│  (Physical/     │
│  Digital)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Setup          │
│  Member Portal  │
│  Access         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Welcome   │
│  Kit & Benefits │
│  Summary        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Applicant Submits Application / ผู้สมัครยื่นใบสมัคร**
   - กรอกข้อมูลส่วนตัว
   - กรอกประวัติสุขภาพ
   - เลือกแผนประกัน
   - เพิ่มผู้อยู่ในอุปการะ (Dependents)

2. **Verify Identity & Eligibility / ตรวจสอบตัวตนและคุณสมบัติ**
   - ตรวจสอบบัตรประชาชน
   - ตรวจสอบอายุ (ตาม Eligibility Rules)
   - ตรวจสอบ Group Policy (ถ้าเป็นประกันกลุ่ม)
   - ตรวจสอบ Waiting Period

3. **Medical Underwriting / การพิจารณารับประกัน**
   - ประเมินความเสี่ยงสุขภาพ
   - ตรวจสอบ Pre-existing Conditions
   - คำนวณ Premium
   - ตรวจสุขภาพ (ถ้าจำเป็น)

4. **Assign Member ID & Plan / กำหนด ID สมาชิกและแผน**
   - สร้าง Member ID
   - กำหนด Plan (Bronze/Silver/Gold/Platinum)
   - กำหนด Benefits, Limits, Co-pay, Deductible
   - กำหนด Effective Date

5. **Issue Insurance Card / ออกบัตรประกัน**
   - บัตรกายภาพ (ส่งไปรษณีย์)
   - Digital Card (ใน App)
   - แสดง Member ID, Group, Plan

6. **Setup Member Portal Access / ตั้งค่าการเข้าถึง Portal**
   - สร้าง Account
   - ตั้งค่า Online Claims
   - ตั้งค่า EOB Delivery Preference

7. **Send Welcome Kit / ส่งชุดต้อนรับ**
   - Benefits Summary
   - Provider Directory
   - Claims Process Guide
   - Emergency Contact Info

---

### 2. Pre-Authorization Flow / Flow การขออนุมัติล่วงหน้า

```
┌─────────────────┐
│  Provider       │
│  Requests       │
│  Pre-Auth       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Submit         │
│  Clinical       │
│  Information    │
│  (Diagnosis,    │
│  Procedure,     │
│  Medical        │
│  Necessity)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify         │
│  Member         │
│  Coverage &     │
│  Benefits       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Medical        │
│  Review         │
│  (Nurse/MD      │
│  Reviewer)      │
└────────┬────────┘
         │
    ┌────┴─────────┐
    │    │         │
    ▼    ▼         ▼
┌──────┐┌──────┐┌──────┐
│Approve││Deny  ││Pend  │
│       ││      ││(More │
│       ││      ││Info) │
└──┬───┘└──┬───┘└──┬───┘
   │       │       │
   │       │       └──► Request Additional Info
   │       │
   │       └──► Notify Provider & Member
   │              └──► Appeal Rights
   │
   ▼
┌─────────────────┐
│  Issue          │
│  Authorization  │
│  Number         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify         │
│  Provider &     │
│  Member         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Provider Requests Pre-Auth / ผู้ให้บริการขออนุมัติ**
   - แพทย์/โรงพยาบาลส่งคำขอ
   - ผ่าน Portal / EDI / Fax
   - ระบุ Procedure / Admission ที่ต้องการ

2. **Submit Clinical Information / ส่งข้อมูลทางคลินิก**
   - Diagnosis (ICD-10)
   - Proposed Procedure (CPT/ICD-10-PCS)
   - Medical Necessity Documentation
   - Clinical Notes / Lab Results

3. **Verify Member Coverage & Benefits / ตรวจสอบสิทธิและผลประโยชน์**
   - ตรวจสอบ Active Coverage
   - ตรวจสอบ Benefit Limits
   - ตรวจสอบ Pre-existing Condition Exclusions
   - ตรวจสอบ Waiting Period

4. **Medical Review / การพิจารณาทางการแพทย์**
   - Nurse Reviewer ตรวจสอบเบื้องต้น
   - ใช้ Clinical Guidelines (InterQual, Milliman)
   - MD Reviewer สำหรับ Complex Cases
   - Peer-to-Peer Review (ถ้าจำเป็น)

5. **Decision / การตัดสินใจ**
   - Approve: อนุมัติตามที่ขอ
   - Partially Approve: อนุมัติบางส่วน
   - Deny: ปฏิเสธ (ระบุเหตุผล)
   - Pend: ขอข้อมูลเพิ่มเติม

6. **Issue Authorization Number / ออกหมายเลขอนุมัติ**
   - สร้าง Auth Number
   - กำหนด Valid Period
   - กำหนด Approved Services

7. **Notify Provider & Member / แจ้งผู้ให้บริการและสมาชิก**
   - ส่งผลผ่าน EDI 278
   - ส่ง Letter / Portal Notification
   - แจ้งสิทธิอุทธรณ์ (ถ้า Denied)

---

### 3. Claims Submission Flow / Flow การยื่นเคลม

```
┌─────────────────┐
│  Service        │
│  Provided       │
│  to Patient     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Provider       │
│  Codes Claim    │
│  (CPT, ICD-10,  │
│  HCPCS)         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Scrub Claim    │
│  (Pre-submit    │
│  Validation)    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Clean │  │Errors│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Fix & Re-scrub
   │
   ▼
┌─────────────────┐
│  Submit Claim   │
│  (EDI 837P/837I │
│  / Portal /     │
│  Paper CMS-1500)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Payer          │
│  Receives &     │
│  Acknowledges   │
│  (EDI 277)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Enter          │
│  Adjudication   │
│  Queue          │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Service Provided to Patient / ให้บริการแก่ผู้ป่วย**
   - ผู้ป่วยรับบริการ (OPD/IPD/ER)
   - บันทึก Clinical Documentation
   - บันทึก Procedures Performed

2. **Provider Codes Claim / ผู้ให้บริการลงรหัสเคลม**
   - ลง ICD-10-CM (Diagnosis Codes)
   - ลง CPT/HCPCS (Procedure Codes)
   - ลง Revenue Codes (สำหรับ Institutional)
   - ลง Modifiers (ถ้าจำเป็น)
   - ลง Place of Service Code

3. **Scrub Claim / ตรวจสอบเคลมก่อนส่ง**
   - ตรวจสอบ Code Validity
   - ตรวจสอบ NCCI Edits (Bundling)
   - ตรวจสอบ Medical Necessity (LCD/NCD)
   - ตรวจสอบ Missing Fields

4. **Submit Claim / ส่งเคลม**
   - EDI 837P (Professional Claims)
   - EDI 837I (Institutional Claims)
   - CMS-1500 / UB-04 (กระดาษ)
   - Online Portal Submission

5. **Payer Receives & Acknowledges / ผู้จ่ายรับและตอบรับ**
   - รับ Claim
   - ส่ง Acknowledgement (EDI 277CA)
   - กำหนด Claim Number
   - กำหนด Expected Processing Time

6. **Enter Adjudication Queue / เข้าสู่คิวพิจารณา**
   - จัดลำดับตาม Priority
   - Clean Claims: 30 วัน
   - Pended Claims: 45 วัน

---

### 4. Claims Adjudication Flow / Flow การพิจารณาเคลม

```
┌─────────────────┐
│  Receive        │
│  Claim          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Eligibility    │
│  Verification   │
│  (Active        │
│  Coverage?)     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Active│  │Not   │
│      │  │Active│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Deny Claim
   │
   ▼
┌─────────────────┐
│  Duplicate      │
│  Claim Check    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Benefit        │
│  Verification   │
│  (Covered       │
│  Service?)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Coding Audit   │
│  (CPT/ICD       │
│  Validation,    │
│  NCCI Edits)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Pre-Auth       │
│  Verification   │
│  (if required)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Pricing /      │
│  Fee Schedule   │
│  Application    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply Member   │
│  Responsibility │
│  (Deductible,   │
│  Co-pay,        │
│  Coinsurance)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Fraud          │
│  Detection      │
│  Check          │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Clean │  │Suspect│
└──┬───┘  └──┬───┘
   │         │
   │         └──► SIU Investigation
   │
   ▼
┌─────────────────┐
│  Finalize       │
│  Adjudication   │
│  (Pay/Deny/     │
│  Pend)          │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Receive Claim / รับเคลม**
   - รับ Claim เข้าระบบ
   - กำหนด Claim Number
   - เริ่ม Processing Timer

2. **Eligibility Verification / ตรวจสอบสิทธิ**
   - ตรวจสอบว่าสมาชิก Active ณ วันที่รับบริการ
   - ตรวจสอบ Dependent Coverage
   - ตรวจสอบ COB (Coordination of Benefits)

3. **Duplicate Claim Check / ตรวจสอบเคลมซ้ำ**
   - ตรวจสอบ Same Patient + Same Date + Same Provider + Same Service
   - ตรวจสอบ Previously Adjudicated Claims
   - Flag Potential Duplicates

4. **Benefit Verification / ตรวจสอบผลประโยชน์**
   - ตรวจสอบ Covered vs Excluded Services
   - ตรวจสอบ Benefit Limits (Annual/Lifetime)
   - ตรวจสอบ Waiting Period
   - ตรวจสอบ Pre-existing Condition Exclusion

5. **Coding Audit / ตรวจสอบรหัส**
   - ตรวจสอบ ICD-10 Validity
   - ตรวจสอบ CPT/HCPCS Validity
   - ตรวจสอบ NCCI Bundling Edits
   - ตรวจสอบ Diagnosis-Procedure Compatibility

6. **Pre-Auth Verification / ตรวจสอบ Pre-Auth**
   - ตรวจสอบว่าต้อง Pre-Auth หรือไม่
   - ตรวจสอบ Auth Number Valid
   - ตรวจสอบ Service Matches Authorization

7. **Pricing / Fee Schedule Application / ใช้ตารางค่าบริการ**
   - ใช้ Fee Schedule (DRG, Fee-for-service)
   - คำนวณ Allowed Amount
   - Apply Contract Rates

8. **Apply Member Responsibility / คำนวณส่วนที่สมาชิกต้องจ่าย**
   - หัก Deductible (ส่วนที่ต้องจ่ายก่อน)
   - คำนวณ Co-pay (ส่วนร่วมจ่ายคงที่)
   - คำนวณ Coinsurance (ส่วนร่วมจ่าย %)
   - ตรวจสอบ Out-of-Pocket Maximum

9. **Fraud Detection Check / ตรวจจับการฉ้อโกง**
   - AI/ML Fraud Scoring
   - ตรวจจับ Upcoding
   - ตรวจจับ Unbundling
   - ตรวจจับ Phantom Billing
   - ตรวจจับ Pattern Anomalies

10. **Finalize Adjudication / สรุปการพิจารณา**
    - Pay: อนุมัติจ่าย
    - Deny: ปฏิเสธ (ระบุ Denial Code)
    - Pend: รอข้อมูลเพิ่ม

---

### 5. Payment & EOB Flow / Flow การชำระเงินและ EOB

```
┌─────────────────┐
│  Claim          │
│  Adjudicated    │
│  (Approved)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Payment        │
│  Amount         │
│  (Allowed -     │
│  Member Resp.)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  EOB            │
│  (Explanation   │
│  of Benefits)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Batch          │
│  Payments       │
│  (Weekly/       │
│  Bi-weekly)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Payment   │
│  to Provider    │
│  (EFT/Check +   │
│  EDI 835)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send EOB       │
│  to Member      │
│  (Mail/Portal/  │
│  Email)         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Provider       │
│  Reconciles     │
│  Payment        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Claim Adjudicated (Approved) / เคลมอนุมัติ**
   - ผ่านการพิจารณาทุกขั้นตอน
   - กำหนดจำนวนเงินที่จ่าย

2. **Calculate Payment Amount / คำนวณจำนวนเงิน**
   - Allowed Amount - Deductible - Co-pay - Coinsurance
   - = Insurance Payment
   - Member Responsibility = Deductible + Co-pay + Coinsurance

3. **Generate EOB / สร้าง EOB**
   - แสดง Service Date, Provider, Service
   - แสดง Billed Amount, Allowed Amount
   - แสดง Insurance Paid, Member Responsibility
   - แสดง Denial Reason (ถ้ามีบางรายการถูกปฏิเสธ)

4. **Batch Payments / รวมการชำระเงิน**
   - รวม Claims หลายรายการเข้าด้วยกัน
   - กำหนด Payment Cycle (Weekly/Bi-weekly)
   - สร้าง Payment Batch

5. **Send Payment to Provider / ส่งเงินให้ผู้ให้บริการ**
   - EFT (Electronic Funds Transfer)
   - Check (เช็ค)
   - ส่ง Remittance Advice (EDI 835)
   - ระบุ Claim Details ที่จ่ายในแต่ละ Batch

6. **Send EOB to Member / ส่ง EOB ให้สมาชิก**
   - ส่งทางไปรษณีย์
   - แสดงใน Member Portal
   - ส่ง Email Notification

7. **Provider Reconciles Payment / ผู้ให้บริการกระทบยอด**
   - เปรียบเทียบ EDI 835 กับ Claims Submitted
   - ระบุ Underpayment / Overpayment
   - ส่ง Dispute ถ้าไม่ตรง

---

### 6. Appeals Process Flow / Flow กระบวนการอุทธรณ์

```
┌─────────────────┐
│  Member /       │
│  Provider       │
│  Files Appeal   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify         │
│  Appeal         │
│  Timeliness     │
│  (within 180    │
│  days)          │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Timely│  │Late  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Reject Appeal
   │
   ▼
┌─────────────────┐
│  First Level    │
│  Review         │
│  (Different     │
│  Reviewer)      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Overturn│ │Uphold│
└──┬───┘  └──┬───┘
   │         │
   │         ▼
   │    ┌─────────────────┐
   │    │  Second Level   │
   │    │  Review         │
   │    │  (External      │
   │    │  Review)        │
   │    └────────┬────────┘
   │             │
   │        ┌────┴────┐
   │        │         │
   │        ▼         ▼
   │    ┌──────┐  ┌──────┐
   │    │Overturn│ │Uphold│
   │    └──┬───┘  └──┬───┘
   │       │         │
   │       │         └──► Final Decision
   │       │
   └───┬───┘
       │
       ▼
┌─────────────────┐
│  Reprocess      │
│  Claim &        │
│  Issue Payment  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Member / Provider Files Appeal / สมาชิก/ผู้ให้บริการยื่นอุทธรณ์**
   - ยื่นเป็นลายลักษณ์อักษร
   - ระบุเหตุผลที่ไม่เห็นด้วย
   - แนบเอกสารสนับสนุน (Clinical Notes, Guidelines)

2. **Verify Appeal Timeliness / ตรวจสอบระยะเวลา**
   - ต้องยื่นภายใน 180 วันจากวันที่ Denial
   - ตรวจสอบว่าครบถ้วนตามเงื่อนไข

3. **First Level Review / การทบทวนระดับที่ 1**
   - ผู้ทบทวนคนใหม่ (ไม่ใช่คนเดิม)
   - ทบทวน Clinical Documentation ใหม่
   - พิจารณา Additional Evidence
   - ใช้ Clinical Guidelines

4. **Decision / การตัดสินใจ**
   - Overturn: พลิกผล → Reprocess & Pay
   - Uphold: ยืนยันการปฏิเสธ → สามารถยื่น Second Level

5. **Second Level Review / การทบทวนระดับที่ 2**
   - External Review Organization (IRO)
   - Independent Medical Review
   - Final & Binding Decision

6. **Reprocess Claim & Issue Payment / ประมวลผลใหม่และชำระเงิน**
   - ถ้า Overturn: ประมวลผล Claim ใหม่
   - คำนวณ Payment
   - ส่งเงินให้ผู้ให้บริการ
   - ส่ง Updated EOB ให้สมาชิก

---

### 7. Provider Network Flow / Flow การจัดการเครือข่ายผู้ให้บริการ

```
┌─────────────────┐
│  Provider       │
│  Application    │
│  to Join        │
│  Network        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Credentialing  │
│  Verification   │
│  (License,      │
│  Malpractice,   │
│  Education)     │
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
│  Contract       │
│  Negotiation    │
│  (Fee Schedule, │
│  Terms)         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Execute        │
│  Provider       │
│  Agreement      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Load into      │
│  Provider       │
│  Directory      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Ongoing        │
│  Re-credential- │
│  ing (Every     │
│  2-3 Years)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Monitor        │
│  Quality &      │
│  Compliance     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Provider Application / ผู้ให้บริการสมัคร**
   - กรอกใบสมัครเข้าเครือข่าย
   - ระบุ Specialty, Location, Hours
   - ส่งเอกสารประกอบ

2. **Credentialing Verification / การตรวจสอบคุณสมบัติ**
   - ตรวจสอบ Medical License (ว.พ.)
   - ตรวจสอบ Board Certification
   - ตรวจสอบ Malpractice History
   - ตรวจสอบ Education & Training
   - ตรวจสอบ Sanctions / Disciplinary Actions

3. **Contract Negotiation / การเจรจาสัญญา**
   - เจรจา Fee Schedule
   - เจรจา Payment Terms
   - กำหนด Claims Submission Requirements
   - กำหนด Quality Metrics

4. **Execute Provider Agreement / ลงนามสัญญา**
   - ลงนามข้อตกลง
   - กำหนด Effective Date
   - กำหนด Contract Duration

5. **Load into Provider Directory / บันทึกในสารบบผู้ให้บริการ**
   - เพิ่มในระบบ Provider Directory
   - แสดงใน Member Portal
   - อัปเดต Provider Search

6. **Ongoing Re-credentialing / การตรวจสอบคุณสมบัติซ้ำ**
   - ทำทุก 2-3 ปี
   - ตรวจสอบ License ยังมีผล
   - ตรวจสอบ Malpractice Claims
   - อัปเดต Information

7. **Monitor Quality & Compliance / ติดตามคุณภาพ**
   - ติดตาม HEDIS Measures
   - ติดตาม Patient Satisfaction
   - ติดตาม Claims Pattern
   - Audit Compliance

---

## 📝 Notes / หมายเหตุ

### CPT / ICD Codes / รหัส CPT / ICD

- **ICD-10-CM**: International Classification of Diseases (Diagnosis)
- **ICD-10-PCS**: Procedure Coding System (Inpatient Procedures)
- **CPT (Current Procedural Terminology)**: AMA Procedure Codes
- **HCPCS**: Healthcare Common Procedure Coding System
- **DRG (Diagnosis Related Groups)**: สำหรับ Inpatient Payment

### EDI Standards / มาตรฐาน EDI

- **EDI 270/271**: Eligibility Inquiry/Response
- **EDI 276/277**: Claim Status Inquiry/Response
- **EDI 278**: Pre-Authorization Request/Response
- **EDI 837P/837I**: Professional/Institutional Claim Submission
- **EDI 835**: Payment/Remittance Advice
- **NCPDP**: Pharmacy Claims

### Fraud Detection / การตรวจจับการฉ้อโกง

- **Upcoding**: ลงรหัสที่มีค่าสูงกว่าที่ทำจริง
- **Unbundling**: แยก Bundled Services เพื่อเบิกแยก
- **Phantom Billing**: เบิกบริการที่ไม่ได้ทำ
- **Duplicate Billing**: เบิกซ้ำ
- **AI/ML Models**: Anomaly Detection, Pattern Recognition
- **SIU (Special Investigation Unit)**: ทีมสืบสวน

### Regulatory / กฎระเบียบ

- พ.ร.บ. ประกันสุขภาพ
- คปภ. (สำนักงานคณะกรรมการกำกับและส่งเสริมการประกอบธุรกิจประกันภัย)
- สปสช. (สำนักงานหลักประกันสุขภาพแห่งชาติ)
- HIPAA (สำหรับ US)
- Claims Processing Timelines (Clean Claim: 30 วัน)
- Appeal Rights & Processes

---

**Last Updated:** February 24, 2026
