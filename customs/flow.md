# Customs / Import-Export System Flow / Flow ระบบศุลกากร/นำเข้า-ส่งออก

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ Customs / Import-Export ครอบคลุมกระบวนการสำคัญตั้งแต่การยื่นใบขนสินค้า การจัดการเอกสาร การจำแนกพิกัดศุลกากร การคำนวณอากร การตรวจสอบสินค้า การผ่านพิธีศุลกากร และการปฏิบัติตามกฎระเบียบการค้า

---

## 🔄 Core Flows / Flow หลัก

### 1. Customs Declaration Flow / Flow การยื่นใบขนสินค้า

```
┌─────────────────┐
│  Shipment       │
│  Arrives /      │
│  Ready to Export│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Gather Trade   │
│  Documents      │
│  (Invoice, PL,  │
│  BL/AWB)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Classify       │
│  HS Code        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Duty & Tax     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Prepare        │
│  Declaration    │
│  Form           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Submit to      │
│  Customs        │
│  (EDI/e-Customs)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Customs        │
│  Processing     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Green │  │Red   │
│Lane  │  │Lane  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Physical Inspection
   │
   ▼
┌─────────────────┐
│  Duty Payment   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Release /      │
│  Clearance      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Shipment Arrives / Ready to Export / สินค้าถึง/พร้อมส่งออก**
   - รับแจ้งสินค้าถึงท่าเรือ/สนามบิน
   - ได้รับ Arrival Notice
   - เริ่มกระบวนการผ่านพิธีศุลกากร

2. **Gather Trade Documents / รวบรวมเอกสารการค้า**
   - Commercial Invoice (ใบกำกับราคาสินค้า)
   - Packing List (รายการบรรจุหีบห่อ)
   - Bill of Lading (B/L) หรือ Air Waybill (AWB)
   - Certificate of Origin (C/O)
   - Insurance Certificate

3. **Classify HS Code / จำแนกพิกัดศุลกากร**
   - กำหนด HS Code (Harmonized System) 6-10 หลัก
   - ตรวจสอบกับ Tariff Schedule
   - ตรวจสอบ Binding Ruling (ถ้ามี)

4. **Calculate Duty & Tax / คำนวณอากรและภาษี**
   - คำนวณ Import Duty (ตาม HS Code)
   - คำนวณ VAT
   - คำนวณ Excise Tax (ถ้ามี)
   - คำนวณ Anti-dumping Duty (ถ้ามี)

5. **Prepare Declaration Form / จัดทำใบขนสินค้า**
   - กรอกข้อมูลใบขนสินค้า
   - ระบุ Importer/Exporter Details
   - ระบุ Customs Value, Quantity, HS Code
   - แนบเอกสารประกอบ

6. **Submit to Customs / ยื่นต่อศุลกากร**
   - ยื่นผ่าน e-Customs System (EDI)
   - ส่ง XML/EDIFACT Message
   - รับ Declaration Number

7. **Customs Processing / กรมศุลกากรตรวจสอบ**
   - ตรวจสอบข้อมูลอัตโนมัติ (Risk Assessment)
   - จัดช่อง Green Lane (ผ่านทันที) หรือ Red Lane (ตรวจจริง)
   - Yellow Lane (ตรวจเอกสารเพิ่มเติม)

8. **Duty Payment / ชำระอากร**
   - ชำระอากรผ่าน e-Payment
   - ใช้ Bank Guarantee (ถ้ามี)
   - รับใบเสร็จ

9. **Release / Clearance / ปล่อยสินค้า**
   - ออก Release Order
   - แจ้ง Warehouse/Carrier
   - สินค้าพร้อมเบิก

---

### 2. Document Management Flow / Flow การจัดการเอกสาร

```
┌─────────────────┐
│  Receive Trade  │
│  Documents      │
│  (Supplier/     │
│  Buyer)         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Document       │
│  Digitization   │
│  (Scan/OCR)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Documents      │
│  (Completeness) │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Complete│ │Missing│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Request from Supplier/Buyer
   │
   ▼
┌─────────────────┐
│  Cross-check    │
│  Documents      │
│  (Invoice vs    │
│  PL vs BL)      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Match │  │Discrep│
│      │  │ancy  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Resolve Discrepancy
   │
   ▼
┌─────────────────┐
│  Archive &      │
│  Retention      │
│  (5-7 Years)    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Receive Trade Documents / รับเอกสารการค้า**
   - รับจาก Supplier (Invoice, PL, C/O)
   - รับจาก Shipping Agent (B/L, AWB)
   - รับจาก Insurance Company
   - รับจาก Bank (L/C Documents)

2. **Document Digitization / แปลงเอกสารเป็นดิจิทัล**
   - Scan เอกสารกระดาษ
   - OCR อ่านข้อมูลอัตโนมัติ
   - จัดเก็บในระบบ DMS

