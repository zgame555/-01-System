# Inventory Management System Flow / Flow ระบบจัดการคลังสินค้า

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบจัดการคลังสินค้า ครอบคลุมกระบวนการสำคัญต่างๆ ตั้งแต่การสร้างข้อมูลสินค้า การรับเข้า การเบิกจ่าย การโอนย้าย การปรับปรุงสต็อก การคำนวณมูลค่า การสั่งซื้ออัตโนมัติ การจัดการคลังสินค้า การติดตาม Batch/Serial และการจัดการหลายคลัง

---

## 🔄 Core Flows / Flow หลัก

### 1. Product / Item Master Flow / Flow การสร้างข้อมูลหลักสินค้า

```
┌─────────────────┐
│  Create Item     │
│  Master          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define SKU     │
│  Code           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign         │
│  Barcode        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Category   │
│  & Sub-Category │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define Unit    │
│  of Measure     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Setup UoM      │
│  Conversion     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create         │
│  Variants       │
│  (Size/Color)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Pricing    │
│  & Costing      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign Default │
│  Warehouse/Bin  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Activate       │
│  Item           │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Item Master / สร้างข้อมูลหลักสินค้า**
   - กรอกชื่อสินค้า, รายละเอียด, รูปภาพ
   - เลือกประเภทสินค้า (Stocked / Non-Stocked / Service)
   - กำหนด Item Group และ Brand

2. **Define SKU Code / กำหนดรหัส SKU**
   - สร้างรหัส SKU ตาม Naming Convention (เช่น `CAT-BRAND-MODEL-SIZE`)
   - ตรวจสอบไม่ให้ซ้ำกับ SKU ที่มีอยู่
   - รองรับ SKU หลายตัวต่อสินค้า (กรณี Variant)

3. **Assign Barcode / กำหนด Barcode**
   - สร้าง Barcode (EAN-13, UPC-A, Code 128)
   - เชื่อมโยง Barcode กับ SKU
   - รองรับ Barcode หลายตัวต่อ SKU

4. **Set Category & Sub-Category / กำหนดหมวดหมู่**
   - เลือก Category หลัก (เช่น Electronics, Clothing, Food)
   - เลือก Sub-Category (เช่น Mobile, Laptop, Tablet)
   - รองรับ Category แบบ Hierarchical (Tree Structure)

5. **Define Unit of Measure / กำหนดหน่วยนับ**
   - กำหนดหน่วยนับหลัก (Base UoM) เช่น Piece, Kg, Liter
   - กำหนดหน่วยนับรอง เช่น Box, Carton, Pallet

6. **Setup UoM Conversion / ตั้งค่าการแปลงหน่วยนับ**
   - กำหนดอัตราแปลง เช่น 1 Box = 12 Pieces
   - ใช้สำหรับการซื้อ (ซื้อเป็น Carton) และขาย (ขายเป็น Piece)

7. **Create Variants / สร้างตัวเลือกสินค้า**
   - กำหนด Attribute เช่น Size (S/M/L/XL), Color (Red/Blue/Black)
   - สร้าง Variant Combination อัตโนมัติ
   - แต่ละ Variant มี SKU และ Barcode แยก

8. **Set Pricing & Costing / ตั้งราคาและต้นทุน**
   - กำหนดราคาขาย (Selling Price)
   - กำหนดราคาต้นทุน (Cost Price)
   - เลือกวิธีคิดต้นทุน (FIFO / LIFO / Weighted Average)

9. **Assign Default Warehouse/Bin / กำหนดคลังสินค้า/ตำแหน่งจัดเก็บเริ่มต้น**
   - เลือก Default Warehouse
   - เลือก Default Bin Location
   - กำหนด Reorder Level เริ่มต้น

10. **Activate Item / เปิดใช้งานสินค้า**
    - ตรวจสอบข้อมูลครบถ้วน
    - เปลี่ยนสถานะเป็น Active
    - สินค้าพร้อมใช้งานในระบบ

---

### 2. Stock Receipt / Goods Receipt Flow / Flow การรับสินค้าเข้าคลัง

```
┌─────────────────┐
│  Purchase Order  │
│  Received       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Goods   │
│  Receipt Note   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify Items   │
│  vs PO          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign Serial  │
│  / Batch No.    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Quality        │
│  Inspection     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │    ┌────┴────┐
   │    │         │
   │    ▼         ▼
   │ ┌──────┐  ┌──────┐
   │ │Reject│  │Partial│
   │ │All   │  │Accept │
   │ └──┬───┘  └──┬───┘
   │    │         │
   │    ▼         │
   │  Return      │
   │  to Vendor   │
   │              │
   ▼              ▼
┌─────────────────┐
│  Accept & Put   │
│  Away           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Stock   │
│  Quantity       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Stock   │
│  Ledger         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Post to        │
│  Accounting     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Purchase Order Received / รับ Purchase Order**
   - ระบบแจ้งเตือนเมื่อสินค้ามาถึง
   - ตรวจสอบว่า PO ยังมีสถานะ Open / Partially Received
   - ดึงข้อมูล PO มาเปรียบเทียบ

2. **Create Goods Receipt Note / สร้างใบรับสินค้า (GRN)**
   - อ้างอิงจาก PO Number
   - บันทึกวันที่รับสินค้า, Supplier Delivery Note
   - ระบุ Receiving Dock / Location

3. **Verify Items vs PO / ตรวจสอบสินค้ากับ PO**
   - ตรวจนับจำนวนสินค้าที่ได้รับ
   - เปรียบเทียบกับจำนวนที่สั่ง
   - บันทึกส่วนต่าง (Over/Short/Damage)

