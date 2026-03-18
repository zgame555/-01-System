# Notification System Flow / Flow ระบบแจ้งเตือน

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบแจ้งเตือน (Notification System) ครอบคลุมกระบวนการสำคัญต่างๆ ตั้งแต่ Push Notification, Email, SMS, In-App Notification, การตั้งค่าการแจ้งเตือน, การส่งจำนวนมาก, การตั้งเวลา, Real-time และการจัดการ Template

---

## 🔄 Core Flows / Flow หลัก

### 1. Push Notification Flow / Flow การแจ้งเตือนผ่าน Push

```
┌─────────────────┐
│  Device          │
│  Registration    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Device Token   │
│  (FCM/APNs)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Store Token    │
│  in Database    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Token          │
│  Validation     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Request Re-registration
   │
   ▼
┌─────────────────┐
│  Trigger Event  │
│  (System/User)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Build Push     │
│  Payload        │
│  (Title/Body/   │
│   Data/Badge)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Resolve Target │
│  Devices        │
│  (Multi-device) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send to Push   │
│  Provider       │
│  (FCM/APNs)     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Success│  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Retry with Backoff
   │              (Max 3 Attempts)
   ▼
┌─────────────────┐
│  Delivery       │
│  Tracking       │
│  (Delivered/    │
│   Opened/       │
│   Dismissed)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update         │
│  Analytics      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Device Registration / การลงทะเบียนอุปกรณ์**
   - แอปพลิเคชันขอสิทธิ์การแจ้งเตือนจากผู้ใช้
   - เรียก FCM (Firebase Cloud Messaging) หรือ APNs (Apple Push Notification service)
   - ได้รับ Device Token กลับมา
   - บันทึก Token พร้อมข้อมูลอุปกรณ์ (OS, Version, App Version)

2. **Token Management / การจัดการ Token**
   - จัดเก็บ Token ใน Database พร้อม userId, platform (iOS/Android/Web)
   - รองรับหลายอุปกรณ์ต่อ 1 ผู้ใช้ (Multi-device)
   - ลบ Token เก่าที่หมดอายุหรือ Invalid
   - อัปเดต Token เมื่อ Provider ออก Token ใหม่ (Token Refresh)

3. **Build Push Payload / สร้างข้อมูล Push**
   - กำหนด Title และ Body ของการแจ้งเตือน
   - แนบ Custom Data (Deep Link, Action Buttons)
   - กำหนด Badge Count สำหรับ iOS
   - กำหนด Sound, Priority, TTL (Time To Live)

4. **Send to Push Provider / ส่งไปยัง Push Provider**
   - ส่ง Payload ไปยัง FCM/APNs ผ่าน Server SDK
   - รองรับ Batch Sending สำหรับหลายอุปกรณ์
   - จัดการ Rate Limit ของ Provider

5. **Delivery Tracking / การติดตามการส่ง**
   - ติดตามสถานะ: Sent → Delivered → Opened → Dismissed
   - บันทึก Delivery Receipt จาก Provider
   - จัดการ Token ที่ไม่ถูกต้อง (Unregistered/Invalid Token)
   - บันทึก Open Rate, Click-through Rate

---

### 2. Email Notification Flow / Flow การแจ้งเตือนผ่านอีเมล

```
┌─────────────────┐
│  Trigger Event  │
│  (System/User   │
│   Action)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Email   │
│  Template       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Resolve        │
│  Template       │
│  Language       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Variable       │
│  Injection      │
│  (Personalize)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Render HTML    │
│  + Plain Text   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Attach Files   │
│  (Optional)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Recipient      │
│  Email Address  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Log Invalid & Skip
   │
   ▼
┌─────────────────┐
│  Queue Email    │
│  for Sending    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send via       │
│  SMTP / API     │
│  (SES/SendGrid/ │
│   Mailgun)      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Sent  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Retry Queue
   │              (Exponential Backoff)
   ▼
┌─────────────────┐
│  Track Status   │
│  (Delivered/    │
│   Opened/       │
│   Clicked)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Handle Bounce  │
│  & Complaint    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Soft  │  │Hard      │
│Bounce│  │Bounce    │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Mark Email Invalid
   │              Add to Suppression List
   │
   └──► Retry Later
         (Max 3 Times)
