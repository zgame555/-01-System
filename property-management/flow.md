# Property Management System Flow / Flow ระบบบริหารจัดการอสังหาริมทรัพย์

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบบริหารจัดการอสังหาริมทรัพย์ ครอบคลุมกระบวนการรับผู้เช่าใหม่ สัญญาเช่า การเก็บค่าเช่า คำขอซ่อมบำรุง การตรวจสอบทรัพย์สิน ระบบบัญชี และการจัดการห้องว่าง

> **หมายเหตุ:** ระบบต้องรองรับการจัดการทรัพย์สินหลายประเภท (คอนโด, อพาร์ทเม้นท์, บ้านเช่า, อาคารพาณิชย์) และปฏิบัติตามกฎหมายคุ้มครองผู้เช่า

---

## 🔄 Core Flows / Flow หลัก

### 1. Tenant Onboarding Flow / Flow การรับผู้เช่าใหม่

```
┌─────────────────┐
│  Prospect       │
│  Inquiry        │
│  - Walk-in      │
│  - Online       │
│  - Referral     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Property       │
│  Viewing /      │
│  Virtual Tour   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Inter-│  │Not       │
│ested │  │Interested│
└──┬───┘  └──────────┘
   │
   ▼
┌─────────────────┐
│  Application    │
│  Form           │
│  - Personal Info│
│  - Employment   │
│  - References   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Background     │
│  Check          │
│  - Credit Score │
│  - Criminal     │
│  - Rental Hist  │
│  - Income Verify│
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         └──► Notify Rejection
   ▼
┌─────────────────┐
│  Lease Offer    │
│  & Negotiation  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Sign Lease     │
│  Agreement      │
│  (E-Signature)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Collect        │
│  - Security Dep │
│  - First Month  │
│  - Key Deposit  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Move-in        │
│  Inspection &   │
│  Key Handover   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Prospect Inquiry / สอบถามข้อมูล**
   - ผู้สนใจติดต่อผ่านเว็บไซต์, โทรศัพท์ หรือ Walk-in
   - บันทึกข้อมูล Lead ในระบบ CRM
   - นัดหมายเข้าชมทรัพย์สิน

2. **Property Viewing / เข้าชมทรัพย์สิน**
   - นัดดูห้อง/บ้านจริง หรือ Virtual Tour 360°
   - แจ้งรายละเอียด (ขนาด, สิ่งอำนวยความสะดวก, ค่าเช่า)
   - ตอบคำถามผู้สนใจ

3. **Application Form / กรอกใบสมัคร**
   - ข้อมูลส่วนบุคคลและข้อมูลการงาน
   - ข้อมูลรายได้ (Income >= 3x Rent)
   - ผู้ค้ำประกัน/บุคคลอ้างอิง

4. **Background Check / ตรวจสอบประวัติ**
   - ตรวจ Credit Score (เครดิตบูโร)
   - ตรวจประวัติอาชญากรรม
   - ตรวจประวัติการเช่า (เคยถูกไล่ออกหรือไม่)
   - ยืนยันรายได้กับนายจ้าง

5. **Lease Offer / เสนอสัญญาเช่า**
   - กำหนดค่าเช่า, ระยะเวลาสัญญา
   - เจรจาเงื่อนไข (เช่น สัตว์เลี้ยง, ที่จอดรถ)
   - สร้างสัญญาเช่า Draft

6. **Sign Lease / ลงนามสัญญา**
   - ลงนามด้วย E-Signature
   - ทั้งสองฝ่ายได้รับสำเนา
   - บันทึกสัญญาในระบบ

7. **Collect Deposits / เก็บเงินค้ำประกัน**
   - เงินประกัน (Security Deposit) = 2-3 เดือน
   - ค่าเช่าเดือนแรก
   - ค่ามัดจำกุญแจ/บัตรผ่าน

8. **Move-in Inspection / ตรวจสอบก่อนเข้าอยู่**
   - ตรวจสอบสภาพห้อง/บ้าน พร้อมถ่ายรูป
   - บันทึก Condition Report (ทั้งผู้เช่าและเจ้าของ Sign)
   - มอบกุญแจ/บัตรผ่าน

---

### 2. Lease Management Flow / Flow การจัดการสัญญาเช่า

```
┌─────────────────┐
│  Lease Created  │
│  (Active)       │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────┐
│  Lease Lifecycle                │
│  ┌─────┬──────┬──────┬──────┐  │
│  │Start│Active│Renew │End   │  │
│  │     │      │      │      │  │
│  │Day 1│──────│──────│Day N │  │
│  └─────┴──────┴──────┴──────┘  │
└────────┬────────────────────────┘
         │
         ▼ (90 days before expiry)
