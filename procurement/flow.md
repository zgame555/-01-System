# Procurement System Flow / Flow ระบบจัดซื้อจัดจ้าง

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบจัดซื้อจัดจ้าง (Procurement) ครอบคลุมกระบวนการสำคัญต่างๆ ตั้งแต่การขอซื้อ, การขอใบเสนอราคา, การคัดเลือกผู้ขาย, การออกใบสั่งซื้อ, การรับสินค้า, การจับคู่ใบแจ้งหนี้, การประเมินผู้ขาย และการจัดการสัญญา

---

## 🔄 Core Flows / Flow หลัก

### 1. Purchase Requisition Flow / Flow การขอซื้อ

```
┌─────────────────┐
│  Create          │
│  Requisition     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Specify Items   │
│  & Quantities    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Budget Check    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Within│  │Over  │
│Budget│  │Budget│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Budget Approval Required
   │
   ▼
┌─────────────────┐
│  Manager         │
│  Approval        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Approve│  │Reject│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Return to Requester
   │
   ▼
┌─────────────────┐
│  Convert to      │
│  RFQ / PO        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Requisition / สร้างใบขอซื้อ**
   - ผู้ขอสร้าง PR ในระบบ
   - ระบุเหตุผลความจำเป็น
   - เลือก Cost center / Department
   - กำหนด Urgency (Normal/Urgent/Critical)

2. **Specify Items / ระบุรายการ**
   - เลือกจาก Product catalog หรือเพิ่มรายการใหม่
   - ระบุ Quantity, Unit, Specifications
   - กำหนด Delivery date ที่ต้องการ
   - แนบเอกสารประกอบ (ถ้ามี)

3. **Budget Check / ตรวจสอบงบประมาณ**
   - ตรวจสอบงบประมาณคงเหลือ
   - เปรียบเทียบราคาประมาณกับงบ
   - ตรวจสอบ Spending limits ของ Department

4. **Manager Approval / ผู้จัดการอนุมัติ**
   - ส่งไปยังผู้อนุมัติตามวงเงิน
   - ผู้อนุมัติตรวจสอบความจำเป็น
   - อนุมัติ / ปฏิเสธ พร้อมเหตุผล

5. **Convert to RFQ / PO / แปลงเป็น RFQ หรือ PO**
   - รายการที่ต้องเปรียบเทียบราคา → RFQ
   - รายการที่มีผู้ขายประจำ → PO โดยตรง

---

### 2. Request for Quotation (RFQ) Flow / Flow การขอใบเสนอราคา

```
┌─────────────────┐
│  Create RFQ      │
│  from PR         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define          │
│  Requirements    │
│  & Criteria      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select          │
│  Vendors to      │
│  Invite          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send RFQ        │
│  to Vendors      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Vendor          │
│  Response        │
│  Collection      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Quotation       │
│  Comparison      │
│  (Price/Quality) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Shortlist &     │
│  Negotiate       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create RFQ / สร้างใบขอเสนอราคา**
   - สร้างจาก PR ที่ได้รับอนุมัติ
   - กำหนด RFQ number
   - ระบุวันปิดรับ Quotation

2. **Define Requirements / กำหนดข้อกำหนด**
   - ระบุ Technical specifications
   - กำหนด Evaluation criteria (Price 40%, Quality 30%, Delivery 20%, Service 10%)
   - กำหนด Terms & Conditions
   - ระบุ Delivery requirements

3. **Select Vendors / เลือกผู้ขาย**
   - เลือกจาก Approved vendor list
   - เชิญผู้ขายรายใหม่ (ถ้าจำเป็น)
   - ต้องเชิญอย่างน้อย 3 ราย

4. **Send RFQ / ส่ง RFQ**
   - ส่ง Email พร้อมเอกสาร RFQ
   - เปิด Vendor portal สำหรับตอบ
   - ตั้ง Deadline สำหรับ Response

5. **Vendor Response / ผู้ขายตอบกลับ**
   - ผู้ขายส่งใบเสนอราคาผ่าน Portal
   - ระบบรวบรวม Quotations
   - ซ่อนข้อมูลผู้ขายรายอื่น (Sealed bidding)

6. **Quotation Comparison / เปรียบเทียบราคา**
   - สร้าง Comparison matrix
   - คำนวณ Weighted score ตาม Criteria
   - Highlight ราคาต่ำสุด / สูงสุด
   - สร้าง Recommendation report