```

**ขั้นตอนการทำงาน:**

1. **Trigger Event / เหตุการณ์ที่กระตุ้น**
   - ระบบสร้าง Event เช่น สมัครสมาชิก, ทำธุรกรรม, รีเซ็ตรหัสผ่าน
   - ผู้ใช้กระทำบางอย่างที่ต้องแจ้งเตือน
   - Scheduled Event ถูก Trigger

2. **Template Selection / การเลือก Template**
   - ระบุ Template ID ตาม Event Type
   - ดึง Template จาก Database/Cache
   - เลือกภาษาตาม Locale ของผู้ใช้ (th, en, zh)

3. **Variable Injection / การแทรกตัวแปร**
   - แทรกข้อมูลผู้ใช้ (ชื่อ, อีเมล)
   - แทรกข้อมูล Context (ยอดเงิน, วันที่, ลิงก์)
   - แทรก Dynamic Content (สินค้าแนะนำ, โปรโมชัน)
   - Render Conditional Content (if/else ใน Template)

4. **Render Email / การสร้างอีเมล**
   - Render HTML Version สำหรับ Email Clients ที่รองรับ
   - Render Plain Text Version สำหรับ Fallback
   - Inline CSS สำหรับ Email Compatibility
   - Optimize Images (Resize, Compress, CDN URL)

5. **Send via SMTP/API / การส่งผ่าน SMTP หรือ API**
   - เลือก Provider ตาม Priority (Primary → Fallback)
   - ส่งผ่าน AWS SES, SendGrid, Mailgun หรือ SMTP Server
   - กำหนด From Address, Reply-To, Headers
   - ใส่ Tracking Pixel สำหรับ Open Tracking
   - ใส่ UTM Parameters สำหรับ Click Tracking

6. **Bounce Handling / การจัดการ Bounce**
   - **Soft Bounce:** อีเมลไม่สามารถส่งได้ชั่วคราว (Mailbox Full, Server Down) → ลองใหม่ 3 ครั้ง
   - **Hard Bounce:** อีเมลไม่ถูกต้อง (Invalid Address, Domain Not Found) → หยุดส่ง, เพิ่มเข้า Suppression List
   - **Complaint:** ผู้รับกด Spam → เพิ่มเข้า Suppression List, ลดคะแนน Sender Reputation

---

### 3. SMS Notification Flow / Flow การแจ้งเตือนผ่าน SMS

```
┌─────────────────┐
│  Trigger Event  │
│  (OTP/Alert/    │
│   Marketing)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate Phone │
│  Number Format  │
│  (E.164)        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Log Error & Notify
   │
   ▼
┌─────────────────┐
│  Check Opt-in   │
│  Status         │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Opted │  │Opted │
│In    │  │Out   │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Skip & Log
   │
   ▼
┌─────────────────┐
│  Build SMS      │
│  Message        │
│  (Max 160 chars │
│   / segment)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select SMS     │
│  Provider       │
│  (Twilio/       │
│   Vonage/Local) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Route by       │
│  Country Code   │
│  & Priority     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send SMS       │
│  via Provider   │
│  API            │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Queued│  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Failover to
   │              Secondary Provider
   ▼
┌─────────────────┐
│  Wait for       │
│  Delivery       │
│  Report (DLR)   │
└────────┬────────┘
         │
    ┌────┴─────────┐
    │    │         │
    ▼    ▼         ▼
┌──────┐┌──────┐┌──────┐
│Deliv-││Unreac││Reject│
│ered  ││hable ││ed    │
└──┬───┘└──┬───┘└──┬───┘
   │       │       │
   │       │       └──► Log & Alert
   │       │
   │       └──► Retry with
   │            Secondary Provider
   ▼
┌─────────────────┐
│  Update         │
│  Delivery       │
│  Status &       │
│  Analytics      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Trigger Event / เหตุการณ์ที่กระตุ้น**
   - **OTP:** รหัสยืนยันตัวตน (Login, Transaction)
   - **Alert:** แจ้งเตือนสำคัญ (ธุรกรรม, ความปลอดภัย)
   - **Marketing:** ข้อความโปรโมชัน (ต้องมี Opt-in)

2. **Validate Phone Number / ตรวจสอบเบอร์โทรศัพท์**
   - ตรวจสอบ Format ตามมาตรฐาน E.164 (+66812345678)
   - ตรวจสอบ Country Code ถูกต้อง
   - ตรวจสอบว่าไม่ใช่เบอร์ที่อยู่ใน Blocklist
   - ลบอักขระพิเศษ (เว้นวรรค, ขีด) ก่อนส่ง

3. **Check Opt-in Status / ตรวจสอบสถานะ Opt-in**
   - ตรวจสอบว่าผู้ใช้ยินยอมรับ SMS หรือไม่
   - สำหรับ Marketing SMS ต้องมี Explicit Opt-in
   - สำหรับ OTP/Transactional ส่งได้โดยไม่ต้อง Opt-in (Implied Consent)

4. **Build SMS Message / สร้างข้อความ SMS**
   - จำกัดความยาวไม่เกิน 160 ตัวอักษรต่อ Segment (70 สำหรับ Unicode/ภาษาไทย)
   - คำนวณจำนวน Segment
   - เพิ่ม Sender ID (ชื่อผู้ส่ง)
   - เพิ่ม Opt-out Instructions สำหรับ Marketing ("ตอบ STOP เพื่อยกเลิก")

