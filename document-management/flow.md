# Document Management System (DMS) Flow / Flow ระบบจัดการเอกสาร

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ Document Management System (DMS) ครอบคลุมกระบวนการอัปโหลดเอกสาร Version Control, Approval Workflow, การค้นหา, Access Control, Archive & Retention, Collaboration และ Template Management รองรับ OCR, E-Signature และ Compliance (ISO 27001)

---

## 🔄 Core Flows / Flow หลัก

### 1. Document Upload Flow / Flow การอัปโหลดเอกสาร

```
┌─────────────────────────────────────────┐
│  Upload Method:                         │
│  ┌──────┐ ┌──────┐ ┌──────┐ ┌───────┐ │
│  │Drag &│ │Browse│ │Scan  │ │Email  │ │
│  │Drop  │ │Files │ │Paper │ │Attach │ │
│  └──┬───┘ └──┬───┘ └──┬───┘ └──┬────┘ │
│     └────────┴────────┴────────┘       │
└────────────────┬────────────────────────┘
                 │
                 ▼
┌─────────────────┐
│  Validate File  │
│  - Size Limit   │
│  - File Type    │
│  - Virus Scan   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Reject + Error Message
   │
   ▼
┌─────────────────┐
│  OCR Processing │
│  (if Scanned /  │
│   Image-based)  │
│  - Text Extract │
│  - Language     │
│    Detection    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Metadata       │
│  Extraction     │
│  - Auto-Detect  │
│    Title        │
│  - Auto-Detect  │
│    Date         │
│  - Auto-Detect  │
│    Author       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Manual Metadata│
│  Enhancement    │
│  - Category     │
│  - Tags         │
│  - Description  │
│  - Expiry Date  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Categorize     │
│  Document       │
│  - Department   │
│  - Doc Type     │
│  - Folder       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Index for      │
│  Search         │
│  - Full-Text    │
│  - Metadata     │
│  - Tags         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Store Document │
│  - Object       │
│    Storage      │
│  - Version = 1  │
│  - Generate     │
│    Thumbnail    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Access     │
│  Permissions    │
│  (Inherit from  │
│   Folder or     │
│   Custom)       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Upload Method / วิธีอัปโหลด**
   - Drag & Drop: ลากไฟล์วาง
   - Browse: เลือกจาก Computer
   - Scan Paper: สแกนเอกสารกระดาษ
   - Email Attachment: ส่งเข้า Email ที่กำหนด → สร้างเอกสารอัตโนมัติ
   - Bulk Upload: อัปโหลดหลายไฟล์พร้อมกัน

2. **Validate File / ตรวจสอบไฟล์**
   - Size Limit: ตรวจขนาดไม่เกินกำหนด (เช่น 500MB)
   - File Type: ตรวจนามสกุลที่อนุญาต (PDF, DOCX, XLSX, JPG, PNG)
   - Virus Scan: สแกนมัลแวร์ (ClamAV)
   - ถ้าไม่ผ่าน → Reject พร้อมแจ้งเหตุผล

3. **OCR Processing / ประมวลผล OCR**
   - ตรวจจับว่าเป็นเอกสารสแกน/รูปภาพ
   - Extract Text ด้วย OCR Engine (Tesseract / Google Vision)
   - ตรวจจับภาษา (ไทย/อังกฤษ/อื่นๆ)
   - สร้าง Searchable PDF

4. **Metadata Extraction / ดึง Metadata อัตโนมัติ**
   - Auto-Detect Title จากชื่อไฟล์หรือเนื้อหา
   - Auto-Detect Date จากเนื้อหาเอกสาร
   - Auto-Detect Author จาก File Properties
   - Extract Page Count, File Size

5. **Manual Metadata Enhancement / เพิ่ม Metadata เอง**
   - เลือก Category (สัญญา, ใบเสร็จ, รายงาน)
   - เพิ่ม Tags สำหรับค้นหา
   - เขียน Description
   - กำหนด Expiry Date (ถ้ามี)

6. **Categorize Document / จัดหมวดหมู่**
   - เลือก Department (การเงิน, HR, กฎหมาย)
   - เลือก Document Type (Contract, Invoice, Report, Policy)
   - เลือก Folder ที่จะจัดเก็บ

7. **Index for Search / สร้าง Index**
   - Full-Text Index (Elasticsearch)
   - Metadata Index
   - Tag Index
   - รองรับค้นหาภาษาไทย

8. **Store Document / จัดเก็บเอกสาร**
   - Upload ไปยัง Object Storage (S3/MinIO)
   - Version = 1
   - Generate Thumbnail Preview
   - Encrypt at Rest

---

### 2. Version Control Flow / Flow การควบคุมเวอร์ชัน

```
┌─────────────────┐
│  User Opens     │
│  Document       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Out      │
│  Document       │
│  (Lock for      │
│   Editing)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Document       │
│  Locked         │
│  ┌────────────┐ │
│  │🔒 Editing  │ │
│  │by: User A  │ │
│  │Since: 10:30│ │
│  └────────────┘ │
│  Others = View  │
│  Only           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Edit Document  │
│  - Local Edit   │
│  - Online Edit  │
│  - Track Changes│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check In       │
│  (Upload New    │
│   Version)      │
│  - Add Change   │
│    Notes        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create New     │
│  Version        │
│  v1 → v2 → v3  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Unlock         │
│  Document       │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────┐
│  VERSION HISTORY                    │
│                                     │
│  v3 ● Current   by: User A  Today  │
│  v2 ●           by: User B  Feb 20 │
│  v1 ●           by: User A  Feb 15 │
│                                     │
│  Actions: Compare │ Rollback │ DL   │
└────────────────┬────────────────────┘
         │
         ▼
