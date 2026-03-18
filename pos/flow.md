# POS (Point of Sale) System Flow / Flow ระบบ POS

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ POS (Point of Sale) ครอบคลุมกระบวนการขายสินค้า การรับชำระเงิน การคืนสินค้า/เปลี่ยนสินค้า การปิดยอดประจำวัน การซิงค์สินค้าคงคลัง การจัดการลูกค้า การจัดการหลายสาขา และโหมดออฟไลน์

> **หมายเหตุ:** ระบบ POS ต้องรองรับการเชื่อมต่อฮาร์ดแวร์ (เครื่องพิมพ์ใบเสร็จ, เครื่องสแกนบาร์โค้ด, ลิ้นชักเก็บเงิน) และปฏิบัติตามมาตรฐาน PCI DSS สำหรับการรับชำระด้วยบัตร

---

## 🔄 Core Flows / Flow หลัก

### 1. Sale Transaction Flow / Flow การขายสินค้า

```
┌─────────────────┐
│  Start New      │
│  Transaction    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Scan Item /    │
│  Enter SKU      │
│  (Barcode       │
│   Scanner)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Price Lookup   │
│  - Product DB   │
│  - Check Price  │
│  - Check Stock  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Found │  │Not   │
│      │  │Found │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Show "Item Not Found" Error
   │
   ▼
┌─────────────────┐
│  Add to Cart    │
│  - Item Name    │
│  - Quantity     │
│  - Unit Price   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  More Items?    │
│  ┌─Yes──► Loop  │
│  │       Back   │
│  └─No───┐      │
└──────────┼──────┘
           │
           ▼
┌─────────────────┐
│  Apply Discount │
│  - Coupon Code  │
│  - Member Disc. │
│  - Promo Auto   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate Tax  │
│  - VAT 7%       │
│  - Tax Exempt?  │
│  - Tax Included │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Display Total  │
│  - Subtotal     │
│  - Discount     │
│  - Tax          │
│  - Grand Total  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Payment │
│  Method         │
│  ──► Flow 2     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Print Receipt  │
│  - Receipt No.  │
│  - Items Detail │
│  - Payment Info │
│  - Tax Invoice  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update         │
│  Inventory      │
│  (Real-time)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Transaction    │
│  Complete       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Start New Transaction / เริ่มธุรกรรมใหม่**
   - พนักงานกดเริ่มรายการขายใหม่
   - ระบบสร้าง Transaction ID อัตโนมัติ
   - บันทึก Cashier ID, Register ID, Timestamp

2. **Scan Item / สแกนสินค้า**
   - สแกนบาร์โค้ด / QR Code ผ่านเครื่องสแกน
   - หรือพิมพ์ SKU / ค้นหาชื่อสินค้า
   - รองรับการสแกนหลายรายการต่อเนื่อง

3. **Price Lookup / ค้นหาราคา**
   - ดึงข้อมูลสินค้าจาก Product Database
   - ตรวจสอบราคาปัจจุบัน (อาจมีราคาโปรโมชั่น)
   - ตรวจสอบสต็อกคงเหลือ ณ สาขานั้น
   - ถ้าไม่พบสินค้า → แจ้ง Error "Item Not Found"

4. **Add to Cart / เพิ่มลงตะกร้า**
   - แสดงรายการสินค้าในหน้าจอ
   - ปรับจำนวนได้ (เพิ่ม/ลด/ลบ)
   - คำนวณราคารวมของแต่ละรายการ

5. **Apply Discount / ใช้ส่วนลด**
   - ใส่รหัสคูปอง (Coupon Code)
   - ส่วนลดสมาชิก (Member Discount) คำนวณอัตโนมัติ
   - โปรโมชั่นที่ตั้งไว้ในระบบ (ซื้อ 1 แถม 1, ส่วนลด %)
   - ส่วนลดจากพนักงานขาย (ต้องมีสิทธิ์)

6. **Calculate Tax / คำนวณภาษี**
   - คำนวณ VAT 7% (หรือตามอัตราภาษีที่ตั้งค่า)
   - ตรวจสอบสินค้ายกเว้นภาษี
   - รองรับ Tax Included / Tax Excluded

7. **Display Total / แสดงยอดรวม**
   - แสดง Subtotal (ก่อนส่วนลดและภาษี)
   - แสดง Discount Amount
   - แสดง Tax Amount
   - แสดง Grand Total

8. **Select Payment / เลือกวิธีชำระเงิน**
   - ไปยัง Flow ที่ 2 (Payment Processing)

9. **Print Receipt / พิมพ์ใบเสร็จ**
   - ส่งคำสั่งพิมพ์ไปยัง Receipt Printer
   - รวมรายละเอียดสินค้า, ราคา, ส่วนลด, ภาษี
   - รองรับ E-Receipt (ส่งทางอีเมล / SMS)

10. **Update Inventory / อัปเดตสินค้าคงคลัง**
    - หักจำนวนสินค้าจากสต็อกทันที
    - ซิงค์กับ Inventory System (Flow 5)

---

### 2. Payment Processing Flow / Flow การรับชำระเงิน

```
┌─────────────────┐
│  Select Payment │
│  Method         │
└────────┬────────┘
         │
    ┌────┼────────────┬──────────┬──────────┐
    │    │            │          │          │
    ▼    ▼            ▼          ▼          ▼
