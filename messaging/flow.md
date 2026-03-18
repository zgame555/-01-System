# Messaging / Chat System Flow / Flow ระบบข้อความและแชท

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ Messaging / Chat System ครอบคลุมกระบวนการสำคัญต่างๆ ตั้งแต่การส่งข้อความ 1-on-1, Group Chat, Media Message, การค้นหาข้อความ, End-to-End Encryption, Real-time Delivery, Reactions & Threads, Presence/Online Status, Message Moderation ไปจนถึง Channel/Broadcast

---

## 🔄 Core Flows / Flow หลัก

### 1. Direct Message (1-on-1) Flow / Flow การส่งข้อความตรง (1 ต่อ 1)

```
┌─────────────────┐
│  User A Opens   │
│  Chat with      │
│  User B         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Existing │
│  Conversation   │
│  (A ↔ B)        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Found │  │Not Found │
└──┬───┘  └──┬───────┘
   │         │
   │         ▼
   │    ┌─────────────────┐
   │    │  Create New     │
   │    │  Conversation   │
   │    │  (type: direct) │
   │    └──┬──────────────┘
   │       │
   ◄───────┘
   │
   ▼
┌─────────────────┐
│  Load Message   │
│  History        │
│  (Paginated)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Subscribe      │
│  WebSocket      │
│  Channel        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  User A Starts  │
│  Typing         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Emit Typing    │
│  Indicator      │
│  to User B      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  User A Sends   │
│  Message        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Message        │
│  Content        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Store Message  │
│  in Database    │
│  (status: sent) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Deliver via    │
│  WebSocket      │
│  to User B      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌────────┐
│Online│  │Offline │
└──┬───┘  └──┬─────┘
   │         │
   │         └──► Queue + Push Notification
   │
   ▼
┌─────────────────┐
│  Update Status  │
│  → delivered    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  User B Reads   │
│  Message        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Read      │
│  Receipt        │
│  to User A      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Status  │
│  → read         │
│  (with          │
│   timestamp)    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Start Conversation / เริ่มบทสนทนา**
   - User A เปิดหน้า Chat กับ User B
   - ระบบค้นหา Conversation ที่มีอยู่ระหว่าง A กับ B (lookup by participant pair)
   - ถ้าไม่พบ → สร้าง Conversation ใหม่ (type: `direct`, participants: [A, B])
   - ถ้าพบ → โหลด Conversation เดิม

2. **Load Message History / โหลดประวัติข้อความ**
   - ดึงข้อความล่าสุด (Paginated: ครั้งละ 50 ข้อความ)
   - ใช้ Cursor-based Pagination (lastMessageId) เพื่อป้องกัน Offset Drift
   - โหลด Unread Messages ก่อนเสมอ
   - Cache ข้อความที่เข้าถึงบ่อยไว้ใน Client-side Storage

3. **Typing Indicator / ตัวบ่งชี้การพิมพ์**
   - เมื่อ User A เริ่มพิมพ์ → ส่ง `typing_start` Event ผ่าน WebSocket
   - เมื่อหยุดพิมพ์ 3 วินาที → ส่ง `typing_stop` Event
   - Throttle Typing Events ทุก 2 วินาที ป้องกัน Overhead
   - แสดงผล "กำลังพิมพ์..." ที่ฝั่ง User B

4. **Send Message / ส่งข้อความ**
   - Validate ข้อความ (ไม่ว่าง, ความยาวไม่เกิน 10,000 ตัวอักษร, ไม่มี Malicious Content)
   - สร้าง Message Record (id, conversationId, senderId, content, type, status: `sent`, createdAt)
   - อัปเดต Conversation.lastMessageId และ lastMessageAt
   - เพิ่ม Unread Count ของ User B

5. **Deliver Message / ส่งข้อความถึงผู้รับ**
   - ตรวจสอบว่า User B Online หรือไม่
   - ถ้า Online → ส่งผ่าน WebSocket ทันที → อัปเดต status: `delivered`
   - ถ้า Offline → เข้า Message Queue → ส่ง Push Notification
   - เมื่อ User B กลับมา Online → Sync ข้อความที่ค้างอยู่ทั้งหมด

6. **Read Receipt / ใบตอบรับการอ่าน**
   - เมื่อ User B เปิดอ่านข้อความ → ส่ง Read Receipt Event
   - อัปเดต Message status: `read` พร้อม readAt Timestamp
   - แจ้ง User A ว่าข้อความถูกอ่านแล้ว (แสดงเครื่องหมาย ✓✓)
   - Batch Read Receipts: อัปเดตทุกข้อความที่ยังไม่อ่านพร้อมกัน
   - รีเซ็ต Unread Count ของ User B เป็น 0

---

### 2. Group Chat Flow / Flow แชทกลุ่ม

```
┌─────────────────┐
│  User Creates   │
│  New Group      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Group      │
│  Name / Avatar  │
│  / Description  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Initial │
│  Members        │
│  (Min: 2)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Members        │
│  (Exist/Blocked)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Group   │
│  Conversation   │
│  (type: group)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign Roles   │
│  Creator=Owner  │
│  Others=Member  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify All     │
│  Members        │
│  "Added to      │
│   Group"        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  System Message │
│  "Group Created │
│   by User A"    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Members Send   │
│  Messages       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Fan-out to     │
│  All Members    │
│  (WebSocket +   │
│   Push)         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Track Per-     │
│  Member Read    │
│  Status         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Group / สร้างกลุ่ม**
   - ผู้ใช้กำหนด Group Name (required, max 100 chars), Avatar (optional), Description (optional, max 500 chars)
   - เลือกสมาชิกเริ่มต้น (อย่างน้อย 2 คน, สูงสุด 500 คน)
   - Validate: ตรวจสอบว่าสมาชิกทุกคนมีบัญชีอยู่จริง, ไม่ถูก Block
   - สร้าง Conversation Record (type: `group`, name, avatarUrl, createdBy)

2. **Admin Roles / บทบาทผู้ดูแล**
   - **Owner:** ผู้สร้างกลุ่ม — มีสิทธิ์ทุกอย่างรวมถึงลบกลุ่ม, แต่งตั้ง Admin
   - **Admin:** ได้รับแต่งตั้งจาก Owner — เพิ่ม/ลบสมาชิก, แก้ไขข้อมูลกลุ่ม, Pin ข้อความ, Mute สมาชิก
   - **Member:** สมาชิกทั่วไป — ส่งข้อความ, อ่านข้อความ, ออกจากกลุ่ม
   - เก็บ Role ใน ConversationMember (userId, conversationId, role, joinedAt)