4. **Assign Serial / Batch No. / กำหนดเลข Serial / Batch**
   - สินค้าที่ต้องติดตาม Serial → กำหนด Serial Number ทีละชิ้น
   - สินค้าที่ติดตามเป็น Batch → กำหนด Batch Number
   - บันทึกวันผลิต (Manufacturing Date) และวันหมดอายุ (Expiry Date)

5. **Quality Inspection / ตรวจสอบคุณภาพ**
   - ตรวจสอบตามเกณฑ์ที่กำหนด (Quality Check Template)
   - สุ่มตรวจตาม AQL (Acceptable Quality Level)
   - บันทึกผลการตรวจ (Pass/Fail/Conditional)

6. **Accept / Reject / ยอมรับ / ปฏิเสธ**
   - **Pass**: รับสินค้าทั้งหมด → เข้าสู่ขั้นตอน Put Away
   - **Reject All**: ปฏิเสธทั้งหมด → สร้าง Return to Vendor
   - **Partial Accept**: รับบางส่วน → แยก Accepted / Rejected

7. **Accept & Put Away / รับสินค้าและจัดเก็บ**
   - กำหนดตำแหน่งจัดเก็บ (Warehouse / Zone / Bin)
   - ใช้ Put-away Rules อัตโนมัติ (ตามหมวดหมู่, น้ำหนัก, อุณหภูมิ)
   - พิมพ์ Bin Label (ถ้าจำเป็น)

8. **Update Stock Quantity / อัปเดตจำนวนสต็อก**
   - เพิ่มจำนวนสินค้าในตำแหน่งที่จัดเก็บ
   - อัปเดต Available Quantity, On-Hand Quantity
   - อัปเดตสถานะ PO (Partially Received / Fully Received)

9. **Update Stock Ledger / อัปเดต Stock Ledger**
   - บันทึก Transaction แบบ In (Stock Received)
   - บันทึกมูลค่าสินค้า (ราคาต้นทุน × จำนวน)
   - คำนวณ Running Balance

10. **Post to Accounting / ลงบัญชี**
    - Dr. Inventory Account (เพิ่มสินทรัพย์)
    - Cr. Goods Received Not Invoiced (GRNI) หรือ Accounts Payable
    - สร้าง Journal Entry อัตโนมัติ

---

### 3. Stock Issue / Goods Issue Flow / Flow การเบิกจ่ายสินค้า

```
┌─────────────────┐
│  Stock Issue    │
│  Request        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Request        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Stock    │
│  Availability   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Avail │  │Insufficient│
│able  │  │Stock       │
└──┬───┘  └──┬────────┘
   │         │
   │         └──► Notify Requestor
   │              └──► Trigger Reorder
   │
   ▼
┌─────────────────┐
│  Reserve Stock  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Pick List      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Pick Items     │
│  from Bin       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify Pick    │
│  (Scan Barcode) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Issue Stock    │
│  (Confirm)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Stock   │
│  Quantity       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Post to        │
│  Accounting     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Stock Issue Request / คำขอเบิกสินค้า**
   - สร้างจาก Sales Order, Work Order, หรือ Manual Request
   - ระบุรายการสินค้า, จำนวน, วันที่ต้องการ
   - ระบุ Cost Center / Department ที่เบิก

2. **Validate Request / ตรวจสอบคำขอ**
   - ตรวจสอบสิทธิ์ผู้เบิก
   - ตรวจสอบ Approval (ตาม Approval Matrix)
   - ตรวจสอบ Budget (ถ้ามีการควบคุม)

3. **Check Stock Availability / ตรวจสอบสต็อกคงเหลือ**
   - ตรวจสอบ Available Qty = On-Hand − Reserved − Allocated
   - ตรวจสอบตำแหน่งจัดเก็บ (Warehouse / Bin)
   - ตรวจสอบ Batch/Serial ที่พร้อมใช้ (FEFO สำหรับสินค้ามีวันหมดอายุ)

4. **Reserve Stock / จองสต็อก**
   - หักจำนวนจาก Available Qty
   - เพิ่มจำนวนใน Reserved Qty
   - ป้องกันการเบิกซ้อนกัน (Concurrency Control)

5. **Generate Pick List / สร้างใบหยิบสินค้า**
   - สร้าง Pick List ตาม Pick Strategy (FIFO, FEFO, Zone-based)
   - จัดลำดับตาม Bin Location เพื่อลดเวลาเดิน
   - รวม Pick List หลายรายการ (Wave Picking)

6. **Pick Items from Bin / หยิบสินค้าจากตำแหน่งจัดเก็บ**
   - พนักงานหยิบสินค้าตามใบ Pick List
   - สแกน Barcode ตำแหน่ง (Bin) เพื่อยืนยันตำแหน่ง
   - สแกน Barcode สินค้าเพื่อยืนยันรายการ

7. **Verify Pick / ตรวจสอบการหยิบ**
   - ตรวจสอบจำนวนที่หยิบตรงกับที่ขอ
   - ตรวจสอบ Batch/Serial ที่หยิบ
   - บันทึก Short Pick (ถ้าหยิบไม่ครบ)

8. **Issue Stock / ยืนยันการเบิกจ่าย**
   - เปลี่ยนสถานะเป็น Issued
   - บันทึกผู้เบิก, วันที่เบิก, เหตุผล
   - พิมพ์ใบเบิกสินค้า

9. **Update Stock Quantity / อัปเดตจำนวนสต็อก**
   - หักจำนวนจาก On-Hand Qty
   - ปลดจำนวนจาก Reserved Qty
   - อัปเดต Bin Quantity

10. **Post to Accounting / ลงบัญชี**
    - Dr. Cost of Goods Sold (COGS) หรือ Expense Account
    - Cr. Inventory Account
    - สร้าง Journal Entry อัตโนมัติ

---

### 4. Stock Transfer Flow / Flow การโอนย้ายสินค้าระหว่างคลัง

```
┌─────────────────┐
│  Create Transfer│
│  Request        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Approve        │
│  Transfer       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Approve│ │Reject│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Close Request
   │
   ▼
