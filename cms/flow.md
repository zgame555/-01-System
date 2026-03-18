# CMS System Flow / Flow ระบบจัดการเนื้อหา (Content Management System)

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ CMS ครอบคลุมกระบวนการสำคัญต่างๆ ตั้งแต่การสร้างเนื้อหา การอนุมัติ การจัดการสื่อ การเผยแพร่ การจัดการเวอร์ชัน การรองรับหลายภาษา การจัดการเทมเพลต การค้นหา เนื้อหาจากผู้ใช้ และการวิเคราะห์เนื้อหา

---

## 🔄 Core Flows / Flow หลัก

### 1. Content Creation Flow / Flow การสร้างเนื้อหา

```
┌─────────────────┐
│  Select Content │
│  Type           │
│  (Article/Page) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Open Rich Text │
│  Editor         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Write Content  │
│  (Title, Body)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Upload Media   │
│  (Images/Video) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign         │
│  Categories     │
│  & Tags         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Fill SEO Meta  │
│  (Title, Desc,  │
│   OG Tags)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Featured   │
│  Image &        │
│  Excerpt        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auto-generate  │
│  URL Slug       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Save as Draft  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Select Content Type / เลือกประเภทเนื้อหา**
   - เลือกประเภท (Article, Page, Blog Post, Landing Page, Custom Post Type)
   - ระบบโหลดฟอร์มและ Fields ตามประเภทที่เลือก
   - กำหนด Content Schema ที่เกี่ยวข้อง

2. **Open Rich Text Editor / เปิดเครื่องมือแก้ไขเนื้อหา**
   - โหลด WYSIWYG Editor (เช่น TinyMCE, CKEditor, Tiptap, ProseMirror)
   - แสดง Toolbar สำหรับจัดรูปแบบ (Bold, Italic, Heading, List, Link, Table)
   - รองรับ Markdown Mode สำหรับ Technical Content
   - รองรับ Block Editor (แบบ Gutenberg / Notion)

3. **Write Content / เขียนเนื้อหา**
   - เขียน Title (ชื่อบทความ)
   - เขียน Body Content (เนื้อหาหลัก)
   - Auto-save ทุก 30 วินาที
   - แสดง Word Count และ Reading Time

4. **Upload Media / อัปโหลดสื่อ**
   - อัปโหลดรูปภาพ (JPEG, PNG, WebP, SVG)
   - อัปโหลดวิดีโอ (MP4, WebM)
   - Drag & Drop ลงในเนื้อหาได้โดยตรง
   - ระบุ Alt Text สำหรับ Accessibility

5. **Assign Categories & Tags / กำหนดหมวดหมู่และแท็ก**
   - เลือก Category (Primary + Secondary)
   - เพิ่ม Tags (สร้างใหม่ หรือเลือกจากที่มีอยู่)
   - กำหนด Content Taxonomy

6. **Fill SEO Meta / กรอกข้อมูล SEO**
   - กรอก SEO Title (แนะนำ 50-60 ตัวอักษร)
   - กรอก Meta Description (แนะนำ 150-160 ตัวอักษร)
   - กำหนด Open Graph Tags (og:title, og:description, og:image)
   - ตรวจสอบ SEO Score แบบ Real-time
   - กรอก Focus Keyword

7. **Set Featured Image & Excerpt / กำหนดภาพหลักและข้อความสรุป**
   - เลือก Featured Image
   - เขียน Excerpt (ข้อความสรุปสั้นๆ)
   - Preview Card สำหรับ Social Sharing

8. **Auto-generate URL Slug / สร้าง URL Slug อัตโนมัติ**
   - สร้าง Slug จาก Title อัตโนมัติ
   - ลบอักขระพิเศษ, แทนที่ช่องว่างด้วย hyphen
   - ตรวจสอบ Slug ซ้ำ (append `-2`, `-3` ถ้าซ้ำ)
   - อนุญาตให้แก้ไข Slug เอง

9. **Save as Draft / บันทึกเป็นแบบร่าง**
   - บันทึกเนื้อหาพร้อม Status = `draft`
   - สร้าง Version แรก (v1)
   - บันทึก Author และ Timestamp

---

### 2. Content Workflow / Approval Flow / Flow กระบวนการอนุมัติเนื้อหา

```
┌─────────────────┐
│  Author Creates │
│  Content        │
│  (Status:Draft) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Submit for     │
│  Review         │
│  (Status:       │
│   Pending)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Editor         │
│  Reviews        │
│  Content        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Approve│ │Reject│
└──┬───┘  └──┬───┘
   │         │
   │         ▼
   │  ┌─────────────────┐
   │  │  Add Rejection  │
   │  │  Comment        │
   │  └────────┬────────┘
   │           │
   │           ▼
   │  ┌─────────────────┐
   │  │  Return to      │
   │  │  Author         │
   │  │  (Status:Draft) │
   │  └────────┬────────┘
   │           │
   │           └──► Author Revises ──► Re-submit
   │
   ▼
┌─────────────────┐
│  Senior Editor  │
│  Final Approve  │
│  (Optional)     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Approve│ │Reject│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Return to Editor
   │
   ▼
┌─────────────────┐
│  Content        │
│  Approved       │
│  (Status:       │
│   Approved)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Publish or     │
│  Schedule       │
│  (Status:       │
│   Published/    │
│   Scheduled)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Save Revision  │
│  History        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Author Creates Content / ผู้เขียนสร้างเนื้อหา**
   - สร้างเนื้อหาในสถานะ `draft`
   - แก้ไขได้ไม่จำกัดครั้ง
   - เฉพาะ Author เท่านั้นที่เห็น Draft