3. **Send Group Message / ส่งข้อความในกลุ่ม**
   - Validate สิทธิ์ของผู้ส่ง (ต้องเป็นสมาชิก, ไม่ถูก Mute)
   - สร้าง Message Record เช่นเดียวกับ Direct Message
   - Fan-out: ส่งข้อความไปยังสมาชิกทุกคนในกลุ่ม
   - ใช้ Write-behind Pattern: เขียน DB ก่อน → จากนั้น Fan-out ผ่าน Message Queue
   - สำหรับกลุ่มใหญ่ (>100 คน) ใช้ Read-fanout แทน Write-fanout

4. **Member Management / การจัดการสมาชิก**
   - **เพิ่มสมาชิก:** Admin+ เชิญผู้ใช้ → ส่ง System Message "User X added User Y"
   - **ลบสมาชิก:** Admin+ ลบผู้ใช้ → ส่ง System Message "User X removed User Y"
   - **ออกจากกลุ่ม:** สมาชิกเลือกออก → ส่ง System Message "User X left the group"
   - **โอน Ownership:** Owner โอนให้ผู้อื่นเมื่อต้องการออก
   - **Mute สมาชิก:** Admin+ Mute → สมาชิกไม่สามารถส่งข้อความได้ชั่วคราว (กำหนดระยะเวลา)

5. **Group Settings / การตั้งค่ากลุ่ม**
   - แก้ไข Group Name, Avatar, Description (Admin+)
   - ตั้งค่า Invite Link (เปิด/ปิด, กำหนดอายุ)
   - ตั้ง Admin-only Messaging (เฉพาะ Admin ส่งข้อความได้)
   - ตั้ง Auto-delete Messages (หลังจาก 24h / 7d / 30d)
   - Pin ข้อความสำคัญ (สูงสุด 50 ข้อความ)

6. **Group Read Status / สถานะการอ่านในกลุ่ม**
   - ติดตาม Read Status ของแต่ละสมาชิกแยกกัน
   - แสดง "อ่านแล้ว X คน" (ไม่ระบุชื่อทั้งหมด ยกเว้นกดดูรายละเอียด)
   - สำหรับกลุ่มใหญ่ ใช้ Approximate Count แทน Exact Count

---

### 3. Media Message Flow / Flow การส่งสื่อ (รูปภาพ/วิดีโอ/ไฟล์)

```
┌─────────────────┐
│  User Selects   │
│  Media File     │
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
   │              (Type/Size Exceeded)
   │
   ▼
┌─────────────────┐
│  Compress /     │
│  Optimize       │
│  (Client-side)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Request        │
│  Pre-signed     │
│  Upload URL     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Upload to      │
│  Object Storage │
│  (S3/MinIO)     │
│  [Show Progress]│
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Success│  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Retry Upload
   │              (Max 3 Attempts)
   │
   ▼
┌─────────────────┐
│  Server-side    │
│  Processing     │
│  (Async)        │
└────────┬────────┘
         │
    ┌────┼────────┐
    │    │        │
    ▼    ▼        ▼
┌─────┐┌─────┐┌──────┐
│Thumb││Trans ││Virus │
│nail ││code  ││Scan  │
└──┬──┘└──┬──┘└──┬───┘
   │      │      │
   ◄──────┴──────┘
   │
   ▼
┌─────────────────┐
│  Store in CDN   │
│  (Multiple      │
│   Resolutions)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Message │
│  with Media     │
│  Metadata       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Deliver with   │
│  Preview /      │
│  Thumbnail      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **File Selection & Validation / เลือกและตรวจสอบไฟล์**
   - รองรับประเภท: Image (JPEG, PNG, GIF, WebP), Video (MP4, WebM, MOV), Document (PDF, DOC, XLS, ZIP)
   - ขนาดสูงสุด: Image 20MB, Video 100MB, Document 50MB
   - ตรวจสอบ MIME Type ที่ Server-side (ไม่เชื่อ Client Extension เพียงอย่างเดียว)
   - ตรวจสอบ Dimensions สำหรับ Image/Video

2. **Client-side Compression / การบีบอัดฝั่ง Client**
   - Image: Resize เหลือ max 2048px (ด้านยาว), ลด Quality เป็น 80%
   - Video: Transcode เป็น H.264, ลด Bitrate ตามความเหมาะสม
   - แสดง Preview ทันทีก่อน Upload (Optimistic UI)
   - สร้าง BlurHash สำหรับ Image Placeholder

3. **Upload to Storage / อัปโหลดไปยังที่เก็บ**
   - ขอ Pre-signed URL จาก Server (หมดอายุ 15 นาที)
   - Upload ตรงไปยัง Object Storage (S3/MinIO) ไม่ผ่าน API Server
   - แสดง Upload Progress Bar ให้ผู้ใช้
   - รองรับ Resumable Upload สำหรับไฟล์ใหญ่ (ใช้ Multipart Upload)

4. **Server-side Processing / การประมวลผลฝั่ง Server**
   - **Thumbnail Generation:** สร้าง Thumbnail หลายขนาด (150x150, 300x300, 600x600)
   - **Video Transcoding:** แปลงเป็น Multiple Resolutions (480p, 720p, 1080p) + HLS Streaming
   - **Virus Scan:** สแกนไฟล์ด้วย ClamAV หรือเทียบเท่า ก่อนอนุญาตให้เข้าถึง
   - **EXIF Stripping:** ลบ EXIF Metadata ออกจาก Image (ป้องกัน Location Leak)
   - ทำแบบ Async ผ่าน Background Worker (ไม่ Block ผู้ใช้)

5. **CDN Distribution / การกระจายผ่าน CDN**
   - อัปโหลดไฟล์ที่ประมวลผลแล้วไปยัง CDN
   - สร้าง Signed URLs สำหรับเข้าถึง (หมดอายุตามการตั้งค่า)
   - เก็บ URL หลายขนาด: original, large, medium, thumbnail
   - กำหนด Cache Headers ที่เหมาะสม

6. **Send Media Message / ส่งข้อความพร้อมสื่อ**
   - สร้าง Message Record พร้อม Media Metadata (type, url, thumbnailUrl, width, height, duration, fileSize, mimeType)
   - ส่ง Thumbnail/Preview ไปยังผู้รับก่อน → โหลดไฟล์จริงเมื่อเปิดดู
   - รองรับ Caption พร้อม Media
   - แสดง Download Progress สำหรับผู้รับ

---

### 4. Message Search Flow / Flow การค้นหาข้อความ

```
┌─────────────────┐
│  User Enters    │
│  Search Query   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate &     │
│  Sanitize       │
│  Query          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply Filters  │
│  (Date Range,   │
│   Sender, Type, │
│   Conversation) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Full-text      │
│  Search via     │
│  Elasticsearch  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌─────────┐
│Found │  │No Result│
└──┬───┘  └──┬──────┘
   │         │
   │         └──► Show "No Results"
   │              + Suggest Alternatives
   │
   ▼
