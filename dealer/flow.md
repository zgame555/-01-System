# Dealer Management System Flow / Flow ระบบจัดการตัวแทนจำหน่าย

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ Dealer Management ครอบคลุมกระบวนการตั้งแต่การจัดการ Inventory/Showroom, Lead Management, ทดลองขับ, การขาย/การเงิน, การส่งมอบ, นัดหมายบริการ, อะไหล่ และ CRM

---

## 🔄 Core Flows / Flow หลัก

### 1. Inventory & Showroom Flow / Flow การจัดการสินค้าคงคลังและโชว์รูม

```
┌─────────────────┐
│  Vehicle        │
│  Allocation     │
│  from OEM       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Receive &      │
│  PDI Check      │
│  (Pre-Delivery  │
│   Inspection)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Register in    │
│  DMS Inventory  │
│  (VIN/Model/    │
│   Color/Options)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign to      │
│  Showroom /     │
│  Stock Yard     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Showroom       │
│  Display        │
│  Management     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Aging Report   │
│  & Reorder      │
│  Planning       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Vehicle Allocation / การจัดสรรรถ**
   - รับการจัดสรรจาก OEM (Original Equipment Manufacturer)
   - ยืนยัน Order และ ETA
   - ติดตามสถานะการขนส่ง

2. **Receive & PDI / รับรถและตรวจสอบ**
   - ตรวจสอบสภาพรถเมื่อรับ (Pre-Delivery Inspection)
   - บันทึกความเสียหายจากการขนส่ง (ถ้ามี)
   - ตรวจสอบอุปกรณ์ครบถ้วน

3. **Register in Inventory / บันทึกในระบบ**
   - บันทึก VIN, Model, สี, Options
   - กำหนดราคาขาย
   - อัปโหลดรูปภาพ

4. **Assign Location / กำหนดตำแหน่ง**
   - จัดวางใน Showroom สำหรับรถโชว์
   - จัดเก็บใน Stock Yard สำหรับรถสต็อก
   - บันทึกตำแหน่งจอด

5. **Showroom Display / จัดแสดง**
   - จัดรถโชว์ตาม Campaign
   - หมุนเวียนรถโชว์
   - จัดป้ายราคาและโปรโมชั่น

6. **Aging & Reorder / วิเคราะห์และสั่งซื้อ**
   - รายงาน Aging (รถค้างสต็อกนาน)
   - วิเคราะห์ Demand Forecast
   - วางแผนสั่งซื้อรุ่นถัดไป

---

### 2. Lead Management Flow / Flow การจัดการ Lead

```
┌─────────────────┐
│  Lead Capture   │
│  (Walk-in/Web/  │
│   Call/Event)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Lead           │
│  Registration   │
│  & Dedup        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Lead Scoring   │
│  & Assignment   │
│  (to Sales Rep) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Initial        │
│  Contact        │
│  (Call/Email/   │
│   LINE)         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Need Analysis  │
│  & Consultation │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Follow-up      │
│  Pipeline       │
│  Management     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Lead Capture / รับ Lead**
   - Walk-in ที่โชว์รูม
   - เว็บไซต์/โซเชียลมีเดีย
   - โทรศัพท์, งานแสดงรถยนต์

2. **Registration & Dedup / ลงทะเบียนและตรวจซ้ำ**
   - บันทึกข้อมูลลูกค้า
   - ตรวจสอบ Lead ซ้ำในระบบ
   - กำหนดแหล่งที่มา (Source)

3. **Lead Scoring / ให้คะแนน Lead**
   - คำนวณ Score ตามพฤติกรรม
   - มอบหมายให้ Sales Consultant
   - กำหนด Response Time SLA

4. **Initial Contact / ติดต่อครั้งแรก**
   - โทรศัพท์, Email หรือ LINE
   - แนะนำตัวและถามความต้องการ
   - นัดหมายเข้าชมโชว์รูม

