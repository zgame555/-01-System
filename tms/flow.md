# Transportation Management System Flow / Flow ระบบจัดการการขนส่ง

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ Transportation Management System (TMS) ครอบคลุมกระบวนการสำคัญตั้งแต่การวางแผนจัดส่ง การเลือกผู้ขนส่ง การหาเส้นทางที่เหมาะสม การวางแผนบรรทุก การดำเนินการจัดส่ง การติดตาม การตรวจสอบค่าขนส่ง และการประเมินผู้ขนส่ง

---

## 🔄 Core Flows / Flow หลัก

### 1. Shipment Planning Flow / Flow การวางแผนจัดส่ง

```
┌─────────────────┐
│  Receive        │
│  Orders/        │
│  Shipment Reqs  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Shipment Data  │
│  (Weight/Dim)   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Return for Correction
   │
   ▼
┌─────────────────┐
│  Determine      │
│  Transportation │
│  Mode           │
│  (Road/Rail/    │
│  Sea/Air)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Consolidation  │
│  Opportunity    │
│  Analysis       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create         │
│  Shipment Plan  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Pickup &   │
│  Delivery       │
│  Windows        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Release to     │
│  Execution      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Receive Orders/Shipment Requests / รับคำสั่งซื้อ/คำขอจัดส่ง**
   - รับ Sales Order จาก ERP/OMS
   - รับ Purchase Order ที่ต้อง Inbound
   - รับ Transfer Order ระหว่าง Warehouse

2. **Validate Shipment Data / ตรวจสอบข้อมูลจัดส่ง**
   - ตรวจสอบ Weight, Dimensions, Volume
   - ตรวจสอบ Origin & Destination Address
   - ตรวจสอบ Special Handling Requirements (เช่น เย็น, อันตราย)

3. **Determine Transportation Mode / กำหนดรูปแบบการขนส่ง**
   - Road: ระยะสั้น-กลาง, ยืดหยุ่น
   - Rail: ปริมาณมาก, ระยะไกล
   - Sea: สินค้าจำนวนมาก, ระหว่างประเทศ
   - Air: สินค้าด่วน, มูลค่าสูง

4. **Consolidation Opportunity Analysis / วิเคราะห์โอกาสการรวมขนส่ง**
   - ค้นหา Orders ที่ไปทิศทางเดียวกัน
   - คำนวณ Savings จากการ Consolidate
   - เสนอ Consolidation Plan

5. **Create Shipment Plan / สร้างแผนจัดส่ง**
   - สร้าง Shipment Record
   - กำหนด Mode, Route, Carrier (tentative)
   - คำนวณ Estimated Cost

6. **Set Pickup & Delivery Windows / กำหนดช่วงเวลารับ-ส่ง**
   - กำหนด Pickup Window
   - กำหนด Delivery Window
   - คำนวณ Transit Time

7. **Release to Execution / ปล่อยไปยังขั้นตอนดำเนินการ**
   - อนุมัติ Shipment Plan
   - ส่งไปยัง Carrier Selection
   - อัปเดตสถานะ = Planned

---

### 2. Carrier Selection Flow / Flow การเลือกผู้ขนส่ง

```
┌─────────────────┐
│  Receive        │
│  Shipment       │
│  Requirements   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Carrier  │
│  Contracts &    │
│  Rate Cards     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Filter         │
│  Eligible       │
│  Carriers       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Rate Shopping  │
│  (Compare       │
│  Rates)         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Score Carriers │
│  (Cost + SLA +  │
│  Performance)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Best    │
│  Carrier        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Tender to      │
│  Carrier        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Accept│  │Reject│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Tender to Next Carrier
   │
   ▼
┌─────────────────┐
│  Confirm        │
│  Booking        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Receive Shipment Requirements / รับข้อกำหนดจัดส่ง**
   - รับ Shipment Details (Origin, Destination, Weight, Mode)
   - รับ Service Level Requirement (Express/Standard/Economy)
   - รับ Special Requirements (Temperature, Hazmat)

2. **Check Carrier Contracts & Rate Cards / ตรวจสอบสัญญาและอัตราค่าขนส่ง**
   - ตรวจสอบ Contract Rates
   - ตรวจสอบ Spot Rates
   - ตรวจสอบ Volume Commitments

