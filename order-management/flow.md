# Order Management System (OMS) Flow / Flow ระบบจัดการคำสั่งซื้อ

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบจัดการคำสั่งซื้อ (Order Management System / OMS) ครอบคลุมกระบวนการสำคัญตั้งแต่การรับคำสั่งซื้อจากหลายช่องทาง การประมวลผล การจัดส่ง การติดตาม การคืนสินค้า การซิงค์ข้อมูลระหว่างช่องทาง การจัดการสินค้า Backorder/Pre-order และการแก้ไขคำสั่งซื้อ

> **หมายเหตุ:** ระบบ OMS ต้องรองรับ Omnichannel (หลายช่องทาง) โดยรักษาความถูกต้องของข้อมูลสินค้าคงคลัง (Inventory) แบบ Real-time ป้องกัน Overselling และรองรับการขยายตัวของธุรกิจ

---

## 🔄 Core Flows / Flow หลัก

### 1. Order Capture Flow / Flow การรับคำสั่งซื้อ

```
┌─────────────────────────────────────────────────┐
│            Order Sources / แหล่งคำสั่งซื้อ       │
└─────────────────────┬───────────────────────────┘
                      │
         ┌────────────┼────────────┐
         │            │            │
         ▼            ▼            ▼
   ┌──────────┐ ┌──────────┐ ┌──────────┐
   │  Web /   │ │  POS     │ │Marketplace│
   │  Mobile  │ │  (Store) │ │(Shopee,  │
   │  App     │ │          │ │Lazada)   │
   └────┬─────┘ └────┬─────┘ └────┬─────┘
        │             │            │
        └──────┬──────┘            │
               │       ┌──────────┘
               ▼       ▼
       ┌─────────────────┐
       │  API Gateway /  │
       │  Order Ingestion│
       │  Service        │
       └────────┬────────┘
                │
                ▼
       ┌─────────────────┐
       │  Normalize      │
       │  Order Data     │
       │  - Unified      │
       │    Format       │
       │  - Map SKU      │
       │  - Map Address  │
       └────────┬────────┘
                │
                ▼
       ┌─────────────────┐
       │  Validate Order │
       │  - Required     │
       │    Fields       │
       │  - Product      │
       │    Exists       │
       │  - Price Match  │
       │  - Address Valid│
       └────────┬────────┘
                │
           ┌────┴────┐
           │         │
           ▼         ▼
       ┌──────┐  ┌──────┐
       │Valid │  │Invalid│
       └──┬───┘  └──┬───┘
          │         │
          │         └──► Reject + Notify
          │              Source Channel
          ▼
       ┌─────────────────┐
       │  Create Order   │
       │  - Order ID     │
       │  - Status:      │
       │    "RECEIVED"   │
       │  - Timestamp    │
       └────────┬────────┘
                │
                ▼
       ┌─────────────────┐
       │  Publish Event  │
       │  "order.created"│
       │  (Message Queue)│
       └─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Receive Order from Channel / รับคำสั่งซื้อจากช่องทาง**
   - **Web/Mobile App:** ผ่าน REST API โดยตรง
   - **POS (Point of Sale):** จากร้านค้าหน้าร้าน ผ่าน POS Terminal
   - **Marketplace:** ผ่าน Webhook/API จาก Shopee, Lazada, JD Central ฯลฯ
   - แต่ละช่องทางมี Format ข้อมูลต่างกัน

2. **Normalize Order Data / ทำข้อมูลให้เป็นรูปแบบเดียว**
   - แปลง Order จากทุกช่องทางเป็น Unified Order Format
   - Map SKU ของแต่ละ Marketplace กับ Internal SKU
   - Map ที่อยู่จัดส่งให้เป็นรูปแบบมาตรฐาน
   - แปลงสกุลเงิน (ถ้ามี Cross-border)

3. **Validate Order / ตรวจสอบคำสั่งซื้อ**
   - ตรวจสอบ Required Fields ครบถ้วน
   - ตรวจสอบ Product/SKU มีอยู่ในระบบ
   - ตรวจสอบราคาตรงกับที่ตั้งไว้ (Price Integrity)
   - ตรวจสอบที่อยู่จัดส่งถูกต้อง (Address Validation)

4. **Create Order / สร้างคำสั่งซื้อ**
   - สร้าง Order ID (Unique, Sequential per Channel)
   - ตั้ง Status เป็น "RECEIVED"
   - บันทึกข้อมูลทั้งหมดลง Database

5. **Publish Event / ส่ง Event**
   - ส่ง "order.created" Event ผ่าน Message Queue (RabbitMQ/Kafka)
   - Consumer Services รับ Event ไปประมวลผลต่อ

---

### 2. Order Processing Flow / Flow การประมวลผลคำสั่งซื้อ

```
┌─────────────────┐
│  Order Received │
│  (from Queue)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Payment        │
│  Verification   │
│  - Paid?        │
│  - COD?         │
│  - Pending?     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Paid /│  │Payment   │
│COD   │  │Failed    │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Cancel Order
   │              + Notify Customer
   ▼