┌─────────────────┐
│  Rank Results   │
│  (Relevance +   │
│   Recency)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Highlight      │
│  Matching Text  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Return         │
│  Paginated      │
│  Results with   │
│  Context        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  User Clicks    │
│  Result →       │
│  Jump to        │
│  Message        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Query Input / การป้อนคำค้นหา**
   - รองรับ Full-text Search (ค้นหาข้อความทั่วไป)
   - รองรับ Phrase Search: `"exact phrase"` ค้นหาตรงตัว
   - รองรับ Boolean Operators: `AND`, `OR`, `NOT` สำหรับค้นหาแบบซับซ้อน
   - Sanitize Input ป้องกัน Injection Attacks
   - Minimum Query Length: 2 ตัวอักษร

2. **Filter Application / การใช้ตัวกรอง**
   - **Date Range:** ค้นหาตามช่วงวันที่ (from/to)
   - **Sender:** ค้นหาเฉพาะข้อความจากผู้ส่งคนใดคนหนึ่ง
   - **Message Type:** กรองตามประเภท (text, image, video, file, link)
   - **Conversation:** ค้นหาภายใน Conversation เฉพาะ หรือค้นหาทุก Conversation
   - **Has Attachment:** ค้นหาเฉพาะข้อความที่มีไฟล์แนบ

3. **Search Execution / การดำเนินการค้นหา**
   - ใช้ Elasticsearch สำหรับ Full-text Search
   - Sync ข้อความจาก Primary DB ไปยัง Elasticsearch ผ่าน Change Data Capture (CDC)
   - ค้นหาเฉพาะ Conversations ที่ผู้ใช้เป็นสมาชิก (Permission Check)
   - ใช้ Analyzer ที่รองรับภาษาไทย (ICU Analyzer)

4. **Result Ranking / การจัดอันดับผลลัพธ์**
   - จัดลำดับตาม Relevance Score (TF-IDF / BM25)
   - เพิ่มน้ำหนักข้อความล่าสุด (Recency Boost)
   - เพิ่มน้ำหนัก Conversation ที่ใช้งานบ่อย
   - Personalized Ranking ตามพฤติกรรมผู้ใช้

5. **Highlight & Context / การเน้นข้อความและบริบท**
   - เน้นคำที่ตรงกันด้วย `<mark>` Tag
   - แสดงบริบทรอบข้อความที่ตรงกัน (±30 ตัวอักษร)
   - แสดง Sender Name, Conversation Name, Timestamp

6. **Pagination & Navigation / การแบ่งหน้าและนำทาง**
   - แสดงผลครั้งละ 20 รายการ
   - ใช้ Scroll-based Pagination สำหรับผลลัพธ์จำนวนมาก
   - คลิกผลลัพธ์ → กระโดดไปยังข้อความนั้นใน Conversation
   - Scroll to Message พร้อม Highlight ข้อความที่ค้นหา

---

### 5. End-to-End Encryption Flow / Flow การเข้ารหัสแบบ End-to-End (E2EE)

```
┌─────────────────┐
│  User Registers │
│  Device         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Identity Key   │
│  Pair           │
│  (Public/Private│
│   Ed25519)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Pre-Key Bundle │
│  (Signed Pre-   │
│   Keys +        │
│   One-time Keys)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Upload Public  │
│  Keys to Server │
│  (Private Keys  │
│   Stay Local)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  User A Wants   │
│  to Chat with   │
│  User B         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Fetch User B's │
│  Pre-Key Bundle │
│  from Server    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  X3DH Key       │
│  Agreement      │
│  (Extended      │
│   Triple        │
│   Diffie-       │
│   Hellman)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Establish      │
│  Shared Secret  │
│  (Session Key)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Double Ratchet │
│  Algorithm      │
│  (New Key per   │
│   Message)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Encrypt        │
│  Message with   │
│  AES-256-GCM    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Encrypted │
│  Ciphertext     │
│  (Server Cannot │
│   Read)         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  User B         │
│  Decrypts with  │
│  Session Key    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Ratchet        │
│  Forward        │
│  (New Key for   │
│   Next Message) │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Key Generation / การสร้างกุญแจ**
   - สร้าง **Identity Key Pair** (Ed25519) — คู่กุญแจหลักของอุปกรณ์ สร้างครั้งเดียว
   - สร้าง **Signed Pre-Key** (X25519) — เปลี่ยนทุก 7-30 วัน, Signed ด้วย Identity Key
   - สร้าง **One-time Pre-Keys** (X25519) — จำนวน 100 Keys, ใช้ครั้งเดียวแล้วทิ้ง
   - Private Keys เก็บไว้ในอุปกรณ์เท่านั้น (Secure Enclave / Keystore)

2. **Key Exchange / การแลกเปลี่ยนกุญแจ**
   - Upload Public Keys (Identity Key, Signed Pre-Key, One-time Pre-Keys) ไปยัง Server
   - เมื่อ User A ต้องการคุยกับ User B → ดึง Pre-Key Bundle ของ User B จาก Server
   - ทำ **X3DH (Extended Triple Diffie-Hellman)** เพื่อสร้าง Shared Secret
   - Server เป็นแค่ตัวกลางเก็บ Public Keys — ไม่มี Private Key จึงอ่านข้อความไม่ได้

3. **Double Ratchet / อัลกอริทึม Double Ratchet**
   - ใช้ **Diffie-Hellman Ratchet** สำหรับสร้าง Key ใหม่ทุก Message Exchange
   - ใช้ **Symmetric-key Ratchet** (HMAC-based KDF) สำหรับ Derive Key แต่ละข้อความ
   - **Forward Secrecy:** แม้ Key ปัจจุบันถูก Compromise → ข้อความเก่าถอดรหัสไม่ได้
   - **Post-compromise Security:** หลัง Key Compromise → ระบบกู้คืนความปลอดภัยเมื่อมี DH Exchange ใหม่

4. **Encrypt / Decrypt / การเข้ารหัสและถอดรหัส**
   - เข้ารหัสข้อความด้วย **AES-256-GCM** (Authenticated Encryption)
   - แนบ Header: DH Public Key, Previous Chain Length, Message Number
   - ผู้รับใช้ Header เพื่อ Derive Decryption Key ที่ถูกต้อง
   - รองรับ Out-of-order Messages (เก็บ Message Keys สำหรับข้อความที่ยังไม่ได้รับ)

5. **Device Verification / การยืนยันอุปกรณ์**
   - แสดง **Safety Number** (Fingerprint) ที่สร้างจาก Identity Keys ของทั้งสองฝ่าย
   - ผู้ใช้สามารถ Verify ด้วยการสแกน QR Code หรือเทียบตัวเลข
   - แจ้งเตือนเมื่อ Identity Key เปลี่ยน (อุปกรณ์ใหม่ / Reinstall)
   - ผู้ใช้ต้อง Approve การเปลี่ยนแปลง Key ก่อนส่งข้อความต่อ

6. **Multi-device E2EE / E2EE สำหรับหลายอุปกรณ์**
   - แต่ละอุปกรณ์มี Key Pair เป็นของตัวเอง
   - ข้อความถูกเข้ารหัสแยกสำหรับแต่ละอุปกรณ์ของผู้รับ (Per-device Encryption)
   - ใช้ **Sender Key** Protocol สำหรับ Group Chat E2EE (ลด Overhead จาก N×M Encryption)
   - Sync Session ระหว่างอุปกรณ์ผ่าน Encrypted Device Sync Channel

---

### 6. Real-time Delivery Flow / Flow การส่งข้อความแบบ Real-time

```
┌─────────────────┐
│  Client Opens   │
│  App / Web      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Establish      │
│  WebSocket      │
│  Connection     │
│  (with JWT)     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Auth  │  │Auth  │
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Reject Connection
   │              (401 Unauthorized)
   │
   ▼
