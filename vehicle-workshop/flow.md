# Vehicle Workshop System Flow / Flow ระบบศูนย์ซ่อมรถยนต์

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ Vehicle Workshop ครอบคลุมกระบวนการตั้งแต่การนัดหมาย การรับรถ การวินิจฉัย Job Card การเบิกอะไหล่ การซ่อม การตรวจสอบคุณภาพ และการออกใบแจ้งหนี้/ส่งมอบ

---

## 🔄 Core Flows / Flow หลัก

### 1. Appointment Flow / Flow การนัดหมาย

```
┌─────────────────┐
│  Customer       │
│  Contacts       │
│  (Call/App/     │
│   Walk-in)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Vehicle  │
│  History &      │
│  Service Record │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Schedule       │
│  Availability   │
│  (Bay/Tech/     │
│   Parts)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Confirm        │
│  Appointment    │
│  & Estimate     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send           │
│  Reminder       │
│  (1 Day Before) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Pre-order      │
│  Parts          │
│  (If Needed)    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Customer Contact / ลูกค้าติดต่อ**
   - รับการติดต่อผ่านโทรศัพท์, แอป, หรือ Walk-in
   - ระบุอาการ/ปัญหาเบื้องต้น
   - ระบุข้อมูลรถ (ทะเบียน, รุ่น)

2. **Check History / ตรวจสอบประวัติ**
   - ดู Service History ย้อนหลัง
   - ตรวจสอบ Recall/Campaign
   - ตรวจสอบ Warranty Status

3. **Schedule / จัดตาราง**
   - ตรวจสอบ Bay ว่าง
   - ตรวจสอบช่างที่เหมาะสม
   - ตรวจสอบอะไหล่พร้อม

4. **Confirm / ยืนยัน**
   - ยืนยัน Appointment
   - แจ้งราคาประมาณการ
   - แจ้งระยะเวลา

5. **Reminder / แจ้งเตือน**
   - ส่งการแจ้งเตือน 1 วันก่อน
   - แจ้งเอกสารที่ต้องนำมา
   - ยืนยันเวลา

6. **Pre-order Parts / สั่งอะไหล่ล่วงหน้า**
   - สั่งอะไหล่ที่คาดว่าจะใช้
   - ตรวจสอบ Stock
   - จัดเตรียมชุดเครื่องมือ

---

### 2. Vehicle Reception Flow / Flow การรับรถเข้า

```
┌─────────────────┐
│  Customer       │
│  Arrival        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Vehicle        │
│  Walk-around    │
│  Inspection     │
│  (Photo/Video)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Record         │
│  Customer       │
│  Complaint      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Mileage &      │
│  Fuel Level     │
│  Recording      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Estimate &     │
│  Authorization  │
│  (Customer      │
│   Signature)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign Bay     │
│  & Technician   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Customer Arrival / ลูกค้ามาถึง**
   - ต้อนรับลูกค้า
   - ยืนยัน Appointment
   - ออก Reception Tag

2. **Walk-around Inspection / ตรวจสอบรอบคัน**
   - ตรวจสอบสภาพภายนอกรอบคัน
   - ถ่ายรูป/วิดีโอบันทึกสภาพ
   - บันทึกรอยขีดข่วน, บุบ ที่มีอยู่

3. **Record Complaint / บันทึกอาการ**
   - บันทึกอาการที่ลูกค้าแจ้ง
   - บันทึกรายละเอียดเพิ่มเติม
   - Technician Note เบื้องต้น

4. **Mileage & Fuel / บันทึกเลขไมล์**
   - บันทึกเลขไมล์ปัจจุบัน
   - บันทึกระดับน้ำมัน
   - บันทึกทรัพย์สินในรถ

5. **Estimate & Authorization / ประมาณการและอนุมัติ**
   - แจ้งราคาประมาณการ
   - ลูกค้าลงนามอนุมัติ
   - ให้หมายเลขติดต่อ

6. **Assign / มอบหมาย**
   - กำหนด Service Bay
   - มอบหมาย Technician
   - บันทึกเวลาเริ่มงาน

---

### 3. Diagnosis Flow / Flow การวินิจฉัย

