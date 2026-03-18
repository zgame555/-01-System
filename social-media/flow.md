# Social Media Platform Flow / Flow ระบบโซเชียลมีเดีย

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ Social Media Platform ครอบคลุมกระบวนการสำคัญต่างๆ ตั้งแต่ User Profile, การสร้างโพสต์, News Feed, การกด Like / Reaction, ระบบ Comment, การ Follow / Friend, Story, การ Share / Repost, Hashtag / Trending, Content Moderation และระบบ Notification

---

## 🔄 Core Flows / Flow หลัก

### 1. User Profile Flow / Flow โปรไฟล์ผู้ใช้

```
┌─────────────────┐
│  User Signs Up  │
│  / Logs In      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Profile  │
│  Existence      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│New   │  │Exists│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Load Existing Profile
   │
   ▼
┌─────────────────┐
│  Create Profile │
│  - Username     │
│  - Display Name │
│  - Avatar       │
│  - Bio          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Username       │
│  (Unique Check) │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Avail │  │Taken │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Suggest Alternatives
   │
   ▼
┌─────────────────┐
│  Upload Avatar  │
│  & Cover Image  │
│  (Resize/Crop/  │
│   CDN Upload)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Privacy    │
│  Settings       │
│  - Public       │
│  - Private      │
│  - Friends Only │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Save Profile   │
│  to Database    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Index Profile  │
│  for Search     │
│  (Elasticsearch)│
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Check Profile Existence / ตรวจสอบโปรไฟล์**
   - เมื่อผู้ใช้ลงทะเบียนหรือเข้าสู่ระบบ ตรวจสอบว่ามีโปรไฟล์แล้วหรือยัง
   - ถ้ามีแล้ว ให้โหลดโปรไฟล์เดิม
   - ถ้ายังไม่มี ให้นำไปสร้างโปรไฟล์ใหม่

2. **Create Profile / สร้างโปรไฟล์**
   - กรอก Username (ต้องไม่ซ้ำ), Display Name, Bio
   - Username ผ่าน Regex Validation (a-z, 0-9, underscore, 3-30 ตัวอักษร)
   - ถ้า Username ถูกใช้แล้ว แนะนำ Alternatives (เช่น เพิ่มตัวเลข)

3. **Upload Avatar & Cover Image / อัปโหลดรูปโปรไฟล์และปก**
   - รองรับ JPEG, PNG, WebP (ไม่เกิน 5MB สำหรับ Avatar, 10MB สำหรับ Cover)
   - Resize เป็นหลายขนาด: thumbnail (150x150), medium (400x400), original
   - อัปโหลดขึ้น CDN (S3 + CloudFront)
   - ลบรูปเก่าออกจาก Storage

4. **Set Privacy Settings / ตั้งค่าความเป็นส่วนตัว**
   - Public: ใครก็เห็นโพสต์และโปรไฟล์
   - Private: ต้องขอ Follow ก่อนถึงจะเห็นโพสต์
   - Friends Only: เฉพาะเพื่อนที่ Follow กันเท่านั้น

5. **Index Profile for Search / สร้างดัชนีสำหรับค้นหา**
   - เก็บ Username, Display Name, Bio ลง Elasticsearch
   - รองรับ Fuzzy Search และ Autocomplete
   - อัปเดต Index เมื่อแก้ไขโปรไฟล์

6. **Profile View / การดูโปรไฟล์**
   - ตรวจสอบ Privacy Settings ก่อนแสดงข้อมูล
   - นับจำนวน Profile Views (ไม่นับตัวเอง, ไม่นับซ้ำภายใน 24 ชม.)
   - แสดง Follower Count, Following Count, Post Count
   - แสดง Mutual Friends ถ้ามี

---

### 2. Post Creation Flow / Flow การสร้างโพสต์

```
┌─────────────────┐
│  User Taps      │
│  "Create Post"  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Post    │
│  Type           │
│  - Text Only    │
│  - Photo        │
│  - Video        │
│  - Poll         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Compose        │
│  Content        │
│  - Write Text   │
│  - Attach Media │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Media Upload   │
│  (if any)       │
│  - Compress     │
│  - Generate     │
│    Thumbnails   │
│  - Upload CDN   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Parse Content  │
│  - #Hashtags    │
│  - @Mentions    │
│  - URLs         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Tag Friends    │
│  (Optional)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add Location   │
│  (Optional)     │
│  - GPS / Search │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Visibility │
│  - Public       │
│  - Friends Only │
│  - Only Me      │
│  - Custom List  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Content        │
│  Pre-Check      │
│  - Spam Filter  │
│  - NSFW Detect  │
│  - Rate Limit   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Reject│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Notify User + Hold for Review
   │
   ▼
┌─────────────────┐
│  Save Post      │
│  to Database    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Fanout to      │
│  Followers'     │
│  Feeds          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send           │
│  Notifications  │
│  (@Mentions,    │
│   Tagged Users) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update         │
│  Hashtag Index  │
│  & Analytics    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Select Post Type / เลือกประเภทโพสต์**
   - Text Only: ข้อความอย่างเดียว (สูงสุด 5,000 ตัวอักษร)
   - Photo: ภาพสูงสุด 10 รูป (JPEG, PNG, WebP, ไม่เกิน 10MB/รูป)
   - Video: วิดีโอ 1 คลิป (MP4, MOV, ไม่เกิน 100MB, ไม่เกิน 10 นาที)
   - Poll: โพลล์ 2-4 ตัวเลือก พร้อมกำหนดเวลาหมดอายุ

2. **Compose Content / เขียนเนื้อหา**
   - รองรับ Rich Text (Bold, Italic ผ่าน Markdown-like syntax)
   - แนบรูปหรือวิดีโอได้
   - พรีวิว Link Embedding (Open Graph)

3. **Media Upload / อัปโหลดสื่อ**
   - Compress ภาพ: ลดขนาดเป็น 80% quality, strip EXIF data
   - Generate Thumbnails: small (200px), medium (600px), large (1200px)
   - Video Transcoding: แปลงเป็น HLS สำหรับ Adaptive Bitrate Streaming
   - อัปโหลดขึ้น S3 + CDN แบบ Async (ใช้ Background Job)

4. **Parse Content / วิเคราะห์เนื้อหา**
   - ดึง #Hashtags ออกมาเก็บใน hashtag_posts table
   - ดึง @Mentions ออกมาเพื่อส่ง Notification
   - ตรวจจับ URLs เพื่อสร้าง Link Preview (fetch Open Graph metadata)