7. **Shortlist & Negotiate / คัดเลือกและเจรจา**
   - เลือกผู้ขาย 2-3 รายสำหรับเจรจา
   - เจรจาราคาและเงื่อนไข
   - บันทึกผลการเจรจา

---

### 3. Vendor Selection Flow / Flow การคัดเลือกผู้ขาย

```
┌─────────────────┐
│  Evaluate        │
│  Quotations      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Vendor Due      │
│  Diligence       │
│  (Financial/     │
│   Legal/Quality) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Score &         │
│  Rank Vendors    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Selection       │
│  Committee       │
│  Review          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Award           │
│  Decision        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify Winner   │
│  & Losers        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Onboard         │
│  Selected Vendor │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Evaluate Quotations / ประเมินใบเสนอราคา**
   - ตรวจสอบ Compliance กับ Requirements
   - ประเมิน Technical capability
   - ประเมินราคารวม (TCO - Total Cost of Ownership)

2. **Vendor Due Diligence / ตรวจสอบผู้ขาย**
   - ตรวจสอบ Financial stability
   - ตรวจสอบ Legal standing
   - ตรวจสอบ Quality certifications (ISO 9001)
   - ตรวจสอบ Reference checks

3. **Score & Rank / ให้คะแนนและจัดอันดับ**
   - คำนวณ Weighted score
   - จัดอันดับผู้ขาย
   - สร้าง Scorecard report

4. **Selection Committee / คณะกรรมการพิจารณา**
   - นำเสนอผลการประเมิน
   - คณะกรรมการลงมติ
   - บันทึกเหตุผลการตัดสินใจ

5. **Award Decision / ตัดสินรางวัล**
   - เลือกผู้ขายที่ผ่านการคัดเลือก
   - ออก Letter of Intent (LOI)
   - บันทึก Award justification

6. **Notify / แจ้งผล**
   - แจ้งผู้ขายที่ได้รับเลือก
   - แจ้งผู้ขายที่ไม่ได้รับเลือก พร้อม Feedback
   - เปิดช่อง Debriefing (ถ้าร้องขอ)

7. **Onboard Vendor / รับผู้ขายเข้าระบบ**
   - สร้าง Vendor profile ในระบบ
   - ลงทะเบียน Bank account
   - ตั้งค่า Payment terms
   - จัดทำ Contract

---

### 4. Purchase Order (PO) Flow / Flow ใบสั่งซื้อ

```
┌─────────────────┐
│  Create PO       │
│  (from RFQ/PR)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add Line Items  │
│  (Product/Price/ │
│   Qty/Delivery)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  PO Approval     │
│  (by Amount)     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Approve│  │Reject│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Return for Revision
   │
   ▼
┌─────────────────┐
│  Send PO to      │
│  Vendor          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Vendor          │
│  Confirmation    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Track PO        │
│  Status          │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create PO / สร้างใบสั่งซื้อ**
   - สร้างจาก RFQ ที่คัดเลือกแล้ว หรือ PR โดยตรง
   - กำหนด PO number (Auto-generate)
   - เลือก Vendor ที่ได้รับเลือก

2. **Add Line Items / เพิ่มรายการสั่งซื้อ**
   - ระบุ Product/Service, Quantity, Unit price
   - กำหนด Delivery date แต่ละรายการ
   - ระบุ Delivery address
   - คำนวณ Total amount

3. **PO Approval / อนุมัติ PO**
   - ส่งอนุมัติตามวงเงิน
   - < 50K: Procurement officer
   - 50K-500K: Procurement manager
   - > 500K: Director / CFO

4. **Send PO to Vendor / ส่ง PO ให้ผู้ขาย**
   - ส่ง PO ทาง Email / Vendor portal
   - ส่ง PDF แนบ Terms & Conditions
   - ตั้ง Deadline สำหรับ Confirmation

5. **Vendor Confirmation / ผู้ขายยืนยัน**
   - ผู้ขายยืนยันรับ PO
   - แจ้ง Expected delivery date
   - แจ้งหากมี Back-order

6. **Track PO Status / ติดตามสถานะ PO**
   - Status: Draft → Approved → Sent → Confirmed → In Transit → Received → Closed
   - แจ้งเตือนเมื่อใกล้ Delivery date
   - ติดตาม Shipment tracking

---

### 5. Goods Receipt Flow / Flow การรับสินค้า

