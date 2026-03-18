# Accounting System Flow / Flow ระบบบัญชี

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบบัญชี ครอบคลุมกระบวนการสำคัญต่างๆ ตั้งแต่การตั้งค่าผังบัญชี การบันทึกรายการบัญชี ลูกหนี้/เจ้าหนี้ การกระทบยอดธนาคาร การจัดการภาษี รายงานการเงิน การปิดงวดบัญชี สกุลเงินต่างประเทศ และการจัดทำงบประมาณ

---

## 🔄 Core Flows / Flow หลัก

### 1. Chart of Accounts Setup Flow / Flow การตั้งค่าผังบัญชี

```
┌─────────────────┐
│  Define Account  │
│  Structure       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Account    │
│  Types          │
│  (Asset/        │
│   Liability/    │
│   Equity/       │
│   Revenue/      │
│   Expense)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Parent  │
│  Accounts       │
│  (Group)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Child   │
│  Accounts       │
│  (Ledger)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign Account │
│  Code           │
│  (Numbering)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Account    │
│  Properties     │
│  (Currency,     │
│   Tax, etc.)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Account        │
│  Hierarchy      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Return Error & Fix
   │
   ▼
┌─────────────────┐
│  Enable /       │
│  Disable        │
│  Account        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Publish        │
│  Chart of       │
│  Accounts       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Define Account Structure / กำหนดโครงสร้างผังบัญชี**
   - กำหนดระดับความลึกของผังบัญชี (เช่น 3-5 ระดับ)
   - กำหนดรูปแบบ Account Code (เช่น XXXX-XXXX-XXXX)
   - กำหนด Numbering Convention (เช่น 1xxx = Assets, 2xxx = Liabilities)

2. **Set Account Types / กำหนดประเภทบัญชี**
   - Assets (สินทรัพย์): Current Assets, Fixed Assets
   - Liabilities (หนี้สิน): Current Liabilities, Long-term Liabilities
   - Equity (ส่วนของเจ้าของ): Share Capital, Retained Earnings
   - Revenue (รายได้): Sales Revenue, Other Income
   - Expense (ค่าใช้จ่าย): COGS, Operating Expenses

3. **Create Parent Accounts / สร้างบัญชีหลัก (Group)**
   - สร้าง Account Group เป็นหมวดหมู่ใหญ่
   - กำหนด Parent-Child Relationship
   - ไม่สามารถลง Transaction ตรงได้ (เป็น Header Account)

4. **Create Child Accounts / สร้างบัญชีย่อย (Ledger)**
   - สร้าง Ledger Account สำหรับลง Transaction
   - กำหนด Account ว่าอยู่ภายใต้ Parent ไหน
   - ตั้งค่า Opening Balance (ถ้ามี)

5. **Assign Account Code / กำหนดรหัสบัญชี**
   - กำหนด Account Code ตาม Numbering Convention
   - ตรวจสอบว่ารหัสไม่ซ้ำกัน (Unique)
   - รหัสต้องสอดคล้องกับ Account Type

6. **Set Account Properties / กำหนดคุณสมบัติบัญชี**
   - กำหนด Default Currency
   - กำหนด Tax Code (ถ้าเกี่ยวข้อง)
   - กำหนด Cost Center (ถ้ามี)
   - กำหนด Department (ถ้ามี)

7. **Validate Account Hierarchy / ตรวจสอบลำดับชั้นของบัญชี**
   - ตรวจสอบว่าโครงสร้าง Parent-Child ถูกต้อง
   - ตรวจสอบว่าไม่มี Circular Reference
   - ตรวจสอบว่า Account Code สอดคล้อง

8. **Enable / Disable Account / เปิด/ปิดการใช้งานบัญชี**
   - Enable: เปิดให้ใช้ลง Transaction
   - Disable: ปิดบัญชีไม่ให้ลง Transaction ใหม่ (แต่ยังเห็นข้อมูลเก่า)
   - ตรวจสอบว่าบัญชีมี Balance = 0 ก่อน Disable

9. **Publish Chart of Accounts / เผยแพร่ผังบัญชี**
   - เผยแพร่ผังบัญชีให้ทุกแผนกใช้งาน
   - บันทึก Version History
   - แจ้งเตือน Users ที่เกี่ยวข้อง

---

### 2. Journal Entry Flow / Flow การบันทึกรายการบัญชี

```
┌─────────────────┐
│  Create Journal │
│  Entry          │
│  (Manual/Auto)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Enter Debit    │
│  Lines          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Enter Credit   │
│  Lines          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Attach         │
│  Supporting     │
│  Documents      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Debit = Credit │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Balance│ │Not   │
│      │  │Balance│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Return Error
   │              "Debit ≠ Credit"
   │
   ▼
┌─────────────────┐
│  Validate       │
│  Account Codes  │
│  & Period       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Return Error
   │
   ▼
┌─────────────────┐
│  Submit for     │
│  Approval       │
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
   │         └──► Return for
   │              Correction
   │
   ▼
┌─────────────────┐
│  Post to        │
│  General Ledger │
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
│  Audit Trail    │
│  Recorded       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Journal Entry / สร้างรายการบันทึกบัญชี**
   - Manual Entry: ผู้ใช้สร้างเอง (Adjusting Entry, Correction)
   - Auto Entry: ระบบสร้างอัตโนมัติจาก Source Document (Invoice, Payment)
   - กำหนด Entry Date, Description, Reference Number

2. **Enter Debit Lines / กรอกรายการ Debit**
   - เลือก Account Code ฝั่ง Debit
   - ระบุจำนวนเงิน
   - ระบุ Cost Center / Department (ถ้ามี)
   - สามารถมีหลายบรรทัด

3. **Enter Credit Lines / กรอกรายการ Credit**
   - เลือก Account Code ฝั่ง Credit
   - ระบุจำนวนเงิน
   - ระบุ Cost Center / Department (ถ้ามี)
   - สามารถมีหลายบรรทัด

4. **Attach Supporting Documents / แนบเอกสารประกอบ**
   - แนบ Invoice, Receipt, Contract
   - แนบ Approval Form
   - บันทึก Reference Number ของเอกสาร

5. **Validate Debit = Credit / ตรวจสอบยอด Debit = Credit**
   - รวมยอด Debit ทุกบรรทัด
   - รวมยอด Credit ทุกบรรทัด
   - ถ้าไม่เท่ากัน → Error ห้ามบันทึก

