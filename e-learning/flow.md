# E-Learning / MOOC System Flow / Flow ระบบ E-Learning และคอร์สออนไลน์

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ E-Learning/MOOC ครอบคลุมกระบวนการ Course Marketplace การรับสมัครผู้สอน Video Hosting เนื้อหาเชิงโต้ตอบ การออกใบรับรอง และระบบแบ่งรายได้

> **หมายเหตุ:** ระบบต้องรองรับ Concurrent Learners จำนวนมาก, Video Streaming คุณภาพสูง และปฏิบัติตามมาตรฐาน SCORM/xAPI สำหรับ Learning Analytics

---

## 🔄 Core Flows / Flow หลัก

### 1. Course Marketplace Flow / Flow ตลาดคอร์สเรียน

```
┌─────────────────┐
│  Learner Visits │
│  Marketplace    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Browse / Search│
│  Courses        │
│  - Category     │
│  - Keyword      │
│  - Trending     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  View Course    │
│  Landing Page   │
│  - Intro Video  │
│  - Syllabus     │
│  - Reviews      │
│  - Instructor   │
│  - Price        │
└────────┬────────┘
         │
    ┌────┴──────────┐
    │               │
    ▼               ▼
┌──────────┐  ┌──────────┐
│Free      │  │Paid      │
│Course    │  │Course    │
└────┬─────┘  └────┬─────┘
     │              │
     │              ▼
     │        ┌──────────┐
     │        │Add to    │
     │        │Cart      │
     │        └────┬─────┘
     │             │
     │             ▼
     │        ┌──────────┐
     │        │Checkout  │
     │        │& Payment │
     │        │- Card    │
     │        │- Wallet  │
     │        │- Coupon  │
     │        └────┬─────┘
     │             │
     └─────────────┘
              │
              ▼
┌─────────────────┐
│  Enrolled       │
│  Start Learning │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Browse / Search Courses / เรียกดู/ค้นหาคอร์ส**
   - ค้นหาตาม Category (Programming, Design, Business, ...)
   - Keyword Search + Autocomplete
   - แสดง Trending, Best Sellers, New Releases

2. **View Course Landing Page / ดูหน้าคอร์ส**
   - วิดีโอแนะนำคอร์ส (2-3 นาที)
   - หลักสูตรและเนื้อหาแต่ละบท
   - รีวิวและคะแนนจากผู้เรียน
   - ข้อมูลผู้สอนและราคา

3. **Free vs Paid / ฟรีหรือเสียเงิน**
   - Free: ลงทะเบียนทันที
   - Paid: เพิ่มลงตะกร้า → ชำระเงิน
   - รองรับ Coupon/Promotion Code

4. **Checkout & Payment / ชำระเงิน**
   - รองรับบัตรเครดิต/เดบิต, E-Wallet, Bank Transfer
   - ใช้ Coupon Code ลดราคา
   - รองรับ Bundle (ซื้อหลายคอร์สพร้อมกัน)

5. **Enrolled / ลงทะเบียนสำเร็จ**
   - เข้าเรียนได้ทันที (Lifetime Access)
   - แจ้งเตือนผู้สอนเรื่องนักเรียนใหม่
   - เพิ่มลง My Courses

---

### 2. Instructor Onboarding Flow / Flow การรับสมัครผู้สอน

```
┌─────────────────┐
│  Instructor     │
│  Application    │
│  - Profile      │
│  - Expertise    │
│  - Sample Video │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review         │
│  Application    │
│  - Quality      │
│  - Credentials  │
│  - Market Fit   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Accept│  │Reject│
└──┬───┘  └──┬───┘
   │         └──► Feedback & Re-apply
   ▼
┌─────────────────┐
│  Complete       │
│  Instructor     │
│  Profile        │
│  - Bio          │
│  - Photo        │
│  - Social Links │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Setup Payout   │
│  - Bank Account │
│  - Tax Info     │
│  - Revenue %    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Access Course  │
│  Creation Tools │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Application / สมัครเป็นผู้สอน**
   - กรอก Profile และ Expertise
   - อัปโหลดวิดีโอตัวอย่างการสอน (5-10 นาที)
   - ระบุหัวข้อที่ต้องการสอน