┌─────────────────┐
│  Pick from      │
│  Source WH      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Issue from     │
│  Source WH      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  In-Transit     │
│  Status         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Receive at     │
│  Destination WH │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify &       │
│  Inspect        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Match │  │Diff  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Log Discrepancy
   │              └──► Investigate
   │
   ▼
┌─────────────────┐
│  Put Away at    │
│  Destination    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Both    │
│  WH Stock       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Complete       │
│  Transfer       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Transfer Request / สร้างคำขอโอนย้าย**
   - ระบุ Source Warehouse (คลังต้นทาง)
   - ระบุ Destination Warehouse (คลังปลายทาง)
   - ระบุรายการสินค้าและจำนวน
   - ระบุเหตุผลการโอน (Replenishment, Rebalancing, Customer Demand)

2. **Approve Transfer / อนุมัติการโอนย้าย**
   - ส่งคำขอตาม Approval Workflow
   - ตรวจสอบสต็อกที่คลังต้นทาง
   - อนุมัติ / ปฏิเสธ พร้อมหมายเหตุ

3. **Pick from Source Warehouse / หยิบสินค้าจากคลังต้นทาง**
   - สร้าง Pick List สำหรับคลังต้นทาง
   - หยิบสินค้าตาม Bin Location
   - สแกน Barcode ยืนยันรายการ

4. **Issue from Source Warehouse / เบิกจ่ายจากคลังต้นทาง**
   - หักสต็อกจากคลังต้นทาง
   - สร้างเอกสาร Delivery Note / Transfer Slip
   - บันทึกผู้จัดส่ง, ยานพาหนะ, วันเวลาออก

5. **In-Transit Status / สถานะระหว่างขนส่ง**
   - สินค้าอยู่ในสถานะ In-Transit
   - ไม่นับเป็นสต็อกของคลังใดคลังหนึ่ง
   - สามารถติดตามตำแหน่งได้ (ถ้ามี GPS Tracking)

6. **Receive at Destination Warehouse / รับสินค้าที่คลังปลายทาง**
   - บันทึกวันเวลาที่รับ
   - ตรวจนับจำนวนสินค้าที่ได้รับ
   - ตรวจสอบสภาพสินค้า

7. **Verify & Inspect / ตรวจสอบและยืนยัน**
   - เปรียบเทียบจำนวนที่ได้รับกับที่ส่ง
   - **Match**: จำนวนตรงกัน → ดำเนินการต่อ
   - **Diff**: จำนวนไม่ตรง → บันทึกส่วนต่างและสอบสวนสาเหตุ

8. **Put Away at Destination / จัดเก็บที่คลังปลายทาง**
   - กำหนดตำแหน่งจัดเก็บ (Zone / Bin)
   - ใช้ Put-away Rules ของคลังปลายทาง
   - สแกน Barcode ยืนยันตำแหน่ง

9. **Update Both Warehouse Stock / อัปเดตสต็อกทั้งสองคลัง**
   - Source WH: On-Hand ลดลง (ถ้ายังไม่หัก)
   - Destination WH: On-Hand เพิ่มขึ้น
   - In-Transit Qty กลับเป็น 0
   - บันทึก Stock Ledger ทั้งสองฝั่ง

10. **Complete Transfer / ปิดการโอนย้าย**
    - เปลี่ยนสถานะเป็น Completed
    - สร้าง Transfer Report
    - Post to Accounting (ถ้าเป็นข้ามนิติบุคคล: Dr. Inventory-Dest / Cr. Inventory-Source)

---

### 5. Stock Adjustment Flow / Flow การปรับปรุงสต็อก

