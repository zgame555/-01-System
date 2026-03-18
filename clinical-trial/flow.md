# Clinical Trial System Flow / Flow ระบบการวิจัยทางคลินิก

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบจัดการการวิจัยทางคลินิก (CTMS) ครอบคลุมตั้งแต่การออกแบบ Protocol การคัดเลือกสถานที่วิจัย การเก็บข้อมูล ไปจนถึงการรายงานต่อหน่วยงานกำกับดูแล

---

## 🔄 Core Flows / Flow หลัก

### 1. Protocol Design Flow / Flow การออกแบบ Protocol

```
┌─────────────────┐
│  Sponsor        │
│  Initiates      │
│  Study          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define Study   │
│  Objectives     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Design Study   │
│  Protocol       │
│  - Phase (I-IV) │
│  - Endpoints    │
│  - Sample Size  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define         │
│  Inclusion/     │
│  Exclusion      │
│  Criteria       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create         │
│  Statistical    │
│  Analysis Plan  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  IRB/Ethics     │
│  Committee      │
│  Review         │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Approve│ │Revise│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Modify Protocol
   │
   ▼
┌─────────────────┐
│  Protocol       │
│  Finalized      │
│  & Registered   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Sponsor Initiates Study / ผู้สนับสนุนเริ่มการศึกษา**
   - กำหนด Therapeutic Area
   - กำหนด Drug/Device ที่จะทดสอบ
   - กำหนดงบประมาณเบื้องต้น

2. **Define Study Objectives / กำหนดวัตถุประสงค์**
   - Primary Endpoint
   - Secondary Endpoints
   - Safety Endpoints

3. **Design Study Protocol / ออกแบบ Protocol**
   - กำหนด Phase (I, II, III, IV)
   - ออกแบบ Randomization
   - กำหนด Blinding (Single/Double)
   - กำหนด Sample Size Calculation
   - กำหนด Visit Schedule

4. **Define Inclusion/Exclusion Criteria / กำหนดเกณฑ์คัดเลือก**
   - Inclusion: อายุ, โรค, ค่าแล็บ
   - Exclusion: ยาที่ห้ามใช้ร่วม, โรคร่วม
   - กำหนด Washout Period

5. **Create Statistical Analysis Plan / สร้างแผนวิเคราะห์สถิติ**
   - กำหนด Primary Analysis
   - กำหนด Interim Analysis
   - กำหนด Subgroup Analysis

6. **IRB/Ethics Committee Review / คณะกรรมการจริยธรรมทบทวน**
   - ส่ง Protocol + ICF (Informed Consent Form)
   - คณะกรรมการพิจารณา
   - แก้ไขตามข้อเสนอแนะ

7. **Protocol Finalized & Registered / Protocol ขั้นสุดท้าย**
   - ลงทะเบียนใน ClinicalTrials.gov
   - ได้ NCT Number
   - เผยแพร่ Protocol

---

### 2. Site Selection Flow / Flow การคัดเลือกสถานที่วิจัย

```
┌─────────────────┐
│  Identify       │
│  Potential      │
│  Sites          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Feasibility    │
│  Assessment     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Site Visit     │
│  (Qualification)│
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Qualify│ │Reject│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Notify Site
   │
   ▼
┌─────────────────┐
│  Contract       │
│  Negotiation    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Budget         │
│  Agreement      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Site           │
│  Initiation     │
│  Visit (SIV)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Site           │
│  Activated      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Identify Potential Sites / ระบุสถานที่วิจัยที่มีศักยภาพ**
   - ค้นหาจากฐานข้อมูล Investigator
   - ตรวจสอบ Therapeutic Expertise
   - ตรวจสอบ Patient Population

2. **Feasibility Assessment / ประเมินความเป็นไปได้**
   - ส่ง Feasibility Questionnaire
   - ประเมิน Patient Enrollment Potential
   - ประเมิน Infrastructure (Lab, Equipment)
   - ประเมิน Staff Availability