2. **Submit for Review / ส่งเพื่อตรวจสอบ**
   - เปลี่ยน Status เป็น `pending_review`
   - ส่ง Notification ไปยัง Editor
   - บันทึก Submission Timestamp
   - Lock เนื้อหาไม่ให้ Author แก้ไข (จนกว่าจะ Reject)

3. **Editor Reviews Content / Editor ตรวจสอบเนื้อหา**
   - ตรวจสอบความถูกต้องของเนื้อหา
   - ตรวจสอบ Grammar & Style
   - ตรวจสอบ SEO Optimization
   - ตรวจสอบ Media & Links

4. **Approve / อนุมัติ**
   - เปลี่ยน Status เป็น `approved`
   - ส่ง Notification กลับไปยัง Author
   - บันทึก Reviewer และ Timestamp

5. **Reject with Comment / ปฏิเสธพร้อมความเห็น**
   - เพิ่ม Rejection Comment อธิบายเหตุผล
   - เปลี่ยน Status กลับเป็น `draft`
   - ส่ง Notification พร้อมเหตุผลกลับไปยัง Author
   - Author แก้ไขแล้วส่งกลับมาใหม่ได้

6. **Senior Editor Final Approve / บรรณาธิการอาวุโสอนุมัติ** (ถ้ามีหลาย Level)
   - ใช้สำหรับเนื้อหาที่สำคัญหรือ Sensitive
   - ตรวจสอบ Legal & Compliance
   - อนุมัติ/ปฏิเสธขั้นสุดท้าย

7. **Publish or Schedule / เผยแพร่หรือตั้งเวลา**
   - เลือกเผยแพร่ทันที หรือ ตั้งเวลาเผยแพร่
   - บันทึก Published Timestamp

8. **Save Revision History / บันทึกประวัติการแก้ไข**
   - สร้าง Version ใหม่เมื่อมีการเปลี่ยนแปลง
   - บันทึก Reviewer Comments
   - เก็บ Full Audit Trail

---

### 3. Media Management Flow / Flow การจัดการสื่อ

```
┌─────────────────┐
│  Upload Media   │
│  (Image/Video/  │
│   Document)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate File  │
│  (Type, Size,   │
│   Dimensions)   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Return Error
   │              (File too large /
   │               Invalid type)
   │
   ▼
┌─────────────────┐
│  Image Resize   │
│  & Optimize     │
│  (Thumbnail,    │
│   Medium, Large)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Convert to     │
│  WebP / AVIF    │
│  (Modern Format)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Upload to      │
│  Cloud Storage  │
│  (S3/GCS)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  CDN            │
│  Distribution   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Extract & Save │
│  Metadata       │
│  (EXIF, Alt,    │
│   Caption)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add to Media   │
│  Library        │
│  (Searchable)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Return Media   │
│  URL & ID       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Upload Media / อัปโหลดสื่อ**
   - รับไฟล์จากผู้ใช้ (Drag & Drop / File Browser)
   - รองรับ Bulk Upload หลายไฟล์พร้อมกัน
   - รองรับ Image, Video, Audio, PDF, Document

2. **Validate File / ตรวจสอบไฟล์**
   - ตรวจสอบ File Type (MIME type + Extension)
   - ตรวจสอบ File Size (ตั้งค่า max ได้ เช่น 10MB สำหรับ Image, 500MB สำหรับ Video)
   - ตรวจสอบ Dimensions (ความกว้าง × สูง)
   - Scan Malware (ถ้าเปิดใช้)

3. **Image Resize & Optimize / ปรับขนาดและลดขนาดรูปภาพ**
   - สร้าง Thumbnail (150×150)
   - สร้าง Medium (600×400)
   - สร้าง Large (1200×800)
   - บีบอัดโดยไม่เสียคุณภาพ (Lossy/Lossless Compression)
   - ใช้ Sharp / ImageMagick

4. **Convert to Modern Format / แปลงเป็นรูปแบบสมัยใหม่**
   - แปลงเป็น WebP (รองรับ Browser ใหม่)
   - แปลงเป็น AVIF (ถ้ารองรับ)
   - เก็บ Original ไว้สำหรับ Fallback

5. **Upload to Cloud Storage / อัปโหลดไปยัง Cloud Storage**
   - อัปโหลดไปยัง AWS S3 / Google Cloud Storage / MinIO
   - ตั้งค่า Access Control (Public / Private)
   - กำหนด Storage Path (e.g., `/media/2026/02/filename.webp`)

6. **CDN Distribution / กระจายผ่าน CDN**
   - Push ไปยัง CDN (CloudFront / CloudFlare / Fastly)
   - กำหนด Cache Headers (max-age, ETag)
   - สร้าง CDN URL

7. **Extract & Save Metadata / ดึงและบันทึก Metadata**
   - ดึง EXIF Data (GPS, Camera, Date)
   - ลบ EXIF ที่ละเอียดอ่อน (GPS Location)
   - บันทึก Alt Text, Caption, Credit
   - บันทึก File Size, Dimensions, Format

8. **Add to Media Library / เพิ่มเข้า Media Library**
   - บันทึกลง Database
   - สร้าง Index สำหรับค้นหา
   - จัดกลุ่มตาม Folder / Album
   - ใส่ Tags ให้ Media

9. **Return Media URL & ID / ส่งคืน URL และ ID**
   - ส่งคืน Media ID สำหรับอ้างอิง
   - ส่งคืน URL แต่ละขนาด (thumbnail, medium, large, original)
   - ส่งคืน CDN URL

---

### 4. Content Publishing Flow / Flow การเผยแพร่เนื้อหา

```
┌─────────────────┐
│  Content        │
│  Approved       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Now   │  │Schedule  │
│Publish│  │Later     │
└──┬───┘  └──┬───────┘
   │         │
   │         ▼
   │  ┌─────────────────┐
   │  │  Set Publish     │
   │  │  Date & Time     │
   │  └────────┬────────┘
   │           │
   │           ▼
   │  ┌─────────────────┐
   │  │  Add to         │
   │  │  Schedule Queue  │
   │  │  (Status:        │
   │  │   Scheduled)     │
   │  └────────┬────────┘
   │           │
   │           ▼
   │  ┌─────────────────┐
   │  │  Cron Job       │
   │  │  Triggers at    │
   │  │  Scheduled Time │
   │  └────────┬────────┘
   │           │
   ├───────────┘
   │
   ▼
