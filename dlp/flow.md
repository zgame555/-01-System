# DLP (Data Loss Prevention) System Flow / Flow ระบบป้องกันข้อมูลรั่วไหล

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ DLP ครอบคลุมกระบวนการตั้งแต่การกำหนดนโยบาย การค้นหาข้อมูล การจำแนก การตรวจสอบ การตรวจจับ การแจ้งเตือน Incident Response และ Reporting

---

## 🔄 Core Flows / Flow หลัก

### 1. Policy Definition Flow / Flow การกำหนดนโยบาย

```
┌─────────────────┐
│  Identify       │
│  Sensitive Data │
│  Types          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define         │
│  Classification │
│  Levels         │
│  (Public/Internal│
│   /Confidential/│
│   Restricted)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create DLP     │
│  Rules          │
│  (Regex/Keyword/│
│   Fingerprint)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define Actions │
│  (Block/Warn/   │
│   Log/Encrypt)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Scope      │
│  (Users/Groups/ │
│   Channels)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Test &         │
│  Activate       │
│  Policy         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Identify Sensitive Data / ระบุข้อมูลสำคัญ**
   - ข้อมูลส่วนบุคคล (PII): ชื่อ, เลขบัตรประชาชน, อีเมล
   - ข้อมูลทางการเงิน: เลขบัตรเครดิต, บัญชีธนาคาร
   - ข้อมูลทางการแพทย์ (PHI), ทรัพย์สินทางปัญญา (IP)

2. **Define Classification / กำหนดระดับการจำแนก**
   - Public: เปิดเผยได้
   - Internal: เฉพาะภายในองค์กร
   - Confidential: เป็นความลับ
   - Restricted: จำกัดเฉพาะผู้ที่เกี่ยวข้อง

3. **Create DLP Rules / สร้างกฎ DLP**
   - Regex Pattern (เช่น เลขบัตรเครดิต 16 หลัก)
   - Keyword Matching (คำสำคัญ)
   - Document Fingerprinting (ลายนิ้วมือเอกสาร)
   - Machine Learning Classification

4. **Define Actions / กำหนดการดำเนินการ**
   - Block: บล็อกการส่ง/คัดลอก
   - Warn: แจ้งเตือนผู้ใช้ก่อนส่ง
   - Log: บันทึกเฉยๆ
   - Encrypt: เข้ารหัสอัตโนมัติ

5. **Set Scope / กำหนดขอบเขต**
   - กำหนดกลุ่มผู้ใช้ที่บังคับใช้
   - กำหนด Channel (Email, USB, Cloud, Print)
   - กำหนด Exception

6. **Test & Activate / ทดสอบและเปิดใช้**
   - รัน Policy ใน Monitor-only Mode ก่อน
   - ตรวจสอบ False Positives
   - เปิดใช้ Enforcement Mode

---

### 2. Content Discovery Flow / Flow การค้นหาข้อมูล

```
┌─────────────────┐
│  Define Scan    │
│  Scope          │
│  (Endpoints/    │
│   Network/Cloud)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Schedule       │
│  Discovery      │
│  Scan           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Crawl File     │
│  Systems &      │
│  Repositories   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Content        │
│  Inspection     │
│  (Deep Scan)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Map Data       │
│  Locations      │
│  & Owners       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Data Map       │
│  Report         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Define Scope / กำหนดขอบเขต**
   - Endpoint: Laptop, Desktop, Mobile
   - Network: File Server, SharePoint, NAS
   - Cloud: Google Drive, OneDrive, AWS S3

2. **Schedule Scan / ตั้งเวลาสแกน**
   - กำหนด Scan Schedule (Daily/Weekly)
   - Incremental Scan (สแกนเฉพาะไฟล์ที่เปลี่ยน)
   - Full Scan ตามกำหนด

3. **Crawl File Systems / สำรวจระบบไฟล์**
   - สแกนทุกไฟล์ใน Scope
   - รองรับหลาย File Types (DOC, PDF, XLS, TXT, ZIP)
   - สแกน Database Tables

4. **Content Inspection / ตรวจสอบเนื้อหา**
   - Deep Scan ไฟล์ด้วย DLP Rules
   - ตรวจสอบ Text Content ใน Images (OCR)
   - ตรวจสอบ Metadata

5. **Map Data Locations / สร้างแผนที่ข้อมูล**
   - ระบุตำแหน่งของข้อมูลสำคัญ
   - ระบุเจ้าของข้อมูล
   - คำนวณ Risk Score ต่อตำแหน่ง

6. **Generate Report / สร้างรายงาน**
   - สร้าง Data Map แสดงตำแหน่งข้อมูลสำคัญ
   - สรุปจำนวนและประเภทข้อมูล
   - แนะนำการแก้ไข (ย้าย, เข้ารหัส, ลบ)

---

### 3. Data Classification Flow / Flow การจำแนกข้อมูล