```
┌─────────────────┐
│  Receive         │
│  Shipment        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify          │
│  Packing List    │
│  vs PO           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Quality         │
│  Inspection      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Return / Reject
   │
   ▼
┌─────────────────┐
│  Create Goods    │
│  Receipt Note    │
│  (GRN)           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update          │
│  Inventory       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Trigger         │
│  Invoice         │
│  Matching        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Receive Shipment / รับสินค้า**
   - บันทึกวันที่รับสินค้า
   - ตรวจสอบสภาพภายนอก (Packaging)
   - ถ่ายรูป Delivery evidence

2. **Verify Packing List / ตรวจสอบใบส่งสินค้า**
   - เปรียบเทียบ Packing list กับ PO
   - ตรวจสอบ Quantity (จำนวนครบ/ไม่ครบ)
   - ตรวจสอบ Product specifications

3. **Quality Inspection / ตรวจสอบคุณภาพ**
   - ตรวจสอบตาม Acceptance criteria
   - ทำ Sampling inspection (ถ้าเป็นจำนวนมาก)
   - บันทึกผลการตรวจสอบ

4. **Create GRN / สร้างใบรับสินค้า**
   - สร้าง Goods Receipt Note
   - บันทึก Received quantity
   - บันทึก Lot/Serial numbers (ถ้ามี)

5. **Update Inventory / อัปเดตคลังสินค้า**
   - เพิ่ม Stock quantity
   - อัปเดต Stock location
   - บันทึก Average cost

6. **Trigger Invoice Matching / เริ่มจับคู่ใบแจ้งหนี้**
   - แจ้ง AP team ว่ารับสินค้าแล้ว
   - พร้อมสำหรับ 3-Way Matching

---

### 6. Invoice Matching Flow / Flow การจับคู่ใบแจ้งหนี้

```
┌─────────────────┐
│  Receive         │
│  Vendor Invoice  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  OCR / Data      │
│  Extraction      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  3-Way Match     │
│  (PO vs GRN     │
│   vs Invoice)    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Match │  │Mismatch  │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Exception Handling
   │              (Investigate/Resolve)
   ▼
┌─────────────────┐
│  AP Approval     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Schedule        │
│  Payment         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Process         │
│  Payment         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Receive Vendor Invoice / รับใบแจ้งหนี้**
   - รับ Invoice ทาง Email / Portal / Mail
   - บันทึก Invoice ในระบบ
   - กำหนด Due date

2. **OCR / Data Extraction / อ่านข้อมูลอัตโนมัติ**
   - OCR อ่านข้อมูลจาก Invoice
   - ดึง Invoice number, Amount, Date
   - ดึง Line item details

3. **3-Way Match / จับคู่ 3 ทาง**
   - เปรียบเทียบ PO ↔ GRN ↔ Invoice
   - ตรวจสอบ Price: PO price = Invoice price
   - ตรวจสอบ Quantity: GRN qty ≥ Invoice qty
   - กำหนด Tolerance (เช่น ±5%)

4. **Exception Handling / จัดการข้อยกเว้น**
   - Price variance: ตรวจสอบ Price change agreement
   - Quantity variance: ตรวจสอบ Partial delivery
   - Missing GRN: ติดตาม Goods receipt

5. **AP Approval / อนุมัติโดย AP**
   - ตรวจสอบความถูกต้องของ Invoice
   - อนุมัติตามวงเงิน
   - ตรวจสอบ Tax calculation

6. **Schedule Payment / กำหนดการชำระเงิน**
   - จัด Payment batch ตาม Payment terms
   - เลือก Payment method (Transfer/Check)
   - คำนวณ Early payment discount (ถ้ามี)

7. **Process Payment / ดำเนินการชำระเงิน**
   - ส่ง Payment ไปยังธนาคาร
   - บันทึก Payment reference
   - ส่ง Remittance advice ให้ Vendor

---

### 7. Vendor Performance Flow / Flow การประเมินผู้ขาย