6. **Validate Account Codes & Period / ตรวจสอบรหัสบัญชีและงวด**
   - ตรวจสอบว่า Account Code มีอยู่จริงและ Active
   - ตรวจสอบว่า Accounting Period เปิดอยู่ (ไม่ถูก Close)
   - ตรวจสอบว่า Entry Date อยู่ใน Period

7. **Submit for Approval / ส่งเพื่อขออนุมัติ**
   - ส่งให้ Supervisor / Manager ตรวจสอบ
   - แจ้งเตือนผู้อนุมัติ
   - ตั้งค่า Status = Pending Approval

8. **Approval Process / กระบวนการอนุมัติ**
   - ผู้อนุมัติตรวจสอบรายละเอียด
   - ถ้า Approve: ส่งต่อ Post ไป GL
   - ถ้า Reject: ส่งกลับให้แก้ไข พร้อมเหตุผล

9. **Post to General Ledger / บันทึกไปยังบัญชีแยกประเภท**
   - Post Journal Entry ไปยัง GL
   - สร้าง GL Entry สำหรับแต่ละบรรทัด
   - Status = Posted (ไม่สามารถแก้ไขได้ ต้อง Reverse)

10. **Update Account Balances / อัปเดตยอดบัญชี**
    - อัปเดตยอดคงเหลือของแต่ละ Account
    - อัปเดต Sub-ledger Balances
    - อัปเดต Trial Balance

11. **Audit Trail Recorded / บันทึก Audit Trail**
    - บันทึกผู้สร้าง, ผู้อนุมัติ, วันเวลา
    - บันทึก IP Address
    - บันทึกรายละเอียดทุกการเปลี่ยนแปลง

---

### 3. Accounts Receivable Flow / Flow ลูกหนี้การค้า

```
┌─────────────────┐
│  Create Sales   │
│  Invoice        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Post AR        │
│  Journal Entry  │
│  Dr: AR         │
│  Cr: Revenue    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Invoice   │
│  to Customer    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Track Payment  │
│  Due Date       │
└────────┬────────┘
         │
    ┌────┴────────────┐
    │                 │
    ▼                 ▼
┌──────────┐   ┌───────────┐
│Payment   │   │Overdue    │
│Received  │   │(Past Due) │
└────┬─────┘   └─────┬─────┘
     │               │
     │               ▼
     │         ┌───────────┐
     │         │Send       │
     │         │Reminder / │
     │         │Dunning    │
     │         │Letter     │
     │         └─────┬─────┘
     │               │
     │          ┌────┴────┐
     │          │         │
     │          ▼         ▼
     │     ┌──────┐  ┌──────┐
     │     │Paid  │  │Still │
     │     │      │  │Unpaid│
     │     └──┬───┘  └──┬───┘
     │        │         │
     │        │         ▼
     │        │    ┌───────────┐
     │        │    │Aging      │
     │        │    │Report     │
     │        │    │(30/60/90/ │
     │        │    │ 120 days) │
     │        │    └─────┬─────┘
     │        │          │
     │        │     ┌────┴────┐
     │        │     │         │
     │        │     ▼         ▼
     │        │ ┌──────┐ ┌──────┐
     │        │ │Collect│ │Write │
     │        │ │-able  │ │Off   │
     │        │ └──┬───┘ └──┬───┘
     │        │    │        │
     ├────────┤    │        ▼
     │        │    │  ┌───────────┐
     │        │    │  │Approval   │
     │        │    │  │Write-Off  │
     │        │    │  └─────┬─────┘
     │        │    │        │
     │        │    │        ▼
     │        │    │  ┌───────────┐
     │        │    │  │Post       │
     │        │    │  │Write-Off  │
     │        │    │  │Dr: Bad    │
     │        │    │  │    Debt   │
     │        │    │  │Cr: AR     │
     │        │    │  └───────────┘
     │        │    │
     ▼        ▼    ▼
┌─────────────────┐
│  Record Payment │
│  Dr: Cash/Bank  │
│  Cr: AR         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update AR      │
│  Balance        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Reconcile      │
│  AR Ledger      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Sales Invoice / สร้างใบแจ้งหนี้ขาย**
   - สร้างจาก Sales Order หรือ Delivery Note
   - ระบุ Customer, Items, Amount, Tax
   - กำหนด Payment Terms (Net 30, Net 60 ฯลฯ)
   - สร้าง Invoice Number

2. **Post AR Journal Entry / บันทึกรายการบัญชีลูกหนี้**
   - Debit: Accounts Receivable (ลูกหนี้การค้า)
   - Credit: Sales Revenue (รายได้จากการขาย)
   - Credit: Output VAT (ภาษีขาย) — ถ้ามี
   - บันทึกอัตโนมัติเมื่อ Invoice ถูก Post

3. **Send Invoice to Customer / ส่งใบแจ้งหนี้ให้ลูกค้า**
   - ส่ง Email พร้อม PDF Invoice
   - ส่งผ่าน Customer Portal
   - บันทึก Delivery Status

4. **Track Payment Due Date / ติดตามวันครบกำหนดชำระ**
   - ระบบตรวจสอบ Due Date อัตโนมัติ
   - แจ้งเตือนก่อนครบกำหนด (7 วัน, 3 วัน, 1 วัน)
   - อัปเดตสถานะ: Current, Overdue

5. **Payment Received / ได้รับชำระเงิน**
   - บันทึก Payment Receipt
   - จับคู่ Payment กับ Invoice (Full / Partial)
   - Debit: Cash/Bank, Credit: Accounts Receivable

6. **Overdue — Send Reminder / เกินกำหนด — ส่งจดหมายเตือน**
   - ส่ง Reminder ครั้งที่ 1 (7 วันหลังครบกำหนด)
   - ส่ง Dunning Letter ครั้งที่ 2 (30 วัน)
   - ส่ง Final Notice ครั้งที่ 3 (60 วัน)
   - บันทึกประวัติการทวงถาม

7. **Aging Report / รายงานอายุลูกหนี้**
   - จัดกลุ่มลูกหนี้ตามอายุ: 0-30, 31-60, 61-90, 91-120, >120 วัน
   - คำนวณ Provision for Doubtful Debts
   - แจ้ง Management สำหรับรายการเกิน 90 วัน

8. **Write-Off Process / กระบวนการตัดหนี้สูญ**
   - ตัดสินใจว่าหนี้เรียกเก็บไม่ได้
   - ส่งขออนุมัติ Write-Off จาก Management
   - Post Journal: Debit: Bad Debt Expense, Credit: Accounts Receivable
   - บันทึกเอกสารประกอบการตัดหนี้สูญ

9. **Update AR Balance / อัปเดตยอดลูกหนี้**
   - อัปเดตยอดคงค้างของ Customer
   - อัปเดต AR Sub-ledger
   - อัปเดต AR Aging

10. **Reconcile AR Ledger / กระทบยอดบัญชีลูกหนี้**
    - เปรียบเทียบ AR Sub-ledger กับ GL
    - ตรวจสอบความถูกต้อง
    - แก้ไข Discrepancy (ถ้ามี)

---

### 4. Accounts Payable Flow / Flow เจ้าหนี้การค้า

```
┌─────────────────┐
│  Receive        │
│  Vendor Invoice │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Register       │
│  Invoice        │
│  (Enter to      │
│   System)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Match with     │
│  Purchase Order │
│  & GRN          │
│  (3-Way Match)  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Match │  │Mis-  │
│      │  │match │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Resolve
   │              Discrepancy
   │              (Contact Vendor)
   │
   ▼
