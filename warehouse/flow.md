# Warehouse Management System (WMS) Flow / Flow ระบบจัดการคลังสินค้า

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบจัดการคลังสินค้า (WMS) ครอบคลุมกระบวนการสำคัญตั้งแต่การรับสินค้าเข้า การจัดเก็บ การหยิบสินค้า การแพ็ค การจัดส่ง การนับสต็อค Cross-Dock การคืนสินค้า และการจัดการ Zone/Bin

> **หมายเหตุ:** ระบบ WMS รองรับ RFID/Barcode Scanning และสามารถ Integrate กับ Automation อย่าง AMR (Autonomous Mobile Robots) และ Conveyor Systems ได้

---

## 🔄 Core Flows / Flow หลัก

### 1. Receiving / Inbound Flow / Flow การรับสินค้าเข้า

```
┌─────────────────┐
│  Supplier       │
│  Delivery       │
│  Appointment    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check-in at    │
│  Gate           │
│  - PO Number    │
│  - Carrier Info │
│  - Appointment  │
│    Validation   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │No    │
│Appt  │  │Appt  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Queue / Reschedule
   │
   ▼
┌─────────────────┐
│  Dock           │
│  Assignment     │
│  - Available    │
│    Dock Door    │
│  - Priority     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Unload         │
│  Shipment       │
│  - Pallet/Case  │
│  - Scan Barcode │
│  - Count Units  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Quality        │
│  Inspection     │
│  - Visual Check │
│  - Sample Test  │
│  - Temperature  │
│    (Cold Chain) │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Quarantine Zone
   │              + Supplier Notification
   │
   ▼
┌─────────────────┐
│  Generate GRN   │
│  (Goods Receipt │
│   Note)         │
│  - PO Match     │
│  - Qty Confirm  │
│  - Discrepancy  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update         │
│  Inventory      │
│  (Received Qty) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Trigger        │
│  Put-Away       │
│  Task           │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Delivery Appointment / นัดหมายส่งสินค้า**
   - Supplier ทำนัดหมายล่วงหน้าผ่านระบบ (Dock Scheduling)
   - ระบุ PO Number, จำนวนพาเลท/กล่อง, ประเภทสินค้า
   - ระบบจัดสรร Time Slot ให้ตาม Dock Capacity
   - ส่ง Confirmation ให้ Supplier พร้อม Dock Number

2. **Gate Check-in / เช็คอินที่ประตู**
   - ตรวจสอบ PO Number กับ Appointment
   - ตรวจสอบข้อมูลผู้ขนส่ง (Carrier ID, Driver ID)
   - หากไม่มี Appointment → เข้าคิวรอ หรือนัดใหม่
   - บันทึกเวลาเข้า (Arrival Time)

3. **Dock Assignment / จัดสรร Dock**
   - ระบบเลือก Dock Door ที่ว่างและเหมาะสม
   - พิจารณาจากประเภทสินค้า (Refrigerated Dock, Oversized Dock)
   - พิจารณาระยะทางไปยัง Storage Zone ที่จะจัดเก็บ
   - แจ้ง Dock Number ให้คนขับรถ

4. **Unload Shipment / ขนถ่ายสินค้า**
   - ขนถ่ายสินค้าจากรถขนส่งลง Dock
   - สแกน Barcode/RFID แต่ละ Pallet/Case
   - นับจำนวนจริง (Actual Count) เทียบกับ PO
   - บันทึก Discrepancy ถ้ามี (Over/Short/Damage)

5. **Quality Inspection / ตรวจสอบคุณภาพ**
   - ตรวจสอบสภาพภายนอก (Visual Check)
   - ตรวจ Sample ตามมาตรฐาน (AQL Sampling)
   - ตรวจอุณหภูมิสำหรับ Cold Chain
   - สินค้าที่ไม่ผ่าน → ย้ายไป Quarantine Zone + แจ้ง Supplier

6. **Generate GRN / สร้างใบรับสินค้า**
   - สร้าง Goods Receipt Note อ้างอิง PO
   - ยืนยันจำนวนที่รับจริง
   - บันทึก Discrepancy (Short/Over/Damage)
   - อัปเดต Inventory ทันที

---

### 2. Put-Away Flow / Flow การจัดเก็บสินค้า

```
┌─────────────────┐
│  Put-Away Task  │
│  Generated      │
│  (from GRN)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Scan Item      │
│  - Barcode/RFID │
│  - SKU          │
│  - Lot Number   │
│  - Expiry Date  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  System Suggest │
│  Bin Location   │
│  - Zone Rules   │
│  - Weight/Size  │
│  - Velocity     │
│  - FIFO/FEFO   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Accept│  │Override  │
│Sugge-│  │Location  │
│stion │  │(Manual)  │
└──┬───┘  └────┬─────┘
   │           │
   └─────┬─────┘
         │
         ▼