┌──────┐┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐
│ Cash ││ Card │ │  QR  │ │E-Wal-│ │Split │
│      ││      │ │      │ │ let  │ │Pay   │
└──┬───┘└──┬───┘ └──┬───┘ └──┬───┘ └──┬───┘
   │       │        │        │        │
   ▼       ▼        ▼        ▼        ▼
┌──────┐┌───────┐┌───────┐┌───────┐┌───────┐
│Enter ││Swipe/ ││Generate││Select ││Select │
│Amount││Tap/   ││QR Code ││Wallet ││Methods│
│Recv'd││Insert ││        ││       ││& Amt  │
└──┬───┘└──┬────┘└──┬────┘└──┬────┘└──┬────┘
   │       │        │        │        │
   ▼       ▼        ▼        ▼        │
┌──────┐┌───────┐┌───────┐┌───────┐   │
│Calc  ││Payment││Customer││Payment│   │
│Change││Gateway││Scan & ││Gateway│   │
│      ││Auth   ││Pay    ││Auth   │   │
└──┬───┘└──┬────┘└──┬────┘└──┬────┘   │
   │       │        │        │        │
   │  ┌────┴────┐   │   ┌────┴────┐   │
   │  │         │   │   │         │   │
   │  ▼         ▼   │   ▼         ▼   │
   │┌──────┐┌──────┐│ ┌──────┐┌──────┐│
   ││Appro-││Decli-│││Appro-││Decli-││
   ││ved  ││ned   │││ved  ││ned   ││
   │└──┬───┘└──┬───┘│ └──┬───┘└──┬───┘│
   │   │       │    │    │       │    │
   │   │    Retry/  │    │    Retry/  │
   │   │    Cancel  │    │    Cancel  │
   │   │            │    │           │
   └───┴────────────┴────┴───────────┘
         │
         ▼
┌─────────────────┐
│  Payment        │
│  Confirmed      │
│  - Txn ID       │
│  - Amount       │
│  - Method       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Open Cash      │
│  Drawer (Cash)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Record Payment │
│  in Ledger      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Select Payment Method / เลือกวิธีชำระเงิน**
   - Cash (เงินสด)
   - Card (บัตรเครดิต / บัตรเดบิต)
   - QR Payment (PromptPay, Thai QR)
   - E-Wallet (TrueMoney, Rabbit LINE Pay, ShopeePay)
   - Split Payment (ชำระหลายวิธีรวมกัน)

2. **Cash Payment / ชำระด้วยเงินสด**
   - พนักงานกรอกจำนวนเงินที่รับ
   - ระบบคำนวณเงินทอนอัตโนมัติ
   - สั่งเปิดลิ้นชักเก็บเงิน (Cash Drawer)
   - บันทึกยอดเงินสดเข้าลิ้นชัก

3. **Card Payment / ชำระด้วยบัตร**
   - Swipe / Tap (Contactless) / Insert บัตร
   - ส่งข้อมูลไปยัง Payment Gateway
   - รอ Authorization จากธนาคาร
   - Approved → บันทึก Approval Code
   - Declined → แจ้งเหตุผล, ลองใหม่หรือเปลี่ยนวิธี