┌─────────────────┐
│  Inventory      │
│  Check          │
│  - In Stock?    │
│  - Reserve Stock│
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│In    │  │Out of    │
│Stock │  │Stock     │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Backorder Flow
   │              or Cancel + Refund
   ▼
┌─────────────────┐
│  Fraud Check    │
│  - Rule Engine  │
│  - ML Model     │
│  - Address Match│
│  - Velocity     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Flag  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Manual Review
   │              Queue
   ▼
┌─────────────────┐
│  Split Order    │
│  (if needed)    │
│  - Multi-       │
│    Warehouse    │
│  - Multi-       │
│    Supplier     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign         │
│  Warehouse      │
│  - Nearest to   │
│    Customer     │
│  - Stock        │
│    Available    │
│  - Shipping     │
│    Cost         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Status:        │
│  "PROCESSING"   │
│  ► Fulfillment  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Payment Verification / ตรวจสอบการชำระเงิน**
   - ตรวจสอบสถานะ Payment จาก Payment Gateway
   - **Paid:** ชำระเงินแล้ว → ดำเนินการต่อ
   - **COD (Cash on Delivery):** ชำระปลายทาง → ดำเนินการต่อ
   - **Failed:** การชำระเงินล้มเหลว → ยกเลิก + แจ้งลูกค้า

2. **Inventory Check / ตรวจสอบสินค้าคงคลัง**
   - ตรวจสอบ Available Stock (ไม่ใช่ Total Stock)
   - Reserve Stock ทันทีเมื่อมีสินค้า (Soft Lock)
   - ถ้าหมด → ส่งไป Backorder Flow หรือยกเลิก + คืนเงิน
   - ตรวจสอบหลาย Warehouse ถ้ามี

3. **Fraud Check / ตรวจจับการฉ้อโกง**
   - **Rule Engine:** ตรวจสอบตามกฎ (ที่อยู่ไม่ตรง, จำนวนมากผิดปกติ)
   - **ML Model:** Machine Learning ตรวจจับรูปแบบฉ้อโกง
   - **Velocity Check:** สั่งซื้อถี่ผิดปกติ
   - ถ้า Flag → ส่งให้ทีม Manual Review

4. **Split Order / แยกคำสั่งซื้อ**
   - แยกตามคลังสินค้า (สินค้าอยู่คนละ Warehouse)
   - แยกตาม Supplier (Dropship Items)
   - สร้าง Sub-Order ID สำหรับแต่ละส่วน

5. **Assign Warehouse / กำหนดคลังสินค้า**
   - เลือกคลังที่ใกล้ลูกค้าที่สุด (Proximity-based)
   - ตรวจสอบ Stock Available ในคลังนั้น
   - คำนวณ Shipping Cost
   - Fallback: ถ้าคลังใกล้ไม่มีของ → เลือกคลังถัดไป

