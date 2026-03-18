# Email System Flow / Flow ระบบอีเมล

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบอีเมล ครอบคลุมกระบวนการตั้งแต่การเขียนอีเมล การส่งผ่าน SMTP การรับผ่าน IMAP/POP จนถึงการค้นหาและการจัดการ Attachment

---

## 🔄 Core Flows / Flow หลัก

### 1. Compose & Send Flow / Flow การเขียนและส่งอีเมล

```
┌─────────────────┐
│  User Clicks    │
│  "Compose"      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Enter          │
│  Recipients     │
│  (To/CC/BCC)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Write Subject  │
│  & Body         │
│  (Rich Text/    │
│   Plain Text)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add            │
│  Attachments    │
│  (Files/Images) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Click "Send"   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Recipients     │
│  (MX Lookup)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  SMTP           │
│  Handshake      │
│  & Delivery     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Sent  │  │Bounce│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Bounce
   │              Notification
   ▼
┌─────────────────┐
│  Save to        │
│  "Sent" Folder  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Compose / เขียนอีเมล**
   - เปิดหน้า Compose
   - Auto-save Draft ทุก 30 วินาที
   - โหลด Signature อัตโนมัติ

2. **Enter Recipients / กรอกผู้รับ**
   - To: ผู้รับหลัก
   - CC: สำเนาถึง
   - BCC: สำเนาลับ
   - Autocomplete จาก Contact List

3. **Write Content / เขียนเนื้อหา**
   - Subject Line
   - Body (Rich Text: Bold, Italic, Link, List)
   - Inline Images
   - Signature (Auto-insert)

4. **Add Attachments / แนบไฟล์**
   - เลือกไฟล์จากเครื่อง
   - Drag & Drop
   - จำกัดขนาด (เช่น 25 MB)
   - Cloud Attachment (Google Drive, OneDrive)

5. **Send / ส่ง**
   - ตรวจสอบ Missing Subject ► Warning
   - ตรวจสอบ Missing Attachment (ถ้ามีคำว่า "แนบ") ► Warning
   - Schedule Send (ส่งภายหลัง)
   - Undo Send (5-30 วินาที)

6. **SMTP Delivery / ส่งผ่าน SMTP**
   - MX Record Lookup สำหรับ Recipient Domain
   - SMTP Handshake (EHLO, AUTH, MAIL FROM, RCPT TO)
   - TLS Encryption (STARTTLS)
   - DKIM/SPF/DMARC Signing

7. **Delivery Result / ผลการส่ง**
   - Success: บันทึกใน Sent Folder
   - Bounce: Permanent (550) หรือ Temporary (450)
   - Retry สำหรับ Temporary Bounce

---

### 2. Receive Flow (IMAP/POP) / Flow การรับอีเมล

```
┌─────────────────┐
│  Incoming       │
│  Email via      │
│  SMTP           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  MTA Receives   │
│  (Postfix/      │
│   Exchange)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  SPF/DKIM/      │
│  DMARC Check    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Reject / Quarantine
   │
   ▼
┌─────────────────┐
│  Spam Filter    │
│  (SpamAssassin/ │
│   ML-based)     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Clean │  │Spam  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Move to Spam
   │
   ▼
┌─────────────────┐
│  Deliver to     │
│  Mailbox        │
│  (IMAP Store)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply Rules    │
│  (User Filters) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify User    │
│  (Push/Badge)   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Incoming Email / อีเมลเข้ามา**
   - อีเมลเข้ามาทาง SMTP Port 25
   - MTA (Mail Transfer Agent) รับ
   - ตรวจสอบ Recipient มีอยู่ในระบบ

2. **SPF/DKIM/DMARC Check / ตรวจสอบความน่าเชื่อถือ**
   - SPF: ตรวจสอบ IP ผู้ส่งอยู่ใน DNS Record
   - DKIM: ตรวจสอบ Digital Signature
   - DMARC: กำหนด Policy (Reject/Quarantine/None)