┌─────────────────┐
│  Travel to      │
│  Bin Location   │
│  (Optimized     │
│   Route)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Scan Bin       │
│  Barcode        │
│  (Confirm       │
│   Location)     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Match │  │Wrong │
│      │  │Bin   │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Alert: Wrong Location
   │
   ▼
┌─────────────────┐
│  Place Item     │
│  in Bin         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Confirm        │
│  Put-Away       │
│  (Scan Again)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update         │
│  Location in    │
│  WMS            │
│  + RFID Tag     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Put-Away Task / งานจัดเก็บ**
   - ระบบสร้าง Task อัตโนมัติหลังจากสร้าง GRN
   - แสดง Task บน Mobile Device ของพนักงานคลัง
   - จัดลำดับ Priority ตาม Urgency (สินค้าใกล้หมดอายุ, สินค้า Hot-selling)

2. **Scan Item / สแกนสินค้า**
   - สแกน Barcode หรือ RFID Tag ของสินค้า
   - ระบบดึงข้อมูล SKU, Lot Number, Expiry Date
   - ตรวจสอบว่าข้อมูลตรงกับ GRN

3. **Suggest Bin Location / แนะนำตำแหน่งจัดเก็บ**
   - ระบบแนะนำ Bin ที่เหมาะสมตาม:
     - **Zone Rules:** สินค้าประเภทเดียวกันอยู่ Zone เดียวกัน
     - **Weight/Size:** Bin ที่รองรับน้ำหนัก/ขนาดได้
     - **Velocity:** สินค้าขายดี → เก็บใกล้ Picking Area
     - **FIFO/FEFO:** จัดเรียงตามวันที่เข้า/วันหมดอายุ
   - พนักงานสามารถ Override เลือกตำแหน่งอื่นได้

4. **Travel & Confirm Location / เดินทางและยืนยันตำแหน่ง**
   - ระบบคำนวณเส้นทางที่สั้นที่สุด (Optimized Route)
   - พนักงานเดินทางไปยัง Bin ที่แนะนำ
   - สแกน Bin Barcode เพื่อยืนยันตำแหน่ง
   - หากสแกนผิด Bin → แจ้งเตือนทันที

5. **Update WMS / อัปเดตระบบ**
   - บันทึกตำแหน่งจัดเก็บใน WMS
   - อัปเดต RFID Tag (ถ้ามี)
   - อัปเดต Available Stock สำหรับ Order Fulfillment
   - บันทึก Put-Away Time สำหรับ Performance Tracking

---

### 3. Pick Flow / Flow การหยิบสินค้า

