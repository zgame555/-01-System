# ERP System Flow / Flow ระบบ ERP

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ ERP ครอบคลุมกระบวนการสำคัญต่างๆ ตั้งแต่การจัดการสินค้า การขาย การจัดซื้อ การผลิต การเงิน และทรัพยากรบุคคล

---

## 🔄 Core Flows / Flow หลัก

### 1. Sales Order to Invoice Flow / Flow จากใบสั่งขายถึงใบแจ้งหนี้

```
┌─────────────────┐
│  Customer       │
│  Inquiry        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Sales   │
│  Quotation      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Quote     │
│  to Customer    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Accept│ │Reject │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Close Quotation
   │
   ▼
┌─────────────────┐
│  Convert to     │
│  Sales Order    │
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
┌──────┐  ┌──────┐
│In Stock│ │Out of│
│        │ │Stock │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Create Purchase Order
   │                └──► Wait for Stock
   │
   ▼
┌─────────────────┐
│  Reserve Stock  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Confirm        │
│  Sales Order    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create         │
│  Delivery Note  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Pick & Pack    │
│  Items          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Dispatch       │
│  Goods          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Sales   │
│  Invoice        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Stock   │
│  (Goods Issue)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Post to        │
│  Accounting     │
│  (AR Entry)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Invoice   │
│  to Customer    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Customer Inquiry / คำถามจากลูกค้า**

   - ลูกค้าสอบถามสินค้า/บริการ
   - ตรวจสอบราคา
   - ตรวจสอบสต็อก

2. **Create Sales Quotation / สร้างใบเสนอราคา**

   - เลือกสินค้า/บริการ
   - กำหนดราคา (ตาม Price List)
   - คำนวณส่วนลด
   - คำนวณภาษี
   - คำนวณยอดรวม

3. **Send Quote to Customer / ส่งใบเสนอราคาให้ลูกค้า**

   - ส่ง Email
   - ส่ง PDF
   - ตั้งวันหมดอายุ

4. **Accept/Reject / ยอมรับ/ปฏิเสธ**

   - ถ้า Accept: แปลงเป็น Sales Order
   - ถ้า Reject: ปิด Quotation

5. **Convert to Sales Order / แปลงเป็นใบสั่งขาย**

   - คัดลอกข้อมูลจาก Quotation
   - ตั้งค่า Status = Draft
   - กำหนด Delivery Date

6. **Check Stock Availability / ตรวจสอบสต็อก**

   - ตรวจสอบ Available Stock
   - ตรวจสอบ Reserved Stock
   - ตรวจสอบ Reorder Level

7. **Reserve Stock / จองสต็อก**

   - Lock จำนวนสินค้า
   - อัปเดต Reserved Stock

8. **Confirm Sales Order / ยืนยันใบสั่งขาย**

   - อนุมัติ Sales Order
   - ตั้งค่า Status = Confirmed

9. **Create Delivery Note / สร้างใบส่งของ**

   - สร้าง Delivery Note Number
   - กำหนด Shipping Address
   - กำหนด Shipping Method

10. **Pick & Pack Items / หยิบและบรรจุสินค้า**

    - Warehouse Staff หยิบสินค้า
    - บรรจุสินค้า
    - อัปเดต Delivery Note

11. **Dispatch Goods / ส่งมอบสินค้า**

    - ส่งสินค้าออก
    - อัปเดต Shipping Status
    - บันทึก Tracking Number

12. **Create Sales Invoice / สร้างใบแจ้งหนี้ขาย**

    - สร้าง Invoice Number
    - คัดลอกข้อมูลจาก Delivery Note
    - คำนวณยอดรวม

13. **Update Stock (Goods Issue) / อัปเดตสต็อก (จ่ายสินค้า)**

    - ลด Stock Quantity
    - อัปเดต Stock Ledger
    - คำนวณ Cost of Goods Sold (COGS)

14. **Post to Accounting (AR Entry) / บันทึกบัญชี (บัญชีลูกหนี้)**

    - สร้าง Journal Entry
    - Debit: Accounts Receivable
    - Credit: Sales Revenue
    - Credit: Tax Payable

15. **Send Invoice to Customer / ส่งใบแจ้งหนี้ให้ลูกค้า**
    - ส่ง Email
    - ส่ง PDF
    - อัปเดต Payment Terms

---

### 2. Purchase Order to Payment Flow / Flow จากใบสั่งซื้อถึงการชำระเงิน

```
┌─────────────────┐
│  Material       │
│  Requirement    │
│  Identified     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create         │
│  Purchase       │
│  Requisition    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Approval       │
│  Process        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Approve│ │Reject│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Close Requisition
   │
   ▼