┌─────────────────┐
│  Post AP        │
│  Journal Entry  │
│  Dr: Expense/   │
│      Inventory  │
│  Cr: AP         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Invoice        │
│  Approval       │
│  Workflow       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Approve│ │Reject│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Hold / Return
   │              to Vendor
   │
   ▼
┌─────────────────┐
│  Schedule       │
│  Payment        │
│  (Based on      │
│   Payment Terms)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Payment │
│  Batch          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Approval for   │
│  Payment        │
│  Release        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Approve│ │Reject│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Hold Payment
   │
   ▼
┌─────────────────┐
│  Process        │
│  Payment        │
│  (Bank Transfer/│
│   Check/EFT)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Post Payment   │
│  Dr: AP         │
│  Cr: Cash/Bank  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update AP      │
│  Balance        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Payment   │
│  Advice to      │
│  Vendor         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Receive Vendor Invoice / รับใบแจ้งหนี้จาก Vendor**
   - รับ Invoice ทาง Email / ไปรษณีย์ / Portal
   - ตรวจสอบข้อมูลเบื้องต้น (ชื่อ Vendor, จำนวนเงิน, วันที่)

2. **Register Invoice / บันทึก Invoice เข้าระบบ**
   - สร้าง AP Invoice Record
   - กรอกรายละเอียด (Invoice Number, Date, Amount, Tax)
   - แนบ Invoice ต้นฉบับ (Scan/PDF)

3. **Match with PO & GRN (3-Way Match) / จับคู่กับ PO และ GRN**
   - เปรียบเทียบ Invoice กับ Purchase Order (ราคา, จำนวน)
   - เปรียบเทียบ Invoice กับ Goods Receipt Note (จำนวนที่ได้รับ)
   - ตรวจสอบ Tolerance Level (เช่น ±5%)

4. **Post AP Journal Entry / บันทึกรายการบัญชีเจ้าหนี้**
   - Debit: Inventory / Expense Account
   - Debit: Input VAT (ภาษีซื้อ)
   - Credit: Accounts Payable (เจ้าหนี้การค้า)

5. **Invoice Approval Workflow / ขั้นตอนอนุมัติ Invoice**
   - ส่งให้ Department Head อนุมัติ
   - ถ้ายอดเกิน Threshold → ส่ง Finance Manager อนุมัติเพิ่ม
   - บันทึก Approval Chain

6. **Schedule Payment / กำหนดการชำระเงิน**
   - ตรวจสอบ Payment Terms (Net 30, Net 60, 2/10 Net 30)
   - คำนวณ Due Date
   - พิจารณา Early Payment Discount
   - จัด Payment Schedule ตาม Cash Flow

7. **Create Payment Batch / สร้างชุดการชำระเงิน**
   - รวม Invoice ที่ถึงกำหนดชำระ
   - จัดกลุ่มตาม Vendor / Payment Method
   - สรุปยอดรวมการชำระ

8. **Approval for Payment Release / อนุมัติการจ่ายเงิน**
   - Finance Manager อนุมัติ Payment Batch
   - ตรวจสอบ Cash Availability
   - ตรวจสอบ Budget Availability

9. **Process Payment / ประมวลผลการชำระเงิน**
   - Bank Transfer / EFT
   - Check Printing
   - Online Payment
   - อัปเดต Payment Status

10. **Post Payment Journal / บันทึกรายการจ่ายเงิน**
    - Debit: Accounts Payable
    - Credit: Cash / Bank Account
    - บันทึก Payment Reference

11. **Update AP Balance / อัปเดตยอดเจ้าหนี้**
    - อัปเดตยอดคงค้าง Vendor
    - อัปเดต AP Sub-ledger
    - อัปเดต AP Aging Report

12. **Send Payment Advice to Vendor / ส่งใบแจ้งการชำระเงินให้ Vendor**
    - ส่ง Remittance Advice ทาง Email
    - ระบุรายละเอียด Invoice ที่ชำระ
    - ระบุ Payment Reference Number

---

### 5. Bank Reconciliation Flow / Flow การกระทบยอดธนาคาร