3. **Site Visit (Qualification) / เยี่ยมชมสถานที่**
   - ตรวจสอบ Facility
   - พบ Principal Investigator (PI)
   - ตรวจสอบ IRB Status
   - ประเมิน Regulatory Compliance

4. **Contract Negotiation / เจรจาสัญญา**
   - Clinical Trial Agreement (CTA)
   - Confidentiality Agreement
   - กำหนด Responsibilities

5. **Budget Agreement / ตกลงงบประมาณ**
   - Per-Patient Payment
   - Start-up Fees
   - Lab/Procedure Costs
   - Overhead Costs

6. **Site Initiation Visit (SIV) / การเยี่ยมเปิดสถานที่วิจัย**
   - อบรม Study Protocol
   - อบรม eCRF/EDC System
   - ตรวจสอบ Drug/Device Supply
   - ตรวจสอบ Regulatory Documents

7. **Site Activated / เปิดใช้งานสถานที่วิจัย**
   - อัปเดต Status = Active
   - เปิด Enrollment
   - เริ่ม Patient Screening

---

### 3. Patient Enrollment Flow / Flow การคัดเลือกผู้เข้าร่วมวิจัย

```
┌─────────────────┐
│  Identify       │
│  Potential      │
│  Subjects       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Pre-screening  │
│  Assessment     │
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
   │         └──► Record Screen Failure
   │
   ▼
┌─────────────────┐
│  Informed       │
│  Consent        │
│  Process        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Consent│ │Decline│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Record Refusal
   │
   ▼
┌─────────────────┐
│  Screening      │
│  Assessments    │
│  (Lab, ECG,     │
│   Physical)     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Screen Failure
   │
   ▼
┌─────────────────┐
│  Randomization  │
│  & Enrollment   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign         │
│  Treatment      │
│  Group          │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Identify Potential Subjects / ระบุผู้เข้าร่วมที่มีศักยภาพ**
   - ค้นหาจาก EMR/Patient Database
   - Referral จากแพทย์อื่น
   - การโฆษณาและ Outreach

2. **Pre-screening Assessment / การคัดกรองเบื้องต้น**
   - ตรวจสอบ Inclusion Criteria
   - ตรวจสอบ Exclusion Criteria
   - ตรวจสอบประวัติการรักษา

3. **Informed Consent Process / กระบวนการยินยอม**
   - อธิบาย Study ให้ผู้เข้าร่วม
   - ให้เวลาตัดสินใจ
   - ลงนาม Informed Consent Form
   - มอบสำเนาให้ผู้เข้าร่วม

4. **Screening Assessments / การตรวจคัดกรอง**
   - ตรวจร่างกาย
   - ตรวจเลือด/Lab
   - ตรวจ ECG (ถ้าจำเป็น)
   - ตรวจ Imaging (ถ้าจำเป็น)

5. **Randomization & Enrollment / สุ่มและลงทะเบียน**
   - ใช้ IWRS/IXRS System
   - สุ่มเข้า Treatment/Control Group
   - สร้าง Subject ID
   - บันทึกใน Enrollment Log

6. **Assign Treatment Group / มอบหมายกลุ่มการรักษา**
   - Active Drug / Placebo / Comparator
   - กำหนด Dosing Schedule
   - จัดเตรียม Drug Kit

---

### 4. Data Collection (eCRF) Flow / Flow การเก็บข้อมูล (eCRF)

```
┌─────────────────┐
│  Patient Visit  │
│  Occurs         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Perform        │
│  Assessments    │
│  per Protocol   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Enter Data     │
│  into eCRF      │
│  (EDC System)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auto           │
│  Validation     │
│  (Edit Checks)  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Query │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Resolve Data Query
   │
   ▼
