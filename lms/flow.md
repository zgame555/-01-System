# Learning Management System (LMS) Flow / Flow ระบบจัดการเรียนรู้

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบจัดการเรียนรู้ (LMS) ครอบคลุมกระบวนการสำคัญต่างๆ ตั้งแต่การสร้างคอร์ส การลงทะเบียนเรียน การส่งมอบเนื้อหา การทำแบบทดสอบ การส่งงาน การติดตามความก้าวหน้า กระดานสนทนา การเรียนสด การออกใบรับรอง แดชบอร์ดผู้สอน และ Gamification

---

## 🔄 Core Flows / Flow หลัก

### 1. Course Creation Flow / Flow การสร้างคอร์ส

```
┌─────────────────┐
│  Instructor      │
│  Login           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Course  │
│  - Title        │
│  - Description  │
│  - Category     │
│  - Thumbnail    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define Course  │
│  Structure      │
│  (Sections/     │
│   Modules)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Upload Content │
│  per Module     │
│  - Video        │
│  - PDF/Doc      │
│  - Quiz         │
│  - Assignment   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Content        │
│  Processing     │
│  - Transcode    │
│  - Generate     │
│    Thumbnails   │
│  - Extract      │
│    Duration     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Pricing    │
│  - Free         │
│  - One-time     │
│  - Subscription │
│  - Coupon Code  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Course         │
│  Settings       │
│  - Prerequisites│
│  - Enrollment   │
│    Limit        │
│  - Start/End    │
│    Date         │
│  - Certificate  │
│    Enabled      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Preview &      │
│  Review         │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Draft │  │Ready │
│Save  │  │      │
└──────┘  └──┬───┘
              │
              ▼
┌─────────────────┐
│  Submit for     │
│  Review         │
│  (Admin Review) │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Approve│ │Reject │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Send Feedback
   │              to Instructor
   ▼
┌─────────────────┐
│  Publish Course │
│  to Catalog     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify         │
│  Subscribers &  │
│  Index Search   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Instructor Login / ผู้สอนเข้าสู่ระบบ**
   - ยืนยันตัวตนผ่าน Authentication
   - ตรวจสอบสิทธิ์ Instructor Role
   - เข้าสู่ Instructor Dashboard

2. **Create Course / สร้างคอร์สเรียน**
   - กรอกข้อมูลพื้นฐาน: ชื่อคอร์ส, คำอธิบาย, หมวดหมู่
   - อัปโหลดรูปปกคอร์ส (Thumbnail)
   - เลือกภาษาและระดับความยาก (Beginner/Intermediate/Advanced)
   - ระบุ Learning Outcomes ที่คาดหวัง

3. **Define Course Structure / กำหนดโครงสร้างคอร์ส**
   - สร้าง Section (บทเรียน) แบ่งเป็นหมวดหมู่ใหญ่
   - สร้าง Module (หัวข้อย่อย) ภายใน Section
   - กำหนดลำดับการเรียน (Sequential / Open)
   - ตั้งค่า Drip Content (ปลดล็อคเนื้อหาตามเวลา)

4. **Upload Content per Module / อัปโหลดเนื้อหาแต่ละ Module**
   - **Video**: รองรับ MP4, WebM, อัปโหลดสูงสุด 4GB
   - **PDF/Document**: เอกสารประกอบการเรียน
   - **Quiz**: แบบทดสอบท้ายบท
   - **Assignment**: งานที่ต้องส่ง
   - **Interactive**: H5P, SCORM Package

5. **Content Processing / ประมวลผลเนื้อหา**
   - Transcode วิดีโอเป็นหลายความละเอียด (360p, 720p, 1080p)
   - สร้าง Thumbnail อัตโนมัติจากวิดีโอ
   - คำนวณความยาวรวมของคอร์ส
   - สร้าง Subtitle/Caption (ถ้ามี)
   - สแกนไวรัสในไฟล์ที่อัปโหลด

6. **Set Pricing / กำหนดราคา**
   - Free: เรียนฟรี
   - One-time Payment: จ่ายครั้งเดียว
   - Subscription: จ่ายรายเดือน/รายปี
   - สร้าง Coupon Code สำหรับส่วนลด
   - ตั้งราคา Early Bird

7. **Course Settings / ตั้งค่าคอร์ส**
   - กำหนด Prerequisites (คอร์สที่ต้องเรียนก่อน)
   - จำกัดจำนวนผู้เรียน
   - กำหนดวันเริ่ม-สิ้นสุดการลงทะเบียน
   - เปิด/ปิดใบรับรอง

8. **Preview & Review / ตรวจสอบก่อนเผยแพร่**
   - ดูตัวอย่างหน้าคอร์สในมุมมองนักเรียน
   - ตรวจสอบเนื้อหาทุก Module
   - บันทึกเป็น Draft หรือส่งตรวจ

9. **Admin Review / แอดมินตรวจสอบ**
   - ตรวจสอบเนื้อหาเหมาะสม
   - ตรวจคุณภาพวิดีโอ/เอกสาร
   - อนุมัติหรือส่งกลับแก้ไขพร้อมคำแนะนำ

10. **Publish & Notify / เผยแพร่และแจ้งเตือน**
    - เผยแพร่คอร์สบน Catalog
    - แจ้งเตือนผู้ติดตามหมวดหมู่ที่เกี่ยวข้อง
    - Index เข้าสู่ Search Engine ภายใน
    - สร้าง SEO Metadata

---

### 2. Student Enrollment Flow / Flow การลงทะเบียนเรียน

```
┌─────────────────┐
│  Student        │
│  Browse Catalog │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Search &       │
│  Filter Courses │
│  - Category     │
│  - Level        │
│  - Price Range  │
│  - Rating       │
│  - Language     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  View Course    │
│  Detail Page    │
│  - Syllabus     │
│  - Reviews      │
│  - Instructor   │
│  - Preview      │
│    Lessons      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Preview Free   │
│  Lessons        │
│  (if available) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Click Enroll / │
│  Add to Cart    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Free  │  │Paid      │
└──┬───┘  └────┬─────┘
   │           │
   │           ▼
   │    ┌─────────────────┐
   │    │  Apply Coupon   │
   │    │  (Optional)     │
   │    └────────┬────────┘
   │             │
   │             ▼
   │    ┌─────────────────┐
   │    │  Payment        │
   │    │  Processing     │
   │    │  - Credit Card  │
   │    │  - Bank Transfer│
   │    │  - E-Wallet     │
   │    └────────┬────────┘
   │             │
   │        ┌────┴────┐
   │        │         │
   │        ▼         ▼
   │    ┌──────┐  ┌──────┐
   │    │Success│  │Fail  │
   │    └──┬───┘  └──┬───┘
   │       │         │
   │       │         └──► Retry / Choose
   │       │              Another Method
   │       │
   └───────┤
           │
           ▼
┌─────────────────┐
│  Create         │
│  Enrollment     │
│  Record         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Grant Course   │
│  Access         │
│  Permission     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Welcome   │
│  Email &        │
│  Notification   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Redirect to    │
│  Course         │
│  Dashboard      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Browse Catalog / ค้นหาคอร์ส**
   - แสดงคอร์สแนะนำ, ยอดนิยม, ใหม่ล่าสุด
   - แสดงคอร์สตามหมวดหมู่ที่สนใจ (Personalized)
   - รองรับ Infinite Scroll หรือ Pagination