4. **QR Payment / ชำระด้วย QR Code**
   - ระบบสร้าง QR Code (PromptPay / Thai QR Standard)
   - ลูกค้าสแกน QR ผ่าน Mobile Banking
   - ระบบรอ Callback ยืนยันการชำระ (Polling / Webhook)
   - Timeout 5 นาที → ยกเลิกอัตโนมัติ

5. **E-Wallet Payment / ชำระด้วย E-Wallet**
   - เลือก Wallet Provider
   - ส่ง Payment Request ผ่าน API
   - ลูกค้ายืนยันบน App
   - รอ Authorization Response

6. **Split Payment / ชำระหลายวิธี**
   - เลือกวิธีชำระที่ 1 + กรอกจำนวนเงิน
   - ยอดคงเหลือ = Grand Total - จำนวนที่ชำระแล้ว
   - เลือกวิธีชำระที่ 2 สำหรับยอดคงเหลือ
   - บันทึก Payment Record แยกแต่ละวิธี

7. **Payment Confirmed / ยืนยันการชำระ**
   - บันทึก Transaction ลง Database
   - สร้าง Payment Record (Txn ID, Amount, Method, Timestamp)
   - บันทึกเข้า Daily Ledger

---

### 3. Return & Exchange Flow / Flow การคืนสินค้าและเปลี่ยนสินค้า

```
┌─────────────────┐
│  Customer       │
│  Request        │
│  Return/Exchange│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Lookup Original│
│  Transaction    │
│  - Receipt No.  │
│  - Date         │
│  - Phone No.    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Found │  │Not   │
│      │  │Found │
└──┬───┘  └──┬───┘
   │         │
   │         └──► "Transaction Not Found"
   │
   ▼
┌─────────────────┐
│  Verify Return  │
│  Policy         │
│  - Within 30d?  │
│  - Item Cond.?  │
│  - Returnable?  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Elig- │  │Not   │
│ible  │  │Elig. │
└──┬───┘  └──┬───┘
   │         │
   │         └──► "Return Policy Violation"
   │
   ▼
┌─────────────────┐
│  Select Items   │
│  to Return      │
│  - Qty          │
│  - Reason       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Manager        │
│  Approval       │
│  (if needed)    │
└────────┬────────┘
         │
    ┌────┴────────┐
    │             │
    ▼             ▼
┌──────────┐ ┌──────────┐
│  Return  │ │ Exchange │
│  (Refund)│ │          │
└────┬─────┘ └────┬─────┘
     │             │
     ▼             ▼
┌──────────┐ ┌──────────┐
│  Process │ │  Select  │
│  Refund  │ │  New Item│
│  - Cash  │ │  - Scan  │
│  - Card  │ │  - Price │
│  - Store │ │  Diff.   │
│  Credit  │ └────┬─────┘
└────┬─────┘      │
     │             ▼
     │        ┌──────────┐
     │        │  Price   │
     │        │  Diff?   │
     │        └────┬─────┘
     │        ┌────┴────┐
     │        │         │
     │        ▼         ▼
     │   ┌────────┐┌────────┐
     │   │Pay More││Refund  │
     │   │        ││Diff.   │
     │   └───┬────┘└───┬────┘
     │       │         │
     └───────┴─────────┘
             │
             ▼
┌─────────────────┐
│  Update         │
│  Inventory      │
│  - Return Stock │
│  - Deduct New   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Print Return   │
│  Receipt        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Return/Exchange│
│  Complete       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Customer Request / ลูกค้าแจ้งคืน/เปลี่ยนสินค้า**
   - ลูกค้าแจ้งพนักงานพร้อมใบเสร็จ
   - ระบบสร้าง Return Transaction ID

2. **Lookup Original Transaction / ค้นหาธุรกรรมเดิม**
   - ค้นหาจากหมายเลขใบเสร็จ / วันที่ / เบอร์โทรลูกค้า
   - ดึงรายละเอียดสินค้าและราคาที่ซื้อ
   - ตรวจสอบว่ารายการนี้เคยถูกคืนแล้วหรือไม่

3. **Verify Return Policy / ตรวจสอบนโยบายการคืน**
   - ตรวจสอบระยะเวลา (ภายใน 30 วัน หรือตามนโยบาย)
   - ตรวจสอบสภาพสินค้า (ไม่ชำรุด, ป้ายยังอยู่)
   - ตรวจสอบว่าสินค้าอยู่ในรายการที่คืนได้หรือไม่
   - สินค้าบางประเภทไม่รับคืน (อาหาร, ชุดชั้นใน ฯลฯ)

4. **Select Items to Return / เลือกสินค้าที่จะคืน**
   - เลือกรายการสินค้าจาก Transaction เดิม
   - ระบุจำนวนที่จะคืน
   - ระบุเหตุผลการคืน (Defective, Wrong Size, Changed Mind ฯลฯ)

5. **Manager Approval / ผู้จัดการอนุมัติ** (ถ้าจำเป็น)
   - ถ้ายอดเกินกำหนด → ต้องผู้จัดการอนุมัติ
   - ถ้าสินค้ามีปัญหา → ต้องตรวจสอบเพิ่มเติม

6. **Process Return (Refund) / ดำเนินการคืนเงิน**
   - คืนเงินสด → เปิดลิ้นชักเก็บเงิน, จ่ายเงินคืน
   - คืนผ่านบัตร → ส่ง Refund Request ไปยัง Payment Gateway
   - Store Credit → เพิ่ม Credit ในบัญชีลูกค้า

7. **Process Exchange / ดำเนินการเปลี่ยนสินค้า**
   - สแกนสินค้าใหม่ที่ลูกค้าเลือก
   - คำนวณส่วนต่างราคา
   - ราคาสูงกว่า → ลูกค้าจ่ายเพิ่ม
   - ราคาต่ำกว่า → คืนส่วนต่าง

8. **Update Inventory / อัปเดตสินค้าคงคลัง**
   - เพิ่มสินค้าที่คืนกลับเข้าสต็อก (ถ้าสภาพดี)
   - หักสินค้าใหม่ออกจากสต็อก (กรณีเปลี่ยน)
   - สินค้าชำรุด → ย้ายไป Damaged Inventory

9. **Print Return Receipt / พิมพ์ใบเสร็จคืนสินค้า**
   - รายละเอียดสินค้าที่คืน
   - จำนวนเงินที่คืน
   - วิธีการคืนเงิน

---

### 4. End-of-Day / Cash Reconciliation Flow / Flow การปิดยอดประจำวัน

```
┌─────────────────┐
│  Initiate       │
│  End-of-Day     │
│  Close Register │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Block New      │
│  Transactions   │
│  on Register    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Count Physical │
│  Cash in Drawer │
│  - Bills        │
│  - Coins        │
│  - Enter Amount │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  System         │
│  Expected Cash  │
│  - Opening Bal. │
│  - + Cash Sales │
│  - - Cash Refund│
│  - - Cash Out   │
│  = Expected     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Compare        │
│  Actual vs      │
│  Expected       │
└────────┬────────┘
         │
    ┌────┼────────┐
    │    │        │
    ▼    ▼        ▼