5. **Provider Selection & Routing / การเลือก Provider และ Routing**
   - เลือก Provider ตาม Country Code (Provider ที่ดีที่สุดสำหรับแต่ละประเทศ)
   - กำหนด Primary และ Fallback Provider
   - พิจารณา Cost, Delivery Rate, Latency

6. **Delivery Report (DLR) / รายงานการส่ง**
   - **Delivered:** ส่งถึงเครื่องผู้รับสำเร็จ
   - **Unreachable:** เครื่องปิด, นอกพื้นที่ → ลองส่งใหม่ผ่าน Provider อื่น
   - **Rejected:** เบอร์ไม่ถูกต้อง, ถูกบล็อก → บันทึก Error, แจ้ง Admin

---

### 4. In-App Notification Flow / Flow การแจ้งเตือนในแอปพลิเคชัน

```
┌─────────────────┐
│  Trigger Event  │
│  (System/User   │
│   Action)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create         │
│  Notification   │
│  Record         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Determine      │
│  Notification   │
│  Type & Priority│
│  (Info/Warning/ │
│   Critical)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Store in       │
│  Database       │
│  (status:       │
│   unread)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Increment      │
│  Badge Count    │
│  (unread_count  │
│   + 1)          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Push to        │
│  Real-time      │
│  Channel        │
│  (WebSocket/    │
│   SSE)          │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│User  │  │User      │
│Online│  │Offline   │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Store for Later
   │              (Fetch on Login)
   ▼
┌─────────────────┐
│  Display in     │
│  Notification   │
│  Center         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  User Action    │
│  (Read/Click/   │
│   Dismiss)      │
└────────┬────────┘
         │
    ┌────┴─────────┐
    │    │         │
    ▼    ▼         ▼
┌──────┐┌──────┐┌──────┐
│Mark  ││Click ││Dismiss│
│Read  ││→ Nav-││& Hide│
│      ││igate ││      │
└──┬───┘└──┬───┘└──┬───┘
   │       │       │
   └───┬───┘───────┘
       │
       ▼
┌─────────────────┐
│  Decrement      │
│  Badge Count    │
│  (unread_count  │
│   - 1)          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Status  │
│  in Database    │
│  (read/clicked/ │
│   dismissed)    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Notification Record / สร้างบันทึกการแจ้งเตือน**
   - กำหนด Notification Type (info, warning, success, error, critical)
   - กำหนด Priority (low, medium, high, urgent)
   - บันทึก Title, Body, Icon, Action URL
   - บันทึก Metadata (source_type, source_id, actor_id)

2. **Store in Database / จัดเก็บในฐานข้อมูล**
   - สร้าง Record ใน Notification Table
   - ตั้งค่า Status = unread
   - ตั้งค่า created_at = now()
   - กำหนด expires_at (ถ้ามี TTL)

3. **Badge Count Management / การจัดการ Badge Count**
   - เพิ่ม unread_count + 1 เมื่อสร้าง Notification ใหม่
   - ลด unread_count - 1 เมื่อ Mark as Read
   - ใช้ Redis Counter สำหรับ Real-time Badge Update
   - Reset เป็น 0 เมื่อผู้ใช้กด "Mark All as Read"

4. **Real-time Push / การส่งแบบ Real-time**
   - ส่งผ่าน WebSocket Channel ของผู้ใช้
   - ถ้าผู้ใช้ Online → แสดง Toast/Banner ทันที
   - ถ้าผู้ใช้ Offline → เก็บไว้ใน Queue, ส่งเมื่อ Login ใหม่

5. **User Actions / การกระทำของผู้ใช้**
   - **Mark as Read:** เปลี่ยนสถานะเป็น read, บันทึก read_at
   - **Click:** นำทางไปยัง Action URL, บันทึก clicked_at
   - **Dismiss:** ซ่อนจาก List, บันทึก dismissed_at
   - **Mark All as Read:** อัปเดตทั้งหมดเป็น read, Reset Badge Count

6. **Notification Lifecycle / วงจรชีวิตการแจ้งเตือน**
   - Notification ที่หมดอายุจะถูก Archive อัตโนมัติ
   - Notification เก่ากว่า 90 วันจะถูกลบ (Soft Delete)
   - สามารถกรองดูตาม Type, Status, Date Range

---

### 5. Notification Preference Management Flow / Flow การจัดการการตั้งค่าการแจ้งเตือน

```
┌─────────────────┐
│  User Opens     │
│  Notification   │
│  Settings       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Load Current   │
│  Preferences    │
│  from Database  │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────────┐
│  Display Preference Categories          │
│                                         │
│  ┌─────────────────────────────────┐    │
│  │ Category: Account & Security    │    │
│  │ ☑ Push  ☑ Email  ☑ SMS  ☑ App │    │
│  ├─────────────────────────────────┤    │
│  │ Category: Transactions          │    │
│  │ ☑ Push  ☑ Email  ☐ SMS  ☑ App │    │
│  ├─────────────────────────────────┤    │
│  │ Category: Marketing             │    │
│  │ ☐ Push  ☐ Email  ☐ SMS  ☑ App │    │
│  ├─────────────────────────────────┤    │
│  │ Category: Social                │    │
│  │ ☑ Push  ☐ Email  ☐ SMS  ☑ App │    │
│  └─────────────────────────────────┘    │
└────────┬────────────────────────────────┘
         │
         ▼
