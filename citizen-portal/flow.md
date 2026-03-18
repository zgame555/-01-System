# Citizen Portal System Flow / Flow ระบบบริการประชาชน

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบบริการประชาชน (Citizen Portal) ครอบคลุมกระบวนการสำคัญตั้งแต่การแสดงรายการบริการ การยื่นคำร้อง การอัปโหลดเอกสาร การติดตามสถานะ การแจ้งเตือน การชำระค่าธรรมเนียม และการประเมินความพึงพอใจ

> **หมายเหตุ:** ระบบบริการประชาชนเป็นจุดเชื่อมต่อเดียว (Single Window) สำหรับบริการภาครัฐทั้งหมด ออกแบบตามหลัก Digital Government และ One Stop Service เพื่อลดภาระประชาชนในการติดต่อราชการ

---

## 🔄 Core Flows / Flow หลัก

### 1. Service Catalog Flow / Flow แค็ตตาล็อกบริการ

```
┌─────────────────┐
│  Citizen        │
│  Accesses       │
│  Portal         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Browse / Search│
│  Service        │
│  Catalog        │
└────────┬────────┘
         │
    ┌────┴─────────┐
    │              │
    ▼              ▼
┌──────────┐  ┌──────────┐
│By Category│ │By Keyword│
│(Ministry) │ │Search    │
└──┬───────┘  └──┬───────┘
   │              │
   └──────┬───────┘
          │
          ▼
┌─────────────────┐
│  View Service   │
│  Details        │
│  - Requirements │
│  - Fees         │
│  - Timeline     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check          │
│  Eligibility    │
│  (Pre-screen)   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Eligible│ │Not       │
│       │  │Eligible  │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Show Requirements Not Met
   │
   ▼
┌─────────────────┐
│  Start          │
│  Application    │
│  Process        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Citizen Accesses Portal / ประชาชนเข้าใช้งานระบบ**
   - เข้าผ่านเว็บไซต์หรือแอปพลิเคชัน
   - เข้าสู่ระบบด้วย Digital ID / บัตรประชาชน Smart Card
   - แสดง Dashboard ส่วนบุคคล (คำร้องที่ดำเนินการอยู่)

2. **Browse / Search Service Catalog / เรียกดู/ค้นหาบริการ**
   - เรียกดูตามหมวดหมู่ (กระทรวง/หน่วยงาน/ประเภทบริการ)
   - ค้นหาด้วยคำสำคัญ (Full-text Search)
   - แสดงบริการยอดนิยมและแนะนำตาม Profile

3. **View Service Details / ดูรายละเอียดบริการ**
   - แสดงเอกสารที่ต้องใช้
   - แสดงค่าธรรมเนียม
   - แสดงระยะเวลาดำเนินการ
   - แสดงขั้นตอนและ Flow การดำเนินการ

4. **Check Eligibility / ตรวจสอบสิทธิ์เบื้องต้น**
   - ตรวจสอบคุณสมบัติเบื้องต้นอัตโนมัติ (อายุ, ที่อยู่, สถานะ)
   - แจ้งเงื่อนไขที่ยังไม่ผ่าน
   - แนะนำบริการทดแทนกรณีไม่ผ่านเงื่อนไข

5. **Start Application / เริ่มกระบวนการยื่นคำร้อง**
   - สร้างคำร้องใหม่ในระบบ
   - กรอกข้อมูลเบื้องต้นจาก Profile อัตโนมัติ (Pre-fill)
   - แสดง Checklist เอกสารที่ต้องแนบ

---

### 2. Application Submit Flow / Flow การยื่นคำร้อง

```
┌─────────────────┐
│  Fill           │
│  Application    │
│  Form           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Form Data      │
│  - Required     │
│  - Format       │
│  - Business Rule│
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Highlight Errors & Guide Fix
   │
   ▼
┌─────────────────┐
│  Attach         │
│  Required       │
│  Documents      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review         │
│  Summary        │
│  Before Submit  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Submit│  │Save  │
│      │  │Draft │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Save for Later
   │
   ▼