┌─────────────────┐
│  Source Data     │
│  Verification   │
│  (SDV)          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Medical        │
│  Coding         │
│  (MedDRA/WHODrug)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Data Lock      │
│  (Database Lock)│
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Patient Visit Occurs / ผู้เข้าร่วมมาตรวจตามนัด**
   - ตรวจสอบ Visit Window
   - บันทึก Visit Date
   - ตรวจสอบ Protocol Compliance

2. **Perform Assessments per Protocol / ทำการประเมินตาม Protocol**
   - ตรวจร่างกาย
   - เก็บ Lab Samples
   - ประเมิน Efficacy Endpoints
   - ประเมิน Safety

3. **Enter Data into eCRF / กรอกข้อมูลใน eCRF**
   - กรอกข้อมูลใน EDC System (เช่น Medidata, Oracle Clinical)
   - กรอกตาม CRF Design
   - ใช้ Drop-down, Date Picker สำหรับ Standardization

4. **Auto Validation (Edit Checks) / ตรวจสอบอัตโนมัติ**
   - Range Checks (ค่าแล็บอยู่ในช่วง)
   - Consistency Checks (ข้อมูลสอดคล้องกัน)
   - Missing Data Checks

5. **Source Data Verification (SDV) / ตรวจสอบข้อมูลต้นฉบับ**
   - Monitor เทียบ eCRF กับ Source Documents
   - ตรวจสอบ 100% Critical Data
   - ตรวจสอบ Sample ของ Non-critical Data

6. **Medical Coding / การ Code ทางการแพทย์**
   - ใช้ MedDRA สำหรับ Adverse Events
   - ใช้ WHODrug สำหรับ Medications
   - ตรวจสอบ Auto-coded Results

7. **Data Lock / ล็อคฐานข้อมูล**
   - Clean All Queries
   - Perform Final QC
   - Lock Database สำหรับ Analysis

---

### 5. Adverse Event Flow / Flow เหตุการณ์ไม่พึงประสงค์

```
┌─────────────────┐
│  AE Detected    │
│  by             │
│  Investigator   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assess         │
│  Severity       │
│  (Mild/Moderate │
│  /Severe)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assess         │
│  Seriousness    │
│  (SAE Criteria) │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│SAE   │  │Non-  │
│      │  │Serious│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Record in eCRF
   │
   ▼
┌─────────────────┐
│  Report SAE     │
│  within 24hrs   │
│  to Sponsor     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assess         │
│  Causality      │
│  (Related/      │
│  Unrelated)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  SUSAR          │
│  Reporting      │
│  to Authority   │
│  (if applicable)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Follow-up      │
│  until          │
│  Resolution     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **AE Detected / ตรวจพบเหตุการณ์ไม่พึงประสงค์**
   - ผู้วิจัยตรวจพบ AE
   - ผู้เข้าร่วมรายงานอาการ
   - พบจากผล Lab

2. **Assess Severity / ประเมินความรุนแรง**
   - Mild: ไม่กระทบชีวิตประจำวัน
   - Moderate: กระทบบางส่วน
   - Severe: ไม่สามารถทำกิจกรรมได้

3. **Assess Seriousness / ประเมินความร้ายแรง (SAE)**
   - เสียชีวิต
   - เป็นอันตรายถึงชีวิต
   - ต้องเข้ารักษาในโรงพยาบาล
   - ทุพพลภาพถาวร

4. **Report SAE within 24hrs / รายงาน SAE ภายใน 24 ชม.**
   - กรอก SAE Form
   - ส่งให้ Sponsor/CRO
   - แจ้ง IRB/Ethics Committee

5. **Assess Causality / ประเมินความสัมพันธ์กับยา**
   - Related / Possibly Related / Unlikely / Unrelated
   - ใช้ WHO-UMC Causality Assessment

6. **SUSAR Reporting / รายงาน SUSAR** (ถ้าเข้าเกณฑ์)
   - Suspected Unexpected Serious Adverse Reaction
   - รายงานไปยัง Regulatory Authority (อย. / FDA / EMA)
   - รายงานภายใน 7 วัน (Fatal) หรือ 15 วัน (Non-fatal)

7. **Follow-up until Resolution / ติดตามจนหายดี**
   - ติดตามอาการเป็นระยะ
   - บันทึก Outcome
   - อัปเดต Follow-up Report

---

### 6. Monitoring Flow / Flow การกำกับดูแลการวิจัย

```
┌─────────────────┐
│  Create         │
│  Monitoring     │
│  Plan           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Schedule       │
│  Monitoring     │
│  Visit          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  On-site /      │
│  Remote         │
│  Monitoring     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Source Data     │
│  Verification   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review         │
│  Regulatory     │
│  Documents      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Monitoring     │
│  Report         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Issue &        │
│  Resolve        │
│  Action Items   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Site Close-out │
│  Visit (COV)    │
│  (End of Study) │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Monitoring Plan / สร้างแผนกำกับดูแล**
   - กำหนดความถี่ในการ Monitor
   - กำหนด Risk-based Monitoring Strategy
   - กำหนด SDV Percentage