┌──────┐┌────┐┌──────┐
│Over  ││Match││Short │
│      ││    ││      │
└──┬───┘└──┬─┘└──┬───┘
   │       │     │
   ▼       │     ▼
┌──────┐   │  ┌──────┐
│Record│   │  │Record│
│Over  │   │  │Short │
│Amount│   │  │Amount│
└──┬───┘   │  └──┬───┘
   │       │     │
   └───────┴─────┘
           │
           ▼
┌─────────────────┐
│  Generate Daily │
│  Report         │
│  - Total Sales  │
│  - By Payment   │
│  - By Category  │
│  - Returns      │
│  - Discounts    │
│  - Tax Collected│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Manager        │
│  Review &       │
│  Sign-off       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Submit to      │
│  Head Office    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Register       │
│  Closed         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Initiate End-of-Day / เริ่มปิดยอด**
   - พนักงานขอปิดลิ้นชัก (ต้อง Login ด้วยรหัสพนักงาน)
   - ระบบบล็อกธุรกรรมใหม่บนลิ้นชักนั้น
   - บันทึกเวลาเริ่มปิดยอด

2. **Count Physical Cash / นับเงินสดจริง**
   - นับธนบัตรแต่ละชนิด (1000, 500, 100, 50, 20)
   - นับเหรียญแต่ละชนิด (10, 5, 2, 1)
   - กรอกจำนวนเงินทั้งหมดเข้าระบบ

