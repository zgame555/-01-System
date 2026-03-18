# Hotel PMS System Flow / Flow ระบบจัดการโรงแรม (Property Management System)

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบจัดการโรงแรม (PMS) ครอบคลุมกระบวนการสำคัญตั้งแต่การจองห้องพัก Front Desk การจัดห้อง แม่บ้าน อาหารเครื่องดื่ม การเรียกเก็บเงิน Concierge และ Night Audit

---

## 🔄 Core Flows / Flow หลัก

### 1. Reservation Flow / Flow การจองห้องพัก

```
┌─────────────────┐
│  Booking        │
│  Request        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Search Room    │
│  Availability   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Room    │
│  Type & Rate    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Guest Info     │
│  Collection     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Rate &         │
│  Package Select │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Direct│  │OTA/Agent │
│Book  │  │Channel   │
└──┬───┘  └──┬───────┘
   │         │
   └────┬────┘
        │
        ▼
┌─────────────────┐
│  Payment /      │
│  Guarantee      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Confirmation   │
│  Letter Sent    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Booking Request / คำขอจองห้อง**
   - รับจาก Direct (โทรศัพท์, Website, Walk-in)
   - รับจาก OTA (Agoda, Booking.com, Expedia)
   - รับจาก Travel Agent / Corporate
   - ระบุวันเข้าพัก-ออก, จำนวนแขก

2. **Search Availability / ค้นหาห้องว่าง**
   - ตรวจสอบ Room Availability ตาม Room Type
   - ตรวจสอบ Overbooking Level
   - แสดงราคาตาม Rate Plan

3. **Select Room Type & Rate / เลือกประเภทห้องและราคา**
   - เลือก Room Type (Standard, Deluxe, Suite)
   - เลือก Rate Plan (BAR, Corporate, Package)
   - เลือก Add-on (อาหารเช้า, Airport Transfer)

4. **Guest Info / ข้อมูลแขก**
   - บันทึกข้อมูลผู้เข้าพัก
   - ตรวจสอบ Guest History
   - บันทึก Special Request (เตียงเสริม, ชั้นสูง)

5. **Payment Guarantee / ค้ำประกันการจอง**
   - Pre-authorization บัตรเครดิต
   - รับ Deposit
   - บันทึก Payment Terms

6. **Confirmation / ยืนยันการจอง**
   - สร้าง Confirmation Number
   - ส่ง Confirmation Letter (Email/SMS)
   - Sync กับ Channel Manager

---

### 2. Front Desk / Check-in Flow / Flow เคาน์เตอร์ต้อนรับ

```
┌─────────────────┐
│  Guest Arrival  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Retrieve       │
│  Reservation    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Found │  │Walk  │
│      │  │-in   │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Create New Reservation
   │
   ▼
┌─────────────────┐
│  ID Verify &    │
│  Registration   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign Room    │
│  Number         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Issue Key Card │
│  & Welcome Kit  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Guest Folio    │
│  Opened         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Guest Arrival / แขกมาถึง**
   - ค้นหาจากชื่อ/Confirmation Number
   - ตรวจสอบ Early Check-in Availability
   - ต้อนรับแขก VIP/Loyalty Member

2. **Retrieve Reservation / ค้นหาการจอง**
   - ดึงข้อมูลการจอง
   - ตรวจสอบ Payment Status
   - ตรวจสอบ Special Requests

3. **ID Verification / ยืนยันตัวตน**
   - สแกนบัตรประชาชน/Passport
   - บันทึกเข้า Registration Card
   - ส่งข้อมูลแขกต่างชาติให้ ตม. (TM.30)

4. **Assign Room / จัดห้อง**
   - เลือกห้องจาก Room Rack
   - พิจารณา Preference (ชั้น, วิว, ห้างจากลิฟต์)
   - ตรวจสอบสถานะ Housekeeping (Clean/Inspected)

5. **Issue Key Card / ออกบัตรเข้าห้อง**
   - Encode Key Card ตาม Room Number
   - กำหนดวันหมดอายุ Key Card
   - ให้ Welcome Kit พร้อม WiFi Password

6. **Open Guest Folio / เปิด Folio**
   - สร้าง Guest Folio สำหรับบันทึกค่าใช้จ่าย
   - ตั้งค่า Credit Limit
   - Routing Instruction (บริษัทจ่าย/ส่วนตัว)

---

### 3. Room Assignment & Status Flow / Flow จัดการสถานะห้อง