5. **Need Analysis / วิเคราะห์ความต้องการ**
   - สอบถามรุ่นและ Options ที่สนใจ
   - สอบถามงบประมาณ
   - แนะนำรุ่นที่เหมาะสม

6. **Follow-up Pipeline / ติดตาม**
   - จัดการ Pipeline ตาม Stage (Hot/Warm/Cold)
   - ตั้ง Reminder สำหรับ Follow-up
   - วิเคราะห์ Conversion Rate

---

### 3. Test Drive Flow / Flow การทดลองขับ

```
┌─────────────────┐
│  Test Drive     │
│  Request        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Vehicle  │
│  Availability   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Customer       │
│  Verification   │
│  (License/ID)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Waiver &       │
│  Agreement      │
│  Signing        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Test Drive     │
│  Execution      │
│  (Route/Time)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Post-Drive     │
│  Feedback &     │
│  Follow-up      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Request / ขอทดลองขับ**
   - ลูกค้าขอทดลองขับรุ่นที่สนใจ
   - จองผ่านเว็บหรือที่โชว์รูม
   - เลือกวันเวลา

2. **Check Availability / ตรวจสอบรถ**
   - ตรวจสอบรถทดลองขับพร้อม
   - ตรวจสอบตาราง (ไม่ซ้อนกับลูกค้าอื่น)
   - เตรียมรถ (น้ำมัน, ทำความสะอาด)

3. **Customer Verification / ยืนยันตัวตน**
   - ตรวจสอบใบขับขี่
   - ถ่ายสำเนาเอกสาร
   - ตรวจสอบอายุขั้นต่ำ

4. **Waiver Signing / ลงนามข้อตกลง**
   - ลงนามในข้อตกลงการทดลองขับ
   - ยอมรับเงื่อนไขประกัน
   - E-Signature สำหรับ Paperless

5. **Test Drive / ทดลองขับ**
   - เส้นทางที่กำหนด
   - Sales Consultant ร่วมทาง
   - บันทึกเวลาเริ่ม-สิ้นสุด

6. **Post-Drive Feedback / หลังทดลองขับ**
   - สอบถามความประทับใจ
   - เก็บ Feedback Score
   - วางแผน Follow-up (เสนอราคา)

---

### 4. Sales & Finance Flow / Flow การขายและการเงิน

```
┌─────────────────┐
│  Quotation      │
│  Generation     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Price          │
│  Negotiation    │
│  & Discount     │
│  Approval       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Finance        │
│  Application    │
│  (Cash/Loan/    │
│   Leasing)      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Appro-│  │Rejec-│
│ved   │  │ted   │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Alternative Finance
   ▼
┌─────────────────┐
│  Sales Order    │
│  & Contract     │
│  Signing        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Payment        │
│  Processing     │
│  (Deposit/Full) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Invoice &      │
│  Receipt        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Quotation / ใบเสนอราคา**
   - สร้างใบเสนอราคา (รุ่น, สี, Options, อุปกรณ์เสริม)
   - รวม Trade-in Value (ถ้ามี)
   - กำหนดระยะเวลาข้อเสนอ

2. **Negotiation / เจรจาราคา**
   - เจรจาส่วนลด
   - ขออนุมัติส่วนลดพิเศษ (ถ้าเกินอำนาจ)
   - รวมของแถม/โปรโมชั่น

3. **Finance Application / ขอสินเชื่อ**
   - เงินสด, สินเชื่อ หรือ Leasing
   - ส่งเอกสารไปยัง Finance Company
   - ตรวจสอบเครดิต

4. **Sales Order / สร้าง Order**
   - สร้าง Sales Order ในระบบ
   - ลูกค้าลงนามสัญญา
   - กำหนดวันส่งมอบ

5. **Payment / ชำระเงิน**
   - รับเงินมัดจำ
   - รับชำระเต็มจำนวน หรือ ชำระส่วนต่าง
   - ออกใบเสร็จ