┌─────────────────┐
│  Generate       │
│  URL Slug       │
│  (if not set)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Build &        │
│  Render Page    │
│  (SSG/SSR)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Invalidate     │
│  CDN Cache      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Sitemap │
│  & RSS Feed     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send           │
│  Notifications  │
│  (Email/Push/   │
│   Social)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Content Live   │
│  (Status:       │
│   Published)    │
└─────────────────┘

─── Unpublish / Archive ───

┌─────────────────┐
│  Select Content │
│  to Unpublish   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Unpub │  │Archive│
│lish  │  │       │
└──┬───┘  └──┬───┘
   │         │
   │         ▼
   │  ┌─────────────────┐
   │  │  Move to        │
   │  │  Archive        │
   │  │  (Status:       │
   │  │   Archived)     │
   │  └─────────────────┘
   │
   ▼
┌─────────────────┐
│  Set Status     │
│  = Draft        │
│  Remove from    │
│  Public         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Setup 301      │
│  Redirect       │
│  (Optional)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Invalidate     │
│  CDN Cache      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Content Approved / เนื้อหาได้รับการอนุมัติ**
   - เนื้อหาผ่าน Workflow Approval แล้ว
   - พร้อมสำหรับการเผยแพร่

2. **Immediate Publish / เผยแพร่ทันที**
   - เปลี่ยน Status เป็น `published`
   - ตั้ง `publishedAt` = Now
   - เนื้อหาเข้าถึงได้ทันที

3. **Schedule Publish / ตั้งเวลาเผยแพร่**
   - กำหนด Publish Date & Time (Timezone-aware)
   - เปลี่ยน Status เป็น `scheduled`
   - เพิ่มลง Schedule Queue
   - Cron Job / Scheduler ตรวจสอบทุกนาที
   - เมื่อถึงเวลา → Trigger Publish

4. **Generate URL Slug / สร้าง URL Slug**
   - สร้าง Slug จาก Title ถ้ายังไม่ได้ตั้ง
   - ตรวจสอบว่า Slug ไม่ซ้ำ
   - รูปแบบ: `/blog/my-article-title` หรือ `/blog/2026/02/my-article`

5. **Build & Render Page / สร้างและ Render หน้า**
   - SSG (Static Site Generation): สร้าง HTML ล่วงหน้า
   - SSR (Server-Side Rendering): Render เมื่อมี Request
   - ISR (Incremental Static Regeneration): สร้างใหม่เป็นระยะ

6. **Invalidate CDN Cache / ล้าง Cache CDN**
   - Purge Cache สำหรับ URL ที่เปลี่ยนแปลง
   - Purge Cache สำหรับ Index Pages
   - Purge Cache สำหรับ RSS Feed

7. **Update Sitemap & RSS Feed / อัปเดต Sitemap และ RSS**
   - สร้าง/อัปเดต `sitemap.xml`
   - อัปเดต RSS/Atom Feed
   - Ping Search Engines (Google, Bing)

8. **Send Notifications / ส่งการแจ้งเตือน**
   - ส่ง Email Newsletter ถ้า Subscriber มี
   - ส่ง Push Notification
   - Auto-share ไปยัง Social Media (Facebook, Twitter/X, LinkedIn)

9. **Content Live / เนื้อหาเผยแพร่แล้ว**
   - เนื้อหาเข้าถึงได้จาก Public URL
   - เริ่มเก็บ Analytics

10. **Unpublish / ถอนการเผยแพร่**
    - เปลี่ยน Status กลับเป็น `draft`
    - ลบออกจาก Public Access
    - ตั้ง 301 Redirect ไปหน้าอื่น (ป้องกัน 404)
    - ล้าง CDN Cache

11. **Archive / เก็บถาวร**
    - เปลี่ยน Status เป็น `archived`
    - ลบออกจาก Public Access
    - เก็บไว้ใน Archive สำหรับอ้างอิง

---

### 5. Content Versioning Flow / Flow การจัดการเวอร์ชันเนื้อหา