┌─────────────────┐
│  User Modifies  │
│  Channel        │
│  Selection      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Mandatory      │
│  Channels       │
│  (Security =    │
│   Cannot Opt-   │
│   out)          │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Valid │  │Blocked   │
│      │  │(Mandatory│
│      │  │ Channel) │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Show Warning
   │              "Cannot disable
   │               security alerts"
   ▼
┌─────────────────┐
│  Configure      │
│  Quiet Hours    │
│  (e.g. 22:00 - │
│   08:00)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Frequency  │
│  Preferences    │
│  (Instant/      │
│   Digest/       │
│   Weekly)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Save           │
│  Preferences    │
│  to Database    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Invalidate     │
│  Preference     │
│  Cache          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply to       │
│  Future         │
│  Notifications  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Load Preferences / โหลดการตั้งค่า**
   - ดึงค่า Preferences จาก Database (หรือ Cache ถ้ามี)
   - ถ้าไม่มี Preferences → ใช้ Default Settings
   - Default: เปิดทุก Channel สำหรับ Account & Security

2. **Channel Selection / การเลือกช่องทาง**
   - แต่ละ Category มี 4 Channels: Push, Email, SMS, In-App
   - ผู้ใช้สามารถเปิด/ปิดแต่ละ Channel ต่อ Category ได้
   - บาง Category เป็น Mandatory (เช่น Security → ปิดไม่ได้)

3. **Mandatory Channel Validation / ตรวจสอบช่องทางบังคับ**
   - Security Alerts: ต้องเปิดอย่างน้อย 1 Channel เสมอ
   - Account Activity: ต้องเปิด Email เสมอ
   - Critical System: ส่งทุก Channel โดยไม่คำนึงถึง Preferences

4. **Quiet Hours Configuration / ตั้งค่าช่วงเวลาห้ามรบกวน**
   - กำหนดช่วงเวลาที่ไม่ต้องการรับ Push/SMS (เช่น 22:00 - 08:00)
   - Quiet Hours ไม่มีผลกับ Critical/Urgent Notifications
   - Notification ที่ถูกหน่วงจะส่งเมื่อหมด Quiet Hours
   - รองรับการตั้ง Timezone ของผู้ใช้

5. **Frequency Preferences / การตั้งค่าความถี่**
   - **Instant:** ส่งทันทีที่เกิด Event
   - **Digest:** รวบรวมแล้วส่งเป็น Summary (ทุก 1 ชั่วโมง / 6 ชั่วโมง / วัน)
   - **Weekly:** รวบรวมส่งสัปดาห์ละครั้ง
   - ตั้งค่าแยกตาม Category ได้

6. **Save & Apply / บันทึกและนำไปใช้**
   - บันทึก Preferences ลง Database
   - ล้าง Cache ของ Preferences เดิม
   - นำไปใช้กับ Notification ที่จะส่งในอนาคตทันที
   - Audit Log บันทึกการเปลี่ยนแปลง Preferences

---

### 6. Batch / Bulk Notification Flow / Flow การส่งแจ้งเตือนจำนวนมาก