2. **Search & Filter / ค้นหาและกรอง**
   - Full-text Search ชื่อคอร์ส, คำอธิบาย, ชื่อผู้สอน
   - กรองตาม: หมวดหมู่, ระดับ, ราคา, คะแนนรีวิว, ภาษา
   - เรียงลำดับ: ความนิยม, คะแนน, ราคา, วันที่เผยแพร่

3. **View Course Detail / ดูรายละเอียดคอร์ส**
   - แสดง Syllabus ครบทุก Section/Module
   - แสดงรีวิวและคะแนนจากผู้เรียนคนอื่น
   - โปรไฟล์ผู้สอนและคอร์สอื่นของผู้สอน
   - ดูตัวอย่างบทเรียนฟรี

4. **Preview Free Lessons / ดูตัวอย่างบทเรียนฟรี**
   - ผู้สอนเลือก 2-3 บทเรียนเป็นตัวอย่างฟรี
   - ดูวิดีโอตัวอย่างได้โดยไม่ต้องลงทะเบียน

5. **Enroll / ลงทะเบียนเรียน**
   - คอร์สฟรี: ลงทะเบียนทันที
   - คอร์สเสียเงิน: เพิ่มลงตะกร้า → ชำระเงิน

6. **Apply Coupon / ใช้คูปองส่วนลด**
   - ตรวจสอบคูปองว่ายังใช้ได้
   - คำนวณราคาหลังหักส่วนลด
   - หนึ่งคูปองต่อหนึ่งรายการ

7. **Payment Processing / ประมวลผลการชำระเงิน**
   - รองรับ: บัตรเครดิต/เดบิต, โอนเงิน, E-Wallet
   - สร้าง Payment Record
   - ออกใบเสร็จอิเล็กทรอนิกส์
   - แบ่งรายได้ Instructor/Platform (Revenue Split)

8. **Create Enrollment Record / สร้างรายการลงทะเบียน**
   - บันทึก enrollment: studentId, courseId, enrolledAt
   - ตั้งค่า progress เริ่มต้น = 0%
   - สร้าง Learning Path สำหรับนักเรียน

9. **Welcome & Access / ต้อนรับและให้สิทธิ์เข้าถึง**
   - ส่งอีเมลต้อนรับพร้อมข้อมูลคอร์ส
   - Push Notification ในแอป
   - Redirect ไปยังหน้า Course Dashboard

---

### 3. Content Delivery Flow / Flow การส่งมอบเนื้อหา

```
┌─────────────────┐
│  Student Opens  │
│  Course Page    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Load Course    │
│  Structure &    │
│  Progress       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Module  │
│  / Lesson       │
└────────┬────────┘
         │
    ┌────┴────────┬──────────┬──────────┐
    │             │          │          │
    ▼             ▼          ▼          ▼
┌───────┐  ┌──────────┐ ┌───────┐ ┌──────────┐
│Video  │  │PDF/Doc   │ │Quiz   │ │Interactive│
│Lesson │  │Viewer    │ │       │ │Content   │
└───┬───┘  └────┬─────┘ └───┬───┘ └────┬─────┘
    │           │            │          │
    ▼           ▼            ▼          ▼
┌───────┐  ┌──────────┐ ┌───────┐ ┌──────────┐
│Stream │  │Render    │ │Start  │ │Load H5P/ │
│Video  │  │Document  │ │Quiz   │ │SCORM     │
│(HLS/  │  │in Browser│ │Flow   │ │Package   │
│ DASH) │  │          │ │       │ │          │
└───┬───┘  └────┬─────┘ └───┬───┘ └────┬─────┘
    │           │            │          │
    └───────────┴────────────┴──────────┘
                     │
                     ▼
┌─────────────────────────────┐
│  Track Progress             │
│  - Time Spent               │
│  - Video Watch %            │
│  - Pages Read               │
│  - Interactions Completed   │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│  Check Completion Criteria  │
│  - Min Watch Time           │
│  - All Pages Viewed         │
│  - Interaction Completed    │
└──────────────┬──────────────┘
               │
          ┌────┴────┐
          │         │
          ▼         ▼
┌──────────┐  ┌──────────┐
│Not Done  │  │Complete  │
│Continue  │  │          │
└──────────┘  └────┬─────┘
                   │
                   ▼
┌─────────────────────────────┐
│  Mark Module Complete       │
│  Update Overall Progress %  │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│  Unlock Next Module         │
│  (if Sequential)            │
└─────────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Student Opens Course / นักเรียนเปิดคอร์ส**
   - โหลดหน้า Course Dashboard
   - แสดง Progress Bar รวมของคอร์ส
   - แสดง Module ที่เรียนค้างไว้ล่าสุด (Resume)

2. **Load Course Structure / โหลดโครงสร้างคอร์ส**
   - ดึงข้อมูล Section/Module ทั้งหมด
   - แสดงสถานะแต่ละ Module (Locked/Available/Completed)
   - แสดงเวลาที่ใช้เรียนแต่ละ Module

3. **Select Module / เลือก Module**
   - ตรวจสอบว่า Module ปลดล็อคแล้ว
   - ตรวจสอบ Prerequisites ของ Module
   - โหลดเนื้อหาตามประเภท

4. **Video Lesson / บทเรียนวิดีโอ**
   - สตรีมวิดีโอผ่าน HLS/DASH (Adaptive Bitrate)
   - รองรับเปลี่ยนความละเอียด (360p–1080p)
   - รองรับ Subtitle/Caption หลายภาษา
   - บันทึกตำแหน่งที่ดูค้างไว้ (Resume Playback)
   - รองรับ Playback Speed (0.5x–2.0x)
   - ป้องกันการดาวน์โหลด (DRM)

5. **PDF/Document Viewer / ดูเอกสาร**
   - แสดง PDF ในเบราว์เซอร์ด้วย PDF.js
   - รองรับ Zoom, Search, Bookmark
   - ติดตามจำนวนหน้าที่อ่าน
   - รองรับดาวน์โหลด (ถ้าผู้สอนอนุญาต)

6. **Interactive Content / เนื้อหา Interactive**
   - โหลด H5P Package หรือ SCORM Content
   - ติดตาม Interaction ผ่าน xAPI Statements
   - บันทึกคะแนนและผลการเรียนรู้

7. **Track Progress / ติดตามความก้าวหน้า**
   - บันทึกเวลาที่ใช้เรียนแต่ละ Module
   - บันทึก % ของวิดีโอที่ดู
   - บันทึกจำนวนหน้าเอกสารที่อ่าน
   - ส่ง Heartbeat ทุก 30 วินาทีเพื่อบันทึกเวลาจริง

8. **Completion Check / ตรวจสอบเกณฑ์ผ่าน**
   - Video: ดูอย่างน้อย 90% ของวิดีโอ
   - Document: เปิดดูครบทุกหน้า
   - Interactive: ทำ Interaction ครบตามเกณฑ์

9. **Mark Complete & Unlock / มาร์คเสร็จสิ้นและปลดล็อค**
   - อัปเดตสถานะ Module เป็น Completed
   - คำนวณ Overall Progress % ใหม่
   - ปลดล็อค Module ถัดไป (ถ้าเป็น Sequential Mode)
   - ส่ง Progress Event สำหรับ Gamification

---

### 4. Quiz / Assessment Flow / Flow แบบทดสอบ

```
┌─────────────────┐
│  Instructor     │
│  Create Quiz    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Configure Quiz │
│  - Title        │
│  - Time Limit   │
│  - Attempts     │
│  - Pass Score   │
│  - Shuffle Q    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add Questions  │
│  - MCQ          │
│  - True/False   │
│  - Fill-in      │
│  - Matching     │
│  - Essay        │
│  - Code         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Answer Key │
│  & Point Value  │
│  per Question   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Question Bank  │
│  (Optional)     │
│  - Categorize   │
│  - Randomize    │
│    Pool         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Publish Quiz   │
│  (Attach to     │
│   Module)       │
└─────────────────┘

         === Student Takes Quiz ===