```
┌─────────────────┐
│  File/Document  │
│  Created or     │
│  Modified       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Content        │
│  Analysis       │
│  (ML/Rule-based)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auto-classify  │
│  Suggestion     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│High  │  │Low   │
│Conf. │  │Conf. │
└──┬───┘  └──┬───┘
   │         │
   │         └──► User Confirmation
   ▼
┌─────────────────┐
│  Apply          │
│  Classification │
│  Label          │
│  (Metadata)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Enforce        │
│  Policy Based   │
│  on Label       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **File Created/Modified / สร้าง/แก้ไขไฟล์**
   - ตรวจจับเมื่อมีไฟล์ใหม่หรือแก้ไข
   - Trigger Classification Process
   - รองรับ Real-time และ Batch

2. **Content Analysis / วิเคราะห์เนื้อหา**
   - ใช้ ML Model จำแนกเนื้อหา
   - ใช้ Rule-based Detection (Regex, Keyword)
   - ตรวจสอบ Context รอบข้าง

3. **Auto-classify / จำแนกอัตโนมัติ**
   - แนะนำ Classification Level
   - High Confidence: Apply อัตโนมัติ
   - Low Confidence: ขอให้ผู้ใช้ยืนยัน

4. **Apply Label / ติดป้ายกำกับ**
   - เพิ่ม Classification Label ใน Metadata
   - รองรับ Visual Marking (Header/Footer/Watermark)
   - บันทึก Classification History

5. **Enforce Policy / บังคับใช้นโยบาย**
   - ใช้ DLP Policy ตาม Classification Level
   - Restricted: บล็อก External Sharing
   - Confidential: บังคับ Encryption

---

### 4. Monitoring Flow / Flow การตรวจสอบ

```
┌─────────────────┐
│  Network        │
│  Traffic        │
│  Monitoring     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Endpoint       │
│  Activity       │
│  Monitoring     │
│  (Copy/Print/   │
│   USB/Screen)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Cloud          │
│  Activity       │
│  Monitoring     │
│  (CASB)         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Email          │
│  Monitoring     │
│  (Outbound)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Content        │
│  Inspection     │
│  Engine         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Event          │
│  Correlation    │
│  & Logging      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Network Monitoring / ตรวจสอบ Network**
   - ตรวจสอบ Outbound Traffic
   - Deep Packet Inspection (DPI)
   - ตรวจสอบ SSL/TLS (SSL Inspection)

2. **Endpoint Monitoring / ตรวจสอบ Endpoint**
   - ตรวจสอบ File Copy (USB, External Drive)
   - ตรวจสอบ Print Jobs
   - ตรวจสอบ Screenshot/Screen Recording
   - ตรวจสอบ Clipboard

3. **Cloud Monitoring / ตรวจสอบ Cloud**
   - ใช้ CASB (Cloud Access Security Broker)
   - ตรวจสอบ File Sharing (Google Drive, Dropbox)
   - ตรวจสอบ SaaS Applications

4. **Email Monitoring / ตรวจสอบ Email**
   - สแกน Outbound Email และ Attachments
   - ตรวจสอบ DLP Rules
   - ตรวจสอบ Recipient Domain

5. **Content Inspection / ตรวจสอบเนื้อหา**
   - รัน DLP Rules บน Content
   - OCR สำหรับ Image Attachments
   - ตรวจสอบ Archive Files (ZIP, RAR)

6. **Event Correlation / รวม Event**
   - รวม Events จากทุก Channel
   - Correlate เพื่อตรวจจับ Pattern
   - Log ทุก Event สำหรับ Forensic

---

### 5. Detection & Alert Flow / Flow การตรวจจับและแจ้งเตือน

```
┌─────────────────┐
│  Policy         │
│  Violation      │
│  Detected       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Severity       │
│  Assessment     │
│  (Low/Med/High/ │
│   Critical)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auto-Action    │
│  Execution      │
│  (Block/Encrypt/│
│   Quarantine)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  User           │
│  Notification   │
│  (Warning/      │
│   Justification)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Admin Alert    │
│  (Email/SIEM/   │
│   Dashboard)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create         │
│  Incident       │
│  Record         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Violation Detected / ตรวจจับการละเมิด**
   - DLP Engine ตรวจพบ Policy Violation
   - ระบุ Rule ที่ถูกละเมิด
   - ระบุ User, Channel, Content

2. **Severity Assessment / ประเมินความรุนแรง**
   - คำนวณ Severity ตาม Data Classification
   - พิจารณา Volume ของข้อมูล
   - พิจารณา Channel Risk

3. **Auto-Action / ดำเนินการอัตโนมัติ**
   - Block: หยุดการส่ง/คัดลอก
   - Encrypt: เข้ารหัสก่อนส่ง
   - Quarantine: กักกันไฟล์

4. **User Notification / แจ้งผู้ใช้**
   - แสดง Warning Message
   - ขอ Business Justification
   - แนะนำทางเลือกที่ปลอดภัย

5. **Admin Alert / แจ้ง Admin**
   - ส่ง Alert ไปยัง DLP Admin
   - ส่ง Event ไปยัง SIEM
   - แสดงบน Dashboard

6. **Create Incident / สร้าง Incident**
   - สร้าง Incident Record อัตโนมัติ
   - แนบ Evidence (Screenshot, Content)
   - Assign ไปยัง Incident Handler

---

### 6. Incident Response Flow / Flow การตอบสนองเหตุการณ์

```
┌─────────────────┐
│  Incident       │
│  Triage         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Investigation  │
│  & Evidence     │
│  Review         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Determine      │
│  Intent         │
│  (Accidental/   │
│   Malicious)    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Acci- │  │Mali- │
│dental│  │cious │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Escalate to Security
   ▼