---

### 3. Order Fulfillment Flow / Flow การจัดการคำสั่งซื้อ (คลังสินค้า)

```
┌─────────────────┐
│  Order Assigned │
│  to Warehouse   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Pick List      │
│  - Batch Pick   │
│  - Wave Pick    │
│  - Single Pick  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Pick Items     │
│  - Scan Barcode │
│  - Verify SKU   │
│  - Verify Qty   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│All   │  │Item Not  │
│Found │  │Found/    │
│      │  │Damaged   │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Report Issue
   │              + Reallocate
   ▼
┌─────────────────┐
│  Pack Items     │
│  - Select Box   │
│    Size         │
│  - Pack Items   │
│  - Add Invoice  │
│  - Add Insert   │
│    (if promo)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Shipping Label │
│  - Carrier      │
│    Selection    │
│  - Tracking No. │
│  - Barcode      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Quality Check  │
│  - Weight Check │
│  - Item Count   │
│  - Label Verify │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Re-pack
   │
   ▼
┌─────────────────┐
│  Ship           │
│  - Handoff to   │
│    Carrier      │
│  - Scan Out     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Status  │
│  "SHIPPED"      │
│  + Tracking No. │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify Customer│
│  - Shipped!     │
│  - Tracking URL │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Generate Pick List / สร้างรายการหยิบสินค้า**
   - **Batch Pick:** รวมหลายออเดอร์ที่มี SKU เดียวกัน
   - **Wave Pick:** จัดกลุ่มออเดอร์ตามโซนในคลัง
   - **Single Pick:** หยิบทีละออเดอร์ (สินค้าพิเศษ/ชิ้นใหญ่)
   - แสดง Location ในคลัง (Aisle-Shelf-Bin)

2. **Pick Items / หยิบสินค้า**
   - สแกน Barcode เพื่อยืนยัน SKU
   - ยืนยันจำนวนที่หยิบ
   - ถ้าไม่พบสินค้า / สินค้าเสียหาย → แจ้ง Issue + จัดสรรใหม่

3. **Pack Items / บรรจุสินค้า**
   - เลือกขนาดกล่องที่เหมาะสม (ลดค่าขนส่ง)
   - บรรจุสินค้า + วัสดุกันกระแทก
   - แนบใบกำกับภาษี / Invoice
   - แนบ Insert/Promo (ถ้ามี Campaign)

4. **Generate Shipping Label / สร้างใบปิดหน้าพัสดุ**
   - เลือก Carrier ที่เหมาะสม (ราคา, เวลา, พื้นที่)
   - สร้าง Tracking Number
   - พิมพ์ Shipping Label + Barcode

5. **Quality Check / ตรวจสอบคุณภาพ**
   - ตรวจน้ำหนัก (ตรงกับที่คำนวณไว้)
   - นับจำนวนสินค้า
   - ตรวจ Label ถูกต้อง
   - ถ้าไม่ผ่าน → บรรจุใหม่

6. **Ship / จัดส่ง**
   - ส่งมอบพัสดุให้ Carrier
   - สแกน Barcode ออก (Scan Out)
   - อัปเดต Status เป็น "SHIPPED"
   - แจ้ง Tracking URL ให้ลูกค้า

---

### 4. Order Tracking Flow / Flow การติดตามคำสั่งซื้อ

```
┌─────────────────┐
│  Order Shipped  │
│  (Tracking No.) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Carrier API    │
│  Integration    │
│  - Webhook      │
│  - Polling      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Status Updates │
│  from Carrier:  │
│                 │
│  ┌───────────┐  │
│  │ PICKED UP │  │
│  └─────┬─────┘  │
│        ▼        │
│  ┌───────────┐  │
│  │ IN TRANSIT│  │
│  └─────┬─────┘  │
│        ▼        │
│  ┌───────────┐  │
│  │ AT HUB    │  │
│  └─────┬─────┘  │
│        ▼        │
│  ┌───────────┐  │
│  │ OUT FOR   │  │
│  │ DELIVERY  │  │
│  └─────┬─────┘  │
│        ▼        │
│  ┌───────────┐  │
│  │ DELIVERED │  │
│  └───────────┘  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate ETA  │
│  - Distance     │
│  - Carrier SLA  │
│  - Current      │
│    Location     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify Customer│
│  at Each Status │
│  Change         │
│  - Push Notif.  │
│  - SMS          │
│  - Email        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Proof of       │
│  Delivery       │
│  - Photo        │
│  - Signature    │
│  - GPS Location │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Order Complete │
│  Status:        │
│  "DELIVERED"    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Carrier API Integration / เชื่อมต่อ API ขนส่ง**
   - **Webhook:** Carrier ส่ง Event มาเมื่อ Status เปลี่ยน (Preferred)
   - **Polling:** ระบบดึงข้อมูลจาก Carrier API ทุก 30 นาที (Fallback)
   - รองรับหลาย Carrier (Kerry, Flash, J&T, ไปรษณีย์ไทย ฯลฯ)