5. **Tag Friends / แท็กเพื่อน**
   - เลือกจากรายชื่อเพื่อน (Friends/Followers)
   - ผู้ถูกแท็กสามารถลบแท็กออกจากโพสต์ได้
   - ส่ง Notification ไปยังผู้ถูกแท็ก

6. **Add Location / เพิ่มสถานที่**
   - ดึงจาก GPS ปัจจุบัน หรือค้นหา Places API
   - เก็บ lat/lng พร้อมชื่อสถานที่
   - ใช้สำหรับ Location-based Feed และ Explore

7. **Set Visibility / ตั้งค่าการมองเห็น**
   - Public: ทุกคนเห็น, ปรากฏใน Explore
   - Friends Only: เฉพาะ Mutual Followers
   - Only Me: ร่างเก็บไว้ส่วนตัว
   - Custom List: เลือกกลุ่มคนที่จะเห็น

8. **Content Pre-Check / ตรวจสอบเนื้อหาก่อนเผยแพร่**
   - Spam Filter: ตรวจ link ต้องสงสัย, ข้อความซ้ำ, keyword blacklist
   - NSFW Detection: ใช้ AI/ML model ตรวจภาพ/วิดีโอ
   - Rate Limit: จำกัดไม่เกิน 10 โพสต์/ชม.

9. **Fanout to Followers' Feeds / กระจายไปยัง Feed ผู้ติดตาม**
   - ใช้ Fanout-on-Write สำหรับผู้ใช้ทั่วไป (เขียนลง Feed Cache ทุก Follower)
   - ใช้ Fanout-on-Read สำหรับ Celebrity/Influencer (Followers > 100K)
   - ส่ง Event ผ่าน Message Queue (Kafka/RabbitMQ)

10. **Send Notifications / ส่งการแจ้งเตือน**
    - แจ้งเตือนผู้ถูก @Mention และผู้ถูก Tag
    - ส่ง Push Notification + In-App Notification
    - Batch notifications เพื่อลด spam (ไม่เกิน 1 ครั้ง/นาที ต่อ user)

---

### 3. News Feed / Timeline Flow / Flow ฟีดข่าวสาร

```
┌─────────────────┐
│  User Opens     │
│  App / Feed     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Feed     │
│  Cache          │
│  (Redis)        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Hit   │  │Miss  │
└──┬───┘  └──┬───┘
   │         │
   │         ▼
   │    ┌─────────────────┐
   │    │  Fetch Posts     │
   │    │  from Following  │
   │    │  + Own Posts      │
   │    └────────┬────────┘
   │             │
   │             ▼
   │    ┌─────────────────┐
   │    │  Merge Celebrity │
   │    │  Posts           │
   │    │  (Fanout-on-Read)│
   │    └────────┬────────┘
   │             │
   │             ▼
   │    ┌─────────────────┐
   │    │  Ranking         │
   │    │  Algorithm        │
   │    │  - Affinity Score │
   │    │  - Content Type   │
   │    │  - Recency        │
   │    │  - Engagement     │
   │    └────────┬────────┘
   │             │
   │             ▼
   │    ┌─────────────────┐
   │    │  Filter          │
   │    │  - Blocked Users  │
   │    │  - Muted Users    │
   │    │  - Hidden Posts   │
   │    │  - Already Seen   │
   │    └────────┬────────┘
   │             │
   │             ▼
   │    ┌─────────────────┐
   │    │  Inject Ads /    │
   │    │  Suggested Posts  │
   │    └────────┬────────┘
   │             │
   │             ▼
   │    ┌─────────────────┐
   │    │  Store in Cache  │
   │    │  (Redis, TTL=5m) │
   │    └────────┬────────┘
   │             │
   ├─────────────┘
   │
   ▼
┌─────────────────┐
│  Return Feed    │
│  Page 1         │
│  (20 posts)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Track          │
│  Impressions    │
│  (Analytics)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Infinite       │
│  Scroll /       │
│  Pagination     │
│  (Cursor-based) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Pull-to-       │
│  Refresh        │
│  (Invalidate    │
│   Cache + Fetch │
│   New Posts)    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Check Feed Cache / ตรวจสอบ Cache ของ Feed**
   - ตรวจ Redis ว่ามี Feed ที่ Cache ไว้หรือไม่
   - Cache Key: `feed:{userId}:{page}`
   - ถ้า Hit ให้ส่ง Feed กลับทันที (latency < 50ms)
   - ถ้า Miss ให้ Fetch ข้อมูลใหม่จาก Database

2. **Fetch Posts from Following / ดึงโพสต์จากคนที่ติดตาม**
   - Query โพสต์จาก users ที่ follow อยู่ (ย้อนหลังไม่เกิน 7 วัน)
   - ใช้ Materialized Feed Table สำหรับ Fanout-on-Write users
   - Limit 500 Candidate Posts เพื่อนำไป Rank

3. **Merge Celebrity Posts / รวมโพสต์ Celebrity**
   - ดึงโพสต์ Celebrity จาก Celebrity Posts Table (Fanout-on-Read)
   - Merge เข้ากับ Candidate Posts
   - ป้องกัน Feed ถูกครอบงำโดย Celebrity คนเดียว (max 3 posts/celebrity)

4. **Ranking Algorithm / อัลกอริทึมจัดอันดับ**
   - **Affinity Score (40%):** ความถี่ที่ interact กับ author (like, comment, view profile)
   - **Content Type Score (20%):** Photo/Video ได้คะแนนสูงกว่า Text-only
   - **Recency Score (25%):** โพสต์ใหม่กว่าได้คะแนนสูงกว่า (exponential decay)
   - **Engagement Score (15%):** โพสต์ที่มี like/comment เยอะได้คะแนนสูงกว่า
   - สูตร: `FinalScore = (Affinity × 0.4) + (ContentType × 0.2) + (Recency × 0.25) + (Engagement × 0.15)`

5. **Filter / กรองเนื้อหา**
   - กรอง Blocked Users, Muted Users, Hidden Posts ออก
   - กรองโพสต์ที่เคยเห็นแล้ว (Seen Posts Bloom Filter)
   - กรองโพสต์ที่ถูก Report จำนวนมาก (pending review)

6. **Inject Ads / Suggested Posts / แทรกโฆษณาและโพสต์แนะนำ**
   - แทรก Sponsored Post ทุก 5-7 โพสต์
   - แทรก Suggested Post จาก Explore (ตาม interest)
   - ไม่แทรกถ้าผู้ใช้เป็น Premium subscriber

7. **Pagination / การแบ่งหน้า**
   - ใช้ Cursor-based Pagination (ไม่ใช่ Offset) เพื่อรองรับ real-time insert
   - Cursor = `{postId}_{score}` encrypted
   - 20 โพสต์ต่อหน้า
   - Infinite Scroll trigger เมื่อเลื่อนเหลือ 3 โพสต์สุดท้าย

8. **Pull-to-Refresh / ดึงเพื่อรีเฟรช**
   - Invalidate Feed Cache ของ user
   - Fetch โพสต์ใหม่ที่มีหลังจาก lastSeenPostId
   - แสดง "X new posts" badge ก่อนรีเฟรช
   - Debounce ไม่เกิน 1 ครั้ง/30 วินาที

---

### 4. Like / Reaction Flow / Flow การกดไลค์ / Reaction

```
┌─────────────────┐
│  User Taps      │
│  Like / React   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check          │
│  Existing       │
│  Reaction       │
└────────┬────────┘
         │
    ┌────┴────────┐
    │             │
    ▼             ▼