```
┌─────────────────┐
│  Physical       │
│  Count Init     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate Count │
│  Sheet          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Perform        │
│  Physical Count │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Enter Actual   │
│  Quantities     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Compare System │
│  vs Actual      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Match │  │Variance  │
└──┬───┘  └──┬───────┘
   │         │
   │         ▼
   │  ┌─────────────────┐
   │  │  Investigate    │
   │  │  Variance       │
   │  └────────┬────────┘
   │           │
   │           ▼
   │  ┌─────────────────┐
   │  │  Create         │
   │  │  Adjustment     │
   │  └────────┬────────┘
   │           │
   │           ▼
   │  ┌─────────────────┐
   │  │  Approve        │
   │  │  Adjustment     │
   │  └────────┬────────┘
   │           │
   ▼           ▼
┌─────────────────┐
│  Update Stock   │
│  in System      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Post to        │
│  Accounting     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Audit Report   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Physical Count Init / เริ่มต้นการนับสต็อก**
   - กำหนดขอบเขต: Full Count หรือ Partial Count (ตาม Category/Zone/ABC)
   - กำหนดวันที่ตัดยอด (Cut-off Date)
   - Freeze สต็อก (หยุดรับเข้า-เบิกจ่ายชั่วคราว) หรือใช้ Snapshot

2. **Generate Count Sheet / สร้างใบนับสินค้า**
   - ดึงรายการสินค้าตามขอบเขตที่กำหนด
   - พิมพ์ Count Sheet (Blind Count: ไม่แสดง System Qty)
   - แจก Count Sheet ให้ทีมนับ

3. **Perform Physical Count / ดำเนินการนับจริง**
   - ทีมนับสินค้าตาม Bin Location
   - สแกน Barcode และกรอกจำนวน
   - นับ 2 รอบ (Double Count) สำหรับสินค้ามูลค่าสูง

4. **Enter Actual Quantities / บันทึกจำนวนนับจริง**
   - บันทึกจำนวนที่นับได้ลงระบบ
   - ระบุ Batch/Serial ที่นับได้ (ถ้าใช้)
   - บันทึกหมายเหตุ (สินค้าเสียหาย, ตำแหน่งผิด)

5. **Compare System vs Actual / เปรียบเทียบระบบกับนับจริง**
   - ระบบคำนวณส่วนต่าง (Variance = System Qty − Actual Qty)
   - แสดงรายการที่มี Variance
   - คำนวณมูลค่าส่วนต่าง

6. **Investigate Variance / สอบสวนส่วนต่าง**
   - ตรวจสอบ Transaction ย้อนหลัง
   - ตรวจสอบ Bin Location ที่อาจวางผิดที่
   - นับซ้ำ (Recount) สำหรับรายการที่มี Variance มาก
   - บันทึกสาเหตุ (Damage, Theft, Miscount, System Error)

7. **Create Adjustment / สร้างรายการปรับปรุง**
   - สร้าง Stock Adjustment Document
   - ระบุประเภท: Increase (เพิ่ม) หรือ Decrease (ลด)
   - ระบุเหตุผลและเอกสารอ้างอิง

8. **Approve Adjustment / อนุมัติการปรับปรุง**
   - ส่งอนุมัติตาม Approval Matrix (ตามมูลค่า Variance)
   - Variance น้อย: Warehouse Manager อนุมัติ
   - Variance มาก: Finance Manager / Director อนุมัติ

9. **Update Stock in System / อัปเดตสต็อกในระบบ**
   - ปรับ On-Hand Qty ให้ตรงกับจำนวนนับจริง
   - อัปเดต Batch/Serial Records
   - บันทึก Stock Ledger

10. **Post to Accounting / ลงบัญชี**
    - **Stock Increase**: Dr. Inventory / Cr. Inventory Adjustment (Income)
    - **Stock Decrease**: Dr. Inventory Adjustment (Expense) / Cr. Inventory
    - สร้าง Journal Entry อัตโนมัติ

11. **Generate Audit Report / สร้างรายงานตรวจสอบ**
    - สรุปผลการนับ (จำนวนรายการนับ, Variance, มูลค่า)
    - รายงาน Variance Analysis
    - เก็บบันทึกสำหรับ Audit

---

### 6. Stock Valuation Flow / Flow การคำนวณมูลค่าสต็อก

```
┌─────────────────┐
│  Select         │
│  Valuation      │
│  Method         │
└────────┬────────┘
         │
    ┌────┴────────────┐
    │        │        │
    ▼        ▼        ▼
┌──────┐ ┌──────┐ ┌──────┐
│ FIFO │ │ LIFO │ │ Avg  │
│      │ │      │ │ Cost │
└──┬───┘ └──┬───┘ └──┬───┘
   │        │        │
   └────────┴────────┘
            │
            ▼
┌─────────────────┐
│  Collect Stock  │
│  Transactions   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Unit Cost      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  COGS           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Ending Stock   │
│  Value          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check NRV      │
│  (Net Realizable│
│  Value)         │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Cost  │  │NRV <    │
│≤ NRV │  │Cost      │
└──┬───┘  └──┬───────┘
   │         │
   │         ▼
   │  ┌─────────────────┐
   │  │  Write Down     │
   │  │  to NRV         │
   │  └────────┬────────┘
   │           │
   ▼           ▼
┌─────────────────┐
│  Generate       │
│  Valuation      │
│  Report         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Post to        │
│  Accounting     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Select Valuation Method / เลือกวิธีคำนวณมูลค่า**
   - **FIFO (First In, First Out)**: สินค้าที่ซื้อก่อนขายก่อน → ต้นทุนล็อตเก่าสุดหมดก่อน
   - **LIFO (Last In, First Out)**: สินค้าที่ซื้อหลังขายก่อน → ต้นทุนล็อตใหม่สุดหมดก่อน
   - **Weighted Average Cost**: ต้นทุนเฉลี่ยถ่วงน้ำหนัก → คำนวณใหม่ทุกครั้งที่รับเข้า

2. **Collect Stock Transactions / รวบรวม Transaction สต็อก**
   - ดึงข้อมูลการรับเข้า (Goods Receipt) พร้อมราคาต้นทุน
   - ดึงข้อมูลการเบิกจ่าย (Goods Issue)
   - ดึงข้อมูลการปรับปรุง (Adjustment)
   - เรียงลำดับตามวันที่และเวลา

3. **Calculate Unit Cost / คำนวณต้นทุนต่อหน่วย**
   - **FIFO**: ใช้ราคาต้นทุนของล็อตที่รับเข้าก่อน
   - **LIFO**: ใช้ราคาต้นทุนของล็อตที่รับเข้าล่าสุด
   - **Average**: (มูลค่ารวมคงเหลือ + มูลค่ารับเข้าใหม่) ÷ (จำนวนคงเหลือ + จำนวนรับเข้าใหม่)

4. **Calculate COGS / คำนวณต้นทุนสินค้าขาย**
   - คำนวณต้นทุนสินค้าที่ขายออกในงวด
   - COGS = Beginning Inventory + Purchases − Ending Inventory
   - แยกตาม Product / Category / Warehouse

5. **Calculate Ending Stock Value / คำนวณมูลค่าสต็อกคงเหลือ**
   - คำนวณมูลค่ารวมของสินค้าคงเหลือ
   - แยกตาม SKU / Category / Warehouse
   - เปรียบเทียบกับงวดก่อน