┌─────────────────┐
│  Student Starts │
│  Quiz           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Attempts │
│  Remaining      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌───────────┐
│Has   │  │No Attempts│
│Left  │  │Remaining  │
└──┬───┘  └─────┬─────┘
   │            │
   │            └──► Show Final Score
   │
   ▼
┌─────────────────┐
│  Load Questions │
│  (Randomized    │
│   if enabled)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Start Timer    │
│  (if time       │
│   limited)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Student        │
│  Answers        │
│  Questions      │
│  (Auto-save     │
│   per question) │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Submit│  │Time Up   │
│      │  │Auto-     │
│      │  │Submit    │
└──┬───┘  └────┬─────┘
   │           │
   └─────┬─────┘
         │
         ▼
┌─────────────────┐
│  Auto-Grade     │
│  (MCQ/TF/Fill)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Manual Grade   │
│  (Essay/Code)   │
│  → Instructor   │
│    Queue        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Final Score    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Allow Retry
   │              (if attempts left)
   ▼
┌─────────────────┐
│  Show Results   │
│  - Score        │
│  - Correct/     │
│    Wrong        │
│  - Explanation  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update         │
│  Progress &     │
│  Gradebook      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Quiz / สร้างแบบทดสอบ (ผู้สอน)**
   - ตั้งชื่อ, คำอธิบาย, คำแนะนำสำหรับผู้ทำ
   - กำหนดเวลาจำกัด (เช่น 30 นาที)
   - กำหนดจำนวนครั้งที่ทำได้ (เช่น 3 ครั้ง)
   - กำหนดเกณฑ์ผ่าน (เช่น 70%)
   - เปิด/ปิดการสุ่มลำดับคำถาม

2. **Add Questions / เพิ่มคำถาม**
   - **Multiple Choice (MCQ)**: เลือกตอบ (เลือกเดียว/หลายตัวเลือก)
   - **True/False**: ถูก/ผิด
   - **Fill-in-the-Blank**: เติมคำ
   - **Matching**: จับคู่
   - **Essay**: เขียนตอบ (ต้อง Manual Grade)
   - **Code Exercise**: เขียนโค้ด (รัน Test Case อัตโนมัติ)

3. **Set Answer Key / กำหนดเฉลย**
   - กำหนดคำตอบที่ถูกต้องสำหรับแต่ละข้อ
   - กำหนดคะแนนแต่ละข้อ (เช่น 1, 2, 5 คะแนน)
   - เขียนคำอธิบายเฉลย (แสดงหลังส่ง)

4. **Question Bank / คลังข้อสอบ**
   - จัดหมวดหมู่คำถามตามหัวข้อ/ความยาก
   - สุ่มเลือกคำถามจาก Pool (เช่น สุ่ม 10 จาก 50 ข้อ)
   - ใช้ซ้ำข้ามคอร์สได้

5. **Student Takes Quiz / นักเรียนทำแบบทดสอบ**
   - ตรวจสอบจำนวนครั้งที่เหลือ
   - โหลดคำถาม (สุ่มลำดับถ้าเปิดไว้)
   - เริ่มจับเวลา
   - Auto-save คำตอบทุกข้อป้องกันข้อมูลหาย

6. **Submit / ส่งคำตอบ**
   - ส่งด้วยตนเองหรือ Auto-submit เมื่อหมดเวลา
   - บันทึกคำตอบทั้งหมดลง Database

7. **Auto-Grade / ตรวจอัตโนมัติ**
   - MCQ, True/False, Fill-in, Matching: ตรวจทันที
   - คำนวณคะแนนรวมของข้อที่ตรวจอัตโนมัติได้

8. **Manual Grade / ตรวจด้วยมือ**
   - Essay, Code Exercise: ส่งเข้าคิวให้ผู้สอนตรวจ
   - ผู้สอนให้คะแนนและ Feedback แต่ละข้อ

9. **Show Results / แสดงผลลัพธ์**
   - แสดงคะแนนรวม, ผ่าน/ไม่ผ่าน
   - แสดงข้อที่ถูก/ผิดพร้อมคำอธิบายเฉลย
   - ถ้าไม่ผ่านและยังมีครั้งเหลือ → อนุญาตทำซ้ำ

10. **Update Gradebook / อัปเดตสมุดคะแนน**
    - บันทึกคะแนนลง Gradebook
    - อัปเดต Progress ของ Module
    - ส่งข้อมูลเข้า Analytics

---

### 5. Assignment Flow / Flow การส่งงาน