6. **Invoice / ใบแจ้งหนี้**
   - สร้าง Invoice
   - ออกใบกำกับภาษี
   - ส่งเอกสารให้ลูกค้า

---

### 5. Vehicle Delivery Flow / Flow การส่งมอบรถ

```
┌─────────────────┐
│  Pre-Delivery   │
│  Preparation    │
│  (Clean/Check)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Document       │
│  Preparation    │
│  (Registration/ │
│   Insurance)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Customer       │
│  Walk-through   │
│  & Handover     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Accessory      │
│  Installation   │
│  (If ordered)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Final          │
│  Inspection     │
│  with Customer  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Key Handover   │
│  & Photo        │
│  Ceremony       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Pre-Delivery Prep / เตรียมรถก่อนส่งมอบ**
   - ล้างรถและขัดเคลือบ
   - ตรวจสอบสภาพทั้งหมด
   - เติมน้ำมันเชื้อเพลิง

2. **Document Preparation / เตรียมเอกสาร**
   - จดทะเบียนรถ
   - ทำประกันภัย
   - เตรียม พ.ร.บ.

3. **Customer Walk-through / อธิบายการใช้งาน**
   - อธิบายฟีเจอร์ของรถ
   - สาธิตระบบต่างๆ (Infotainment, Safety)
   - แนะนำตารางบำรุงรักษา

4. **Accessory Installation / ติดตั้งอุปกรณ์เสริม**
   - ติดตั้งอุปกรณ์เสริมที่สั่ง
   - ฟิล์มกรองแสง, กล้องบันทึก
   - ตรวจสอบหลังติดตั้ง

5. **Final Inspection / ตรวจสอบสุดท้าย**
   - ลูกค้าตรวจสอบสภาพรถ
   - ลงนามรับมอบ
   - บันทึกเลขไมล์

6. **Key Handover / มอบกุญแจ**
   - มอบกุญแจทุกชุด
   - ถ่ายรูปพิธีส่งมอบ
   - ส่ง Welcome Kit

---

### 6. Service Appointment Flow / Flow การนัดหมายบริการ

```
┌─────────────────┐
│  Service        │
│  Reminder       │
│  (Mileage/Time) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Appointment    │
│  Booking        │
│  (Online/Call)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Pre-Service    │
│  Preparation    │
│  (Parts/Bay)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Customer       │
│  Check-in       │
│  & Job Card     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Service        │
│  Execution      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Quality Check  │
│  & Delivery     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Reminder / แจ้งเตือน**
   - แจ้งเตือนตามระยะทางหรือเวลา
   - ส่ง SMS/LINE/Email
   - แสดงรายการบริการที่ต้องทำ

2. **Booking / จองคิว**
   - จองผ่าน App/Website/โทรศัพท์
   - เลือกวันเวลา
   - เลือกประเภทบริการ

3. **Pre-Service Prep / เตรียมการ**
   - จอง Service Bay
   - สั่งอะไหล่ล่วงหน้า
   - เตรียมเอกสาร Service History

4. **Check-in / รับรถเข้าบริการ**
   - ตรวจสอบสภาพรถเบื้องต้น
   - สร้าง Job Card
   - แจ้งราคาประมาณการ

5. **Service Execution / ดำเนินการ**
   - ดำเนินการตาม Job Card
   - แจ้งลูกค้าถ้าพบปัญหาเพิ่ม
   - บันทึกงานที่ทำ

6. **Quality Check & Delivery / ตรวจสอบและส่งมอบ**
   - ตรวจสอบคุณภาพงาน
   - ชำระเงิน
   - ส่งมอบรถพร้อม Service Report

---

### 7. Parts Management Flow / Flow การจัดการอะไหล่