```
┌─────────────────┐
│  Orders         │
│  Received       │
│  (from OMS)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Wave Planning  │
│  - Group Orders │
│  - Priority     │
│  - Cut-off Time │
│  - Carrier SLA  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Pick    │
│  Strategy       │
└────────┬────────┘
         │
    ┌────┴──────┬──────────┐
    │           │          │
    ▼           ▼          ▼
┌───────┐ ┌────────┐ ┌────────┐
│Batch  │ │Zone    │ │Cluster │
│Pick   │ │Pick    │ │Pick    │
└───┬───┘ └───┬────┘ └───┬────┘
    │         │          │
    └────┬────┘──────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Pick List      │
│  - Item / SKU   │
│  - Qty          │
│  - Bin Location │
│  - Route Order  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign to      │
│  Picker         │
│  (Mobile Device)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Travel to      │
│  Bin Location   │
│  (Optimized     │
│   Path)         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Scan Bin +     │
│  Scan Item      │
│  (Confirm Pick) │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Match │  │Exception │
└──┬───┘  └────┬─────┘
   │           │
   │      ┌────┴──────────┐
   │      │               │
   │      ▼               ▼
   │  ┌──────────┐  ┌──────────┐
   │  │Short     │  │Wrong     │
   │  │Pick      │  │Item      │
   │  │(Not      │  │(Mismatch)│
   │  │ Enough)  │  │          │
   │  └────┬─────┘  └────┬─────┘
   │       │              │
   │       └──► Backorder └──► Alert
   │           or Reallocate
   │
   ▼
┌─────────────────┐
│  Place in       │
│  Pick Cart /    │
│  Tote           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Move to        │
│  Packing        │
│  Station        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Wave Planning / วางแผน Wave**
   - รวมกลุ่ม Orders ที่ได้รับจาก OMS (Order Management System)
   - จัดลำดับตาม Priority, Cut-off Time, Carrier SLA
   - แบ่ง Wave ตามช่วงเวลา (เช่น ทุก 30 นาที, ทุกชั่วโมง)
   - คำนวณ Workload และจัดสรรพนักงาน

2. **Select Pick Strategy / เลือกกลยุทธ์การหยิบ**
   - **Batch Pick:** หยิบหลาย Order พร้อมกัน (SKU เดียวกัน รวมจำนวน)
   - **Zone Pick:** แบ่ง Zone ให้พนักงานแต่ละคนรับผิดชอบ
   - **Cluster Pick:** หยิบหลาย Order พร้อมกันใน Cart เดียว (แยก Tote)
   - เลือกกลยุทธ์ตามลักษณะ Order (Single-item / Multi-item / Bulk)

3. **Generate Pick List / สร้างรายการหยิบ**
   - รายการ Item/SKU พร้อมจำนวน
   - ระบุ Bin Location ที่ต้องไปหยิบ
   - จัดเรียงตาม Optimized Route (เดินน้อยที่สุด)
   - ส่ง Pick List ไปยัง Mobile Device ของ Picker

4. **Scan & Confirm / สแกนและยืนยัน**
   - สแกน Bin Barcode → ยืนยันตำแหน่ง
   - สแกน Item Barcode → ยืนยัน SKU
   - กรอกจำนวนที่หยิบ (หรือสแกนทีละชิ้น)
   - ระบบตรวจสอบ Match ทันที

5. **Exception Handling / จัดการข้อยกเว้น**
   - **Short Pick:** สินค้าไม่พอ → สร้าง Backorder หรือจัดสรรจาก Bin อื่น
   - **Wrong Item:** สินค้าผิด → แจ้งเตือน, ไม่ให้ดำเนินการต่อ
   - **Bin Empty:** Bin ว่าง → Trigger Replenishment
   - บันทึกทุก Exception สำหรับ Root Cause Analysis

---

### 4. Pack Flow / Flow การแพ็คสินค้า

```
┌─────────────────┐
│  Items Arrive   │
│  at Packing     │
│  Station        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Scan Order     │
│  / Tote ID      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Scan Each      │
│  Item           │
│  (Verify vs     │
│   Order)        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│All   │  │Mis-  │
│Match │  │match │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Resolve: Missing/Extra Item
   │
   ▼
┌─────────────────┐
│  Select Box     │
│  Size           │
│  (Auto-suggest  │
│   or Manual)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Pack Items     │
│  - Bubble Wrap  │
│  - Void Fill    │
│  - Fragile Mark │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Insert Packing │
│  Slip / Invoice │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Weight Check   │
│  (Expected vs   │
│   Actual)       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Recheck Contents
   │
   ▼