┌─────────────────┐
│  Compare        │
│  Versions       │
│  (Diff View)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Rollback       │
│  (if needed)    │
│  v3 → Restore   │
│  v1 as v4       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **User Opens Document / ผู้ใช้เปิดเอกสาร**
   - เปิดดู Preview
   - ตรวจสอบว่าถูก Lock อยู่หรือไม่
   - ตรวจสอบสิทธิ์การแก้ไข

2. **Check Out / เช็คเอาท์**
   - กด Check Out เพื่อ Lock เอกสาร
   - แสดงว่า "กำลังถูกแก้ไขโดย User A"
   - คนอื่นเปิดดูได้แต่แก้ไขไม่ได้
   - ตั้ง Auto-Unlock Timeout (เช่น 4 ชม.)

3. **Edit Document / แก้ไขเอกสาร**
   - Download แก้ไขบน Computer (Local Edit)
   - แก้ไข Online ผ่าน Web Editor
   - Track Changes: บันทึกการเปลี่ยนแปลง

4. **Check In / เช็คอิน**
   - อัปโหลดเวอร์ชันใหม่
   - เพิ่ม Change Notes (อธิบายว่าแก้อะไร)
   - ระบบสร้าง Version ใหม่อัตโนมัติ

5. **Create New Version / สร้างเวอร์ชันใหม่**
   - Version Number เพิ่มอัตโนมัติ (v1 → v2 → v3)
   - เก็บ Version เก่าทั้งหมด
   - บันทึก Who/When/What Changed

6. **Unlock Document / ปลดล็อคเอกสาร**
   - ปลดล็อคอัตโนมัติหลัง Check In
   - คนอื่นสามารถ Check Out ได้

7. **Compare Versions / เปรียบเทียบเวอร์ชัน**
   - Side-by-Side Comparison
   - Diff View: แสดงส่วนที่เปลี่ยนแปลง (เพิ่ม/ลบ/แก้)
   - รองรับ Word, PDF, Plain Text

8. **Rollback / ย้อนกลับ**
   - เลือก Version ที่ต้องการ Restore
   - Restore เป็น Version ใหม่ (ไม่ทับ Version เดิม)
   - เช่น Rollback v1 → สร้างเป็น v4

---

### 3. Approval Workflow Flow / Flow ขั้นตอนอนุมัติ