┌──────┐     ┌────────┐
│None  │     │Already │
│      │     │Reacted │
└──┬───┘     └──┬─────┘
   │             │
   │        ┌────┴────┐
   │        │         │
   │        ▼         ▼
   │   ┌──────┐  ┌──────┐
   │   │Same  │  │Diff  │
   │   │React │  │React │
   │   └──┬───┘  └──┬───┘
   │      │         │
   │      │         └──► Update Reaction Type
   │      │
   │      └──► Remove Reaction (Unlike)
   │
   ▼
┌─────────────────┐
│  Save Reaction  │
│  to Database    │
│  (Idempotent)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update         │
│  Reaction Count │
│  (Atomic        │
│   Increment)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Cache   │
│  - Post Count   │
│  - User State   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify Post    │
│  Author         │
│  (if new react) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update         │
│  Analytics      │
│  - Engagement   │
│  - Feed Ranking │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Check Existing Reaction / ตรวจสอบ Reaction ที่มีอยู่**
   - Query ว่าผู้ใช้เคย React โพสต์นี้หรือยัง
   - ถ้ายังไม่เคย → สร้าง Reaction ใหม่
   - ถ้าเป็น Reaction เดิม → ลบออก (Toggle / Unlike)
   - ถ้าเป็น Reaction ต่างชนิด → อัปเดตเป็นชนิดใหม่

2. **Reaction Types / ประเภท Reaction**
   - Like (👍), Love (❤️), Haha (😆), Wow (😮), Sad (😢), Angry (😡)
   - เก็บ reactionType ใน reactions table
   - User 1 คนต่อ 1 Post มีได้แค่ 1 Reaction (Unique Constraint)

3. **Save Reaction / บันทึก Reaction**
   - ใช้ UPSERT (INSERT ON CONFLICT UPDATE) เพื่อความ Idempotent
   - เก็บ userId, postId, reactionType, createdAt
   - ใช้ Transaction เพื่อให้ count sync กับ reaction record

4. **Update Reaction Count / อัปเดตจำนวน Reaction**
   - ใช้ Atomic Increment/Decrement (`UPDATE posts SET like_count = like_count + 1`)
   - แยก Count ตามประเภท Reaction
   - ใช้ Redis Counter เป็น Write Buffer แล้ว Flush ลง DB ทุก 5 วินาที

5. **Notify Post Author / แจ้งเตือนเจ้าของโพสต์**
   - ส่ง Notification เฉพาะ Reaction ใหม่ (ไม่แจ้งเมื่อ Unlike)
   - Group notifications: "UserA, UserB และอีก 5 คน ถูกใจโพสต์ของคุณ"
   - ไม่แจ้งถ้าเจ้าของโพสต์ React โพสต์ตัวเอง
   - Debounce: รวม Notification ที่เข้ามาภายใน 30 วินาที

6. **Update Analytics / อัปเดตข้อมูลวิเคราะห์**
   - บันทึก Engagement Rate ของโพสต์
   - ปรับ Feed Ranking Score (โพสต์ที่มี Reaction เยอะได้ Boost)
   - เก็บ Reaction Distribution (กราฟวงกลม Like vs Love vs Haha ...)

---

### 5. Comment System Flow / Flow ระบบคอมเมนต์

```
┌─────────────────┐
│  User Taps      │
│  "Comment"      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Load Existing  │
│  Comments       │
│  (Paginated)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Compose        │
│  Comment        │
│  - Text         │
│  - @Mention     │
│  - Media        │
│  - GIF / Emoji  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Determine      │
│  Comment Type   │
│  - Top-level    │
│  - Reply        │
│    (Nested)     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌────────┐
│Top   │  │Reply   │
│Level │  │(Nested)│
└──┬───┘  └──┬─────┘
   │         │
   │         └──► Set parentCommentId
   │              + rootCommentId
   │
   ▼
┌─────────────────┐
│  Content Check  │
│  - Spam Filter  │
│  - Profanity    │
│  - Rate Limit   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Reject│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Hold for Review
   │
   ▼
┌─────────────────┐
│  Save Comment   │
│  to Database    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update         │
│  Comment Count  │
│  on Post        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send           │
│  Notifications  │
│  - Post Author  │
│  - Parent       │
│    Comment      │
│    Author       │
│  - @Mentioned   │
│    Users        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Real-time      │
│  Update         │
│  (WebSocket)    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Load Existing Comments / โหลดคอมเมนต์ที่มีอยู่**
   - ดึง Top-level Comments แบบ Paginated (10 comments/page)
   - เรียงตาม "Top" (like มากสุด) หรือ "Newest" (ใหม่สุด)
   - Lazy-load Replies: แสดง "View X replies" แล้วโหลดเมื่อกดดู
   - Cache Comments ใน Redis (TTL = 2 นาที)

2. **Compose Comment / เขียนคอมเมนต์**
   - รองรับข้อความสูงสุด 2,000 ตัวอักษร
   - @Mention ผู้ใช้อื่น (Autocomplete จาก Friends list)
   - แนบรูปภาพ 1 รูป หรือ GIF
   - รองรับ Emoji picker

3. **Nested Reply / การตอบกลับแบบซ้อน**
   - รองรับ 2 ระดับ (Comment → Reply) ไม่ซ้อนลึกกว่านี้
   - Reply ทุกอันอ้างอิง parentCommentId (comment ที่ตอบ) และ rootCommentId (comment ระดับบนสุด)
   - แสดง "Replying to @username" ใน UI

4. **Content Check / ตรวจสอบเนื้อหา**
   - Spam Filter: ตรวจจับข้อความซ้ำ, Link spam
   - Profanity Filter: ใช้ Keyword list + ML model
   - Rate Limit: ไม่เกิน 20 comments/นาที ต่อ user

5. **Save Comment / บันทึกคอมเมนต์**
   - เก็บ commentId, postId, userId, content, parentCommentId, createdAt
   - อัปเดต comment_count ของ Post (Atomic Increment)
   - สร้าง Mention records สำหรับ @Mention

6. **Edit / Delete Comment / แก้ไข / ลบคอมเมนต์**
   - แก้ไขได้ภายใน 15 นาทีหลังโพสต์ แสดง "(edited)" label
   - ลบได้โดยเจ้าของ Comment หรือเจ้าของ Post
   - Soft Delete: เปลี่ยน content เป็น "Comment has been deleted"
   - ถ้าลบ Parent Comment ที่มี Replies → แสดง "[deleted]" แต่ยัง Replies อยู่

7. **Send Notifications / ส่งการแจ้งเตือน**
   - แจ้งเตือน Post Author: "UserA commented on your post"
   - แจ้งเตือน Parent Comment Author: "UserA replied to your comment"
   - แจ้งเตือน @Mentioned Users: "UserA mentioned you in a comment"
   - Group: "UserA, UserB and 3 others commented on your post"

8. **Real-time Update / อัปเดตแบบเรียลไทม์**
   - ใช้ WebSocket (Socket.io) push comment ใหม่ไปยังผู้ที่กำลังดูโพสต์เดียวกัน
   - Subscribe to channel: `post:{postId}:comments`
   - แสดง "X new comments" badge สำหรับผู้ที่เลื่อนขึ้นไป

---

### 6. Follow / Friend Flow / Flow การติดตาม / เพื่อน

```
┌─────────────────┐
│  User Views     │
│  Another Profile│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Current  │
│  Relationship   │
└────────┬────────┘
         │
    ┌────┴─────────────┐
    │         │        │
    ▼         ▼        ▼