┌─────────────────┐
│  Print Shipping │
│  Label          │
│  - Address      │
│  - Tracking #   │
│  - Barcode      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply Label    │
│  + Seal Box     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Move to        │
│  Shipping       │
│  Staging Area   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Packing Station / สถานีแพ็คสินค้า**
   - สินค้าที่หยิบแล้วมาถึง Packing Station
   - สแกน Order ID หรือ Tote ID เพื่อดึงข้อมูล Order
   - แสดง Order Detail บนหน้าจอ

2. **Scan & Verify Items / สแกนและตรวจสอบสินค้า**
   - สแกนสินค้าทีละชิ้นเทียบกับ Order
   - ระบบตรวจสอบ SKU และจำนวน
   - หากไม่ตรง → แจ้ง Mismatch (สินค้าขาด/เกิน/ผิด)
   - ต้อง Resolve ก่อนดำเนินการต่อ

3. **Box Selection / เลือกกล่อง**
   - ระบบแนะนำขนาดกล่องตามขนาดและน้ำหนักสินค้า (Cartonization Algorithm)
   - ลดการใช้วัสดุบรรจุภัณฑ์เกินจำเป็น
   - รองรับกล่องพิเศษ (Fragile, Hazmat, Cold Pack)

4. **Weight Check / ตรวจสอบน้ำหนัก**
   - ชั่งน้ำหนักกล่อง (Actual Weight)
   - เทียบกับน้ำหนักที่คำนวณไว้ (Expected Weight)
   - หากเบี่ยงเบนเกิน Threshold → ต้องตรวจสอบสินค้าในกล่องอีกครั้ง
   - ป้องกัน Missing Item หรือ Wrong Item

5. **Label & Ship / พิมพ์ฉลากและส่ง**
   - พิมพ์ Shipping Label (ที่อยู่, Tracking Number, Barcode)
   - แปะฉลากและปิดผนึกกล่อง
   - ย้ายไปยัง Shipping Staging Area เรียงตาม Carrier/Route

---

### 5. Ship / Outbound Flow / Flow การจัดส่งสินค้า

```
┌─────────────────┐
│  Packed Orders  │
│  in Staging     │
│  Area           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Carrier        │
│  Selection      │
│  - Cost         │
│  - Speed        │
│  - Service      │
│    Level        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Manifest       │
│  - Package List │
│  - Total Weight │
│  - Total Pieces │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Carrier        │
│  Truck Arrives  │
│  at Dock        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Load Truck     │
│  - Scan Each    │
│    Package      │
│  - Verify vs    │
│    Manifest     │
│  - Load Order   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│All   │  │Discrep│
│Match │  │ancy  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Resolve Before Departure
   │
   ▼
┌─────────────────┐
│  Generate ASN   │
│  (Advance Ship  │
│   Notice)       │
│  - Tracking     │
│  - ETA          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Proof of       │
│  Shipment       │
│  (Driver Sign)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify         │
│  Customer       │
│  (Tracking #)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Order   │
│  Status:        │
│  SHIPPED        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Carrier Selection / เลือกผู้ขนส่ง**
   - ระบบแนะนำ Carrier ตาม Cost, Speed, Service Level
   - พิจารณา Carrier SLA (วันส่งตามสัญญา)
   - พิจารณา Zone Coverage (พื้นที่ให้บริการ)
   - รองรับ Multi-carrier Strategy

2. **Generate Manifest / สร้างใบขนส่ง**
   - รวมรายการ Package ที่จะส่งกับ Carrier เดียวกัน
   - ระบุจำนวนชิ้น, น้ำหนักรวม, ปริมาตร
   - พิมพ์ Manifest สำหรับ Carrier

3. **Load Truck / ขึ้นรถขนส่ง**
   - สแกนแต่ละ Package ก่อนขึ้นรถ
   - ตรวจสอบเทียบกับ Manifest
   - จัดเรียงตาม Route (Last-in-First-out สำหรับ Multi-stop)
   - บันทึก Discrepancy ถ้ามี

4. **ASN & Proof of Shipment / ใบแจ้งล่วงหน้าและหลักฐานส่ง**
   - สร้าง ASN (Advance Shipment Notice) ส่งให้ลูกค้า/ร้านค้า
   - คนขับรถเซ็นรับ (Digital Signature)
   - บันทึกเวลาออก (Departure Time)
   - ส่ง Tracking Number ให้ลูกค้าทันที

5. **Update Status / อัปเดตสถานะ**
   - อัปเดต Order Status เป็น SHIPPED
   - ส่ง Notification ให้ลูกค้า (Email/SMS/Push)
   - อัปเดต Inventory (Deduct from Available Stock)
   - Log Shipment สำหรับ Analytics

---

### 6. Cycle Count / Stock Take Flow / Flow การนับสต็อค

```
┌─────────────────┐
│  Generate       │
│  Count Task     │
│  - Schedule     │
│  - ABC Class    │
│  - Random       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Count   │
│  Method         │
└────────┬────────┘
         │
    ┌────┴──────┐
    │           │
    ▼           ▼