```
┌─────────────────┐
│  Author Edits   │
│  Content        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auto-save      │
│  Current State  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Click "Save"   │
│  or "Publish"   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create New     │
│  Version        │
│  (v1, v2, v3..) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Store Snapshot  │
│  (Full Content  │
│   + Metadata)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Version        │
│  History List   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│View  │  │Compare   │
│Version│  │Versions  │
└──┬───┘  └──┬───────┘
   │         │
   │         ▼
   │  ┌─────────────────┐
   │  │  Side-by-Side   │
   │  │  Diff View      │
   │  │  (Highlight     │
   │  │   Changes)      │
   │  └─────────────────┘
   │
   ▼
┌─────────────────┐
│  Rollback to    │
│  Version?       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Yes   │  │No    │
└──┬───┘  └──────┘
   │
   ▼
┌─────────────────┐
│  Restore        │
│  Selected       │
│  Version        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create New     │
│  Version from   │
│  Restored Copy  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Author Edits Content / ผู้เขียนแก้ไขเนื้อหา**
   - เปิดเนื้อหาที่มีอยู่ใน Editor
   - แก้ไข Title, Body, Media, SEO Meta

2. **Auto-save Current State / บันทึกสถานะอัตโนมัติ**
   - Auto-save ทุก 30 วินาที เข้า Local Draft
   - ป้องกันข้อมูลหายเมื่อ Browser Crash
   - ไม่สร้าง Version ใหม่ (เป็นแค่ Draft State)

3. **Click Save / คลิกบันทึก**
   - ผู้ใช้กด "Save" หรือ "Publish"
   - Trigger การสร้าง Version ใหม่

4. **Create New Version / สร้าง Version ใหม่**
   - เพิ่ม Version Number (v1 → v2 → v3)
   - บันทึก Author ที่แก้ไข
   - บันทึก Timestamp
   - บันทึก Change Summary (ถ้ามี)

5. **Store Snapshot / เก็บ Snapshot**
   - บันทึก Full Content ทั้งหมด (Title, Body, Meta, Categories, Tags)
   - บันทึก Media References
   - เก็บเป็น Immutable Record

6. **Version History List / รายการประวัติเวอร์ชัน**
   - แสดงรายการ Version ทั้งหมด
   - แสดง Author, Timestamp, Change Summary
   - Highlight Version ที่เป็น Published Version

7. **Compare Versions / เปรียบเทียบ Version**
   - เลือก 2 Version เพื่อเปรียบเทียบ
   - แสดง Side-by-Side Diff View
   - Highlight ส่วนที่ Add (สีเขียว), Remove (สีแดง), Modify (สีเหลือง)
   - แสดง Line-by-Line หรือ Word-by-Word Diff

8. **Rollback to Version / ย้อนกลับไป Version เก่า**
   - เลือก Version ที่ต้องการย้อนกลับ
   - ระบบสร้าง Version ใหม่ จาก Content ของ Version เก่า
   - ไม่ลบ Version เดิม (Non-destructive)
   - บันทึกว่า "Restored from v3" เป็นต้น

---

### 6. Multi-language / i18n Flow / Flow การรองรับหลายภาษา

```
┌─────────────────┐
│  Create Base    │
│  Content        │
│  (Default Lang) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Mark as        │
│  Translatable   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Target  │
│  Language(s)    │
│  (TH/EN/JP/ZH) │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Manual│  │Auto      │
│Trans │  │Translate │
│late  │  │(AI/API)  │
└──┬───┘  └──┬───────┘
   │         │
   │         ▼
   │  ┌─────────────────┐
   │  │  AI Translation │
   │  │  (Google/DeepL/  │
   │  │   OpenAI)       │
   │  └────────┬────────┘
   │           │
   │           ▼
   │  ┌─────────────────┐
   │  │  Human Review   │
   │  │  & Edit         │
   │  └────────┬────────┘
   │           │
   ├───────────┘
   │
   ▼
┌─────────────────┐
│  Save           │
│  Translation    │
│  (Linked to     │
│   Base Content) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Translation    │
│  Approval       │
│  Workflow       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Publish        │
│  Translated     │
│  Version        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Language       │
│  Selector       │
│  (hreflang      │
│   tags)         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Fallback       │
│  Logic          │
│  (Missing =     │
│   Default Lang) │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Base Content / สร้างเนื้อหาหลัก**
   - สร้างเนื้อหาในภาษาเริ่มต้น (Default Language)
   - เช่น สร้างภาษาไทยเป็นหลัก หรือ ภาษาอังกฤษ
   - เนื้อหานี้เป็น "Master" ที่ Translation อื่นอ้างอิง

2. **Mark as Translatable / ทำเครื่องหมายว่าแปลได้**
   - ระบุว่าเนื้อหานี้ต้องการแปลหลายภาษา
   - กำหนด Fields ที่ต้องแปล (Title, Body, SEO Meta)
   - กำหนด Fields ที่ไม่ต้องแปล (Slug, Categories)

3. **Select Target Languages / เลือกภาษาเป้าหมาย**
   - เลือกภาษาที่ต้องการแปล (TH, EN, JA, ZH, KO, etc.)
   - สร้าง Translation Entry สำหรับแต่ละภาษา

4. **Manual Translate / แปลด้วยตนเอง**
   - เปิด Side-by-Side Editor (ภาษาต้นฉบับ | ภาษาเป้าหมาย)
   - แปลทีละ Field
   - บันทึก Translation Progress (%)

5. **Auto Translate / แปลอัตโนมัติ**
   - ส่งข้อความไปยัง Translation API (Google Translate, DeepL, OpenAI GPT)
   - รับผลลัพธ์และเติมลงใน Fields
   - แสดง Translation Confidence Score

6. **Human Review & Edit / ตรวจสอบและแก้ไขโดยมนุษย์**
   - Reviewer ตรวจสอบผลการแปลอัตโนมัติ
   - แก้ไขส่วนที่ไม่ถูกต้อง
   - ปรับ Tone & Voice ให้เหมาะสม