┌──────┐ ┌───────┐ ┌──────┐
│None  │ │Follow │ │Block │
│      │ │ing    │ │ed    │
└──┬───┘ └──┬────┘ └──┬───┘
   │        │         │
   │        │         └──► Show "Blocked"
   │        │              (No Interaction)
   │        │
   │        └──► Show "Following"
   │             + "Unfollow" Button
   │
   ▼
┌─────────────────┐
│  Target Account │
│  Type Check     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌───────┐
│Public│  │Private│
└──┬───┘  └──┬────┘
   │         │
   │         ▼
   │    ┌─────────────────┐
   │    │  Send Follow     │
   │    │  Request         │
   │    └────────┬────────┘
   │             │
   │             ▼
   │    ┌─────────────────┐
   │    │  Target User     │
   │    │  Accepts/Rejects │
   │    └────────┬────────┘
   │             │
   │        ┌────┴────┐
   │        │         │
   │        ▼         ▼
   │   ┌──────┐  ┌──────┐
   │   │Accept│  │Reject│
   │   └──┬───┘  └──┬───┘
   │      │         │
   │      │         └──► Notify "Request Declined"
   │      │
   ├──────┘
   │
   ▼
┌─────────────────┐
│  Create Follow  │
│  Record         │
│  (followerId,   │
│   followingId)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Counts  │
│  - follower_cnt │
│  - following_cnt│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Mutual   │
│  Follow         │
│  (is_mutual)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify Target  │
│  "UserA started │
│   following you"│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add Posts to   │
│  Follower's     │
│  Feed           │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Check Current Relationship / ตรวจสอบความสัมพันธ์ปัจจุบัน**
   - ตรวจสอบ follows table: followerId + followingId
   - Status: none, following, requested (pending), blocked
   - ถ้า Blocked → ไม่แสดงโปรไฟล์ (หรือแสดง "User not found")

2. **Follow Public Account / ติดตามบัญชี Public**
   - Follow ทันทีไม่ต้องรอ Approve
   - สร้าง Follow Record ใน Database
   - อัปเดต follower_count, following_count (Atomic)

3. **Follow Private Account / ติดตามบัญชี Private**
   - สร้าง Follow Request (status = 'pending')
   - ส่ง Notification ไปยัง Target User
   - Target User สามารถ Accept หรือ Reject
   - Accept → สร้าง Follow Record, ส่ง Notification "Request Accepted"
   - Reject → ลบ Follow Request, ส่ง Notification "Request Declined" (optional)

4. **Unfollow / เลิกติดตาม**
   - ลบ Follow Record ออกจาก Database
   - อัปเดต follower_count, following_count (Atomic Decrement)
   - ลบโพสต์ของคนนั้นออกจาก Feed Cache
   - ไม่ส่ง Notification เมื่อ Unfollow

5. **Mutual Follow / ติดตามซึ่งกันและกัน**
   - ตรวจสอบว่า A follows B **และ** B follows A
   - ถ้าเป็น Mutual → ตั้ง is_mutual = true ทั้งสอง record
   - Mutual Friends สามารถเห็นเนื้อหา "Friends Only"

6. **Block / บล็อก**
   - บล็อกผู้ใช้: สร้าง Block Record
   - ลบ Follow ทั้งสองทิศทาง (ถ้ามี)
   - ผู้ถูกบล็อกไม่เห็นโพสต์ โปรไฟล์ และค้นหาไม่เจอ
   - ผู้ถูกบล็อกไม่สามารถ Follow, Comment, React, หรือ DM

7. **Mutual Friends / เพื่อนร่วม**
   - คำนวณ Mutual Friends: ผู้ใช้ที่ทั้ง A และ B Follow
   - แสดง "X mutual friends" ในหน้า Profile
   - ใช้ Set Intersection ใน Redis สำหรับ Real-time calculation
   - Cache Mutual Friends List (TTL = 1 ชม.)

---

### 7. Story / Ephemeral Content Flow / Flow สตอรี่ / เนื้อหาชั่วคราว