2. **Status Updates / อัปเดตสถานะ**
   - PICKED UP → IN TRANSIT → AT HUB → OUT FOR DELIVERY → DELIVERED
   - บันทึก Timestamp ทุก Status Change
   - Map Status ของแต่ละ Carrier ให้เป็นรูปแบบเดียว

3. **Calculate ETA / คำนวณเวลาถึง**
   - คำนวณจากระยะทาง + SLA ของ Carrier
   - อัปเดต ETA ตามตำแหน่งปัจจุบัน
   - แจ้งเตือนเมื่อ ETA เปลี่ยน

4. **Notify Customer / แจ้งเตือนลูกค้า**
   - ส่งการแจ้งเตือนทุกครั้งที่ Status เปลี่ยน
   - Push Notification + SMS + Email
   - แสดง Tracking Page (Real-time Map ถ้ารองรับ)

5. **Proof of Delivery / หลักฐานการจัดส่ง**
   - รูปภาพพัสดุหน้าบ้าน
   - ลายเซ็นผู้รับ (Digital Signature)
   - GPS Location ตอนจัดส่ง
   - บันทึกใน Order Record

---

### 5. Returns / RMA Flow / Flow การคืนสินค้า

```
┌─────────────────┐
│  Customer       │
│  Request Return │
│  - Reason       │
│  - Photos       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Return Policy  │
│  - Within       │
│    Return       │
│    Period?      │
│  - Eligible     │
│    Product?     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Eligible│ │Not   │
│       │  │Eligible│
└──┬────┘  └──┬───┘
   │          │
   │          └──► Reject + Explain
   │
   ▼
┌─────────────────┐
│  Create RMA     │
│  (Return Merch. │
│   Authorization)│
│  - RMA Number   │
│  - Return Label │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Customer Ships │
│  Item Back      │
│  (Return Label) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Receive at     │
│  Warehouse      │
│  - Scan RMA     │
│  - Verify Item  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Inspect Item   │
│  - Condition    │
│  - Match Reason │
│  - Photos       │
└────────┬────────┘
         │
    ┌────┴──────────┐
    │               │
    ▼               ▼
┌─────────┐  ┌──────────┐
│Approved │  │Rejected  │
│         │  │(Damaged  │
│         │  │by Cust.) │
└──┬──────┘  └──┬───────┘
   │            │
   │            └──► Ship Back
   │                 to Customer
   ▼
┌─────────────────┐
│  Process:       │
│  - Refund?      │
│  - Exchange?    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Refund│  │Exchange  │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Create New
   │              Order
   ▼
┌─────────────────┐
│  Process Refund │
│  - Original     │
│    Payment      │
│    Method       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Restock Item   │
│  (if sellable)  │
│  Update         │
│  Inventory      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify Customer│
│  "Refund/       │
│   Exchange      │
│   Complete"     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Request Return / ขอคืนสินค้า**
   - ลูกค้าเลือกเหตุผลการคืน (ชำรุด, ไม่ตรงตามรูป, เปลี่ยนใจ ฯลฯ)
   - แนบรูปถ่ายสินค้า (ถ้าชำรุด)
   - ระบุต้องการ Refund หรือ Exchange

2. **Validate Return Policy / ตรวจสอบนโยบายการคืน**
   - อยู่ในระยะเวลาที่อนุญาต (เช่น 7-30 วัน)
   - สินค้าอยู่ในหมวดที่คืนได้ (ไม่ใช่สินค้าส่วนบุคคล)
   - ถ้าไม่ผ่าน → แจ้งเหตุผลให้ลูกค้า

3. **Create RMA / สร้างใบอนุมัติคืนสินค้า**
   - สร้าง RMA Number (Return Merchandise Authorization)
   - สร้าง Return Shipping Label (Prepaid หรือ Customer-paid)
   - แจ้งลูกค้าพร้อมคำแนะนำการส่งคืน

4. **Inspect Item / ตรวจสอบสินค้าที่คืน**
   - ตรวจสภาพสินค้า
   - เปรียบเทียบกับเหตุผลที่ลูกค้าแจ้ง
   - ถ่ายรูปบันทึก
   - ถ้าลูกค้าทำเสียหายเอง → ปฏิเสธ + ส่งสินค้ากลับ

5. **Process Refund / Exchange / คืนเงินหรือแลกเปลี่ยน**
   - **Refund:** คืนเงินผ่านช่องทางเดิมที่ชำระ (3-14 วัน)
   - **Exchange:** สร้าง Order ใหม่สำหรับสินค้าทดแทน
   - อัปเดต Inventory (Restock ถ้าสินค้ายังขายได้)

---

### 6. Multi-Channel Sync Flow / Flow การซิงค์ข้อมูลข้ามช่องทาง

```
┌─────────────────────────────────────────────────┐
│           Central OMS Database                  │
└────────────────┬────────────────────────────────┘
                 │
    ┌────────────┼────────────┐
    │            │            │
    ▼            ▼            ▼