┌─────────────────┐
│  Subscribe to   │
│  User's         │
│  Channels       │
│  (Conversations)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Sync Pending   │
│  Messages       │
│  (Offline Queue)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Heartbeat      │
│  (Every 30s)    │
│  Keep-alive     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  New Message    │
│  Arrives        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check          │
│  Recipient      │
│  Connection     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌────────┐
│Online│  │Offline │
└──┬───┘  └──┬─────┘
   │         │
   │         ▼
   │    ┌─────────────────┐
   │    │  Enqueue in     │
   │    │  Message Queue  │
   │    └────────┬────────┘
   │             │
   │             ▼
   │    ┌─────────────────┐
   │    │  Send Push      │
   │    │  Notification   │
   │    │  (FCM / APNs)   │
   │    └────────┬────────┘
   │             │
   │             ▼
   │    ┌─────────────────┐
   │    │  Store for      │
   │    │  Later Sync     │
   │    └─────────────────┘
   │
   ▼
┌─────────────────┐
│  Deliver via    │
│  WebSocket      │
│  (Low Latency)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Client ACK     │
│  (Confirm       │
│   Received)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update         │
│  Delivery       │
│  Status         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **WebSocket Connection / การเชื่อมต่อ WebSocket**
   - Client เชื่อมต่อ WebSocket พร้อม JWT Token ใน Header/Query
   - Server Validate JWT → ถ้าไม่ผ่าน Reject ทันที
   - ใช้ Sticky Sessions หรือ Redis Pub/Sub สำหรับ Multi-server Setup
   - Fallback เป็น HTTP Long Polling ถ้า WebSocket ไม่รองรับ

2. **Channel Subscription / การสมัครรับข้อมูลช่อง**
   - หลังเชื่อมต่อสำเร็จ → Subscribe ทุก Conversation ที่ผู้ใช้เป็นสมาชิก
   - ใช้ Redis Pub/Sub หรือ NATS สำหรับ Cross-server Message Routing
   - เก็บ Mapping: userId → [connectionId, serverId]
   - รองรับ Multiple Connections (หลายอุปกรณ์พร้อมกัน)

3. **Offline Message Sync / การซิงค์ข้อความที่ค้างอยู่**
   - เมื่อ Client เชื่อมต่อใหม่ → ดึงข้อความที่ยังไม่ได้รับ (undelivered)
   - ใช้ `lastSeenMessageId` ของ Client เป็นจุดเริ่มต้น
   - ส่ง Batch ข้อความที่ค้างอยู่ตามลำดับเวลา
   - อัปเดต Delivery Status เป็น `delivered` หลัง Sync สำเร็จ

4. **Online/Offline Detection / การตรวจจับ Online/Offline**
   - **Heartbeat:** Client ส่ง Ping ทุก 30 วินาที → Server ตอบ Pong
   - ถ้าไม่ได้รับ Heartbeat ภายใน 90 วินาที → ถือว่า Offline
   - อัปเดต Presence Status ใน Redis (TTL: 90 วินาที)
   - เมื่อ Disconnect → Cleanup Connection Mapping + Broadcast Offline Event

5. **Push Notification Fallback / การแจ้งเตือนสำรอง**
   - ถ้าผู้รับ Offline → ส่ง Push Notification ผ่าน FCM/APNs
   - Delay Push 3-5 วินาที (รอให้ผู้ใช้อาจเปิดแอปกลับมาทัน)
   - Collapse Key: ข้อความจาก Conversation เดียวกันรวมเป็น Push เดียว
   - Silent Push สำหรับ Data Sync (ไม่แสดง Notification แต่ Trigger Background Fetch)

6. **Client Acknowledgment / การตอบรับจาก Client**
   - Client ส่ง ACK กลับหลังได้รับข้อความ
   - ถ้าไม่ได้ ACK ภายใน 5 วินาที → Retry ส่งอีกครั้ง (Max 3 ครั้ง)
   - ใช้ Idempotency Key ป้องกันข้อความซ้ำที่ฝั่ง Client
   - หลังได้ ACK → อัปเดต Message Status: `delivered`

---

### 7. Message Reaction & Thread Flow / Flow การตอบสนองและเธรดข้อความ