3. **Validate Documents / ตรวจสอบเอกสาร**
   - ตรวจสอบความครบถ้วน
   - ตรวจสอบ Signature/Stamp
   - ตรวจสอบ Validity Period

4. **Cross-check Documents / ตรวจสอบไขว้**
   - เปรียบเทียบ Invoice vs Packing List (Quantity, Value)
   - เปรียบเทียบ B/L vs Invoice (Shipper, Consignee)
   - ตรวจสอบ C/O กับ HS Code

5. **Archive & Retention / จัดเก็บเอกสาร**
   - จัดเก็บตามกฎหมาย (5-7 ปี)
   - จัดหมวดหมู่ตาม Shipment/Declaration
   - พร้อมสำหรับ Audit

---

### 3. HS Code Classification Flow / Flow การจำแนกพิกัดศุลกากร

```
┌─────────────────┐
│  Product        │
│  Information    │
│  Collection     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Identify       │
│  Product        │
│  Characteristics│
│  (Material,     │
│  Function, Use) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Search HS      │
│  Code Database  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  AI/ML          │
│  Classification │
│  Suggestion     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Expert Review  │
│  & Validation   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Confirm│ │Dispute│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Request Binding Ruling
   │
   ▼
┌─────────────────┐
│  Save to        │
│  Product        │
│  Master         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Product Information Collection / รวบรวมข้อมูลสินค้า**
   - รับ Product Description
   - รับ Technical Specifications
   - รับ Material Composition
   - รับ Product Photos/Samples

2. **Identify Product Characteristics / ระบุลักษณะสินค้า**
   - วิเคราะห์วัสดุ (Material)
   - วิเคราะห์ฟังก์ชัน (Function)
   - วิเคราะห์การใช้งาน (End Use)
   - ตรวจสอบ GRI (General Rules of Interpretation)

3. **Search HS Code Database / ค้นหาพิกัดในฐานข้อมูล**
   - ค้นหาใน WCO HS Database
   - ค้นหาใน National Tariff Schedule
   - ตรวจสอบ Explanatory Notes

4. **AI/ML Classification Suggestion / AI แนะนำพิกัด**
   - ใช้ NLP วิเคราะห์ Product Description
   - เปรียบเทียบกับ Historical Classifications
   - แนะนำ Top 3-5 HS Codes

5. **Expert Review & Validation / ผู้เชี่ยวชาญตรวจสอบ**
   - ผู้เชี่ยวชาญตรวจสอบ HS Code ที่เสนอ
   - พิจารณา Ruling Precedents
   - ยืนยันหรือแก้ไข

6. **Save to Product Master / บันทึกในข้อมูลหลักสินค้า**
   - บันทึก HS Code กับ Product
   - บันทึก Duty Rate
   - ใช้ซ้ำสำหรับ Shipment ถัดไป

---

### 4. Duty Calculation Flow / Flow การคำนวณอากร

```
┌─────────────────┐
│  Determine      │
│  Customs Value  │
│  (CIF/FOB)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply          │
│  Valuation      │
│  Method         │
│  (Transaction   │
│  Value)         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Lookup Duty    │
│  Rate           │
│  (by HS Code)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check FTA      │
│  Eligibility    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Eligible│ │Not   │
│(FTA)   │ │Eligible│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Apply MFN Rate
   │
   ▼
┌─────────────────┐
│  Apply          │
│  Preferential   │
│  Rate           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Total Duty     │
│  + VAT + Excise │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Duty Statement │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Determine Customs Value / กำหนดราคาศุลกากร**
   - CIF Value (Cost + Insurance + Freight) สำหรับ Import
   - FOB Value (Free on Board) สำหรับ Export
   - แปลงสกุลเงินตามอัตราแลกเปลี่ยนของกรมศุลกากร

2. **Apply Valuation Method / ใช้วิธีประเมินราคา**
   - Method 1: Transaction Value (ราคาซื้อขายจริง)
   - Method 2: Transaction Value of Identical Goods
   - Method 3: Transaction Value of Similar Goods
   - Method 4-6: Deductive, Computed, Fall-back

3. **Lookup Duty Rate / ค้นหาอัตราอากร**
   - ค้นหาจาก HS Code
   - ตรวจสอบ Ad Valorem Rate (%) หรือ Specific Rate
   - ตรวจสอบ Anti-dumping / Countervailing Duty

4. **Check FTA Eligibility / ตรวจสอบสิทธิ FTA**
   - ตรวจสอบ Country of Origin
   - ตรวจสอบ Rules of Origin (ROO)
   - ตรวจสอบ Certificate of Origin (Form D, Form E, etc.)