┌─────────────────┐
│  Create RFQ     │
│  (Request for   │
│   Quotation)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send RFQ to    │
│  Suppliers      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Receive        │
│  Quotations     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Compare        │
│  Quotations     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select         │
│  Supplier       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create         │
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
│  Receive Goods  │
│  (GRN)          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Quality Check  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │ │Fail   │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Return to Supplier
   │
   ▼
┌─────────────────┐
│  Update Stock   │
│  (Goods Receipt)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Receive        │
│  Purchase       │
│  Invoice        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Match PO, GRN, │
│  Invoice        │
│  (3-Way Match)  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Match │ │Mismatch│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Resolve Discrepancy
   │
   ▼
┌─────────────────┐
│  Post to        │
│  Accounting     │
│  (AP Entry)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Schedule       │
│  Payment        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Process        │
│  Payment        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update AP      │
│  Status         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Material Requirement Identified / ระบุความต้องการวัสดุ**

   - จาก MRP (Material Requirements Planning)
   - จาก Reorder Level
   - จาก Manual Request

2. **Create Purchase Requisition / สร้างใบขอซื้อ**

   - ระบุสินค้าที่ต้องการ
   - ระบุจำนวน
   - ระบุวันที่ต้องการ

3. **Approval Process / กระบวนการอนุมัติ**

   - ส่งให้ Manager อนุมัติ
   - ตรวจสอบ Budget
   - ตรวจสอบ Authorization

4. **Create RFQ / สร้างใบขอใบเสนอราคา**

   - ส่ง RFQ ไปยังหลาย Suppliers
   - กำหนด Deadline

5. **Receive Quotations / รับใบเสนอราคา**

   - รับ Quotations จาก Suppliers
   - บันทึกข้อมูล

6. **Compare Quotations / เปรียบเทียบใบเสนอราคา**

   - เปรียบเทียบราคา
   - เปรียบเทียบคุณภาพ
   - เปรียบเทียบเงื่อนไข

7. **Select Supplier / เลือก Supplier**

   - เลือก Supplier ที่เหมาะสม
   - บันทึกเหตุผล

8. **Create Purchase Order / สร้างใบสั่งซื้อ**

   - สร้าง PO Number
   - กำหนด Delivery Date
   - กำหนด Payment Terms

9. **Send PO to Supplier / ส่ง PO ให้ Supplier**

   - ส่ง Email
   - ส่ง PDF
   - ตั้งค่า Status = Sent

10. **Receive Goods (GRN) / รับสินค้า (ใบรับสินค้า)**

    - รับสินค้าจาก Supplier
    - สร้าง GRN (Goods Receipt Note)
    - ตรวจสอบจำนวน

11. **Quality Check / ตรวจสอบคุณภาพ**

    - ตรวจสอบคุณภาพสินค้า
    - ตรวจสอบ Spec

12. **Update Stock (Goods Receipt) / อัปเดตสต็อก (รับสินค้า)**

    - เพิ่ม Stock Quantity
    - อัปเดต Stock Ledger
    - คำนวณ Average Cost

13. **Receive Purchase Invoice / รับใบแจ้งหนี้ซื้อ**

    - รับ Invoice จาก Supplier
    - บันทึกข้อมูล

14. **3-Way Match / การจับคู่ 3 ทาง**

    - เปรียบเทียบ PO, GRN, Invoice
    - ตรวจสอบจำนวน
    - ตรวจสอบราคา

15. **Post to Accounting (AP Entry) / บันทึกบัญชี (บัญชีเจ้าหนี้)**

    - สร้าง Journal Entry
    - Debit: Inventory/Expense
    - Debit: Tax Input
    - Credit: Accounts Payable

16. **Schedule Payment / กำหนดการชำระเงิน**

    - ตรวจสอบ Payment Terms
    - กำหนด Payment Date

17. **Process Payment / ประมวลผลการชำระเงิน**
    - สร้าง Payment Voucher
    - Debit: Accounts Payable
    - Credit: Bank/Cash
    - อัปเดต Payment Status

