# Asset Management System Flow / Flow ระบบจัดการสินทรัพย์

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบจัดการสินทรัพย์ (Asset Management) ครอบคลุมกระบวนการสำคัญต่างๆ ตั้งแต่การลงทะเบียนสินทรัพย์, การจัดการ Barcode/RFID, การมอบหมาย, การคิดค่าเสื่อมราคา, การบำรุงรักษา, การตรวจนับ, การจำหน่าย และการจัดการวงจรชีวิต

---

## 🔄 Core Flows / Flow หลัก

### 1. Asset Registration Flow / Flow การลงทะเบียนสินทรัพย์

```
┌─────────────────┐
│  Receive Asset   │
│  (Purchase/      │
│   Donation/      │
│   Transfer)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Asset    │
│  Record          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Classify Asset  │
│  (Category/      │
│   Sub-category)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Record          │
│  Financial Info  │
│  (Cost/Vendor/   │
│   Warranty)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate        │
│  Asset Tag       │
│  (Barcode/RFID)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Attach to       │
│  Physical Asset  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Photo &         │
│  Document        │
│  Upload          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign          │
│  Location &      │
│  Custodian       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Receive Asset / รับสินทรัพย์**
   - รับสินทรัพย์จากการจัดซื้อ, บริจาค, หรือโอนย้าย
   - ตรวจสอบสภาพสินทรัพย์
   - จับคู่กับ PO / Delivery note

2. **Create Asset Record / สร้างบันทึกสินทรัพย์**
   - กรอกข้อมูลพื้นฐาน (ชื่อ, รุ่น, Serial number)
   - สร้าง Asset ID (Auto-generate)
   - ระบุ Manufacturer, Model, Specifications

3. **Classify Asset / จัดประเภทสินทรัพย์**
   - Category: IT Equipment, Furniture, Vehicle, Building
   - Sub-category: Laptop, Desktop, Server, Printer
   - กำหนด Asset class สำหรับ Depreciation

4. **Record Financial Info / บันทึกข้อมูลการเงิน**
   - ราคาจัดซื้อ (Acquisition cost)
   - ผู้ขาย (Vendor)
   - วันที่จัดซื้อ
   - ข้อมูล Warranty (ระยะเวลา, เงื่อนไข)

5. **Generate Asset Tag / สร้าง Asset Tag**
   - สร้าง Barcode หรือ QR Code
   - สร้าง RFID tag (สำหรับสินทรัพย์มูลค่าสูง)
   - พิมพ์ Label

6. **Attach to Physical Asset / ติดป้ายกับสินทรัพย์**
   - ติด Barcode/RFID tag บนสินทรัพย์
   - ถ่ายรูปสินทรัพย์พร้อม Tag
   - ยืนยันการติดตั้ง

7. **Photo & Document Upload / อัปโหลดรูปและเอกสาร**
   - ถ่ายรูปสินทรัพย์ (หลายมุม)
   - อัปโหลดใบเสร็จ, ใบรับประกัน
   - อัปโหลด Manual / Specifications

8. **Assign Location & Custodian / กำหนดที่ตั้งและผู้ดูแล**
   - กำหนดตำแหน่งที่ตั้ง (Building/Floor/Room)
   - กำหนดผู้รับผิดชอบ (Custodian)
   - บันทึกวันที่เริ่มใช้งาน

---

### 2. Barcode/RFID Management Flow / Flow การจัดการ Barcode/RFID

```
┌─────────────────┐
│  Design Tag      │
│  Format          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Batch Generate  │
│  Tags            │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Print / Encode  │
│  Tags            │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Distribute &    │
│  Attach Tags     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Scan &          │
│  Verify          │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Error │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Re-print / Re-encode
   │
   ▼
┌─────────────────┐
│  Mobile Scan     │
│  for Tracking    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Design Tag Format / ออกแบบรูปแบบ Tag**
   - กำหนดรูปแบบ Barcode (Code128/QR/DataMatrix)
   - กำหนด RFID frequency (LF/HF/UHF)
   - ออกแบบ Label layout (Logo, Asset ID, QR)

2. **Batch Generate Tags / สร้าง Tags จำนวนมาก**
   - Generate sequential tag numbers
   - สร้าง Barcode images
   - เตรียมข้อมูลสำหรับ RFID encoding

3. **Print / Encode / พิมพ์และเข้ารหัส**
   - พิมพ์ Barcode labels ด้วย Thermal printer
   - Encode RFID tags ด้วย RFID writer
   - ตรวจสอบคุณภาพการพิมพ์

4. **Distribute & Attach / กระจายและติดตั้ง**
   - จ่าย Tags ให้แต่ละแผนก
   - ติด Tag บนสินทรัพย์ตำแหน่งที่กำหนด
   - บันทึกการติดตั้ง