```
┌─────────────────┐
│  Instructor     │
│  Create         │
│  Assignment     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Configure      │
│  - Title        │
│  - Instructions │
│  - Due Date     │
│  - Max Score    │
│  - File Types   │
│  - Max File Size│
│  - Rubric       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Attach to      │
│  Module &       │
│  Publish        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify         │
│  Students       │
└─────────────────┘

     === Student Submission ===

┌─────────────────┐
│  Student Views  │
│  Assignment     │
│  Details        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Deadline │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Open  │  │Past Due  │
└──┬───┘  └────┬─────┘
   │           │
   │      ┌────┴────┐
   │      │         │
   │      ▼         ▼
   │  ┌───────┐ ┌───────┐
   │  │Late   │ │Closed │
   │  │Accept │ │       │
   │  └──┬────┘ └───────┘
   │     │
   └─────┤
         │
         ▼
┌─────────────────┐
│  Student        │
│  Uploads Work   │
│  - File Upload  │
│  - Text Entry   │
│  - URL Link     │
│  - Code Repo    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Plagiarism     │
│  Check          │
│  (Optional)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Submit         │
│  Assignment     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify         │
│  Instructor     │
└─────────────────┘

     === Instructor Review ===

┌─────────────────┐
│  Instructor     │
│  Views          │
│  Submissions    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review Work    │
│  - Read/View    │
│  - Run Code     │
│  - Check        │
│    Plagiarism   │
│    Report       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Grade with     │
│  Rubric         │
│  & Add Feedback │
│  - Inline       │
│    Comments     │
│  - Overall      │
│    Feedback     │
│  - Score        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌───────┐ ┌──────────┐
│Accept │ │Request   │
│Grade  │ │Resubmit  │
└──┬────┘ └────┬─────┘
   │           │
   │           └──► Notify Student
   │                to Revise
   ▼
┌─────────────────┐
│  Update         │
│  Gradebook &    │
│  Progress       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify Student │
│  of Grade       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Assignment / สร้างงาน (ผู้สอน)**
   - กำหนดชื่อ, คำสั่ง, วันกำหนดส่ง
   - กำหนดคะแนนเต็มและเกณฑ์การให้คะแนน (Rubric)
   - กำหนดประเภทไฟล์ที่ยอมรับ (.pdf, .docx, .zip)
   - กำหนดขนาดไฟล์สูงสุด
   - ตั้งค่า Late Submission (ยอมรับ/ไม่ยอมรับ/หักคะแนน)

2. **Student Views Assignment / นักเรียนดูรายละเอียด**
   - แสดงคำสั่ง, Rubric, วันกำหนดส่ง
   - แสดงสถานะ: Open / Past Due / Closed
   - แสดงจำนวนครั้งที่ส่งได้

3. **Check Deadline / ตรวจสอบกำหนดส่ง**
   - Open: ส่งได้ตามปกติ
   - Past Due + Late Accepted: ส่งได้แต่มีเครื่องหมาย Late
   - Closed: ไม่สามารถส่งได้

4. **Upload Work / อัปโหลดงาน**
   - File Upload: อัปโหลดไฟล์งาน
   - Text Entry: พิมพ์ตอบในระบบ (Rich Text Editor)
   - URL Link: ส่งลิงก์ภายนอก
   - Code Repository: เชื่อม Git Repository

5. **Plagiarism Check / ตรวจการคัดลอก**
   - ตรวจกับ Turnitin / Copyscape (ถ้าเปิดใช้)
   - สร้าง Similarity Report
   - แจ้งเตือนถ้าคะแนนความคล้ายสูง

6. **Submit / ส่งงาน**
   - บันทึกงานพร้อม Timestamp
   - ส่ง Notification ให้ผู้สอน
   - แสดง Confirmation ให้นักเรียน

7. **Instructor Review / ผู้สอนตรวจงาน**
   - เปิดดูงานที่ส่งมา
   - ใส่ Inline Comments บนไฟล์
   - ตรวจ Plagiarism Report

8. **Grade & Feedback / ให้คะแนนและ Feedback**
   - ให้คะแนนตาม Rubric
   - เขียน Overall Feedback
   - Accept Grade หรือ Request Resubmission

9. **Resubmission / ส่งงานใหม่**
   - ถ้าผู้สอนขอให้แก้ไข → แจ้งเตือนนักเรียน
   - นักเรียนแก้ไขและส่งใหม่
   - ผู้สอนตรวจอีกครั้ง

10. **Update Gradebook / อัปเดตสมุดคะแนน**
    - บันทึกคะแนนลง Gradebook
    - อัปเดต Progress ของ Module
    - แจ้งเตือนนักเรียนเรื่องคะแนน

---

### 6. Progress Tracking Flow / Flow การติดตามความก้าวหน้า

```
┌─────────────────────────────────────┐
│  Student Activity Event             │
│  (Video Watch / Quiz Done /         │
│   Assignment Graded / Module Done)  │
└──────────────────┬──────────────────┘
                   │
                   ▼
┌─────────────────────────────────────┐
│  Progress Service                   │
│  Receives Event                     │
└──────────────────┬──────────────────┘
                   │
      ┌────────────┼────────────┐
      │            │            │
      ▼            ▼            ▼
┌──────────┐ ┌──────────┐ ┌──────────┐
│Module    │ │Quiz      │ │Time      │
│Completion│ │Scores    │ │Tracking  │
│Tracker   │ │Tracker   │ │Service   │
└────┬─────┘ └────┬─────┘ └────┬─────┘
     │            │            │
     └────────────┼────────────┘
                  │
                  ▼
┌─────────────────────────────────────┐
│  Calculate Overall Progress         │
│  - Modules Completed / Total        │
│  - Weighted by Module Type          │
│  - Include Quiz/Assignment Scores   │
└──────────────────┬──────────────────┘
                   │
                   ▼
┌─────────────────────────────────────┐
│  Update Student Progress Record     │
│  {                                  │
│    courseId, studentId,             │
│    modulesCompleted: 8/12,          │
│    overallProgress: 67%,            │
│    quizAvgScore: 85%,               │
│    totalTimeSpent: "14h 30m",       │
│    lastAccessedAt: timestamp        │
│  }                                  │
└──────────────────┬──────────────────┘
                   │
                   ▼
┌─────────────────────────────────────┐
│  Check Milestones                   │
│  - 25% → Encourage Notification     │
│  - 50% → Halfway Badge             │
│  - 75% → Almost There              │
│  - 100% → Certificate Trigger      │
└──────────────────┬──────────────────┘
                   │
              ┌────┴────┐
              │         │
              ▼         ▼
        ┌──────────┐ ┌──────────┐
        │Not 100%  │ │100%      │
        │Continue  │ │Complete! │
        └──────────┘ └────┬─────┘
                          │
                          ▼
┌─────────────────────────────────────┐
│  Trigger Certificate Generation     │
│  & Completion Notification          │
└─────────────────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Activity Event / เหตุการณ์กิจกรรม**
   - ทุกกิจกรรมของนักเรียนจะ Emit Event เข้าสู่ Progress Service
   - Event Types: `video.watched`, `quiz.completed`, `assignment.graded`, `module.completed`
   - แต่ละ Event มี Payload: studentId, courseId, moduleId, data

2. **Module Completion Tracker / ติดตามการเรียนจบ Module**
   - นับจำนวน Module ที่เรียนจบ
   - แยกตามประเภท: Video, Document, Quiz, Assignment
   - คำนวณ Weight ตามประเภท (เช่น Quiz มี Weight สูงกว่า Video)

3. **Quiz Scores Tracker / ติดตามคะแนน Quiz**
   - บันทึกคะแนนทุก Quiz ที่ทำ
   - คำนวณคะแนนเฉลี่ย
   - ติดตามจำนวนครั้งที่ทำแต่ละ Quiz

4. **Time Tracking Service / บริการติดตามเวลา**
   - บันทึกเวลาที่ใช้เรียนแต่ละ Module
   - รวมเวลาทั้งหมดของคอร์ส
   - ตรวจจับ Idle Time (ไม่นับเวลาที่ไม่ได้ใช้งาน)
   - Heartbeat ทุก 30 วินาที

5. **Calculate Overall Progress / คำนวณความก้าวหน้ารวม**
   - สูตร: `(completedModules / totalModules) × 100`
   - หรือ Weighted: แต่ละ Module Type มี Weight ต่างกัน
   - รวม Quiz Score เป็นส่วนหนึ่งของ Progress (ถ้ากำหนด)

6. **Update Progress Record / อัปเดตบันทึกความก้าวหน้า**
   - อัปเดตใน Database แบบ Real-time
   - แสดงบน Student Dashboard
   - ผู้สอนเห็น Progress ของนักเรียนทุกคน

7. **Milestone Check / ตรวจสอบ Milestone**
   - 25%: ส่ง Notification ให้กำลังใจ
   - 50%: ได้รับ Badge "Halfway There"
   - 75%: ส่ง Notification "Almost There!"
   - 100%: Trigger การออกใบรับรอง