┌───────┐  ┌────────┐
│Zone   │  │Bin     │
│Count  │  │Count   │
│(Whole │  │(Specific│
│ Zone) │  │ Bins)  │
└───┬───┘  └───┬────┘
    │          │
    └────┬─────┘
         │
         ▼
┌─────────────────┐
│  Assign to      │
│  Counter        │
│  (Staff)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Scan Bin       │
│  Location       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Count Items    │
│  - Scan Each    │
│  - Manual Count │
│  - RFID Scan    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Record Count   │
│  (Actual vs     │
│   System Qty)   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Match │  │Variance  │
└──┬───┘  └────┬─────┘
   │           │
   │           ▼
   │   ┌──────────────┐
   │   │  Recount     │
   │   │  (2nd Count) │
   │   └──────┬───────┘
   │          │
   │     ┌────┴────┐
   │     │         │
   │     ▼         ▼
   │  ┌──────┐ ┌──────┐
   │  │Match │ │Still │
   │  │Now   │ │Diff  │
   │  └──┬───┘ └──┬───┘
   │     │        │
   │     │        ▼
   │     │  ┌──────────┐
   │     │  │Supervisor│
   │     │  │Approval  │
   │     │  │to Adjust │
   │     │  └────┬─────┘
   │     │       │
   └──┬──┘───────┘
      │
      ▼
┌─────────────────┐
│  Adjust         │
│  Inventory      │
│  + Log Reason   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Variance       │
│  Report         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Generate Count Task / สร้างงานนับสต็อค**
   - **Scheduled:** ตามกำหนดเวลา (รายวัน, รายสัปดาห์, รายเดือน)
   - **ABC Classification:** นับบ่อยตามมูลค่า (A=บ่อยมาก, B=ปานกลาง, C=น้อย)
   - **Random:** สุ่ม Bin สำหรับ Spot Check
   - **Triggered:** เมื่อพบ Discrepancy จาก Pick/Ship

2. **Count Method / วิธีนับ**
   - **Zone Count:** นับทั้ง Zone (ใช้เมื่อ Full Stock Take)
   - **Bin Count:** นับเฉพาะ Bin ที่ระบุ
   - **SKU Count:** นับเฉพาะ SKU ที่ต้องการ
   - RFID Scan สำหรับนับเร็ว (ถ้ามี RFID)

3. **Record & Compare / บันทึกและเปรียบเทียบ**
   - บันทึกจำนวนนับจริง (Actual Count)
   - เปรียบเทียบกับจำนวนในระบบ (System Qty)
   - Tolerance: ถ้าต่างไม่เกิน X% → ถือว่า Match
   - หากต่าง → Trigger Recount (นับรอบ 2)

4. **Variance Resolution / แก้ไข Variance**
   - Recount โดยพนักงานคนอื่น (Blind Count)
   - หากยังต่างอยู่ → ส่ง Supervisor อนุมัติการปรับ
   - บันทึกเหตุผลการปรับ (Damage, Theft, Miscount, System Error)