7. **Save Translation / บันทึกการแปล**
   - บันทึก Translation พร้อม Link กลับไป Base Content
   - บันทึก Translation Status (`draft`, `in_progress`, `completed`)
   - สร้าง Version สำหรับ Translation

8. **Translation Approval Workflow / กระบวนการอนุมัติการแปล**
   - ใช้ Approval Flow เช่นเดียวกับเนื้อหาหลัก
   - Translator → Reviewer → Approver
   - Native Speaker Review (ถ้ามี)

9. **Publish Translated Version / เผยแพร่ฉบับแปล**
   - เผยแพร่การแปลภายใต้ URL เฉพาะภาษา
   - เช่น `/th/blog/article`, `/en/blog/article`
   - หรือใช้ Subdomain: `th.example.com`, `en.example.com`

10. **Language Selector / ตัวเลือกภาษา**
    - แสดง Language Switcher บน UI
    - เพิ่ม `hreflang` Tags ใน HTML Head
    - เช่น `<link rel="alternate" hreflang="th" href="..." />`
    - ช่วย SEO สำหรับ International Content

11. **Fallback Logic / ตรรกะ Fallback**
    - ถ้าเนื้อหายังไม่ได้แปล → แสดงภาษา Default
    - กำหนด Fallback Chain (เช่น JA → EN → TH)
    - แสดง Notice "เนื้อหานี้ยังไม่มีในภาษาที่เลือก"

---

### 7. Template / Layout Management Flow / Flow การจัดการเทมเพลตและ Layout

```
┌─────────────────┐
│  Create New     │
│  Template       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Choose         │
│  Template Type  │
│  (Page/Blog/    │
│   Landing/      │
│   Email)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Drag & Drop    │
│  Layout Builder │
│  (Rows, Columns,│
│   Sections)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add            │
│  Components     │
│  (Hero, CTA,    │
│   Gallery,      │
│   Form, etc.)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Configure      │
│  Component      │
│  Properties     │
│  (Style, Data)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Preview        │
│  Template       │
│  (Desktop/      │
│   Tablet/       │
│   Mobile)       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│OK    │  │Edit  │
│      │  │More  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Go back to Builder
   │
   ▼
┌─────────────────┐
│  Save Template  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign to      │
│  Content Type   │
│  or Content     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create New Template / สร้างเทมเพลตใหม่**
   - ตั้งชื่อ Template
   - เลือก Base Template (Blank หรือ Clone จาก Template อื่น)

2. **Choose Template Type / เลือกประเภทเทมเพลต**
   - Page Template (สำหรับหน้าทั่วไป)
   - Blog Post Template (สำหรับบทความ)
   - Landing Page Template (สำหรับ Marketing)
   - Email Template (สำหรับ Newsletter)
   - Category/Archive Template (สำหรับหน้ารวม)

3. **Drag & Drop Layout Builder / สร้าง Layout ด้วย Drag & Drop**
   - ลาก Row / Column เพื่อสร้างโครงสร้าง
   - กำหนด Grid System (12-column)
   - ตั้งค่า Spacing, Padding, Margin
   - กำหนด Background Color / Image

4. **Add Components / เพิ่ม Components**
   - Hero Section (ภาพหลัก + Heading)
   - CTA (Call to Action) Button
   - Image Gallery / Carousel
   - Contact Form
   - Video Embed
   - Testimonial
   - Pricing Table
   - FAQ Accordion
   - Social Share Buttons
   - Related Content Widget

5. **Configure Component Properties / ตั้งค่า Component**
   - กำหนด Style (สี, Font, ขนาด)
   - กำหนด Data Source (Static / Dynamic)
   - กำหนด Responsive Behavior (ซ่อน/แสดงตาม Screen Size)
   - กำหนด Animation (Fade, Slide, etc.)

6. **Preview Template / ดูตัวอย่าง**
   - Preview บน Desktop (1440px)
   - Preview บน Tablet (768px)
   - Preview บน Mobile (375px)
   - Live Preview กับ Content จริง

7. **Save Template / บันทึกเทมเพลต**
   - บันทึก Template พร้อม Version
   - กำหนด Status (Active / Inactive)
   - บันทึก Author และ Timestamp

8. **Assign to Content / กำหนดให้กับเนื้อหา**
   - เลือกว่า Content Type ไหนใช้ Template นี้ (เช่น ทุก Blog Post ใช้ Template นี้)
   - หรือ กำหนด Template เฉพาะเนื้อหาบางชิ้น (Override)
   - ตั้ง Default Template สำหรับแต่ละ Content Type

---

### 8. Content Search & Discovery Flow / Flow การค้นหาและค้นพบเนื้อหา

```
┌─────────────────┐
│  User Enters    │
│  Search Query   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Sanitize &     │
│  Parse Query    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Full-text      │
│  Search Engine  │
│  (Elasticsearch │
│   / Algolia /   │
│   Meilisearch)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply Filters  │
│  - Category     │
│  - Tag          │
│  - Date Range   │
│  - Author       │
│  - Content Type │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Rank Results   │
│  (Relevance,    │
│   Date,         │
│   Popularity)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Return Search  │
│  Results with   │
│  Highlights     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Show Related   │
│  Content        │
│  (ML-based /    │
│   Tag-based)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Show Trending  │
│  & Popular      │
│  Content        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Log Search     │
│  Analytics      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **User Enters Search Query / ผู้ใช้ป้อนคำค้นหา**
   - พิมพ์คำค้นหาในช่อง Search
   - รองรับ Autocomplete / Typeahead (แนะนำคำค้นหา)
   - รองรับ Search Suggestions จากประวัติ