5. **Scan & Verify / สแกนและตรวจสอบ**
   - สแกนด้วย Handheld scanner / Mobile app
   - ตรวจสอบข้อมูลตรงกับระบบ
   - แก้ไขหาก Tag ไม่ถูกต้อง

6. **Mobile Scan for Tracking / สแกนติดตาม**
   - สแกน QR Code ด้วยมือถือเพื่อดูข้อมูล
   - อัปเดต Location อัตโนมัติ
   - บันทึก Scan history

---

### 3. Asset Assignment Flow / Flow การมอบหมายสินทรัพย์

```
┌─────────────────┐
│  Assignment      │
│  Request         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check           │
│  Availability    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Avail │  │Not Avail │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Queue / Procurement
   │
   ▼
┌─────────────────┐
│  Manager         │
│  Approval        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Prepare Asset   │
│  (Setup/Config)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Hand Over       │
│  & Sign          │
│  Acknowledgment  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Records  │
│  (Custodian/     │
│   Location)      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Assignment Request / ขอรับสินทรัพย์**
   - พนักงานหรือหัวหน้าส่งคำขอ
   - ระบุประเภทสินทรัพย์ที่ต้องการ
   - ระบุเหตุผล (New hire, Replacement, Project)

2. **Check Availability / ตรวจสอบสินทรัพย์ว่าง**
   - ค้นหาสินทรัพย์ที่พร้อมใช้งาน
   - ตรวจสอบสภาพ (New/Refurbished/Used)
   - ถ้าไม่มี → เข้าคิว หรือ ส่งคำขอจัดซื้อ

3. **Manager Approval / ผู้จัดการอนุมัติ**
   - หัวหน้าแผนกอนุมัติ
   - ตรวจสอบงบประมาณ (ถ้าต้องซื้อใหม่)
   - ตรวจสอบ Policy compliance

4. **Prepare Asset / เตรียมสินทรัพย์**
   - IT Equipment: ติดตั้ง OS, Software, Security
   - Furniture: ตรวจสอบสภาพ, ทำความสะอาด
   - Vehicle: ตรวจสอบสภาพ, ประกัน, ทะเบียน

5. **Hand Over / ส่งมอบ**
   - ส่งมอบสินทรัพย์แก่ผู้รับ
   - ผู้รับลงนามรับ (Digital signature)
   - ถ่ายรูปหลักฐานการส่งมอบ

6. **Update Records / อัปเดตข้อมูล**
   - เปลี่ยน Custodian ในระบบ
   - อัปเดต Location
   - บันทึก Assignment history

---

### 4. Depreciation Calculation Flow / Flow การคิดค่าเสื่อมราคา

```
┌─────────────────┐
│  Set             │
│  Depreciation    │
│  Method          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define          │
│  Useful Life     │
│  & Salvage Value │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Monthly/Annual  │
│  Depreciation    │
│  Calculation     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Post to         │
│  General Ledger  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Revaluation     │
│  (if needed)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate        │
│  Depreciation    │
│  Report          │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Set Depreciation Method / กำหนดวิธีคิดค่าเสื่อม**
   - Straight-line (เส้นตรง)
   - Declining balance (ยอดลดลง)
   - Units of production (หน่วยผลผลิต)
   - Sum-of-years digits

2. **Define Useful Life / กำหนดอายุการใช้งาน**
   - IT Equipment: 3-5 ปี
   - Furniture: 5-10 ปี
   - Vehicle: 5-8 ปี
   - Building: 20-40 ปี
   - กำหนด Salvage value (มูลค่าซาก)

3. **Monthly Calculation / คำนวณรายเดือน**
   - คำนวณค่าเสื่อมราคาอัตโนมัติ
   - Straight-line: (Cost - Salvage) / Useful life / 12
   - อัปเดต Accumulated depreciation
   - อัปเดต Net book value

4. **Post to General Ledger / บันทึกบัญชี**
   - Debit: Depreciation expense
   - Credit: Accumulated depreciation
   - บันทึกตาม Cost center / Department

5. **Revaluation / การตีราคาใหม่**
   - ตีราคาใหม่ตามมาตรฐานบัญชี
   - ปรับ Useful life (ถ้าจำเป็น)
   - บันทึก Revaluation surplus/deficit

6. **Generate Report / สร้างรายงาน**
   - รายงานค่าเสื่อมราคาประจำเดือน/ปี
   - รายงาน Net book value
   - รายงานสินทรัพย์ที่หมดค่าเสื่อม (Fully depreciated)

---

### 5. Maintenance Management Flow / Flow การบำรุงรักษา