3. **System Expected Cash / ยอดเงินสดที่ระบบคาดหวัง**
   - ยอดเปิดลิ้นชัก (Opening Float)
   - บวก ยอดเงินสดที่รับจากการขาย
   - ลบ ยอดเงินสดที่คืน (Cash Refund)
   - ลบ ยอดเงินที่นำออก (Cash Drop / Paid Out)
   - เท่ากับ ยอดที่ควรมีในลิ้นชัก

4. **Compare Actual vs Expected / เปรียบเทียบยอดจริง vs ยอดคาดหวัง**
   - ตรงกัน (Match) → OK
   - เกิน (Over) → บันทึก Over Amount + หมายเหตุ
   - ขาด (Short) → บันทึก Short Amount + หมายเหตุ
   - ส่วนต่างเกินกำหนด → แจ้ง Alert ถึงผู้จัดการ

5. **Generate Daily Report / สร้างรายงานประจำวัน**
   - ยอดขายรวม (Total Sales)
   - แยกตามวิธีชำระเงิน (Cash, Card, QR, E-Wallet)
   - แยกตามหมวดหมู่สินค้า
   - ยอดคืนสินค้า (Total Returns)
   - ยอดส่วนลด (Total Discounts)
   - ยอดภาษีที่เก็บ (Tax Collected)

6. **Manager Review & Sign-off / ผู้จัดการตรวจสอบ**
   - ตรวจสอบความถูกต้องของรายงาน
   - อนุมัติ/ลงนามปิดยอด
   - หากมี Over/Short จำนวนมาก → สอบสวนเพิ่มเติม

7. **Submit to Head Office / ส่งรายงานไปสำนักงานใหญ่**
   - ส่งรายงานสรุปประจำวัน
   - ส่งข้อมูลธุรกรรมทั้งหมด
   - ซิงค์ข้อมูลกับ Central System

---

### 5. Inventory Sync Flow / Flow การซิงค์สินค้าคงคลัง

```
┌─────────────────┐
│  Transaction    │
│  Completed      │
│  (Sale/Return)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Real-time      │
│  Stock Update   │
│  - Deduct (Sale)│
│  - Add (Return) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Stock    │
│  Level          │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Above │  │Below     │
│Min.  │  │Reorder   │
│Level │  │Point     │
└──┬───┘  └────┬─────┘
   │           │
   │           ▼
   │    ┌──────────────┐
   │    │  Low Stock   │
   │    │  Alert       │
   │    │  - Notify    │
   │    │  - Email     │
   │    │  - Dashboard │
   │    └──────┬───────┘
   │           │
   │           ▼
   │    ┌──────────────┐
   │    │  Auto-Reorder│
   │    │  (if enabled)│
   │    │  - Create PO │
   │    │  - Send to   │
   │    │    Supplier  │
   │    └──────┬───────┘
   │           │
   └───────────┘
         │
         ▼
┌─────────────────┐
│  Multi-Store    │
│  Sync           │
│  - Push Update  │
│  - Central DB   │
│  - All Stores   │
│    See Latest   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Inventory      │
│  Dashboard      │
│  Updated        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Real-time Stock Update / อัปเดตสต็อกแบบเรียลไทม์**
   - ทุกครั้งที่มีการขาย → หักจำนวนสินค้าออกจากสต็อกทันที
   - ทุกครั้งที่มีการคืน → เพิ่มจำนวนสินค้ากลับเข้าสต็อก
   - ใช้ Optimistic Locking ป้องกัน Race Condition

2. **Check Stock Level / ตรวจสอบระดับสินค้า**
   - เปรียบเทียบจำนวนคงเหลือกับ Reorder Point
   - Reorder Point คำนวณจาก: Lead Time × Average Daily Sales + Safety Stock

3. **Low Stock Alert / แจ้งเตือนสินค้าใกล้หมด**
   - ส่ง Notification ไปยัง Store Manager
   - แสดงบน Dashboard สต็อกต่ำ
   - ส่ง Email ถึงฝ่ายจัดซื้อ

4. **Auto-Reorder / สั่งซื้ออัตโนมัติ** (ถ้าเปิดใช้)
   - สร้าง Purchase Order อัตโนมัติ
   - คำนวณ Order Quantity จาก Economic Order Quantity (EOQ)
   - ส่ง PO ไปยัง Supplier ผ่าน API / Email
   - บันทึกสถานะ PO ใน System

5. **Multi-Store Sync / ซิงค์ข้อมูลหลายสาขา**
   - Push Update ไปยัง Central Database
   - สาขาอื่นสามารถเห็นสต็อกล่าสุดของทุกสาขา
   - รองรับ Stock Transfer ระหว่างสาขา

---

### 6. Customer Management Flow / Flow การจัดการลูกค้า

```
┌─────────────────┐
│  Customer       │
│  at Register    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Lookup Customer│
│  - Phone No.    │
│  - Member Card  │
│  - Name Search  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Found │  │Not Found │
└──┬───┘  └────┬─────┘
   │           │
   │           ▼
   │    ┌──────────────┐
   │    │  Register    │
   │    │  New Member  │
   │    │  - Name      │
   │    │  - Phone     │
   │    │  - Email     │
   │    │  - Birthdate │
   │    └──────┬───────┘
   │           │
   └───────────┘
         │
         ▼