```
┌─────────────────┐
│  Submit         │
│  Document for   │
│  Approval       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select         │
│  Approval Type  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────────┐  ┌──────────┐
│Sequential│  │Parallel  │
│(One by   │  │(All at   │
│ One)     │  │ Once)    │
└──┬───────┘  └──┬───────┘
   │             │
   ▼             ▼
┌──────────┐  ┌──────────┐
│Step 1:   │  │All       │
│Manager   │  │Approvers │
│  │       │  │Review    │
│  ▼       │  │Together  │
│Step 2:   │  └──┬───────┘
│Director  │     │
│  │       │     │
│  ▼       │     │
│Step 3:   │     │
│VP        │     │
└──┬───────┘     │
   │             │
   └──────┬──────┘
          │
          ▼
┌─────────────────┐
│  Approver       │
│  Reviews        │
│  Document       │
└────────┬────────┘
         │
    ┌────┴──────────┬─────────────┐
    │               │             │
    ▼               ▼             ▼
┌──────────┐  ┌──────────┐  ┌──────────┐
│Approve   │  │Reject    │  │Request   │
│          │  │          │  │Changes   │
└──┬───────┘  └──┬───────┘  └──┬───────┘
   │             │              │
   │             │              └──► Back to Submitter
   │             │                   with Comments
   │             └──► Notify Submitter
   │                  (Rejection Reason)
   ▼
┌─────────────────┐
│  E-Signature    │
│  (Optional)     │
│  - Digital Sign │
│  - Certificate  │
│  - Timestamp    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  All Approved   │
│  ► Finalize     │
│  Document       │
│  ► Lock Version │
│  ► Notify       │
│    Stakeholders │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Submit for Approval / ส่งเพื่อขออนุมัติ**
   - เลือกเอกสารที่จะส่ง
   - เลือก Approval Workflow Template
   - เพิ่ม Notes/Comments
   - กำหนด Deadline (ถ้ามี)

2. **Select Approval Type / เลือกประเภทการอนุมัติ**
   - **Sequential**: อนุมัติทีละคนตามลำดับ (Manager → Director → VP)
   - **Parallel**: ทุกคนอนุมัติพร้อมกัน
   - **Hybrid**: ผสม Sequential + Parallel
   - **Conditional**: อนุมัติตามเงื่อนไข (เช่น วงเงิน > 1M → ต้องผ่าน VP)

3. **Approver Reviews / ผู้อนุมัติทบทวน**
   - ได้รับ Notification
   - เปิดดูเอกสาร
   - ดู Change History (ถ้ามี)
   - เพิ่ม Comments/Annotations

4. **Approve / Reject / Request Changes**
   - **Approve**: อนุมัติ → ไปคนถัดไป (Sequential) หรือ รอทุกคน (Parallel)
   - **Reject**: ปฏิเสธ + ระบุเหตุผล → แจ้งผู้ส่ง
   - **Request Changes**: ขอแก้ไข + Comments → ส่งกลับผู้ส่ง

5. **E-Signature / ลายเซ็นอิเล็กทรอนิกส์**
   - Digital Signature ด้วย Certificate
   - Draw Signature บนหน้าจอ
   - บันทึก Timestamp + IP Address
   - เก็บ Audit Trail

6. **Finalize Document / ทำให้เอกสารสมบูรณ์**
   - Lock Version (ไม่สามารถแก้ไขได้)
   - Stamp "Approved" + วันที่
   - แจ้ง Stakeholders ทั้งหมด
   - เก็บ Approval History

---

### 4. Document Search Flow / Flow การค้นหาเอกสาร

```
┌─────────────────┐
│  User Opens     │
│  Search         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Enter Search   │
│  Query          │
└────────┬────────┘
         │
    ┌────┴──────────┬─────────────┐
    │               │             │
    ▼               ▼             ▼
┌──────────┐  ┌──────────┐  ┌──────────┐
│Full-Text │  │Metadata  │  │Tag       │
│Search    │  │Filter    │  │Search    │
│(Content) │  │(Date,    │  │          │
│          │  │Type,     │  │          │
│          │  │Author)   │  │          │
└──┬───────┘  └──┬───────┘  └──┬───────┘
   │             │              │
   └──────┬──────┴──────────────┘
          │
          ▼