```
┌─────────────────┐
│  Parts          │
│  Demand         │
│  Forecast       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Purchase       │
│  Order to       │
│  Supplier/OEM   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Receive &      │
│  Quality Check  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Warehouse      │
│  Storage &      │
│  Location       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Issue to       │
│  Service /      │
│  Counter Sale   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Inventory      │
│  Reconciliation │
│  & Reorder      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Demand Forecast / พยากรณ์ความต้องการ**
   - วิเคราะห์ข้อมูลการใช้ย้อนหลัง
   - พยากรณ์ตามฤดูกาลและแนวโน้ม
   - กำหนด Safety Stock Level

2. **Purchase Order / สั่งซื้อ**
   - สร้าง PO ไปยัง Supplier/OEM
   - ตรวจสอบ Lead Time
   - ติดตามสถานะ Order

3. **Receive & QC / รับของและตรวจสอบ**
   - ตรวจสอบ Part Number ตรง PO
   - ตรวจสอบคุณภาพ
   - บันทึกเข้าระบบ

4. **Warehouse Storage / จัดเก็บ**
   - จัดเก็บตาม Bin Location
   - จัดการ FIFO
   - ควบคุมอุณหภูมิ (สำหรับบางชิ้น)

5. **Issue / เบิกจ่าย**
   - เบิกให้ Service (ตาม Job Card)
   - ขายหน้าเคาน์เตอร์
   - บันทึกการเบิก

6. **Reconciliation / กระทบยอด**
   - นับสต็อกตามกำหนด
   - กระทบยอดกับระบบ
   - สั่งซื้อเมื่อถึง Reorder Point

---

### 8. Dealer CRM Flow / Flow CRM ตัวแทนจำหน่าย

```
┌─────────────────┐
│  Customer       │
│  Profile        │
│  Management     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Satisfaction   │
│  Survey         │
│  (CSI/SSI)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Loyalty        │
│  Program        │
│  Management     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Campaign       │
│  Management     │
│  (SMS/Email/    │
│   LINE)         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Referral       │
│  Program        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Retention &    │
│  Repurchase     │
│  Analysis       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Customer Profile / โปรไฟล์ลูกค้า**
   - จัดการข้อมูลลูกค้า 360°
   - ประวัติการซื้อและบริการ
   - ข้อมูลรถที่เป็นเจ้าของ

2. **Satisfaction Survey / สำรวจความพึงพอใจ**
   - CSI (Customer Satisfaction Index) หลังซื้อ
   - SSI (Service Satisfaction Index) หลังบริการ
   - วิเคราะห์คะแนนและ Feedback

3. **Loyalty Program / โปรแกรมสะสมแต้ม**
   - สะสมแต้มจากการซื้อและบริการ
   - แลกรางวัล/ส่วนลด
   - Tier Levels (Silver, Gold, Platinum)

4. **Campaign / แคมเปญ**
   - ส่งโปรโมชั่นตาม Segment
   - Birthday/Anniversary Campaigns
   - Seasonal Promotions

5. **Referral / แนะนำเพื่อน**
   - โปรแกรมแนะนำเพื่อน
   - ให้รางวัลผู้แนะนำ
   - ติดตาม Conversion

6. **Retention / การรักษาลูกค้า**
   - วิเคราะห์อัตราการกลับมาซื้อ
   - ระบุลูกค้าที่มีความเสี่ยง Churn
   - โปรโมชั่นเฉพาะสำหรับ Retention

---

## 📝 Notes / หมายเหตุ

- **OEM Integration:** เชื่อมต่อกับระบบ OEM สำหรับ Vehicle Allocation และ Warranty
- **Multi-branch:** รองรับหลายสาขาในระบบเดียว
- **Mobile App:** Sales Consultant ใช้ Tablet/Mobile สำหรับการนำเสนอ
- **Trade-in:** รวมระบบประเมินราคารถเก่า
- **Compliance:** ปฏิบัติตามกฎระเบียบ สคบ. และ ปปง. (KYC)
- **Analytics:** Dashboard แสดง Sales Performance, Inventory Aging, CSI Score
- **Warranty:** เชื่อมต่อระบบ Warranty Claim กับ OEM