```
┌─────────────────┐
│  Room Status    │
│  Dashboard      │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────────┐
│  Status Matrix                          │
│                                         │
│  ┌────────┐ ┌────────┐ ┌────────┐      │
│  │Vacant  │ │Occupied│ │Out of  │      │
│  │Clean   │ │Dirty   │ │Order   │      │
│  │(VC)    │ │(OD)    │ │(OOO)   │      │
│  └───┬────┘ └───┬────┘ └───┬────┘      │
│      │          │          │            │
│  ┌────────┐ ┌────────┐ ┌────────┐      │
│  │Vacant  │ │Occupied│ │Due Out │      │
│  │Dirty   │ │Clean   │ │(DO)    │      │
│  │(VD)    │ │(OC)    │ │        │      │
│  └────────┘ └────────┘ └────────┘      │
└─────────────────────────────────────────┘
         │
         ▼
┌─────────────────┐
│  Auto-Assign    │
│  Algorithm      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Status  │
│  Real-time      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Room Status Dashboard / แดชบอร์ดสถานะห้อง**
   - แสดง Room Rack แบบ Real-time
   - แบ่งสีตามสถานะ (เขียว=ว่าง, แดง=เข้าพัก, เหลือง=ยังไม่ทำความสะอาด)
   - แสดงข้อมูล Guest, Check-out Date

2. **Status Transitions / การเปลี่ยนสถานะ**
   - Check-in: VD/VC ► Occupied
   - Check-out: Occupied ► Vacant Dirty
   - Housekeeping Done: VD ► VC
   - Maintenance: Any ► OOO

3. **Auto-Assign Algorithm / ระบบจัดห้องอัตโนมัติ**
   - จัดห้องตาม Guest Preference
   - กระจายห้องเพื่อลดค่าพลังงาน
   - พิจารณา VIP, Loyalty Status
   - Upgrade อัตโนมัติเมื่อห้องว่าง

---

### 4. Housekeeping Flow / Flow แม่บ้าน

```
┌─────────────────┐
│  Daily Room     │
│  Assignment     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Task List      │
└────────┬────────┘
         │
    ┌────┴─────────┬────────────┐
    │              │            │
    ▼              ▼            ▼
┌──────┐   ┌──────────┐  ┌──────────┐
│Check │   │Stay-over │  │Departure │
│-out  │   │Clean     │  │Deep      │
│Clean │   │          │  │Clean     │
└──┬───┘   └──┬───────┘  └──┬───────┘
   │          │             │
   └────┬─────┴─────────────┘
        │
        ▼
┌─────────────────┐
│  Housekeeper    │
│  Starts Clean   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Mark Complete  │
│  & Report Issue │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Supervisor     │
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
   │         └──► Re-clean
   ▼
┌─────────────────┐
│  Update Room    │
│  Status = Clean │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Daily Assignment / จัดงานประจำวัน**
   - สร้าง Task List ตามสถานะห้อง
   - จัดสรรห้องให้แม่บ้านแต่ละคน
   - กำหนดลำดับความสำคัญ (VIP, Check-in soon)

2. **Generate Task List / สร้างรายการงาน**
   - Check-out Clean: ทำความสะอาดแบบเต็มรูปแบบ
   - Stay-over: ทำความสะอาดระหว่างเข้าพัก
   - Deep Clean: ทำความสะอาดเชิงลึกตามรอบ

3. **Cleaning / ทำความสะอาด**
   - เริ่มงานผ่าน Mobile App
   - บันทึกเวลาเริ่ม-เสร็จ
   - ใช้ Checklist ตาม Room Type

4. **Report Issues / รายงานปัญหา**
   - รายงานอุปกรณ์ชำรุด
   - รายงานของหาย/สิ่งของแขกทิ้งไว้
   - ขอ Minibar Replenishment

5. **Supervisor Inspection / หัวหน้าตรวจ**
   - ตรวจสอบตาม Checklist
   - ตรวจสุ่มห้อง VIP ทุกห้อง
   - ถ่ายรูปยืนยัน (ถ้ากำหนด)

6. **Update Status / อัปเดตสถานะ**
   - เปลี่ยนสถานะห้อง: Dirty ► Clean/Inspected
   - แจ้ง Front Desk ว่าห้องพร้อม
   - อัปเดต Minibar Inventory

---

### 5. F&B (Food & Beverage) Flow / Flow อาหารและเครื่องดื่ม