3. **Spam Filter / กรอง Spam**
   - Rule-based: SpamAssassin Score
   - ML-based: Trained Model
   - Reputation Check: Sender IP/Domain
   - Content Analysis: Keywords, Links, Patterns

4. **Deliver to Mailbox / ส่งเข้ากล่องจดหมาย**
   - จัดเก็บใน IMAP Store (Dovecot/Exchange)
   - สร้าง Message Index
   - อัปเดต Mailbox Stats (Unread Count)

5. **Apply User Rules / ใช้กฎผู้ใช้**
   - Filter Rules (ถ้า From=X ► ย้ายไป Folder Y)
   - Auto-label (ถ้า Subject มี "Invoice" ► Label: Finance)
   - Auto-forward (ส่งต่ออัตโนมัติ)
   - Vacation Reply (ตอบอัตโนมัติ)

6. **Notify User / แจ้งเตือน**
   - Push Notification (Mobile)
   - Desktop Notification
   - Badge Count Update
   - Sound Alert

---

### 3. Inbox Management Flow / Flow การจัดการกล่องจดหมาย

```
┌─────────────────┐
│  Open Inbox     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Load Message   │
│  List           │
│  (Paginated)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Sort / Filter  │
│  (Date/From/    │
│   Unread)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select         │
│  Message(s)     │
└────────┬────────┘
         │
    ┌────┴──────────────┐
    │       │       │   │
    ▼       ▼       ▼   ▼
┌──────┐┌──────┐┌──────┐┌──────┐
│Read  ││Reply ││Archive││Delete│
│      ││/Fwd  ││      ││      │
└──┬───┘└──┬───┘└──┬───┘└──┬───┘
   │       │       │       │
   └───────┴───────┴───┬───┘
                       │
                       ▼
┌─────────────────┐
│  Update Message │
│  Status         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Open Inbox / เปิดกล่องจดหมาย**
   - Sync กับ IMAP Server
   - แสดง Unread Count
   - แสดง Message Preview

2. **Load Message List / โหลดรายการอีเมล**
   - Pagination (50 ข้อความต่อหน้า)
   - Thread View (Group by Conversation)
   - Snippet Preview (ข้อความ 1-2 บรรทัดแรก)

3. **Sort & Filter / เรียงลำดับและกรอง**
   - เรียงตามวันที่ (ใหม่สุด/เก่าสุด)
   - กรอง: Unread, Starred, Has Attachment
   - กรอง: From Specific Sender

4. **Message Actions / ดำเนินการ**
   - Read: เปิดอ่าน ► Mark as Read
   - Reply: ตอบกลับ (Reply/Reply All)
   - Forward: ส่งต่อ
   - Archive: เก็บถาวร (ออกจาก Inbox)
   - Delete: ย้ายไป Trash
   - Mark Star/Important
   - Snooze (กลับมาแจ้งเตือนทีหลัง)

5. **Batch Actions / ดำเนินการหลายข้อความ**
   - Select All ► Delete/Archive/Mark Read
   - Move to Folder
   - Apply Label

---

### 4. Spam Filter Flow / Flow การกรอง Spam

```
┌─────────────────┐
│  Incoming       │
│  Message        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Header         │
│  Analysis       │
│  (SPF/DKIM/IP)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Content        │
│  Analysis       │
│  (Keywords/     │
│   Links/Images) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  ML Scoring     │
│  (Bayesian /    │
│   Neural Net)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Spam Score     │
│  (0-10)         │
└────────┬────────┘
         │
    ┌────┴──────────┐
    │       │       │
    ▼       ▼       ▼
┌──────┐┌──────┐┌──────┐
│<3    ││3-7   ││>7    │
│Clean ││Suspect││Spam  │
└──┬───┘└──┬───┘└──┬───┘
   │       │       │
   ▼       ▼       ▼