5. **Adjust & Report / ปรับและรายงาน**
   - ปรับ Inventory ตามจำนวนนับจริง
   - สร้าง Variance Report (รายละเอียด Bin, SKU, จำนวนที่ปรับ)
   - วิเคราะห์ Root Cause ของ Variance
   - คำนวณ Inventory Accuracy Rate

---

### 7. Cross-Dock Flow / Flow Cross-Dock

```
┌─────────────────┐
│  Inbound        │
│  Shipment       │
│  Received       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Identify as    │
│  Cross-Dock     │
│  (Pre-allocated │
│   to Outbound)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Unload at      │
│  Cross-Dock     │
│  Area           │
│  (No Storage)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Scan & Sort    │
│  - By Customer  │
│  - By Route     │
│  - By Store     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Stage for      │
│  Outbound       │
│  (Group by      │
│   Carrier/Route)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Load to        │
│  Outbound       │
│  Truck          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Ship           │
│  Same-Day       │
│  Turnaround     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update         │
│  Inventory      │
│  (Pass-through) │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Identify Cross-Dock / ระบุ Cross-Dock**
   - สินค้าที่มี Outbound Order รออยู่แล้ว → Mark เป็น Cross-Dock
   - ไม่ต้องเก็บเข้าชั้นวาง (Skip Put-Away)
   - ระบบระบุล่วงหน้าจาก PO/SO Matching

2. **Unload & Sort / ขนถ่ายและจัดแยก**
   - ขนถ่ายลง Cross-Dock Area (พื้นที่เฉพาะ)
   - สแกนสินค้าและจัดแยกตาม Destination (ลูกค้า, Route, สาขา)
   - ใช้ Conveyor Belt/Sortation System (ถ้ามี)

3. **Stage & Load / จัดเตรียมและขึ้นรถ**
   - จัดกลุ่มสินค้าตาม Carrier/Route
   - โหลดขึ้นรถ Outbound ทันที
   - ไม่มี Storage Time → Same-Day Turnaround

4. **Update Inventory / อัปเดตสต็อค**
   - บันทึก Pass-through Transaction (เข้า-ออกพร้อมกัน)
   - ไม่กระทบ Available Stock ในคลัง
   - บันทึก Lead Time สำหรับ KPI

---

### 8. Returns Processing Flow / Flow การรับคืนสินค้า

```
┌─────────────────┐
│  Return         │
│  Request        │
│  (RMA Number)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Receive        │
│  Return at      │
│  Dock           │
│  - Scan RMA     │
│  - Scan Items   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Inspect        │
│  Returned       │
│  Item           │
│  - Condition    │
│  - Completeness │
│  - Packaging    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Grade Item     │
│  Quality        │
└────────┬────────┘
         │
    ┌────┴──────┬──────────┬──────────┐
    │           │          │          │
    ▼           ▼          ▼          ▼
┌───────┐ ┌────────┐ ┌────────┐ ┌────────┐
│Grade A│ │Grade B │ │Grade C │ │Grade D │
│(New)  │ │(Like   │ │(Damaged│ │(Defect/│
│       │ │ New)   │ │ Minor) │ │ Scrap) │
└───┬───┘ └───┬────┘ └───┬────┘ └───┬────┘
    │         │          │          │
    ▼         ▼          ▼          ▼
┌───────┐ ┌────────┐ ┌────────┐ ┌────────┐
│Restock│ │Restock │ │Send to │ │Scrap / │
│as New │ │as Open │ │Repair  │ │Dispose │
│       │ │Box     │ │Center  │ │        │
└───┬───┘ └───┬────┘ └───┬────┘ └───┬────┘
    │         │          │          │
    └────┬────┘──────────┘──────────┘
         │
         ▼