┌─────────────────┐
│  Apply          │
│  Permission     │
│  Filter         │
│  (Show only     │
│   accessible)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Rank Results   │
│  - Relevance    │
│  - Recency      │
│  - Popularity   │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────┐
│  SEARCH RESULTS                     │
│                                     │
│  ┌────────────────────────────────┐ │
│  │📄 Contract-ABC-2026.pdf       │ │
│  │   Category: Legal │ v3        │ │
│  │   ...matching text here...    │ │
│  │   Modified: Feb 20, 2026      │ │
│  └────────────────────────────────┘ │
│  ┌────────────────────────────────┐ │
│  │📄 Invoice-XYZ-001.pdf         │ │
│  │   Category: Finance │ v1      │ │
│  │   ...matching text here...    │ │
│  │   Modified: Feb 18, 2026      │ │
│  └────────────────────────────────┘ │
└────────────────┬────────────────────┘
         │
         ▼
┌─────────────────┐
│  Actions:       │
│  - Preview      │
│  - Download     │
│  - Share        │
│  - Save Search  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Enter Search Query / ป้อนคำค้นหา**
   - พิมพ์คำค้นหาใน Search Box
   - รองรับ Natural Language
   - Auto-Suggest ขณะพิมพ์

2. **Search Types / ประเภทการค้นหา**
   - **Full-Text Search**: ค้นหาจากเนื้อหาภายในเอกสาร (รวม OCR Text)
   - **Metadata Filter**: กรองด้วย Date, Type, Author, Category, Status
   - **Tag Search**: ค้นจาก Tags ที่กำหนด
   - **Combined**: ผสมหลายแบบ

3. **Apply Permission Filter / กรองตามสิทธิ์**
   - แสดงเฉพาะเอกสารที่ผู้ใช้มีสิทธิ์เข้าถึง
   - ไม่แสดง Confidential Documents ที่ไม่มีสิทธิ์

4. **Rank Results / จัดอันดับผลลัพธ์**
   - Relevance Score: ความเกี่ยวข้องกับคำค้น
   - Recency: เอกสารล่าสุดก่อน
   - Popularity: เอกสารที่เข้าถึงบ่อย
   - Highlight: เน้นคำที่ตรงกับ Query

5. **Search Results / ผลลัพธ์**
   - แสดง Document Title, Category, Version
   - แสดง Snippet ที่ตรงกับคำค้น
   - แสดง Modified Date
   - Faceted Navigation (กรองเพิ่มเติม)

6. **Actions / การกระทำ**
   - Preview: ดูตัวอย่างในหน้าเว็บ
   - Download: ดาวน์โหลด
   - Share: แชร์ลิงก์
   - Save Search: บันทึกเงื่อนไขค้นหาไว้ใช้ซ้ำ

---

### 5. Access Control Flow / Flow การควบคุมสิทธิ์เข้าถึง