```
┌─────────────────┐
│  Guest Order    │
│  (Room/Restaurant│
│  /Bar)          │
└────────┬────────┘
         │
    ┌────┴─────────┬────────────┐
    │              │            │
    ▼              ▼            ▼
┌──────┐   ┌──────────┐  ┌──────────┐
│Room  │   │Restaurant│  │Mini Bar  │
│Service│  │Order     │  │Charge    │
└──┬───┘   └──┬───────┘  └──┬───────┘
   │          │             │
   └────┬─────┴─────────────┘
        │
        ▼
┌─────────────────┐
│  Send to        │
│  Kitchen/Bar    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Prepare &      │
│  Serve          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Post Charge    │
│  to Guest Folio │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Guest Order / รับออเดอร์**
   - Room Service: สั่งผ่านโทรศัพท์/App
   - Restaurant: สั่งผ่าน POS
   - Mini Bar: บันทึกการใช้จาก Minibar

2. **Route to Kitchen / ส่งเข้าครัว**
   - ส่ง Order ไปยัง Kitchen Display
   - แยก Station (ร้อน, เย็น, เบเกอรี่)
   - กำหนด Priority (Room Service มี SLA)

3. **Prepare & Serve / เตรียมและเสิร์ฟ**
   - ทำอาหารตาม Recipe
   - Room Service: ส่งถึงห้อง
   - Restaurant: เสิร์ฟที่โต๊ะ

4. **Post to Folio / บันทึกค่าใช้จ่าย**
   - Post ค่าอาหารเข้า Guest Folio
   - รวม Service Charge + Tax
   - หรือเก็บเงินสด ณ จุดขาย

---

### 6. Billing & Check-out Flow / Flow เรียกเก็บเงินและ Check-out

```
┌─────────────────┐
│  Guest Request  │
│  Check-out      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review Guest   │
│  Folio          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify All     │
│  Charges        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│OK    │  │Dispute│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Adjust / Void Charge
   │
   ▼
┌─────────────────┐
│  Apply Payment  │
│  (Cash/Card/    │
│   City Ledger)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Invoice/Receipt│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Deactivate     │
│  Key Card       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Room    │
│  Status = VD    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Check-out Request / ขอ Check-out**
   - แขกแจ้งที่เคาน์เตอร์
   - Express Check-out ผ่าน App/TV
   - Late Check-out Request (คิดค่าธรรมเนียมถ้าเกินเวลา)

2. **Review Folio / ตรวจสอบ Folio**
   - แสดงค่าใช้จ่ายทั้งหมด (ห้องพัก, อาหาร, Minibar, โทรศัพท์)
   - ตรวจสอบ Pending Charges
   - ตรวจ Last-minute Minibar

3. **Verify Charges / ยืนยันค่าใช้จ่าย**
   - แขกตรวจสอบรายการ
   - Adjustment ถ้ามีข้อผิดพลาด
   - Manager Approval สำหรับ Void/Rebate

4. **Apply Payment / ชำระเงิน**
   - Cash / Credit Card / Bank Transfer
   - City Ledger (ส่งบิลไปบริษัท)
   - Split Folio (แยกส่วนตัว/บริษัท)

5. **Generate Invoice / ออกใบแจ้งหนี้**
   - พิมพ์ Invoice / Tax Invoice
   - ส่ง E-Receipt ทาง Email
   - บันทึกเข้า Accounting

6. **Finalize / ปิด Check-out**
   - ยกเลิก Key Card
   - อัปเดตสถานะห้อง = Vacant Dirty
   - แจ้ง Housekeeping ให้ทำความสะอาด

---

### 7. Concierge Flow / Flow บริการ Concierge