┌─────────────────┐
│  Renewal Notice │
│  to Tenant      │
└────────┬────────┘
         │
    ┌────┴──────────┐
    │               │
    ▼               ▼
┌──────────┐  ┌──────────┐
│Renew     │  │Not Renew │
└────┬─────┘  └────┬─────┘
     │              │
     ▼              ▼
┌──────────┐  ┌──────────┐
│New Lease │  │Move-out  │
│Terms     │  │Process   │
│- New Rent│  └────┬─────┘
│- New Term│       │
└────┬─────┘       ▼
     │        ┌──────────┐
     ▼        │Final     │
┌──────────┐  │Inspection│
│Sign New  │  └────┬─────┘
│Lease     │       │
└──────────┘       ▼
              ┌──────────┐
              │Deposit   │
              │Return /  │
              │Deduct    │
              └──────────┘
```

**ขั้นตอนการทำงาน:**

1. **Lease Active / สัญญาเริ่มมีผล**
   - ติดตามวันเริ่มต้น-สิ้นสุดสัญญา
   - ตั้ง Auto-reminder สำหรับเหตุการณ์สำคัญ
   - จัดเก็บเอกสารสัญญาดิจิทัล

2. **Renewal Notice / แจ้งเตือนต่อสัญญา**
   - แจ้ง 90 วันก่อนสัญญาหมด
   - เสนอเงื่อนไขใหม่ (อาจปรับค่าเช่า)
   - ให้เวลาตัดสินใจ 30 วัน

3. **Renew / ต่อสัญญา**
   - ร่างสัญญาใหม่ (เงื่อนไขอาจเปลี่ยน)
   - ลงนามสัญญาใหม่
   - อัปเดตค่าเช่าในระบบ

4. **Not Renew / ไม่ต่อสัญญา**
   - เริ่มกระบวนการ Move-out
   - นัด Final Inspection
   - คำนวณเงินคืน/เงินที่ต้องหัก

5. **Final Inspection / ตรวจสอบสภาพก่อนออก**
   - เปรียบเทียบกับ Move-in Condition Report
   - ถ่ายรูปและบันทึกความเสียหาย
   - ประเมินค่าซ่อม (ถ้ามี)

6. **Deposit Return / คืนเงินประกัน**
   - หักค่าซ่อมแซม/ค่าทำความสะอาด
   - หักค่าเช่าค้าง/ค่าสาธารณูปโภคค้าง
   - คืนส่วนที่เหลือภายใน 30 วัน

---

### 3. Rent Collection Flow / Flow การเก็บค่าเช่า

```
┌─────────────────┐
│  Monthly Billing│
│  Cycle Start    │
│  (1st of Month) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Invoice        │
│  - Rent         │
│  - Utilities    │
│  - Common Fee   │
│  - Parking      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Invoice   │
│  to Tenant      │
│  (Email/App)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Tenant Pays    │
│  - Auto-debit   │
│  - Bank Transfer│
│  - QR Code      │
│  - Cash/Cheque  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Paid  │  │Overdue   │
│On    │  │(Due +5d) │
│Time  │  └────┬─────┘
└──┬───┘       │
   │           ▼
   │     ┌──────────┐
   │     │Late Fee  │
   │     │Applied   │
   │     └────┬─────┘
   │          │
   │          ▼
   │     ┌──────────┐
   │     │Reminder  │
   │     │Sequence  │
   │     │Day 5/15/ │
   │     │30        │
   │     └────┬─────┘
   │          │
   │     ┌────┴────┐
   │     │         │
   │     ▼         ▼
   │  ┌──────┐ ┌──────────┐
   │  │Paid  │ │30+ Days  │
   │  └──┬───┘ └────┬─────┘
   │     │          │
   │     │          ▼
   │     │    ┌──────────┐
   │     │    │Legal     │
   │     │    │Notice /  │
   │     │    │Eviction  │
   │     │    └──────────┘
   │     │
   └─────┘
         │
         ▼
