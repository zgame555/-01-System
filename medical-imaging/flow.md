# Medical Imaging (PACS/RIS) System Flow / Flow ระบบภาพทางการแพทย์

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบจัดการภาพทางการแพทย์ (PACS/RIS) ครอบคลุมกระบวนการตั้งแต่การถ่ายภาพ การจัดเก็บ DICOM การรายงานผล ไปจนถึงการเก็บถาวร

---

## 🔄 Core Flows / Flow หลัก

### 1. Image Acquisition Flow / Flow การถ่ายภาพทางการแพทย์

```
┌─────────────────┐
│  Physician      │
│  Orders Imaging │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Order   │
│  in RIS         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Schedule       │
│  Examination    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Patient        │
│  Check-in       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify Patient │
│  Identity       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Match │  │Mismatch│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Reject & Re-verify
   │
   ▼
┌─────────────────┐
│  Perform        │
│  Imaging        │
│  (CT/MRI/X-ray) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Quality Check  │
│  (Technologist) │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Re-acquire Image
   │
   ▼
┌─────────────────┐
│  Send to PACS   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Physician Orders Imaging / แพทย์สั่งถ่ายภาพ**
   - แพทย์ผู้สั่งระบุ Modality (CT, MRI, X-ray, Ultrasound)
   - ระบุส่วนของร่างกาย (Body Part)
   - ระบุเหตุผลทางคลินิก (Clinical Indication)
   - ระบุระดับความเร่งด่วน (STAT/Routine)

2. **Create Order in RIS / สร้าง Order ใน RIS**
   - สร้าง Accession Number
   - Link กับ Patient Demographics
   - ตั้งค่า Procedure Code (CPT)
   - ตรวจสอบ Insurance Authorization

3. **Schedule Examination / นัดหมายการตรวจ**
   - จัดเวลาตาม Modality ที่ว่าง
   - ตรวจสอบ Contrast Allergy History
   - ส่ง Preparation Instructions ให้ผู้ป่วย
   - สร้าง Worklist Entry (MWL)

4. **Patient Check-in / ผู้ป่วยลงทะเบียน**
   - ตรวจสอบ Appointment
   - ตรวจสอบ Consent Form
   - บันทึก Vital Signs (ถ้าจำเป็น)

5. **Verify Patient Identity / ยืนยันตัวตนผู้ป่วย**
   - ตรวจสอบชื่อ-นามสกุล + วันเกิด
   - สแกน Wristband Barcode
   - ตรวจสอบ MRN (Medical Record Number)

6. **Perform Imaging / ดำเนินการถ่ายภาพ**
   - จัดท่าผู้ป่วย (Patient Positioning)
   - ตั้งค่า Protocol ตาม Procedure
   - ฉีด Contrast Agent (ถ้าจำเป็น)
   - ถ่ายภาพตาม Protocol

7. **Quality Check / ตรวจสอบคุณภาพภาพ**
   - นักรังสีเทคนิคตรวจสอบความคมชัด
   - ตรวจสอบ Positioning ถูกต้อง
   - ตรวจสอบ Coverage ครบถ้วน

---

### 2. DICOM Transfer Flow / Flow การส่งข้อมูล DICOM

```
┌─────────────────┐
│  Modality       │
│  Generates      │
│  DICOM Images   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  DICOM          │
│  Worklist       │
│  Query (MWL)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Match Patient  │
│  Demographics   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  DICOM C-STORE  │
│  to PACS        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Success│ │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Retry / Queue
   │
   ▼
┌─────────────────┐
│  PACS Receives  │
│  & Validates    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Study   │
│  Status in RIS  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify         │
│  Radiologist    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Modality Generates DICOM Images / เครื่องสร้างภาพ DICOM**
   - สร้าง DICOM Objects พร้อม Header
   - ฝัง Patient Demographics ลงใน DICOM Header
   - เพิ่ม Study/Series/Instance UIDs

2. **DICOM Worklist Query / ค้นหา Worklist**
   - Modality ส่ง C-FIND Query
   - ค้นหา Scheduled Procedure
   - ดึงข้อมูล Patient จาก RIS

3. **Match Patient Demographics / จับคู่ข้อมูลผู้ป่วย**
   - ตรวจสอบ Patient ID
   - ตรวจสอบ Accession Number
   - ป้องกัน Wrong Patient Data

4. **DICOM C-STORE to PACS / ส่ง DICOM ไปยัง PACS**
   - ส่งผ่าน DICOM Protocol (C-STORE)
   - ใช้ TLS Encryption
   - ตรวจสอบ Transfer Syntax

