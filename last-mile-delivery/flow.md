# Last-Mile Delivery System Flow / Flow ระบบจัดส่งไมล์สุดท้าย

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ Last-Mile Delivery ครอบคลุมกระบวนการสำคัญตั้งแต่การรับพัสดุ การจัดเส้นทาง การมอบหมายไรเดอร์ การดำเนินการจัดส่ง การยืนยันการจัดส่ง การจัดการจัดส่งไม่สำเร็จ การเก็บเงินปลายทาง และการวิเคราะห์ข้อมูล

---

## 🔄 Core Flows / Flow หลัก

### 1. Parcel Intake Flow / Flow การรับพัสดุเข้าระบบ

```
┌─────────────────┐
│  Parcel Arrives │
│  at Sort Center │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Scan Barcode   │
│  / QR Code      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Shipment Info  │
│  (Address, Size)│
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Hold & Investigate
   │
   ▼
┌─────────────────┐
│  Weigh &        │
│  Measure        │
│  Dimensions     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Zone           │
│  Classification │
│  (Area/District)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Sort to        │
│  Delivery Zone  │
│  Bin            │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Stage for      │
│  Route Planning │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Parcel Arrives at Sort Center / พัสดุถึงศูนย์คัดแยก**
   - รับพัสดุจาก Line Haul / Drop-off Point
   - บันทึกเวลารับเข้า
   - ตรวจสอบสภาพพัสดุภายนอก

2. **Scan Barcode/QR Code / สแกนบาร์โค้ด/QR**
   - สแกนเพื่อดึงข้อมูล Shipment
   - อัปเดตสถานะ = Arrived at Hub
   - ส่ง Tracking Update ให้ลูกค้า

3. **Validate Shipment Info / ตรวจสอบข้อมูลจัดส่ง**
   - ตรวจสอบที่อยู่ผู้รับ (Geocodable)
   - ตรวจสอบ Contact Number
   - ตรวจสอบ COD Amount (ถ้ามี)

4. **Weigh & Measure Dimensions / ชั่งน้ำหนักและวัดขนาด**
   - ชั่งน้ำหนักจริง
   - วัดขนาด (กว้าง × ยาว × สูง)
   - คำนวณ Volumetric Weight

5. **Zone Classification / จัดกลุ่มตามโซน**
   - จัดกลุ่มตามพื้นที่จัดส่ง
   - กำหนด Service Area
   - ระบุ Special Zone (เกาะ, พื้นที่ห่างไกล)

6. **Sort to Delivery Zone Bin / คัดแยกลงถัง**
   - คัดแยกลง Bin ตาม Zone
   - Automated Sorting (ถ้ามี Conveyor)
   - Manual Sorting (ถ้าเป็น Hub ขนาดเล็ก)

7. **Stage for Route Planning / เตรียมสำหรับวางแผนเส้นทาง**
   - รวบรวมพัสดุทั้งหมดใน Zone
   - พร้อมเข้าสู่ขั้นตอน Route Optimization

---

### 2. Route Optimization Flow / Flow การจัดเส้นทางที่เหมาะสม

```
┌─────────────────┐
│  Collect All    │
│  Delivery       │
│  Points         │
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
│  (Time Slots,   │
│  Capacity, COD) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Run Route      │
│  Optimization   │
│  Engine         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Optimized      │
│  Route Clusters │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Estimate       │
│  Delivery       │
│  Time per Stop  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Finalize &     │
│  Release Routes │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Collect All Delivery Points / รวบรวมจุดจัดส่งทั้งหมด**
   - รวบรวมพัสดุทั้งหมดที่ต้องส่งวันนี้
   - รวม Failed Delivery ที่ต้องส่งซ้ำ
   - รวม Return Pickup (ถ้ามี)

2. **Geocode Addresses / แปลงที่อยู่เป็นพิกัด**
   - แปลงที่อยู่เป็น Lat/Lng
   - แก้ไข Invalid Address
   - Map Matching