8. **Certificate Trigger / เรียกใช้การออกใบรับรอง**
   - ตรวจสอบเงื่อนไขการออกใบรับรอง
   - ส่งเข้า Certificate Generation Flow
   - แจ้งเตือนนักเรียนว่าเรียนจบแล้ว

---

### 7. Discussion Forum Flow / Flow กระดานสนทนา

```
┌─────────────────┐
│  User Creates   │
│  New Thread     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  - Title        │
│  - Content      │
│  - Category/Tag │
│  - Attachments  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Content        │
│  Moderation     │
│  - Spam Check   │
│  - Profanity    │
│    Filter       │
│  - Auto-flag    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Flagged│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Queue for
   │              Manual Review
   ▼
┌─────────────────┐
│  Publish Thread │
│  to Forum       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify Course  │
│  Participants   │
│  (if subscribed)│
└─────────────────┘

     === Reply & Interaction ===

┌─────────────────┐
│  User Views     │
│  Thread         │
└────────┬────────┘
         │
    ┌────┼────────┬──────────┐
    │    │        │          │
    ▼    ▼        ▼          ▼
┌─────┐┌──────┐┌───────┐┌───────┐
│Reply││Upvote││Report ││Follow │
└──┬──┘└──┬───┘└──┬────┘└──┬────┘
   │      │       │        │
   ▼      ▼       ▼        ▼
┌─────┐┌──────┐┌───────┐┌───────┐
│Post ││Update││Send to││Get    │
│Reply││Vote  ││Mod    ││Notif  │
│     ││Count ││Queue  ││on New │
│     ││      ││       ││Reply  │
└──┬──┘└──────┘└───────┘└───────┘
   │
   ▼
┌─────────────────┐
│  Notify Thread  │
│  Author &       │
│  Followers      │
└─────────────────┘

     === Instructor Actions ===

┌─────────────────┐
│  Instructor     │
│  Views Forum    │
└────────┬────────┘
         │
    ┌────┼────────┬──────────┐
    │    │        │          │
    ▼    ▼        ▼          ▼
┌─────┐┌──────┐┌───────┐┌───────┐
│Reply││Pin   ││Mark   ││Close  │
│     ││Thread││Answer ││Thread │
└─────┘└──────┘└───────┘└───────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Thread / สร้างกระทู้ใหม่**
   - ผู้ใช้กรอกหัวข้อ, เนื้อหา, แท็ก/หมวดหมู่
   - แนบไฟล์หรือรูปภาพได้
   - รองรับ Markdown / Rich Text Editor

2. **Content Moderation / กรองเนื้อหา**
   - ตรวจ Spam ด้วย AI/ML Model
   - กรองคำหยาบ (Profanity Filter)
   - Auto-flag เนื้อหาที่อาจไม่เหมาะสม
   - ถ้า Flagged → ส่งเข้าคิวให้ Moderator ตรวจ

3. **Publish Thread / เผยแพร่กระทู้**
   - แสดงในกระดานสนทนาของคอร์ส
   - แจ้งเตือนผู้ที่ Subscribe หมวดหมู่นั้น

4. **Reply / ตอบกระทู้**
   - ตอบกลับแบบ Nested (Thread/Reply Tree)
   - รองรับ @Mention ผู้ใช้อื่น
   - แจ้งเตือนเจ้าของกระทู้และผู้ติดตาม

5. **Upvote / โหวตขึ้น**
   - ผู้ใช้กด Upvote คำตอบที่ดี
   - คำตอบที่มี Upvote มากจะแสดงด้านบน
   - ผู้ตอบได้รับ Points (Gamification)

6. **Report / แจ้งปัญหา**
   - แจ้งเนื้อหาที่ไม่เหมาะสม
   - ส่งเข้าคิว Moderation

7. **Follow / ติดตาม**
   - ติดตามกระทู้เพื่อรับ Notification เมื่อมีคำตอบใหม่

8. **Instructor Actions / การกระทำของผู้สอน**
   - **Pin Thread**: ปักหมุดกระทู้สำคัญ
   - **Mark as Answer**: ระบุคำตอบที่ถูกต้อง
   - **Close Thread**: ปิดกระทู้ไม่ให้ตอบเพิ่ม
   - **Reply**: ตอบกระทู้ (มี Badge "Instructor")

---

### 8. Live Class / Webinar Flow / Flow การเรียนสด

```
┌─────────────────┐
│  Instructor     │
│  Schedule       │
│  Live Session   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Configure      │
│  - Title        │
│  - Date/Time    │
│  - Duration     │
│  - Max Attend   │
│  - Recording    │
│    Enabled      │
│  - Chat Enabled │
│  - Q&A Enabled  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Room    │
│  (WebRTC /      │
│   Zoom API /    │
│   Custom)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify         │
│  Enrolled       │
│  Students       │
│  + Calendar     │
│    Invite       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Reminder  │
│  - 24h Before   │
│  - 1h Before    │
│  - 5min Before  │
└─────────────────┘

     === Live Session ===

┌─────────────────┐
│  Instructor     │
│  Starts Session │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Students Join  │
│  Room           │
│  (Waiting Room  │
│   Optional)     │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────┐
│  Live Session Active                │
│                                     │
│  ┌──────────┐  ┌──────────┐        │
│  │Video     │  │Screen    │        │
│  │Stream    │  │Share     │        │
│  └──────────┘  └──────────┘        │
│                                     │
│  ┌──────────┐  ┌──────────┐        │
│  │Live Chat │  │Q&A Panel │        │
│  └──────────┘  └──────────┘        │
│                                     │
│  ┌──────────┐  ┌──────────┐        │
│  │Whiteboard│  │Polls     │        │
│  └──────────┘  └──────────┘        │
│                                     │
│  ┌──────────┐  ┌──────────┐        │
│  │Raise Hand│  │Breakout  │        │
│  │          │  │Rooms     │        │
│  └──────────┘  └──────────┘        │
└──────────────────┬──────────────────┘
                   │
                   ▼
┌─────────────────────────────────────┐
│  Recording Service                  │
│  (if enabled)                       │
│  - Record Video + Audio             │
│  - Record Screen Share              │
│  - Record Chat Log                  │
└──────────────────┬──────────────────┘
                   │
                   ▼
┌─────────────────┐
│  Instructor     │
│  Ends Session   │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────┐
│  Post-Session Processing            │
│  - Process Recording                │
│  - Generate Transcript              │
│  - Save Chat Log                    │
│  - Record Attendance                │
│  - Update Progress (Attended)       │
└──────────────────┬──────────────────┘
                   │
                   ▼
┌─────────────────────────────────────┐
│  Make Recording Available           │
│  as On-Demand Content               │
└─────────────────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Schedule Live Session / ตั้งเวลาเรียนสด**
   - ผู้สอนกำหนดวัน เวลา และความยาว
   - กำหนดจำนวนผู้เข้าร่วมสูงสุด
   - เปิด/ปิดการบันทึก, แชท, Q&A

2. **Create Room / สร้างห้องเรียน**
   - สร้างห้องผ่าน WebRTC / Zoom API / Jitsi / Custom
   - Generate Join Link สำหรับผู้เข้าร่วม

3. **Notify Students / แจ้งเตือนนักเรียน**
   - ส่ง Email + Push Notification + In-App
   - สร้าง Calendar Invite (.ics)
   - ส่ง Reminder ก่อน 24 ชม., 1 ชม., 5 นาที