5. **PACS Receives & Validates / PACS รับและตรวจสอบ**
   - ตรวจสอบ DICOM Compliance
   - ตรวจสอบ Mandatory Tags
   - จัดเก็บลง Storage

6. **Update Study Status in RIS / อัปเดตสถานะใน RIS**
   - อัปเดต Status = Images Available
   - บันทึก Image Count
   - บันทึก Series Information

7. **Notify Radiologist / แจ้งรังสีแพทย์**
   - ส่ง Worklist Notification
   - จัดลำดับความเร่งด่วน (STAT first)

---

### 3. Image Storage Flow / Flow การจัดเก็บภาพ

```
┌─────────────────┐
│  PACS Receives  │
│  DICOM Data     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Parse DICOM    │
│  Headers        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  DICOM Tags     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Storage  │
│  Capacity       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│OK    │  │Full  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Migrate to Archive
   │
   ▼
┌─────────────────┐
│  Store to       │
│  Online Storage │
│  (SSD/NAS)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update         │
│  Database Index │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Thumbnail      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Replicate to   │
│  Backup         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **PACS Receives DICOM Data / PACS รับข้อมูล DICOM**
   - รับ DICOM Objects จาก Modality
   - บันทึก Received Timestamp

2. **Parse DICOM Headers / แยกวิเคราะห์ DICOM Header**
   - อ่าน Patient/Study/Series/Instance Level Tags
   - ดึง Pixel Data Metadata
   - ตรวจสอบ Transfer Syntax

3. **Validate DICOM Tags / ตรวจสอบ DICOM Tags**
   - ตรวจสอบ Mandatory Tags (Patient Name, ID, DOB)
   - ตรวจสอบ Study Date/Time
   - ตรวจสอบ Modality Tag

4. **Check Storage Capacity / ตรวจสอบพื้นที่จัดเก็บ**
   - ตรวจสอบ Disk Space Available
   - แจ้งเตือนเมื่อถึง Threshold (80%)
   - Migrate ข้อมูลเก่าไป Archive ถ้าเต็ม

5. **Store to Online Storage / จัดเก็บลง Online Storage**
   - จัดเก็บแบบ Hierarchical (Patient/Study/Series/Instance)
   - ใช้ SSD สำหรับข้อมูลล่าสุด
   - ใช้ NAS/SAN สำหรับข้อมูลเก่า

6. **Update Database Index / อัปเดต Database Index**
   - บันทึก Study Metadata
   - สร้าง Search Index
   - Link กับ Patient Record

7. **Generate Thumbnail / สร้าง Thumbnail**
   - สร้าง Preview Image
   - สร้าง Key Image (ถ้ามี)

8. **Replicate to Backup / สำรองข้อมูล**
   - ส่งสำเนาไปยัง Disaster Recovery Site
   - Verify Backup Integrity
   - บันทึก Backup Log

---

### 4. Viewing & Windowing Flow / Flow การดูภาพและปรับ Window

```
┌─────────────────┐
│  Radiologist    │
│  Opens Study    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  DICOM Viewer   │
│  Loads Study    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Retrieve       │
│  Images         │
│  (C-MOVE/WADO)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply Hanging  │
│  Protocol       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Display with   │
│  Default W/L    │
│  (Window/Level) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Radiologist    │
│  Adjusts:       │
│  - Window/Level │
│  - Zoom/Pan     │
│  - Scroll       │
│  - Measurements │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Compare with   │
│  Prior Studies  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Save Key       │
│  Images &       │
│  Annotations    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Radiologist Opens Study / รังสีแพทย์เปิด Study**
   - เลือก Study จาก Worklist
   - ตรวจสอบ Clinical History
   - ตรวจสอบ Prior Studies

2. **DICOM Viewer Loads Study / Viewer โหลด Study**
   - โหลด Study Metadata
   - Pre-fetch Series ทั้งหมด
   - เตรียม Rendering Pipeline

3. **Retrieve Images / ดึงภาพ**
   - ใช้ C-MOVE สำหรับ Thick Client
   - ใช้ WADO-RS สำหรับ Web Viewer
   - Progressive Loading สำหรับ Large Studies

4. **Apply Hanging Protocol / ใช้ Hanging Protocol**
   - จัดวาง Series อัตโนมัติ
   - จัด Monitor Layout ตาม Modality
   - เลือก Default Preset ตาม Body Part

5. **Display with Default Window/Level / แสดงภาพด้วยค่า W/L เริ่มต้น**
   - ใช้ Preset W/L ตาม Modality (Lung, Bone, Soft Tissue)
   - แสดง DICOM Overlay Information
   - แสดง Patient Demographics