┌─────────────────┐
│  Issue Receipt  │
│  & Record       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Monthly Billing / รอบเรียกเก็บรายเดือน**
   - ระบบสร้าง Invoice อัตโนมัติวันที่ 1 ของเดือน
   - รวมค่าเช่า, ค่าน้ำ/ไฟ, ค่าส่วนกลาง, ค่าที่จอดรถ
   - หักส่วนลด (ถ้ามี)

2. **Send Invoice / ส่งใบแจ้งหนี้**
   - ส่งทาง Email, App, หรือจดหมาย
   - แนบ QR Code สำหรับชำระ
   - กำหนดวันครบกำหนด (เช่น วันที่ 5)

3. **Tenant Pays / ผู้เช่าชำระ**
   - Auto-debit จากบัญชี (ถ้าตั้งไว้)
   - โอนเงินผ่านธนาคาร
   - ชำระผ่าน QR Code / PromptPay
   - ชำระเงินสดหรือเช็ค (กรณี Walk-in)

4. **Late Fee / ค่าปรับล่าช้า**
   - เก็บค่าปรับตามอัตราที่กำหนดในสัญญา
   - แจ้งเตือนอัตโนมัติ (วันที่ 5, 15, 30)
   - บันทึกประวัติการจ่ายช้า

5. **Escalation / ดำเนินการทางกฎหมาย**
   - ค้าง 30+ วัน: ส่งหนังสือเตือนทางกฎหมาย
   - ค้าง 60+ วัน: เริ่มกระบวนการบอกเลิกสัญญา
   - ดำเนินการตามกฎหมายคุ้มครองผู้เช่า

6. **Issue Receipt / ออกใบเสร็จ**
   - ออกใบเสร็จรับเงินอัตโนมัติ
   - บันทึกในระบบบัญชี
   - อัปเดตยอดคงค้าง

---

### 4. Maintenance Request Flow / Flow คำขอซ่อมบำรุง

```
┌─────────────────┐
│  Tenant Submits │
│  Request        │
│  - Description  │
│  - Photo/Video  │
│  - Priority     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auto-Classify  │
│  - Plumbing     │
│  - Electrical   │
│  - HVAC         │
│  - Structural   │
│  - Appliance    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assess         │
│  Priority       │
│  - Emergency    │
│  - High         │
│  - Medium       │
│  - Low          │
└────────┬────────┘
         │
    ┌────┴──────────┐
    │               │
    ▼               ▼
┌──────────┐  ┌──────────┐
│Emergency │  │Normal    │
│(4 hrs)   │  │(48-72hrs)│
└────┬─────┘  └────┬─────┘
     │              │
     └──────────────┘
              │
              ▼
┌─────────────────┐
│  Assign         │
│  Technician /   │
│  Vendor         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Schedule Visit │
│  & Notify Tenant│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Perform Repair │
│  & Document     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Tenant Confirms│
│  Completion     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Satis-│  │Not       │
│fied  │  │Satisfied │
└──┬───┘  └────┬─────┘
   │           └──► Reopen & Reassign
   ▼
┌─────────────────┐
│  Close Request  │
│  & Log Cost     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Submit Request / ส่งคำขอซ่อม**
   - ผู้เช่าส่งคำขอผ่าน App/Web Portal
   - อธิบายปัญหาพร้อมแนบรูป/วิดีโอ
   - ระบุระดับความเร่งด่วน

2. **Auto-Classify / จำแนกประเภทอัตโนมัติ**
   - AI จัดหมวดหมู่ (ประปา, ไฟฟ้า, แอร์, โครงสร้าง)
   - จับคู่กับช่างที่เหมาะสม
   - แจ้ง Property Manager

3. **Assess Priority / ประเมินความเร่งด่วน**
   - Emergency: ท่อแตก, ไฟฟ้าช็อต, ไม่มีน้ำ (4 ชม.)
   - High: แอร์เสีย, น้ำรั่ว (24 ชม.)
   - Medium: เครื่องซักผ้าเสีย (48-72 ชม.)
   - Low: ทาสีใหม่, เปลี่ยนหลอดไฟ (1 สัปดาห์)

4. **Assign Technician / มอบหมายช่าง**
   - จัดสรรช่างภายในหรือ Vendor ภายนอก
   - พิจารณาตาม Skill, Availability, Location
   - แจ้ง Estimated Cost (ถ้าผู้เช่ารับผิดชอบ)

5. **Schedule & Repair / นัดหมายและซ่อม**
   - นัดเวลาที่ผู้เช่าสะดวก
   - ช่างเข้าดำเนินการ
   - ถ่ายรูป Before/After

6. **Confirm & Close / ยืนยันและปิดงาน**
   - ผู้เช่ายืนยันว่าซ่อมเรียบร้อย
   - ถ้าไม่พอใจ: เปิดงานใหม่
   - บันทึกค่าใช้จ่ายและประวัติ

---

### 5. Inspection Flow / Flow การตรวจสอบทรัพย์สิน

```
┌─────────────────┐
│  Schedule       │
│  Inspection     │
│  - Move-in      │
│  - Periodic     │
│  - Move-out     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify Tenant  │
│  (24-48 hrs     │
│   advance)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Conduct        │
│  Inspection     │
│  - Room by Room │
│  - Photo/Video  │
│  - Checklist    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Report         │
│  - Condition    │
│  - Issues Found │
│  - Actions Req  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│All   │  │Issues    │
│Good  │  │Found     │
└──┬───┘  └────┬─────┘
   │           │
   │           ▼
   │     ┌──────────┐
   │     │Create    │
   │     │Maintenanc│
   │     │Requests  │
   │     └────┬─────┘
   │          │
   └──────────┘
         │
         ▼
