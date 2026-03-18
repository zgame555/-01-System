# Number Portability System Flow / Flow ระบบย้ายค่ายเบอร์เดิม

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบย้ายค่ายเบอร์เดิม (Number Portability) ครอบคลุมกระบวนการสำคัญต่างๆ ตั้งแต่การรับคำขอย้าย, การตรวจสอบความถูกต้อง, การแจ้ง Donor/Recipient, การดำเนินการย้าย, การอัปเดต Routing และการยืนยันเสร็จสิ้น

---

## 🔄 Core Flows / Flow หลัก

### 1. Port Request Flow / Flow การรับคำขอย้ายค่าย

```
┌─────────────────┐
│  Customer        │
│  Submits Port    │
│  Request         │
│  (App/Shop/Web)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Capture         │
│  Customer Info   │
│  (KYC/MSISDN/   │
│   Desired Plan)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify          │
│  Customer        │
│  Identity        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Reject & Notify
   │
   ▼
┌─────────────────┐
│  Generate Port   │
│  Request ID      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Submit to       │
│  Clearinghouse   │
│  (NPCH)          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Track Request   │
│  Status          │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Customer Submits Request / ลูกค้าส่งคำขอ**
   - ลูกค้าติดต่อ Recipient operator (ค่ายใหม่)
   - ช่องทาง: App, Shop, Website, Call center
   - ระบุเบอร์ที่ต้องการย้าย

2. **Capture Info / บันทึกข้อมูล**
   - ข้อมูล KYC (บัตรประชาชน)
   - MSISDN (เบอร์โทรศัพท์)
   - เลือกแพ็กเกจใหม่
   - เลือก SIM type (Physical/eSIM)

3. **Verify Identity / ยืนยันตัวตน**
   - ตรวจสอบเจ้าของเบอร์ตัวจริง
   - เปรียบเทียบข้อมูลกับ Donor operator
   - ยืนยัน OTP

4. **Generate Port Request ID / สร้าง Request ID**
   - สร้าง Unique porting reference number
   - บันทึก Request details
   - กำหนด Porting date

5. **Submit to NPCH / ส่งไปยัง Clearinghouse**
   - ส่ง Port request ไปยัง Number Portability Clearinghouse
   - NPCH = ศูนย์กลางจัดการย้ายค่าย (กสทช.)

6. **Track Status / ติดตามสถานะ**
   - ส่ง SMS แจ้งสถานะให้ลูกค้า
   - แสดงใน App
   - Pending → Processing → Completed/Rejected

---

### 2. Validation Flow / Flow การตรวจสอบความถูกต้อง

```
┌─────────────────┐
│  NPCH Receives   │
│  Port Request    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate        │
│  MSISDN Format   │
│  & Range          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check           │
│  Outstanding     │
│  Port Requests   │
│  (Duplicate)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Forward to      │
│  Donor Operator  │
│  for Validation  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Donor Checks    │
│  (Contract/Debt/ │
│   SIM Lock)      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Accept│  │Reject    │
│      │  │(with     │
│      │  │ reason)  │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Notify Customer
   │              (Resolve & Retry)
   ▼
┌─────────────────┐
│  Validation      │
│  Approved        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **NPCH Receives / NPCH รับคำขอ**
   - รับจาก Recipient operator
   - Log request ในระบบ
   - เริ่ม SLA timer (ต้องเสร็จใน 3 วันทำการ)

2. **Validate MSISDN / ตรวจสอบเบอร์**
   - ตรวจสอบรูปแบบเบอร์ถูกต้อง
   - ตรวจสอบ Number range เป็นของ Donor operator
   - ตรวจสอบว่าเป็น Active number

3. **Check Duplicate / ตรวจสอบซ้ำ**
   - ตรวจว่าไม่มี Pending port request อื่น
   - ตรวจว่าไม่ได้ Port ภายใน 90 วัน
   - ตรวจว่า Number ไม่ได้ถูก Quarantine

4. **Forward to Donor / ส่งไปยัง Donor**
   - NPCH ส่ง Port request ให้ Donor operator
   - Donor ต้องตอบภายใน 1 วันทำการ

5. **Donor Checks / Donor ตรวจสอบ**
   - ตรวจสอบ Contract status (ยังมีสัญญาผูกมัด?)
   - ตรวจสอบ Outstanding debt (ค้างค่าบริการ?)
   - ตรวจสอบ SIM lock status
   - ตรวจสอบ Identity match

6. **Accept/Reject / ยอมรับหรือปฏิเสธ**
   - Accept: ดำเนินการต่อ
   - Reject: ส่ง Rejection reason
   - Valid rejection reasons: Debt > threshold, Contract lock, Identity mismatch

---

### 3. Donor/Recipient Notification Flow / Flow การแจ้ง Donor และ Recipient