┌─────────────────┐
│  Update         │
│  Inventory      │
│  (Add/Write-off)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Process        │
│  Refund /       │
│  Replacement    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Close RMA      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Receive Return / รับสินค้าคืน**
   - รับสินค้าที่มี RMA (Return Merchandise Authorization) Number
   - สแกน RMA และ Item Barcode
   - ตรวจสอบว่าสินค้าตรงกับ RMA
   - บันทึกเวลารับ

2. **Inspect / ตรวจสอบสภาพ**
   - ตรวจสอบสภาพภายนอก (Cosmetic Condition)
   - ตรวจสอบความครบถ้วน (Accessories, Manual, Packaging)
   - ทดสอบการทำงาน (Functional Test) สำหรับสินค้าอิเล็กทรอนิกส์
   - ถ่ายภาพเป็นหลักฐาน

3. **Grade Quality / ให้เกรดคุณภาพ**
   - **Grade A (New):** สภาพใหม่เอี่ยม → Restock ขายเป็นสินค้าใหม่
   - **Grade B (Like New):** ใกล้เคียงใหม่ → Restock เป็น Open Box
   - **Grade C (Damaged Minor):** เสียหายเล็กน้อย → ส่งซ่อม
   - **Grade D (Defective/Scrap):** เสียหายมาก/ใช้ไม่ได้ → ทำลาย

4. **Update Inventory / อัปเดตสต็อค**
   - Grade A/B → เพิ่ม Available Stock
   - Grade C → ย้ายไป Repair Zone
   - Grade D → Write-off จาก Inventory
   - บันทึก Return Rate สำหรับ Supplier KPI

5. **Process Refund/Replacement / ดำเนินการคืนเงิน/เปลี่ยน**
   - Trigger Refund หรือ Replacement ตาม RMA Policy
   - แจ้งลูกค้าเมื่อดำเนินการเสร็จ
   - ปิด RMA Case

---

### 9. Zone / Bin Management Flow / Flow การจัดการ Zone และ Bin