```
┌─────────────────┐
│  Document /     │
│  Folder Created │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Base       │
│  Permission     │
│  - Inherit from │
│    Parent Folder│
│  - Custom       │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────────┐
│  PERMISSION MATRIX                      │
│                                         │
│  Role      │ View │ Edit │ Download │   │
│  ──────────┼──────┼──────┼──────────│   │
│  Owner     │  ✓   │  ✓   │    ✓     │   │
│  Editor    │  ✓   │  ✓   │    ✓     │   │
│  Viewer    │  ✓   │  ✗   │    ✓     │   │
│  Restricted│  ✓   │  ✗   │    ✗     │   │
│                                         │
│  + Share / Delete / Manage Permissions  │
└────────────────┬────────────────────────┘
         │
         ▼
┌─────────────────┐
│  Share Document │
│  - Internal     │
│    User/Group   │
│  - External     │
│    Share Link   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────────┐  ┌──────────┐
│Internal  │  │External  │
│Share     │  │Share Link│
└──┬───────┘  └──┬───────┘
   │             │
   │             └──► Set Options:
   │                  - Password
   │                  - Expiry Date
   │                  - View Only
   │                  - Download Allow
   ▼
┌─────────────────┐
│  Set Permission │
│  Level for      │
│  Shared User    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Audit Log      │
│  - Who Accessed  │
│  - When          │
│  - What Action   │
│  - IP Address    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Set Base Permission / กำหนดสิทธิ์พื้นฐาน**
   - Inherit: สืบทอดสิทธิ์จาก Folder ที่อยู่
   - Custom: กำหนดสิทธิ์เฉพาะเอกสาร
   - Override: แก้ไขสิทธิ์ที่สืบทอดมา

2. **Permission Levels / ระดับสิทธิ์**
   - Owner: สิทธิ์ทั้งหมด + จัดการสิทธิ์
   - Editor: ดู + แก้ไข + ดาวน์โหลด
   - Viewer: ดู + ดาวน์โหลด
   - Restricted: ดูอย่างเดียว (ไม่ดาวน์โหลด)

3. **Internal Share / แชร์ภายใน**
   - เลือก User หรือ Group
   - กำหนด Permission Level
   - ส่ง Notification

4. **External Share Link / แชร์ลิงก์ภายนอก**
   - สร้าง Share Link
   - ตั้ง Password Protection
   - ตั้ง Expiry Date
   - จำกัด View Only / Allow Download
   - จำกัดจำนวนครั้งที่เปิดดู

5. **Audit Log / บันทึกการตรวจสอบ**
   - บันทึกทุก Access (ใครเข้าดู, เมื่อไร)
   - บันทึกทุก Action (ดาวน์โหลด, แก้ไข, แชร์)
   - บันทึก IP Address
   - เก็บ Audit Trail สำหรับ Compliance

---

### 6. Archive & Retention Flow / Flow การจัดเก็บถาวรและเก็บรักษา

```
┌─────────────────┐
│  Define         │
│  Retention      │
│  Policy         │
│  - By Doc Type  │
│  - By Category  │
│  - By Regulation│
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────────┐
│  RETENTION RULES                        │
│                                         │
│  Doc Type    │ Retain  │ After Action   │
│  ────────────┼─────────┼───────────     │
│  Contract    │ 10 years│ Archive        │
│  Invoice     │ 7 years │ Archive        │
│  Email       │ 3 years │ Purge          │
│  Draft       │ 1 year  │ Purge          │
│  Legal Hold  │ ∞       │ Never Delete   │
└────────────────┬────────────────────────┘
         │
         ▼
┌─────────────────┐
│  Auto-Scan      │
│  Documents      │
│  (Daily Job)    │
│  Check Expiry   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Document       │
│  Retention      │
│  Period Expired │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Legal    │
│  Hold           │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│No    │  │Legal Hold│
│Hold  │  │Active    │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Keep Document
   │              (Override Retention)
   ▼
┌─────────────────┐
│  Notify Owner   │
│  / Admin        │
│  (Pending       │
│   Action)       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────────┐  ┌──────────┐
│Archive   │  │Purge     │
│(Move to  │  │(Delete   │
│Cold      │  │Permanent)│
│Storage)  │  └──┬───────┘
└──┬───────┘     │
   │             └──► Generate
   │                  Destruction
   │                  Certificate
   ▼
┌─────────────────┐
│  Archived       │
│  Document       │
│  - Searchable   │
│  - Read Only    │
│  - Cheaper      │
│    Storage      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Compliance     │
│  Report         │
│  - Retention    │
│    Status       │
│  - Destruction  │
│    Log          │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Define Retention Policy / กำหนดนโยบายการเก็บรักษา**
   - กำหนดตาม Document Type (สัญญา 10 ปี, ใบแจ้งหนี้ 7 ปี)
   - กำหนดตาม Category
   - กำหนดตาม Regulation (กฎหมายบัญชี, PDPA)

2. **Auto-Scan Documents / สแกนอัตโนมัติ**
   - ทำ Daily Job ตรวจสอบเอกสารที่หมดอายุ
   - เปรียบเทียบ Created Date + Retention Period
   - สร้างรายการเอกสารที่ต้องดำเนินการ

3. **Check Legal Hold / ตรวจสอบ Legal Hold**
   - ตรวจว่าเอกสารอยู่ภายใต้ Legal Hold หรือไม่
   - Legal Hold = ห้ามลบเด็ดขาด (คดีความ, การตรวจสอบ)
   - ถ้ามี Legal Hold → ข้าม ไม่ทำอะไร

4. **Notify Owner / แจ้งเจ้าของเอกสาร**
   - แจ้งผ่าน Email/Notification
   - ให้ Review ก่อนดำเนินการ
   - กำหนดระยะเวลาตอบกลับ