```
┌─────────────────┐
│  Create         │
│  Campaign       │
│  (Admin/System) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define         │
│  Campaign       │
│  Details        │
│  (Title/Content/│
│   Channels)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Target  │
│  Audience       │
│  (Segment/      │
│   Filter/All)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Estimate       │
│  Audience Size  │
│  & Cost         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review &       │
│  Approve        │
│  Campaign       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Appro-│  │Reject│
│ved   │  │ed    │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Notify Creator
   │              with Reason
   ▼
┌─────────────────┐
│  Split into     │
│  Batches        │
│  (e.g. 1000/    │
│   batch)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Enqueue        │
│  Batches to     │
│  Message Queue  │
│  (RabbitMQ/     │
│   Kafka)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Worker         │
│  Processes      │
│  Batch          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply User     │
│  Preferences    │
│  & Throttling   │
│  (Rate Limit)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send per       │
│  Channel        │
│  (Push/Email/   │
│   SMS/In-App)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Aggregate      │
│  Results &      │
│  Generate       │
│  Report         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Campaign / สร้างแคมเปญ**
   - Admin สร้างแคมเปญใหม่ผ่าน Dashboard
   - กำหนดชื่อ, คำอธิบาย, วัตถุประสงค์
   - เลือกช่องทางส่ง (Push, Email, SMS, In-App หรือหลายช่องทาง)
   - กำหนดเนื้อหาสำหรับแต่ละช่องทาง

2. **Select Target Audience / เลือกกลุ่มเป้าหมาย**
   - **All Users:** ส่งถึงผู้ใช้ทั้งหมด
   - **Segment:** ส่งตามกลุ่ม (เช่น Premium Users, Active Users)
   - **Filter:** ส่งตามเงื่อนไข (เช่น ลงทะเบียนภายใน 30 วัน, เคยซื้อสินค้า)
   - **CSV Upload:** อัปโหลดรายชื่อผู้รับ
   - แสดง Estimated Count และ Cost

3. **Review & Approve / ตรวจสอบและอนุมัติ**
   - แสดง Preview ของ Notification แต่ละช่องทาง
   - แสดงจำนวนผู้รับโดยประมาณ
   - ต้องได้รับการอนุมัติจาก Admin (Dual Approval สำหรับ > 10,000 ผู้รับ)

4. **Batch Processing / การประมวลผลเป็นชุด**
   - แบ่งผู้รับออกเป็น Batch (เช่น 1,000 คนต่อ Batch)
   - ส่ง Batch เข้า Message Queue (RabbitMQ/Kafka)
   - Worker หลายตัวดึง Batch มาประมวลผลพร้อมกัน

5. **Throttling & Rate Limiting / การควบคุมอัตราการส่ง**
   - จำกัดจำนวนการส่งต่อวินาที (เช่น 100/sec สำหรับ SMS)
   - ปรับ Rate ตาม Provider Limits
   - หน่วงเวลาถ้า Queue เต็ม
   - ตรวจสอบ User Preferences ก่อนส่งทุกคน

6. **Aggregate Results / รวบรวมผลลัพธ์**
   - นับจำนวน Sent, Delivered, Failed, Bounced
   - คำนวณ Delivery Rate, Open Rate, Click Rate
   - สร้าง Report สำหรับ Admin
   - แจ้ง Admin เมื่อ Campaign เสร็จสิ้น

---

### 7. Scheduled Notification Flow / Flow การแจ้งเตือนตามเวลาที่กำหนด

```
┌─────────────────┐
│  Create         │
│  Scheduled      │
│  Notification   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Schedule   │
│  Parameters     │
│  (DateTime/     │
│   Recurring/    │
│   Timezone)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Schedule       │
│  (Future Date,  │
│   Valid TZ)     │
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
   │              "Schedule must
   │               be in future"
   ▼
┌─────────────────┐
│  Store Schedule │
│  in Database    │
│  (status:       │
│   pending)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Register with  │
│  Scheduler      │
│  (Cron/Job      │
│   Queue)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Scheduler      │
│  Polls/Triggers │
│  at Target Time │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Convert User   │
│  Timezone to    │
│  UTC for Each   │
│  Recipient      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check          │
│  Quiet Hours    │
│  per Recipient  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Send  │  │In Quiet  │
│Now   │  │Hours     │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Defer to
   │              Next Available
   │              Window
   ▼
┌─────────────────┐
│  Execute Send   │
│  via Normal     │
│  Channel Flow   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update         │
│  Schedule       │
│  Status         │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│One-  │  │Recurring │
│time  │  │          │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Calculate Next
   │              Run Time &
   │              Re-register
   ▼
┌─────────────────┐
│  Mark as        │
│  Completed      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Schedule / สร้างการตั้งเวลา**
   - กำหนดวันเวลาที่ต้องการส่ง (DateTime)
   - เลือกประเภท: One-time หรือ Recurring
   - Recurring Options: Daily, Weekly, Monthly, Custom Cron Expression
   - กำหนด End Date สำหรับ Recurring (Optional)

2. **Timezone Handling / การจัดการ Timezone**
   - บันทึก Timezone ของผู้สร้าง Schedule
   - **Send at Local Time:** ส่งตามเวลาท้องถิ่นของผู้รับ (เช่น 09:00 ของแต่ละ Timezone)
   - **Send at Fixed Time:** ส่งพร้อมกันทุกคนตาม UTC
   - แปลง Timezone ของผู้รับแต่ละคนเป็น UTC สำหรับ Scheduling

3. **Scheduler Mechanism / กลไกการตั้งเวลา**
   - ใช้ Job Queue (BullMQ, Agenda) สำหรับ Scheduling
   - Scheduler ตรวจสอบทุก 1 นาทีว่ามี Job ที่ถึงเวลาหรือไม่
   - Trigger Job เมื่อถึงเวลา (tolerance ± 30 วินาที)