┌─────────────────┐
│  Load Customer  │
│  Profile        │
│  - Tier Level   │
│  - Points Bal.  │
│  - Preferences  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply Member   │
│  Benefits       │
│  - Discount %   │
│  - Special Price│
│  - Birthday     │
│    Promotion    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Complete       │
│  Transaction    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate &    │
│  Add Loyalty    │
│  Points         │
│  - ฿25 = 1 Pt  │
│  - Bonus Event  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update         │
│  Purchase       │
│  History        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Tier     │
│  Upgrade        │
│  - Silver       │
│  - Gold         │
│  - Platinum     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Lookup Customer / ค้นหาลูกค้า**
   - ค้นหาจากเบอร์โทร / สแกนบัตรสมาชิก / ค้นชื่อ
   - ถ้าพบ → โหลดโปรไฟล์ลูกค้า
   - ถ้าไม่พบ → เสนอสมัครสมาชิกใหม่

2. **Register New Member / สมัครสมาชิกใหม่**
   - กรอกข้อมูล: ชื่อ, เบอร์โทร, อีเมล, วันเกิด
   - ยินยอม PDPA (Data Consent)
   - ออก Member ID / Virtual Card

3. **Load Customer Profile / โหลดข้อมูลลูกค้า**
   - ระดับสมาชิก (Tier Level)
   - ยอดคะแนนสะสม (Points Balance)
   - ประวัติการซื้อ (Purchase History)
   - ความชอบ / ข้อจำกัด (Preferences)

4. **Apply Member Benefits / ใช้สิทธิ์สมาชิก**
   - ส่วนลดตามระดับ (Silver 5%, Gold 10%, Platinum 15%)
   - ราคาพิเศษเฉพาะสมาชิก
   - โปรโมชั่นวันเกิด
   - คะแนนแลกส่วนลด

5. **Calculate & Add Loyalty Points / คำนวณและเพิ่มคะแนนสะสม**
   - คำนวณคะแนนจากยอดซื้อ (เช่น ทุก ฿25 = 1 คะแนน)
   - คะแนนพิเศษจากแคมเปญ (Double Points Day)
   - เพิ่มคะแนนเข้าบัญชีลูกค้า

6. **Update Purchase History / อัปเดตประวัติการซื้อ**
   - บันทึกรายการสินค้า, จำนวนเงิน, วันที่
   - ใช้สำหรับวิเคราะห์พฤติกรรมลูกค้า
   - แนะนำสินค้า (Recommendation)

7. **Check Tier Upgrade / ตรวจสอบการอัปเกรดระดับ**
   - ตรวจสอบยอดซื้อสะสมเทียบกับเกณฑ์แต่ละระดับ
   - อัปเกรดอัตโนมัติ + แจ้ง Notification
   - ส่ง Congratulations Message

---

### 7. Multi-Store Management Flow / Flow การจัดการหลายสาขา