2. **Schedule Monitoring Visit / นัดหมาย Monitoring Visit**
   - On-site Visit ทุก 4-8 สัปดาห์
   - Remote Monitoring ระหว่าง Visit
   - Triggered Visit สำหรับปัญหาเร่งด่วน

3. **On-site / Remote Monitoring / กำกับดูแลที่สถานที่/ทางไกล**
   - ตรวจสอบ Enrollment Progress
   - ตรวจสอบ Protocol Compliance
   - ตรวจสอบ Drug Accountability

4. **Source Data Verification / ตรวจสอบข้อมูลต้นฉบับ**
   - เทียบ eCRF กับ Source Documents
   - ตรวจสอบ Informed Consent
   - ตรวจสอบ SAE Reporting

5. **Review Regulatory Documents / ทบทวนเอกสารกำกับดูแล**
   - ตรวจสอบ Essential Documents
   - ตรวจสอบ IRB Approvals
   - ตรวจสอบ Staff Training Records

6. **Generate Monitoring Report / สร้างรายงาน Monitoring**
   - สรุปผลการ Monitoring
   - บันทึก Findings & Deviations
   - กำหนด Action Items

7. **Issue & Resolve Action Items / ออกและแก้ไข Action Items**
   - ส่ง Follow-up Letter
   - ติดตาม CAPA (Corrective & Preventive Action)
   - ตรวจสอบ Resolution

8. **Site Close-out Visit / เยี่ยมปิดสถานที่วิจัย**
   - ตรวจสอบเอกสารสุดท้าย
   - เก็บคืน Study Drug
   - จัดเก็บ Records ตามกฎหมาย

---

### 7. Reporting Flow / Flow การรายงานผลการวิจัย

```
┌─────────────────┐
│  Database       │
│  Lock           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Statistical    │
│  Analysis       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Tables,        │
│  Listings,      │
│  Figures (TLF)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Write          │
│  Clinical Study │
│  Report (CSR)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  QC & Medical   │
│  Review         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Publication    │
│  in Journal     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update         │
│  Trial Registry │
│  Results        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Database Lock / ล็อคฐานข้อมูล**
   - ตรวจสอบ Clean Data
   - ทำ Soft Lock → Hard Lock
   - บันทึก Lock Date

2. **Statistical Analysis / การวิเคราะห์สถิติ**
   - วิเคราะห์ตาม SAP
   - Efficacy Analysis (Primary/Secondary)
   - Safety Analysis

3. **Generate TLF / สร้างตาราง/กราฟ**
   - Tables: Demographics, Efficacy, Safety
   - Listings: AE Listings, Lab Listings
   - Figures: Kaplan-Meier, Forest Plot

4. **Write Clinical Study Report / เขียน CSR**
   - ตาม ICH E3 Guideline
   - สรุป Study Results
   - สรุป Safety Profile

5. **QC & Medical Review / ตรวจสอบคุณภาพ**
   - QC ตัวเลขใน CSR
   - Medical Writer Review
   - Sponsor Review

6. **Publication in Journal / ตีพิมพ์ในวารสาร**
   - เตรียม Manuscript
   - Submit to Peer-reviewed Journal
   - Address Reviewer Comments

7. **Update Trial Registry Results / อัปเดตผลใน Registry**
   - อัปเดตผลใน ClinicalTrials.gov
   - รายงานผลภายใน 12 เดือนหลังจบ Study

---

### 8. Regulatory Submission Flow / Flow การส่งเอกสารต่อหน่วยงานกำกับดูแล

```
┌─────────────────┐
│  Prepare        │
│  Submission     │
│  Package        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Compile        │
│  eCTD           │
│  (Module 1-5)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Quality        │
│  Check          │
│  Submission     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Submit to      │
│  Regulatory     │
│  Authority      │
│  (FDA/EMA/อย.)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Authority      │
│  Review         │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Approve│ │Query │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Respond to Query
   │
   ▼