6. **Radiologist Adjusts / รังสีแพทย์ปรับแต่ง**
   - ปรับ Window Width/Level
   - Zoom, Pan, Rotate
   - วัดขนาด (Ruler, Ellipse, Angle)
   - ทำ MPR/3D Reconstruction (ถ้ามี)

7. **Compare with Prior Studies / เปรียบเทียบกับ Study เก่า**
   - โหลด Prior Studies
   - แสดง Side-by-Side
   - ใช้ Linked Scrolling

8. **Save Key Images & Annotations / บันทึก Key Image และ Annotation**
   - บันทึก Key Image Selection
   - บันทึก Annotations (DICOM PR)
   - บันทึก Measurements

---

### 5. Radiologist Report Flow / Flow การรายงานผลของรังสีแพทย์

```
┌─────────────────┐
│  Radiologist    │
│  Reviews Images │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Open Report    │
│  Template       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Dictate /      │
│  Type Findings  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  AI-Assisted    │
│  Findings       │
│  (Optional)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Draft Report   │
│  - Findings     │
│  - Impression   │
│  - Recommendation│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review &       │
│  Sign Report    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Final │  │Addendum│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Create Addendum Report
   │
   ▼
┌─────────────────┐
│  Notify         │
│  Ordering       │
│  Physician      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Radiologist Reviews Images / รังสีแพทย์ทบทวนภาพ**
   - ตรวจสอบ Clinical History
   - ดูภาพทุก Series
   - เปรียบเทียบกับ Study เก่า

2. **Open Report Template / เปิดเทมเพลตรายงาน**
   - เลือก Template ตาม Procedure
   - โหลด Structured Reporting Template
   - ดึง Patient/Study Info อัตโนมัติ

3. **Dictate / Type Findings / บอก/พิมพ์ผลตรวจ**
   - ใช้ Speech-to-Text (Voice Recognition)
   - พิมพ์ผลตรวจด้วยตนเอง
   - ใช้ Macro/Template Phrases

4. **AI-Assisted Findings / AI ช่วยวิเคราะห์** (ถ้ามี)
   - AI ตรวจจับ Abnormalities
   - แสดง AI Suggestions
   - รังสีแพทย์ยืนยัน/แก้ไข

5. **Draft Report / ร่างรายงาน**
   - Findings: รายละเอียดผลตรวจ
   - Impression: สรุปผลวินิจฉัย
   - Recommendation: คำแนะนำการตรวจเพิ่มเติม

6. **Review & Sign Report / ทบทวนและลงนามรายงาน**
   - รังสีแพทย์ทบทวนรายงาน
   - ลงนามอิเล็กทรอนิกส์ (e-Signature)
   - ตั้ง Status = Final

7. **Notify Ordering Physician / แจ้งแพทย์ผู้สั่ง**
   - ส่ง Report ผ่าน HL7/FHIR
   - ส่ง Email/SMS แจ้งเตือน
   - แจ้งเตือนพิเศษสำหรับ Critical Findings

---

### 6. Distribution Flow / Flow การกระจายภาพและรายงาน

```
┌─────────────────┐
│  Report         │
│  Finalized      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  HL7/FHIR       │
│  Message        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send to        │
│  EMR/HIS        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create         │
│  Patient        │
│  Access Link    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Share with     │
│  Referring      │
│  Physician      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  CD/USB         │
│  Burn           │
│  (if requested) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  XDS Repository │
│  (Cross-        │
│  Enterprise)    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Report Finalized / รายงานเสร็จสมบูรณ์**
   - Trigger Distribution Workflow
   - สร้าง Distribution Package

2. **Generate HL7/FHIR Message / สร้าง HL7/FHIR Message**
   - สร้าง ORU Message (Report)
   - แนบ DiagnosticReport (FHIR)
   - Link กับ ImagingStudy Resource

3. **Send to EMR/HIS / ส่งไป EMR/HIS**
   - ส่ง Report ผ่าน Integration Engine
   - อัปเดต Patient Chart
   - Link ภาพกับ Report

4. **Create Patient Access Link / สร้างลิงก์สำหรับผู้ป่วย**
   - สร้าง Secure URL
   - ตั้ง Expiration Date
   - ส่งผ่าน Patient Portal/SMS

5. **Share with Referring Physician / แชร์กับแพทย์ผู้ส่งต่อ**
   - ส่งผ่าน Secure Messaging
   - ส่งผ่าน IHE XDS
   - ส่งผ่าน Direct Messaging

