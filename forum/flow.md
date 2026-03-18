# Forum & Community System Flow / Flow ระบบฟอรัมและชุมชนออนไลน์

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบฟอรัมและชุมชนออนไลน์ ครอบคลุมกระบวนการตั้งแต่การสร้าง Forum การโพสต์ การตอบกลับ จนถึงการ Moderate และจัดการ User Roles

---

## 🔄 Core Flows / Flow หลัก

### 1. Forum & Category Management Flow / Flow การจัดการ Forum และหมวดหมู่

```
┌─────────────────┐
│  Admin Creates  │
│  Forum          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create         │
│  Categories     │
│  (Hierarchy)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Category   │
│  Permissions    │
│  (View/Post/    │
│   Moderate)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign         │
│  Category       │
│  Moderators     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Configure      │
│  Rules &        │
│  Guidelines     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Forum          │
│  Published      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Admin Creates Forum / Admin สร้าง Forum**
   - ตั้งชื่อ Forum
   - ใส่ Description
   - เลือก Theme / Layout

2. **Create Categories / สร้างหมวดหมู่**
   - สร้าง Parent Category (เช่น Technology, Gaming, Life)
   - สร้าง Sub-category (เช่น Technology > Programming > Python)
   - กำหนด Display Order
   - ใส่ Icon / Banner

3. **Set Permissions / ตั้งค่าสิทธิ์**
   - View: ใครเห็นได้บ้าง (Public/Members Only)
   - Post: ใครโพสต์ได้ (All Members/Verified Only)
   - Moderate: ใครจัดการได้ (Mod/Admin)
   - Private Category: เฉพาะกลุ่ม

4. **Assign Moderators / แต่งตั้ง Moderator**
   - เลือก User เป็น Mod ของ Category
   - กำหนดสิทธิ์ Mod (Lock/Pin/Delete)
   - ส่ง Notification แจ้ง

5. **Configure Rules / กำหนดกฎ**
   - เขียน Community Guidelines
   - กำหนดกฎห้ามทำ (Spam, Hate Speech)
   - ตั้ง Auto-moderation Rules

6. **Forum Published / เผยแพร่ Forum**
   - เปิดให้เข้าใช้งาน
   - ประกาศให้สมาชิกทราบ
   - สร้าง Welcome Thread

---

### 2. Post Thread Flow / Flow การสร้างกระทู้

```
┌─────────────────┐
│  User Clicks    │
│  "New Thread"   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select         │
│  Category       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Write Title    │
│  & Content      │
│  (Rich Text /   │
│   Markdown)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add Tags       │
│  & Attachments  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Preview        │
│  & Submit       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auto           │
│  Moderation     │
│  Check          │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Flag  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Hold for
   │              Manual Review
   ▼
┌─────────────────┐
│  Thread         │
│  Published      │
│  & Indexed      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **New Thread / สร้างกระทู้ใหม่**
   - กดปุ่ม "สร้างกระทู้ใหม่"
   - ตรวจสอบสิทธิ์โพสต์ (Login Required)
   - ตรวจสอบ Rate Limit (ป้องกัน Spam)

2. **Select Category / เลือกหมวดหมู่**
   - เลือก Category ที่เหมาะสม
   - เลือก Thread Type (Discussion/Question/Poll)
   - เลือก Sub-category (ถ้ามี)

3. **Write Content / เขียนเนื้อหา**
   - ใส่หัวข้อ (Title)
   - เขียนเนื้อหา (Rich Text Editor / Markdown)
   - ใส่ Code Block, Quote, Image
   - Preview ก่อนโพสต์