2. **Review / ตรวจสอบ**
   - ทีม QA ตรวจคุณภาพวิดีโอและเนื้อหา
   - ตรวจ Credentials / ประสบการณ์
   - ประเมิน Market Demand สำหรับหัวข้อ

3. **Complete Profile / กรอกข้อมูลเพิ่มเติม**
   - เขียน Bio ผู้สอน
   - อัปโหลดรูป Profile
   - เชื่อม Social Media

4. **Setup Payout / ตั้งค่าการจ่ายเงิน**
   - ลงทะเบียนบัญชีธนาคาร
   - กรอกข้อมูลภาษี
   - ตกลงอัตราแบ่งรายได้ (เช่น 70/30)

5. **Access Tools / เข้าถึงเครื่องมือ**
   - เข้าสู่ Instructor Dashboard
   - เข้าถึง Course Creation Studio
   - ดูคู่มือการสร้างคอร์สคุณภาพ

---

### 3. Video Hosting & Streaming Flow / Flow การจัดเก็บและสตรีมวิดีโอ

```
┌─────────────────┐
│  Instructor     │
│  Uploads Video  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Upload to      │
│  Object Storage │
│  (S3/GCS)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Transcode      │
│  (FFmpeg/Cloud) │
│  - 240p/360p    │
│  - 480p/720p    │
│  - 1080p/4K     │
│  - HLS/DASH     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  - Thumbnail    │
│  - Subtitles    │
│    (Auto-CC)    │
│  - Duration     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  DRM Protection │
│  (Widevine/     │
│   FairPlay)     │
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
│  Adaptive       │
│  Streaming to   │
│  Learner        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Upload Video / อัปโหลดวิดีโอ**
   - รองรับ MP4, MOV, AVI, MKV
   - Resumable Upload สำหรับไฟล์ใหญ่
   - จำกัดขนาดสูงสุด (เช่น 4GB/ไฟล์)

2. **Transcode / แปลงรูปแบบ**
   - แปลงเป็นหลาย Resolution (240p - 4K)
   - สร้าง HLS/DASH Segments สำหรับ Adaptive Streaming
   - ใช้ FFmpeg หรือ Cloud Transcoding (AWS MediaConvert)

3. **Generate Assets / สร้าง Asset**
   - สร้าง Thumbnail อัตโนมัติ (เลือกจาก Frame ที่น่าสนใจ)
   - สร้าง Subtitle/Caption อัตโนมัติ (AI Speech-to-Text)
   - คำนวณ Duration

4. **DRM Protection / ป้องกันลิขสิทธิ์**
   - ใช้ Widevine (Android/Chrome) + FairPlay (iOS/Safari)
   - ป้องกันการดาวน์โหลดโดยไม่ได้รับอนุญาต
   - Watermark แสดง User ID บนวิดีโอ

5. **CDN Distribution / กระจายผ่าน CDN**
   - กระจายไปยัง Edge Servers ทั่วโลก
   - ลด Latency สำหรับผู้เรียนในภูมิภาคต่างๆ
   - รองรับ Load Balancing

6. **Adaptive Streaming / สตรีมแบบปรับคุณภาพ**
   - ปรับ Resolution อัตโนมัติตามความเร็ว Internet
   - รองรับ Playback Speed (0.5x - 2x)
   - บันทึกตำแหน่งดูล่าสุด (Resume)

---

### 4. Interactive Content Flow / Flow เนื้อหาเชิงโต้ตอบ

```
┌─────────────────┐
│  Instructor     │
│  Creates Lesson │
└────────┬────────┘
         │
    ┌────┼──────────┬──────────┬──────────┐
    │    │          │          │          │
    ▼    ▼          ▼          ▼          ▼