3. **Apply Constraints / กำหนดเงื่อนไข**
   - Time Slot Preferences (ช่วงเช้า/บ่าย)
   - Vehicle Capacity (น้ำหนัก/ปริมาตร)
   - COD Cash Limit ต่อ Rider
   - Priority Orders (Express/Same-day)

4. **Run Route Optimization Engine / รัน Engine จัดเส้นทาง**
   - ใช้ VRPTW (VRP with Time Windows)
   - คำนวณ Distance + Time + Traffic
   - Minimize Total Distance / Maximize Deliveries

5. **Generate Optimized Route Clusters / สร้างกลุ่มเส้นทาง**
   - แบ่ง Delivery Points เป็น Clusters
   - กำหนดจำนวน Stops ต่อ Route (15-30 จุด)
   - แสดง Route Map

6. **Estimate Delivery Time per Stop / ประมาณเวลาจัดส่งต่อจุด**
   - คำนวณ ETA แต่ละจุด
   - รวม Service Time (Parking, Walking, Handover)
   - รวม Traffic Pattern

7. **Finalize & Release Routes / สรุปและปล่อยเส้นทาง**
   - อนุมัติ Routes
   - ส่ง Routes ให้ Rider Assignment
   - อัปเดตลูกค้าด้วย ETA

---

### 3. Rider Assignment Flow / Flow การมอบหมายไรเดอร์

```
┌─────────────────┐
│  Routes Ready   │
│  for Assignment │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Rider    │
│  Availability   │
│  & Status       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Match Rider    │
│  to Route       │
│  (Auto/Manual)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Route     │
│  to Rider App   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Rider          │
│  Acceptance     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Accept│  │Reject│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Re-assign to Another Rider
   │
   ▼
┌─────────────────┐
│  Rider          │
│  Picks Up       │
│  Parcels        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Scan & Verify  │
│  Loaded Parcels │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Routes Ready for Assignment / เส้นทางพร้อมมอบหมาย**
   - รับ Optimized Routes
   - ตรวจสอบจำนวน Routes vs Riders ที่มี

2. **Check Rider Availability & Status / ตรวจสอบไรเดอร์ว่าง**
   - ตรวจสอบ Shift Schedule
   - ตรวจสอบ Current Location
   - ตรวจสอบ Vehicle Type (รถจักรยานยนต์/รถตู้)

3. **Match Rider to Route / จับคู่ไรเดอร์กับเส้นทาง**
   - Auto-assign ตาม Proximity
   - พิจารณา Rider Familiarity กับ Area
   - พิจารณา Vehicle Capacity vs Load
   - Manual Override โดย Dispatcher

4. **Send Route to Rider App / ส่งเส้นทางไปยัง App ไรเดอร์**
   - Push Notification ไปยัง App
   - แสดง Route Details, จำนวนพัสดุ, COD Amount
   - แสดง Estimated Earnings

5. **Rider Acceptance / ไรเดอร์ตอบรับ**
   - ไรเดอร์กด Accept/Reject
   - กำหนด Timeout (เช่น 2 นาที)
   - ถ้า Reject จะส่งให้ Rider ถัดไป

6. **Rider Picks Up Parcels / ไรเดอร์รับพัสดุ**
   - ไรเดอร์มาที่ Hub
   - รับพัสดุตาม Route
   - ตรวจสอบจำนวน

7. **Scan & Verify Loaded Parcels / สแกนและตรวจสอบ**
   - สแกน Barcode ทุกพัสดุ
   - ยืนยัน Count
   - อัปเดตสถานะ = Out for Delivery

---

### 4. Delivery Execution Flow / Flow การดำเนินการจัดส่ง

```
┌─────────────────┐
│  Navigate to    │
│  First Stop     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Arrive at      │
│  Delivery       │
│  Location       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Contact        │
│  Recipient      │
│  (Call/SMS)     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Available│ │Not   │
│         │ │Available│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Failed Delivery Flow
   │
   ▼