2. **Sanitize & Parse Query / ทำความสะอาดและแยกวิเคราะห์**
   - ลบ Special Characters ที่อันตราย
   - Tokenize คำค้นหา
   - จัดการ Synonyms (คำที่มีความหมายเหมือนกัน)
   - จัดการ Stemming (ตัดคำ เช่น "running" → "run")
   - จัดการ Thai Word Segmentation (ตัดคำไทย)

3. **Full-text Search Engine / ค้นหาแบบ Full-text**
   - ค้นหาจาก Title, Body, Excerpt, Tags, Categories
   - ใช้ Elasticsearch / Algolia / Meilisearch
   - รองรับ Fuzzy Search (ค้นหาแม้สะกดผิด)
   - รองรับ Phrase Search ("exact phrase")
   - รองรับ Boolean Search (AND, OR, NOT)

4. **Apply Filters / ใช้ตัวกรอง**
   - กรองตาม Category (หมวดหมู่)
   - กรองตาม Tag (แท็ก)
   - กรองตาม Date Range (ช่วงวันที่)
   - กรองตาม Author (ผู้เขียน)
   - กรองตาม Content Type (Article, Page, Video)
   - กรองตาม Language (ภาษา)

5. **Rank Results / จัดอันดับผลลัพธ์**
   - เรียงตาม Relevance Score (ความเกี่ยวข้อง)
   - เรียงตาม Date (ใหม่สุดก่อน)
   - เรียงตาม Popularity (ยอดวิว, Engagement)
   - Boost ตาม Content Freshness

6. **Return Results with Highlights / แสดงผลลัพธ์พร้อม Highlight**
   - แสดง Title + Excerpt พร้อม Keyword Highlight
   - แสดง Featured Image Thumbnail
   - แสดง Published Date, Author
   - Pagination / Infinite Scroll

7. **Show Related Content / แสดงเนื้อหาที่เกี่ยวข้อง**
   - คำนวณจาก Tags/Categories ที่เหมือนกัน
   - ใช้ ML-based Content Similarity (TF-IDF, Embeddings)
   - แสดง "บทความที่เกี่ยวข้อง" ท้ายเนื้อหา

8. **Show Trending & Popular Content / แสดงเนื้อหาที่กำลังนิยม**
   - คำนวณจาก Page Views ใน 24 ชม. / 7 วัน
   - คำนวณจาก Social Shares
   - คำนวณจาก Comments / Engagement
   - แสดงเป็น "Trending Now" Section

9. **Log Search Analytics / บันทึก Analytics การค้นหา**
   - บันทึก Search Query, Results Count, Click-through
   - บันทึก "Zero Result" Queries (คำค้นหาที่ไม่พบผล)
   - ใช้วิเคราะห์เพื่อปรับปรุง Content Strategy

---

### 9. User-Generated Content (UGC) Flow / Flow เนื้อหาจากผู้ใช้