4. **Add Tags & Attachments / เพิ่ม Tag และไฟล์แนบ**
   - เลือก/สร้าง Tags (เช่น #javascript, #help)
   - แนบรูปภาพ (Upload / Drag & Drop)
   - แนบไฟล์ (PDF, ZIP) (จำกัดขนาด)

5. **Submit / ส่งกระทู้**
   - Preview ครั้งสุดท้าย
   - กด Submit
   - รอ Auto-moderation

6. **Auto Moderation / ตรวจสอบอัตโนมัติ**
   - Spam Filter (Akismet / Custom Rules)
   - Profanity Filter (คำหยาบ)
   - Link/URL Check (Malicious Links)
   - Duplicate Detection

7. **Published & Indexed / เผยแพร่และสร้าง Index**
   - แสดงใน Category
   - สร้าง Search Index
   - ส่ง Notification ไปผู้ Follow Category

---

### 3. Reply & Discussion Flow / Flow การตอบกลับและสนทนา

```
┌─────────────────┐
│  User Opens     │
│  Thread         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Read Original  │
│  Post &         │
│  Replies        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Write Reply    │
│  (to Thread or  │
│   to specific   │
│   Reply)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Submit Reply   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify         │
│  Thread Owner   │
│  & Mentioned    │
│  Users          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Thread  │
│  Stats          │
│  (Reply Count/  │
│   Last Activity)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  OP can Mark    │
│  Best Answer    │
│  (if Question)  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Open Thread / เปิดกระทู้**
   - แสดงเนื้อหาต้นฉบับ (OP)
   - แสดง Replies ตามลำดับ (ใหม่สุด/เก่าสุด/ยอดนิยม)
   - แสดง View Count

2. **Read Content / อ่านเนื้อหา**
   - อ่าน OP และ Replies
   - ดู Profile ผู้โพสต์
   - ดู Upvote/Downvote Count

3. **Write Reply / เขียนตอบกลับ**
   - ตอบกลับ Thread (Reply to Thread)
   - ตอบกลับ Reply เฉพาะ (Nested Reply)
   - Quote ข้อความเดิม
   - @mention ผู้ใช้อื่น

4. **Submit Reply / ส่งการตอบกลับ**
   - Auto-moderation Check
   - บันทึกเข้า Database
   - อัปเดต Thread Stats

5. **Notify / แจ้งเตือน**
   - แจ้ง Thread Owner (OP)
   - แจ้งผู้ถูก @mention
   - แจ้งผู้ Subscribe Thread
   - ไม่แจ้ง Muted Users

6. **Update Stats / อัปเดตสถิติ**
   - เพิ่ม Reply Count
   - อัปเดต Last Activity Time
   - Bump Thread ขึ้นบน (ถ้าเปิดไว้)

7. **Mark Best Answer / เลือกคำตอบที่ดีที่สุด**
   - OP เลือก Best Answer (สำหรับ Question Type)
   - ผู้ตอบได้รับ Reputation Points
   - แสดง Checkmark บน Best Answer

---

### 4. Moderation Flow / Flow การดูแลจัดการเนื้อหา

```
┌─────────────────┐
│  Content        │
│  Flagged        │
│  (User Report / │
│   Auto-detect)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Enter          │
│  Moderation     │
│  Queue          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Moderator      │
│  Reviews        │
│  Content        │
└────────┬────────┘
         │
    ┌────┴──────────┐
    │       │       │
    ▼       ▼       ▼
┌──────┐┌──────┐┌──────┐
│Approve││Edit  ││Remove│
│      ││      ││      │
└──┬───┘└──┬───┘└──┬───┘
   │       │       │
   └───────┴───┬───┘
               │
               ▼
┌─────────────────┐
│  Apply Warning  │
│  / Ban to User  │
│  (if needed)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Log Moderation │
│  Action         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Content Flagged / เนื้อหาถูกรายงาน**
   - User Report: สมาชิกกด Report
   - Auto-detect: Spam/Profanity Filter
   - Keyword Trigger

2. **Moderation Queue / คิวตรวจสอบ**
   - เข้าคิว Moderation Dashboard
   - เรียงตาม Priority (Report Count)
   - แสดง Context (Thread + Reply)

3. **Moderator Reviews / Mod ตรวจสอบ**
   - อ่านเนื้อหาที่ถูก Flag
   - ตรวจสอบกับ Community Guidelines
   - ดูประวัติ User (Previous Violations)

4. **Action / ดำเนินการ**
   - Approve: ไม่ผิด ► ปลด Flag
   - Edit: แก้ไขเนื้อหาบางส่วน (ลบลิงก์/คำหยาบ)
   - Remove: ลบเนื้อหาทั้งหมด
   - Lock Thread: ปิดไม่ให้ Reply

5. **Warning/Ban / ตักเตือน/แบน**
   - Warning: ส่งข้อความเตือน
   - Temp Ban: แบนชั่วคราว (1-30 วัน)
   - Permanent Ban: แบนถาวร
   - Shadow Ban: ผู้ใช้โพสต์ได้แต่คนอื่นไม่เห็น

6. **Log Action / บันทึกการดำเนินการ**
   - บันทึก Mod Action + Reason
   - บันทึก Moderator ID
   - สำหรับ Appeal / Audit

---

### 5. Reputation & Karma Flow / Flow ระบบชื่อเสียงและ Karma

```
┌─────────────────┐
│  User Activity  │
│  Detected       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Identify       │
│  Activity Type  │
└────────┬────────┘
         │
    ┌────┴──────────┐
    │       │       │
    ▼       ▼       ▼
┌──────┐┌──────┐┌──────┐
│Post  ││Reply ││Vote  │
│Thread││      ││      │
│(+10) ││(+5)  ││(±1)  │
└──┬───┘└──┬───┘└──┬───┘
   │       │       │
   └───────┴───┬───┘
               │
               ▼
┌─────────────────┐
│  Calculate      │
│  Reputation     │
│  Points         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Level    │
│  Threshold      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│No    │  │Level Up! │
│Change│  │New Badge │
└──┬───┘  └──┬───────┘
   │         │
   └────┬────┘
        │
        ▼
┌─────────────────┐
│  Unlock New     │
│  Privileges     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **User Activity / กิจกรรมผู้ใช้**
   - โพสต์กระทู้, ตอบกลับ, Vote
   - ได้รับ Upvote, Best Answer
   - Report ที่ถูกต้อง

2. **Identify Activity Type / ระบุประเภทกิจกรรม**
   - Post Thread: +10 Points
   - Reply: +5 Points
   - Receive Upvote: +2 Points
   - Best Answer: +15 Points
   - Receive Downvote: -1 Point

3. **Calculate Reputation / คำนวณ Reputation**
   - รวมคะแนนทั้งหมด
   - อัปเดต Total Reputation
   - บันทึก History

4. **Check Level Threshold / ตรวจสอบระดับ**
   - Newbie: 0-99 Points
   - Member: 100-499 Points
   - Active: 500-1,999 Points
   - Expert: 2,000-9,999 Points
   - Legend: 10,000+ Points

5. **Level Up & Badge / เลื่อนระดับ**
   - แจ้ง Notification "Congratulations!"
   - ได้รับ Badge ใหม่
   - แสดงข้าง Username

6. **Unlock Privileges / ปลดล็อคสิทธิ์**
   - 100+ Points: สร้าง Thread ได้
   - 500+ Points: โหวตได้
   - 1,000+ Points: สร้าง Tag ได้
   - 5,000+ Points: สมัครเป็น Mod ได้

---

### 6. Search Flow / Flow การค้นหา

```
┌─────────────────┐
│  User Types     │
│  Search Query   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Parse Query    │
│  (Keywords/     │
│   Filters)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Search Index   │
│  (Full-text     │
│   Search)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Rank Results   │
│  (Relevance/    │
│   Date/Votes)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Display        │
│  Results with   │
│  Snippets       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Suggest        │
│  Related        │
│  Threads        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Search Query / ค้นหา**
   - พิมพ์คำค้นหา
   - Autocomplete/Suggest
   - Recent Searches

2. **Parse Query / แยกวิเคราะห์คำค้น**
   - แยก Keywords
   - ตรวจจับ Filters (category:, tag:, author:)
   - ตรวจจับ Date Range

3. **Search Index / ค้นหาใน Index**
   - Full-text Search (Elasticsearch/Meilisearch)
   - Thai Word Segmentation (ตัดคำไทย)
   - Fuzzy Matching (พิมพ์ผิดได้)

4. **Rank Results / จัดอันดับผลลัพธ์**
   - Relevance Score
   - Recency (ใหม่กว่าอันดับสูงกว่า)
   - Popularity (Vote Count, View Count)
   - Filter: Category, Date, Solved/Unsolved

5. **Display Results / แสดงผล**
   - แสดง Title + Snippet (Highlighted Keywords)
   - แสดง Category, Author, Date
   - แสดง Vote Count & Reply Count

6. **Related Threads / กระทู้ที่เกี่ยวข้อง**
   - Similar Threads (Based on Content)
   - Same Tags
   - Same Author's Other Threads

---

### 7. Pin/Sticky & Thread Management Flow / Flow การปักหมุดและจัดการกระทู้

```
┌─────────────────┐
│  Moderator      │
│  Selects Thread │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Choose Action  │
└────────┬────────┘
         │
    ┌────┴──────────────┐
    │       │       │   │
    ▼       ▼       ▼   ▼
┌──────┐┌──────┐┌──────┐┌──────┐
│Pin / ││Lock  ││Move  ││Archive│
│Sticky││Thread││Category││      │
└──┬───┘└──┬───┘└──┬───┘└──┬───┘
   │       │       │       │
   └───────┴───────┴───┬───┘
                       │
                       ▼
┌─────────────────┐
│  Update Thread  │
│  Status         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify Thread  │
│  Participants   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Select Thread / เลือกกระทู้**
   - Mod เลือกกระทู้จาก Dashboard
   - หรือจาก Thread Detail Page
   - ตรวจสอบสิทธิ์ Mod

2. **Choose Action / เลือกดำเนินการ**
   - Pin/Sticky: ปักหมุดให้อยู่บนสุด
   - Lock: ปิดไม่ให้ Reply
   - Move: ย้ายไปหมวดหมู่อื่น
   - Archive: เก็บเข้า Archive
   - Merge: รวมกับกระทู้อื่น

3. **Pin/Sticky / ปักหมุด**
   - Global Pin: แสดงทุก Category
   - Category Pin: แสดงเฉพาะ Category นั้น
   - กำหนดวันหมดอายุ Pin (Optional)

4. **Lock Thread / ล็อคกระทู้**
   - ปิดไม่ให้ Reply ใหม่
   - แสดง Lock Icon
   - ระบุเหตุผล

5. **Move Category / ย้ายหมวดหมู่**
   - เลือก Category ปลายทาง
   - สร้าง Redirect Link (เดิม)
   - แจ้ง OP

6. **Notify Participants / แจ้งผู้เกี่ยวข้อง**
   - แจ้ง OP (Thread Owner)
   - แจ้งผู้ที่ Reply
   - แสดง Mod Action Log

---

### 8. User Roles & Permissions Flow / Flow การจัดการบทบาทและสิทธิ์

```
┌─────────────────┐
│  New User       │
│  Registers      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign Default │
│  Role           │
│  (Member)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  User Earns     │
│  Reputation     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply for      │
│  Role Upgrade   │
│  (or Admin      │
│   Promotes)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review         │
│  Application    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Approve│ │Reject│
└──┬───┘  └──────┘
   │
   ▼
┌─────────────────┐
│  Assign New     │
│  Role &         │
│  Permissions    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **New User / ผู้ใช้ใหม่**
   - สมัครสมาชิก
   - Verify Email
   - ยอมรับ Community Guidelines

2. **Default Role / บทบาทเริ่มต้น**
   - Guest: อ่านได้อย่างเดียว
   - Member: โพสต์ได้, Reply ได้, Vote ได้
   - กำหนดข้อจำกัด (เช่น โพสต์ได้ 5 ครั้ง/วัน)

3. **Earn Reputation / สะสม Reputation**
   - ทำกิจกรรมในฟอรัม
   - สะสม Points
   - ปลดล็อคความสามารถ

4. **Apply for Role Upgrade / สมัครเลื่อนบทบาท**
   - ผู้ใช้สมัครเอง (Moderator Application)
   - Admin Promote โดยตรง
   - Auto-promote เมื่อถึง Threshold

5. **Role Hierarchy / ลำดับบทบาท**
   - Guest: อ่านอย่างเดียว
   - Member: โพสต์, Reply, Vote
   - Trusted Member: สร้าง Tag, Report Priority
   - Moderator: Edit/Delete/Lock/Pin
   - Admin: Full Control, User Management
   - Super Admin: System Settings, Plugin Management

6. **Assign Permissions / กำหนดสิทธิ์**
   - กำหนดสิทธิ์ตาม Role
   - Custom Permission per Category
   - Override สำหรับกรณีพิเศษ

---

## 📝 Notes / หมายเหตุ

### Anti-Spam & Abuse / ป้องกัน Spam และการละเมิด

- Rate Limiting (จำกัดจำนวนโพสต์ต่อนาที)
- CAPTCHA สำหรับ New Users
- IP Banning / Range Ban
- Honeypot Fields สำหรับ Bot Detection

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- Full-text Search Engine (Elasticsearch/Meilisearch)
- CDN สำหรับ Static Assets & Uploaded Images
- Cache Popular Threads (Redis)
- Pagination & Infinite Scroll

### Notification Strategy / กลยุทธ์การแจ้งเตือน

- In-app Notification (Real-time via WebSocket)
- Email Digest (Daily/Weekly Summary)
- Push Notification (Mobile App)
- Mute/Unmute per Thread/Category

### Security Considerations / ข้อควรพิจารณาด้านความปลอดภัย

- XSS Protection (Sanitize HTML Input)
- CSRF Protection
- Content Security Policy (CSP)
- Uploaded File Scanning (Malware)
- PDPA Compliance สำหรับข้อมูลส่วนบุคคล

---

**Last Updated:** February 24, 2026