4. **Students Join / นักเรียนเข้าร่วม**
   - เข้าผ่าน Join Link
   - Waiting Room (ถ้าเปิดไว้) → ผู้สอนอนุมัติ
   - ตรวจสอบกล้องและไมโครโฟน

5. **Live Session Features / ฟีเจอร์ระหว่างเรียน**
   - **Video Stream**: สตรีมวิดีโอผู้สอนและนักเรียน
   - **Screen Share**: แชร์หน้าจอ/สไลด์
   - **Live Chat**: แชทข้อความระหว่างเรียน
   - **Q&A Panel**: ถาม-ตอบแบบเรียงลำดับ
   - **Whiteboard**: กระดานเขียนร่วมกัน
   - **Polls**: โพลสำรวจความคิดเห็น
   - **Raise Hand**: ยกมือขอพูด
   - **Breakout Rooms**: แบ่งกลุ่มย่อย

6. **Recording / บันทึกการเรียน**
   - บันทึก Video + Audio ของ Session
   - บันทึก Screen Share แยก
   - บันทึก Chat Log

7. **End Session / สิ้นสุดการเรียน**
   - ผู้สอนกดจบ Session
   - แสดงสรุป: จำนวนผู้เข้าร่วม, ระยะเวลา

8. **Post-Session Processing / ประมวลผลหลังเรียน**
   - Transcode Recording → หลายความละเอียด
   - สร้าง Transcript อัตโนมัติ (Speech-to-Text)
   - บันทึก Attendance List
   - อัปเดต Progress ของนักเรียนที่เข้าร่วม
   - เผยแพร่ Recording เป็น On-Demand Content

---

### 9. Certificate Generation Flow / Flow การออกใบรับรอง

```
┌─────────────────┐
│  Student        │
│  Completes      │
│  Course (100%)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check          │
│  Completion     │
│  Criteria       │
│  - All Modules  │
│    Done         │
│  - Min Quiz     │
│    Score Met    │
│  - Assignments  │
│    Graded       │
│  - Attendance   │
│    Met (if Live)│
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌───────────┐
│All   │  │Criteria   │
│Met   │  │Not Met    │
└──┬───┘  └─────┬─────┘
   │            │
   │            └──► Show Missing
   │                 Requirements
   ▼
┌─────────────────┐
│  Generate       │
│  Unique         │
│  Certificate ID │
│  (UUID + Hash)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Build          │
│  Certificate    │
│  Data           │
│  - Student Name │
│  - Course Title │
│  - Completion   │
│    Date         │
│  - Score        │
│  - Instructor   │
│    Name         │
│  - Cert ID      │
│  - QR Code      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Render         │
│  Certificate    │
│  from Template  │
│  (PDF)          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Store          │
│  Certificate    │
│  - PDF in S3    │
│  - Record in DB │
│  - Verification │
│    Hash         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify Student │
│  - Email with   │
│    PDF Attached  │
│  - In-App       │
│    Notification │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Student Can    │
│  - Download PDF │
│  - Share Link   │
│  - Add to       │
│    LinkedIn     │
└─────────────────┘

     === Verification ===

┌─────────────────┐
│  Third Party    │
│  Verifies Cert  │
│  (via URL/QR)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Lookup by      │
│  Certificate ID │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         │
   ▼         └──► Show Error
┌─────────────────┐
│  Show Verified  │
│  Certificate    │
│  Details        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Course Completion / เรียนจบคอร์ส**
   - Progress ถึง 100% → Trigger Certificate Flow
   - หรือผู้สอนอนุมัติให้ออกใบรับรองด้วยตนเอง

2. **Check Completion Criteria / ตรวจสอบเกณฑ์**
   - เรียนจบทุก Module
   - คะแนน Quiz เฉลี่ยผ่านเกณฑ์ (เช่น ≥ 70%)
   - Assignment ได้รับคะแนนทุกชิ้น
   - เข้าร่วม Live Class ตามเกณฑ์ (ถ้ามี)
   - ถ้าไม่ครบ → แสดงสิ่งที่ยังขาด

3. **Generate Certificate ID / สร้างรหัสใบรับรอง**
   - สร้าง UUID + Hash ที่ไม่ซ้ำกัน
   - ใช้สำหรับ Verification ภายหลัง

4. **Build Certificate Data / สร้างข้อมูลใบรับรอง**
   - ชื่อนักเรียน, ชื่อคอร์ส, วันที่เรียนจบ
   - คะแนนรวม, ชื่อผู้สอน
   - Certificate ID, QR Code สำหรับ Verify

5. **Render Certificate / Render ใบรับรอง**
   - ใช้ Template PDF (ปรับแต่งได้ตามคอร์ส)
   - ใส่ข้อมูลลงใน Template
   - สร้าง QR Code ที่ลิงก์ไป Verification URL

6. **Store Certificate / จัดเก็บใบรับรอง**
   - อัปโหลด PDF ไป Object Storage (S3)
   - บันทึก Record ใน Database
   - เก็บ Verification Hash

7. **Notify & Deliver / แจ้งเตือนและส่งมอบ**
   - ส่ง Email พร้อมแนบ PDF
   - Push Notification ในแอป
   - นักเรียนดาวน์โหลด PDF, แชร์ลิงก์, เพิ่มใน LinkedIn

8. **Verification / การยืนยันความถูกต้อง**
   - บุคคลภายนอกสแกน QR Code หรือเข้า URL
   - ค้นหาด้วย Certificate ID
   - แสดงข้อมูลใบรับรอง: ชื่อ, คอร์ส, วันที่, สถานะ

---

### 10. Instructor Dashboard Flow / Flow แดชบอร์ดผู้สอน

```
┌─────────────────┐
│  Instructor     │
│  Login          │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────────────┐
│  Instructor Dashboard                        │
│                                              │
│  ┌──────────────────────────────────────┐   │
│  │  Overview Cards                       │   │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐│   │
│  │  │Total    │ │Total    │ │Total    ││   │
│  │  │Students │ │Revenue  │ │Courses  ││   │
│  │  │ 1,234   │ │ ฿450K   │ │   8     ││   │
│  │  └─────────┘ └─────────┘ └─────────┘│   │
│  │  ┌─────────┐ ┌─────────┐            │   │
│  │  │Avg      │ │Pending  │            │   │
│  │  │Rating   │ │Reviews  │            │   │
│  │  │ 4.7★    │ │  23     │            │   │
│  │  └─────────┘ └─────────┘            │   │
│  └──────────────────────────────────────┘   │
│                                              │
│  ┌──────────────────────────────────────┐   │
│  │  Quick Actions                        │   │
│  │  [+ New Course] [Schedule Live Class] │   │
│  │  [View Q&A]     [Export Data]         │   │
│  └──────────────────────────────────────┘   │
└──────────────────┬──────────────────────────┘
                   │
      ┌────────────┼────────────┬────────────┐
      │            │            │            │
      ▼            ▼            ▼            ▼
┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐
│Student   │ │Revenue   │ │Course    │ │Ratings & │
│Analytics │ │Analytics │ │Perform.  │ │Reviews   │
└────┬─────┘ └────┬─────┘ └────┬─────┘ └────┬─────┘
     │            │            │            │
     ▼            ▼            ▼            ▼
┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐
│- Enroll  │ │- Daily/  │ │- Comple- │ │- Avg     │
│  Trends  │ │  Monthly │ │  tion    │ │  Rating  │
│- Active  │ │  Revenue │ │  Rate    │ │- Recent  │
│  Users   │ │- Revenue │ │- Drop-off│ │  Reviews │
│- Drop-off│ │  per     │ │  Points  │ │- Response│
│  Rate    │ │  Course  │ │- Popular │ │  Rate    │
│- Geo     │ │- Coupon  │ │  Modules │ │- Senti-  │
│  Data    │ │  Usage   │ │- Quiz    │ │  ment    │
│          │ │- Refunds │ │  Scores  │ │  Analysis│
└──────────┘ └──────────┘ └──────────┘ └──────────┘
```

**ขั้นตอนการทำงาน:**

1. **Dashboard Overview / ภาพรวม Dashboard**
   - แสดง Summary Cards: จำนวนนักเรียนทั้งหมด, รายได้, จำนวนคอร์ส
   - แสดงคะแนนเฉลี่ย, จำนวนงานที่รอตรวจ
   - Quick Actions สำหรับการทำงานบ่อย

2. **Student Analytics / วิเคราะห์ข้อมูลนักเรียน**
   - **Enrollment Trends**: กราฟการลงทะเบียนรายวัน/สัปดาห์/เดือน
   - **Active Users**: จำนวนนักเรียนที่ Active ในช่วงเวลา
   - **Drop-off Rate**: อัตราการเลิกเรียนกลางคัน
   - **Geographic Data**: แผนที่แสดงตำแหน่งนักเรียน
   - **Completion Funnel**: Funnel แสดงจำนวนคนที่เรียนจบแต่ละ Stage

3. **Revenue Analytics / วิเคราะห์รายได้**
   - **Revenue Over Time**: กราฟรายได้รายวัน/เดือน
   - **Revenue per Course**: รายได้แยกตามคอร์ส
   - **Coupon Usage**: สถิติการใช้คูปอง
   - **Refund Rate**: อัตราการขอคืนเงิน
   - **Payout History**: ประวัติการจ่ายเงินให้ผู้สอน

4. **Course Performance / ประสิทธิภาพคอร์ส**
   - **Completion Rate**: อัตราการเรียนจบของแต่ละคอร์ส
   - **Drop-off Points**: Module ที่นักเรียนเลิกเรียนมากที่สุด
   - **Popular Modules**: Module ที่ได้รับความนิยม
   - **Quiz Score Distribution**: การกระจายคะแนน Quiz
   - **Average Time to Complete**: เวลาเฉลี่ยที่ใช้เรียนจบ

5. **Ratings & Reviews / คะแนนและรีวิว**
   - **Average Rating**: คะแนนเฉลี่ยของคอร์ส
   - **Recent Reviews**: รีวิวล่าสุดจากนักเรียน
   - **Response Rate**: อัตราการตอบกลับรีวิว
   - **Sentiment Analysis**: วิเคราะห์ความรู้สึกจากรีวิว (Positive/Negative)

---

### 11. Gamification Flow / Flow ระบบเกมมิฟิเคชัน

```
┌─────────────────────────────────────┐
│  Student Activity Event             │
│  (Any Learning Activity)            │
└──────────────────┬──────────────────┘
                   │
                   ▼
┌─────────────────────────────────────┐
│  Gamification Engine                │
│  Evaluate Rules                     │
└──────────────────┬──────────────────┘
                   │
      ┌────────────┼────────────┬────────────┐
      │            │            │            │
      ▼            ▼            ▼            ▼
┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐
│  Points  │ │  Badges  │ │  Streaks │ │  Quests  │
│  System  │ │  System  │ │  System  │ │  System  │
└────┬─────┘ └────┬─────┘ └────┬─────┘ └────┬─────┘
     │            │            │            │
     ▼            ▼            ▼            ▼
┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐
│Award     │ │Check     │ │Update    │ │Check     │
│Points    │ │Badge     │ │Streak    │ │Quest     │
│          │ │Criteria  │ │Counter   │ │Progress  │
│+10 Video │ │          │ │          │ │          │
│+20 Quiz  │ │          │ │          │ │          │
│+30 Assign│ │          │ │          │ │          │
│+50 Course│ │          │ │          │ │          │
└────┬─────┘ └────┬─────┘ └────┬─────┘ └────┬─────┘
     │            │            │            │
     │       ┌────┴────┐  ┌───┴────┐  ┌────┴────┐
     │       │         │  │        │  │         │
     │       ▼         ▼  ▼        ▼  ▼         ▼
     │   ┌──────┐ ┌─────┐┌────┐┌─────┐┌─────┐┌─────┐
     │   │Award │ │Not  ││Keep││Break││Done ││Not  │
     │   │Badge │ │Yet  ││    ││     ││Quest││Yet  │
     │   └──┬───┘ └─────┘└────┘└──┬──┘└──┬──┘└─────┘
     │      │                     │      │
     │      │                     │      │
     └──────┴─────────────────────┴──────┘
                      │
                      ▼
┌─────────────────────────────────────┐
│  Update Total Points / XP           │
└──────────────────┬──────────────────┘
                   │
                   ▼
┌─────────────────────────────────────┐
│  Check Level Up                     │
│  Level 1: 0-100 XP                  │
│  Level 2: 101-300 XP                │
│  Level 3: 301-600 XP                │
│  Level 4: 601-1000 XP               │
│  Level 5: 1001+ XP                  │
└──────────────────┬──────────────────┘
                   │
              ┌────┴────┐
              │         │
              ▼         ▼
        ┌──────────┐ ┌──────────┐
        │No Level  │ │Level Up! │
        │Change    │ │          │
        └──────────┘ └────┬─────┘
                          │
                          ▼
┌─────────────────────────────────────┐
│  Show Level Up Animation            │
│  & Unlock Rewards                   │
│  - Profile Frame                    │
│  - Custom Title                     │
│  - Discount Coupon                  │
└──────────────────┬──────────────────┘
                   │
                   ▼
┌─────────────────────────────────────┐
│  Update Leaderboard                 │
│  - Course Leaderboard               │
│  - Global Leaderboard               │
│  - Weekly/Monthly Reset             │
└──────────────────┬──────────────────┘
                   │
                   ▼
┌─────────────────────────────────────┐
│  Send Notification                  │
│  - Points Earned                    │
│  - Badge Unlocked                   │
│  - Level Up                         │
│  - Leaderboard Rank Change          │
└─────────────────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Activity Event / เหตุการณ์กิจกรรม**
   - ทุกกิจกรรมการเรียนจะถูกส่งเข้า Gamification Engine
   - ตัวอย่าง: ดูวิดีโอจบ, ทำ Quiz ผ่าน, ส่งงาน, เรียนจบคอร์ส

2. **Points System / ระบบคะแนน**
   - +10 XP: ดูวิดีโอจบ 1 บท
   - +20 XP: ทำ Quiz ผ่าน
   - +30 XP: ส่ง Assignment ได้คะแนนดี
   - +50 XP: เรียนจบ 1 คอร์ส
   - +5 XP: ตอบกระทู้ใน Forum
   - +100 XP: รีวิวคอร์ส
   - Bonus Points: ทำ Quiz ได้ 100%, ส่งงานก่อนกำหนด