```
┌─────────────────┐
│  User Submits   │
│  Content        │
│  (Comment/      │
│   Review/       │
│   Article)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Input          │
│  (Sanitize,     │
│   Spam Check)   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Spam  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Auto-reject
   │              & Log
   │
   ▼
┌─────────────────┐
│  Auto-moderate  │
│  (AI Content    │
│   Filter)       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Safe  │  │Flagged│
└──┬───┘  └──┬───┘
   │         │
   │         ▼
   │  ┌─────────────────┐
   │  │  Add to         │
   │  │  Moderation     │
   │  │  Queue          │
   │  └────────┬────────┘
   │           │
   │           ▼
   │  ┌─────────────────┐
   │  │  Moderator      │
   │  │  Reviews        │
   │  └────────┬────────┘
   │           │
   │      ┌────┴────┐
   │      │         │
   │      ▼         ▼
   │  ┌──────┐  ┌──────┐
   │  │Approve│ │Reject│
   │  └──┬───┘  └──┬───┘
   │     │         │
   │     │         ▼
   │     │  ┌─────────────────┐
   │     │  │  Notify User    │
   │     │  │  (Reason)       │
   │     │  └─────────────────┘
   │     │
   ├─────┘
   │
   ▼
┌─────────────────┐
│  Publish UGC    │
│  Content        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Other Users    │
│  Can Report     │
│  Abuse          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Report         │
│  Review         │
│  Process        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Keep  │  │Remove│
└──────┘  └──┬───┘
              │
              ▼
       ┌─────────────────┐
       │  Warn / Ban     │
       │  User           │
       └─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **User Submits Content / ผู้ใช้ส่งเนื้อหา**
   - ส่ง Comment บนบทความ
   - ส่ง Review / Rating
   - ส่ง Guest Article / Blog Post
   - ส่งคำถามใน Q&A
   - ต้อง Login หรือ กรอก Captcha (ป้องกัน Bot)

2. **Validate Input / ตรวจสอบข้อมูล**
   - Sanitize HTML (ป้องกัน XSS)
   - ตรวจสอบ Spam (Akismet / Custom Rules)
   - ตรวจสอบ Rate Limit (ป้องกันการ Spam ถี่ๆ)
   - ตรวจสอบ Content Length (min/max)

3. **Auto-moderate / กลั่นกรองอัตโนมัติ**
   - AI Content Filter (ตรวจจับ Hate Speech, NSFW, Violence)
   - Keyword Blacklist (คำต้องห้าม)
   - Link Detection (ตรวจจับ Spam Links)
   - กำหนด Confidence Threshold (ถ้า Score ต่ำ → ส่งไป Manual Review)

4. **Moderation Queue / คิวรอตรวจสอบ**
   - เนื้อหาที่ถูก Flag เข้าคิว Moderation
   - แสดง Priority (High / Medium / Low)
   - แสดง Reason ที่ถูก Flag

5. **Moderator Reviews / Moderator ตรวจสอบ**
   - ดูเนื้อหาที่รอตรวจสอบ
   - ดูประวัติของผู้ส่ง (จำนวน Spam, Warning Count)
   - ตัดสินใจ Approve หรือ Reject

6. **Approve / อนุมัติ**
   - เผยแพร่เนื้อหา
   - ส่ง Notification แจ้งผู้ส่ง

7. **Reject / ปฏิเสธ**
   - ระบุเหตุผลในการปฏิเสธ
   - ส่ง Notification พร้อมเหตุผลแจ้งผู้ส่ง
   - บันทึก Violation Count ของ User

8. **Report Abuse / แจ้งเนื้อหาไม่เหมาะสม**
   - ผู้ใช้อื่นสามารถ "Report" เนื้อหาที่ไม่เหมาะสม
   - เลือกเหตุผล (Spam, Offensive, Misleading, Copyright)
   - ถ้ามี Report เกิน Threshold → Auto-hide + ส่งไป Moderation

9. **Report Review Process / กระบวนการตรวจสอบรายงาน**
   - Moderator ตรวจสอบ Report
   - ถ้าเนื้อหาผิดจริง → Remove + Warn/Ban User
   - ถ้าเนื้อหาไม่ผิด → Keep + Dismiss Report

10. **Warn / Ban User / เตือน/แบนผู้ใช้**
    - Warning ครั้งที่ 1: ส่ง Email เตือน
    - Warning ครั้งที่ 2: Temporary Mute (พักการโพสต์ 7 วัน)
    - Warning ครั้งที่ 3: Permanent Ban

---

### 10. Content Analytics Flow / Flow การวิเคราะห์เนื้อหา

```
┌─────────────────┐
│  User Visits    │
│  Content Page   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Track          │
│  Page View      │
│  (Client-side   │
│   + Server-side)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Track User     │
│  Behavior       │
│  - Scroll Depth │
│  - Time on Page │
│  - Click Events │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Events    │
│  to Analytics   │
│  Service        │
│  (GA4/Plausible/│
│   Custom)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Process &      │
│  Aggregate      │
│  Data           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Analytics      │
│  Dashboard      │
└────────┬────────┘
         │
    ┌────┴─────────────┐
    │         │        │
    ▼         ▼        ▼
┌──────┐ ┌──────┐ ┌──────┐
│Page  │ │User  │ │Content│
│Metrics│ │Metrics│ │Metrics│
└──┬───┘ └──┬───┘ └──┬───┘
   │        │        │
   │        │        │
   ▼        ▼        ▼
┌─────────────────────────┐
│  Content Performance    │
│  Report                 │
│  - Top Pages            │
│  - Bounce Rate          │
│  - Avg Time on Page     │
│  - Traffic Sources      │
│  - Engagement Rate      │
│  - Conversion Funnel    │
└────────┬────────────────┘
         │
         ▼
┌─────────────────┐
│  Content        │
│  Recommendations│
│  (AI-powered)   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **User Visits Content Page / ผู้ใช้เข้าชมหน้าเนื้อหา**
   - ผู้ใช้เปิด URL ของเนื้อหา
   - ระบบเริ่มเก็บข้อมูลทันที

2. **Track Page View / ติดตามการเข้าชม**
   - บันทึก Page View (Client-side JavaScript)
   - บันทึก Server-side Page View (ป้องกัน Ad Blocker)
   - บันทึก Referrer (มาจากไหน: Search, Social, Direct)
   - บันทึก Device Type (Desktop, Mobile, Tablet)
   - บันทึก Country, City (GeoIP)

3. **Track User Behavior / ติดตามพฤติกรรมผู้ใช้**
   - Scroll Depth (อ่านถึง 25%, 50%, 75%, 100%)
   - Time on Page (อยู่นานแค่ไหน)
   - Click Events (คลิกอะไรบ้าง: Link, Image, CTA)
   - Social Share Clicks (แชร์ไปไหน)
   - Comment / Reaction Events

4. **Send Events to Analytics Service / ส่ง Events ไปยังระบบ Analytics**
   - ส่งไปยัง Google Analytics 4 (GA4)
   - หรือ Self-hosted: Plausible, Umami, Matomo
   - หรือ Custom Analytics Service (ClickHouse, BigQuery)
   - Batch Events เพื่อลด Network Requests

5. **Process & Aggregate Data / ประมวลผลและรวบรวมข้อมูล**
   - ประมวลผล Raw Events
   - คำนวณ Unique Visitors (Deduplicate)
   - คำนวณ Bounce Rate
   - คำนวณ Avg Session Duration
   - รวบรวมเป็น Hourly / Daily / Weekly / Monthly

6. **Generate Analytics Dashboard / สร้าง Dashboard**
   - แสดงภาพรวม (Total Views, Visitors, Avg Time)
   - แสดง Real-time Visitors
   - แสดง Traffic Trends (Graph)