┌──────────┐┌──────────┐┌──────────┐
│  Web     ││  Shopee  ││  Lazada  │
│  Store   ││  Channel ││  Channel │
└────┬─────┘└────┬─────┘└────┬─────┘
     │           │           │
     └─────┬─────┘           │
           │     ┌───────────┘
           ▼     ▼
┌─────────────────────────────┐
│   Inventory Sync Service    │
│                             │
│  ┌────────────────────────┐ │
│  │ Available = Total      │ │
│  │  - Reserved            │ │
│  │  - Safety Stock        │ │
│  │  - Channel Allocated   │ │
│  └────────────────────────┘ │
│                             │
│  ► Sync to all channels    │
│    every 5 minutes or      │
│    on stock change event   │
└─────────────┬───────────────┘
              │
              ▼
┌─────────────────────────────┐
│     Order Sync Service      │
│                             │
│  - New Order ► Pull to OMS │
│  - Status Change ►         │
│    Push to Channel          │
│  - Cancellation ►          │
│    Sync Both Ways           │
└─────────────┬───────────────┘
              │
              ▼
┌─────────────────────────────┐
│     Price Sync Service      │
│                             │
│  - Base Price ► All Channel│
│  - Channel-specific        │
│    Pricing / Promo          │
│  - Real-time Update        │
└─────────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Inventory Sync / ซิงค์สินค้าคงคลัง**
   - คำนวณ Available Stock = Total Stock - Reserved - Safety Stock - Channel Allocated
   - ซิงค์ไปทุกช่องทางทุก 5 นาที หรือเมื่อ Stock เปลี่ยน
   - ป้องกัน Overselling ด้วย Safety Stock Buffer
   - รองรับ Channel-specific Allocation (จัดสรร Stock ต่อช่องทาง)