┌─────────────────┐
│  Generate       │
│  Application    │
│  Reference No   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Route to       │
│  Responsible    │
│  Officer        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Fill Application Form / กรอกแบบฟอร์มคำร้อง**
   - กรอกข้อมูลตามแบบฟอร์มของบริการนั้นๆ
   - ข้อมูลพื้นฐานจาก Digital ID ถูก Pre-fill อัตโนมัติ
   - รองรับการบันทึกฉบับร่าง (Save Draft) เพื่อกลับมากรอกภายหลัง

2. **Validate Form Data / ตรวจสอบข้อมูลแบบฟอร์ม**
   - ตรวจสอบ Required Fields
   - ตรวจสอบรูปแบบข้อมูล (Email, เบอร์โทร, วันที่)
   - ตรวจสอบ Business Rule (เช่น วันที่เริ่มต้องก่อนวันที่สิ้นสุด)

3. **Attach Documents / แนบเอกสาร**
   - อัปโหลดเอกสารตาม Checklist ที่กำหนด
   - รองรับไฟล์ PDF, JPG, PNG ขนาดไม่เกิน 10MB ต่อไฟล์
   - ดึงเอกสารจาก Document Vault (เอกสารที่เคยอัปโหลดไว้แล้ว)

4. **Review & Submit / ตรวจสอบและยื่น**
   - แสดงสรุปข้อมูลทั้งหมดก่อนยื่น
   - ลงลายมือชื่ออิเล็กทรอนิกส์
   - สร้างเลขที่อ้างอิงคำร้อง (Application Reference Number)

5. **Route to Officer / ส่งเรื่องให้เจ้าหน้าที่**
   - ระบบจัดสรรคำร้องให้เจ้าหน้าที่ตาม Workload Balancing
   - แจ้งเจ้าหน้าที่ผ่าน Notification
   - เริ่มนับ SLA ตามที่กำหนด

---

### 3. Document Upload Flow / Flow การอัปโหลดเอกสาร

```
┌─────────────────┐
│  Select         │
│  Document Type  │
│  from Checklist │
└────────┬────────┘
         │
    ┌────┴─────────┐
    │              │
    ▼              ▼
┌──────────┐  ┌──────────┐
│Upload New│  │Reuse from│
│File      │  │Doc Vault │
└──┬───────┘  └──┬───────┘
   │              │
   └──────┬───────┘
          │
          ▼
┌─────────────────┐
│  Validate File  │
│  - Type (PDF/   │
│    JPG/PNG)     │
│  - Size <= 10MB │
│  - Not Corrupt  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Show Error & Retry
   │
   ▼
┌─────────────────┐
│  Virus Scan     │
│  & Content      │
│  Validation     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Clean │  │Threat│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Reject & Alert
   │
   ▼
┌─────────────────┐
│  Store in       │
│  Encrypted      │
│  Document Store │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Save to        │
│  Document Vault │
│  for Reuse      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Select Document Type / เลือกประเภทเอกสาร**
   - แสดง Checklist เอกสารที่ต้องแนบสำหรับบริการนั้น
   - ระบุเอกสารที่อัปโหลดแล้วและยังขาด
   - เลือกอัปโหลดใหม่หรือดึงจาก Document Vault

2. **Upload or Reuse / อัปโหลดหรือใช้ซ้ำ**
   - อัปโหลดไฟล์ใหม่จากอุปกรณ์ (ถ่ายภาพ/สแกน)
   - เลือกจาก Document Vault (เอกสารที่เคยอัปโหลดไว้)
   - รองรับ Drag & Drop และ Camera Capture

3. **File Validation / ตรวจสอบไฟล์**
   - ตรวจสอบประเภทไฟล์ (PDF, JPG, PNG เท่านั้น)
   - ตรวจสอบขนาดไม่เกิน 10MB ต่อไฟล์
   - ตรวจสอบไฟล์ไม่เสียหาย (Corrupted)

4. **Security Scan / สแกนความปลอดภัย**
   - สแกนไวรัสและ Malware
   - OCR ตรวจสอบเนื้อหาเอกสาร (เบื้องต้น)
   - ปฏิเสธไฟล์ที่พบภัยคุกคาม

5. **Store & Vault / จัดเก็บ**
   - เข้ารหัส (AES-256) และจัดเก็บใน Object Storage
   - บันทึก Metadata (ชื่อไฟล์, ประเภท, วันที่อัปโหลด)
   - บันทึกลง Document Vault สำหรับการใช้ซ้ำในอนาคต

---

### 4. Status Tracking Flow / Flow การติดตามสถานะ

```
┌─────────────────┐
│  Citizen        │
│  Checks Status  │
│  - Web / App    │
│  - LINE / SMS   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Lookup by      │
│  Reference No   │
│  or National ID │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Display        │
│  Current Status │
│  & Timeline     │
└────────┬────────┘
         │
    ┌────┴─────────────┐
    │         │        │
    ▼         ▼        ▼