5. **Archive / จัดเก็บถาวร**
   - ย้ายไป Cold Storage (ค่าจัดเก็บถูกกว่า)
   - ยังค้นหาได้ (แต่ Access ช้ากว่า)
   - Read Only (ไม่สามารถแก้ไข)

6. **Purge / ลบถาวร**
   - ลบเอกสารอย่างถาวร (Unrecoverable)
   - สร้าง Destruction Certificate
   - บันทึกใน Audit Log

7. **Compliance Report / รายงาน Compliance**
   - สรุปสถานะ Retention
   - รายการเอกสารที่ลบ
   - Legal Hold Status
   - Audit Trail

---

### 7. Collaboration Flow / Flow การทำงานร่วมกัน

```
┌─────────────────┐
│  Open Document  │
│  for            │
│  Collaboration  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Real-time      │
│  Co-Editing     │
│  ┌────────────┐ │
│  │User A: █   │ │
│  │User B:  █  │ │
│  │User C:   █ │ │
│  │(Cursors)   │ │
│  └────────────┘ │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add Comments   │
│  - Highlight    │
│    Text         │
│  - Add Note     │
│  - Thread       │
│    Discussion   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add Annotations│
│  - Highlight    │
│  - Underline    │
│  - Strikethrough│
│  - Drawing      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  @Mention User  │
│  - Notify in    │
│    Comment      │
│  - Assign Task  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Activity Feed  │
│  - Who edited   │
│  - Who commented│
│  - Who viewed   │
│  - Timeline     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Resolve        │
│  Comments       │
│  / Mark Done    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Real-time Co-Editing / แก้ไขร่วมกันแบบเรียลไทม์**
   - หลายคนแก้ไขพร้อมกัน (OT/CRDT Algorithm)
   - แสดง Cursor ของแต่ละคนด้วยสีต่างกัน
   - Auto-Save ทุก Change
   - Conflict Resolution อัตโนมัติ

2. **Add Comments / เพิ่มความเห็น**
   - ไฮไลท์ข้อความแล้วเพิ่ม Comment
   - ตอบกลับ Comment ได้ (Thread)
   - Resolve Comment เมื่อจัดการแล้ว

3. **Add Annotations / เพิ่ม Annotations**
   - Highlight: ไฮไลท์สีต่างๆ
   - Underline / Strikethrough
   - Drawing: วาดลงบนเอกสาร (สำหรับ PDF)
   - Sticky Note: เพิ่มโน้ต

4. **@Mention User / แท็กผู้ใช้**
   - พิมพ์ @ แล้วเลือกผู้ใช้
   - ส่ง Notification ให้คนที่ถูกแท็ก
   - สามารถ Assign Task จาก Comment

5. **Activity Feed / ฟีดกิจกรรม**
   - แสดงประวัติกิจกรรมทั้งหมด
   - ใครแก้ไขเมื่อไร
   - ใคร Comment เมื่อไร
   - ใครดูเมื่อไร

6. **Resolve Comments / จัดการ Comments**
   - Resolve: ปิด Comment ที่จัดการแล้ว
   - Re-open: เปิดใหม่ถ้ายังไม่เสร็จ

---

### 8. Template Flow / Flow เทมเพลตเอกสาร

```
┌─────────────────┐
│  Create         │
│  Template       │
│  - From Scratch │
│  - From Existing│
│    Document     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Design Template│
│  - Layout       │
│  - Branding     │
│  - Placeholders │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define         │
│  Variables      │
│  {{company}}    │
│  {{date}}       │
│  {{client_name}}│
│  {{amount}}     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Merge      │
│  Field Rules    │
│  - Required     │
│  - Optional     │
│  - Auto-Fill    │
│  - Conditional  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Publish        │
│  Template       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  User Selects   │
│  Template       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Fill Variables │
│  - Manual Input │
│  - CRM Data     │
│  - Database     │
│    Lookup       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auto-Generate  │
│  Document       │
│  (Merge Fields) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review & Edit  │
│  Generated      │
│  Document       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Save as New    │
│  Document       │
│  (or Send to    │
│   Approval)     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Template / สร้างเทมเพลต**
   - สร้างจากศูนย์
   - สร้างจากเอกสารที่มีอยู่ (Save as Template)
   - Clone จาก Template อื่น