```
┌─────────────────┐
│  Visual         │
│  Inspection     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  OBD-II /       │
│  Diagnostic     │
│  Scan           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Read Fault     │
│  Codes          │
│  (DTC)          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Component      │
│  Testing        │
│  (Electrical/   │
│   Mechanical)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Root Cause     │
│  Determination  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Repair Plan    │
│  & Updated      │
│  Estimate       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Visual Inspection / ตรวจสอบด้วยสายตา**
   - ตรวจสอบภายนอก/ภายใน
   - ตรวจสอบใต้ท้องรถ
   - ตรวจสอบห้องเครื่อง

2. **Diagnostic Scan / สแกนวินิจฉัย**
   - เสียบ OBD-II Scanner
   - อ่าน ECU Data
   - ตรวจสอบ Live Data

3. **Fault Codes / อ่านรหัสข้อผิดพลาด**
   - อ่าน DTC (Diagnostic Trouble Codes)
   - วิเคราะห์ความหมาย
   - ตรวจสอบ Technical Service Bulletins

4. **Component Testing / ทดสอบชิ้นส่วน**
   - ทดสอบระบบไฟฟ้า (Voltage, Current)
   - ทดสอบ Compression, Leak
   - ทดสอบ Road Test (ถ้าจำเป็น)

5. **Root Cause / ระบุสาเหตุ**
   - สรุปสาเหตุของปัญหา
   - บันทึกรายละเอียดทางเทคนิค
   - ถ่ายรูปชิ้นส่วนที่เสียหาย

6. **Repair Plan / แผนซ่อม**
   - กำหนดรายการซ่อม
   - อัปเดตราคาประมาณการ
   - ขออนุมัติลูกค้า (ถ้าราคาเกิน)

---

### 4. Job Card Flow / Flow ใบสั่งงาน

```
┌─────────────────┐
│  Create         │
│  Job Card       │
│  (Auto from     │
│   Reception)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add Repair     │
│  Items          │
│  (Labor/Parts)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Priority &     │
│  Time           │
│  Assignment     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Technician     │
│  Clock-in       │
│  per Task       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Status         │
│  Updates        │
│  (In Progress/  │
│   Waiting/Done) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Job Card       │
│  Completion     │
│  & Sign-off     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Job Card / สร้างใบสั่งงาน**
   - สร้างอัตโนมัติจาก Reception
   - บันทึกข้อมูลรถและลูกค้า
   - กำหนด Job Number

2. **Add Repair Items / เพิ่มรายการซ่อม**
   - ระบุ Labor Operations
   - ระบุอะไหล่ที่ต้องใช้
   - คำนวณ Flat Rate Hours

3. **Priority & Time / จัดลำดับ**
   - กำหนด Priority (Emergency/Normal/Low)
   - ประมาณเวลาเสร็จ
   - จัดลำดับงานให้ช่าง

4. **Technician Clock-in / บันทึกเวลาช่าง**
   - ช่างเริ่มงาน Clock-in
   - บันทึกเวลาต่อ Task
   - คำนวณ Productivity

5. **Status Updates / อัปเดตสถานะ**
   - In Progress: กำลังดำเนินการ
   - Waiting Parts: รออะไหล่
   - Waiting Approval: รอลูกค้าอนุมัติ
   - Completed: เสร็จสิ้น

6. **Completion / เสร็จสิ้น**
   - ช่างลงนามเสร็จงาน
   - Foreman ตรวจสอบ
   - ปิด Job Card

---

### 5. Parts Request Flow / Flow การเบิกอะไหล่

```
┌─────────────────┐
│  Technician     │
│  Parts Request  │
│  (from Job Card)│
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
│In    │  │Out of│
│Stock │  │Stock │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Emergency Order
   ▼
┌─────────────────┐
│  Parts Issue    │
│  & Picking      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Link to        │
│  Job Card       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Return         │
│  Unused Parts   │
│  (If Any)       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Parts Request / ขอเบิกอะไหล่**
   - ช่างสร้าง Request จาก Job Card
   - ระบุ Part Number และจำนวน
   - ส่งไปยังแผนกอะไหล่

2. **Check Stock / ตรวจสอบสต็อก**
   - ตรวจสอบอะไหล่มีในคลัง
   - ตรวจสอบ Alternative Parts
   - แจ้ง ETA ถ้าต้องสั่ง

3. **Emergency Order / สั่งเร่งด่วน**
   - สั่งอะไหล่เร่งด่วน
   - ติดตามสถานะการส่ง
   - แจ้งลูกค้าเวลาเพิ่มเติม

4. **Parts Issue / เบิกจ่าย**
   - หยิบอะไหล่ตาม Request
   - ตรวจสอบ Part Number
   - บันทึกการเบิก

5. **Link to Job Card / เชื่อมกับใบสั่งงาน**
   - เชื่อมค่าอะไหล่กับ Job Card
   - อัปเดตราคา
   - บันทึก Serial Number (ถ้ามี)

6. **Return / คืนอะไหล่**
   - คืนอะไหล่ที่ไม่ได้ใช้
   - อัปเดตสต็อก
   - ปรับราคาใน Job Card

---

### 6. Repair Execution Flow / Flow การซ่อม

```
┌─────────────────┐
│  Review Job     │
│  Card &         │
│  Technical Info │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Prepare Tools  │
│  & Parts        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Execute        │
│  Repair Work    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Document       │
│  Work Done      │
│  (Photos/Notes) │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Fixed │  │Addi- │
│      │  │tional│
│      │  │Found │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Notify Customer
   ▼
┌─────────────────┐
│  Update Job     │
│  Card Status    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Review / ตรวจสอบข้อมูล**
   - อ่าน Job Card และ Diagnosis
   - ตรวจสอบ Technical Bulletin
   - ดู Repair Manual

2. **Prepare / เตรียมอุปกรณ์**
   - เตรียมเครื่องมือ
   - ตรวจสอบอะไหล่ครบ
   - เตรียมพื้นที่ทำงาน