4. **Quiet Hours Check / ตรวจสอบช่วงเวลาห้ามรบกวน**
   - ตรวจสอบ Quiet Hours ของผู้รับแต่ละคน
   - ถ้าอยู่ใน Quiet Hours → หน่วงไปส่งตอน Quiet Hours สิ้นสุด
   - Critical Notifications ข้าม Quiet Hours ได้

5. **Execute Send / ดำเนินการส่ง**
   - เข้าสู่ Normal Channel Flow (Push/Email/SMS/In-App)
   - ใช้ Batch Processing ถ้ามีผู้รับจำนวนมาก
   - บันทึกผลการส่งกลับมาที่ Schedule Record

6. **Recurring Management / การจัดการ Recurring**
   - **One-time:** เปลี่ยนสถานะเป็น completed เมื่อส่งเสร็จ
   - **Recurring:** คำนวณ next_run_at ตาม Cron Expression แล้วลงทะเบียนใหม่
   - สามารถ Pause/Resume/Cancel Recurring Schedule ได้
   - บันทึก History ทุกครั้งที่ Trigger

---

### 8. Real-time Notification Flow / Flow การแจ้งเตือนแบบ Real-time

```
┌─────────────────┐
│  Client         │
│  Connects       │
│  (WebSocket/    │
│   SSE)          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Authenticate   │
│  Connection     │
│  (JWT Token)    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Auth  │  │Auth  │
│OK    │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Reject Connection
   │              (401 Unauthorized)
   ▼
┌─────────────────┐
│  Subscribe to   │
│  User Channel   │
│  (user:{userId})│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Fetch Pending  │
│  Notifications  │
│  (Missed while  │
│   offline)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Pending   │
│  Notifications  │
│  to Client      │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────────┐
│  Connection Established (Persistent)    │
│                                         │
│  ┌─────────┐        ┌──────────┐       │
│  │ Server  │───────►│ Client   │       │
│  │ Event   │  Push  │ Receives │       │
│  └─────────┘        └────┬─────┘       │
│                          │              │
│                          ▼              │
│                    ┌──────────┐         │
│                    │ Client   │         │
│                    │ Sends    │         │
│                    │ ACK      │         │
│                    └──────────┘         │
└────────┬────────────────────────────────┘
         │
         ▼
┌─────────────────┐
│  Heartbeat      │
│  (Ping/Pong     │
│   every 30s)    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Alive │  │No Reply  │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Close Connection
   │              Mark User Offline
   │              Buffer Notifications
   ▼
┌─────────────────┐
│  On Disconnect  │
│  (Clean/Dirty)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update User    │
│  Online Status  │
│  & Reconnect    │
│  Strategy       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **WebSocket Connection / การเชื่อมต่อ WebSocket**
   - Client เปิดการเชื่อมต่อ WebSocket หรือ Server-Sent Events (SSE)
   - ส่ง JWT Token สำหรับ Authentication
   - Server ตรวจสอบ Token → ยอมรับหรือปฏิเสธการเชื่อมต่อ
   - บันทึก Connection ID ใน Memory/Redis

2. **Channel Subscription / การสมัครรับช่อง**
   - Subscribe to User-specific Channel: `user:{userId}`
   - Subscribe to Topic Channels: `topic:{topicName}` (Optional)
   - Subscribe to Room Channels: `room:{roomId}` (สำหรับ Group Notification)

3. **Pending Notifications / การแจ้งเตือนที่ค้างอยู่**
   - เมื่อเชื่อมต่อสำเร็จ → ดึง Notification ที่ค้างระหว่าง Offline
   - ส่ง Batch ของ Pending Notifications ไปยัง Client
   - อัปเดต Badge Count ปัจจุบัน

4. **Server Push / การส่งจาก Server**
   - เมื่อมี Notification ใหม่ → Server ส่งผ่าน WebSocket ทันที
   - Payload: `{ type, id, title, body, data, timestamp }`
   - ใช้ Redis Pub/Sub สำหรับ Multi-server Architecture
   - ถ้า Server มีหลาย Instance → Pub/Sub กระจาย Event ไปทุก Instance

5. **Client Acknowledgement (ACK) / การตอบรับจาก Client**
   - Client ส่ง ACK กลับเมื่อได้รับ Notification สำเร็จ
   - ถ้าไม่ได้รับ ACK ภายใน 5 วินาที → ลองส่งใหม่
   - ถ้า Retry 3 ครั้งไม่สำเร็จ → เก็บใน Pending Queue

6. **Heartbeat & Reconnection / การตรวจสอบการเชื่อมต่อ**
   - Server ส่ง Ping ทุก 30 วินาที → Client ตอบ Pong
   - ถ้าไม่ได้ Pong ภายใน 10 วินาที → ถือว่า Disconnect
   - Client ใช้ Exponential Backoff สำหรับ Reconnection (1s, 2s, 4s, 8s, max 30s)
   - เมื่อ Reconnect สำเร็จ → ดึง Missed Notifications อัตโนมัติ

---

### 9. Notification Template Management Flow / Flow การจัดการ Template การแจ้งเตือน

```
┌─────────────────┐
│  Admin Creates  │
│  New Template   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define         │
│  Template       │
│  Metadata       │
│  (Name/Type/    │
│   Channel)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Write Template │
│  Content with   │
│  Variables      │
│  ({{userName}}) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add Multi-     │
│  Language       │
│  Versions       │
│  (th/en/zh/ja)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Template       │
│  Syntax         │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Error │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Show Syntax
   │              Error Details
   ▼