```
┌─────────────────┐
│  Import Bank    │
│  Statement      │
│  (CSV/OFX/      │
│   API/Manual)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Parse & Load   │
│  Transactions   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auto-Match     │
│  Bank ↔ Book    │
│  (Amount, Date, │
│   Reference)    │
└────────┬────────┘
         │
    ┌────┴────────────┐
    │                 │
    ▼                 ▼
┌──────────┐   ┌───────────┐
│Matched   │   │Unmatched  │
│Items     │   │Items      │
└────┬─────┘   └─────┬─────┘
     │               │
     │               ▼
     │         ┌───────────┐
     │         │Manual     │
     │         │Match      │
     │         │Review     │
     │         └─────┬─────┘
     │               │
     │          ┌────┴────┐
     │          │         │
     │          ▼         ▼
     │     ┌──────┐  ┌──────┐
     │     │Match │  │Still │
     │     │Found │  │Un-   │
     │     │      │  │matched│
     │     └──┬───┘  └──┬───┘
     │        │         │
     │        │         ▼
     │        │    ┌───────────┐
     │        │    │Resolve    │
     │        │    │Discrepancy│
     │        │    │- Create JE│
     │        │    │- Bank Fee │
     │        │    │- Error    │
     │        │    │  Correction│
     │        │    └─────┬─────┘
     │        │          │
     ▼        ▼          ▼
┌─────────────────┐
│  Confirm All    │
│  Matched Items  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review         │
│  Reconciliation │
│  Summary        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Finalize &     │
│  Approve        │
│  Reconciliation │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Reconciliation │
│  Report         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Import Bank Statement / นำเข้ารายการเดินบัญชีธนาคาร**
   - นำเข้าจากไฟล์ (CSV, OFX, MT940)
   - นำเข้าผ่าน API เชื่อมต่อธนาคาร (Open Banking)
   - กรอกข้อมูลด้วยมือ (Manual Entry)
   - เลือกช่วงวันที่

2. **Parse & Load Transactions / แปลงและโหลดรายการ**
   - แปลงรูปแบบข้อมูลให้ตรงกับระบบ
   - ตรวจสอบ Duplicate Entries
   - โหลดเข้า Staging Table

3. **Auto-Match Bank ↔ Book / จับคู่อัตโนมัติ**
   - จับคู่ตาม Amount (จำนวนเงินตรงกัน)
   - จับคู่ตาม Reference Number (เลขอ้างอิง)
   - จับคู่ตาม Date ± Tolerance (เช่น ±3 วัน)
   - ใช้ Rule-based Matching
   - คำนวณ Confidence Score

4. **Matched Items / รายการที่จับคู่ได้**
   - แสดงรายการที่จับคู่ได้
   - ให้ User ยืนยันหรือแก้ไข
   - Mark as Reconciled

5. **Manual Match Review / ตรวจสอบการจับคู่ด้วยตนเอง**
   - แสดงรายการที่ยังไม่จับคู่
   - ให้ User จับคู่เอง
   - ค้นหารายการที่อาจตรงกัน

6. **Resolve Discrepancies / แก้ไขความไม่ตรงกัน**
   - Bank Fee/Charge: สร้าง Journal Entry สำหรับค่าธรรมเนียม
   - Interest Income: สร้าง Journal Entry สำหรับดอกเบี้ยรับ
   - Timing Difference: รายการที่ยังไม่ผ่านธนาคาร (Outstanding Check/Deposit in Transit)
   - Error: แก้ไขรายการที่ผิด

7. **Confirm All Matched Items / ยืนยันรายการที่จับคู่ทั้งหมด**
   - ยืนยันรายการ Auto-Matched
   - ยืนยันรายการ Manual-Matched
   - Mark Outstanding Items

8. **Review Reconciliation Summary / ตรวจสอบสรุปการกระทบยอด**
   - Book Balance (ยอดตามบัญชี)
   - (+) Deposit in Transit (เงินฝากระหว่างทาง)
   - (-) Outstanding Checks (เช็คที่ยังไม่ถูกขึ้นเงิน)
   - (±) Adjustments
   - = Adjusted Book Balance
   - ต้องเท่ากับ Bank Statement Balance

9. **Finalize & Approve / สรุปและอนุมัติ**
   - Finance Manager ตรวจสอบและอนุมัติ
   - Lock Reconciliation (ไม่สามารถแก้ไขได้)
   - Status = Finalized

10. **Generate Reconciliation Report / สร้างรายงานกระทบยอด**
    - Bank Reconciliation Statement
    - Outstanding Items Report
    - Adjustment Journal Entries Report
    - Export PDF / Excel

---

### 6. Tax Management Flow / Flow การจัดการภาษี

```
┌─────────────────┐
│  Tax            │
│  Configuration  │
│  (Rate, Type,   │
│   Region)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Transaction    │
│  Occurs         │
│  (Sales/Purchase│
│   /Payroll)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate Tax  │
│  Automatically  │
│  (Based on      │
│   Tax Rules)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Record Tax     │
│  in GL          │
│  (Output VAT /  │
│   Input VAT)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Withholding    │
│  Tax (WHT)      │
│  Calculation    │
│  & Deduction    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Accumulate     │
│  Tax Period     │
│  Data           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate Tax   │
│  Return Report  │
│  (VAT/WHT/CIT) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review &       │
│  Validate       │
│  Tax Return     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Error │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Adjust & Recalculate
   │
   ▼
┌─────────────────┐
│  Submit Tax     │
│  Return Filing  │
│  (e-Filing)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Process Tax    │
│  Payment        │
│  Dr: Tax        │
│      Payable    │
│  Cr: Bank       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Archive Tax    │
│  Documents      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Tax Configuration / ตั้งค่าภาษี**
   - กำหนดประเภทภาษี (VAT, WHT, Corporate Income Tax)
   - กำหนดอัตราภาษี (เช่น VAT 7%, WHT 3%, 5%)
   - กำหนด Tax Region / Jurisdiction
   - กำหนด Tax Account Codes
   - กำหนด Tax Calendar (Monthly, Quarterly, Yearly)

2. **Transaction Occurs / เกิดธุรกรรม**
   - Sales Transaction → คำนวณ Output VAT
   - Purchase Transaction → คำนวณ Input VAT
   - Payroll → คำนวณ Personal Income Tax
   - Service Payment → คำนวณ Withholding Tax

3. **Calculate Tax Automatically / คำนวณภาษีอัตโนมัติ**
   - ระบบคำนวณภาษีตาม Tax Rules ที่ตั้งไว้
   - พิจารณา Tax Exemption (ถ้ามี)
   - พิจารณา Tax Inclusive / Exclusive
   - คำนวณ Tax Base Amount

4. **Record Tax in GL / บันทึกภาษีใน GL**
   - Output VAT (ภาษีขาย): Cr: Output VAT Payable
   - Input VAT (ภาษีซื้อ): Dr: Input VAT Receivable
   - Net VAT = Output VAT - Input VAT

5. **Withholding Tax (WHT) / ภาษีหัก ณ ที่จ่าย**
   - คำนวณ WHT ตามประเภทเงินได้
   - หัก WHT จากยอดจ่าย Vendor
   - ออกหนังสือรับรองหัก ณ ที่จ่าย (ภ.ง.ด.53/ภ.ง.ด.3)
   - Dr: Expense, Cr: WHT Payable + Cr: AP

6. **Accumulate Tax Period Data / รวบรวมข้อมูลภาษีตามงวด**
   - รวบรวมข้อมูล Output VAT ทั้งหมดในงวด
   - รวบรวมข้อมูล Input VAT ทั้งหมดในงวด
   - รวบรวม WHT ทั้งหมดในงวด
   - คำนวณ Net Tax Payable / Receivable