┌───────┐ ┌───────┐ ┌───────┐
│Pending│ │In     │ │Complete│
│Review │ │Progress│ │       │
└──┬────┘ └──┬────┘ └──┬────┘
   │         │         │
   │         │         └──► Download Result / Certificate
   │         │
   │         └──► Show Assigned Officer & ETA
   │
   └──► Show Queue Position
         │
         ▼
┌─────────────────┐
│  Subscribe to   │
│  Notifications  │
│  for Updates    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Citizen Checks Status / ประชาชนตรวจสอบสถานะ**
   - เข้าสู่ระบบผ่านเว็บ/แอป/LINE Official Account
   - กรอกเลขอ้างอิงคำร้องหรือเลขบัตรประชาชน
   - แสดงรายการคำร้องทั้งหมดของผู้ใช้

2. **Display Current Status / แสดงสถานะปัจจุบัน**
   - แสดงสถานะเป็น Timeline แบบภาพ (Visual Progress)
   - สถานะ: ยื่นแล้ว → รอตรวจสอบ → อยู่ระหว่างดำเนินการ → แล้วเสร็จ
   - แสดงเวลาคงเหลือ (Estimated Completion Time)

3. **Status-specific Actions / การกระทำตามสถานะ**
   - Pending: แสดงลำดับคิวและเวลารอโดยประมาณ
   - In Progress: แสดงชื่อเจ้าหน้าที่และช่องทางติดต่อ
   - Complete: ดาวน์โหลดเอกสาร/ใบรับรอง/ผลลัพธ์

4. **Subscribe to Notifications / สมัครรับการแจ้งเตือน**
   - เลือกช่องทางรับแจ้งเตือน (Email, SMS, LINE, Push)
   - รับแจ้งเตือนทุกครั้งที่สถานะเปลี่ยน
   - รับแจ้งเตือนเมื่อต้องดำเนินการเพิ่มเติม

---

### 5. Notification Flow / Flow การแจ้งเตือน