┌─────┐┌─────┐┌────────┐┌────────┐┌──────────┐
│Video││Quiz ││Code    ││Discuss-││Assignment│
│     ││     ││Lab     ││ion     ││          │
└──┬──┘└──┬──┘└───┬────┘└───┬────┘└────┬─────┘
   │      │       │         │          │
   └──────┼───────┼─────────┼──────────┘
          │       │         │
          ▼       ▼         ▼
   ┌─────────────────────────────────┐
   │  Learner Progresses Through     │
   │  Content Sequentially           │
   │  ┌───────────────────────────┐  │
   │  │ Progress Bar: ████░░ 65% │  │
   │  └───────────────────────────┘  │
   └────────────┬────────────────────┘
                │
                ▼
   ┌─────────────────┐
   │  Completion     │
   │  Check          │
   │  - All Videos   │
   │  - All Quizzes  │
   │  - Assignments  │
   └────────┬────────┘
            │
       ┌────┴────┐
       │         │
       ▼         ▼
   ┌──────┐  ┌──────────┐
   │100%  │  │Incomplete│
   └──┬───┘  └────┬─────┘
      │           └──► Resume Learning
      ▼
   ┌─────────────────┐
   │  Course         │
   │  Completed!     │
   └─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Lesson / สร้างบทเรียน**
   - จัดเรียงเนื้อหาเป็น Section > Lesson
   - ผสมผสานเนื้อหาหลายรูปแบบ
   - กำหนดลำดับการเรียน (Sequential/Non-sequential)

2. **Content Types / ประเภทเนื้อหา**
   - **Video**: บทเรียนวิดีโอพร้อม Subtitle
   - **Quiz**: แบบทดสอบท้ายบท (Auto-grade)
   - **Code Lab**: เขียนโค้ดใน Browser (Sandbox Environment)
   - **Discussion**: ถาม-ตอบในแต่ละบท
   - **Assignment**: งานที่ต้องส่ง (Peer Review หรืออาจารย์ตรวจ)

3. **Progress Tracking / ติดตามความก้าวหน้า**
   - บันทึกบทเรียนที่เรียนจบ
   - แสดง Progress Bar (%)
   - บันทึกจุดที่ดูวิดีโอล่าสุด

4. **Completion Check / ตรวจสอบความสมบูรณ์**
   - ดูวิดีโอครบทุกบท
   - ทำ Quiz ผ่านเกณฑ์ (เช่น >= 70%)
   - ส่งงาน Assignment ครบ

---

### 5. Certification Flow / Flow การออกใบรับรอง

```
┌─────────────────┐
│  Learner        │
│  Completes      │
│  Course 100%    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Pass Final     │
│  Assessment     │
│  (Score >= 70%) │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         └──► Retry Assessment
   ▼
┌─────────────────┐
│  Generate       │
│  Certificate    │
│  - Name         │
│  - Course       │
│  - Date         │
│  - Cert ID      │
│  - QR Verify    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Blockchain     │
│  Record         │
│  (Optional)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Deliver        │
│  - PDF Download │
│  - Email        │
│  - LinkedIn     │
│    Share        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify Portal  │
│  (Public URL)   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Course Completion / เรียนจบ**
   - ตรวจสอบว่าเรียนครบ 100%
   - ทำ Assignment ครบทุกชิ้น

2. **Final Assessment / สอบสุดท้าย**
   - ข้อสอบ Comprehensive (ครอบคลุมทั้งคอร์ส)
   - เกณฑ์ผ่าน >= 70%
   - สามารถสอบซ้ำได้ (จำกัดจำนวนครั้ง)

3. **Generate Certificate / สร้างใบรับรอง**
   - สร้างใบรับรองแบบ PDF
   - ระบุชื่อผู้เรียน, ชื่อคอร์ส, วันที่
   - กำหนด Certificate ID ไม่ซ้ำ
   - แนบ QR Code สำหรับตรวจสอบ

4. **Blockchain Record / บันทึกบน Blockchain**
   - บันทึก Certificate Hash บน Blockchain (Optional)
   - ป้องกันการปลอมแปลง
   - ยืนยันได้ตลอดเวลา

5. **Deliver / จัดส่ง**
   - ดาวน์โหลด PDF
   - ส่งทาง Email
   - แชร์บน LinkedIn โดยตรง

6. **Verify Portal / พอร์ทัลตรวจสอบ**
   - URL สาธารณะสำหรับนายจ้างตรวจสอบ
   - ใส่ Certificate ID หรือสแกน QR Code
   - แสดงข้อมูลคอร์สและวันที่สำเร็จ

---

### 6. Revenue Share Flow / Flow ระบบแบ่งรายได้

```
┌─────────────────┐
│  Learner Pays   │
│  for Course     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Payment        │
│  Received       │
│  (Hold in       │
│   Escrow)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Deduct         │
│  - Platform Fee │
│    (e.g. 30%)   │
│  - Payment Fee  │
│    (e.g. 2.9%)  │
│  - Tax          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Refund Window  │
│  (30 days)      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│No    │  │Refund    │
│Refund│  │Requested │
└──┬───┘  └────┬─────┘
   │           └──► Process Refund
   ▼