7. **Generate Tax Return Report / สร้างรายงานแบบแสดงภาษี**
   - VAT Return (ภ.พ.30)
   - WHT Return (ภ.ง.ด.3 / ภ.ง.ด.53)
   - Corporate Income Tax (ภ.ง.ด.50 / ภ.ง.ด.51)
   - สร้างรายงานตามรูปแบบที่กรมสรรพากรกำหนด

8. **Review & Validate Tax Return / ตรวจสอบแบบแสดงภาษี**
   - ตรวจสอบความถูกต้องของตัวเลข
   - เปรียบเทียบกับข้อมูลใน GL
   - ตรวจสอบ Tax Invoice ครบถ้วน

9. **Submit Tax Return Filing / ยื่นแบบแสดงภาษี**
   - ยื่นผ่าน e-Filing (rd.go.th)
   - ยื่นด้วยตนเอง (กรณีพิเศษ)
   - บันทึก Filing Reference Number
   - บันทึก Filing Date

10. **Process Tax Payment / ชำระภาษี**
    - Debit: Output VAT Payable / WHT Payable
    - Credit: Bank Account
    - บันทึก Payment Reference
    - ชำระภายในกำหนด (ป้องกันค่าปรับ)

11. **Archive Tax Documents / จัดเก็บเอกสารภาษี**
    - จัดเก็บ Tax Invoice, Tax Return, Payment Receipt
    - จัดเก็บตามกฎหมาย (เก็บอย่างน้อย 5 ปี)
    - จัดเก็บในรูปแบบดิจิทัล

---

### 7. Financial Reporting Flow / Flow การจัดทำรายงานการเงิน

```
┌─────────────────┐
│  Select Report  │
│  Type           │
└────────┬────────┘
         │
    ┌────┼────────────┬──────────────┐
    │    │            │              │
    ▼    ▼            ▼              ▼
┌──────┐┌──────┐┌──────────┐┌───────────┐
│Trial ││Income││Balance   ││Cash Flow  │
│Balance││State-││Sheet     ││Statement  │
│      ││ment  ││          ││           │
└──┬───┘└──┬───┘└────┬─────┘└─────┬─────┘
   │       │         │            │
   ▼       ▼         ▼            ▼
┌─────────────────┐
│  Set Parameters │
│  - Period       │
│  - Company      │
│  - Department   │
│  - Comparative  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Query GL Data  │
│  (All Posted    │
│   Entries)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Account        │
│  Balances       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply Report   │
│  Structure      │
│  (Grouping &    │
│   Formatting)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Subtotals &    │
│  Totals         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Comparative    │
│  (vs Budget /   │
│   Prior Period) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review &       │
│  Validate       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│OK    │  │Error │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Investigate
   │              & Correct
   │
   ▼
┌─────────────────┐
│  Approve &      │
│  Publish        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Export          │
│  (PDF/Excel/    │
│   Dashboard)    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Select Report Type / เลือกประเภทรายงาน**
   - **Trial Balance / งบทดลอง**: แสดงยอดคงเหลือทุก Account — ตรวจสอบว่า Debit = Credit
   - **Income Statement (P&L) / งบกำไรขาดทุน**: รายได้ - ค่าใช้จ่าย = กำไร/ขาดทุน
   - **Balance Sheet / งบแสดงฐานะการเงิน**: สินทรัพย์ = หนี้สิน + ส่วนของเจ้าของ
   - **Cash Flow Statement / งบกระแสเงินสด**: กิจกรรมดำเนินงาน, ลงทุน, จัดหาเงิน

2. **Set Parameters / กำหนดพารามิเตอร์**
   - Reporting Period (เดือน, ไตรมาส, ปี)
   - Company / Entity
   - Department / Cost Center
   - Comparative Period (เปรียบเทียบงวดก่อน)
   - Currency

3. **Query GL Data / ดึงข้อมูลจาก GL**
   - ดึง Posted Entries ตาม Period
   - ดึง Opening Balances
   - ดึง Closing Balances
   - Filter ตาม Parameters

4. **Calculate Account Balances / คำนวณยอดบัญชี**
   - Opening Balance + Debit - Credit = Closing Balance
   - คำนวณสำหรับทุก Account
   - คำนวณ Sub-totals ตาม Group

5. **Apply Report Structure / ใช้โครงสร้างรายงาน**
   - จัดกลุ่มตาม Account Type
   - จัดเรียงตาม Account Code
   - ใช้ Template ตามมาตรฐาน (TAS/IFRS)

6. **Calculate Subtotals & Totals / คำนวณยอดรวมย่อยและยอดรวม**
   - คำนวณ Subtotal แต่ละ Group
   - คำนวณ Grand Total
   - คำนวณ Ratios (ถ้ามี)

7. **Generate Comparative / สร้างรายงานเปรียบเทียบ**
   - เปรียบเทียบกับ Budget
   - เปรียบเทียบกับงวดก่อน (MoM, YoY)
   - คำนวณ Variance (ผลต่าง)
   - คำนวณ Variance % (ผลต่างเป็นเปอร์เซ็นต์)

8. **Review & Validate / ตรวจสอบและยืนยัน**
   - ตรวจสอบว่า Trial Balance สมดุล
   - ตรวจสอบว่า Balance Sheet สมดุล (A = L + E)
   - ตรวจสอบ Intercompany Elimination (กรณี Consolidated)
   - ตรวจสอบ Rounding Differences

9. **Approve & Publish / อนุมัติและเผยแพร่**
   - CFO / Finance Director อนุมัติ
   - เผยแพร่ให้ Management
   - เผยแพร่ให้ Board of Directors (ถ้าจำเป็น)

10. **Export / ส่งออก**
    - PDF สำหรับเอกสารทางการ
    - Excel สำหรับการวิเคราะห์เพิ่มเติม
    - Dashboard แสดงบน BI Tool
    - API สำหรับ External System

---

### 8. Month-End / Year-End Close Flow / Flow การปิดงวดบัญชีสิ้นเดือน/สิ้นปี

```
┌─────────────────┐
│  Initiate       │
│  Close Process  │
│  (Month/Year)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Reconcile All  │
│  Sub-ledgers    │
│  (AR, AP, Bank, │
│   Inventory)    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│OK    │  │Diff  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Investigate
   │              & Resolve
   │
   ▼