┌─────────────────┐
│  Verify         │
│  Recipient      │
│  Identity       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Handover       │
│  Parcel         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Collect COD    │
│  (if applicable)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Capture POD    │
│  (Photo/Sign)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Navigate to    │
│  Next Stop      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Navigate to First Stop / นำทางไปจุดแรก**
   - เปิด Navigation ใน App
   - แสดง Turn-by-turn Direction
   - อัปเดต ETA ให้ลูกค้า

2. **Arrive at Delivery Location / ถึงจุดจัดส่ง**
   - App ตรวจจับ Geofence Arrival
   - บันทึกเวลาถึง
   - อัปเดตสถานะ = Arrived

3. **Contact Recipient / ติดต่อผู้รับ**
   - โทรหาผู้รับ
   - ส่ง SMS/In-app Notification
   - รอ 5-10 นาที

4. **Verify Recipient Identity / ยืนยันตัวตนผู้รับ**
   - ขอดูบัตรประชาชน/ชื่อ
   - ตรวจสอบ OTP (ถ้ามี)
   - ยืนยันตัวตน

5. **Handover Parcel / ส่งมอบพัสดุ**
   - ส่งมอบพัสดุ
   - ให้ผู้รับตรวจสอบสภาพ
   - ยืนยันการรับ

6. **Collect COD / เก็บเงินปลายทาง** (ถ้ามี)
   - เก็บเงินสดตามจำนวน
   - รับชำระผ่าน QR/โอนเงิน
   - ออกใบเสร็จ

7. **Capture POD / เก็บหลักฐานการจัดส่ง**
   - ถ่ายรูปพัสดุกับผู้รับ
   - เก็บ e-Signature
   - บันทึก GPS Location ขณะส่ง

8. **Navigate to Next Stop / นำทางไปจุดถัดไป**
   - อัปเดตสถานะ = Delivered
   - นำทางไปจุดถัดไป

---

### 5. Proof of Delivery (POD) Flow / Flow หลักฐานการจัดส่ง

```
┌─────────────────┐
│  Delivery       │
│  Completed      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Capture Photo  │
│  Evidence       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Collect        │
│  e-Signature    │
│  / OTP Verify   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Record GPS     │
│  Coordinates    │
│  & Timestamp    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Upload POD     │
│  Data to Server │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify         │
│  Sender &       │
│  Recipient      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Archive POD    │
│  for Compliance │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Delivery Completed / จัดส่งเสร็จสิ้น**
   - Rider กด Complete Delivery ใน App
   - ระบบเริ่มเก็บ POD

2. **Capture Photo Evidence / ถ่ายรูปหลักฐาน**
   - ถ่ายรูปพัสดุกับผู้รับ
   - ถ่ายรูปจุดจัดส่ง (ถ้า Leave at Door)
   - Timestamp บนรูป

3. **Collect e-Signature / OTP Verify / เก็บลายเซ็น/OTP**
   - ให้ผู้รับเซ็นบนหน้าจอ
   - หรือยืนยันด้วย OTP
   - หรือยืนยันด้วย PIN Code

4. **Record GPS Coordinates & Timestamp / บันทึกพิกัดและเวลา**
   - บันทึก Lat/Lng ของจุดจัดส่ง
   - บันทึก Timestamp
   - ตรวจสอบว่าตรงกับ Delivery Address

5. **Upload POD Data to Server / อัปโหลดข้อมูล POD**
   - อัปโหลดรูป + Signature + Location
   - Sync ทันที (ถ้ามี Internet)
   - Queue สำหรับ Offline Mode

6. **Notify Sender & Recipient / แจ้งผู้ส่งและผู้รับ**
   - ส่ง Delivery Confirmation ให้ผู้รับ
   - ส่ง POD ให้ผู้ส่ง (Shipper)
   - อัปเดต Tracking Page

7. **Archive POD for Compliance / จัดเก็บ POD**
   - จัดเก็บ POD อย่างน้อย 1 ปี
   - ใช้สำหรับ Dispute Resolution
   - ใช้สำหรับ Insurance Claims

---

### 6. Failed Delivery Handling Flow / Flow การจัดการจัดส่งไม่สำเร็จ

```
┌─────────────────┐
│  Delivery       │
│  Attempt Failed │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Record         │
│  Failure Reason │
│  (No One Home,  │
│  Wrong Address) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Take Photo     │
│  Evidence       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify         │
│  Recipient      │
│  (SMS/App)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check          │
│  Attempt Count  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│< Max │  │= Max │
│Attempts│ │Attempts│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Return to Sender (RTS)
   │
   ▼