```
┌─────────────────┐
│  Central        │
│  Management     │
│  Console        │
└────────┬────────┘
         │
    ┌────┼────────────┬──────────┐
    │    │            │          │
    ▼    ▼            ▼          ▼
┌──────┐┌──────┐ ┌──────┐ ┌──────────┐
│Config││Price │ │Inven-│ │Consoli-  │
│Sync  ││Sync  │ │tory  │ │dated     │
│      ││      │ │Mgmt  │ │Report    │
└──┬───┘└──┬───┘ └──┬───┘ └────┬─────┘
   │       │        │          │
   ▼       ▼        ▼          ▼
┌──────┐┌──────┐ ┌──────┐ ┌──────────┐
│Push  ││Update││ Stock │ │Aggregate │
│Config││Price ││ per   │ │All Stores│
│to All││List  ││ Store │ │Data      │
│Stores││to All││       │ │          │
└──┬───┘└──┬───┘ └──┬───┘ └────┬─────┘
   │       │        │          │
   ▼       ▼        ▼          ▼
┌──────┐┌──────┐ ┌──────┐ ┌──────────┐
│Store ││Store ││ Stock │ │Generate  │
│Apply ││Apply ││Trans- │ │Dashboard │
│Config││Prices││ fer   │ │& Reports │
└──────┘└──────┘ └──────┘ └──────────┘
```

**ขั้นตอนการทำงาน:**

1. **Central Configuration / การตั้งค่าส่วนกลาง**
   - กำหนด Tax Rate, Payment Methods, Receipt Format
   - กำหนด Business Rules (Return Policy, Discount Rules)
   - กำหนด Operating Hours, Shift Schedule
   - Push Config ไปยังทุกสาขาทันที

2. **Price Synchronization / ซิงค์ราคา**
   - จัดการ Price List จากส่วนกลาง
   - รองรับราคาเฉพาะสาขา (Regional Pricing)
   - กำหนดช่วงเวลาเปลี่ยนราคา (Effective Date)
   - Sync ไปยังทุกสาขา ก่อนเวลาเปิดร้าน

3. **Inventory per Store / สต็อกแต่ละสาขา**
   - แต่ละสาขามีสต็อกแยกกัน
   - ดูสต็อกข้ามสาขาได้ (Cross-Store Visibility)
   - Stock Transfer ระหว่างสาขา (ส่งสินค้าจากสาขา A ไป B)
   - สร้าง Transfer Order + ติดตามสถานะ

4. **Consolidated Report / รายงานรวมทุกสาขา**
   - รวมยอดขายทุกสาขา (Total Sales Across Stores)
   - เปรียบเทียบยอดขายระหว่างสาขา
   - Best Selling Items per Store
   - Staff Performance per Store
   - สร้าง Dashboard แบบ Real-time

---

### 8. Offline Mode Flow / Flow โหมดออฟไลน์