```
┌─────────────────┐
│  Event Trigger  │
│  - Status Change│
│  - Action Needed│
│  - SLA Warning  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Determine      │
│  Notification   │
│  Type & Priority│
└────────┬────────┘
         │
    ┌────┴─────────────┐
    │         │        │
    ▼         ▼        ▼
┌───────┐ ┌───────┐ ┌───────┐
│Low    │ │Medium │ │High   │
│(Info) │ │(Action│ │(Urgent│
│       │ │Needed)│ │)      │
└──┬────┘ └──┬────┘ └──┬────┘
   │         │         │
   └────┬────┘         │
        │              │
        ▼              ▼
┌──────────┐   ┌──────────────┐
│Email /   │   │SMS + Push    │
│In-app    │   │+ Email +     │
│          │   │Phone Call    │
└──┬───────┘   └──┬───────────┘
   │              │
   └──────┬───────┘
          │
          ▼
┌─────────────────┐
│  Deliver via    │
│  Preferred      │
│  Channel(s)     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Sent  │  │Failed│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Retry with Fallback Channel
   │
   ▼
┌─────────────────┐
│  Log Delivery   │
│  Status         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Event Trigger / เหตุการณ์ที่กระตุ้นการแจ้งเตือน**
   - สถานะคำร้องเปลี่ยน
   - ต้องการเอกสารเพิ่มเติมจากประชาชน
   - SLA ใกล้หมดอายุ (เตือนเจ้าหน้าที่)
   - คำร้องดำเนินการแล้วเสร็จ

2. **Determine Type & Priority / กำหนดประเภทและลำดับความสำคัญ**
   - Low: แจ้งข้อมูลทั่วไป (อัปเดตสถานะ)
   - Medium: ต้องการการดำเนินการ (ส่งเอกสารเพิ่ม, ชำระเงิน)
   - High: เร่งด่วน (ถูกปฏิเสธ, ครบกำหนดชำระ)

3. **Select Channel / เลือกช่องทาง**
   - Low Priority: Email / In-app Notification
   - Medium Priority: Email + Push Notification
   - High Priority: SMS + Push + Email + โทรศัพท์ (กรณีจำเป็น)

4. **Deliver & Track / ส่งและติดตาม**
   - ส่งผ่านช่องทางที่ประชาชนเลือก
   - Retry อัตโนมัติ 3 ครั้งกรณีส่งไม่สำเร็จ
   - Fallback ไปช่องทางสำรองกรณีช่องทางหลักล้มเหลว

5. **Log Delivery Status / บันทึกสถานะการส่ง**
   - บันทึกเวลาส่ง, เวลาเปิดอ่าน (Read Receipt)
   - รายงานอัตราการส่งสำเร็จ
   - วิเคราะห์ช่องทางที่มีประสิทธิภาพสูงสุด

---

### 6. Fee Payment Flow / Flow การชำระค่าธรรมเนียม

```
┌─────────────────┐
│  Fee Calculation │
│  Based on       │
│  Service Type   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Display Fee    │
│  Breakdown &    │
│  Generate Bill  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Fee      │
│  Exemption /    │
│  Discount       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Full  │  │Exempted /│
│Fee   │  │Discounted│
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Apply Exemption & Adjust
   │
   ▼
┌─────────────────┐
│  Select Payment │
│  Method         │
│  - QR / PromptPay│
│  - Credit Card  │
│  - Counter      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Process        │
│  Payment via    │
│  Gateway        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Success│ │Failed│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Retry / Alternative Method
   │
   ▼
┌─────────────────┐
│  Issue e-Receipt│
│  & Advance      │
│  Application    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Fee Calculation / คำนวณค่าธรรมเนียม**
   - คำนวณตามอัตราที่กำหนดของแต่ละบริการ
   - รวมค่าอากรแสตมป์, ค่าธรรมเนียม, ค่าบริการเพิ่มเติม
   - แสดงรายละเอียดค่าใช้จ่ายแบบแยกรายการ

2. **Check Exemption / ตรวจสอบสิทธิ์ยกเว้น**
   - ตรวจสอบสิทธิ์ยกเว้นค่าธรรมเนียม (ผู้สูงอายุ, ผู้พิการ, ผู้มีรายได้น้อย)
   - ตรวจสอบส่วนลดพิเศษ (ยื่นออนไลน์ลดค่าธรรมเนียม)
   - ปรับปรุงยอดชำระตามสิทธิ์

3. **Select Payment Method / เลือกช่องทางชำระ**
   - QR Code / PromptPay
   - บัตรเครดิต/เดบิต
   - Counter Service (7-Eleven, ธนาคาร)
   - e-Wallet (TrueMoney, Rabbit LINE Pay)

4. **Process Payment / ประมวลผลการชำระ**
   - ส่งคำขอไปยัง Payment Gateway
   - รอยืนยันผล (Timeout 120 วินาที)
   - จัดการกรณีล้มเหลว (Retry / Fallback)

5. **Issue Receipt & Advance / ออกใบเสร็จและดำเนินการต่อ**
   - ออก e-Receipt พร้อมลายมือชื่ออิเล็กทรอนิกส์
   - อัปเดตสถานะคำร้องเป็น "ชำระแล้ว"
   - ส่งคำร้องเข้าสู่ขั้นตอนถัดไปอัตโนมัติ

---

### 7. Feedback & Rating Flow / Flow การประเมินความพึงพอใจ