---

### 3. Production/Manufacturing Flow / Flow การผลิต

```
┌─────────────────┐
│  Sales Order    │
│  / Forecast     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Run MRP        │
│  (Material      │
│   Requirements  │
│   Planning)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Material │
│  Availability   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Enough│ │Not   │
│      │ │Enough│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Create Purchase Requisition
   │
   ▼
┌─────────────────┐
│  Create Work    │
│  Order          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select BOM     │
│  (Bill of       │
│   Materials)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Issue Raw      │
│  Materials      │
│  (Material      │
│   Requisition)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Stock   │
│  (Goods Issue)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Start          │
│  Production     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Record Time    │
│  & Labor        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Quality Check  │
│  (In-Process)   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │ │Fail   │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Rework/Scrap
   │
   ▼
┌─────────────────┐
│  Complete       │
│  Production     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Receive        │
│  Finished Goods │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Stock   │
│  (Goods Receipt)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Production Cost│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Post to        │
│  Accounting     │
│  (Cost          │
│   Accounting)   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Sales Order / Forecast / ใบสั่งขาย / พยากรณ์**

   - รับความต้องการจาก Sales Order
   - หรือจาก Forecast

2. **Run MRP / รัน MRP**

   - คำนวณความต้องการวัสดุ
   - ตรวจสอบสต็อกคงเหลือ
   - สร้าง Material Requirements

3. **Check Material Availability / ตรวจสอบวัสดุ**

   - ตรวจสอบ Available Stock
   - ตรวจสอบ Reserved Stock

4. **Create Work Order / สร้างใบสั่งผลิต**

   - สร้าง Work Order Number
   - กำหนด Production Item
   - กำหนด Quantity
   - กำหนด Start/End Date

5. **Select BOM / เลือก BOM**

   - เลือก Bill of Materials
   - ตรวจสอบ BOM Version

6. **Issue Raw Materials / เบิกวัตถุดิบ**

   - สร้าง Material Requisition
   - เบิกวัตถุดิบตาม BOM
   - อัปเดต Stock

7. **Start Production / เริ่มผลิต**

   - เริ่ม Work Order
   - บันทึก Start Time

8. **Record Time & Labor / บันทึกเวลาและแรงงาน**

   - บันทึกเวลาทำงาน
   - บันทึก Labor Cost
   - บันทึก Machine Time

9. **Quality Check (In-Process) / ตรวจสอบคุณภาพ (ระหว่างผลิต)**

   - ตรวจสอบคุณภาพระหว่างผลิต
   - บันทึกผลการตรวจสอบ

10. **Complete Production / เสร็จสิ้นการผลิต**

    - บันทึก End Time
    - บันทึก Quantity Produced
    - บันทึก Scrap/Waste

11. **Receive Finished Goods / รับสินค้าสำเร็จรูป**

    - สร้าง Goods Receipt
    - รับสินค้าสำเร็จรูปเข้าคลัง

12. **Update Stock (Goods Receipt) / อัปเดตสต็อก (รับสินค้า)**

    - เพิ่ม Finished Goods Stock
    - อัปเดต Stock Ledger

13. **Calculate Production Cost / คำนวณต้นทุนการผลิต**

    - Material Cost
    - Labor Cost
    - Overhead Cost
    - Total Production Cost

14. **Post to Accounting (Cost Accounting) / บันทึกบัญชี (บัญชีต้นทุน)**
    - Debit: Finished Goods Inventory
    - Credit: Work in Process (WIP)
    - Credit: Material Cost
    - Credit: Labor Cost
    - Credit: Overhead Cost

---

### 4. Inventory Management Flow / Flow การจัดการสต็อก

```
┌─────────────────┐
│  Stock          │
│  Transaction    │
│  (Receipt/Issue)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Transaction    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Stock    │
│  Balance        │
│  (for Issue)    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Enough│ │Not   │
│      │ │Enough│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Return Error / Create PO
   │
   ▼
┌─────────────────┐
│  Update Stock   │
│  Quantity       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Valuation      │
│  (FIFO/LIFO/    │
│   Average)      │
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
│  Check Reorder  │
│  Level          │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Below │ │Above │
│Level │ │Level │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Do Nothing
   │
   ▼