7. **Page Metrics / ตัวชี้วัดหน้า**
   - Page Views (จำนวนการเข้าชม)
   - Unique Visitors (ผู้เข้าชมไม่ซ้ำ)
   - Bounce Rate (% ที่ออกจากหน้าทันที)
   - Avg Time on Page (เวลาเฉลี่ยบนหน้า)
   - Exit Rate (% ที่ออกจากเว็บจากหน้านี้)

8. **User Metrics / ตัวชี้วัดผู้ใช้**
   - New vs Returning Visitors
   - Geographic Distribution
   - Device & Browser Distribution
   - Traffic Sources (Organic, Social, Direct, Referral)

9. **Content Metrics / ตัวชี้วัดเนื้อหา**
   - Top Performing Content (ยอดวิวสูงสุด)
   - Most Engaged Content (Engagement สูงสุด)
   - Content with Highest Conversion
   - Underperforming Content (ต้องปรับปรุง)

10. **Content Performance Report / รายงานประสิทธิภาพ**
    - สร้างรายงาน Top Pages
    - สร้างรายงาน Traffic Sources
    - สร้างรายงาน Engagement Rate
    - สร้างรายงาน Conversion Funnel
    - Export เป็น CSV / PDF

11. **Content Recommendations / แนะนำเนื้อหา**
    - AI วิเคราะห์ว่า Content แบบไหนทำงานได้ดี
    - แนะนำ Topics ที่ควรเขียนเพิ่ม
    - แนะนำ Content ที่ควรอัปเดต (Stale Content)
    - แนะนำ SEO Improvements

---

## 📝 Notes / หมายเหตุ

### SEO Best Practices / แนวทาง SEO ที่ดี

- สร้าง `sitemap.xml` อัตโนมัติจากเนื้อหาที่เผยแพร่
- สร้าง `robots.txt` กำหนดสิทธิ์การ Crawl
- ใช้ Canonical URL ป้องกัน Duplicate Content
- ใส่ `hreflang` Tags สำหรับเนื้อหาหลายภาษา
- ใส่ Structured Data (JSON-LD) สำหรับ Article, Breadcrumb, FAQ
- ตรวจสอบ Meta Title (50-60 chars) และ Meta Description (150-160 chars)
- สร้าง Open Graph Tags และ Twitter Cards
- ใช้ Heading Hierarchy (H1 → H2 → H3) อย่างถูกต้อง
- ใส่ Alt Text สำหรับทุกรูปภาพ
- ตรวจสอบ Core Web Vitals (LCP, FID, CLS)

### Performance & Caching / ประสิทธิภาพและการ Cache

- ใช้ CDN สำหรับ Static Assets (Images, CSS, JS)
- ใช้ Page Cache (Redis / Varnish) สำหรับหน้าที่ไม่เปลี่ยนแปลงบ่อย
- ใช้ ISR (Incremental Static Regeneration) สำหรับ Next.js
- ตั้งค่า Cache-Control Headers (`max-age`, `stale-while-revalidate`)
- Lazy Load Images & Videos
- ใช้ Image Optimization (WebP, AVIF, Responsive Images)
- ใช้ Database Query Caching
- ใช้ Elasticsearch / Meilisearch แทนการ Query Database ตรงสำหรับ Search
- Invalidate Cache เมื่อมีการ Publish / Update / Unpublish

### Security / ความปลอดภัย

- Sanitize HTML Input ทุกจุดเพื่อป้องกัน XSS
- ใช้ CSRF Token สำหรับทุก Form Submission
- ตรวจสอบ Authentication & Authorization (RBAC)
  - Admin: Full Access
  - Editor: Create, Edit, Approve, Publish
  - Author: Create, Edit (own content only)
  - Contributor: Create, Submit for Review
  - Viewer: Read only
- Rate Limiting สำหรับ API Endpoints
- ป้องกัน SQL Injection ด้วย Parameterized Queries
- ใช้ Signed URLs สำหรับ Private Media
- Scan Uploaded Files สำหรับ Malware
- ใช้ Content Security Policy (CSP) Headers
- Audit Log ทุกการกระทำของ Admin/Editor

### Integration / การเชื่อมต่อ

- **Email Service**: ส่ง Newsletter, Notification (SendGrid, Mailgun, AWS SES)
- **Social Media**: Auto-share เมื่อ Publish (Facebook, Twitter/X, LinkedIn)
- **Search Engine**: Ping Indexing API (Google, Bing) เมื่อ Publish/Update
- **Translation API**: Google Translate, DeepL, OpenAI สำหรับ Auto-translate
- **AI Services**: Content Generation, Summarization, SEO Optimization
- **DAM (Digital Asset Management)**: เชื่อมต่อ External Asset Library
- **E-commerce**: เชื่อมต่อ Product Catalog สำหรับ Content Commerce
- **Webhook**: ส่ง Event ไปยัง External Services เมื่อ Content เปลี่ยนแปลง

### Headless CMS Architecture / สถาปัตยกรรม Headless CMS

- แยก Backend (Content API) ออกจาก Frontend (Presentation)
- ให้บริการเนื้อหาผ่าน REST API หรือ GraphQL API
- รองรับหลาย Frontend พร้อมกัน (Web, Mobile App, Smart TV, IoT)
- ใช้ Content Delivery API (Published Content) แยกจาก Content Management API (Draft/Admin)
- รองรับ Webhook Events (content.published, content.updated, content.deleted)
- ใช้ API Key + JWT สำหรับ Authentication
- รองรับ Preview Mode สำหรับ Draft Content
- รองรับ Pagination, Filtering, Sorting ใน API

---

**Last Updated:** February 24, 2026