```
┌─────────────────┐
│  User Taps      │
│  "Add Story"    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Capture /      │
│  Select Media   │
│  - Photo        │
│  - Video (15s)  │
│  - Text Card    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Edit Story     │
│  - Filters      │
│  - Stickers     │
│  - Text Overlay │
│  - Drawing      │
│  - Music        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Audience   │
│  - All Followers│
│  - Close Friends│
│  - Custom List  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Upload Media   │
│  to CDN         │
│  (Compressed)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Save Story     │
│  Record         │
│  - mediaUrl     │
│  - expiresAt    │
│    (now + 24hr) │
│  - audience     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Publish to     │
│  Story Tray     │
│  (Followers'    │
│   Story Ring)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Track Views    │
│  - Viewer List  │
│  - View Count   │
│  - View Time    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  TTL Expiry     │
│  Cron Job       │
│  (Delete after  │
│   24 hours)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Archive Story  │
│  (Optional)     │
│  - Highlights   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Capture / Select Media / ถ่ายหรือเลือกสื่อ**
   - Photo: ถ่ายจากกล้องหรือเลือกจาก Gallery
   - Video: บันทึกสูงสุด 15 วินาที (หรือ 60 วินาทีสำหรับ Premium)
   - Text Card: สร้างข้อความบนพื้นหลังสี

2. **Edit Story / แก้ไขสตอรี่**
   - Filters: Color Filters, AR Filters
   - Stickers: Emoji, Location, Mention, Poll, Quiz, Countdown
   - Text Overlay: หลาย Font, สี, Animation
   - Drawing: วาดรูปอิสระ
   - Music: เพิ่มเพลง (ลิขสิทธิ์) ลง Story

3. **Set Audience / กำหนดผู้ชม**
   - All Followers: ผู้ติดตามทุกคน
   - Close Friends: รายชื่อเพื่อนสนิท (user กำหนดเอง)
   - Custom List: เลือกเฉพาะบุคคล

4. **Upload & Save / อัปโหลดและบันทึก**
   - Compress: ภาพ 1080px max width, วิดีโอ 720p H.264
   - Upload ไปยัง CDN (S3 + CloudFront)
   - เก็บ Record: storyId, userId, mediaUrl, mediaType, expiresAt, audience
   - expiresAt = createdAt + 24 hours

5. **Publish to Story Tray / เผยแพร่ไปยัง Story Ring**
   - อัปเดต Story Tray ของ Followers (ring avatar ที่ด้านบน Feed)
   - เรียงตาม recency + affinity (คนที่ interact บ่อยอยู่ด้านหน้า)
   - แสดง Gradient Ring (Unviewed) หรือ Grey Ring (Viewed)

6. **Track Views / ติดตามการรับชม**
   - เก็บ Viewer List (userId, viewedAt)
   - เจ้าของ Story เห็นว่าใครดู + เวลาที่ดู
   - นับ View Count (ไม่นับซ้ำจากคนเดียวกัน)
   - เก็บ View Duration สำหรับ Analytics

7. **TTL Expiry / หมดอายุอัตโนมัติ**
   - Cron Job ทำงานทุก 5 นาที: ลบ Story ที่ expiresAt < now
   - Soft Delete ก่อน → Hard Delete + ลบ Media จาก CDN หลัง 30 วัน
   - ใช้ Redis TTL สำหรับ Story Cache (auto-expire)

8. **Archive / Highlights / บันทึกถาวร**
   - ผู้ใช้สามารถ Save Story ไปยัง Archive (ส่วนตัว)
   - สร้าง Highlights: กลุ่ม Story ที่แสดงบน Profile ถาวร
   - Highlights มีชื่อและ Cover Image

---

### 8. Share / Repost Flow / Flow การแชร์ / รีโพสต์

```
┌─────────────────┐
│  User Taps      │
│  "Share"        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Post     │
│  Shareability   │
│  - Is Public?   │
│  - Share        │
│    Allowed?     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Allow │  │Deny  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Show "Sharing Disabled"
   │
   ▼
┌─────────────────┐
│  Select Share   │
│  Method         │
│  - Repost       │
│  - Quote Post   │
│  - Share to     │
│    Story        │
│  - Send via DM  │
│  - Copy Link    │
│  - Share        │
│    External     │
└────────┬────────┘
         │
    ┌────┴────────────────┐
    │         │           │
    ▼         ▼           ▼
┌──────┐ ┌────────┐ ┌────────┐
│Repost│ │Quote   │ │External│
│      │ │Post    │ │Share   │
└──┬───┘ └──┬─────┘ └──┬─────┘
   │        │          │
   │        │          └──► Generate Share
   │        │               URL + Open
   │        │               Share Sheet
   │        │
   │        └──► Create New Post
   │             with Embedded
   │             Original Post
   │
   ▼
┌─────────────────┐
│  Create Repost  │
│  Record         │
│  (originalPost  │
│   Reference)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Share   │
│  Count on       │
│  Original Post  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Fanout to      │
│  Followers'     │
│  Feeds          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify         │
│  Original       │
│  Author         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Track Share    │
│  Analytics      │
│  - Source       │
│  - Platform     │
│  - Clicks       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Check Post Shareability / ตรวจสอบสิทธิ์การแชร์**
   - โพสต์ Public เท่านั้นที่แชร์ได้ (Visibility = Public)
   - เจ้าของโพสต์สามารถปิดการแชร์ (allowSharing = false)
   - โพสต์ที่ถูก Restrict ไม่สามารถแชร์ได้

2. **Repost / รีโพสต์**
   - สร้าง Repost Record: ไม่มีเนื้อหาเพิ่ม แค่อ้างอิง Original Post
   - แสดง "UserA reposted" + Original Post Content
   - ผู้ใช้สามารถ Unrepost (ลบ Repost ออก)
   - 1 User สามารถ Repost 1 Post ได้แค่ 1 ครั้ง

3. **Quote Post / โพสต์พร้อมอ้างอิง**
   - สร้าง New Post ที่ Embed Original Post
   - ผู้ใช้เพิ่มความคิดเห็นของตัวเอง
   - Original Post แสดงเป็น Embedded Card
   - ถ้า Original ถูกลบ → แสดง "Original post unavailable"

4. **Share to Story / แชร์ไปยัง Story**
   - แปลง Post เป็น Story Card (screenshot-style)
   - ลิงก์กลับไปยัง Original Post
   - ผู้ดู Story สามารถกดเข้าไปดู Post ต้นฉบับ

5. **Send via DM / ส่งผ่านข้อความส่วนตัว**
   - เลือกผู้รับจาก Friend List หรือ Group Chat
   - ส่ง Post Link Preview ใน DM
   - เก็บ DM Share Count แยกจาก Public Share

6. **Copy Link / External Share / คัดลอกลิงก์ / แชร์ภายนอก**
   - Generate Shareable URL: `https://app.com/p/{shortId}`
   - Copy Link สำหรับแชร์เอง
   - External Share Sheet: Facebook, Twitter, WhatsApp, LINE, Email
   - Track Click-through จาก External URL (UTM params)