```
┌─────────────────┐
│  Schedule        │
│  Preventive      │
│  Maintenance     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Work     │
│  Order           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign          │
│  Technician      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Execute         │
│  Maintenance     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Record          │
│  Parts & Labor   │
│  Cost            │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Quality Check   │
│  & Sign-off      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Re-work
   │
   ▼
┌─────────────────┐
│  Update Asset    │
│  Maintenance     │
│  History         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Schedule Preventive Maintenance / ตั้งเวลาซ่อมบำรุง**
   - กำหนดตาราง PM ตามระยะเวลาหรือ Usage
   - ตั้ง Recurring schedule
   - แจ้งเตือนก่อน Due date

2. **Create Work Order / สร้างใบสั่งงาน**
   - สร้าง WO อัตโนมัติจาก PM schedule
   - สร้าง WO จากการแจ้งซ่อม (Corrective)
   - ระบุ Priority (Emergency/High/Medium/Low)

3. **Assign Technician / มอบหมายช่าง**
   - เลือกช่างที่เหมาะสม (ตาม Skill/Availability)
   - ส่ง Notification ให้ช่าง
   - จอง Spare parts (ถ้าต้องการ)

4. **Execute Maintenance / ดำเนินการซ่อมบำรุง**
   - ช่างดำเนินการตาม Checklist
   - บันทึกงานที่ทำ
   - ถ่ายรูป Before/After

5. **Record Parts & Labor / บันทึกค่าใช้จ่าย**
   - บันทึก Spare parts ที่ใช้
   - บันทึกเวลาทำงาน (Labor hours)
   - คำนวณ Maintenance cost

6. **Quality Check / ตรวจสอบคุณภาพ**
   - ตรวจสอบว่าซ่อมเรียบร้อย
   - ทดสอบการทำงาน
   - ผู้ขอลงนามรับ

7. **Update History / อัปเดตประวัติ**
   - บันทึก Maintenance history
   - อัปเดต Next maintenance date
   - อัปเดต Total maintenance cost

---

### 6. Asset Audit Flow / Flow การตรวจนับสินทรัพย์

```
┌─────────────────┐
│  Plan Audit      │
│  (Scope/Date/    │
│   Team)          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate        │
│  Asset List      │
│  by Location     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Physical Scan   │
│  & Count         │
│  (Barcode/RFID)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Compare         │
│  Physical vs     │
│  System Record   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Match │  │Discrepancy│
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Investigate & Resolve
   │
   ▼
┌─────────────────┐
│  Finalize &      │
│  Approve Audit   │
│  Report          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Records  │
│  & Adjustments   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Plan Audit / วางแผนการตรวจนับ**
   - กำหนดขอบเขต (ทั้งองค์กร/เฉพาะแผนก)
   - กำหนดวันที่ตรวจนับ
   - แต่งตั้งทีมตรวจนับ

2. **Generate Asset List / สร้างรายการสินทรัพย์**
   - ดึงรายการสินทรัพย์ตาม Location
   - พิมพ์ Checklist สำหรับตรวจนับ
   - เตรียม Mobile app / Handheld scanner

3. **Physical Scan & Count / สแกนและนับจริง**
   - สแกน Barcode/RFID ของแต่ละสินทรัพย์
   - ตรวจสอบสภาพสินทรัพย์
   - บันทึก Location จริง
   - ถ่ายรูปหลักฐาน

4. **Compare / เปรียบเทียบ**
   - เปรียบเทียบผลตรวจนับกับข้อมูลในระบบ
   - ระบุ Discrepancies (ขาด/เกิน/ไม่ตรงที่)
   - สร้าง Variance report

5. **Investigate / สืบหาสาเหตุ**
   - สินทรัพย์หาย: ตรวจสอบ Transfer records
   - สินทรัพย์เกิน: ตรวจสอบ Registration records
   - ตำแหน่งผิด: อัปเดต Location

6. **Finalize Audit Report / สรุปรายงาน**
   - สร้าง Audit report
   - สรุป Findings
   - ขออนุมัติปรับปรุง

7. **Update Records / อัปเดตข้อมูล**
   - Write-off สินทรัพย์ที่หาย
   - อัปเดต Location ที่ถูกต้อง
   - ปรับปรุง Asset condition

---

### 7. Asset Disposal Flow / Flow การจำหน่ายสินทรัพย์