┌─────────────────┐
│  Approval       │
│  Granted        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Prepare Submission Package / เตรียมชุดเอกสาร**
   - รวบรวม CSR
   - รวบรวม Nonclinical Data
   - รวบรวม CMC Data (Chemistry, Manufacturing, Controls)

2. **Compile eCTD / จัดทำ eCTD**
   - Module 1: Regional Administrative
   - Module 2: Summaries
   - Module 3: Quality (CMC)
   - Module 4: Nonclinical
   - Module 5: Clinical

3. **Quality Check Submission / ตรวจสอบคุณภาพ**
   - ตรวจสอบ eCTD Validation
   - ตรวจสอบ Cross-references
   - ตรวจสอบ PDF Bookmarks

4. **Submit to Regulatory Authority / ส่งไปหน่วยงาน**
   - ส่งผ่าน Electronic Gateway
   - บันทึก Submission Date
   - รับ Acknowledgment

5. **Authority Review / หน่วยงานทบทวน**
   - Review Timeline (FDA: 10 months, EMA: 210 days)
   - Advisory Committee Meeting (ถ้ามี)
   - Respond to Questions

6. **Approval Granted / ได้รับอนุมัติ**
   - รับ Marketing Authorization
   - กำหนด Labeling
   - เริ่ม Post-marketing Surveillance

---

## 📝 Notes / หมายเหตุ

### Compliance & Regulations / กฎระเบียบที่เกี่ยวข้อง

- **ICH-GCP (E6)**: หลักเกณฑ์วิธีปฏิบัติทางคลินิกที่ดี
- **21 CFR Part 11**: Electronic Records & Signatures
- **GDPR**: การปกป้องข้อมูลส่วนบุคคล (สำหรับ EU)
- **PDPA**: พ.ร.บ. คุ้มครองข้อมูลส่วนบุคคล (สำหรับไทย)
- **ICH E3**: Structure of Clinical Study Report

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- ใช้ Risk-based Monitoring ลดต้นทุน
- ใช้ Centralized Monitoring สำหรับ Data Trends
- ใช้ eSource เพื่อลด Data Entry Errors
- ใช้ Adaptive Trial Design สำหรับ Efficiency

### Security Considerations / ข้อควรพิจารณาด้านความปลอดภัย

- เข้ารหัส Patient Data (AES-256)
- ใช้ Audit Trail ที่ไม่สามารถแก้ไขได้
- De-identify ข้อมูลสำหรับ Data Sharing
- Role-based Access Control
- ใช้ Electronic Signature ที่เป็น 21 CFR Part 11 Compliant

### Data Quality / คุณภาพข้อมูล

- ออกแบบ eCRF ให้มี Edit Checks ครบถ้วน
- ทำ UAT (User Acceptance Testing) ก่อนใช้งาน
- กำหนด Data Management Plan
- ทำ Medical Coding Review เป็นระยะ

---

**Last Updated:** February 24, 2026