2. **Order Sync / ซิงค์คำสั่งซื้อ**
   - ดึงคำสั่งซื้อใหม่จากทุก Marketplace เข้า OMS
   - ส่งอัปเดต Status กลับไปที่ Marketplace
   - ซิงค์การยกเลิกทั้งสองทาง
   - จัดการ Conflict (เช่น สั่งซื้อพร้อมกันจาก 2 ช่องทาง)

3. **Price Sync / ซิงค์ราคา**
   - ราคาพื้นฐานจาก OMS → ทุกช่องทาง
   - รองรับราคาเฉพาะช่องทาง (Marketplace Commission)
   - อัปเดตราคา/โปรโมชันแบบ Real-time

---

### 7. Backorder / Pre-order Flow / Flow สินค้าสั่งจองล่วงหน้า

```
┌─────────────────┐
│  Customer       │
│  Orders Item    │
│  (Out of Stock) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Stock    │
│  Status         │
└────────┬────────┘
         │
    ┌────┴──────────┐
    │               │
    ▼               ▼
┌─────────┐  ┌──────────┐
│Pre-order│  │Backorder │
│(Not Yet │  │(Temp. Out│
│Released)│  │of Stock) │
└──┬──────┘  └──┬───────┘
   │            │
   ▼            ▼
┌─────────────────┐
│  Accept Order   │
│  Status:        │
│  "AWAITING      │
│   STOCK"        │
│  - Expected     │
│    Date         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify Customer│
│  - ETA          │
│  - Option to    │
│    Cancel       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create PO to   │
│  Supplier       │
│  (if needed)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Monitor        │
│  Supplier ETA   │
│  - Periodic     │
│    Check        │
│  - Supplier     │
│    Updates      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Stock Received │
│  at Warehouse   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auto-fulfill   │
│  Backorders     │
│  (FIFO Priority)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify Customer│
│  "Order is      │
│   Being         │
│   Prepared"     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Continue to    │
│  Fulfillment    │
│  Flow           │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Check Stock Status / ตรวจสอบสถานะสินค้า**
   - **Pre-order:** สินค้ายังไม่เปิดขาย (เช่น สินค้าใหม่, Limited Edition)
   - **Backorder:** สินค้าหมด Stock ชั่วคราว (กำลังเติม)

2. **Accept Order / รับคำสั่งซื้อ**
   - ตั้ง Status เป็น "AWAITING_STOCK"
   - แสดง Expected Date ให้ลูกค้า
   - เก็บเงินทันที (Pre-order) หรือเก็บเมื่อส่ง (Backorder)

3. **Create Purchase Order / สร้างใบสั่งซื้อ**
   - สร้าง PO ไปยัง Supplier อัตโนมัติ (ถ้าถึง Reorder Point)
   - ติดตาม ETA จาก Supplier

4. **Auto-fulfill / จัดส่งอัตโนมัติ**
   - เมื่อ Stock มาถึง → จัดสรรให้ Backorder ตามลำดับ FIFO
   - แจ้งลูกค้าว่ากำลังเตรียมจัดส่ง
   - ส่งต่อไปยัง Fulfillment Flow ปกติ

---

### 8. Order Modification Flow / Flow การแก้ไขคำสั่งซื้อ

```
┌─────────────────┐
│  Customer       │
│  Request        │
│  Modification   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Order    │
│  Status         │
└────────┬────────┘
         │
    ┌────┴──────────────┐
    │                   │
    ▼                   ▼
┌─────────┐      ┌──────────┐
│Before   │      │After     │
│Fulfill- │      │Fulfill-  │
│ment     │      │ment      │
│(Editable)│     │Started   │
└──┬──────┘      └──┬───────┘
   │                │
   │                └──► Cannot Modify
   │                     (Suggest Return
   │                      after Delivery)
   ▼
┌─────────────────┐
│  Modification   │
│  Type?          │
└────────┬────────┘
         │
    ┌────┼──────────┐
    │    │          │
    ▼    ▼          ▼