3. **Filter Eligible Carriers / กรองผู้ขนส่งที่มีคุณสมบัติ**
   - กรองตาม Service Area Coverage
   - กรองตาม Equipment Type
   - กรองตาม Certification (Hazmat, Temperature)

4. **Rate Shopping / เปรียบเทียบราคา**
   - คำนวณ Rate จากแต่ละ Carrier
   - รวม Surcharges (Fuel, Accessorial)
   - แสดง Rate Comparison

5. **Score Carriers / ให้คะแนนผู้ขนส่ง**
   - Cost Score (40%)
   - On-time Performance (30%)
   - Damage Rate (15%)
   - Responsiveness (15%)

6. **Select Best Carrier / เลือกผู้ขนส่งที่ดีที่สุด**
   - เลือกตาม Composite Score
   - พิจารณา Business Rules (e.g., Preferred Carrier)
   - Manual Override (ถ้าจำเป็น)

7. **Tender to Carrier / ส่งข้อเสนอให้ผู้ขนส่ง**
   - ส่ง Tender ทาง EDI 204 / API
   - รอ Response (Accept/Reject)
   - กำหนด Timeout สำหรับ Response

8. **Confirm Booking / ยืนยันการจอง**
   - รับ Booking Confirmation
   - ได้รับ PRO Number / Tracking Number
   - อัปเดตสถานะ Shipment = Booked

---

### 3. Route Optimization Flow / Flow การหาเส้นทางที่เหมาะสม

```
┌─────────────────┐
│  Input          │
│  Pickup/        │
│  Delivery Points│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Geocode        │
│  Addresses      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply          │
│  Constraints    │
│  (Time Windows, │
│  Vehicle Cap)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Run            │
│  Optimization   │
│  Algorithm      │
│  (VRP Solver)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Optimized      │
│  Routes         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Planner        │
│  Review &       │
│  Adjustment     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Approve│ │Modify│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Re-optimize
   │
   ▼
┌─────────────────┐
│  Dispatch       │
│  Routes         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Input Pickup/Delivery Points / กรอกจุดรับ-ส่ง**
   - รวบรวมจุด Pickup ทั้งหมด
   - รวบรวมจุด Delivery ทั้งหมด
   - รวม Multi-stop Orders

2. **Geocode Addresses / แปลงที่อยู่เป็นพิกัด**
   - แปลงที่อยู่เป็น Latitude/Longitude
   - ตรวจสอบ Address Accuracy
   - คำนวณ Distance Matrix

3. **Apply Constraints / กำหนดเงื่อนไข**
   - Time Windows (รับ-ส่งภายในเวลาที่กำหนด)
   - Vehicle Capacity (น้ำหนัก, ปริมาตร)
   - Driver Hours of Service (HOS)
   - Road Restrictions

4. **Run Optimization Algorithm / รัน Algorithm การหาเส้นทาง**
   - ใช้ Vehicle Routing Problem (VRP) Solver
   - พิจารณา Distance, Time, Cost
   - ใช้ Metaheuristics (Genetic Algorithm, Simulated Annealing)

5. **Generate Optimized Routes / สร้างเส้นทางที่เหมาะสม**
   - แสดง Route Map
   - แสดง Estimated Time & Distance
   - แสดง Cost per Route

6. **Planner Review & Adjustment / ผู้วางแผนตรวจสอบและปรับ**
   - ตรวจสอบ Route Feasibility
   - ปรับ Stop Sequence (ถ้าจำเป็น)
   - ยืนยัน Route

7. **Dispatch Routes / จัดส่งเส้นทาง**
   - ส่ง Route ให้ Driver / Carrier
   - ส่ง Turn-by-turn Navigation
   - อัปเดตสถานะ = Dispatched

---

### 4. Load Planning Flow / Flow การวางแผนบรรทุก

```
┌─────────────────┐
│  Collect        │
│  Shipments for  │
│  Loading        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Vehicle/       │
│  Container      │
│  Selection      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Load           │
│  (Weight/Volume │
│  Utilization)   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Fits  │  │Over  │
│      │  │Capacity│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Split Shipment / Add Vehicle
   │
   ▼