┌─────────────────┐
│  Schedule       │
│  Re-delivery    │
│  (Next Day /    │
│  Customer       │
│  Preferred)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add to         │
│  Next Day       │
│  Route Planning │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Delivery Attempt Failed / จัดส่งไม่สำเร็จ**
   - ไม่มีคนรับ
   - ที่อยู่ผิด/หาไม่เจอ
   - ผู้รับปฏิเสธ
   - ผู้รับไม่มีเงินสด (COD)

2. **Record Failure Reason / บันทึกสาเหตุ**
   - เลือก Reason Code ใน App
   - กรอก Notes เพิ่มเติม
   - บันทึก Timestamp

3. **Take Photo Evidence / ถ่ายรูปหลักฐาน**
   - ถ่ายรูปหน้าบ้าน/สถานที่
   - บันทึก GPS Location

4. **Notify Recipient / แจ้งผู้รับ**
   - ส่ง SMS/Push แจ้งจัดส่งไม่สำเร็จ
   - ให้ผู้รับเลือกวันส่งใหม่
   - ให้ผู้รับเปลี่ยนที่อยู่ (ถ้าจำเป็น)

5. **Check Attempt Count / ตรวจสอบจำนวนครั้ง**
   - ตรวจสอบว่าส่งไปแล้วกี่ครั้ง
   - Max Attempts = 3 ครั้ง (ตามนโยบาย)

6. **Schedule Re-delivery / นัดส่งใหม่**
   - กำหนดวันส่งใหม่
   - อัปเดตที่อยู่ (ถ้าเปลี่ยน)
   - ระบุ Time Preference

7. **Return to Sender / ส่งคืนผู้ส่ง** (ถ้าเกิน Max Attempts)
   - สร้าง Return Shipment
   - แจ้ง Shipper
   - ส่งคืน

---

### 7. COD Collection Flow / Flow การเก็บเงินปลายทาง

```
┌─────────────────┐
│  Identify COD   │
│  Order          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify COD     │
│  Amount         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Collect        │
│  Payment        │
│  (Cash/QR/      │
│  Transfer)      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Paid  │  │Cannot│
│      │  │Pay   │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Return Parcel / Reschedule
   │
   ▼
┌─────────────────┐
│  Record         │
│  Payment in App │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  End-of-Day     │
│  Cash           │
│  Reconciliation │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Remit to       │
│  Company        │
│  Account        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Settle to      │
│  Shipper        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Identify COD Order / ระบุคำสั่ง COD**
   - ระบบแจ้ง Rider ว่าเป็น COD
   - แสดงจำนวนเงินที่ต้องเก็บ

2. **Verify COD Amount / ตรวจสอบจำนวนเงิน**
   - ยืนยันจำนวนเงินกับผู้รับ
   - ตรวจสอบกับระบบ

3. **Collect Payment / เก็บเงิน**
   - เก็บเงินสด
   - รับ QR Payment / Mobile Transfer
   - ออกใบเสร็จ

4. **Record Payment in App / บันทึกการชำระเงินใน App**
   - บันทึก Payment Method
   - บันทึกจำนวนเงิน
   - ถ่ายรูปธนบัตร (ถ้าเป็นเงินสด)

5. **End-of-Day Cash Reconciliation / กระทบยอดเงินสดสิ้นวัน**
   - Rider นับเงินสดทั้งหมด
   - เปรียบเทียบกับ COD Total ในระบบ
   - บันทึก Discrepancy (ถ้ามี)

6. **Remit to Company Account / นำส่งเงินเข้าบัญชีบริษัท**
   - Rider นำส่งเงินสดที่ Hub
   - โอนเงินเข้าบัญชีบริษัท
   - ยืนยัน Remittance

7. **Settle to Shipper / โอนเงินให้ผู้ส่ง**
   - คำนวณ COD - Commission
   - โอนเงินให้ Shipper
   - ออก Settlement Report

---

### 8. Last-Mile Analytics Flow / Flow การวิเคราะห์ข้อมูลจัดส่งไมล์สุดท้าย

```
┌─────────────────┐
│  Collect        │
│  Delivery Data  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  KPIs           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Success Rate   │
│  Analysis       │
│  (First Attempt │
│  vs Retry)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Cost per       │
│  Delivery       │
│  Analysis       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  SLA            │
│  Compliance     │
│  Report         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Rider          │
│  Performance    │
│  Ranking        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Insights &     │
│  Recommendations│
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Collect Delivery Data / รวบรวมข้อมูลจัดส่ง**
   - ข้อมูลจาก Rider App
   - ข้อมูลจาก GPS Tracking
   - ข้อมูลจาก Customer Feedback