2. **Design Template / ออกแบบเทมเพลต**
   - กำหนด Layout
   - เพิ่ม Company Branding (Logo, Colors, Fonts)
   - กำหนด Placeholder สำหรับเนื้อหาที่เปลี่ยนแปลง

3. **Define Variables / กำหนดตัวแปร**
   - {{company}}: ชื่อบริษัท
   - {{date}}: วันที่
   - {{client_name}}: ชื่อลูกค้า
   - {{amount}}: จำนวนเงิน
   - {{contract_period}}: ระยะสัญญา

4. **Set Merge Field Rules / กำหนดกฎ Merge Fields**
   - Required: ต้องกรอก
   - Optional: กรอกหรือไม่ก็ได้
   - Auto-Fill: กรอกอัตโนมัติจาก Source Data
   - Conditional: แสดง/ซ่อนตามเงื่อนไข

5. **Publish Template / เผยแพร่เทมเพลต**
   - ทำให้ Template พร้อมใช้งาน
   - กำหนดสิทธิ์ใครใช้ได้
   - จัดหมวดหมู่ (สัญญา, ใบเสนอราคา, รายงาน)

6. **Fill Variables / กรอกตัวแปร**
   - กรอกด้วยมือ
   - ดึงจาก CRM (ข้อมูลลูกค้า)
   - ดึงจาก Database (ข้อมูลอื่นๆ)
   - Batch Generate: สร้างหลายเอกสารพร้อมกัน

7. **Auto-Generate Document / สร้างเอกสารอัตโนมัติ**
   - Merge Fields กับ Data
   - สร้าง Document ใหม่ (PDF/DOCX)
   - รวม Conditional Sections

8. **Review & Save / ทบทวนและบันทึก**
   - ตรวจสอบเอกสารที่สร้าง
   - แก้ไขเพิ่มเติม (ถ้าจำเป็น)
   - บันทึกเป็น Document ใหม่
   - ส่งเข้า Approval Workflow (ถ้าจำเป็น)

---

## 📝 Notes / หมายเหตุ

### OCR Capabilities / ความสามารถ OCR

- รองรับภาษาไทยและอังกฤษ
- ความแม่นยำ > 95% สำหรับเอกสารคุณภาพดี
- รองรับ Handwriting Recognition (ความแม่นยำต่ำกว่า)
- Auto-Rotate & Deskew สำหรับเอกสารเอียง

### E-Signature Compliance / การปฏิบัติตาม E-Signature

- รองรับ พ.ร.บ. ว่าด้วยธุรกรรมทางอิเล็กทรอนิกส์
- Certificate-based Digital Signature
- Timestamp Authority (TSA)
- Audit Trail สมบูรณ์

### Compliance Standards / มาตรฐาน Compliance

- ISO 27001: Information Security
- PDPA: Personal Data Protection Act
- SOX: Sarbanes-Oxley (สำหรับบริษัทจดทะเบียน)
- HIPAA: สำหรับเอกสารทางการแพทย์

### Storage Strategy / กลยุทธ์การจัดเก็บ

- Hot Storage: เอกสารที่ใช้บ่อย (SSD/NVMe)
- Warm Storage: เอกสารที่ใช้น้อย (HDD/Standard)
- Cold Storage: Archive (S3 Glacier / Tape)
- ใช้ Lifecycle Policy ย้ายอัตโนมัติ

### Integration Points / จุดเชื่อมต่อ

- **Office 365 / Google Workspace**: แก้ไขเอกสารออนไลน์
- **CRM**: ดึงข้อมูลลูกค้าสำหรับ Template
- **ERP**: เชื่อมใบแจ้งหนี้, ใบสั่งซื้อ
- **Email**: รับ/ส่งเอกสารผ่าน Email
- **E-Signature**: DocuSign, Adobe Sign

### Performance Optimization / การเพิ่มประสิทธิภาพ

- ใช้ Elasticsearch สำหรับ Full-Text Search
- ใช้ CDN สำหรับ Thumbnail Preview
- ใช้ Background Jobs สำหรับ OCR Processing
- ใช้ Object Storage สำหรับ Scalable File Storage
- ใช้ WebSocket สำหรับ Real-time Co-Editing
- ใช้ Redis Cache สำหรับ Permission Check

---

**Last Updated:** February 24, 2026