┌─────────────────┐
│  Preview with   │
│  Sample Data    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Test      │
│  Notification   │
│  to Admin       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Look  │  │Need  │
│Good  │  │Edit  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Go Back to Edit
   │
   ▼
┌─────────────────┐
│  Save as New    │
│  Version        │
│  (v1, v2, v3)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Publish        │
│  Template       │
│  (Set Active    │
│   Version)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Invalidate     │
│  Template       │
│  Cache          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Template       │
│  Available for  │
│  Use            │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Template / สร้าง Template**
   - กำหนด Template Name (ต้อง Unique)
   - กำหนด Template Type (Transactional, Marketing, System)
   - กำหนด Channel (Push, Email, SMS, In-App)
   - กำหนด Category (Account, Transaction, Social, Marketing)

2. **Write Content with Variables / เขียนเนื้อหาพร้อมตัวแปร**
   - ใช้ Handlebars/Mustache Syntax: `{{variableName}}`
   - รองรับ Conditional: `{{#if isPremium}}...{{/if}}`
   - รองรับ Loop: `{{#each items}}...{{/each}}`
   - รองรับ Helper Functions: `{{formatDate createdAt "DD/MM/YYYY"}}`
   - ตัวอย่าง:
     ```
     สวัสดี {{userName}},
     คุณมีธุรกรรมใหม่จำนวน {{formatCurrency amount}} บาท
     เมื่อวันที่ {{formatDate transactionDate "DD/MM/YYYY HH:mm"}}
     ```

3. **Multi-language Support / การรองรับหลายภาษา**
   - แต่ละ Template มีหลาย Locale (th, en, zh, ja)
   - Fallback Chain: User Locale → Default Locale (th) → Template Key
   - แต่ละภาษามี Content แยกกัน แต่ใช้ Variables เดียวกัน
   - รองรับ RTL Languages (Arabic, Hebrew) สำหรับ Email Template

4. **Template Validation / การตรวจสอบ Template**
   - ตรวจสอบ Syntax ของ Variables (ไม่มีวงเล็บเปิดไม่ปิด)
   - ตรวจสอบว่า Variables ทั้งหมดมี Mapping ที่ถูกต้อง
   - ตรวจสอบความยาว SMS Template (ไม่เกิน Segment Limit)
   - ตรวจสอบ HTML Syntax สำหรับ Email Template

5. **Preview & Testing / การดูตัวอย่างและทดสอบ**
   - Render Template พร้อม Sample Data
   - แสดง Preview สำหรับแต่ละ Channel
   - ส่ง Test Notification ไปยัง Admin Email/Device
   - ตรวจสอบ Rendering บน Email Clients ต่างๆ (Litmus/Email on Acid)

6. **Version Management / การจัดการเวอร์ชัน**
   - ทุกการแก้ไขสร้าง Version ใหม่ (v1, v2, v3...)
   - สามารถ Rollback ไปเวอร์ชันก่อนหน้าได้
   - กำหนด Active Version สำหรับ Production
   - เก็บ Change Log (ใคร แก้อะไร เมื่อไร)
   - Version เก่าเก็บไว้เป็น Archive ไม่ลบ

---

## 📝 Notes / หมายเหตุ

### Best Practices / แนวทางปฏิบัติที่ดี

- **Channel Orchestration:** ใช้หลาย Channel ร่วมกันตาม Priority (Critical → Push + SMS + Email + In-App, Marketing → Email + In-App เท่านั้น)
- **Deduplication:** ป้องกันการส่งซ้ำด้วย Idempotency Key ที่ประกอบด้วย userId + eventType + timestamp
- **Graceful Degradation:** ถ้า Primary Channel ล้มเหลว ให้ Fallback ไปช่องทางอื่นอัตโนมัติ
- **User-centric Design:** เคารพ Preferences ของผู้ใช้เสมอ ส่งเฉพาะที่จำเป็นและเกี่ยวข้อง
- **Content Quality:** ข้อความต้องชัดเจน กระชับ มี Action ที่ชัด ไม่ Spam
- **A/B Testing:** รองรับ A/B Test สำหรับ Template Content, Send Time, Channel Selection

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- ใช้ **Message Queue** (RabbitMQ/Kafka) สำหรับ Async Processing ป้องกัน API Blocking
- ใช้ **Redis** สำหรับ Cache Template, User Preferences, Badge Count และ Rate Limiting
- ใช้ **Batch Processing** สำหรับ Bulk Send (แบ่งเป็นชุดละ 1,000)
- ใช้ **Connection Pooling** สำหรับ SMTP/SMS Provider Connections
- ใช้ **Database Indexes** บน userId, status, createdAt, type สำหรับ Query Performance
- ใช้ **Partitioning** แบ่ง Notification Table ตาม created_at (Monthly Partition)
- ใช้ **Worker Pool** หลายตัวสำหรับประมวลผลพร้อมกัน (Horizontal Scaling)
- ใช้ **CDN** สำหรับ Static Assets ใน Email (รูปภาพ, CSS)