```
┌─────────────────┐
│  User Views     │
│  Message        │
└────────┬────────┘
         │
    ┌────┴────────────┐
    │                 │
    ▼                 ▼
┌──────────┐   ┌──────────┐
│  React   │   │  Reply   │
│  to Msg  │   │  in      │
│  (Emoji) │   │  Thread  │
└────┬─────┘   └────┬─────┘
     │              │
     ▼              ▼
┌──────────┐   ┌──────────────┐
│  Select  │   │  Open Thread │
│  Emoji   │   │  View        │
│  from    │   │  (Load       │
│  Picker  │   │   Replies)   │
└────┬─────┘   └──────┬───────┘
     │                │
     ▼                ▼
┌──────────┐   ┌──────────────┐
│  Toggle  │   │  User Types  │
│  Reaction│   │  Reply       │
│  (Add/   │   │  Message     │
│  Remove) │   └──────┬───────┘
└────┬─────┘          │
     │                ▼
     ▼          ┌──────────────┐
┌──────────┐   │  Send Reply  │
│  Broadcast   │  (parentId   │
│  Reaction│   │   = Original │
│  Update  │   │   Message)   │
│  to All  │   └──────┬───────┘
│  Members │          │
└────┬─────┘          ▼
     │          ┌──────────────┐
     ▼          │  Notify      │
┌──────────┐   │  Original    │
│  Show    │   │  Author +    │
│  Reaction│   │  Thread      │
│  Summary │   │  Followers   │
│  (👍 3   │   └──────┬───────┘
│   ❤️ 2)  │          │
└──────────┘          ▼
               ┌──────────────┐
               │  Update      │
               │  Thread      │
               │  Reply Count │
               │  & Preview   │
               └──────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Add Reaction / เพิ่มการตอบสนอง**
   - ผู้ใช้เลือก Emoji จาก Emoji Picker (รองรับ Unicode Emoji Standard)
   - ระบบ Toggle Reaction: ถ้ามี Emoji เดิมอยู่แล้ว → ลบออก, ถ้าไม่มี → เพิ่ม
   - แต่ละผู้ใช้สามารถ React ได้หลาย Emoji ต่อ 1 ข้อความ (จำกัด 20 Emoji/ข้อความ/ผู้ใช้)
   - สร้าง/ลบ MessageReaction Record (messageId, userId, emoji, createdAt)

2. **Reaction Broadcast / การกระจาย Reaction**
   - ส่ง Reaction Event ไปยังสมาชิกทุกคนใน Conversation ผ่าน WebSocket
   - แสดง Reaction Summary: แต่ละ Emoji + จำนวนคน (เช่น 👍 3, ❤️ 2, 😂 1)
   - กดดู Reaction Detail → แสดงรายชื่อผู้ที่ React แต่ละ Emoji
   - แจ้งเตือนเจ้าของข้อความเมื่อมีคน React

3. **Reply in Thread / ตอบในเธรด**
   - ผู้ใช้เลือก "Reply" บนข้อความ → เปิด Thread View
   - สร้าง Reply Message โดยกำหนด `parentMessageId` = ID ของข้อความต้นทาง
   - Reply เก็บใน Thread เดียวกับข้อความต้นทาง ไม่แสดงใน Main Chat
   - Thread แรกสร้างเมื่อมี Reply แรก (Lazy Creation)

4. **Thread View / มุมมองเธรด**
   - แสดงข้อความต้นทางด้านบน + รายการ Replies ตามลำดับเวลา
   - โหลด Replies แบบ Paginated (ครั้งละ 30 ข้อความ)
   - รองรับทุก Message Type ใน Thread (text, image, video, file)
   - แสดง Reply Count และ Preview (ข้อความ Reply ล่าสุด) ใน Main Chat

5. **Thread Notification / การแจ้งเตือนเธรด**
   - แจ้งเตือนเจ้าของข้อความต้นทาง (Original Author) ทุกครั้งที่มี Reply ใหม่
   - แจ้งเตือนผู้ที่เคย Reply ใน Thread เดียวกัน (Thread Followers)
   - ผู้ใช้สามารถ Follow/Unfollow Thread ได้
   - Mute Thread: ปิดการแจ้งเตือนเฉพาะ Thread นั้น
   - Notification Dedup: รวม Reply หลายอันภายใน 5 นาทีเป็นการแจ้งเตือนเดียว

6. **Thread Summary in Main Chat / สรุปเธรดใน Main Chat**
   - แสดง Badge จำนวน Replies บนข้อความต้นทาง (เช่น "12 replies")
   - แสดง Avatar ของผู้ที่เคย Reply (สูงสุด 3 คน)
   - แสดง Preview ของ Reply ล่าสุด
   - Highlight Thread ที่มี Unread Replies

---

### 8. Presence / Online Status Flow / Flow สถานะออนไลน์

```
┌─────────────────┐
│  User Opens     │
│  App            │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Status     │
│  → "online"     │
│  (Redis TTL)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Broadcast      │
│  Online Status  │
│  to Contacts    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Heartbeat      │
│  Loop (30s)     │
│  Refresh TTL    │
└────────┬────────┘
         │
    ┌────┴─────────┐
    │              │
    ▼              ▼
┌────────┐   ┌──────────┐
│Active  │   │Idle      │
│Using   │   │No Input  │
│App     │   │> 5 min   │
└────┬───┘   └────┬─────┘
     │            │
     │            ▼
     │       ┌──────────┐
     │       │Set Status│
     │       │→ "away"  │
     │       └────┬─────┘
     │            │
     │            ▼
     │       ┌──────────┐
     │       │Broadcast │
     │       │Away      │
     │       │Status    │
     │       └──────────┘
     │
     ▼
┌─────────────────┐
│  User Closes    │
│  App / Loses    │
│  Connection     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Heartbeat      │
│  Timeout (90s)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Status     │
│  → "offline"    │
│  Save Last Seen │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Broadcast      │
│  Offline +      │
│  Last Seen      │
│  to Contacts    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Status Types / ประเภทสถานะ**
   - **Online (🟢):** ผู้ใช้กำลังใช้งานแอปอยู่
   - **Away (🟡):** ผู้ใช้เปิดแอปแต่ไม่มี Activity มากกว่า 5 นาที
   - **Offline (⚫):** ผู้ใช้ปิดแอปหรือ Disconnect
   - **Do Not Disturb (🔴):** ผู้ใช้ตั้งค่าเองว่าไม่ต้องการถูกรบกวน (ไม่มีการแจ้งเตือน)
   - **Custom Status:** ผู้ใช้กำหนดข้อความสถานะเอง (เช่น "In a meeting 📅", หมดอายุตามเวลาที่กำหนด)

2. **Heartbeat Mechanism / กลไก Heartbeat**
   - Client ส่ง Heartbeat ทุก 30 วินาที
   - Server อัปเดต Redis Key: `presence:{userId}` ด้วย TTL 90 วินาที
   - ถ้า Key หมดอายุ (ไม่ได้รับ Heartbeat) → ถือว่า Offline
   - Heartbeat Payload รวม: userId, deviceId, platform, activeConversationId

3. **Last Seen / เข้าใช้งานล่าสุด**
   - บันทึก Last Seen Timestamp เมื่อผู้ใช้เปลี่ยนเป็น Offline
   - แสดงเป็น "เห็นล่าสุดเมื่อ 5 นาทีที่แล้ว" / "Last seen 5 minutes ago"
   - อัปเดต Last Seen แบบ Lazy (ไม่อัปเดตทุก Heartbeat แต่อัปเดตเมื่อ Disconnect)
   - เก็บใน Database สำหรับ Persistent Storage + Redis สำหรับ Real-time Query

4. **Broadcast Strategy / กลยุทธ์การกระจายสถานะ**
   - กระจายสถานะไปยัง "Contacts" เท่านั้น (ไม่กระจายไปทุกคนในระบบ)
   - Contacts = ผู้ใช้ที่มี Conversation ด้วยกันภายใน 30 วันล่าสุด
   - ใช้ Batch Broadcast: รวม Status Changes หลายรายการแล้วส่งพร้อมกัน (ทุก 5 วินาที)
   - สำหรับ Contact List ขนาดใหญ่ → ใช้ Pub/Sub Pattern แทน Direct Push