┌─────────────────┐
│  Both Parties   │
│  Sign Report    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Schedule Inspection / นัดตรวจสอบ**
   - Move-in: ก่อนผู้เช่าเข้าอยู่
   - Periodic: ทุก 6-12 เดือน
   - Move-out: เมื่อผู้เช่าออก

2. **Notify Tenant / แจ้งผู้เช่า**
   - แจ้งล่วงหน้าอย่างน้อย 24-48 ชั่วโมง (ตามกฎหมาย)
   - ระบุวันเวลาและจุดประสงค์
   - ขอนัดเวลาที่ผู้เช่าสะดวก

3. **Conduct Inspection / ดำเนินการตรวจสอบ**
   - ตรวจทีละห้อง (ห้องนอน, ห้องน้ำ, ครัว, ...)
   - ถ่ายรูป/วิดีโอทุกจุด
   - ใช้ Checklist มาตรฐาน

4. **Generate Report / สร้างรายงาน**
   - สรุปสภาพทรัพย์สิน
   - ระบุปัญหาที่พบ
   - เสนอแนวทางแก้ไข

5. **Create Maintenance Requests / สร้างคำขอซ่อม**
   - ถ้าพบปัญหา: สร้าง Work Order อัตโนมัติ
   - กำหนดว่าใครรับผิดชอบ (เจ้าของ/ผู้เช่า)

6. **Sign Report / ลงนามรายงาน**
   - ทั้งสองฝ่ายลงนามยืนยัน
   - เก็บเป็นหลักฐานทางกฎหมาย
   - เก็บใน Digital Archive

---

### 6. Accounting Flow / Flow ระบบบัญชี