┌──────┐┌──────┐┌──────┐
│Inbox ││Spam  ││Reject│
│      ││Folder││      │
└──────┘└──────┘└──────┘
```

**ขั้นตอนการทำงาน:**

1. **Incoming Message / อีเมลเข้ามา**
   - รับจาก MTA
   - เริ่มกระบวนการกรอง
   - Log สำหรับ Debug

2. **Header Analysis / วิเคราะห์ Header**
   - ตรวจสอบ Sender IP Reputation
   - ตรวจสอบ SPF/DKIM Result
   - ตรวจสอบ Forged Headers
   - ตรวจสอบ Reverse DNS

3. **Content Analysis / วิเคราะห์เนื้อหา**
   - Spam Keywords (ซื้อ, โปรโมชัน, ฟรี)
   - Suspicious Links (Shortened URLs, Phishing)
   - Image-to-Text Ratio
   - HTML Obfuscation

4. **ML Scoring / ให้คะแนนด้วย ML**
   - Bayesian Classifier (ฝึกจาก User Feedback)
   - Neural Network (Deep Learning)
   - User-specific Model (เรียนรู้จาก User)

5. **Calculate Score / คำนวณคะแนน**
   - รวมคะแนนจากทุก Factor
   - 0-3: Clean ► Inbox
   - 3-7: Suspect ► Spam Folder
   - 7+: Spam ► Reject

6. **User Feedback Loop / Feedback จากผู้ใช้**
   - "Report Spam": ย้ายเข้า Spam ► ฝึก Model
   - "Not Spam": ย้ายออกจาก Spam ► ฝึก Model
   - Whitelist/Blacklist Sender

---

### 5. Labels & Folders Flow / Flow การจัดการ Label และ Folder

```
┌─────────────────┐
│  User Creates   │
│  Label / Folder │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Name &     │
│  Color          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Filter  │
│  Rule           │
│  (Auto-apply)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply to       │
│  Existing       │
│  Messages       │
│  (Optional)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auto-apply     │
│  to Future      │
│  Messages       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Organize       │
│  Nested         │
│  Hierarchy      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Label/Folder / สร้าง Label/Folder**
   - ตั้งชื่อ (เช่น Work, Finance, Personal)
   - เลือกสี (Color Code)
   - เลือก Parent (Nested Folders)

2. **Create Filter Rule / สร้างกฎ Auto-apply**
   - From: email@example.com ► Label: Work
   - Subject Contains "Invoice" ► Label: Finance
   - Has Attachment ► Label: Documents
   - Size > 5 MB ► Label: Large Files

3. **Apply to Existing / ใช้กับอีเมลที่มี**
   - สแกนอีเมลเก่า
   - ใช้ Filter Rule กับข้อความที่ตรง
   - Batch Processing

4. **Auto-apply Future / ใช้กับอีเมลใหม่**
   - ทุกอีเมลใหม่ผ่าน Filter Rules
   - ใช้ Label อัตโนมัติ
   - ย้าย Folder อัตโนมัติ

5. **Manual Apply / ใช้ด้วยมือ**
   - ลาก Drop อีเมลเข้า Folder
   - คลิก Label จาก Dropdown
   - Multi-select ► Apply Label

6. **Organize Hierarchy / จัด Hierarchy**
   - Parent/Child Folders
   - Drag & Drop จัดลำดับ
   - Collapse/Expand

---

### 6. Search Flow / Flow การค้นหาอีเมล