5. **Apply Preferential Rate / ใช้อัตราพิเศษ**
   - ASEAN FTA (AFTA/ATIGA)
   - RCEP
   - Thailand-Australia FTA
   - อื่นๆ ตามข้อตกลง

6. **Calculate Total Duty / คำนวณอากรรวม**
   - Import Duty = Customs Value × Duty Rate
   - VAT = (Customs Value + Duty) × 7%
   - Excise Tax (ถ้ามี)
   - Total = Duty + VAT + Excise

7. **Generate Duty Statement / สร้างใบแจ้งอากร**
   - สร้างรายละเอียดการคำนวณ
   - แสดง Breakdown ของ Duty/Tax
   - เตรียมสำหรับ Payment

---

### 5. Inspection Flow / Flow การตรวจสอบสินค้า

```
┌─────────────────┐
│  Risk           │
│  Assessment     │
│  (Automated)    │
└────────┬────────┘
         │
    ┌────┴─────────┐
    │    │         │
    ▼    ▼         ▼
┌──────┐┌──────┐┌──────┐
│Green ││Yellow││Red   │
│Lane  ││Lane  ││Lane  │
└──┬───┘└──┬───┘└──┬───┘
   │       │       │
   │       │       ▼
   │       │  ┌─────────────────┐
   │       │  │  Physical       │
   │       │  │  Inspection     │
   │       │  │  (X-ray/Open)   │
   │       │  └────────┬────────┘
   │       │           │
   │       ▼      ┌────┴────┐
   │  ┌─────────┐ │         │
   │  │Document │ ▼         ▼
   │  │Review   │┌──────┐┌──────┐
   │  └────┬────┘│Pass  ││Fail  │
   │       │     └──┬───┘└──┬───┘
   │       │        │       │
   │       │        │       └──► Seize / Penalty
   │       │        │
   │       ▼        │
   └───────┴────────┘
            │
            ▼
   ┌─────────────────┐
   │  Release        │
   │  Approved       │
   └─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Risk Assessment / การประเมินความเสี่ยง**
   - ระบบ AI วิเคราะห์ Risk Profile
   - พิจารณา Importer/Exporter History
   - พิจารณา Country of Origin
   - พิจารณา HS Code Risk Level
   - พิจารณา Value Deviation

2. **Green Lane / ช่องเขียว (ผ่านทันที)**
   - Low Risk Shipment
   - ไม่ต้องตรวจเอกสาร/สินค้า
   - ปล่อยสินค้าอัตโนมัติ

3. **Yellow Lane / ช่องเหลือง (ตรวจเอกสาร)**
   - Medium Risk
   - ตรวจสอบเอกสารเพิ่มเติม
   - อาจขอเอกสารเพิ่ม

4. **Red Lane / ช่องแดง (ตรวจจริง)**
   - High Risk Shipment
   - ตรวจสอบสินค้าจริง
   - X-ray Scanning
   - เปิดตู้/หีบห่อตรวจ

5. **Physical Inspection / การตรวจสอบจริง**
   - ตรวจสอบ Quantity ตรงกับเอกสาร
   - ตรวจสอบ Description ตรงกับ HS Code
   - ตรวจสอบ Country of Origin Marking
   - ตรวจสอบ Prohibited/Restricted Goods

6. **Release Approved / อนุมัติปล่อย**
   - ออก Release Order
   - แจ้ง Importer/Broker
   - อัปเดตสถานะ = Cleared

---

### 6. Clearance Flow / Flow การผ่านพิธีศุลกากร

```
┌─────────────────┐
│  Declaration    │
│  Approved       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Duty Payment   │
│  Confirmation   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Permits &      │
│  Licenses Check │
│  (FDA, CITES,   │
│  etc.)          │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Missing│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Hold until Permits Obtained
   │
   ▼
┌─────────────────┐
│  Generate       │
│  Release Order  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Gate Pass      │
│  Issuance       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Cargo Pickup   │
│  from Port/     │
│  Airport        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update         │
│  Clearance      │
│  Status         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Declaration Approved / ใบขนสินค้าอนุมัติ**
   - ใบขนสินค้าผ่านการตรวจสอบ
   - ไม่มีปัญหาค้างอยู่

2. **Duty Payment Confirmation / ยืนยันการชำระอากร**
   - ตรวจสอบว่าชำระอากรแล้ว
   - รับ Payment Receipt
   - ยืนยันผ่าน e-Payment

3. **Permits & Licenses Check / ตรวจสอบใบอนุญาต**
   - ใบอนุญาตนำเข้า อย. (FDA) สำหรับ อาหาร/ยา
   - CITES Permit สำหรับสัตว์ป่า/พืช
   - มอก. สำหรับสินค้ามาตรฐานอุตสาหกรรม
   - ใบอนุญาตอื่นๆ ตามประเภทสินค้า