6. **Check NRV (Net Realizable Value) / ตรวจสอบมูลค่าสุทธิที่จะได้รับ**
   - NRV = ราคาขาย − ต้นทุนในการขาย
   - เปรียบเทียบ Cost กับ NRV
   - สินค้าต้องบันทึกมูลค่าด้วยราคาที่ต่ำกว่า (Lower of Cost or NRV)

7. **Write Down to NRV / ปรับลดมูลค่า**
   - คำนวณจำนวนที่ต้องปรับลด = Cost − NRV
   - สร้าง Revaluation Entry
   - Dr. Inventory Write-down Expense / Cr. Inventory Provision

8. **Generate Valuation Report / สร้างรายงานมูลค่าสต็อก**
   - Stock Valuation Summary (แยกตาม Category)
   - Stock Aging Report (วิเคราะห์อายุสินค้า)
   - COGS Report
   - Slow-Moving & Obsolete Inventory Report

9. **Post to Accounting / ลงบัญชี**
   - บันทึก COGS ใน P&L
   - บันทึกมูลค่าสต็อกใน Balance Sheet
   - บันทึก Write-down (ถ้ามี)
   - Reconcile กับ General Ledger

---

### 7. Reorder Point / Auto Replenishment Flow / Flow จุดสั่งซื้อซ้ำ / การเติมสต็อกอัตโนมัติ

```
┌─────────────────┐
│  Define Reorder │
│  Parameters     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Reorder    │
│  Level (ROL)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Safety     │
│  Stock (SS)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Lead Time  │
│  & EOQ          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Monitor Stock  │
│  Level          │
│  (Scheduled)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check: Stock   │
│  ≤ Reorder Lvl? │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│ Yes  │  │ No   │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Continue Monitoring
   │
   ▼
┌─────────────────┐
│  Auto Generate  │
│  Purchase Req   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review &       │
│  Approve PR     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Convert to     │
│  Purchase Order │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send PO to     │
│  Supplier       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Track &        │
│  Receive        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Define Reorder Parameters / กำหนดพารามิเตอร์การสั่งซื้อซ้ำ**
   - กำหนดค่าต่างๆ ที่ใช้ในการคำนวณ
   - สามารถกำหนดแยกตาม Item, Category, หรือ Warehouse

2. **Set Reorder Level (ROL) / กำหนดจุดสั่งซื้อซ้ำ**
   - ROL = (Average Daily Usage × Lead Time in Days) + Safety Stock
   - ปรับตาม Demand Pattern (Seasonal, Trend)
   - ตัวอย่าง: ใช้วันละ 10 ชิ้น, Lead Time 7 วัน, SS 20 → ROL = 90

3. **Set Safety Stock (SS) / กำหนดสต็อกสำรอง**
   - SS = Z × σ × √Lead Time (σ = Standard Deviation ของ Demand)
   - Z = Service Level Factor (95% = 1.65, 99% = 2.33)
   - ป้องกัน Stockout จาก Demand Variability และ Supply Variability

4. **Set Lead Time & EOQ / กำหนด Lead Time และปริมาณสั่งซื้อที่ประหยัด**
   - Lead Time = เวลาตั้งแต่สั่งซื้อจนถึงรับสินค้า
   - EOQ = √(2 × Annual Demand × Order Cost ÷ Holding Cost per Unit)
   - รองรับ Minimum Order Qty (MOQ) จาก Supplier

5. **Monitor Stock Level / ติดตามระดับสต็อก**
   - ระบบตรวจสอบอัตโนมัติ (Scheduled Job: ทุกชั่วโมง / ทุกวัน)
   - หรือตรวจสอบแบบ Real-time ทุกครั้งที่มีการเบิกจ่าย
   - Dashboard แสดง Stock Level เทียบ ROL

6. **Check: Stock ≤ Reorder Level? / ตรวจสอบสต็อกถึงจุดสั่งซื้อ?**
   - เปรียบเทียบ Available Qty กับ Reorder Level
   - ถ้า Available Qty ≤ ROL → Trigger Replenishment
   - ถ้ายังไม่ถึง → ติดตามต่อ

7. **Auto Generate Purchase Requisition / สร้างใบขอซื้ออัตโนมัติ**
   - สร้าง Purchase Requisition อัตโนมัติ
   - กำหนดจำนวนสั่งซื้อ = EOQ (หรือ Round Up ตาม MOQ)
   - เลือก Preferred Supplier อัตโนมัติ (ตาม Vendor Rating)

8. **Review & Approve PR / ตรวจสอบและอนุมัติใบขอซื้อ**
   - Procurement Team ตรวจสอบรายการ
   - รวม PR หลายรายการ (ถ้าเป็น Supplier เดียวกัน)
   - อนุมัติตาม Approval Matrix

9. **Convert to Purchase Order / แปลงเป็นใบสั่งซื้อ**
   - สร้าง PO จาก PR ที่อนุมัติแล้ว
   - ระบุราคา, เงื่อนไขการชำระ, วันที่คาดว่าจะได้รับ
   - ส่ง PO ให้ Supplier

10. **Track & Receive / ติดตามและรับสินค้า**
    - ติดตาม PO Status (Confirmed, Shipped, Delivered)
    - เมื่อสินค้ามาถึง → เข้า Goods Receipt Flow (Flow ที่ 2)
    - อัปเดต Stock Level กลับเป็นปกติ

---

### 8. Warehouse Management Flow / Flow การจัดการคลังสินค้า

```
┌─────────────────┐
│  Warehouse      │
│  Setup          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define Zones   │
│  & Areas        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Bin     │
│  Locations      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define         │
│  Put-away Rules │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define Pick    │
│  Strategy       │
└────────┬────────┘
         │
         ▼