3. **Execute Repair / ดำเนินการซ่อม**
   - ดำเนินการตามขั้นตอน
   - ปฏิบัติตาม Safety Procedures
   - ใช้ Torque Spec ที่ถูกต้อง

4. **Document / บันทึก**
   - ถ่ายรูปก่อน/หลังซ่อม
   - บันทึก Notes ทางเทคนิค
   - บันทึกชิ้นส่วนเก่าที่เปลี่ยน

5. **Additional Issues / ปัญหาเพิ่มเติม**
   - แจ้งลูกค้าถ้าพบปัญหาเพิ่ม
   - ขออนุมัติงานเพิ่มเติม
   - อัปเดต Job Card

6. **Update Status / อัปเดตสถานะ**
   - เปลี่ยนสถานะเป็น Completed
   - บันทึกเวลาจริงที่ใช้
   - ส่งต่อให้ QC

---

### 7. Quality Check Flow / Flow การตรวจสอบคุณภาพ

```
┌─────────────────┐
│  Foreman /      │
│  QC Inspector   │
│  Review         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify Repair  │
│  Completeness   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Test Drive /   │
│  Function Test  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Rework
   ▼
┌─────────────────┐
│  Final          │
│  Cleanliness    │
│  Check          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  QC Sign-off    │
│  & Ready for    │
│  Delivery       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **QC Review / ตรวจสอบ**
   - Foreman ตรวจสอบงาน
   - ตรวจสอบตาม Checklist
   - ตรวจสอบ Torque Marks

2. **Verify Completeness / ตรวจสอบครบถ้วน**
   - ตรวจสอบว่าทำงานครบทุกรายการ
   - ตรวจสอบไม่มีชิ้นส่วนเหลือ
   - ตรวจสอบ Fluid Levels

3. **Test Drive / ทดสอบขับ**
   - ทดสอบขับ (ถ้าเกี่ยวกับ Drivability)
   - ทดสอบ Function (เช่น A/C, Brake)
   - ตรวจสอบไม่มี Warning Lights

4. **Cleanliness / ความสะอาด**
   - ตรวจสอบไม่มีคราบน้ำมัน
   - ตรวจสอบ Interior สะอาด
   - ล้างรถ (ถ้ารวมในบริการ)

5. **QC Sign-off / ลงนาม QC**
   - QC Inspector ลงนาม
   - บันทึก QC Result
   - พร้อมส่งมอบลูกค้า

---

### 8. Invoice & Delivery Flow / Flow การออกใบแจ้งหนี้และส่งมอบ

```
┌─────────────────┐
│  Generate       │
│  Invoice        │
│  (Labor+Parts+  │
│   Supplies)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply          │
│  Discounts /    │
│  Warranty       │
│  Coverage       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Customer       │
│  Explanation    │
│  of Work Done   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Payment        │
│  Processing     │
│  (Cash/Card/    │
│   Transfer)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Vehicle        │
│  Return &       │
│  Walk-around    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Post-Service   │
│  Follow-up      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Generate Invoice / สร้างใบแจ้งหนี้**
   - รวมค่าแรง + ค่าอะไหล่ + ค่าวัสดุสิ้นเปลือง
   - คำนวณภาษี
   - สร้างรายละเอียดใบแจ้งหนี้

2. **Apply Discounts / ใช้ส่วนลด**
   - หักส่วนลดสมาชิก
   - หัก Warranty Coverage
   - หัก Goodwill (ถ้ามี)

3. **Explain Work / อธิบายงาน**
   - อธิบายงานที่ทำให้ลูกค้า
   - แสดงชิ้นส่วนเก่าที่เปลี่ยน
   - แนะนำการดูแลรักษา

4. **Payment / ชำระเงิน**
   - รับชำระเงินสด, บัตรเครดิต, โอน
   - ออกใบเสร็จ/ใบกำกับภาษี
   - รองรับ Installment (ถ้ามี)

5. **Vehicle Return / คืนรถ**
   - ตรวจสอบรอบคันกับลูกค้า
   - ลูกค้าลงนามรับรถ
   - มอบกุญแจ

6. **Follow-up / ติดตาม**
   - โทรสอบถามหลังซ่อม (3-7 วัน)
   - เก็บ Feedback
   - นัด Service ครั้งถัดไป

---

## 📝 Notes / หมายเหตุ

- **Flat Rate vs Actual Time:** ใช้ Flat Rate สำหรับการเสนอราคา แต่ติดตาม Actual Time สำหรับ Productivity
- **Warranty Claims:** Warranty Job ต้องบันทึกตาม OEM Requirements สำหรับ Claim
- **Bay Utilization:** ติดตาม Bay Utilization Rate เพื่อ Optimize Capacity
- **Technician Skill Matrix:** มอบหมายงานตาม Skill Level ของช่าง
- **Customer Communication:** แจ้งลูกค้าทุกครั้งที่มีการเปลี่ยนแปลง
- **Safety:** ปฏิบัติตามมาตรฐานความปลอดภัยในการซ่อม
- **Digital Inspection:** ใช้ Digital Vehicle Inspection พร้อมรูปภาพส่งให้ลูกค้า