```
┌─────────────────┐
│  Guest Request  │
│  (Phone/App/    │
│   In-person)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Log Request    │
│  in System      │
└────────┬────────┘
         │
    ┌────┴─────────┬────────────┐
    │              │            │
    ▼              ▼            ▼
┌──────┐   ┌──────────┐  ┌──────────┐
│Tour/ │   │Transport │  │Special   │
│Ticket│   │Arrange   │  │Request   │
└──┬───┘   └──┬───────┘  └──┬───────┘
   │          │             │
   └────┬─────┴─────────────┘
        │
        ▼
┌─────────────────┐
│  Fulfill        │
│  Request        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Confirm &      │
│  Notify Guest   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Post Charge    │
│  (if any)       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Guest Request / รับคำขอจากแขก**
   - จอง Tour / สถานที่ท่องเที่ยว
   - จัดรถรับ-ส่ง / Taxi
   - จองร้านอาหาร / ตั๋วภาพยนตร์
   - ขอของพิเศษ (ดอกไม้, เค้ก)

2. **Log Request / บันทึกคำขอ**
   - บันทึกใน Concierge System
   - กำหนดลำดับความสำคัญ
   - Assign ให้พนักงานรับผิดชอบ

3. **Fulfill / ดำเนินการ**
   - ติดต่อ Vendor / Supplier
   - จัดเตรียมตามคำขอ
   - ติดตามสถานะ

4. **Confirm & Notify / ยืนยันและแจ้งแขก**
   - แจ้งแขกเมื่อเสร็จเรียบร้อย
   - ส่งรายละเอียดการจอง
   - ติดตาม Feedback

5. **Post Charge / บันทึกค่าใช้จ่าย**
   - Post ค่าใช้จ่ายเข้า Guest Folio
   - หรือเก็บเงินสดแยกต่างหาก
   - บันทึก Commission (ถ้ามี)

---

### 8. Night Audit Flow / Flow Night Audit

```
┌─────────────────┐
│  End of Day     │
│  Trigger        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify All     │
│  Transactions   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Post Room      │
│  Charges        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Reconcile      │
│  Cashier Shift  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Run No-Show    │
│  & Auto-Cancel  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Daily Reports  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Roll Date      │
│  (Business Date │
│   +1)           │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **End of Day Trigger / เริ่ม Night Audit**
   - ทำทุกวันเวลา ~02:00-03:00
   - ตรวจสอบว่าไม่มี Transaction ค้าง
   - Lock System ระหว่าง Audit

2. **Verify Transactions / ตรวจสอบรายการ**
   - ตรวจสอบ Posting ทั้งหมดของวัน
   - ตรวจสอบ Balance ใน Guest Folio
   - ตรวจสอบ Credit Limit ที่เกิน

3. **Post Room Charges / Post ค่าห้อง**
   - Post ค่าห้องรายวันเข้า Guest Folio
   - Post ค่า Tax, Service Charge
   - Post Package Charges (อาหารเช้า)

4. **Reconcile Cashier / ปิดยอด Cashier**
   - สรุปยอดเงินสดแต่ละ Shift
   - ตรวจสอบ Over/Short
   - ปิด Cashier Shift

5. **No-Show & Auto-Cancel / จัดการ No-Show**
   - ค้นหา Reservation ที่ไม่มา
   - Charge No-Show Fee (ถ้ากำหนด)
   - ยกเลิก Reservation ที่ผ่านมาแล้ว

6. **Generate Reports / สร้างรายงาน**
   - Daily Revenue Report
   - Occupancy Report
   - ADR (Average Daily Rate)
   - RevPAR (Revenue Per Available Room)

7. **Roll Date / เปลี่ยนวันทำการ**
   - เปลี่ยน Business Date เป็นวันถัดไป
   - เปิด System ให้ใช้งานปกติ
   - ส่ง Report ให้ Management

---

## 📝 Notes / หมายเหตุ

### Error Handling / การจัดการข้อผิดพลาด

- Night Audit ต้องสามารถ Rollback ได้หากเกิดข้อผิดพลาด
- Overbooking Handling: มี Walk Policy สำหรับแขกที่ต้องย้ายโรงแรม
- Payment Failure: Retry + Alert Manager
- Channel Manager Sync Error: Queue + Manual Retry

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- Room Availability Cache สำหรับ Real-time Search
- Batch Processing สำหรับ Night Audit
- Queue สำหรับ Channel Manager Sync
- Read Replica สำหรับ Reporting

### Security Considerations / ข้อควรพิจารณาด้านความปลอดภัย

- PCI DSS สำหรับ Credit Card Data
- Guest Data Privacy (PDPA Compliance)
- Key Card Encryption
- Role-based Access (Front Desk, Housekeeping, Manager, Night Auditor)

### Integration Points / จุดเชื่อมต่อ

- Channel Manager: Agoda, Booking.com, Expedia
- Payment Gateway: Credit Card, QR Payment
- Door Lock System: Key Card Encoding
- Accounting System: Revenue Posting
- PBX: โทรศัพท์ในห้อง
- TV System: In-room Entertainment & Services

---

**Last Updated:** February 24, 2026