```
┌─────────────────┐
│  User Types     │
│  Search Query   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Parse Search   │
│  Operators      │
│  (from: to:     │
│   subject: has:) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Full-text      │
│  Search Index   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Filter Results │
│  (Date/Label/   │
│   Attachment)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Rank by        │
│  Relevance      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Display        │
│  Results with   │
│  Highlighted    │
│  Keywords       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Search Query / ค้นหา**
   - พิมพ์คำค้นหาในช่อง Search
   - Autocomplete Suggestions
   - Recent Searches

2. **Parse Search Operators / แยกวิเคราะห์**
   - `from:user@email.com`: ค้นหาจากผู้ส่ง
   - `to:me`: ค้นหาอีเมลที่ส่งถึงฉัน
   - `subject:meeting`: ค้นหาใน Subject
   - `has:attachment`: มีไฟล์แนบ
   - `after:2026-01-01`: หลังวันที่กำหนด
   - `label:work`: ใน Label ที่กำหนด

3. **Full-text Search / ค้นหาเต็มข้อความ**
   - ค้นหาใน Subject + Body + Attachment Name
   - ค้นหาใน Attachment Content (PDF, DOC)
   - Thai Word Segmentation

4. **Filter Results / กรองผลลัพธ์**
   - Date Range
   - Label/Folder
   - Has Attachment / Size
   - Read/Unread

5. **Rank by Relevance / จัดอันดับ**
   - Relevance Score
   - Recency (ใหม่กว่าอันดับสูงกว่า)
   - Sender Importance

6. **Display Results / แสดงผล**
   - Highlighted Keywords
   - Snippet ที่ตรงกับคำค้น
   - Quick Actions (Reply/Forward/Delete)

---

### 7. Attachment Management Flow / Flow การจัดการไฟล์แนบ

```
┌─────────────────┐
│  User Attaches  │
│  File           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check File     │
│  Size & Type    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Within│  │Over  │
│Limit │  │Limit │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Suggest Cloud
   │              Link Instead
   ▼
┌─────────────────┐
│  Virus Scan     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Clean │  │Virus │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Block & Alert
   │
   ▼
┌─────────────────┐
│  Upload &       │
│  Encode         │
│  (Base64/MIME)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Attach to      │
│  Email          │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Attach File / แนบไฟล์**
   - คลิก Attach / Drag & Drop
   - เลือกจากเครื่อง
   - เลือกจาก Cloud Storage

2. **Check Size & Type / ตรวจสอบขนาดและประเภท**
   - Size Limit: 25 MB (Individual), 50 MB (Total)
   - Blocked Types: .exe, .bat, .cmd, .scr
   - Allowed Types: .pdf, .doc, .xlsx, .jpg, .png

3. **Over Limit / เกินขนาด**
   - แนะนำส่งผ่าน Cloud Link
   - อัปโหลดไป Google Drive / OneDrive
   - แทรก Link ใน Email Body

4. **Virus Scan / สแกนไวรัส**
   - สแกนด้วย Antivirus Engine (ClamAV)
   - ตรวจสอบ Malware Signatures
   - ถ้าพบ ► Block & แจ้งเตือน

5. **Upload & Encode / อัปโหลดและ Encode**
   - MIME Encoding (Base64)
   - กำหนด Content-Type
   - Content-Disposition: attachment

6. **Attach to Email / แนบกับอีเมล**
   - เพิ่ม Attachment Part ใน Email
   - แสดง Filename + Size
   - Preview สำหรับ Images/PDF

---

## 📝 Notes / หมายเหตุ

### Email Standards / มาตรฐานอีเมล

- RFC 5321 (SMTP), RFC 3501 (IMAP), RFC 1939 (POP3)
- RFC 2045-2049 (MIME)
- DKIM (RFC 6376), SPF (RFC 7208), DMARC (RFC 7489)
- S/MIME & PGP สำหรับ End-to-End Encryption

### Deliverability / การส่งถึงปลายทาง

- Warm Up IP สำหรับ New Sending Domain
- Monitor Bounce Rate (< 2%)
- Monitor Spam Complaint Rate (< 0.1%)
- Feedback Loop (FBL) กับ ISP

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- IMAP IDLE สำหรับ Push Notification
- Mailbox Indexing สำหรับ Fast Search
- Attachment Storage: Object Storage (S3)
- CDN สำหรับ Inline Images

### Security Considerations / ข้อควรพิจารณาด้านความปลอดภัย

- TLS Encryption (STARTTLS / Implicit TLS)
- 2FA สำหรับ Login
- Phishing Detection & Warning
- Data Loss Prevention (DLP) สำหรับ Sensitive Content
- PDPA Compliance สำหรับ Email Content

---

**Last Updated:** February 24, 2026