┌─────────────────┐
│  Create         │
│  Purchase       │
│  Requisition    │
│  (Auto)         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Stock Transaction / ธุรกรรมสต็อก**

   - Goods Receipt (รับสินค้า)
   - Goods Issue (จ่ายสินค้า)
   - Stock Transfer (โอนสต็อก)
   - Stock Adjustment (ปรับสต็อก)

2. **Validate Transaction / ตรวจสอบธุรกรรม**

   - ตรวจสอบ Item Code
   - ตรวจสอบ Warehouse
   - ตรวจสอบ Quantity

3. **Check Stock Balance / ตรวจสอบยอดสต็อก** (สำหรับ Issue)

   - ตรวจสอบ Available Stock
   - ตรวจสอบ Reserved Stock

4. **Update Stock Quantity / อัปเดตจำนวนสต็อก**

   - เพิ่ม (Receipt)
   - ลด (Issue)

5. **Calculate Valuation / คำนวณมูลค่า**

   - FIFO (First In First Out)
   - LIFO (Last In First Out)
   - Average Cost
   - Moving Average

6. **Update Stock Ledger / อัปเดตบัญชีสต็อก**

   - บันทึก Stock Ledger Entry
   - บันทึก Batch/Serial Number (ถ้ามี)

7. **Check Reorder Level / ตรวจสอบจุดสั่งซื้อใหม่**

   - เปรียบเทียบกับ Reorder Level
   - เปรียบเทียบกับ Safety Stock

8. **Create Purchase Requisition (Auto) / สร้างใบขอซื้อ (อัตโนมัติ)**
   - สร้าง PR อัตโนมัติ
   - กำหนด Reorder Quantity

---

### 5. Accounting & Financial Flow / Flow การบัญชีและการเงิน

```
┌─────────────────┐
│  Business       │
│  Transaction    │
│  Occurs         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Source  │
│  Document       │
│  (Invoice/PO)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auto Create    │
│  Journal Entry  │
│  (if enabled)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Manual Journal │
│  Entry          │
│  (if needed)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Entry          │
│  (Debit = Credit)│
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │ │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Return Error
   │
   ▼
┌─────────────────┐
│  Approval       │
│  Process        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Approve│ │Reject│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Return for Correction
   │
   ▼
┌─────────────────┐
│  Post Entry     │
│  to GL          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Account │
│  Balances       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Reports        │
│  - Trial Balance│
│  - P&L          │
│  - Balance Sheet│
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Business Transaction Occurs / เกิดธุรกรรมทางธุรกิจ**

   - ขายสินค้า
   - ซื้อสินค้า
   - จ่ายค่าใช้จ่าย
   - รับเงิน

2. **Create Source Document / สร้างเอกสารต้นฉบับ**

   - Sales Invoice
   - Purchase Invoice
   - Payment Voucher
   - Receipt Voucher

3. **Auto Create Journal Entry / สร้าง Journal Entry อัตโนมัติ**

   - ถ้าเปิดใช้งาน Auto Posting
   - สร้าง Journal Entry จาก Source Document

4. **Manual Journal Entry / Journal Entry แบบ Manual**

   - สร้าง Journal Entry เอง
   - สำหรับธุรกรรมที่ไม่มี Source Document

5. **Validate Entry / ตรวจสอบ Entry**

   - ตรวจสอบว่า Debit = Credit
   - ตรวจสอบ Account Codes
   - ตรวจสอบ Amounts

6. **Approval Process / กระบวนการอนุมัติ**

   - ส่งให้ Approver
   - ตรวจสอบ Authorization

7. **Post Entry to GL / บันทึก Entry ไปยัง GL**

   - Post Journal Entry
   - อัปเดต General Ledger

8. **Update Account Balances / อัปเดตยอดบัญชี**

   - อัปเดต Account Balances
   - อัปเดต Sub-ledgers

9. **Generate Reports / สร้างรายงาน**
   - Trial Balance
   - Profit & Loss Statement
   - Balance Sheet
   - Cash Flow Statement

---

### 6. Payroll Processing Flow / Flow การประมวลผลเงินเดือน

```
┌─────────────────┐
│  Payroll Period │
│  Starts         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Collect        │
│  Attendance     │
│  Data           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Collect Leave  │
│  Data           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Working Days   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Earnings       │
│  - Basic Salary │
│  - Overtime     │
│  - Allowances   │
│  - Bonuses      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Deductions     │
│  - Tax          │
│  - Social       │
│    Security     │
│  - Provident    │
│    Fund         │
│  - Loans        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate Net  │
│  Pay            │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Salary Slips   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Approval       │
│  Process        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Approve│ │Reject│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Return for Correction
   │
   ▼