```
┌─────────────────┐
│  Identify Asset  │
│  for Disposal    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Disposal        │
│  Request         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Evaluate        │
│  Disposal Method │
│  (Sell/Donate/   │
│   Scrap/Trade-in)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Approval        │
│  (Finance/       │
│   Management)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Data Sanitize   │
│  (IT Assets)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Execute         │
│  Disposal        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Record Disposal │
│  & Update Books  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Identify Asset / ระบุสินทรัพย์**
   - สินทรัพย์หมดอายุการใช้งาน
   - สินทรัพย์ชำรุดซ่อมไม่คุ้ม
   - สินทรัพย์ล้าสมัย (Obsolete)

2. **Disposal Request / ขอจำหน่าย**
   - สร้าง Disposal request ในระบบ
   - ระบุเหตุผล
   - แนบ Condition report

3. **Evaluate Disposal Method / ประเมินวิธีจำหน่าย**
   - Sell: ขายทอดตลาด, ประมูล
   - Donate: บริจาคให้องค์กร
   - Scrap: ส่งทำลาย/รีไซเคิล
   - Trade-in: แลกเปลี่ยนกับสินทรัพย์ใหม่

4. **Approval / อนุมัติ**
   - Finance ตรวจสอบ Book value
   - Management อนุมัติวิธีจำหน่าย
   - Legal review (ถ้าจำเป็น)

5. **Data Sanitize / ลบข้อมูล**
   - ลบข้อมูลจาก IT devices (NIST 800-88)
   - Format hard drives
   - ออก Certificate of destruction

6. **Execute Disposal / ดำเนินการจำหน่าย**
   - ดำเนินการตามวิธีที่อนุมัติ
   - บันทึก Disposal proceeds (ถ้าขาย)
   - ออก Disposal certificate

7. **Record & Update Books / บันทึกและปรับปรุงบัญชี**
   - ตัดสินทรัพย์ออกจากทะเบียน
   - บันทึก Gain/Loss on disposal
   - อัปเดต General ledger
   - Archive asset records

---

### 8. Asset Lifecycle Management Flow / Flow การจัดการวงจรชีวิตสินทรัพย์

```
┌─────────────────┐
│  Plan /          │
│  Acquire         │
│  (Budget/Buy)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Deploy          │
│  (Setup/Assign)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Operate         │
│  (Use/Monitor)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Maintain        │
│  (PM/Repair)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Evaluate        │
│  (Performance/   │
│   TCO Analysis)  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Keep  │  │Replace   │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Disposal Flow
   │
   ▼
┌─────────────────┐
│  Extend Life     │
│  (Upgrade/       │
│   Refurbish)     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Plan / Acquire / วางแผนและจัดซื้อ**
   - วิเคราะห์ความต้องการ
   - จัดทำงบประมาณ
   - ดำเนินการจัดซื้อ

2. **Deploy / ติดตั้งใช้งาน**
   - ลงทะเบียนในระบบ
   - ติดตั้งและ Configure
   - มอบหมายให้ผู้ใช้

3. **Operate / ใช้งาน**
   - ผู้ใช้ใช้งานสินทรัพย์
   - ระบบ Monitor สถานะ (IoT sensors)
   - บันทึก Usage data

4. **Maintain / บำรุงรักษา**
   - Preventive Maintenance ตามกำหนด
   - Corrective Maintenance เมื่อเสีย
   - บันทึก Maintenance history

5. **Evaluate / ประเมิน**
   - วิเคราะห์ Performance
   - คำนวณ TCO (Total Cost of Ownership)
   - เปรียบเทียบ Maintenance cost vs Replacement cost

6. **Keep or Replace / เก็บหรือเปลี่ยน**
   - Keep: ใช้งานต่อ
   - Replace: เข้า Disposal flow, จัดซื้อใหม่
   - Extend: อัปเกรดหรือ Refurbish

---

## 📝 Notes / หมายเหตุ

### Compliance / การปฏิบัติตามมาตรฐาน
- ปฏิบัติตามมาตรฐานบัญชี (TAS/IFRS) สำหรับ Fixed assets
- NIST 800-88 สำหรับ Data sanitization
- ISO 55000 สำหรับ Asset management framework
- ปฏิบัติตาม พ.ร.บ.คุ้มครองข้อมูลส่วนบุคคล (PDPA) สำหรับการทำลายข้อมูล

### Integration / การเชื่อมต่อ
- เชื่อมต่อกับ ERP / Accounting สำหรับ Depreciation
- เชื่อมต่อกับ Procurement สำหรับ Asset purchase
- เชื่อมต่อกับ HR สำหรับ Employee assignment
- เชื่อมต่อกับ IoT platform สำหรับ Real-time monitoring

### Technology / เทคโนโลยี
- RFID: UHF (860-960 MHz) สำหรับ Long-range scanning
- Barcode: QR Code สำหรับ Mobile scanning
- Mobile app: สำหรับ Field audit และ Scan
- IoT sensors: สำหรับ Condition monitoring

### Best Practices / แนวทางปฏิบัติที่ดี
- ทำ Annual physical audit อย่างน้อยปีละ 1 ครั้ง
- ตั้ง Capitalization threshold (เช่น > 5,000 บาท)
- ใช้ Preventive maintenance เพื่อยืดอายุสินทรัพย์
- วิเคราะห์ TCO ก่อนตัดสินใจซื้อใหม่หรือซ่อม