┌─────────────────┐
│  Calculate      │
│  Instructor     │
│  Earnings       │
│  (e.g. 70%)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Monthly Payout │
│  Cycle          │
│  (Net 30/60)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Transfer to    │
│  Instructor     │
│  Bank Account   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Earnings       │
│  Report & Tax   │
│  Document       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Payment Received / รับเงิน**
   - เงินเข้า Escrow Account (ยังไม่แบ่ง)
   - บันทึกธุรกรรม
   - ออกใบเสร็จให้ผู้เรียน

2. **Deduct Fees / หักค่าธรรมเนียม**
   - Platform Fee (เช่น 30% ของราคาคอร์ส)
   - Payment Processing Fee (เช่น 2.9% + 1 บาท)
   - ภาษี (ถ้าต้องการ)

3. **Refund Window / ช่วงขอคืนเงิน**
   - ผู้เรียนขอคืนเงินภายใน 30 วัน
   - ถ้ามีการขอคืน: คืนเงินและหักจาก Earnings
   - ถ้าไม่มี: ดำเนินการจ่ายตามรอบ

4. **Calculate Earnings / คำนวณรายได้**
   - คำนวณรายได้ผู้สอน (เช่น 70% ของยอดหลังหักค่าธรรมเนียม)
   - คำนวณ Bonus ถ้ามี (Top Seller, Milestone)
   - สรุปยอดรายเดือน

5. **Monthly Payout / จ่ายรายเดือน**
   - รวบรวมยอดทั้งเดือน
   - ตรวจสอบยอดขั้นต่ำ (เช่น >= 1,000 บาท)
   - โอนเข้าบัญชีธนาคารของผู้สอน

6. **Reports & Tax / รายงานและภาษี**
   - สร้าง Earnings Report รายเดือน
   - สร้างเอกสารภาษี (Withholding Tax Statement)
   - Dashboard แสดงรายได้ Real-time

---

## 📝 Notes / หมายเหตุ

### Error Handling / การจัดการข้อผิดพลาด

- ทุก Flow ต้องมี Error Handling ครบถ้วน
- Video Upload: รองรับ Resume จากจุดที่หยุด
- Payment: ใช้ Idempotency Key ป้องกันการชำระซ้ำ
- Streaming: Fallback ไป Lower Quality เมื่อ Bandwidth ต่ำ
- Code Lab: Timeout สำหรับ Code Execution (ป้องกัน Infinite Loop)

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- ใช้ CDN สำหรับ Video Streaming (Cloudflare/CloudFront)
- ใช้ Lazy Loading สำหรับ Course Catalog
- ใช้ Queue สำหรับ Video Transcoding (ใช้เวลานาน)
- ใช้ Cache สำหรับ Course Metadata และ Reviews
- Database Sharding ตาม Course Category (ถ้า Scale มาก)
- Real-time Progress Sync ผ่าน WebSocket

### Security Considerations / ข้อควรพิจารณาด้านความปลอดภัย

- DRM Protection สำหรับวิดีโอ (ป้องกันการดาวน์โหลด)
- Signed URL สำหรับ Video Access (หมดอายุ)
- ป้องกันการแชร์ Account (Device Limit)
- Payment Security: PCI DSS Compliance
- Content Plagiarism Check สำหรับผู้สอน
- Rate Limiting สำหรับ API ทุกตัว

### Integration Points / จุดเชื่อมต่อกับระบบอื่น

- Payment Gateway สำหรับชำระเงินและคืนเงิน
- Cloud Transcoding Service (AWS MediaConvert / GCP Transcoder)
- AI Service สำหรับ Auto-caption และ Content Recommendation
- LinkedIn API สำหรับ Certificate Sharing
- SCORM/xAPI สำหรับ Learning Analytics
- Email Service สำหรับ Marketing และ Notification

---

**Last Updated:** February 24, 2026