┌─────────────────┐
│  Process        │
│  Payment        │
│  (Bank Transfer)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Post to        │
│  Accounting     │
│  (Payroll       │
│   Entries)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Salary    │
│  Slips to       │
│  Employees      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Payroll Period Starts / เริ่มงวดเงินเดือน**

   - กำหนด Payroll Period
   - กำหนด Cut-off Date

2. **Collect Attendance Data / รวบรวมข้อมูลการเข้างาน**

   - ดึงข้อมูลจาก Attendance System
   - คำนวณ Working Days
   - คำนวณ Overtime Hours

3. **Collect Leave Data / รวบรวมข้อมูลการลา**

   - ดึงข้อมูลการลา
   - คำนวณ Leave Balance

4. **Calculate Working Days / คำนวณวันทำงาน**

   - Total Working Days
   - Present Days
   - Absent Days

5. **Calculate Earnings / คำนวณรายได้**

   - Basic Salary (ตาม Working Days)
   - Overtime Pay
   - Allowances
   - Bonuses
   - Incentives

6. **Calculate Deductions / คำนวณรายการหัก**

   - Tax (ตาม Tax Table)
   - Social Security
   - Provident Fund
   - Loan Deductions
   - Advances

7. **Calculate Net Pay / คำนวณเงินเดือนสุทธิ**

   - Gross Pay - Total Deductions

8. **Generate Salary Slips / สร้างสลิปเงินเดือน**

   - สร้าง Salary Slip สำหรับแต่ละ Employee
   - รวมรายละเอียด Earnings & Deductions

9. **Approval Process / กระบวนการอนุมัติ**

   - ส่งให้ HR Manager อนุมัติ
   - ตรวจสอบความถูกต้อง

10. **Process Payment / ประมวลผลการชำระเงิน**

    - สร้าง Bank Transfer File
    - ส่งไปยัง Bank
    - อัปเดต Payment Status

11. **Post to Accounting / บันทึกบัญชี**

    - Debit: Salary Expense
    - Credit: Bank
    - Credit: Tax Payable
    - Credit: Social Security Payable

12. **Send Salary Slips to Employees / ส่งสลิปเงินเดือนให้พนักงาน**
    - ส่ง Email
    - ส่ง PDF
    - อัปเดต Employee Portal

---

## 📊 Reporting Flows / Flow การรายงาน

### Financial Report Generation Flow / Flow การสร้างรายงานการเงิน

```
┌─────────────────┐
│  User Requests  │
│  Report         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Report  │
│  Type           │
│  - P&L          │
│  - Balance Sheet│
│  - Cash Flow    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Filters    │
│  - Date Range   │
│  - Company      │
│  - Cost Center  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Query GL       │
│  Data           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Balances       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Report         │
│  (Format)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Export         │
│  (PDF/Excel)    │
└─────────────────┘
```

---

## 📝 Notes / หมายเหตุ

### Best Practices / วิธีปฏิบัติที่ดี

- **Document Control**: ควบคุมเอกสารทุกฉบับด้วย Numbering Series
- **Approval Workflow**: ใช้ Approval Workflow สำหรับเอกสารสำคัญ
- **Audit Trail**: บันทึก Audit Trail ทุกการเปลี่ยนแปลง
- **Period Closing**: ปิดงวดบัญชีอย่างถูกต้อง

### Integration Points / จุดเชื่อมต่อ

- **E-commerce**: เชื่อมต่อกับ E-commerce Platform
- **Payment Gateway**: เชื่อมต่อกับ Payment Gateway
- **Banking**: เชื่อมต่อกับ Banking System
- **Tax System**: เชื่อมต่อกับ Tax System

### Performance Optimization / การเพิ่มประสิทธิภาพ

- ใช้ Batch Processing สำหรับงานที่ใช้เวลานาน
- ใช้ Index สำหรับ Database Queries
- ใช้ Cache สำหรับข้อมูลที่เข้าถึงบ่อย
- ใช้ Background Jobs สำหรับงานที่ต้องรอ

---

**Last Updated:** January 21, 2025