6. **CD/USB Burn / เขียนลง CD/USB** (ถ้าร้องขอ)
   - สร้าง DICOM CD ด้วย Viewer
   - ใส่ Report PDF
   - บันทึก Audit Trail

7. **XDS Repository / จัดเก็บใน XDS Repository**
   - ส่งไปยัง Regional/National Repository
   - ลงทะเบียนใน XDS Registry
   - เปิดให้สถานพยาบาลอื่นค้นหาได้

---

### 7. Archive Flow / Flow การเก็บถาวร

```
┌─────────────────┐
│  Archive        │
│  Policy Check   │
│  (Scheduled)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Identify       │
│  Studies for    │
│  Archival       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check          │
│  Retention      │
│  Policy         │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Archive│ │Keep  │
│       │ │Online│
└──┬───┘  └──┬───┘
   │         │
   │         └──► No Action
   │
   ▼
┌─────────────────┐
│  Compress       │
│  DICOM Data     │
│  (Lossless)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Transfer to    │
│  Nearline/      │
│  Offline Storage│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify         │
│  Archive        │
│  Integrity      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update         │
│  Database       │
│  Location       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Purge from     │
│  Online Storage │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Archive Policy Check / ตรวจสอบนโยบายการเก็บถาวร**
   - รัน Scheduled Job (เช่น ทุกคืน)
   - ตรวจสอบ Age-based Rules
   - ตรวจสอบ Storage Utilization

2. **Identify Studies for Archival / ระบุ Study สำหรับเก็บถาวร**
   - Studies เก่ากว่า 30 วัน → Nearline
   - Studies เก่ากว่า 1 ปี → Offline
   - Studies เก่ากว่า 7 ปี → Evaluate Deletion

3. **Check Retention Policy / ตรวจสอบนโยบายการเก็บรักษา**
   - Mammography: เก็บตลอดชีวิต
   - Pediatric: เก็บจนอายุ 28 ปี
   - General: เก็บ 7-10 ปี (ตามกฎหมาย)

4. **Compress DICOM Data / บีบอัดข้อมูล DICOM**
   - ใช้ Lossless JPEG2000
   - ลดขนาด 40-60%
   - ตรวจสอบ Compression Integrity

5. **Transfer to Nearline/Offline Storage / ย้ายไป Storage ระดับต่ำ**
   - Nearline: Tape Library / Cloud Cold Storage
   - Offline: LTO Tape / AWS Glacier
   - บันทึก Storage Location

6. **Verify Archive Integrity / ตรวจสอบความสมบูรณ์**
   - คำนวณ Checksum
   - ทดสอบ Retrieve Sample
   - บันทึก Verification Log

7. **Update Database Location / อัปเดตตำแหน่งใน Database**
   - อัปเดต Storage Location Flag
   - บันทึก Archive Date
   - เก็บ Retrieval Path

8. **Purge from Online Storage / ลบจาก Online Storage**
   - ลบ Pixel Data จาก Online
   - เก็บ Metadata ไว้สำหรับค้นหา
   - บันทึก Purge Log

---

## 📝 Notes / หมายเหตุ

### Compliance & Standards / มาตรฐานที่เกี่ยวข้อง

- **DICOM**: มาตรฐานหลักสำหรับ Medical Imaging
- **IHE Profiles**: XDS-I, PIR, SWF, KIN
- **HL7/FHIR**: สำหรับ Integration กับ EMR
- **HIPAA**: การป้องกันข้อมูลผู้ป่วย
- **FDA 21 CFR Part 11**: Electronic Records & Signatures

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- ใช้ Streaming Protocol สำหรับ Large Studies (CT 3000+ slices)
- ใช้ Progressive Loading สำหรับ Web Viewer
- ใช้ Prefetching สำหรับ Prior Studies
- ใช้ GPU Acceleration สำหรับ 3D Rendering
- ใช้ CDN สำหรับ Multi-site Distribution

### Security Considerations / ข้อควรพิจารณาด้านความปลอดภัย

- เข้ารหัส DICOM Data ทั้ง At-rest และ In-transit (TLS)
- ใช้ Role-based Access Control (RBAC)
- บันทึก Audit Trail ทุก Access (ATNA)
- De-identify ข้อมูลสำหรับ Research/Teaching
- ป้องกัน PHI Leakage

### Disaster Recovery / การกู้คืนจากภัยพิบัติ

- Replicate ไปยัง Off-site Location
- RPO (Recovery Point Objective): ≤ 1 ชั่วโมง
- RTO (Recovery Time Objective): ≤ 4 ชั่วโมง
- ทดสอบ Recovery Plan ทุก 6 เดือน

---

**Last Updated:** February 24, 2026