4. **Generate Release Order / ออกคำสั่งปล่อย**
   - ออก Release Order (ใบปล่อยสินค้า)
   - ส่งไปยัง Port/Airport Authority
   - ส่งให้ Warehouse Operator

5. **Gate Pass Issuance / ออก Gate Pass**
   - ออก Gate Pass สำหรับเบิกสินค้า
   - กำหนด Pickup Window
   - แจ้ง Trucking Company

6. **Cargo Pickup / เบิกสินค้า**
   - นำ Gate Pass ไปเบิกสินค้า
   - ตรวจสอบ Container/Cargo
   - ขนส่งไปยังปลายทาง

7. **Update Clearance Status / อัปเดตสถานะ**
   - อัปเดตสถานะ = Cleared
   - แจ้ง Importer/Consignee
   - บันทึก Clearance Time

---

### 7. Trade Compliance Flow / Flow การปฏิบัติตามกฎระเบียบการค้า

```
┌─────────────────┐
│  Trade          │
│  Transaction    │
│  Initiated      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Denied Party   │
│  Screening      │
│  (Sanctions     │
│  List Check)    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Clear │  │Match │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Block & Escalate
   │
   ▼
┌─────────────────┐
│  Export Control  │
│  Classification │
│  (ECCN/Dual-use)│
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│No    │  │License│
│License│ │Required│
│Needed│  │       │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Apply for Export License
   │
   ▼
┌─────────────────┐
│  FTA / Rules    │
│  of Origin      │
│  Verification   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Record         │
│  Keeping &      │
│  Audit Trail    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Compliance     │
│  Reporting      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Trade Transaction Initiated / เริ่มธุรกรรมการค้า**
   - รับ Order จาก Customer/Supplier
   - ระบุ Country, Party, Product

2. **Denied Party Screening / ตรวจสอบรายชื่อต้องห้าม**
   - ตรวจสอบ Sanctioned Countries
   - ตรวจสอบ Denied Persons List
   - ตรวจสอบ SDN (Specially Designated Nationals)
   - ตรวจสอบ Entity List

3. **Export Control Classification / จำแนกการควบคุมการส่งออก**
   - ตรวจสอบ ECCN (Export Control Classification Number)
   - ตรวจสอบ Dual-use Items
   - ตรวจสอบ Munitions List
   - พิจารณา End-use / End-user

4. **FTA / Rules of Origin Verification / ตรวจสอบ FTA/กฎแหล่งกำเนิด**
   - ตรวจสอบ Regional Value Content (RVC)
   - ตรวจสอบ Change in Tariff Classification (CTC)
   - ตรวจสอบ Wholly Obtained Criteria
   - ออก Certificate of Origin

5. **Record Keeping & Audit Trail / การเก็บบันทึกและ Audit Trail**
   - บันทึกทุก Transaction
   - จัดเก็บเอกสาร 5-7 ปี
   - สร้าง Audit Trail

6. **Compliance Reporting / รายงานการปฏิบัติตามกฎระเบียบ**
   - รายงาน Trade Statistics
   - รายงาน Compliance Metrics
   - เตรียม Post-clearance Audit

---

## 📝 Notes / หมายเหตุ

### HS Code / พิกัดศุลกากร

- Harmonized System (HS) เป็นระบบสากลในการจำแนกสินค้า
- HS Code 6 หลักแรกเป็นมาตรฐานสากล (WCO)
- หลักที่ 7-8 กำหนดโดยแต่ละประเทศ
- ประเทศไทยใช้ AHTN 8 หลัก (ASEAN Harmonised Tariff Nomenclature)

### Tariff & FTA / อากรและข้อตกลงเสรี

- MFN Rate: อัตราปกติ (Most Favoured Nation)
- Preferential Rate: อัตราพิเศษภายใต้ FTA
- FTA ที่สำคัญ: AFTA, RCEP, CPTPP, Thailand-Japan EPA
- Rules of Origin เป็นเงื่อนไขสำคัญในการใช้สิทธิ FTA

### EDI & e-Customs / ระบบ EDI และศุลกากรอิเล็กทรอนิกส์

- ใช้ EDIFACT/XML สำหรับส่งใบขนสินค้า
- Thailand NSW (National Single Window) เชื่อมต่อหน่วยงานที่เกี่ยวข้อง
- e-Payment สำหรับชำระอากร
- e-Tracking สำหรับติดตามสถานะ

### Regulatory Considerations / กฎระเบียบที่เกี่ยวข้อง

- พ.ร.บ. ศุลกากร พ.ศ. 2560
- กฎหมายควบคุมการนำเข้า-ส่งออก
- WCO Revised Kyoto Convention
- WTO Agreement on Customs Valuation
- Incoterms 2020

---

**Last Updated:** February 24, 2026