┌──────────────────────────────────┐
│  Daily Operations                │
│                                  │
│  ┌──────┐ ┌──────┐ ┌──────┐    │
│  │Receive│ │Pick &│ │Replen│    │
│  │& Put  │ │Pack  │ │ish   │    │
│  │Away   │ │      │ │Bins  │    │
│  └──┬───┘ └──┬───┘ └──┬───┘    │
│     │        │        │         │
│     └────────┴────────┘         │
│              │                   │
└──────────────┼───────────────────┘
               │
               ▼
┌─────────────────┐
│  Cycle Count    │
│  (Scheduled)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Optimize       │
│  Layout         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  KPI & Report   │
│  Dashboard      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Warehouse Setup / ตั้งค่าคลังสินค้า**
   - สร้าง Warehouse Profile (ชื่อ, ที่อยู่, ประเภท)
   - กำหนดประเภทคลัง: Raw Material, Finished Goods, Cold Storage, Hazardous
   - ตั้งค่า Operating Hours, Capacity

2. **Define Zones & Areas / กำหนดโซนและพื้นที่**
   - **Receiving Zone**: พื้นที่รับสินค้า
   - **Storage Zone**: พื้นที่จัดเก็บ (แบ่งตาม Category, อุณหภูมิ, ความเร็วหมุนเวียน)
   - **Picking Zone**: พื้นที่หยิบสินค้า
   - **Packing Zone**: พื้นที่บรรจุ
   - **Shipping Zone**: พื้นที่จัดส่ง
   - **Quarantine Zone**: พื้นที่กักกัน (สินค้ารอตรวจ QC)

3. **Create Bin Locations / สร้างตำแหน่งจัดเก็บ**
   - รหัส Bin: `WH-ZONE-AISLE-RACK-LEVEL-BIN` (เช่น `WH01-A-01-03-02-001`)
   - กำหนดประเภท Bin (Storage, Pick Face, Bulk, Floor)
   - กำหนดข้อจำกัด (ขนาด, น้ำหนัก, ประเภทสินค้า)

4. **Define Put-away Rules / กำหนดกฎการจัดเก็บ**
   - Fixed Location: สินค้าแต่ละตัวมีตำแหน่งตายตัว
   - Random Location: จัดเก็บตำแหน่งว่างที่ใกล้ที่สุด
   - Zone-based: จัดเก็บตามโซนที่กำหนดไว้กับ Category
   - ABC-based: สินค้า A (เร็ว) อยู่ใกล้, C (ช้า) อยู่ไกล

5. **Define Pick Strategy / กำหนดกลยุทธ์การหยิบ**
   - **Single Order Pick**: หยิบทีละออเดอร์
   - **Batch Pick**: รวมหลายออเดอร์หยิบพร้อมกัน
   - **Wave Pick**: หยิบตามรอบเวลา (ทุก 1 ชม.)
   - **Zone Pick**: แบ่งพนักงานรับผิดชอบตามโซน
   - **FIFO/FEFO**: หยิบของเก่า/ใกล้หมดอายุก่อน

6. **Daily Operations / การปฏิบัติงานประจำวัน**
   - **Receive & Put Away**: รับสินค้าและจัดเก็บตาม Put-away Rules
   - **Pick & Pack**: หยิบสินค้าตาม Pick List, ตรวจสอบ, บรรจุ
   - **Replenish Bins**: เติมสินค้าจาก Bulk Storage ลง Pick Face เมื่อใกล้หมด

7. **Cycle Count / การนับสต็อกตามรอบ**
   - นับแบบ ABC: สินค้า A นับทุกเดือน, B ทุก 3 เดือน, C ทุก 6 เดือน
   - นับแบบ Zone: สลับโซนนับทุกสัปดาห์
   - ไม่ต้องหยุดคลังทำงาน (ต่างจาก Full Physical Count)

8. **Optimize Layout / ปรับปรุงผังคลัง**
   - วิเคราะห์ Heat Map การเคลื่อนไหวสินค้า
   - ย้ายสินค้า Fast-Moving ไปตำแหน่งที่เข้าถึงง่าย
   - ปรับ Slotting ตาม ABC Analysis

9. **KPI & Report Dashboard / แดชบอร์ด KPI และรายงาน**
   - **Space Utilization**: % การใช้พื้นที่คลัง
   - **Pick Accuracy**: % ความถูกต้องในการหยิบ
   - **Order Fulfillment Rate**: % การจัดส่งครบตามออเดอร์
   - **Inventory Turnover**: อัตราหมุนเวียนสต็อก
   - **Put-away Time**: เวลาเฉลี่ยในการจัดเก็บ
   - **Dock-to-Stock Time**: เวลาตั้งแต่รับสินค้าจนจัดเก็บเสร็จ

---

### 9. Batch / Serial Number Tracking Flow / Flow การติดตาม Batch / Serial Number