5. **Privacy Settings / การตั้งค่าความเป็นส่วนตัว**
   - **Show Online Status:** เปิด/ปิดการแสดงสถานะออนไลน์
   - **Show Last Seen:** เปิด/ปิดการแสดงเวลาเข้าใช้งานล่าสุด
   - **Allow List / Block List:** กำหนดว่าใครเห็นสถานะได้บ้าง
   - หลักการ: ถ้าผู้ใช้ซ่อน Last Seen ของตัวเอง → จะไม่เห็น Last Seen ของคนอื่นด้วย

6. **Multi-device Presence / สถานะบนหลายอุปกรณ์**
   - ติดตาม Presence ของแต่ละอุปกรณ์แยกกัน
   - สถานะรวม: ถ้าอุปกรณ์ใดอุปกรณ์หนึ่ง Online → แสดง Online
   - ถ้าทุกอุปกรณ์ Away → แสดง Away
   - ถ้าทุกอุปกรณ์ Offline → แสดง Offline + Last Seen จากอุปกรณ์ที่ Offline ล่าสุด

---

### 9. Message Moderation Flow / Flow การตรวจสอบข้อความ

```
┌─────────────────┐
│  Message Sent   │
│  by User        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auto-detect    │
│  Spam / Abuse   │
│  (ML Model +   │
│   Keyword List) │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌────────┐
│Clean │  │Flagged │
└──┬───┘  └──┬─────┘
   │         │
   │         ▼
   │    ┌─────────────────┐
   │    │  Calculate      │
   │    │  Risk Score     │
   │    │  (0-100)        │
   │    └────────┬────────┘
   │             │
   │        ┌────┴────┐
   │        │         │
   │        ▼         ▼
   │    ┌──────┐  ┌──────┐
   │    │Low   │  │High  │
   │    │(< 60)│  │(≥ 60)│
   │    └──┬───┘  └──┬───┘
   │       │         │
   │       │         ▼
   │       │    ┌─────────────────┐
   │       │    │  Auto-action    │
   │       │    │  (Block/Hide    │
   │       │    │   Message)      │
   │       │    └────────┬────────┘
   │       │             │
   │       ▼             │
   │    ┌─────────────────┐
   │    │  Add to Review  │
   │    │  Queue          │
   │    └────────┬────────┘
   │             │
   │             ▼
   │    ┌─────────────────┐
   │    │  Moderator      │
   │    │  Reviews        │
   │    │  Message        │
   │    └────────┬────────┘
   │             │
   │        ┌────┼────────┐
   │        │    │        │
   │        ▼    ▼        ▼
   │    ┌─────┐┌─────┐┌─────┐
   │    │Warn ││Delete││Ban  │
   │    │User ││Msg   ││User │
   │    └──┬──┘└──┬──┘└──┬──┘
   │       │      │      │
   │       ◄──────┴──────┘
   │       │
   ▼       ▼
┌─────────────────┐
│  Deliver /      │
│  Update         │
│  Message        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Log            │
│  Moderation     │
│  Action         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Report Message / การรายงานข้อความ**
   - ผู้ใช้กด "Report" บนข้อความ → เลือกเหตุผล (Spam, Harassment, Hate Speech, Violence, Sexual Content, Scam, Other)
   - แนบรายละเอียดเพิ่มเติม (optional)
   - สร้าง Report Record (messageId, reporterId, reason, description, status: `pending`)
   - ไม่แจ้งผู้ถูกรายงาน (ป้องกัน Retaliation)

2. **Auto-detection / การตรวจจับอัตโนมัติ**
   - **Keyword Filtering:** ตรวจจับคำต้องห้ามจาก Blocklist (รองรับ Regex, Levenshtein Distance)
   - **ML-based Detection:** ใช้ NLP Model วิเคราะห์ Sentiment และ Toxicity Score
   - **Spam Detection:** ตรวจจับข้อความซ้ำ, Links ที่น่าสงสัย, Pattern ที่คล้าย Bot
   - **Image/Video Moderation:** ใช้ Vision AI ตรวจจับ NSFW Content, Violence
   - **Rate Limiting:** จำกัดจำนวนข้อความต่อนาที ป้องกัน Spam Flooding

3. **Risk Scoring / การให้คะแนนความเสี่ยง**
   - คำนวณ Risk Score (0-100) จากหลายปัจจัย
   - ปัจจัย: Keyword Match, ML Score, User History, Account Age, Report History
   - **Low Risk (< 30):** ปล่อยผ่าน ไม่ต้องดำเนินการ
   - **Medium Risk (30-59):** เข้า Review Queue สำหรับ Moderator ตรวจสอบ
   - **High Risk (≥ 60):** Auto-action ทันที (ซ่อนข้อความ + เข้า Review Queue)

4. **Moderator Review / การตรวจสอบโดย Moderator**
   - Moderator เปิด Review Queue → เห็นข้อความที่ถูก Flag พร้อม Context (ข้อความก่อนหน้า-หลัง)
   - แสดง Risk Score, Reason, Reporter Info, User History
   - การดำเนินการ:
     - **Approve:** ข้อความไม่มีปัญหา → ปล่อยผ่าน
     - **Delete:** ลบข้อความ → แจ้งผู้ส่ง
     - **Warn:** ส่งคำเตือนถึงผู้ส่ง (Warning Count +1)
     - **Mute:** ห้ามผู้ส่งส่งข้อความชั่วคราว (1h, 24h, 7d)
     - **Ban:** แบนผู้ใช้ถาวร

5. **Escalation Policy / นโยบายการ Escalate**
   - Warning Count ≥ 3 ภายใน 30 วัน → Auto Mute 24h
   - Warning Count ≥ 5 ภายใน 30 วัน → Auto Mute 7d + Escalate to Senior Moderator
   - Warning Count ≥ 10 ภายใน 90 วัน → Auto Ban + Human Review Required for Unban
   - Appeal Process: ผู้ถูกแบนสามารถ Appeal ได้ภายใน 30 วัน

6. **Audit Log / บันทึกการตรวจสอบ**
   - บันทึกทุก Moderation Action (moderatorId, action, reason, messageId, timestamp)
   - เก็บ Original Message Content ก่อนลบ (สำหรับ Audit / Appeal)
   - รายงาน Moderation Metrics: จำนวน Reports, Actions, Response Time, False Positive Rate
   - Moderator Performance Tracking: ความเร็ว, ความแม่นยำ, Consistency

---

### 10. Channel / Broadcast Flow / Flow ช่องและการแพร่กระจายข้อความ

```
┌─────────────────┐
│  Admin Creates  │
│  Channel        │
│  (Public /      │
│   Private)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Channel    │
│  Info (Name,    │
│  Description,   │
│  Avatar, Rules) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Configure      │
│  Permissions    │
│  (Who can Post, │
│   Comment)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Users          │
│  Subscribe      │
│  to Channel     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌────────┐
│Public│  │Private │
│(Open)│  │(Invite │
└──┬───┘  │ Only)  │
   │      └──┬─────┘
   │         │
   │         ▼
   │    ┌─────────────────┐
   │    │  Admin Approves │
   │    │  Join Request   │
   │    └──┬──────────────┘
   │       │
   ◄───────┘
   │
   ▼