2. **Calculate KPIs / คำนวณ KPI**
   - First Attempt Delivery Rate (FADR)
   - On-time Delivery Rate
   - Average Delivery Time per Stop
   - Cost per Delivery

3. **Success Rate Analysis / วิเคราะห์อัตราสำเร็จ**
   - First Attempt vs Retry Rate
   - Failure Reasons Breakdown
   - Zone-wise Success Rate

4. **Cost per Delivery Analysis / วิเคราะห์ต้นทุนต่อการจัดส่ง**
   - Rider Cost (Salary + Incentive)
   - Fuel/Vehicle Cost
   - Failed Delivery Cost
   - COD Handling Cost

5. **SLA Compliance Report / รายงานการปฏิบัติตาม SLA**
   - Same-day Delivery Rate
   - Next-day Delivery Rate
   - Express Delivery SLA

6. **Rider Performance Ranking / จัดอันดับผลงานไรเดอร์**
   - Deliveries per Hour
   - Success Rate per Rider
   - Customer Rating per Rider
   - COD Collection Accuracy

7. **Generate Insights & Recommendations / สร้างข้อมูลเชิงลึกและคำแนะนำ**
   - ระบุ Bottleneck Areas
   - แนะนำ Route Improvement
   - แนะนำ Capacity Adjustment
   - Predict Demand per Zone

---

## 📝 Notes / หมายเหตุ

### Route Algorithm / อัลกอริทึมเส้นทาง

- ใช้ VRPTW (Vehicle Routing Problem with Time Windows)
- Clustering Algorithm: K-means, DBSCAN
- Optimization: OR-Tools, OptaPlanner, Custom Metaheuristics
- Real-time Re-routing เมื่อมี Failed Delivery

### Real-time Tracking / การติดตามแบบ Real-time

- Rider App ส่ง GPS ทุก 15-30 วินาที
- ลูกค้าเห็น Live Tracking บน Map
- Push ETA Updates ให้ลูกค้า
- Geofence-based Status Update (Arrived, Departed)

### Performance Optimization / การเพิ่มประสิทธิภาพ

- ลด Failed Delivery ด้วย Pre-delivery Notification
- Address Validation ก่อนจัดส่ง
- Dynamic Re-routing เมื่อมี Traffic/Incident
- Batch Optimization สำหรับ Multi-stop

### Integration Points / จุดเชื่อมต่อ

- **E-commerce Platforms**: Shopee, Lazada, Shopify
- **Merchant Systems**: Order Sync, Stock Update
- **Payment Gateways**: COD Settlement
- **Map APIs**: Google Maps, HERE, Mapbox

---

**Last Updated:** February 24, 2026