┌─────────────────┐
│  Review         │
│  Accruals &     │
│  Prepayments    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Post Adjusting │
│  Entries        │
│  - Depreciation │
│  - Amortization │
│  - Accruals     │
│  - Provisions   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Intercompany   │
│  Reconciliation │
│  (if applicable)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Foreign        │
│  Currency       │
│  Revaluation    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate Trial │
│  Balance        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Balance│ │Not   │
│      │  │Balance│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Investigate
   │              & Correct
   │
   ▼
┌─────────────────┐
│  Generate       │
│  Financial      │
│  Statements     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Management     │
│  Review &       │
│  Approval       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Approve│ │Reject│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Make Adjustments
   │
   ▼
┌─────────────────┐
│  Close Period   │
│  (Lock Period)  │
└────────┬────────┘
         │
         ▼
┌──────────────────────────────────────┐
│  [Year-End Only]                     │
│  Close Temporary Accounts            │
│  (Revenue & Expense → Retained       │
│   Earnings)                          │
└──────────────────┬───────────────────┘
                   │
                   ▼
┌──────────────────────────────────────┐
│  [Year-End Only]                     │
│  Create Opening Balances             │
│  for New Fiscal Year                 │
└──────────────────┬───────────────────┘
                   │
                   ▼
┌─────────────────┐
│  Open New       │
│  Period         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Initiate Close Process / เริ่มกระบวนการปิดงวด**
   - กำหนดว่าปิด Month-End หรือ Year-End
   - แจ้งเตือนทุกแผนกให้เสร็จสิ้นการบันทึกรายการ
   - กำหนด Cut-off Date (วันตัดยอด)
   - สร้าง Close Checklist

2. **Reconcile All Sub-ledgers / กระทบยอด Sub-ledger ทั้งหมด**
   - AR Sub-ledger ↔ AR Control Account ใน GL
   - AP Sub-ledger ↔ AP Control Account ใน GL
   - Bank Sub-ledger ↔ Bank Account ใน GL
   - Inventory Sub-ledger ↔ Inventory Account ใน GL
   - Fixed Assets Sub-ledger ↔ Fixed Assets Account ใน GL

3. **Review Accruals & Prepayments / ตรวจสอบค่าใช้จ่ายค้างจ่ายและจ่ายล่วงหน้า**
   - ตรวจสอบ Accrued Expenses (เช่น ค่าไฟฟ้าค้างจ่าย)
   - ตรวจสอบ Accrued Revenue (เช่น รายได้ค้างรับ)
   - ตรวจสอบ Prepaid Expenses (เช่น ค่าเช่าจ่ายล่วงหน้า)
   - ตรวจสอบ Unearned Revenue (เช่น รายได้รับล่วงหน้า)

4. **Post Adjusting Entries / บันทึกรายการปรับปรุง**
   - **Depreciation / ค่าเสื่อมราคา**: Dr: Depreciation Expense, Cr: Accumulated Depreciation
   - **Amortization / ค่าตัดจำหน่าย**: Dr: Amortization Expense, Cr: Accumulated Amortization
   - **Accruals / ค่าใช้จ่ายค้างจ่าย**: Dr: Expense, Cr: Accrued Liability
   - **Provisions / ค่าเผื่อ**: Dr: Provision Expense, Cr: Provision Account
   - **Prepayment Amortization / ตัดจ่ายล่วงหน้า**: Dr: Expense, Cr: Prepaid Expense

5. **Intercompany Reconciliation / กระทบยอดระหว่างบริษัท** (ถ้ามี)
   - ตรวจสอบ Intercompany Balances
   - Eliminate Intercompany Transactions
   - Resolve Differences

6. **Foreign Currency Revaluation / ปรับมูลค่าเงินตราต่างประเทศ**
   - ปรับมูลค่า Monetary Items ตามอัตราแลกเปลี่ยน ณ วันสิ้นงวด
   - บันทึก Unrealized Gain/Loss
   - (ดูรายละเอียดใน Flow ที่ 9)

7. **Generate Trial Balance / สร้างงบทดลอง**
   - ตรวจสอบว่า Total Debit = Total Credit
   - ตรวจสอบว่าไม่มี Account ที่ยอดผิดปกติ
   - ถ้าไม่ Balance → ต้องหาสาเหตุและแก้ไข

8. **Generate Financial Statements / สร้างงบการเงิน**
   - Income Statement (งบกำไรขาดทุน)
   - Balance Sheet (งบแสดงฐานะการเงิน)
   - Cash Flow Statement (งบกระแสเงินสด)
   - Notes to Financial Statements (หมายเหตุประกอบงบ)

9. **Management Review & Approval / ผู้บริหารตรวจสอบและอนุมัติ**
   - Finance Manager ตรวจสอบ
   - CFO อนุมัติ
   - CEO รับทราบ

10. **Close Period / ปิดงวดบัญชี**
    - Lock Period ไม่ให้บันทึกรายการเพิ่ม
    - Status = Closed
    - สร้าง Audit Trail สำหรับ Period Close

11. **[Year-End Only] Close Temporary Accounts / ปิดบัญชีชั่วคราว** (เฉพาะสิ้นปี)
    - ปิดบัญชี Revenue ทั้งหมด → โอนไป Income Summary
    - ปิดบัญชี Expense ทั้งหมด → โอนไป Income Summary
    - ปิดบัญชี Income Summary → โอนไป Retained Earnings
    - Dr: Revenue Accounts, Cr: Income Summary
    - Dr: Income Summary, Cr: Expense Accounts
    - Dr/Cr: Income Summary, Cr/Dr: Retained Earnings

12. **[Year-End Only] Create Opening Balances / สร้างยอดยกมา** (เฉพาะสิ้นปี)
    - นำยอดคงเหลือ Permanent Accounts (Assets, Liabilities, Equity) ไปเป็น Opening Balance ของปีใหม่
    - Temporary Accounts (Revenue, Expense) เริ่มต้นที่ 0
    - ตรวจสอบความถูกต้องของ Opening Balances

13. **Open New Period / เปิดงวดบัญชีใหม่**
    - เปิด Accounting Period ใหม่
    - แจ้งเตือนทุกแผนกให้เริ่มบันทึกรายการ

---

### 9. Multi-Currency Flow / Flow สกุลเงินต่างประเทศ