7. **Update Share Count / อัปเดตจำนวนการแชร์**
   - Atomic Increment share_count บน Original Post
   - แยกนับ: repost_count, quote_count, external_share_count
   - ใช้ Redis Counter + Periodic Flush ลง DB

8. **Track Share Analytics / ติดตามข้อมูลการแชร์**
   - เก็บ Share Source (Repost, Quote, DM, External)
   - เก็บ Platform (iOS, Android, Web)
   - เก็บ Click-through Rate จาก Shared Links
   - ใช้สำหรับ Viral Content Detection

---

### 9. Hashtag / Trending Flow / Flow แฮชแท็ก / เทรนด์

```
┌─────────────────┐
│  Post Created   │
│  with #Hashtags │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Parse Hashtags │
│  from Content   │
│  (Regex Extract)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Normalize      │
│  Hashtag        │
│  - Lowercase    │
│  - Remove       │
│    Special Char │
│  - Max 50 char  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Upsert         │
│  Hashtag Record │
│  (Create if     │
│   not exist)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create         │
│  hashtag_posts  │
│  Link Record    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Increment      │
│  Hashtag Usage  │
│  Counter        │
│  (Redis)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Trending       │
│  Calculation    │
│  (Every 5 min)  │
│  - Time Window  │
│  - Velocity     │
│  - Volume       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update         │
│  Trending List  │
│  (Top 30)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Display on     │
│  Explore /      │
│  Search Page    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Hashtag Feed   │
│  - Posts with   │
│    this hashtag │
│  - Top / Recent │
│  - Paginated    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Parse Hashtags / แยกวิเคราะห์แฮชแท็ก**
   - ใช้ Regex: `/#([a-zA-Z0-9_\u0E00-\u0E7F]+)/g` (รองรับภาษาไทย)
   - จำกัดสูงสุด 30 hashtags ต่อ 1 โพสต์
   - ตัด Hashtag ที่ยาวเกิน 50 ตัวอักษร

2. **Normalize Hashtag / ปรับรูปแบบแฮชแท็ก**
   - แปลงเป็น Lowercase: #ThaiFood → #thaifood
   - ลบ Special Characters ที่ไม่ใช่ตัวอักษร/ตัวเลข
   - เก็บ Original Form สำหรับแสดงผล, Normalized Form สำหรับ Matching

3. **Upsert Hashtag Record / สร้างหรืออัปเดต Record**
   - ตรวจว่า Hashtag มีอยู่แล้วหรือไม่ (โดย normalized_name)
   - ถ้ายังไม่มี → สร้าง Hashtag Record ใหม่
   - ถ้ามีแล้ว → อัปเดต usage_count + last_used_at

4. **Trending Calculation / การคำนวณเทรนด์**
   - ทุก 5 นาที Cron Job คำนวณ Trending Score
   - **Velocity:** จำนวนโพสต์ใน 1 ชม. ล่าสุด / จำนวนโพสต์ใน 24 ชม. ก่อนหน้า
   - **Volume:** จำนวนโพสต์ทั้งหมดใน 6 ชม. ล่าสุด
   - **Engagement:** รวม like + comment ของโพสต์ที่ใช้ hashtag นี้
   - สูตร: `TrendingScore = (Velocity × 0.5) + (Volume × 0.3) + (Engagement × 0.2)`
   - กรอง Hashtag ที่ถูก Ban หรืออยู่ใน Blacklist ออก

5. **Update Trending List / อัปเดตรายการเทรนด์**
   - เก็บ Top 30 Trending Hashtags ใน Redis Sorted Set
   - แยกตาม Category: Overall, Entertainment, Tech, Sports, News
   - แยกตาม Location (ถ้ามีข้อมูล location ของ Post)
   - Cache TTL = 5 นาที (sync กับ calculation interval)

6. **Explore Page / หน้าสำรวจ**
   - แสดง Trending Hashtags พร้อม Post Count
   - แสดง Related Hashtags (Co-occurrence Analysis)
   - แสดง Top Posts สำหรับแต่ละ Hashtag

7. **Hashtag Feed / ฟีดแฮชแท็ก**
   - เมื่อผู้ใช้กด Hashtag → แสดงโพสต์ที่ใช้ Hashtag นั้น
   - เรียงได้: Top (engagement สูงสุด) / Recent (ใหม่สุด)
   - Cursor-based Pagination
   - แสดง Total Post Count, Follower Count (ถ้ามี Follow Hashtag)

---

### 10. Content Moderation Flow / Flow การกลั่นกรองเนื้อหา