┌──────┐┌──────┐┌──────────┐
│Cancel││Edit  ││Change    │
│Order ││Qty   ││Address   │
└──┬───┘└──┬───┘└──┬───────┘
   │       │       │
   ▼       ▼       ▼
┌──────┐┌──────┐┌──────────┐
│Release││Re-   ││Update    │
│Stock  ││calc  ││Shipping  │
│      ││Price ││Info      │
└──┬───┘└──┬───┘└──┬───────┘
   │       │       │
   ▼       ▼       ▼
┌─────────────────┐
│  Process        │
│  Modification   │
│  - Update Order │
│  - Update       │
│    Inventory    │
│  - Adjust       │
│    Payment      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify Customer│
│  Confirmation   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Refund││  │Additional│
│Diff. ││  │Charge   │
└──────┘  └──────────┘
```

**ขั้นตอนการทำงาน:**

1. **Check Order Status / ตรวจสอบสถานะคำสั่งซื้อ**
   - แก้ไขได้เฉพาะก่อนเริ่ม Fulfillment (Status: RECEIVED, PROCESSING)
   - หลังเริ่ม Fulfillment → ไม่สามารถแก้ไข (แนะนำให้คืนสินค้าหลังรับ)

2. **Cancel Order / ยกเลิกคำสั่งซื้อ**
   - ปลดปล่อย Reserved Stock กลับสู่ Available
   - คืนเงินทั้งจำนวนผ่านช่องทางเดิม
   - อัปเดต Status เป็น "CANCELLED"
   - ซิงค์การยกเลิกไป Marketplace (ถ้าสั่งจาก Marketplace)

3. **Edit Quantity / แก้ไขจำนวน**
   - เพิ่มจำนวน: ตรวจสอบ Stock + คิดเงินเพิ่ม
   - ลดจำนวน: ปลดปล่อย Stock + คืนเงินส่วนต่าง
   - คำนวณราคาใหม่ (รวมค่าส่ง)

4. **Change Address / เปลี่ยนที่อยู่จัดส่ง**
   - Validate ที่อยู่ใหม่
   - คำนวณค่าส่งใหม่ (อาจเปลี่ยน Warehouse)
   - อัปเดต Shipping Information

---

## 📌 Notes / หมายเหตุสำคัญ

### Omnichannel / หลายช่องทาง

- รองรับ Web, Mobile App, POS, Marketplace (Shopee, Lazada, JD Central)
- Single Source of Truth: OMS เป็น Master Data
- Real-time Inventory Sync ป้องกัน Overselling
- Unified Customer View ข้ามช่องทาง

### Warehouse Integration / การเชื่อมต่อคลังสินค้า

- รองรับ Multi-Warehouse (หลายคลัง)
- WMS (Warehouse Management System) Integration
- Intelligent Routing: เลือกคลังที่ใกล้ลูกค้าที่สุด
- Cross-docking สำหรับ Dropship

### Dropship / การจัดส่งจากผู้ผลิตโดยตรง

- สั่งซื้อจาก Supplier โดยตรง (ไม่ผ่านคลังตัวเอง)
- Auto PO to Supplier เมื่อมีออเดอร์
- Tracking Integration กับ Supplier
- Margin Management (ราคาขาย - ราคาซื้อ)

### Performance / ประสิทธิภาพ

- **Order Processing:** < 500ms per order
- **Inventory Sync:** Near Real-time (< 5 minutes)
- **Peak Handling:** รองรับ 10,000 orders/minute (Flash Sale)
- **Database:** PostgreSQL + Redis Cache
- **Message Queue:** Kafka/RabbitMQ สำหรับ Event-driven Architecture

### Scalability / ความสามารถในการขยายตัว

- Microservice Architecture แยก Service ตาม Domain
- Horizontal Scaling ตาม Load
- Database Sharding by Region / Merchant
- CQRS Pattern: แยก Read/Write สำหรับ High-traffic
- Event Sourcing: บันทึกทุก Event เพื่อ Audit Trail