┌─────────────────┐
│  Admin Posts     │
│  Broadcast      │
│  Message        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Fan-out to     │
│  All            │
│  Subscribers    │
│  (Async Queue)  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌────────┐
│Online│  │Offline │
│(WS)  │  │(Push)  │
└──┬───┘  └──┬─────┘
   │         │
   ◄─────────┘
   │
   ▼
┌─────────────────┐
│  Subscribers    │
│  Read / React / │
│  Comment        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Track          │
│  Analytics      │
│  (Views, Reach, │
│   Engagement)   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Channel / สร้าง Channel**
   - กำหนด Channel Name (unique ภายในระบบ), Avatar, Description, Category
   - ประเภท Channel:
     - **Public:** ทุกคนสามารถค้นหาและ Subscribe ได้
     - **Private:** เฉพาะผู้ที่ได้รับเชิญหรือ Admin อนุมัติ
   - กำหนด Channel Rules (กฎของ Channel ที่ผู้ Subscribe ต้องเห็น)
   - สร้าง Conversation Record (type: `channel`, visibility: `public`/`private`)

2. **Subscription Management / การจัดการผู้ติดตาม**
   - **Public Channel:** ผู้ใช้กด Subscribe → เข้าร่วมทันที
   - **Private Channel:** ผู้ใช้ส่ง Request → Admin อนุมัติ/ปฏิเสธ
   - **Invite Link:** สร้าง Link สำหรับเชิญ (กำหนดอายุ, จำนวนครั้งที่ใช้ได้)
   - Unsubscribe: ผู้ใช้สามารถยกเลิกการติดตามเมื่อไรก็ได้
   - ไม่จำกัดจำนวน Subscribers (รองรับ 1M+)

3. **Broadcast Message / การส่งข้อความแพร่กระจาย**
   - เฉพาะ Admin/Publisher ที่สามารถโพสต์ใน Channel ได้
   - รองรับ Rich Content: Text, Image, Video, Document, Poll, Embedded Link Preview
   - Schedule Post: ตั้งเวลาโพสต์ล่วงหน้า
   - Pin Post: ปักหมุดข้อความสำคัญ (สูงสุด 5 ข้อความ)
   - Silent Post: โพสต์แบบไม่แจ้งเตือน Subscribers

4. **Fan-out Strategy / กลยุทธ์การกระจาย**
   - ใช้ **Read-fanout (Pull Model)** สำหรับ Channel ขนาดใหญ่ (>10K subscribers)
   - ข้อความเก็บไว้ที่ Channel → Subscribers ดึงเมื่อเปิดดู
   - ส่ง Lightweight Notification (ไม่แนบ Content เต็ม) ผ่าน WebSocket/Push
   - ใช้ CDN สำหรับ Cache ข้อความที่ถูกเข้าถึงบ่อย