```
┌─────────────────┐
│  Item Config    │
│  (Batch/Serial) │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Batch │  │Serial│
│Track │  │Track │
└──┬───┘  └──┬───┘
   │         │
   └────┬────┘
        │
        ▼
┌─────────────────┐
│  Assign on      │
│  Goods Receipt  │
└────────┬────────┘
        │
        ▼
┌─────────────────┐
│  Record Mfg     │
│  Date & Expiry  │
└────────┬────────┘
        │
        ▼
┌─────────────────┐
│  Track Through  │
│  Operations     │
│  (Move/Issue/   │
│   Transfer)     │
└────────┬────────┘
        │
        ▼
┌─────────────────┐
│  Monitor        │
│  Expiry Dates   │
└────────┬────────┘
        │
   ┌────┴────┐
   │         │
   ▼         ▼
┌──────┐  ┌──────────┐
│OK    │  │Expiring  │
│      │  │Soon      │
└──┬───┘  └──┬───────┘
   │         │
   │         ▼
   │  ┌─────────────────┐
   │  │  Alert &        │
   │  │  FEFO Priority  │
   │  └────────┬────────┘
   │           │
   ▼           ▼
┌─────────────────┐
│  Full           │
│  Traceability   │
│  Log            │
└────────┬────────┘
        │
        ▼
┌─────────────────┐
│  Recall         │
│  Management     │
└────────┬────────┘
        │
        ▼
┌─────────────────┐
│  Trace Forward  │
│  / Backward     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Item Config / ตั้งค่าการติดตามสินค้า**
   - กำหนดว่าสินค้าต้องติดตามแบบ Batch หรือ Serial
   - **Batch Tracking**: สินค้าที่ผลิตเป็นล็อต (อาหาร, ยา, เคมี)
   - **Serial Tracking**: สินค้าที่ต้องติดตามทีละชิ้น (อิเล็กทรอนิกส์, เครื่องจักร)
   - สามารถตั้งค่า Mandatory หรือ Optional

2. **Assign on Goods Receipt / กำหนดเลขเมื่อรับสินค้า**
   - **Batch**: กำหนด Batch Number (Auto-generate หรือ Supplier's Batch)
   - **Serial**: สแกนหรือกรอก Serial Number ทีละชิ้น
   - เชื่อมโยงกับ PO และ Supplier

3. **Record Mfg Date & Expiry / บันทึกวันผลิตและวันหมดอายุ**
   - บันทึก Manufacturing Date
   - บันทึก Expiry Date (ถ้ามี)
   - คำนวณ Shelf Life Remaining
   - กำหนด Best Before Date (ถ้าต่างจาก Expiry)

4. **Track Through Operations / ติดตามผ่านกระบวนการต่างๆ**
   - ทุกการเคลื่อนไหวบันทึก Batch/Serial: Receipt → Storage → Transfer → Issue
   - บันทึก Warehouse, Bin Location ทุกจุดที่ผ่าน
   - บันทึกวันเวลาและผู้ดำเนินการ

5. **Monitor Expiry Dates / ติดตามวันหมดอายุ**
   - ระบบแจ้งเตือนล่วงหน้าก่อนหมดอายุ (เช่น 30, 60, 90 วัน)
   - สร้าง Expiry Dashboard แสดงสินค้าใกล้หมดอายุ
   - จัดลำดับความสำคัญ FEFO (First Expiry, First Out)

6. **Alert & FEFO Priority / แจ้งเตือนและจัดลำดับ FEFO**
   - สินค้าใกล้หมดอายุ → แจ้งเตือน Warehouse Manager
   - ปรับ Pick Priority ให้หยิบสินค้าใกล้หมดอายุก่อน
   - แนะนำ Markdown / Promotion สำหรับสินค้าที่ใกล้หมดอายุ

7. **Full Traceability Log / บันทึกการติดตามเต็มรูปแบบ**
   - บันทึกครบถ้วนทุก Touchpoint ตั้งแต่รับเข้าจนจ่ายออก
   - เก็บ Chain of Custody (ใคร, ทำอะไร, เมื่อไหร่, ที่ไหน)
   - รองรับ Regulatory Compliance (FDA, GMP, ISO)

8. **Recall Management / การจัดการเรียกคืนสินค้า**
   - ระบุ Batch/Serial ที่ต้องเรียกคืน
   - ค้นหาสินค้าที่เหลือในคลัง → กักกัน (Quarantine)
   - ค้นหาสินค้าที่ส่งออกไปแล้ว → แจ้งลูกค้า

9. **Trace Forward / Backward / ติดตามย้อนกลับ-ไปข้างหน้า**
   - **Forward Trace**: จาก Batch/Serial → หาว่าส่งให้ลูกค้ารายใดบ้าง
   - **Backward Trace**: จากลูกค้า/ปลายทาง → หาว่ามาจาก Batch/Serial ใด, Supplier ใด
   - ใช้สำหรับ Recall, Quality Issue Investigation, Audit

---

### 10. Multi-Warehouse Flow / Flow การจัดการหลายคลังสินค้า

```
┌─────────────────┐
│  Warehouse      │
│  Setup          │
│  (Multi-site)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define WH      │
│  Hierarchy      │
│  & Attributes   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Stock      │
│  per Location   │
└────────┬────────┘
         │
         ▼
┌──────────────────────────────────┐
│  Operations per Warehouse        │
│                                  │
│  ┌──────┐ ┌──────┐ ┌──────┐    │
│  │ WH-A │ │ WH-B │ │ WH-C │    │
│  │Stock │ │Stock │ │Stock │    │
│  └──┬───┘ └──┬───┘ └──┬───┘    │
│     │        │        │         │
│     └────────┴────────┘         │
│              │                   │
└──────────────┼───────────────────┘
               │
               ▼
┌─────────────────┐
│  Inter-WH       │
│  Transfer       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Stock          │
│  Consolidation  │
│  View           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Stock          │
│  Balancing      │
│  & Optimization │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Consolidated   │
│  Reports        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Warehouse Setup (Multi-site) / ตั้งค่าคลังสินค้า (หลายสาขา)**
   - สร้าง Warehouse แต่ละแห่ง (Main WH, Branch WH, 3PL WH)
   - กำหนดที่อยู่, พิกัด GPS, Contact Person
   - กำหนดประเภท: Owned, Leased, Third-party Logistics (3PL)