```
┌─────────────────┐
│  Setup Exchange │
│  Rate Source    │
│  (Auto/Manual)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update         │
│  Exchange Rates │
│  (Daily)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Transaction    │
│  in Foreign     │
│  Currency       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Convert to     │
│  Functional     │
│  Currency       │
│  (at Txn Rate)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Record in GL   │
│  (Both FCY &    │
│   Local Amount) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Payment /      │
│  Receipt in     │
│  Foreign        │
│  Currency       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Realized       │
│  Gain/Loss      │
│  (Txn Rate vs   │
│   Payment Rate) │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Gain  │  │Loss  │
└──┬───┘  └──┬───┘
   │         │
   ▼         ▼
┌─────────────────┐
│  Post Realized  │
│  FX Gain/Loss   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Period-End     │
│  Revaluation    │
│  (Unrealized    │
│   Gain/Loss)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Revalue        │
│  Monetary Items │
│  at Closing     │
│  Rate           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Post           │
│  Unrealized     │
│  FX Gain/Loss   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Reverse        │
│  Revaluation    │
│  (Next Period   │
│   Start)        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Setup Exchange Rate Source / ตั้งค่าแหล่งอัตราแลกเปลี่ยน**
   - เชื่อมต่อ API (ธนาคารแห่งประเทศไทย, ECB, Reuters)
   - กำหนด Base Currency (สกุลเงินหลัก เช่น THB)
   - กำหนด Foreign Currencies ที่ใช้ (USD, EUR, JPY ฯลฯ)
   - กำหนดวิธีการอัปเดต (Auto/Manual)

2. **Update Exchange Rates / อัปเดตอัตราแลกเปลี่ยน**
   - อัปเดตรายวัน (Auto Fetch หรือ Manual Input)
   - บันทึก Buying Rate, Selling Rate, Mid Rate
   - เก็บ Historical Rate

3. **Transaction in Foreign Currency / ธุรกรรมในสกุลเงินต่างประเทศ**
   - สร้าง Invoice / Payment ในสกุลเงินต่างประเทศ
   - ระบุ Foreign Currency Amount
   - ระบุ Exchange Rate ณ วันที่ทำธุรกรรม

4. **Convert to Functional Currency / แปลงเป็นสกุลเงินหลัก**
   - คำนวณ: FCY Amount × Exchange Rate = Local Amount
   - ใช้ Transaction Date Rate
   - บันทึกทั้ง FCY Amount และ Local Amount

5. **Record in GL / บันทึกใน GL**
   - บันทึกทั้ง Foreign Currency Amount
   - บันทึก Local Currency Amount
   - บันทึก Exchange Rate ที่ใช้

6. **Payment/Receipt in Foreign Currency / จ่าย/รับเงินในสกุลเงินต่างประเทศ**
   - ชำระ/รับเงินในสกุลเงินต่างประเทศ
   - อัตราแลกเปลี่ยน ณ วันที่ชำระอาจต่างจากวันที่ Invoice

7. **Calculate Realized Gain/Loss / คำนวณกำไร/ขาดทุนที่เกิดขึ้นจริง**
   - Realized Gain/Loss = (Payment Rate - Transaction Rate) × FCY Amount
   - ถ้า Payment Rate > Transaction Rate (สำหรับ AP) → FX Loss
   - ถ้า Payment Rate < Transaction Rate (สำหรับ AP) → FX Gain
   - สำหรับ AR กลับกัน

8. **Post Realized FX Gain/Loss / บันทึกกำไร/ขาดทุนจากอัตราแลกเปลี่ยนที่เกิดจริง**
   - Dr/Cr: Realized FX Gain/Loss Account
   - บันทึกอัตโนมัติเมื่อ Payment/Receipt ถูก Post

9. **Period-End Revaluation / ปรับมูลค่า ณ สิ้นงวด**
   - ปรับมูลค่า Monetary Items (AR, AP, Bank FCY) ตามอัตราปิด
   - คำนวณ Unrealized Gain/Loss
   - Unrealized = (Closing Rate - Book Rate) × Outstanding FCY Balance

10. **Revalue Monetary Items / ปรับมูลค่ารายการเงินตรา**
    - AR ในสกุลเงินต่างประเทศ
    - AP ในสกุลเงินต่างประเทศ
    - Bank Balance ในสกุลเงินต่างประเทศ
    - Loan ในสกุลเงินต่างประเทศ

11. **Post Unrealized FX Gain/Loss / บันทึกกำไร/ขาดทุนที่ยังไม่เกิดขึ้นจริง**
    - Dr/Cr: Monetary Item, Cr/Dr: Unrealized FX Gain/Loss
    - บันทึกเป็น Adjusting Entry ของงวด

12. **Reverse Revaluation / กลับรายการปรับมูลค่า**
    - กลับรายการ Unrealized FX Gain/Loss ในวันแรกของงวดถัดไป
    - เพื่อให้ Realized Gain/Loss คำนวณได้ถูกต้องเมื่อมีการชำระจริง

---

### 10. Budgeting Flow / Flow การจัดทำงบประมาณ

```
┌─────────────────┐
│  Define Budget  │
│  Period &       │
│  Parameters     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Budget  │
│  Template       │
│  (by Account /  │
│   Department)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Department     │
│  Heads Submit   │
│  Budget         │
│  Proposals      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Finance Team   │
│  Consolidate    │
│  & Review       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Allocate       │
│  Budget by      │
│  Department /   │
│  Cost Center    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Approval       │
│  Process        │
│  (Management /  │
│   Board)        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Approve│ │Reject│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Revise Budget
   │
   ▼
┌─────────────────┐
│  Publish        │
│  Approved       │
│  Budget         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Monitor        │
│  Actual vs      │
│  Budget         │
│  (Monthly)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Variance       │
│  Analysis       │
│  (Favorable /   │
│   Unfavorable)  │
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
   │         └──► Alert
   │              Management
   │              & Request
   │              Budget
   │              Amendment
   │
   ▼
┌─────────────────┐
│  Generate       │
│  Budget vs      │
│  Actual Report  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Forecast       │
│  Update         │
│  (Rolling       │
│   Forecast)     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Define Budget Period & Parameters / กำหนดช่วงเวลาและพารามิเตอร์งบประมาณ**
   - กำหนด Fiscal Year
   - กำหนด Budget Period (Monthly / Quarterly)
   - กำหนด Budget Version (Original, Revised)
   - กำหนด Budget Method (Top-down, Bottom-up, Zero-based)