5. **Comments / Discussion / ความคิดเห็น**
   - Subscribers สามารถ Comment บน Broadcast Message (ถ้า Admin เปิดสิทธิ์)
   - Comment เก็บเป็น Thread (เหมือน Reply Thread ใน Flow #7)
   - Admin สามารถปิด Comment บนข้อความเฉพาะหรือทั้ง Channel
   - Comment Moderation ใช้กระบวนการเดียวกับ Message Moderation (Flow #9)

6. **Channel Analytics / การวิเคราะห์ Channel**
   - **Reach:** จำนวน Subscribers ที่ได้รับข้อความ
   - **Views:** จำนวนครั้งที่ข้อความถูกเปิดอ่าน (Unique + Total)
   - **Engagement Rate:** สัดส่วน Views/Reactions/Comments ต่อ Reach
   - **Subscriber Growth:** กราฟแสดงจำนวน Subscribers ตามเวลา (Daily/Weekly/Monthly)
   - **Top Posts:** ข้อความที่มี Engagement สูงสุด
   - **Active Hours:** ช่วงเวลาที่ Subscribers Active มากที่สุด (แนะนำเวลาโพสต์)
   - รายงานสรุปส่ง Admin ทุกสัปดาห์ (Weekly Digest)

---

## 📝 Notes / หมายเหตุ

### Best Practices / แนวทางปฏิบัติที่ดี

- **Message Ordering:** ใช้ Timestamp + Sequence Number ร่วมกันเพื่อรับประกันลำดับข้อความที่ถูกต้อง แม้ในกรณี Clock Skew ระหว่าง Server
- **Idempotency:** ทุก Message ต้องมี Client-generated ID (UUID) เพื่อป้องกัน Duplicate เมื่อ Retry
- **Optimistic UI:** แสดงข้อความทันทีที่ผู้ส่งกด Send (ก่อน Server ยืนยัน) แล้วอัปเดตสถานะภายหลัง
- **Pagination Strategy:** ใช้ Cursor-based Pagination (ไม่ใช่ Offset-based) เพื่อป้องกัน Data Drift เมื่อมีข้อความใหม่เข้ามา
- **Graceful Degradation:** เมื่อ WebSocket ขาดการเชื่อมต่อ → Fallback เป็น HTTP Polling → Push Notification เพื่อรับประกันว่าข้อความไปถึง
- **Content Sanitization:** ป้องกัน XSS, Injection ในทุก Message Content ก่อน Render ที่ Client
- **Rate Limiting:** จำกัดจำนวนข้อความต่อผู้ใช้ต่อนาที (เช่น 30 msg/min สำหรับ Direct, 10 msg/min สำหรับ Group ใหญ่)
- **Soft Delete:** ข้อความที่ถูกลบไม่ควรลบจริงจาก Database — แค่ Mark เป็น `deleted` เพื่อ Audit Trail

### Scalability / ความสามารถในการขยายระบบ

- **Database Sharding:** แบ่ง Message Table ตาม conversationId (Consistent Hashing) เพื่อกระจาย Load
- **Write-ahead Log (WAL):** ใช้ Kafka/Redis Streams เป็น WAL สำหรับ Message Ordering ก่อนเขียนลง Database
- **Read-fanout vs Write-fanout:** กลุ่มเล็ก (<100 สมาชิก) ใช้ Write-fanout, กลุ่มใหญ่/Channel ใช้ Read-fanout
- **Connection Management:** ใช้ Redis Cluster สำหรับ Track WebSocket Connections ข้าม Servers
- **Horizontal Scaling:** WebSocket Servers, API Servers, Background Workers สามารถ Scale แยกกันได้
- **Message Archival:** ย้ายข้อความเก่า (>1 ปี) ไปยัง Cold Storage (S3/Glacier) เพื่อลดขนาด Hot Database
- **CDN Caching:** Cache Media Content, Channel Broadcast Messages ที่ CDN เพื่อลด Origin Load
- **Estimated Capacity:** ออกแบบให้รองรับ 100K+ concurrent connections, 10K+ messages/second, 1M+ total users

### Security / ความปลอดภัย

- **End-to-End Encryption (E2EE):** ใช้ Signal Protocol (X3DH + Double Ratchet) สำหรับ Direct Messages
- **Transport Encryption:** ใช้ TLS 1.3 สำหรับทุก Connection (WebSocket wss://, HTTPS)
- **Authentication:** ตรวจสอบ JWT Token ทุกครั้งที่เชื่อมต่อ WebSocket และทุก API Request
- **Authorization:** ตรวจสอบสิทธิ์การเข้าถึง Conversation ทุกครั้ง (ป้องกัน IDOR)
- **Media Security:** Signed URLs สำหรับเข้าถึง Media Files (หมดอายุ 1 ชั่วโมง), Virus Scan ก่อนให้เข้าถึง
- **Input Validation:** Validate ทุก Input ที่ Server-side (ขนาดข้อความ, ประเภทไฟล์, Permission)
- **Rate Limiting & Abuse Prevention:** จำกัด Connection Rate, Message Rate, Upload Rate ต่อผู้ใช้
- **Audit Trail:** บันทึก Log ทุกการดำเนินการสำคัญ (Login, Message Send, Moderation Action, Setting Change)
- **Privacy Compliance (PDPA/GDPR):** รองรับ Data Export, Data Deletion Request, Consent Management

### Data Retention / การเก็บรักษาข้อมูล

- **Message Retention:** เก็บข้อความถาวร (Default) หรือตั้ง Auto-delete ตาม Policy (24h, 7d, 30d, 1y)
- **Media Retention:** เก็บ Media Files ตาม Plan (Free: 1 ปี, Premium: ถาวร) หลังหมดอายุย้ายไป Archive
- **Deleted Messages:** เก็บ Soft-deleted Messages ไว้ 90 วัน สำหรับ Compliance/Legal Hold จากนั้น Hard Delete
- **Moderation Logs:** เก็บถาวร (Permanent) สำหรับ Audit
- **Presence Data:** เก็บเฉพาะ Last Seen (ไม่เก็บ Historical Presence)
- **Search Index:** ข้อความที่ถูกลบจะถูกลบออกจาก Search Index ภายใน 24 ชั่วโมง
- **Backup Strategy:** Daily Incremental Backup + Weekly Full Backup, Geo-redundant Storage

### Integration Points / จุดเชื่อมต่อกับระบบอื่น

| ระบบที่เชื่อมต่อ | ลักษณะการเชื่อมต่อ | รายละเอียด |
| --- | --- | --- |
| IAM / Auth System | JWT Verification, User Profile | ตรวจสอบตัวตน, ดึงข้อมูลผู้ใช้, สิทธิ์การเข้าถึง |
| Notification System | Event-driven (Kafka/RabbitMQ) | ส่ง Push Notification สำหรับ Offline Users |
| Storage Service (S3/MinIO) | REST API / Pre-signed URL | จัดเก็บ Media Files (Image, Video, Document) |
| CDN (CloudFront/CloudFlare) | HTTP | กระจาย Media Content, Cache Broadcast Messages |
| Elasticsearch | REST API / CDC | Full-text Search สำหรับ Message Search |
| Redis Cluster | TCP | Presence Tracking, Pub/Sub, Session Cache, Rate Limiting |
| CRM System | Event-driven | ส่งข้อความอัตโนมัติจากระบบ CRM, Customer Support Chat |
| Payment System | Event-driven | แจ้งสถานะธุรกรรมผ่าน Chat, Payment Receipt |
| Analytics System | Event Streaming (Kafka) | ส่ง Usage Metrics, Engagement Data สำหรับ Dashboard |
| Moderation / AI Service | REST API / gRPC | Content Analysis, Toxicity Detection, Spam Filtering |

### Error Handling Strategy / กลยุทธ์การจัดการข้อผิดพลาด

- **Message Send Failure:** Retry ฝั่ง Client ด้วย Exponential Backoff (1s → 2s → 4s, Max 3 ครั้ง) แสดง "ส่งไม่สำเร็จ กดเพื่อลองใหม่"
- **WebSocket Disconnect:** Auto-reconnect ด้วย Exponential Backoff (1s → 2s → 4s → 8s → Max 30s) + Jitter
- **Media Upload Failure:** Resumable Upload → Retry จากจุดที่ค้าง ไม่ต้องเริ่มใหม่
- **Push Notification Failure:** Retry 3 ครั้งกับ Provider → ถ้ายังไม่สำเร็จ → เก็บไว้ส่งเมื่อ User Online
- **Search Index Lag:** ถ้าข้อความใหม่ยังไม่ถูก Index → Fallback ค้นหาจาก Primary DB (ช้ากว่าแต่ครบถ้วน)
- **Circuit Breaker:** ถ้า External Service (Push/Storage/Search) Error > 50% ภายใน 1 นาที → Open Circuit → Fallback
- **Dead Letter Queue (DLQ):** ข้อความที่ Retry หมดจะเข้า DLQ สำหรับ Manual Investigation

### Monitoring Metrics / เมตริกสำหรับตรวจสอบ

| Metric | คำอธิบาย | Alert Threshold |
| --- | --- | --- |
| Message Delivery Latency (p99) | เวลาตั้งแต่ Send ถึง Delivered | > 500ms |
| WebSocket Connection Count | จำนวน Active WebSocket Connections | > 80% of Max Capacity |
| Message Throughput | จำนวนข้อความต่อวินาที | < 1K msg/s (ต่ำผิดปกติ) |
| Undelivered Message Queue | จำนวนข้อความที่ยังส่งไม่สำเร็จ | > 10,000 |
| Media Upload Success Rate | อัตราการอัปโหลดสำเร็จ | < 95% |
| Search Latency (p99) | เวลาที่ใช้ค้นหาข้อความ | > 500ms |
| WebSocket Reconnect Rate | อัตราการเชื่อมต่อใหม่ต่อนาที | > 5% of total connections |
| Moderation Queue Depth | จำนวน Messages รอ Review | > 500 |
| E2EE Key Exchange Failure | อัตราการสร้าง Session ไม่สำเร็จ | > 1% |
| Presence Update Latency | เวลาที่ใช้อัปเดต Online Status | > 3s |

---

**Last Updated:** February 24, 2026