```
┌─────────────────┐
│  NPCH Sends      │
│  Porting         │
│  Confirmation    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────────┐  ┌──────────┐
│Donor     │  │Recipient │
│Operator  │  │Operator  │
└──┬───────┘  └──┬───────┘
   │              │
   ▼              ▼
┌──────────┐  ┌──────────┐
│Prepare   │  │Prepare   │
│Deactiva- │  │Activation│
│tion      │  │          │
└──┬───────┘  └──┬───────┘
   │              │
   ▼              ▼
┌──────────┐  ┌──────────┐
│Notify    │  │Notify    │
│Customer  │  │Customer  │
│(Leaving) │  │(Joining) │
└──┬───────┘  └──┬───────┘
   │              │
   └──────┬───────┘
          │
          ▼
   ┌─────────────┐
   │ Schedule     │
   │ Porting Date │
   └─────────────┘
```

**ขั้นตอนการทำงาน:**

1. **NPCH Confirmation / NPCH ส่งยืนยัน**
   - NPCH ส่ง Porting order ให้ทั้ง Donor และ Recipient
   - กำหนด Porting date/time
   - ส่ง Porting reference number

2. **Donor Prepares / Donor เตรียมการ**
   - เตรียม Deactivate subscriber
   - คำนวณ Final bill
   - เตรียมคืน Deposit (ถ้ามี)
   - เตรียม Release number

3. **Recipient Prepares / Recipient เตรียมการ**
   - เตรียม SIM / eSIM profile
   - เตรียม Network provisioning
   - เตรียม Billing account
   - เตรียม Welcome package

4. **Notify Customer / แจ้งลูกค้า**
   - Donor: แจ้งวันที่ย้ายออก, Final bill
   - Recipient: แจ้งวันที่เปิดใช้งาน, คำแนะนำ
   - ทั้งสอง: แจ้งช่วงเวลาที่อาจใช้บริการไม่ได้ (Downtime)

5. **Schedule Porting / กำหนดวันย้าย**
   - กำหนดวันและเวลาที่แน่นอน
   - ปกติดำเนินการช่วงดึก (เช่น 02:00-04:00)
   - ลด Impact ต่อลูกค้า

---

### 4. Porting Execution Flow / Flow การดำเนินการย้าย

```
┌─────────────────┐
│  Porting Window  │
│  Opens           │
│  (Scheduled Time)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Donor           │
│  Deactivates     │
│  Subscriber      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  NPCH Updates    │
│  Number          │
│  Database        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Recipient       │
│  Activates       │
│  Subscriber      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Success│  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Rollback & Investigate
   │
   ▼
┌─────────────────┐
│  Verify          │
│  Service on      │
│  New Network     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Confirm         │
│  Completion      │
│  to NPCH         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Porting Window Opens / เปิด Window ย้าย**
   - เริ่มตามเวลาที่กำหนด
   - ทุกฝ่ายพร้อมดำเนินการ
   - NOC teams standby

2. **Donor Deactivates / Donor ปิดบริการ**
   - Deactivate subscriber จาก HLR/HSS
   - ปิดบริการ Voice/Data/SMS
   - Release MSISDN จาก Network

3. **NPCH Updates / NPCH อัปเดต**
   - อัปเดต Number Portability Database (NPDB)
   - อัปเดต Routing information
   - แจ้ง All operators

4. **Recipient Activates / Recipient เปิดบริการ**
   - Provision subscriber ใน HLR/HSS
   - Activate SIM/eSIM
   - Enable services ตามแพ็กเกจ
   - Set QoS parameters

5. **Verify Service / ตรวจสอบบริการ**
   - ทดสอบ Inbound calls
   - ทดสอบ Outbound calls
   - ทดสอบ Data connectivity
   - ทดสอบ SMS

6. **Confirm Completion / ยืนยันเสร็จสิ้น**
   - Recipient ยืนยันกับ NPCH
   - อัปเดต Port status = Completed
   - บันทึก Completion timestamp

---

### 5. Routing Update Flow / Flow การอัปเดต Routing

```
┌─────────────────┐
│  NPCH Broadcasts │
│  Routing Update  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  All Operators   │
│  Receive Update  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Internal │
│  Routing Tables  │
│  (STP/SCP)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update DNS      │
│  & ENUM Records  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify Routing  │
│  (Test Calls)    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│OK    │  │Routing   │
│      │  │Error     │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Fix Routing & Retry
   │
   ▼
┌─────────────────┐
│  Confirm         │
│  Routing Active  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Broadcast Update / กระจายข้อมูลอัปเดต**
   - NPCH ส่ง Routing update ให้ทุก Operator
   - ส่งผ่าน Secure channel
   - Include: MSISDN, New operator ID, Effective time