```
┌─────────────────┐
│  Content        │
│  Created        │
│  (Post/Comment/ │
│   Story/Media)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Automated      │
│  Pre-Screen     │
│  - AI/ML Model  │
│  - Keyword      │
│    Blacklist    │
│  - Image Hash   │
│    (PhotoDNA)   │
└────────┬────────┘
         │
    ┌────┴──────────┐
    │       │       │
    ▼       ▼       ▼
┌──────┐┌──────┐┌──────┐
│Clean ││Gray  ││Reject│
│      ││Zone  ││      │
└──┬───┘└──┬───┘└──┬───┘
   │       │       │
   │       │       └──► Auto-Remove
   │       │            + Warn User
   │       │
   │       └──► Queue for
   │            Human Review
   │
   ▼
┌─────────────────┐
│  Publish        │
│  Content        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  User Reports   │
│  Content        │
│  - Spam         │
│  - Harassment   │
│  - Hate Speech  │
│  - Violence     │
│  - Nudity       │
│  - Misinformation│
│  - Other        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Report         │
│  Aggregation    │
│  (Count Reports │
│   per Content)  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│< 3   │  │>= 3  │
│Reports│  │Reports│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Escalate to
   │              Review Queue
   │
   └──► Log Report
        for Tracking
         │
         ▼
┌─────────────────┐
│  Human Review   │
│  (Moderator)    │
│  - View Content │
│  - View Context │
│  - View Reports │
└────────┬────────┘
         │
    ┌────┴─────────────┐
    │         │        │
    ▼         ▼        ▼
┌──────┐ ┌───────┐ ┌──────┐
│Keep  │ │Remove │ │Ban   │
│      │ │Content│ │User  │
└──┬───┘ └──┬────┘ └──┬───┘
   │        │         │
   │        │         └──► Suspend / Ban
   │        │              Account
   │        │
   │        └──► Remove Content
   │             + Send Warning
   │             + Record Strike
   │
   └──► Dismiss Reports
        + Clear Queue
         │
         ▼
┌─────────────────┐
│  Appeal Process  │
│  - User Appeals  │
│  - Senior Review │
│  - Reinstate or  │
│    Uphold        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Automated Pre-Screen / การคัดกรองอัตโนมัติ**
   - **AI/ML Model:** ตรวจจับ NSFW, Violence, Hate Speech ด้วย ML model
   - **Keyword Blacklist:** ตรวจจับคำหยาบ, คำต้องห้ามจาก maintained list
   - **Image Hash (PhotoDNA):** เปรียบเทียบ Hash กับฐานข้อมูลภาพต้องห้าม
   - ผลลัพธ์ 3 ระดับ:
     - Clean (confidence > 90%): เผยแพร่ทันที
     - Gray Zone (confidence 50-90%): ส่งเข้า Queue ให้คนตรวจ
     - Reject (confidence < 50% หรือ match blacklist): ลบอัตโนมัติ

2. **User Reports / การรายงานโดยผู้ใช้**
   - ผู้ใช้สามารถ Report ด้วยหมวดหมู่: Spam, Harassment, Hate Speech, Violence, Nudity, Misinformation, Other
   - เก็บ reporterId, contentId, contentType, reason, description
   - 1 User สามารถ Report 1 Content ได้ 1 ครั้ง (ป้องกัน spam report)

3. **Report Aggregation / การรวบรวมรายงาน**
   - นับจำนวน Report ต่อ Content
   - ถ้า >= 3 Reports → Escalate ไปยัง Review Queue ทันที
   - ถ้า >= 10 Reports → Auto-hide Content ก่อนระหว่างรอตรวจ
   - เก็บ Report Rate (reports/hour) สำหรับ Urgent Cases

4. **Human Review / การตรวจสอบโดยคน**
   - Moderator เข้าถึง Review Dashboard
   - ดูเนื้อหา, Context (โพสต์ก่อนหน้า, โปรไฟล์ผู้โพสต์)
   - ดูรายงานทั้งหมดพร้อมเหตุผล
   - ตัดสินใจ: Keep / Remove / Ban

5. **Action: Remove Content / ลบเนื้อหา**
   - Soft Delete เนื้อหา (ยังเก็บไว้สำหรับ Appeal)
   - ส่ง Warning ไปยังผู้โพสต์ พร้อมระบุ Policy ที่ละเมิด
   - เพิ่ม Strike Count ให้ผู้โพสต์

6. **Strike System / ระบบ Strike**
   - Strike 1: Warning + Content Removed
   - Strike 2: Warning + 24hr Post Restriction
   - Strike 3: Warning + 7 Days Account Suspension
   - Strike 4: Permanent Ban
   - Strike หมดอายุหลัง 6 เดือน (ลด 1 Strike)

7. **Ban User / ระงับบัญชี**
   - Temporary Suspension: ระงับ 24hr / 7 days / 30 days
   - Permanent Ban: ระงับถาวร
   - Ban User → ซ่อนโพสต์ทั้งหมด, ปิดการ Login
   - เก็บ Ban Record สำหรับ Audit Trail

8. **Appeal Process / กระบวนการอุทธรณ์**
   - ผู้ใช้สามารถยื่น Appeal ภายใน 30 วัน
   - Senior Moderator ตรวจสอบ Appeal
   - Reinstate: คืนเนื้อหา + ลบ Strike
   - Uphold: ยืนยันการลบ + ส่งเหตุผลให้ผู้ใช้
   - 1 Appeal ต่อ 1 Content (ไม่สามารถ Appeal ซ้ำ)

---

### 11. Notification Flow / Flow ระบบแจ้งเตือน

```
┌─────────────────┐
│  Trigger Event  │
│  - Like         │
│  - Comment      │
│  - Follow       │
│  - Mention      │
│  - Share        │
│  - Story View   │
│  - Tag          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check User     │
│  Notification   │
│  Preferences    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Enable│  │Muted │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Skip (Don't Send)
   │
   ▼
┌─────────────────┐
│  Check          │
│  Deduplication  │
│  & Rate Limit   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Dup / │
│      │  │Rate  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Merge into Existing
   │              Notification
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
│  Grouping /     │
│  Batching       │
│  "A, B and 5    │
│   others liked  │
│   your post"    │
└────────┬────────┘
         │
    ┌────┴────────┐
    │             │
    ▼             ▼
┌──────────┐ ┌──────────┐
│In-App    │ │Push      │
│Notify    │ │Notify    │
│(Real-time│ │(FCM/APNs)│
│WebSocket)│ │          │
└──┬───────┘ └──┬───────┘
   │             │
   ├─────────────┘
   │
   ▼
┌─────────────────┐
│  Update Badge   │
│  Count          │
│  (Unread Count) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  User Opens     │
│  Notification   │
│  Tab            │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Mark as Read   │
│  (Individual /  │
│   Mark All)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Daily Digest   │
│  Email          │
│  (Optional)     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Trigger Event / เหตุการณ์ที่กระตุ้น**
   - Like/Reaction: "UserA liked your post"
   - Comment: "UserA commented on your post"
   - Follow: "UserA started following you"
   - Mention: "UserA mentioned you in a post/comment"
   - Share: "UserA shared your post"
   - Tag: "UserA tagged you in a post"
   - Story View: "UserA viewed your story" (optional, off by default)
   - Follow Request: "UserA requested to follow you"

2. **Check Notification Preferences / ตรวจสอบการตั้งค่า**
   - ผู้ใช้สามารถเปิด/ปิด Notification ตามประเภท
   - Mute เฉพาะบุคคล (ไม่รับ Notification จาก user นั้น)
   - Mute เฉพาะโพสต์ (ปิด notification สำหรับโพสต์นั้น)
   - Do Not Disturb: ตั้งเวลาที่ไม่รับ Push (เช่น 22:00-07:00)

3. **Deduplication & Rate Limit / ป้องกันซ้ำ & จำกัดอัตรา**
   - ป้องกัน Notification ซ้ำ (เช่น Like → Unlike → Like)
   - Rate Limit: ไม่เกิน 50 Push/วัน ต่อ user
   - ถ้ามี action ซ้ำ → Merge เข้ากับ Notification เดิม

4. **Grouping / Batching / การจัดกลุ่ม**
   - รวม Notifications ที่คล้ายกัน: "A, B and 5 others liked your post"
   - Window: รวม Notification ที่เข้ามาภายใน 5 นาที
   - จัดกลุ่มตาม (actionType + targetContentId)
   - แสดง Avatar Stack ของ Top 3 Users

5. **In-App Notification / แจ้งเตือนในแอป**
   - Push ผ่าน WebSocket แบบ Real-time
   - แสดง Notification Badge (จุดแดง) บน Bell Icon
   - เก็บ Unread Count ใน Redis: `notif:unread:{userId}`
   - แสดง Notification List แบบ Paginated (20/page)

6. **Push Notification / แจ้งเตือนภายนอก**
   - ส่งผ่าน FCM (Android/Web) และ APNs (iOS)
   - Payload: title, body, imageUrl, deepLink, badge count
   - Priority: High สำหรับ DM, Follow Request / Normal สำหรับ Like, Comment
   - Collapse Key: group push ที่คล้ายกันเพื่อไม่ถล่มผู้ใช้

7. **Mark as Read / ทำเครื่องหมายว่าอ่านแล้ว**
   - กดอ่าน Individual Notification → mark isRead = true
   - กดปุ่ม "Mark All as Read" → bulk update
   - Reset Unread Badge Count เป็น 0
   - อัปเดต Badge Count บน App Icon (iOS/Android)

8. **Daily Digest Email / สรุปรายวันทางอีเมล**
   - ส่ง Digest Email ถ้าผู้ใช้ไม่เปิดแอป > 24 ชม.
   - สรุป: จำนวน Likes, Comments, New Followers ตั้งแต่ครั้งสุดท้ายที่เข้าแอป
   - ส่งเวลา 09:00 ตาม Timezone ของผู้ใช้
   - ผู้ใช้สามารถ Unsubscribe ได้จาก Email Settings

---

## 📝 Notes / หมายเหตุ

### Scalability / การรองรับการขยายตัว

- **Feed Fanout Strategy:**
  - Fanout-on-Write สำหรับ Normal Users (< 100K followers): เขียนลง Feed ทุก Follower ตอนโพสต์
  - Fanout-on-Read สำหรับ Celebrity (> 100K followers): Merge ตอนอ่าน Feed เพื่อลดภาระ Write
  - Hybrid Approach ลด Write Amplification สำหรับ Celebrity

- **Database Sharding:**
  - Shard Users Table ตาม userId (Hash-based)
  - Shard Posts Table ตาม userId (เก็บโพสต์ของ user เดียวกันอยู่ Shard เดียวกัน)
  - Shard Feeds Table ตาม userId
  - Cross-shard Query ผ่าน Aggregation Layer

- **Message Queue:**
  - ใช้ Kafka สำหรับ Feed Fanout, Notification Dispatch, Analytics Events
  - ใช้ RabbitMQ สำหรับ Media Processing Jobs
  - Dead Letter Queue สำหรับ Failed Jobs

- **Caching Layer:**
  - Redis Cluster สำหรับ Feed Cache, Notification Count, Session
  - CDN Edge Cache สำหรับ Static Media (Images, Videos)
  - Application-level Cache (In-Memory LRU) สำหรับ Hot Data

### Feed Algorithm / อัลกอริทึมฟีด

- **Ranking Factors:**
  - Affinity (ความใกล้ชิด): วัดจากการ Interact กับ Author
  - Content Type: Photo/Video > Text, Poll > Link
  - Recency: Exponential Decay ตามเวลา
  - Engagement: Likes + Comments + Shares
  - Diversity: ป้องกัน Feed ถูกครอบงำโดยคนเดียว

- **Anti-Pattern Detection:**
  - ตรวจจับ Engagement Bait ("Like if you agree!")
  - ตรวจจับ Clickbait (misleading thumbnail/title)
  - ลด Ranking Score สำหรับ Low-quality Content

- **A/B Testing:**
  - ทดลอง Ranking Weights ต่างๆ กับ User Groups
  - วัดผล: Time Spent, Engagement Rate, User Satisfaction Survey
  - Roll out Gradual เมื่อพบ Algorithm ที่ดีกว่า

### Content Policy / นโยบายเนื้อหา

- **Prohibited Content:**
  - Hate Speech, Harassment, Bullying
  - Violence, Gore, Terrorism
  - Nudity, Sexual Content (ยกเว้น Art/Education context)
  - Misinformation, Fake News
  - Spam, Scam, Phishing
  - Copyright Infringement

- **Enforcement:**
  - AI Pre-screening ก่อนเผยแพร่
  - User Reporting System
  - Moderator Review Queue
  - Strike System (Warning → Restriction → Suspension → Ban)
  - Appeal Process สำหรับทุก Action

### Data Privacy / ความเป็นส่วนตัวของข้อมูล

- **User Data:**
  - เก็บเฉพาะข้อมูลที่จำเป็น (Data Minimization)
  - เข้ารหัส Sensitive Data (AES-256)
  - Hash Passwords ด้วย bcrypt (cost factor 12)
  - GDPR Compliance: Right to Access, Right to Delete, Data Portability

- **Content Ownership:**
  - ผู้ใช้เป็นเจ้าของเนื้อหาที่สร้าง
  - Platform มีสิทธิ์ใช้เพื่อแสดงผลและโปรโมต
  - ผู้ใช้สามารถ Export ข้อมูลทั้งหมด (Data Export)
  - ลบ Account → Soft Delete 30 วัน → Hard Delete ถาวร

- **Third-party Access:**
  - OAuth 2.0 สำหรับ Third-party Apps
  - ผู้ใช้ Control สิทธิ์ของแต่ละ App
  - API Rate Limiting ตาม App Tier
  - Audit Log สำหรับทุก Data Access

### Performance / ประสิทธิภาพ

- **Target Metrics:**
  - Feed Load Time: < 200ms (p95)
  - Post Creation: < 500ms (p95)
  - Like/React: < 100ms (p95)
  - Search: < 300ms (p95)
  - Media Upload: < 3s สำหรับภาพ, < 10s สำหรับวิดีโอ

- **Optimization Strategies:**
  - Feed Pre-computation: สร้าง Feed ล่วงหน้าใน Cache
  - Lazy Loading: โหลดรูปภาพ/วิดีโอเมื่อเข้า Viewport
  - Infinite Scroll: Cursor-based Pagination (ไม่ Offset)
  - Connection Pooling: PgBouncer สำหรับ PostgreSQL
  - Read Replicas: แยก Read/Write Traffic

- **Monitoring:**
  - Prometheus + Grafana สำหรับ Metrics Dashboard
  - ELK Stack สำหรับ Log Aggregation
  - Sentry สำหรับ Error Tracking
  - Custom Alerting: Feed Latency > 500ms, Error Rate > 1%

---

**Last Updated:** February 24, 2026