```
┌─────────────────┐
│  Define         │
│  Warehouse      │
│  Zones          │
│  - Bulk Storage │
│  - Pick Face    │
│  - Cold Storage │
│  - Hazmat       │
│  - Quarantine   │
│  - Cross-Dock   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define Bin     │
│  Types          │
│  - Rack         │
│  - Floor Pallet │
│  - Shelf        │
│  - Drawer       │
│  - Flow Rack    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Bin     │
│  Locations      │
│  - Aisle-Rack-  │
│    Level-Bin    │
│  - Barcode/RFID │
│  - Dimensions   │
│  - Max Weight   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Slotting       │
│  Optimization   │
│  - Velocity     │
│    (A/B/C)      │
│  - Affinity     │
│  - Ergonomics   │
│  - Weight       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign SKU     │
│  to Bin         │
│  (Primary Bin   │
│   + Overflow)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Replenishment  │
│  Rules          │
│  - Min/Max Qty  │
│  - Trigger      │
│    Level        │
│  - Auto-Replen  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Monitor &      │
│  Re-slot        │
│  (Periodic      │
│   Review)       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Define Zones / กำหนด Zone**
   - แบ่ง Zone ตามลักษณะการจัดเก็บ:
     - **Bulk Storage:** เก็บสินค้าจำนวนมาก (Pallet Racking)
     - **Pick Face:** พื้นที่หยิบสินค้า (ใกล้ Packing)
     - **Cold Storage:** สินค้าที่ต้องควบคุมอุณหภูมิ
     - **Hazmat:** สินค้าอันตราย (ต้องมีใบอนุญาต)
     - **Quarantine:** สินค้าที่รอตรวจสอบ
     - **Cross-Dock:** พื้นที่ผ่านเข้า-ออกไม่เก็บ

2. **Define Bin Types / กำหนดประเภท Bin**
   - **Rack:** ชั้นวางหลายระดับ
   - **Floor Pallet:** วางพาเลทบนพื้น
   - **Shelf:** ชั้นวางสินค้าขนาดเล็ก
   - **Flow Rack:** ชั้นวางแบบ Gravity Flow (FIFO)
   - กำหนด Dimensions และ Max Weight ต่อ Bin

3. **Slotting Optimization / จัดสรรตำแหน่งอย่างมีประสิทธิภาพ**
   - **Velocity-based:** สินค้าขายดี (Fast-moving) → วางใกล้ Packing
   - **Affinity-based:** สินค้าที่มักสั่งพร้อมกัน → วางใกล้กัน
   - **Ergonomics:** สินค้าหนัก → วางระดับเอว, สินค้าเบา → วางสูง/ต่ำ
   - **Weight-based:** สินค้าหนักที่สุด → ชั้นล่างสุด

4. **Replenishment Rules / กฎการเติมสินค้า**
   - กำหนด Min/Max Level สำหรับแต่ละ Pick Bin
   - เมื่อ Stock ต่ำกว่า Min → Trigger Auto-Replenishment จาก Bulk Zone
   - จัดลำดับ Replenishment ตาม Urgency (ใกล้ 0 = เร่งด่วน)
   - Replenishment Task ส่งไปยังพนักงานอัตโนมัติ

5. **Monitor & Re-slot / ตรวจสอบและปรับตำแหน่ง**
   - Review Slotting ทุก Sprint/Quarter
   - วิเคราะห์ Pick Frequency, Travel Distance, Congestion
   - ปรับตำแหน่ง SKU ที่มี Velocity เปลี่ยนไป
   - A/B Test Layout ใหม่เทียบประสิทธิภาพ

---

## 📝 Notes / หมายเหตุเพิ่มเติม

### RFID / Barcode / การใช้ RFID และ Barcode

- **Barcode (1D/2D):** ใช้สำหรับ Item-level Scanning (ต้นทุนต่ำ)
- **RFID:** ใช้สำหรับ Pallet/Case-level Tracking (อ่านได้หลายชิ้นพร้อมกัน)
- รองรับ **GS1 Standard** สำหรับ Barcode (EAN, UPC, GS1-128)
- RFID ช่วยลดเวลา Cycle Count ได้ 80%+
- ใช้ RFID Portal ที่ Dock Door สำหรับ Auto-tracking Inbound/Outbound

### Automation (AMR / Conveyor) / ระบบอัตโนมัติ

- **AMR (Autonomous Mobile Robot):** หุ่นยนต์ขนส่งสินค้าภายในคลัง
- **Conveyor System:** สายพานลำเลียงสินค้าจาก Pick → Pack → Ship
- **Sortation System:** ระบบคัดแยกสินค้าอัตโนมัติ
- **AS/RS (Automated Storage & Retrieval):** ระบบจัดเก็บ/ดึงสินค้าอัตโนมัติ
- **Pick-to-Light / Put-to-Light:** ไฟนำทางสำหรับหยิบ/วางสินค้า

### Performance / ประสิทธิภาพ

- **Orders per Hour (OPH):** จำนวน Order ที่ Process ได้ต่อชั่วโมง
- **Pick Accuracy:** ความถูกต้องในการหยิบ (เป้าหมาย > 99.9%)
- **Inventory Accuracy:** ความถูกต้องของสต็อค (เป้าหมาย > 99.5%)
- **On-time Shipment Rate:** อัตราส่งตรงเวลา
- **Dock-to-Stock Time:** เวลาตั้งแต่รับสินค้าจนเข้าชั้น
- **Order Cycle Time:** เวลาตั้งแต่รับ Order จนส่งออก

### Integration / การเชื่อมต่อ

- **ERP:** SAP, Oracle, Microsoft Dynamics สำหรับ Financial/Inventory Sync
- **TMS (Transport Management System):** จัดการขนส่ง, Carrier Rating, Route Optimization
- **OMS (Order Management System):** รับ Order, จัดลำดับ, จัดสรร Inventory
- **Marketplace:** Shopee, Lazada, Amazon สำหรับ Multi-channel Fulfillment
- **IoT Sensors:** อุณหภูมิ, ความชื้น, สั่นสะเทือน สำหรับ Cold Chain Monitoring