2. **All Operators Receive / ทุก Operator รับข้อมูล**
   - ทุก Operator ใน Network ต้องรับ
   - รวม MVNO (Mobile Virtual Network Operator)
   - รวม Fixed-line operators

3. **Update Routing Tables / อัปเดต Routing**
   - อัปเดต STP (Signal Transfer Point)
   - อัปเดต SCP (Service Control Point)
   - อัปเดต Internal routing databases

4. **Update DNS/ENUM / อัปเดต DNS**
   - อัปเดต ENUM records
   - อัปเดต DNS สำหรับ VoIP routing
   - Propagate ไปยัง All DNS servers

5. **Verify Routing / ตรวจสอบ Routing**
   - ทดสอบ Call routing จากทุก Operator
   - ตรวจสอบ SMS routing
   - ตรวจสอบ Data routing

6. **Confirm Active / ยืนยัน**
   - แจ้ง NPCH ว่า Routing updated
   - บันทึก Timestamp
   - ปิด Routing update task

---

### 6. Completion Flow / Flow การยืนยันเสร็จสิ้น

```
┌─────────────────┐
│  All Parties     │
│  Confirm         │
│  Success         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  NPCH Updates    │
│  Port Status     │
│  = Completed     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Donor           │
│  Generates       │
│  Final Bill      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Recipient       │
│  Sends Welcome   │
│  & Activates     │
│  Plan            │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Customer        │
│  Notification    │
│  (Port Complete) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Post-port       │
│  Quality Check   │
│  (Callback/      │
│   Survey)        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **All Parties Confirm / ทุกฝ่ายยืนยัน**
   - Donor: ยืนยัน Deactivation สำเร็จ
   - Recipient: ยืนยัน Activation สำเร็จ
   - NPCH: ยืนยัน Routing update สำเร็จ

2. **Update Status / อัปเดตสถานะ**
   - เปลี่ยน Port status เป็น Completed
   - บันทึก Completion timestamp
   - อัปเดต NPDB (Number Portability Database)

3. **Donor Final Bill / Donor ออก Final bill**
   - คำนวณค่าบริการถึงวันย้าย
   - ออก Final invoice
   - คืน Deposit (ถ้ามี)
   - Close account

4. **Recipient Welcome / Recipient ต้อนรับ**
   - ส่ง Welcome SMS/Email
   - Activate แพ็กเกจที่เลือก
   - ให้ SIM Start bonus (ถ้ามี)
   - ส่งคู่มือเริ่มต้นใช้งาน

5. **Customer Notification / แจ้งลูกค้า**
   - ส่ง SMS ยืนยันย้ายค่ายสำเร็จ
   - แจ้ง New services available
   - แจ้ง Emergency contacts (เช่น เบอร์ Call center ใหม่)

6. **Post-port Quality Check / ตรวจสอบหลังย้าย**
   - โทรติดตาม (Day 1-3)
   - ส่ง Survey วัดความพึงพอใจ
   - ตรวจสอบ Service quality
   - แก้ไขปัญหา (ถ้ามี)

---

## 📝 Notes / หมายเหตุ

### Regulatory / กฎระเบียบ
- ปฏิบัติตามประกาศ กสทช. เรื่องหลักเกณฑ์การย้ายค่ายเบอร์เดิม
- ต้องดำเนินการเสร็จภายใน 3 วันทำการ
- ห้ามปฏิเสธ Port request โดยไม่มีเหตุผลอันชอบ
- Donor ห้ามเรียกเก็บค่าธรรมเนียมย้ายค่าย

### SLA / ข้อตกลงระดับบริการ
- Port request acknowledgment: ≤ 2 ชั่วโมง
- Donor validation response: ≤ 1 วันทำการ
- Porting execution: ≤ 3 วันทำการ
- Service downtime: ≤ 2 ชั่วโมง

### Security / ความปลอดภัย
- ตรวจสอบ Identity อย่างเข้มงวด (ป้องกัน SIM swap fraud)
- Encrypt ข้อมูลระหว่าง Operator กับ NPCH
- Audit log ทุก Transaction
- Two-factor authentication สำหรับ Port request

### Common Rejection Reasons / เหตุผลที่พบบ่อยในการปฏิเสธ
- Outstanding debt เกินเกณฑ์
- Contract lock period ยังไม่หมด
- Identity mismatch (ชื่อไม่ตรง)
- MSISDN ไม่ Active
- Pending port request อยู่แล้ว
- Port ภายใน 90 วัน (Cooling period)

### Best Practices / แนวทางปฏิบัติที่ดี
- แจ้งลูกค้าทุกขั้นตอนผ่าน SMS
- เตรียม Rollback plan สำหรับทุก Porting
- ทดสอบ Service หลัง Port ทุกครั้ง
- มี 24/7 NOC support สำหรับ Porting issues