3. **Badges System / ระบบ Badge**
   - **First Steps**: ลงทะเบียนคอร์สแรก
   - **Quick Learner**: เรียนจบคอร์สภายใน 1 สัปดาห์
   - **Perfect Score**: ทำ Quiz ได้ 100%
   - **Helping Hand**: ตอบกระทู้ 50 ครั้ง
   - **Bookworm**: เรียนจบ 5 คอร์ส
   - **Master**: เรียนจบ 20 คอร์ส
   - **Streak Champion**: เข้าเรียนต่อเนื่อง 30 วัน

4. **Streaks System / ระบบ Streak**
   - นับจำนวนวันที่เข้าเรียนต่อเนื่อง
   - ถ้าขาด 1 วัน → Streak Reset เป็น 0
   - Streak Freeze: ใช้ป้องกัน Streak Reset (จำกัด 2 ครั้ง/เดือน)
   - Milestone: 7 วัน, 30 วัน, 100 วัน → ได้ Bonus Points

5. **Quests System / ระบบเควส**
   - Daily Quest: "ดูวิดีโอ 2 บทวันนี้" (+15 XP)
   - Weekly Quest: "ทำ Quiz 3 ครั้งในสัปดาห์นี้" (+50 XP)
   - Monthly Challenge: "เรียนจบ 1 คอร์สภายในเดือนนี้" (+200 XP)

6. **Level System / ระบบเลเวล**
   - Level 1 (Beginner): 0–100 XP
   - Level 2 (Learner): 101–300 XP
   - Level 3 (Scholar): 301–600 XP
   - Level 4 (Expert): 601–1,000 XP
   - Level 5 (Master): 1,001+ XP
   - Level Up → Animation + Unlock Rewards

7. **Leaderboard / กระดานผู้นำ**
   - Course Leaderboard: อันดับภายในคอร์ส
   - Global Leaderboard: อันดับทั้งระบบ
   - Weekly/Monthly Leaderboard: รีเซ็ตรายสัปดาห์/เดือน
   - แสดง Top 10, อันดับของตัวเอง

8. **Notifications / การแจ้งเตือน**
   - แจ้งเตือนเมื่อได้ Points, Badge, Level Up
   - แจ้งเตือนเมื่ออันดับ Leaderboard เปลี่ยน
   - แจ้งเตือน Daily Quest ใหม่

---

## 📝 Notes / หมายเหตุ

### SCORM & xAPI Compliance / การรองรับมาตรฐาน

- **SCORM 1.2 / 2004**: รองรับการ Import SCORM Package จาก Authoring Tools (Articulate, Adobe Captivate)
- **xAPI (Experience API / Tin Can)**: ติดตาม Learning Activity ด้วย xAPI Statements
  - Format: `Actor + Verb + Object` เช่น "John completed Module 3"
  - ส่งข้อมูลเข้า Learning Record Store (LRS)
- **cmi5**: รองรับ cmi5 สำหรับ Content ที่เป็นมาตรฐานใหม่
- **LTI (Learning Tools Interoperability)**: เชื่อมต่อกับ External Tools (เช่น virtual lab, simulation)

### Video Hosting & Streaming / การจัดการวิดีโอ

- **Storage**: ใช้ Object Storage (AWS S3 / MinIO) สำหรับเก็บไฟล์ต้นฉบับ
- **Transcoding**: ใช้ FFmpeg / AWS MediaConvert แปลงเป็นหลายความละเอียด
  - 360p (Mobile), 720p (Standard), 1080p (HD)
- **Streaming Protocol**: HLS (HTTP Live Streaming) หรือ DASH (Dynamic Adaptive Streaming over HTTP)
- **CDN**: ใช้ CloudFront / Cloudflare เพื่อลด Latency
- **DRM**: ใช้ Widevine / FairPlay ป้องกันการคัดลอก
- **Bandwidth**: ประมาณ 1 GB/ชม. สำหรับ HD Streaming
- **Alternative**: ใช้ Vimeo OTT / Mux / Bunny Stream สำหรับ Managed Solution

### Performance Optimization / การปรับประสิทธิภาพ

- **Caching Strategy**:
  - Course Catalog: Cache 5 นาที (Redis)
  - Course Detail: Cache 15 นาที
  - User Progress: Cache 1 นาที (Invalidate on Update)
  - Video Metadata: Cache 1 ชม.
- **Database**:
  - Index: `enrollments(student_id, course_id)`, `progress(student_id, module_id)`, `quiz_attempts(student_id, quiz_id)`
  - Partitioning: แบ่ง Table ตาม `created_at` สำหรับ Analytics Data
  - Read Replica: ใช้สำหรับ Dashboard / Analytics Query
- **Content Delivery**:
  - Lazy Load Module Content
  - Prefetch Next Module เมื่อเรียน Module ปัจจุบันใกล้จบ
  - Image Optimization: WebP + Responsive Images
- **Search**:
  - Elasticsearch สำหรับ Full-text Search คอร์ส
  - Autocomplete / Suggestion
  - Faceted Search (กรองหลายเงื่อนไขพร้อมกัน)

### Accessibility / การเข้าถึง

- **WCAG 2.1 AA Compliance**: รองรับมาตรฐานการเข้าถึงสำหรับผู้พิการ
- **Video**:
  - Closed Captions / Subtitles สำหรับทุกวิดีโอ
  - Audio Descriptions (คำบรรยายสำหรับผู้พิการทางสายตา)
  - Transcript ข้อความเต็ม
- **Screen Reader**: รองรับ ARIA Labels, Semantic HTML
- **Keyboard Navigation**: ใช้งานทุกฟีเจอร์ด้วย Keyboard ได้
- **Color Contrast**: อัตราส่วนความคมชัดอย่างน้อย 4.5:1
- **Text Resize**: รองรับการปรับขนาดตัวอักษร 200% โดยไม่เสีย Layout
- **Alternative Formats**: รองรับการดาวน์โหลดเอกสารเป็น Plain Text

### Integration / การเชื่อมต่อระบบภายนอก

- **Payment Gateway**: Stripe / Omise / PayPal สำหรับรับชำระเงิน
- **Email Service**: SendGrid / Amazon SES สำหรับ Email Transactional
- **Push Notification**: Firebase Cloud Messaging (FCM) / APNs
- **Calendar**: Google Calendar / Outlook Calendar Integration
- **Social Login**: Google, Facebook, Apple Sign-In
- **Analytics**: Google Analytics / Mixpanel สำหรับ User Behavior
- **Storage**: AWS S3 / Google Cloud Storage / MinIO
- **Search**: Elasticsearch / Algolia / Meilisearch
- **Video Conference**: Zoom API / Jitsi Meet / Daily.co / Agora
- **AI Features**:
  - Auto-generate Quiz จากเนื้อหา
  - AI Tutor (Chatbot ตอบคำถามจากเนื้อหาคอร์ส)
  - Auto-subtitle Generation (Whisper API)
  - Content Recommendation Engine
  - Plagiarism Detection
- **SSO**: SAML 2.0 / OAuth 2.0 สำหรับ Enterprise
- **Webhook**: ส่ง Event ไปยังระบบภายนอก (Enrollment, Completion, Certificate)