```
┌─────────────────┐
│  Collect         │
│  Performance     │
│  Data            │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Evaluate KPIs   │
│  (Delivery/      │
│   Quality/Price/ │
│   Service)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate       │
│  Vendor Score    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Categorize      │
│  (Preferred/     │
│   Standard/      │
│   Probation)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Share Report    │
│  with Vendor     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Action Plan     │
│  (Improve/       │
│   Maintain/      │
│   Phase-out)     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Collect Performance Data / รวบรวมข้อมูลผลงาน**
   - On-time delivery rate
   - Quality defect rate
   - Price competitiveness
   - Responsiveness / Service level
   - Compliance records

2. **Evaluate KPIs / ประเมิน KPIs**
   - Delivery: % On-time, Lead time accuracy
   - Quality: Defect rate, Return rate
   - Price: Price stability, Cost savings
   - Service: Response time, Issue resolution

3. **Calculate Score / คำนวณคะแนน**
   - Weighted average ตาม Criteria
   - เทียบกับ Benchmark
   - สร้าง Trend analysis (QoQ / YoY)

4. **Categorize Vendor / จัดประเภทผู้ขาย**
   - Preferred (≥ 90): สิทธิพิเศษ, ลดขั้นตอน
   - Standard (70-89): ปกติ
   - Probation (< 70): ต้องปรับปรุง, ตรวจสอบเพิ่ม
   - Blacklist: ห้ามซื้อ

5. **Share Report / แชร์รายงาน**
   - ส่ง Performance report ให้ Vendor
   - จัด Quarterly review meeting
   - แลกเปลี่ยน Feedback

6. **Action Plan / แผนดำเนินการ**
   - Improve: Corrective action plan
   - Maintain: Continue partnership
   - Phase-out: ลดปริมาณสั่งซื้อ, หาผู้ขายทดแทน

---

### 8. Procurement Contract Flow / Flow สัญญาจัดซื้อ

```
┌─────────────────┐
│  Identify        │
│  Contract Need   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Draft Contract  │
│  (Framework/     │
│   Blanket PO)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Legal Review    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Negotiate       │
│  Terms           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Sign Contract   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Monitor         │
│  Contract        │
│  Compliance      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Renewal /       │
│  Close           │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Identify Contract Need / ระบุความจำเป็น**
   - รายการที่สั่งซื้อประจำ (Recurring purchases)
   - รายการที่มีมูลค่าสูง
   - รายการที่ต้องการ Lock price

2. **Draft Contract / ร่างสัญญา**
   - Framework Agreement: สัญญากรอบ
   - Blanket PO: ใบสั่งซื้อรวม
   - กำหนด Min/Max quantities
   - กำหนด Price validity period

3. **Legal Review / ตรวจสอบทางกฎหมาย**
   - ตรวจสอบ Terms & Conditions
   - ตรวจสอบ Liability clauses
   - ตรวจสอบ Penalty clauses

4. **Negotiate Terms / เจรจาเงื่อนไข**
   - เจรจาราคาและส่วนลด
   - เจรจา Payment terms
   - เจรจา Warranty / SLA

5. **Sign Contract / ลงนามสัญญา**
   - อนุมัติโดย Management
   - ลงนามโดยทั้งสองฝ่าย
   - บันทึกในระบบ

6. **Monitor Compliance / ติดตามการปฏิบัติตาม**
   - ตรวจสอบ Spend vs Contract value
   - ตรวจสอบ Pricing compliance
   - ตรวจสอบ Volume commitments

7. **Renewal / Close / ต่อสัญญาหรือปิด**
   - แจ้งเตือนก่อนหมดอายุ
   - ประเมินผลและตัดสินใจ Renew หรือ Close
   - Archive สัญญาที่หมดอายุ

---

## 📝 Notes / หมายเหตุ

### Compliance / การปฏิบัติตามกฎระเบียบ
- ปฏิบัติตาม พ.ร.บ.จัดซื้อจัดจ้างภาครัฐ (ถ้าเป็นหน่วยงานรัฐ)
- Segregation of Duties: ผู้ขอ ≠ ผู้อนุมัติ ≠ ผู้รับสินค้า
- Anti-bribery / Anti-corruption compliance
- Audit trail สำหรับทุก Transaction

### Automation / ระบบอัตโนมัติ
- Auto-generate PO จาก Approved PR
- Auto-match Invoice กับ PO/GRN (3-Way matching)
- Auto-send Reminders สำหรับ Pending approvals
- Auto-calculate Vendor performance scores

### Integration / การเชื่อมต่อ
- เชื่อมต่อกับ ERP สำหรับ Financial data
- เชื่อมต่อกับ Inventory management
- เชื่อมต่อกับ Bank สำหรับ Payment processing
- เชื่อมต่อกับ Contract management

### Best Practices / แนวทางปฏิบัติที่ดี
- ใช้ E-procurement portal เพื่อลดกระดาษ
- ทำ Spend analysis เพื่อหา Cost saving opportunities
- สร้าง Preferred vendor list เพื่อลดเวลาจัดซื้อ
- ใช้ Catalog buying สำหรับรายการที่ซื้อประจำ