### Security Considerations / ข้อควรพิจารณาด้านความปลอดภัย

- **Encrypt Sensitive Data:** เข้ารหัสข้อมูลส่วนบุคคลใน Notification Payload
- **Rate Limiting:** จำกัดจำนวน Notification ต่อผู้ใช้ต่อชั่วโมง ป้องกัน Abuse
- **Token Security:** เก็บ Device Token อย่างปลอดภัย ไม่ Expose ผ่าน API
- **WebSocket Auth:** ตรวจสอบ JWT Token ทุกครั้งที่เชื่อมต่อ และ Validate ซ้ำเมื่อ Token หมดอายุ
- **Content Sanitization:** ป้องกัน XSS ใน Notification Content (Sanitize HTML)
- **Audit Trail:** บันทึก Log ทุกการส่ง, เข้าถึง, แก้ไข Notification และ Template
- **GDPR/PDPA Compliance:** รองรับ Data Deletion Request ลบ Notification History เมื่อผู้ใช้ร้องขอ

### Integration Points / จุดเชื่อมต่อกับระบบอื่น

| ระบบที่เชื่อมต่อ | ลักษณะการเชื่อมต่อ | รายละเอียด |
| --- | --- | --- |
| User Management | อ่าน User Profile, Email, Phone, Locale | สำหรับ Personalization และ Channel Delivery |
| Authentication | JWT Verification | สำหรับ WebSocket Auth และ API Access |
| Push Provider (FCM/APNs) | REST API | ส่ง Push Notification ไปยังอุปกรณ์ |
| Email Provider (SES/SendGrid) | REST API / SMTP | ส่ง Email และรับ Webhook (Bounce/Open/Click) |
| SMS Provider (Twilio/Vonage) | REST API | ส่ง SMS และรับ Delivery Report |
| Message Queue (RabbitMQ/Kafka) | AMQP / Kafka Protocol | Async Processing สำหรับ Notification Queue |
| Redis | TCP | Cache, Pub/Sub, Rate Limiting, Badge Count |
| Analytics System | Event Streaming | ส่งข้อมูล Delivery, Open, Click สำหรับ Reporting |
| CRM System | Event-driven | รับ Event จาก CRM สำหรับ Customer Communication |
| Payment System | Event-driven | รับ Event ธุรกรรมสำหรับ Transaction Alerts |

### Error Handling Strategy / กลยุทธ์การจัดการข้อผิดพลาด

- **Retry with Exponential Backoff:** 1s → 2s → 4s → 8s → 16s (Max 5 Retries)
- **Dead Letter Queue (DLQ):** Notification ที่ Retry หมดจะเข้า DLQ สำหรับ Manual Review
- **Circuit Breaker:** ถ้า Provider Error > 50% ภายใน 1 นาที → สลับไป Fallback Provider อัตโนมัติ
- **Graceful Timeout:** กำหนด Timeout สำหรับทุก External Call (Push: 5s, Email: 10s, SMS: 5s)
- **Monitoring & Alerting:** แจ้งเตือน Team เมื่อ Error Rate สูง, Queue Backlog มาก, Provider Down

### Monitoring Metrics / เมตริกสำหรับตรวจสอบ

| Metric | คำอธิบาย | Alert Threshold |
| --- | --- | --- |
| Delivery Rate | อัตราการส่งสำเร็จ | < 95% |
| Latency (p99) | เวลาตั้งแต่ Trigger ถึง Delivered | > 5s (Push), > 30s (Email), > 10s (SMS) |
| Queue Depth | จำนวน Notification ใน Queue | > 100,000 |
| Error Rate | อัตราความผิดพลาดต่อช่องทาง | > 5% |
| Bounce Rate (Email) | อัตราอีเมล Bounce | > 3% |
| WebSocket Connections | จำนวนการเชื่อมต่อ Active | > 80% of Max Connections |
| Template Render Time | เวลาที่ใช้ Render Template | > 100ms |

---

**Last Updated:** February 24, 2026