2. **Create Budget Template / สร้างแม่แบบงบประมาณ**
   - สร้าง Template ตาม Chart of Accounts
   - จัดกลุ่มตาม Department / Cost Center
   - กำหนด Line Items (Revenue, COGS, Operating Expenses ฯลฯ)
   - ใส่ Prior Year Actuals เป็น Reference

3. **Department Heads Submit Budget Proposals / หัวหน้าแผนกส่งข้อเสนองบประมาณ**
   - แต่ละแผนกกรอกงบประมาณที่ต้องการ
   - ระบุเหตุผลและ Justification
   - แนบ Supporting Documents
   - ส่งภายใน Deadline

4. **Finance Team Consolidate & Review / ทีมการเงินรวบรวมและตรวจสอบ**
   - รวมงบประมาณจากทุกแผนก
   - ตรวจสอบความสมเหตุสมผล
   - เปรียบเทียบกับ Historical Data
   - ตรวจสอบ Overall Budget ว่าเป็นไปได้

5. **Allocate Budget by Department / จัดสรรงบประมาณตามแผนก**
   - จัดสรรงบตามลำดับความสำคัญ
   - กำหนด Budget Ceiling แต่ละแผนก
   - แบ่งตาม Monthly Distribution (Even, Seasonal)

6. **Approval Process / กระบวนการอนุมัติ**
   - Finance Manager อนุมัติเบื้องต้น
   - CEO อนุมัติ
   - Board of Directors อนุมัติ (ถ้าจำเป็น)
   - ถ้าถูก Reject → กลับไปแก้ไข

7. **Publish Approved Budget / เผยแพร่งบประมาณที่อนุมัติแล้ว**
   - เผยแพร่ให้ทุกแผนก
   - กำหนด Budget Control (Strict / Warning / None)
   - เปิดใช้งาน Budget Checking ในระบบ

8. **Monitor Actual vs Budget / ติดตามเปรียบเทียบจริง vs งบประมาณ**
   - ตรวจสอบ Actual Spending ทุกเดือน
   - เปรียบเทียบกับ Budget ที่อนุมัติ
   - แสดง Dashboard แบบ Real-time
   - แจ้งเตือนเมื่อใกล้ถึง Budget Limit

9. **Variance Analysis / วิเคราะห์ผลต่าง**
   - **Favorable Variance**: ใช้จ่ายน้อยกว่างบ / รายได้มากกว่างบ
   - **Unfavorable Variance**: ใช้จ่ายมากกว่างบ / รายได้น้อยกว่างบ
   - วิเคราะห์สาเหตุของ Variance
   - จัดทำ Variance Report

10. **Over Budget Alert / แจ้งเตือนเกินงบประมาณ**
    - แจ้งเตือนอัตโนมัติเมื่อใช้งบเกิน Threshold (เช่น 80%, 100%)
    - ส่ง Alert ให้ Department Head และ Finance
    - Request Budget Amendment (ถ้าจำเป็น)
    - อนุมัติ Budget Transfer ระหว่างหมวด

11. **Generate Budget vs Actual Report / สร้างรายงานเปรียบเทียบงบประมาณ**
    - Monthly Budget vs Actual
    - YTD (Year-to-Date) Budget vs Actual
    - Variance Amount & Variance %
    - Trend Analysis

12. **Forecast Update (Rolling Forecast) / อัปเดตพยากรณ์**
    - อัปเดต Forecast ตาม Actual Performance
    - ปรับ Forecast ที่เหลือของปี
    - เปรียบเทียบ Original Budget vs Revised Forecast
    - ใช้ข้อมูลเพื่อวางแผนปีถัดไป

---

## 📝 Notes / หมายเหตุ

### Compliance / การปฏิบัติตามกฎระเบียบ

- **TAS/TFRS**: ปฏิบัติตามมาตรฐานการรายงานทางการเงินของไทย (Thai Accounting Standards / Thai Financial Reporting Standards)
- **IFRS**: ปฏิบัติตามมาตรฐานการรายงานทางการเงินระหว่างประเทศ (กรณีบริษัทจดทะเบียน)
- **Tax Regulations**: ปฏิบัติตามประมวลรัษฎากร (กรมสรรพากร)
- **Data Retention**: เก็บเอกสารทางบัญชีอย่างน้อย 5 ปี ตามกฎหมาย
- **e-Tax Invoice**: รองรับระบบ e-Tax Invoice ของกรมสรรพากร
- **Transfer Pricing**: รองรับการจัดทำเอกสาร Transfer Pricing (กรณีมีธุรกรรมระหว่างบริษัทในเครือ)

### Audit Trail / เส้นทางการตรวจสอบ

- บันทึกทุกการสร้าง แก้ไข ลบ รายการบัญชี
- บันทึก User ID, Timestamp, IP Address ทุก Transaction
- ไม่สามารถลบ Posted Journal Entry ได้ (ต้อง Reverse)
- บันทึกประวัติ Approval Chain ครบถ้วน
- รองรับ Internal Audit & External Audit
- สร้าง Audit Report ได้ตลอดเวลา

### Performance / ประสิทธิภาพ

- ใช้ Database Index สำหรับ Account Code, Date, Reference Number
- ใช้ Materialized View สำหรับ Financial Reports
- ใช้ Cache สำหรับ Exchange Rates, Tax Rates, Chart of Accounts
- ใช้ Batch Processing สำหรับ Month-End Close, Revaluation
- ใช้ Background Job สำหรับ Report Generation
- ใช้ Partitioning สำหรับ Journal Entry Table (แบ่งตาม Period)
- ใช้ Read Replica สำหรับ Reporting Queries

### Integration / การเชื่อมต่อ

- **ERP System**: เชื่อมต่อกับระบบ Sales, Purchase, Inventory เพื่อรับ Source Documents อัตโนมัติ
- **Banking System**: เชื่อมต่อ Open Banking API สำหรับ Bank Statement Import & Payment Processing
- **Tax System**: เชื่อมต่อ e-Filing กรมสรรพากร สำหรับยื่นแบบภาษีออนไลน์
- **Payroll System**: เชื่อมต่อเพื่อรับ Payroll Journal Entries อัตโนมัติ
- **BI/Analytics**: เชื่อมต่อ Dashboard (Power BI, Tableau, Grafana) สำหรับ Financial Analytics
- **Document Management**: เชื่อมต่อระบบจัดเก็บเอกสาร สำหรับ Supporting Documents
- **Approval Workflow**: เชื่อมต่อระบบอนุมัติ (Email, LINE, Slack Notification)

---

**Last Updated:** February 24, 2026