```
┌─────────────────┐
│  Income         │
│  - Rent         │
│  - Deposits     │
│  - Late Fees    │
│  - Other        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Expenses       │
│  - Maintenance  │
│  - Insurance    │
│  - Property Tax │
│  - Utilities    │
│  - Management   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Reconcile      │
│  Bank Accounts  │
│  (Auto/Manual)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Reports        │
│  - P&L          │
│  - Cash Flow    │
│  - Balance      │
│  - Tax Report   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Owner          │
│  Statements &   │
│  Distributions  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Income Tracking / ติดตามรายรับ**
   - บันทึกค่าเช่า, เงินประกัน, ค่าปรับ
   - จัดหมวดหมู่รายรับอัตโนมัติ
   - ตรวจสอบกับ Invoice ที่ออก

2. **Expense Tracking / ติดตามรายจ่าย**
   - บันทึกค่าซ่อมบำรุง, ประกัน, ภาษีที่ดิน
   - จัดเก็บใบเสร็จ/ใบแจ้งหนี้ดิจิทัล
   - อนุมัติค่าใช้จ่ายตาม Threshold

3. **Bank Reconciliation / กระทบยอดธนาคาร**
   - เชื่อมต่อ Bank Feed อัตโนมัติ
   - จับคู่ธุรกรรมกับ Invoice/Bill
   - รายการที่จับคู่ไม่ได้ต้อง Manual Review

4. **Generate Reports / สร้างรายงาน**
   - P&L Statement (กำไร-ขาดทุน)
   - Cash Flow Statement
   - Balance Sheet
   - Tax Report (สำหรับยื่นภาษี)

5. **Owner Distribution / จ่ายเงินเจ้าของ**
   - คำนวณรายได้สุทธิหลังหักค่าใช้จ่าย
   - หักค่าจัดการ (Management Fee)
   - โอนเงินให้เจ้าของรายเดือน
   - ส่ง Statement ให้เจ้าของ

---

### 7. Vacancy Management Flow / Flow การจัดการห้องว่าง

```
┌─────────────────┐
│  Unit Becomes   │
│  Vacant         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Turnover       │
│  Process        │
│  - Clean        │
│  - Repair       │
│  - Repaint      │
│  - Upgrade      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Professional   │
│  Photography    │
│  & Description  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Publish        │
│  Listing        │
│  - Website      │
│  - Portals      │
│  - Social Media │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Manage         │
│  Inquiries &    │
│  Showings       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  New Tenant     │
│  Onboarding     │
│  (Flow #1)      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Unit Becomes Vacant / ห้องว่าง**
   - ผู้เช่าย้ายออก + Final Inspection เสร็จ
   - ประเมินงานที่ต้องทำก่อนปล่อยเช่าใหม่
   - ตั้งเป้า Turnover Time (เช่น 7-14 วัน)

2. **Turnover Process / กระบวนการเตรียมห้อง**
   - ทำความสะอาดมืออาชีพ (Deep Clean)
   - ซ่อมแซมตามรายงาน Inspection
   - ทาสีใหม่ / เปลี่ยนพื้น (ถ้าจำเป็น)
   - อัปเกรดอุปกรณ์ (ถ้าต้องการเพิ่มค่าเช่า)

3. **Photography / ถ่ายรูป**
   - ถ่ายรูปมืออาชีพ (HDR, Wide Angle)
   - ถ่ายวิดีโอ Virtual Tour
   - เขียน Description ดึงดูดใจ

4. **Publish Listing / ประกาศ**
   - เว็บไซต์ของบริษัท
   - Property Portals (DDProperty, Hipflat, ...)
   - Social Media (Facebook, LINE OA)
   - ป้ายโฆษณาหน้าตึก

5. **Manage Inquiries / จัดการสอบถาม**
   - ตอบคำถามผ่านหลายช่องทาง
   - นัดเข้าชมห้อง
   - ติดตาม Lead จนปิดการเช่า

---

## 📝 Notes / หมายเหตุ

### Error Handling / การจัดการข้อผิดพลาด

- ทุก Flow ต้องมี Error Handling ครบถ้วน
- Payment Failed: Retry อัตโนมัติและแจ้งผู้เช่า
- E-Signature Failed: Fallback เป็นลงนามด้วยมือ
- Maintenance Emergency: ส่ง Alert ไปหลายช่องทางพร้อมกัน

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- ใช้ Cache สำหรับ Property Listings (เปลี่ยนไม่บ่อย)
- ใช้ Queue สำหรับ Invoice Generation จำนวนมาก
- ใช้ Background Job สำหรับ Reminder/Notification
- ใช้ CDN สำหรับรูปภาพทรัพย์สิน
- Optimize Search สำหรับ Vacancy Listings

### Security Considerations / ข้อควรพิจารณาด้านความปลอดภัย

- ปฏิบัติตาม PDPA สำหรับข้อมูลผู้เช่า
- Encrypt ข้อมูลการเงิน (รายได้, Credit Score)
- E-Signature ต้อง Legally Binding
- ควบคุมสิทธิ์: Owner, Manager, Tenant, Maintenance Staff
- Audit Trail ทุกธุรกรรมการเงินและการแก้ไขสัญญา

### Integration Points / จุดเชื่อมต่อกับระบบอื่น

- ระบบ Payment Gateway สำหรับเก็บค่าเช่า
- ระบบ Accounting (QuickBooks, Xero)
- Property Listing Portals (DDProperty, Hipflat)
- ระบบ Credit Bureau สำหรับตรวจ Credit Score
- ระบบ Smart Lock/Access Control สำหรับกุญแจดิจิทัล
- ระบบ IoT Sensors (น้ำรั่ว, ไฟไหม้)

---

**Last Updated:** February 24, 2026