```
┌─────────────────┐
│  Network        │
│  Connection     │
│  Lost           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Switch to      │
│  Offline Mode   │
│  - Show Banner  │
│  - Local DB     │
│    Active       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Continue       │
│  Transactions   │
│  - Use Local    │
│    Product DB   │
│  - Use Local    │
│    Price List   │
│  - Cash Only    │
│    (or Stored   │
│     Card Auth)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Queue          │
│  Transactions   │
│  - Store Locally│
│  - Assign Temp  │
│    Txn ID       │
│  - Timestamp    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Network        │
│  Restored       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Sync Queue     │
│  - Upload All   │
│    Pending Txns │
│  - Oldest First │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Conflict       │
│  Resolution     │
│  - Stock Diff?  │
│  - Price Changed│
│  - Duplicate?   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│No    │  │Conflict  │
│Confli│  │Detected  │
│ct    │  └────┬─────┘
└──┬───┘       │
   │           ▼
   │    ┌──────────────┐
   │    │  Auto-Resolve│
   │    │  or Flag for │
   │    │  Manual      │
   │    │  Review      │
   │    └──────┬───────┘
   │           │
   └───────────┘
         │
         ▼
┌─────────────────┐
│  Full Sync      │
│  Complete       │
│  - Update Local │
│    DB           │
│  - Resume       │
│    Online Mode  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Network Connection Lost / เครือข่ายหลุด**
   - ระบบตรวจจับการเชื่อมต่อขาดหาย
   - แสดง Banner แจ้งเตือนว่าอยู่ในโหมดออฟไลน์
   - เปลี่ยนไปใช้ Local Database

2. **Continue Transactions / ทำธุรกรรมต่อ**
   - ใช้ Product Database ที่ Cache ไว้ในเครื่อง
   - ใช้ Price List ที่ Sync ล่าสุด
   - จำกัดวิธีชำระเงิน (เฉพาะเงินสด หรือ Offline Card Auth)
   - ไม่สามารถตรวจสอบ Loyalty Points แบบ Real-time

3. **Queue Transactions / จัดคิวธุรกรรม**
   - บันทึกทุกธุรกรรมลง Local Storage
   - กำหนด Temporary Transaction ID
   - บันทึก Timestamp ของแต่ละธุรกรรม
   - รองรับธุรกรรมได้หลายร้อยรายการ

4. **Network Restored / เครือข่ายกลับมา**
   - ตรวจจับการเชื่อมต่อกลับมา
   - เริ่มกระบวนการ Sync อัตโนมัติ

5. **Sync Queue / ซิงค์คิวธุรกรรม**
   - อัปโหลดธุรกรรมที่ค้างอยู่ทั้งหมด
   - ส่งเรียงตามลำดับเวลา (Oldest First)
   - แปลง Temp Txn ID → Real Txn ID

6. **Conflict Resolution / การแก้ไขข้อขัดแย้ง**
   - Stock ไม่ตรง → ปรับตามยอดจริง
   - ราคาเปลี่ยนระหว่าง Offline → ใช้ราคา ณ เวลาขาย
   - ธุรกรรมซ้ำ → Deduplicate ด้วย Idempotency Key
   - กรณีซับซ้อน → Flag ให้ Manual Review

7. **Full Sync Complete / ซิงค์เสร็จสมบูรณ์**
   - อัปเดต Local DB จาก Central
   - กลับสู่โหมดออนไลน์ปกติ
   - ซ่อน Offline Banner

---

## 📝 Notes / หมายเหตุ

### Hardware Integration / การเชื่อมต่อฮาร์ดแวร์

| อุปกรณ์ | Protocol | คำอธิบาย |
| --- | --- | --- |
| Receipt Printer | ESC/POS, USB/Bluetooth | พิมพ์ใบเสร็จ, สำเนา, รายงาน |
| Barcode Scanner | USB HID, Bluetooth | สแกนบาร์โค้ด 1D/2D, QR Code |
| Cash Drawer | RJ-11 (ผ่าน Printer) | เปิดลิ้นชักเก็บเงินอัตโนมัติ |
| Card Terminal | Serial, TCP/IP | รับชำระบัตรเครดิต/เดบิต |
| Customer Display | USB, Serial | แสดงราคาให้ลูกค้าเห็น |
| Weight Scale | RS-232, USB | ชั่งน้ำหนักสินค้า (ร้านค้าปลีก) |

### Performance / ประสิทธิภาพ

- **Transaction Speed:** ประมวลผลธุรกรรม < 2 วินาที (ไม่รวมเวลาชำระเงิน)
- **Barcode Scan Response:** < 200ms ในการค้นหาและแสดงสินค้า
- **Receipt Print Time:** < 3 วินาที
- **Offline Queue Capacity:** รองรับ 10,000+ ธุรกรรมในโหมดออฟไลน์
- **Sync Speed:** ซิงค์ 1,000 ธุรกรรม < 30 วินาที
- **Database:** ใช้ SQLite สำหรับ Local, PostgreSQL สำหรับ Central

### Security / ความปลอดภัย

- **PCI DSS Compliance:** ข้อมูลบัตรต้อง Tokenize, ไม่เก็บ CVV
- **User Authentication:** พนักงานต้อง Login ด้วย PIN / Biometric
- **Role-Based Access:** Cashier, Supervisor, Manager, Admin มีสิทธิ์ต่างกัน
- **Transaction Audit Trail:** บันทึกทุกการกระทำ (void, discount, return)
- **Void/Refund Control:** ต้องมี Manager Override สำหรับยอดเกินกำหนด
- **Data Encryption:** Encrypt ข้อมูลที่เก็บในเครื่อง (At-rest Encryption)
- **Shift Management:** ป้องกันพนักงานเข้าถึงธุรกรรมของ Shift อื่น

### PCI Compliance / มาตรฐาน PCI

- ไม่เก็บข้อมูลบัตร (PAN, CVV, Track Data) ในระบบ POS
- ใช้ Point-to-Point Encryption (P2PE) สำหรับ Card Terminal
- Network Segmentation แยก POS Network ออกจากเครือข่ายอื่น
- Penetration Testing ทุกปี
- Security Awareness Training สำหรับพนักงาน