┌─────────────────┐
│  Optimize Load  │
│  Arrangement    │
│  (3D Bin Packing│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Loading Plan   │
│  & Instructions │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign Dock    │
│  & Time Slot    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Execute        │
│  Loading        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Collect Shipments for Loading / รวบรวม Shipments สำหรับบรรทุก**
   - รวบรวม Shipments ที่ Ready to Ship
   - จัดกลุ่มตาม Destination / Route
   - ตรวจสอบ Compatibility (เช่น Food/Chemical แยกกัน)

2. **Vehicle/Container Selection / เลือกพาหนะ/ตู้คอนเทนเนอร์**
   - เลือก Vehicle Type ตาม Cargo Type
   - เลือก Container Size (20'/40'/HC)
   - พิจารณา Special Equipment (Reefer, Flatbed)

3. **Calculate Load / คำนวณการบรรทุก**
   - คำนวณ Weight Utilization (%)
   - คำนวณ Volume Utilization (%)
   - ตรวจสอบ Axle Weight Limits

4. **Optimize Load Arrangement / จัดเรียงการบรรทุกให้เหมาะสม**
   - ใช้ 3D Bin Packing Algorithm
   - พิจารณา LIFO (Last-in First-out) สำหรับ Multi-stop
   - พิจารณา Weight Distribution

5. **Generate Loading Plan & Instructions / สร้างแผนและคำแนะนำการโหลด**
   - สร้าง Visual Loading Diagram
   - สร้าง Loading Sequence
   - ระบุ Special Handling Instructions

6. **Assign Dock & Time Slot / กำหนดท่าเทียบและช่วงเวลา**
   - กำหนด Loading Dock
   - กำหนด Time Slot
   - แจ้ง Warehouse / Driver

7. **Execute Loading / ดำเนินการโหลด**
   - โหลดสินค้าตาม Plan
   - Scan/Verify Items
   - Seal Container/Truck

---

### 5. Shipment Execution Flow / Flow การดำเนินการจัดส่ง

```
┌─────────────────┐
│  Dispatch       │
│  Shipment       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Driver         │
│  Check-in       │
│  (App/Gate)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Document       │
│  Generation     │
│  (BOL/CMR/AWB)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Loading        │
│  Confirmation   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Departure      │
│  Scan           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  In-transit     │
│  Monitoring     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Arrival at     │
│  Destination    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Unloading &    │
│  Verification   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│OK    │  │Damage│
│      │  │/Short│
└──┬───┘  └──┬───┘
   │         │
   │         └──► File Claim
   │
   ▼
┌─────────────────┐
│  POD Capture    │
│  & Confirmation │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Dispatch Shipment / จัดส่ง Shipment**
   - ส่ง Dispatch Instruction ให้ Driver/Carrier
   - แจ้ง Estimated Pickup Time
   - ส่ง Route Information

2. **Driver Check-in / คนขับเช็คอิน**
   - เช็คอินผ่าน App หรือ Gate
   - ยืนยันตัวตนและพาหนะ
   - รับเอกสารจัดส่ง

3. **Document Generation / สร้างเอกสารจัดส่ง**
   - Bill of Lading (BOL)
   - Packing List
   - Commercial Invoice (ถ้าเป็น International)
   - Customs Documents (ถ้าจำเป็น)

4. **Loading Confirmation / ยืนยันการโหลด**
   - Scan สินค้าขึ้นรถ
   - ตรวจสอบ Quantity & Condition
   - Seal Truck/Container

5. **Departure Scan / สแกนออกจากต้นทาง**
   - บันทึกเวลาออก
   - อัปเดตสถานะ = In Transit
   - แจ้งเตือนผู้รับ

6. **In-transit Monitoring / ติดตามระหว่างทาง**
   - GPS Tracking Real-time
   - Temperature Monitoring (ถ้ามี)
   - ETA Updates

7. **Arrival at Destination / ถึงปลายทาง**
   - บันทึกเวลาถึง
   - เช็คอินที่ปลายทาง
   - รอ Unloading

8. **Unloading & Verification / ขนถ่ายและตรวจสอบ**
   - Scan สินค้าลง
   - ตรวจสอบ Quantity & Condition
   - เปรียบเทียบกับ BOL

9. **POD Capture & Confirmation / เก็บ POD และยืนยัน**
   - เซ็น POD (กระดาษ/ดิจิทัล)
   - ถ่ายรูปหลักฐาน
   - อัปโหลดเข้าระบบ

---

### 6. Track & Trace Flow / Flow การติดตามและตรวจสอบ

```
┌─────────────────┐
│  Shipment       │
│  Created        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign         │
│  Tracking       │
│  Number         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  GPS/IoT        │
│  Data           │
│  Collection     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Milestone      │
│  Events         │
│  Recording      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  ETA            │
│  Calculation    │
│  & Update       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Exception      │
│  Detection      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Normal│  │Delay/│
│      │  │Issue │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Alert Stakeholders
   │
   ▼
┌─────────────────┐
│  Customer       │
│  Notification   │
│  (Status Update)│
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Shipment Created / สร้าง Shipment**
   - บันทึก Shipment ในระบบ
   - Link กับ Order

2. **Assign Tracking Number / กำหนดหมายเลขติดตาม**
   - สร้าง Tracking ID
   - รับ PRO Number จาก Carrier
   - สร้าง Tracking URL สำหรับลูกค้า

3. **GPS/IoT Data Collection / รวบรวมข้อมูล GPS/IoT**
   - รับ GPS Position ทุก 1-5 นาที
   - รับ Temperature Data (Reefer)
   - รับ Door Open/Close Events

4. **Milestone Events Recording / บันทึกเหตุการณ์สำคัญ**
   - Picked Up, Departed, Arrived at Hub
   - Out for Delivery, Delivered
   - บันทึก Timestamp แต่ละ Milestone

5. **ETA Calculation & Update / คำนวณและอัปเดต ETA**
   - คำนวณ ETA จาก Current Position + Traffic
   - อัปเดต ETA เมื่อมีการเปลี่ยนแปลง
   - แจ้ง Late Delivery Alert

6. **Exception Detection / ตรวจจับข้อยกเว้น**
   - ตรวจจับ Route Deviation
   - ตรวจจับ Unexpected Stop
   - ตรวจจับ Temperature Excursion

7. **Customer Notification / แจ้งเตือนลูกค้า**
   - ส่ง SMS/Email เมื่อ Status เปลี่ยน
   - ส่ง ETA Update
   - ส่ง Delivery Confirmation

---

### 7. Freight Audit Flow / Flow การตรวจสอบค่าขนส่ง

```
┌─────────────────┐
│  Receive        │
│  Carrier        │
│  Invoice        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Extract        │
│  Invoice Data   │
│  (EDI 210/PDF)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Match Invoice  │
│  to Shipment    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Rate Audit     │
│  (Compare       │
│  Contract Rate) │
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
   │         └──► Dispute Resolution
   │
   ▼
┌─────────────────┐
│  Approve for    │
│  Payment        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  GL Coding &    │
│  Allocation     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Submit to      │
│  AP for Payment │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Receive Carrier Invoice / รับใบแจ้งหนี้จากผู้ขนส่ง**
   - รับทาง EDI 210
   - รับทาง Email/Portal (PDF)
   - รับทาง API

2. **Extract Invoice Data / ดึงข้อมูลใบแจ้งหนี้**
   - OCR สำหรับ PDF
   - Parse EDI 210
   - บันทึก Line Items, Surcharges

3. **Match Invoice to Shipment / จับคู่ใบแจ้งหนี้กับ Shipment**
   - จับคู่ตาม PRO Number / BOL Number
   - ตรวจสอบ Shipment Details
   - ตรวจสอบ Weight & Dimensions

4. **Rate Audit / ตรวจสอบอัตราค่าขนส่ง**
   - เปรียบเทียบ Invoice Rate กับ Contract Rate
   - ตรวจสอบ Surcharges (Fuel, Accessorial)
   - ตรวจสอบ Duplicate Invoice
   - คำนวณ Variance

5. **Dispute Resolution / การแก้ไขข้อพิพาท**
   - สร้าง Dispute Record
   - ส่ง Dispute ให้ Carrier
   - เจรจาแก้ไข
   - บันทึกผลลัพธ์

6. **Approve for Payment / อนุมัติการชำระเงิน**
   - อนุมัติ Invoice ที่ผ่านการตรวจสอบ
   - กำหนด Payment Due Date

7. **GL Coding & Allocation / การลงบัญชีและจัดสรร**
   - กำหนด GL Account
   - จัดสรรค่าใช้จ่ายตาม Cost Center / Customer
   - บันทึก Accrual

8. **Submit to AP for Payment / ส่งให้ AP ชำระเงิน**
   - ส่ง Approved Invoice ไปยัง Accounts Payable
   - ชำระเงินตาม Payment Terms
   - บันทึก Payment

---

### 8. Carrier Performance Flow / Flow การประเมินผลผู้ขนส่ง

```
┌─────────────────┐
│  Collect        │
│  Shipment Data  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  KPIs           │
│  (OTD, Damage,  │
│  Cost)          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Scorecard      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Benchmark      │
│  Against        │
│  Targets        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Above │  │Below │
│Target│  │Target│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Corrective Action Plan
   │
   ▼
┌─────────────────┐
│  Quarterly      │
│  Business       │
│  Review (QBR)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Carrier │
│  Rating &       │
│  Preferences    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Collect Shipment Data / รวบรวมข้อมูล Shipment**
   - รวบรวมข้อมูล Delivery Performance
   - รวบรวมข้อมูล Claims & Damages
   - รวบรวมข้อมูล Cost

2. **Calculate KPIs / คำนวณ KPI**
   - On-time Delivery Rate (%)
   - Damage/Loss Rate (%)
   - Cost per Kg/Mile
   - Tender Acceptance Rate (%)
   - Claims Resolution Time

3. **Generate Scorecard / สร้าง Scorecard**
   - สร้าง Scorecard รายเดือน/รายไตรมาส
   - แสดง Trend Analysis
   - แสดง Ranking เทียบกับ Carriers อื่น

4. **Benchmark Against Targets / เปรียบเทียบกับเป้าหมาย**
   - เปรียบเทียบ Actual vs Target
   - ระบุ Areas of Improvement
   - ระบุ Best Performers

5. **Corrective Action Plan / แผนแก้ไข**
   - กำหนดประเด็นที่ต้องปรับปรุง
   - กำหนด Action Items
   - กำหนด Timeline

6. **Quarterly Business Review / การทบทวนรายไตรมาส**
   - ประชุม QBR กับ Carrier
   - ทบทวน Performance
   - หารือ Improvement Plans
   - ต่ออายุ/ยกเลิก Contract

7. **Update Carrier Rating & Preferences / อัปเดตคะแนนและความชอบ**
   - อัปเดต Carrier Score ในระบบ
   - ปรับ Carrier Preference
   - อัปเดต Routing Guide

---

## 📝 Notes / หมายเหตุ

### GPS & Telematics / ระบบ GPS และเทเลเมติกส์

- ใช้ GPS Tracking สำหรับติดตาม Real-time
- ใช้ Telematics สำหรับ Vehicle Diagnostics
- ข้อมูล GPS ใช้คำนวณ ETA, Geofencing, Route Adherence
- ความถี่การส่งข้อมูล: ทุก 30 วินาที - 5 นาที (ตามการตั้งค่า)

### Route Algorithm / อัลกอริทึมเส้นทาง

- Vehicle Routing Problem (VRP) เป็น NP-hard Problem
- ใช้ Heuristics: Nearest Neighbor, Clarke-Wright Savings
- ใช้ Metaheuristics: Genetic Algorithm, Simulated Annealing, Ant Colony
- พิจารณา Real-time Traffic Data

### EDI Standards / มาตรฐาน EDI

- **EDI 204**: Motor Carrier Load Tender
- **EDI 214**: Shipment Status Message
- **EDI 210**: Motor Carrier Freight Invoice
- **EDI 990**: Response to Load Tender
- ใช้ AS2/SFTP สำหรับการส่ง EDI

### Integration Points / จุดเชื่อมต่อ

- **ERP/OMS**: รับ Orders, ส่ง Shipment Status
- **WMS**: รับ Ready-to-ship, ส่ง Carrier Info
- **Carrier Systems**: EDI/API สำหรับ Booking, Tracking, Invoice
- **GPS Providers**: Real-time Position Data
- **Map/Traffic APIs**: Google Maps, HERE, TomTom

---

**Last Updated:** February 24, 2026