2. **Define WH Hierarchy & Attributes / กำหนดลำดับชั้นและคุณสมบัติ**
   - กำหนดลำดับชั้น: Company → Region → Warehouse → Zone → Bin
   - กำหนดคุณสมบัติ: Storage Capacity, Temperature Control, Special Handling
   - กำหนดสิทธิ์ (ผู้ใช้เห็น/จัดการได้เฉพาะคลังที่รับผิดชอบ)

3. **Set Stock per Location / กำหนดสต็อกแยกตามสาขา**
   - สต็อกแยกตาม Warehouse (On-Hand per WH)
   - Reorder Level แยกตาม Warehouse
   - Safety Stock แยกตาม Warehouse (ตาม Demand Pattern ของแต่ละสาขา)

4. **Operations per Warehouse / การดำเนินงานแต่ละคลัง**
   - แต่ละคลังมีการ Receive, Issue, Count แยกกัน
   - แต่ละคลังมี Staff, Equipment, Operating Hours ของตัวเอง
   - Transaction ทุกรายการระบุ Warehouse ที่เกี่ยวข้อง

5. **Inter-Warehouse Transfer / การโอนย้ายระหว่างคลัง**
   - ใช้ Stock Transfer Flow (Flow ที่ 4)
   - จัดการ In-Transit Stock ระหว่างคลัง
   - ถ้าข้ามนิติบุคคล → สร้าง Internal Invoice

6. **Stock Consolidation View / มุมมองสต็อกรวม**
   - แสดงสต็อกรวมทุกคลัง (Global Stock View)
   - Drill-down ดูแยกตาม Warehouse → Zone → Bin
   - แสดง Available to Promise (ATP) รวมทุกคลัง

7. **Stock Balancing & Optimization / การปรับสมดุลและเพิ่มประสิทธิภาพสต็อก**
   - วิเคราะห์ Demand Pattern แต่ละสาขา
   - แนะนำการกระจายสินค้า (Redistribution)
   - ลด Overstock ที่สาขาหนึ่ง, เติม Understock ที่อีกสาขา
   - คำนวณ Optimal Stock Level ตาม Service Level Target

8. **Consolidated Reports / รายงานรวม**
   - **Stock Summary Report**: สต็อกรวมทุกคลัง แยกตาม Item
   - **Warehouse Comparison Report**: เปรียบเทียบ KPI แต่ละคลัง
   - **Transfer Summary Report**: สรุปการโอนย้ายระหว่างคลัง
   - **Demand Fulfillment Report**: วิเคราะห์ความสามารถในการตอบสนอง Demand แต่ละสาขา
   - **Cost Allocation Report**: ต้นทุนแยกตามคลัง

---

## 📝 Notes / หมายเหตุ

### Best Practices / วิธีปฏิบัติที่ดี

- **Data Accuracy**: ความถูกต้องของข้อมูลเป็นหัวใจสำคัญ ทุก Transaction ต้องบันทึก Real-time
- **FIFO/FEFO Compliance**: บังคับใช้ FIFO/FEFO สำหรับสินค้ามีวันหมดอายุเพื่อลด Waste
- **Cycle Count**: นับสต็อกตามรอบ (Cycle Count) ดีกว่ารอนับทั้งคลังปีละครั้ง
- **Approval Workflow**: ใช้ Approval Workflow สำหรับ Adjustment, Transfer, Write-off
- **Audit Trail**: บันทึก Audit Trail ทุกการเปลี่ยนแปลง (ใคร, ทำอะไร, เมื่อไหร่)
- **ABC Analysis**: จัดประเภทสินค้า A/B/C เพื่อจัดลำดับความสำคัญในการบริหาร

### Barcode / RFID Integration / การเชื่อมต่อ Barcode / RFID

- **Barcode**: ใช้สำหรับ Item Identification, Bin Location, Pick Verification
- **QR Code**: เก็บข้อมูลเพิ่มเติม (Batch, Expiry, Supplier)
- **RFID**: ใช้สำหรับ Real-time Tracking, Automated Inventory Count, Anti-theft
- **Mobile Scanner**: รองรับ Handheld Scanner และ Smartphone Camera
- **Printer Integration**: พิมพ์ Label อัตโนมัติเมื่อรับสินค้าเข้า

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- ใช้ **Batch Processing** สำหรับ Stock Valuation, Reorder Check, Report Generation
- ใช้ **Database Index** บน SKU, Barcode, Batch No., Serial No., Warehouse ID, Bin Location
- ใช้ **Cache** สำหรับ Item Master, Stock Balance, Bin Availability
- ใช้ **Queue** สำหรับ Stock Ledger Entry, Accounting Posting, Notification
- ใช้ **Partitioning** แบ่ง Table ตาม Warehouse หรือ Date Range สำหรับข้อมูลจำนวนมาก
- ใช้ **Read Replica** สำหรับ Report Query เพื่อไม่ให้กระทบ Transactional Database

### Integration Points / จุดเชื่อมต่อระบบอื่น

- **Procurement / จัดซื้อ**: PO → Goods Receipt, Auto PR → PO
- **Sales / ขาย**: Sales Order → Stock Issue, Stock Check → ATP
- **Manufacturing / ผลิต**: BOM → Raw Material Issue, Production → Finished Goods Receipt
- **Accounting / บัญชี**: Stock Valuation → GL, COGS → P&L, Inventory → Balance Sheet
- **E-commerce**: Real-time Stock Sync, Multi-channel Inventory
- **Logistics / Shipping**: Delivery Note, Tracking, 3PL Integration
- **Quality Management**: Incoming QC, In-process QC, Outgoing QC

---

**Last Updated:** February 24, 2026