```
┌─────────────────┐
│  Service        │
│  Completed      │
│  Trigger        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Feedback  │
│  Request to     │
│  Citizen        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Respond│ │No       │
│       │  │Response │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Remind Once After 7 Days
   │
   ▼
┌─────────────────┐
│  Rate Service   │
│  - Star Rating  │
│  - Categories   │
│  (Speed, Quality│
│   Staff, UX)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Write Optional │
│  Comment /      │
│  Suggestion     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Analyze &      │
│  Aggregate      │
│  Feedback       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Good  │  │Negative  │
│Rating│  │Feedback  │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Escalate to Supervisor
   │
   ▼
┌─────────────────┐
│  Update Service │
│  Quality Score  │
│  & Reports      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Service Completed Trigger / บริการเสร็จสิ้นเป็นตัวกระตุ้น**
   - ระบบตรวจจับเมื่อคำร้องถูกดำเนินการแล้วเสร็จ
   - รอ 24 ชั่วโมงเพื่อให้ประชาชนได้รับผลก่อน
   - ส่งแบบประเมินผ่านช่องทางที่ลงทะเบียน

2. **Send Feedback Request / ส่งคำขอประเมิน**
   - ส่งลิงก์แบบประเมินผ่าน Email/SMS/LINE
   - กำหนดอายุลิงก์ 30 วัน
   - เตือนครั้งเดียวหลัง 7 วันหากยังไม่ตอบ

3. **Rate Service / ให้คะแนนบริการ**
   - ให้ดาว 1-5 ดาว
   - ประเมินรายหมวด: ความรวดเร็ว, คุณภาพ, พฤติกรรมเจ้าหน้าที่, ความสะดวก
   - เลือกสาเหตุเพิ่มเติม (กรณีให้คะแนนต่ำ)

4. **Comment & Suggestion / ความคิดเห็นและข้อเสนอแนะ**
   - เขียนความคิดเห็นเพิ่มเติม (Optional)
   - เสนอแนะการปรับปรุงบริการ
   - กรอง Profanity / Spam อัตโนมัติ

5. **Analyze & Report / วิเคราะห์และรายงาน**
   - รวบรวมคะแนนเป็น Service Quality Score
   - Escalate กรณีคะแนนต่ำให้หัวหน้าทราบ
   - สร้างรายงานรายเดือน/รายไตรมาสสำหรับผู้บริหาร
   - ใช้ NLP วิเคราะห์ Sentiment ของความคิดเห็น

---

## 📝 Notes / หมายเหตุ

### Error Handling / การจัดการข้อผิดพลาด

- ทุก Flow ต้อง Save Draft อัตโนมัติเพื่อป้องกันข้อมูลสูญหาย
- กรณีระบบล่ม ต้องมี Fallback ไปยัง Offline Process ที่จุดบริการ
- Retry Logic สำหรับ External Service Call (Payment, Notification)
- แจ้ง Error เป็นภาษาที่ประชาชนเข้าใจได้ง่าย

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- ใช้ CDN สำหรับ Static Content และ Document Download
- ใช้ Cache สำหรับ Service Catalog และ Fee Schedule
- ใช้ Queue สำหรับ Document Processing และ Notification
- Auto-scaling ช่วงที่มี Traffic สูง (เช่น ช่วงต่อใบอนุญาต)

### Security Considerations / ข้อควรพิจารณาด้านความปลอดภัย

- ข้อมูลส่วนบุคคลต้อง Encrypt ทั้ง At-rest และ In-transit
- Document Storage ต้อง Encrypt ด้วย AES-256
- RBAC สำหรับเจ้าหน้าที่แต่ละระดับ
- ปฏิบัติตาม PDPA อย่างเคร่งครัด
- Session Timeout 30 นาทีสำหรับ Citizen Portal

### Integration Points / จุดเชื่อมต่อ

- Digital ID / NDID (ยืนยันตัวตน)
- กรมการปกครอง (ข้อมูลทะเบียนราษฎร์)
- Payment Gateway (ชำระค่าธรรมเนียม)
- LINE Official Account / SMS Gateway (แจ้งเตือน)
- ระบบ Back Office ของแต่ละหน่วยงาน
- ระบบ e-Document / e-Signature

---

**Last Updated:** February 24, 2026