┌─────────────────┐
│  Remediation    │
│  (Recall/Delete/│
│   Contain)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Resolution &   │
│  Documentation  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Policy Update  │
│  (If Needed)    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Triage / จัดลำดับความสำคัญ**
   - ตรวจสอบ Incident Details
   - จัดลำดับตาม Severity
   - กำหนด Response Time SLA

2. **Investigation / สอบสวน**
   - ตรวจสอบ Evidence (Content, User, Timestamp)
   - ตรวจสอบ User Activity History
   - สัมภาษณ์ผู้เกี่ยวข้อง (ถ้าจำเป็น)

3. **Determine Intent / ระบุเจตนา**
   - Accidental: ผู้ใช้ไม่ได้ตั้งใจ
   - Negligent: ประมาทเลินเล่อ
   - Malicious: ตั้งใจละเมิด

4. **Remediation / แก้ไข**
   - Recall Email ที่ส่งผิด
   - ลบข้อมูลจากตำแหน่งที่ไม่เหมาะสม
   - Contain การรั่วไหล

5. **Resolution / การแก้ปัญหา**
   - บันทึก Resolution Steps
   - แจ้งผู้ที่เกี่ยวข้อง
   - ปิด Incident

6. **Policy Update / อัปเดตนโยบาย**
   - ปรับปรุง DLP Rules ถ้าจำเป็น
   - เพิ่ม Training สำหรับผู้ใช้
   - ปรับปรุง Detection Accuracy

---

### 7. Reporting & Analytics Flow / Flow การรายงานและวิเคราะห์

```
┌─────────────────┐
│  Collect DLP    │
│  Event Data     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Aggregate      │
│  Metrics        │
│  (By User/      │
│   Policy/Channel)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Trend          │
│  Analysis       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Risk Score     │
│  Calculation    │
│  (Per User/     │
│   Department)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Reports        │
│  (Executive/    │
│   Compliance)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Dashboard      │
│  Visualization  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Collect Data / เก็บข้อมูล**
   - รวบรวม DLP Events ทั้งหมด
   - รวม Incident Data
   - รวม Policy Effectiveness Data

2. **Aggregate Metrics / รวม Metrics**
   - จำนวน Violations ตาม User/Department
   - จำนวน Violations ตาม Policy/Channel
   - False Positive Rate

3. **Trend Analysis / วิเคราะห์แนวโน้ม**
   - วิเคราะห์แนวโน้มการละเมิดตามเวลา
   - ระบุ Spike ที่ผิดปกติ
   - เปรียบเทียบกับ Benchmark

4. **Risk Score / คะแนนความเสี่ยง**
   - คำนวณ Risk Score ต่อ User
   - คำนวณ Risk Score ต่อ Department
   - ระบุ High-risk Users

5. **Generate Reports / สร้างรายงาน**
   - Executive Report: สรุปภาพรวม
   - Compliance Report: สำหรับ Auditor
   - Operational Report: สำหรับ DLP Admin

6. **Dashboard / แดชบอร์ด**
   - Real-time Dashboard แสดง Active Violations
   - Heatmap ของ Risk Areas
   - Trend Charts

---

## 📝 Notes / หมายเหตุ

- **Privacy Balance:** สมดุลระหว่างการป้องกันข้อมูลกับ Privacy ของพนักงาน
- **False Positives:** Tune Policy เพื่อลด False Positives ซึ่งทำให้ผู้ใช้เพิกเฉย
- **User Education:** ฝึกอบรมผู้ใช้เรื่อง Data Handling มีประสิทธิภาพมากกว่า Enforcement อย่างเดียว
- **PDPA/GDPR Compliance:** DLP ช่วยให้ปฏิบัติตาม Data Protection Regulations
- **Integration:** เชื่อมต่อกับ SIEM, IAM, CASB สำหรับ Comprehensive Security
- **Encryption:** ใช้ Encryption เป็น Default สำหรับข้อมูลสำคัญ
- **Insider Threat:** DLP เป็นส่วนหนึ่งของ Insider Threat Program
