# Live Streaming System Flow / Flow ระบบถ่ายทอดสด

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบถ่ายทอดสด (Live Streaming) ครอบคลุมกระบวนการสำคัญตั้งแต่การตั้งค่าช่องของ Streamer การถ่ายทอดสด ประสบการณ์ผู้ชม ระบบแชทและ Interaction การบริจาค/Super Chat การติดตามและสมัครสมาชิก การบันทึกและ VOD การ Monetization และ Analytics

> **หมายเหตุ:** ระบบ Live Streaming ต้องรองรับ Low-Latency (< 3 วินาที) ผ่าน WebRTC หรือ LL-HLS, กระจายสัญญาณผ่าน CDN หลายภูมิภาค, มีระบบ Content Moderation ที่เข้มงวด และรองรับ Concurrent Viewers จำนวนมาก

---

## 🔄 Core Flows / Flow หลัก

### 1. Streamer Setup Flow / Flow การตั้งค่า Streamer

```
┌─────────────────┐
│  Register as    │
│  Streamer       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Channel │
│  - Channel Name │
│  - Category     │
│  - Description  │
│  - Avatar       │
│  - Banner       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify         │
│  Identity       │
│  - Phone / Email│
│  - ID Card      │
│    (for Payout) │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Request Resubmission
   │
   ▼
┌─────────────────┐
│  Generate       │
│  Stream Key     │
│  (Unique Token) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Setup Guide    │
│  - OBS Studio   │
│  - Mobile App   │
│  - Browser      │
│  - RTMP URL +   │
│    Stream Key   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Configure      │
│  Go Live        │
│  Settings       │
│  - Title        │
│  - Category     │
│  - Tags         │
│  - Thumbnail    │
│  - Chat Rules   │
│  - Notifications│
│    to Followers │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Test Stream    │
│  (Preview Mode) │
│  Optional       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Channel Ready  │
│  to Go Live     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Channel / สร้างช่อง**
   - ตั้งชื่อช่อง (Unique, URL-friendly)
   - เลือกหมวดหมู่หลัก (Gaming, Music, Talk, Education ฯลฯ)
   - อัปโหลดรูปประจำตัว (Avatar) และภาพ Banner
   - เขียนคำอธิบายช่อง

2. **Verify Identity / ยืนยันตัวตน**
   - ยืนยันอีเมลและหมายเลขโทรศัพท์
   - อัปโหลดบัตรประชาชน (สำหรับการรับเงิน/Payout)
   - ตรวจสอบและอนุมัติ

3. **Generate Stream Key / สร้าง Stream Key**
   - สร้าง Token แบบ Unique (สามารถ Regenerate ได้)
   - ใช้คู่กับ RTMP URL สำหรับส่งสัญญาณ
   - ต้องเก็บเป็นความลับ (ถ้ารั่ว → Regenerate ใหม่)

4. **Setup Guide / คู่มือการตั้งค่า**
   - แนะนำการตั้งค่า OBS Studio (Desktop)
   - แนะนำ Mobile App ในตัว (Stream จากมือถือ)
   - แนะนำ Browser-based Streaming
   - แสดง RTMP URL + Stream Key สำหรับ Copy

5. **Go Live Settings / ตั้งค่าก่อน Live**
   - ตั้งชื่อ Stream, หมวดหมู่, Tags
   - อัปโหลด Thumbnail
   - ตั้งกฎแชท (Slow Mode, Subscriber-Only ฯลฯ)
   - เลือกว่าจะแจ้งเตือน Followers หรือไม่

---

### 2. Live Broadcast Flow / Flow การถ่ายทอดสด

```
┌─────────────────┐
│  Streamer       │
│  Starts Stream  │
│  (OBS / App)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  RTMP Ingest    │
│  Server         │
│  - Authenticate │
│    Stream Key   │
│  - Accept       │
│    Video/Audio  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
│Key   │  │Key   │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Reject Connection
   │
   ▼
┌─────────────────┐
│  Transcode      │
│  - 1080p (src)  │
│  - 720p         │
│  - 480p         │
│  - 360p         │
│  (Adaptive      │
│   Bitrate)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Package        │
│  - HLS          │
│  - LL-HLS       │
│  - DASH         │
│  - WebRTC       │
│    (Ultra-Low   │
│     Latency)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  CDN            │
│  Distribution   │
│  - Edge Servers │
│  - Multi-Region │
│  - Geo-routing  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Stream is      │
│  LIVE           │
│  - Listed in    │
│    Directory    │
│  - Notify       │
│    Followers    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Monitor Stream │
│  - Health Check │
│  - Bitrate      │
│  - Frame Drop   │
│  - Viewer Count │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Streamer Ends  │
│  Stream         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Process VOD    │
│  (if Auto-      │
│   Record ON)    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **RTMP Ingest / รับสัญญาณ RTMP**
   - Streamer ส่งสัญญาณผ่าน RTMP Protocol
   - Server ตรวจสอบ Stream Key (Authentication)
   - รองรับ RTMPS (RTMP over TLS) สำหรับความปลอดภัย
   - Ingest Server เลือกจาก Region ใกล้ Streamer ที่สุด

2. **Transcode / แปลงสัญญาณ**
   - แปลงจากสัญญาณต้นฉบับเป็นหลายความละเอียด (1080p, 720p, 480p, 360p)
   - Adaptive Bitrate Streaming (ABR): ผู้ชมเลือกคุณภาพหรือ Auto
   - GPU-accelerated Encoding (H.264/H.265)
   - Keyframe Interval: 2 วินาที

3. **Package / จัดรูปแบบ**
   - **HLS (HTTP Live Streaming):** รองรับทุก Device (Latency ~10s)
   - **LL-HLS (Low-Latency HLS):** Latency ~3-5s
   - **DASH:** สำหรับ Android/Web
   - **WebRTC:** Ultra-Low Latency (< 1s) สำหรับ Interactive Stream

4. **CDN Distribution / กระจายผ่าน CDN**
   - กระจายไปยัง Edge Server หลายภูมิภาค
   - Geo-routing: ส่งผู้ชมไปยัง Edge ที่ใกล้ที่สุด
   - Cache Segments ที่ Edge เพื่อลด Origin Load
   - รองรับ Surge (ผู้ชมเพิ่มขึ้นกะทันหัน)

5. **Stream Health Monitoring / ตรวจสอบสุขภาพ Stream**
   - ตรวจสอบ Bitrate, Frame Rate, Frame Drop
   - แจ้งเตือน Streamer เมื่อคุณภาพต่ำ
   - Auto-reconnect ถ้า Connection หลุด
   - แสดง Viewer Count แบบ Real-time

---

### 3. Viewer Experience Flow / Flow ประสบการณ์ผู้ชม

```
┌─────────────────┐
│  Viewer Opens   │
│  App / Website  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Browse Live    │
│  Directory      │
│  - Featured     │
│  - Categories   │
│  - Recommended  │
│  - Following    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Stream  │
│  (Click/Tap)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Load Player    │
│  - Connect CDN  │
│  - Auto Quality │
│  - Buffer       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Watching       │
│  Stream         │
│                 │
│  ┌───────────┐  │
│  │ Video     │  │
│  │ Player    │  │
│  │           │  │
│  │ [Quality] │  │
│  │ [Volume]  │  │
│  │ [Full-    │  │
│  │  screen]  │  │
│  └───────────┘  │
│  ┌───────────┐  │
│  │ Live Chat │  │
│  │ Panel     │  │
│  └───────────┘  │
└────────┬────────┘
         │
    ┌────┼────────────┐
    │    │             │
    ▼    ▼             ▼
┌──────┐┌──────┐ ┌──────────┐
│Chat  ││Follow││ │Donate /  │
│      ││Sub-  ││ │Super Chat│
│      ││scribe││ │          │
└──────┘└──────┘ └──────────┘
```

**ขั้นตอนการทำงาน:**

1. **Browse Live Directory / เรียกดูรายการ Live**
   - แสดง Featured Streams (แนะนำ)
   - แบ่งตามหมวดหมู่ (Gaming, Music, Talk ฯลฯ)
   - แสดง Recommended ตาม Algorithm (ดูจาก Viewing History)
   - แสดง Following (ช่องที่ติดตาม กำลัง Live)

2. **Load Player / โหลดตัวเล่น**
   - เชื่อมต่อ CDN Edge ที่ใกล้ที่สุด
   - Auto Quality Selection ตาม Bandwidth
   - Buffer 2-3 Segments ก่อนเริ่มเล่น
   - Time-to-First-Frame: < 2 วินาที

3. **Watching Experience / ประสบการณ์การดู**
   - Video Player พร้อมควบคุมคุณภาพ, เสียง, เต็มจอ
   - Live Chat Panel (ข้างหรือด้านล่าง)
   - Streamer Info (ชื่อช่อง, หมวดหมู่, Viewer Count)
   - ปุ่ม Follow, Subscribe, Donate

4. **Quality Selection / เลือกคุณภาพ**
   - Auto (แนะนำ): ปรับตาม Bandwidth อัตโนมัติ
   - Manual: 1080p, 720p, 480p, 360p
   - Low-Latency Mode (ลด Buffer เพื่อ Latency ต่ำ)

---

### 4. Live Chat / Interaction Flow / Flow แชทสดและ Interaction

```
┌─────────────────┐
│  Viewer Types   │
│  Message        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Content        │
│  Filter         │
│  - Spam         │
│  - Profanity    │
│  - Links        │
│  - Regex Rules  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Blocked│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Silent Block
   │              (User doesn't
   │               know)
   ▼
┌─────────────────┐
│  Check Chat     │
│  Rules          │
│  - Slow Mode    │
│    (X sec gap)  │
│  - Sub-Only     │
│  - Follower-    │
│    Only (X min) │
│  - Emote-Only   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Allow │  │Deny  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Show Rule
   │              Message
   ▼
┌─────────────────┐
│  Broadcast      │
│  Message to     │
│  All Viewers    │
│  (WebSocket)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Display in     │
│  Chat Panel     │
│  - Username     │
│  - Badge        │
│  - Emotes       │
│  - Text         │
└─────────────────┘
```

```
┌─────────────────────────────────────────┐
│         Moderation Actions              │
└────────────────┬────────────────────────┘
                 │
    ┌────────────┼────────────┐
    │            │            │
    ▼            ▼            ▼
┌──────────┐┌──────────┐┌──────────┐
│ Timeout  ││  Ban     ││ Delete   │
│ (X min)  ││ (Perm.)  ││ Message  │
└──────────┘└──────────┘└──────────┘

┌─────────────────────────────────────────┐
│         Bot Commands                    │
├─────────────────────────────────────────┤
│ !help     - Show commands               │
│ !uptime   - Stream duration             │
│ !schedule - Next stream schedule         │
│ !social   - Social media links           │
│ !song     - Current song playing         │
│ (Custom commands by Streamer)            │
└─────────────────────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Content Filter / กรองเนื้อหา**
   - กรอง Spam (ข้อความซ้ำ, Link spam)
   - กรองคำหยาบ (Profanity Filter ภาษาไทย + อังกฤษ)
   - กรอง Link (อนุญาตเฉพาะ Whitelist)
   - Regex Rules กำหนดเอง

2. **Chat Rules / กฎแชท**
   - **Slow Mode:** จำกัดส่งข้อความ 1 ครั้ง ทุก X วินาที
   - **Subscriber-Only:** เฉพาะ Subscriber ส่งข้อความได้
   - **Follower-Only:** ต้อง Follow ก่อน X นาทีถึงจะส่งได้
   - **Emote-Only:** ส่งได้เฉพาะ Emote

3. **Broadcast Message / กระจายข้อความ**
   - ส่งผ่าน WebSocket ไปยังผู้ชมทุกคน
   - แสดง Username, Badge (Sub/Mod/VIP), Emote
   - รองรับ 100,000+ Concurrent Chat Messages

4. **Moderation / การดูแล**
   - **Timeout:** ห้ามส่งข้อความชั่วคราว (1-60 นาที)
   - **Ban:** แบนถาวรจากแชท
   - **Delete Message:** ลบข้อความเฉพาะ
   - Moderator (Mod) สามารถดำเนินการแทน Streamer

5. **Bot Commands / คำสั่ง Bot**
   - Streamer สร้าง Custom Commands ได้
   - Built-in Commands: !help, !uptime, !schedule
   - Auto-reply ตาม Keyword

---

### 5. Donation / Super Chat Flow / Flow การบริจาค

```
┌─────────────────┐
│  Viewer Clicks  │
│  "Donate" /     │
│  "Super Chat"   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Amount  │
│  - Preset:      │
│    20/50/100/   │
│    500/1000 THB │
│  - Custom       │
│    Amount       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Write Message  │
│  (Optional,     │
│   Max 200 chars)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select         │
│  Animation      │
│  Effect         │
│  (Tier-based)   │
│  - ≥20: Text    │
│  - ≥100: GIF    │
│  - ≥500: Video  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Process        │
│  Payment        │
│  - Wallet       │
│  - Card         │
│  - PromptPay    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Success│ │Failed│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Show Error
   │
   ▼
┌─────────────────┐
│  Display on     │
│  Stream         │
│  - Alert Overlay│
│  - Sound Effect │
│  - Animation    │
│  - Chat Highlight│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update         │
│  Leaderboard    │
│  - Top Donators │
│  - Session Total│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Record for     │
│  Payout         │
│  - Streamer     │
│    Share (70-   │
│    80%)         │
│  - Platform     │
│    Cut (20-30%) │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Select Amount / เลือกจำนวนเงิน**
   - Preset: 20, 50, 100, 500, 1000 บาท
   - Custom Amount (ขั้นต่ำ 20 บาท)
   - แสดง Animation Preview ตามจำนวนเงิน

2. **Write Message / เขียนข้อความ**
   - ข้อความประกอบการบริจาค (ไม่บังคับ)
   - จำกัด 200 ตัวอักษร
   - ผ่าน Content Filter เหมือนแชทปกติ

3. **Animation Effect / เอฟเฟกต์**
   - **≥20 บาท:** ข้อความสี Highlight ในแชท
   - **≥100 บาท:** GIF Animation Overlay
   - **≥500 บาท:** Video Animation + Sound Effect
   - Streamer สามารถ Customize Alert ได้

4. **Process Payment / ประมวลผลการชำระเงิน**
   - รองรับ Wallet, บัตรเครดิต/เดบิต, PromptPay
   - Idempotency Key ป้องกัน Double Charge
   - Real-time Processing

5. **Display on Stream / แสดงบน Stream**
   - Alert Overlay ขึ้นบนหน้าจอ Stream
   - Sound Effect เมื่อมีการบริจาค
   - Highlight ในแชท
   - อัปเดต Leaderboard (Top Donators)

6. **Revenue Split / แบ่งรายได้**
   - Streamer ได้ 70-80% (ตาม Tier/Agreement)
   - Platform ได้ 20-30%
   - บันทึกสำหรับ Payout ตามรอบ

---

### 6. Subscription / Follow Flow / Flow การติดตามและสมัครสมาชิก

```
┌─────────────────────────────────────────┐
│         Follow (Free)                   │
└────────────────┬────────────────────────┘
                 │
                 ▼
┌─────────────────┐
│  Click "Follow" │
│  Button         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add to         │
│  Following List │
│  - Notify when  │
│    Live         │
│  - Show in Feed │
└─────────────────┘
```

```
┌─────────────────────────────────────────┐
│         Subscription (Paid)             │
└────────────────┬────────────────────────┘
                 │
                 ▼
┌─────────────────┐
│  Select         │
│  Subscription   │
│  Tier           │
└────────┬────────┘
         │
    ┌────┼────────────┐
    │    │             │
    ▼    ▼             ▼
┌──────┐┌──────┐ ┌──────────┐
│Tier 1││Tier 2│ │Tier 3    │
│99 THB││299   │ │599 THB   │
│/month││THB/mo│ │/month    │
└──┬───┘└──┬───┘ └──┬───────┘
   │       │        │
   └───┬───┘        │
       │    ┌───────┘
       ▼    ▼
┌─────────────────┐
│  Process        │
│  Payment        │
│  (Recurring)    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Success│ │Failed│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Show Error
   │
   ▼
┌─────────────────┐
│  Activate       │
│  Benefits:      │
│  - Ad-free      │
│  - Custom Emotes│
│  - Sub Badge    │
│  - Exclusive    │
│    Chat Color   │
│  - Sub-Only     │
│    Content      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auto-Renewal   │
│  Monthly        │
│  (Cancel        │
│   Anytime)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify         │
│  Streamer       │
│  "New Sub!"     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Follow (ฟรี) / ติดตาม**
   - กดปุ่ม Follow → เพิ่มในรายการติดตาม
   - ได้รับ Notification เมื่อช่องเริ่ม Live
   - แสดงในหน้า Following Feed
   - ไม่เสียค่าใช้จ่าย

2. **Subscription (เสียเงิน) / สมัครสมาชิก**
   - **Tier 1 (99 บาท/เดือน):** ไม่มีโฆษณา + Emote 5 ตัว + Badge
   - **Tier 2 (299 บาท/เดือน):** + Emote 10 ตัว + Exclusive Chat Color
   - **Tier 3 (599 บาท/เดือน):** + Emote 20 ตัว + Sub-Only Content + Priority Support

3. **Process Payment / ประมวลผลการชำระเงิน**
   - Recurring Payment (ตัดบัตรอัตโนมัติรายเดือน)
   - รองรับ Wallet, Card, PromptPay
   - ยกเลิกได้ตลอดเวลา (ใช้ได้จนสิ้นรอบ)

4. **Benefits / สิทธิประโยชน์**
   - ดู Stream แบบไม่มีโฆษณา
   - ใช้ Custom Emotes ในแชท
   - Badge ข้าง Username แสดงสถานะ Subscriber
   - เข้าถึง Sub-Only Content (VOD, Clips พิเศษ)

---

### 7. Stream Recording / VOD Flow / Flow การบันทึกและ VOD

```
┌─────────────────┐
│  Live Stream    │
│  In Progress    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auto-Record    │
│  (if enabled)   │
│  - Capture Full │
│    Stream       │
│  - Store Raw    │
│    Video        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Stream Ends    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Process to VOD │
│  - Transcode    │
│  - Generate     │
│    Thumbnails   │
│  - Extract      │
│    Audio        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auto-Generate  │
│  Chapters       │
│  - Based on     │
│    Chat Activity│
│  - Game Change  │
│  - Manual       │
│    Markers      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  VOD Available  │
│  on Channel     │
│  Page           │
└────────┬────────┘
         │
    ┌────┼────────────┐
    │    │             │
    ▼    ▼             ▼
┌──────┐┌──────┐ ┌──────────┐
│Watch ││Create│ │Create    │
│Full  ││High- │ │Clips     │
│VOD   ││lights│ │(30-60sec)│
└──────┘└──┬───┘ └──┬───────┘
           │        │
           ▼        ▼
       ┌─────────────────┐
       │  Share / Embed  │
       │  - Link         │
       │  - Social Media │
       │  - Embed Code   │
       └─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Auto-Record / บันทึกอัตโนมัติ**
   - บันทึก Stream ทั้งหมดตั้งแต่เริ่มจนจบ
   - เก็บ Raw Video ใน Object Storage (S3/MinIO)
   - Streamer เปิด/ปิดฟีเจอร์นี้ได้

2. **Process to VOD / แปลงเป็น VOD**
   - Transcode เป็นหลายคุณภาพ (1080p, 720p, 480p)
   - สร้าง Thumbnail อัตโนมัติ (จากช่วงที่ Viewer เยอะ)
   - Extract Audio Track (สำหรับ Podcast-style Content)
   - ใช้เวลาประมาณ 1-2 เท่าของความยาว Stream

3. **Auto-Generate Chapters / สร้าง Chapters อัตโนมัติ**
   - วิเคราะห์จาก Chat Activity (ช่วงที่คนแชทเยอะ = ช่วงน่าสนใจ)
   - ตรวจจับการเปลี่ยนเกม/หัวข้อ
   - Streamer ทำ Manual Markers ระหว่าง Live ได้

4. **Highlights & Clips / ไฮไลท์และคลิป**
   - **Highlights:** Streamer ตัดช่วงสำคัญจาก VOD
   - **Clips:** ผู้ชมตัดคลิปสั้น 30-60 วินาที
   - แชร์ผ่าน Link, Social Media, Embed Code

---

### 8. Monetization Flow / Flow การสร้างรายได้

```
┌─────────────────────────────────────────────────┐
│              Revenue Sources                    │
├──────────┬──────────┬──────────┬────────────────┤
│  Ad      │  Sub-    │ Donation │  Sponsor       │
│  Revenue │  scription│         │  Integration   │
├──────────┼──────────┼──────────┼────────────────┤
│ Pre-roll │ Tier 1-3 │ Super   │ Brand Deal     │
│ Mid-roll │ Monthly  │ Chat    │ Product        │
│ Display  │ Recurring│ Gift    │ Placement      │
└──────┬───┴──────┬───┴──────┬──┴────────┬───────┘
       │          │          │           │
       └──────┬───┘          │           │
              │     ┌────────┘           │
              ▼     ▼                    ▼
┌─────────────────────────────────────────┐
│         Revenue Aggregation             │
│                                         │
│  Total = Ad + Sub + Donation + Sponsor  │
│  Platform Cut = 20-30%                  │
│  Streamer Share = 70-80%                │
└────────────────┬────────────────────────┘
                 │
                 ▼
┌─────────────────┐
│  Payout         │
│  Schedule       │
│  - Monthly      │
│  - Min Threshold│
│    (1,000 THB)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  - Gross Revenue│
│  - Platform Fee │
│  - Tax (WHT)    │
│  - Net Payout   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Transfer to    │
│  Streamer       │
│  Bank Account   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Payout    │
│  Statement      │
│  + Tax Invoice  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Ad Revenue / รายได้จากโฆษณา**
   - **Pre-roll:** โฆษณาก่อนเริ่มดู (5-15 วินาที)
   - **Mid-roll:** โฆษณาระหว่าง Stream (Streamer กำหนดจุดเอง)
   - **Display Ads:** โฆษณา Banner บนหน้า Stream
   - Revenue Share: Streamer 55% / Platform 45%

2. **Subscription Revenue / รายได้จากสมาชิก**
   - Tier 1-3 รายเดือน
   - Revenue Share: Streamer 70% / Platform 30%
   - Recurring Payment (ตัดอัตโนมัติ)

3. **Donation Revenue / รายได้จากบริจาค**
   - Super Chat, Gifts, Direct Donation
   - Revenue Share: Streamer 80% / Platform 20%

4. **Sponsor Integration / รายได้จากผู้สนับสนุน**
   - Brand Deal: ตกลงนอกระบบ, Platform อำนวยความสะดวก
   - Product Placement: แสดงสินค้าระหว่าง Stream
   - Affiliate Link: ลิงก์ซื้อสินค้า + Commission

5. **Payout / การจ่ายเงิน**
   - รอบจ่าย: รายเดือน (สิ้นเดือน)
   - ขั้นต่ำ: 1,000 บาท (ยอดไม่ถึงสะสมไปเดือนถัดไป)
   - หัก Withholding Tax (WHT) ตามกฎหมาย
   - โอนเข้าบัญชีธนาคาร + ส่ง Statement

---

### 9. Stream Analytics Flow / Flow การวิเคราะห์ข้อมูล

```
┌─────────────────────────────────────────────────┐
│              Data Collection                    │
├──────────┬──────────┬──────────┬────────────────┤
│  Viewer  │  Chat    │ Revenue  │  Stream        │
│  Events  │  Events  │ Events   │  Health        │
├──────────┼──────────┼──────────┼────────────────┤
│ Join/    │ Messages │ Donation │ Bitrate        │
│ Leave    │ Emotes   │ Sub      │ Frame Drop     │
│ Duration │ Commands │ Ad View  │ Buffer Rate    │
└──────┬───┴──────┬───┴──────┬──┴────────┬───────┘
       │          │          │           │
       └──────┬───┘          │           │
              │     ┌────────┘           │
              ▼     ▼                    ▼
┌─────────────────────────────────────────┐
│         Analytics Pipeline              │
│  - Real-time: Stream Processing         │
│  - Batch: Daily Aggregation             │
└────────────────┬────────────────────────┘
                 │
                 ▼
┌─────────────────┐
│  Streamer       │
│  Dashboard      │
│                 │
│  ┌────────────┐ │
│  │ Live Stats │ │
│  │ - Current  │ │
│  │   Viewers  │ │
│  │ - Peak     │ │
│  │   Viewers  │ │
│  │ - Chat/min │ │
│  │ - Revenue  │ │
│  └────────────┘ │
│                 │
│  ┌────────────┐ │
│  │ Historical │ │
│  │ - Avg View │ │
│  │ - Retention│ │
│  │ - Growth   │ │
│  │ - Revenue  │ │
│  │   Trends   │ │
│  └────────────┘ │
│                 │
│  ┌────────────┐ │
│  │ Audience   │ │
│  │ - Demo-    │ │
│  │   graphics │ │
│  │ - Geo      │ │
│  │ - Device   │ │
│  │ - Peak     │ │
│  │   Hours    │ │
│  └────────────┘ │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Data Collection / เก็บข้อมูล**
   - **Viewer Events:** Join, Leave, Duration, Quality Changes
   - **Chat Events:** Messages, Emotes, Commands, Reports
   - **Revenue Events:** Donations, Subscriptions, Ad Impressions
   - **Stream Health:** Bitrate, Frame Drop, Buffer Rate

2. **Analytics Pipeline / ระบบวิเคราะห์**
   - **Real-time:** Stream Processing (Apache Kafka + Flink)
   - **Batch:** Daily Aggregation (ข้อมูลสรุปรายวัน)
   - เก็บใน Time-series Database (InfluxDB)

3. **Live Stats / สถิติ Real-time**
   - จำนวนผู้ชมปัจจุบัน (Current Viewers)
   - จำนวนผู้ชมสูงสุด (Peak Concurrent Viewers)
   - อัตราแชทต่อนาที (Chat Messages per Minute)
   - รายได้ระหว่าง Stream

4. **Historical Analytics / สถิติย้อนหลัง**
   - ผู้ชมเฉลี่ยต่อ Stream
   - Viewer Retention (ดูจนจบกี่ %)
   - Growth Rate (Followers, Subscribers)
   - Revenue Trends (แนวโน้มรายได้)

5. **Audience Insights / ข้อมูลผู้ชม**
   - Demographics (อายุ, เพศ)
   - Geography (จังหวัด, ประเทศ)
   - Device (Mobile vs Desktop, Browser)
   - Peak Hours (ช่วงเวลาที่ผู้ชมเยอะ)

---

## 📌 Notes / หมายเหตุสำคัญ

### Low-Latency / ความหน่วงต่ำ

- **Standard HLS:** Latency ~10-15 วินาที (เหมาะกับ Content ทั่วไป)
- **LL-HLS (Low-Latency HLS):** Latency ~3-5 วินาที (Apple Standard)
- **WebRTC:** Latency < 1 วินาที (เหมาะกับ Interactive Stream, Auction)
- เลือก Protocol ตาม Use Case และจำนวนผู้ชม

### CDN / การกระจายสัญญาณ

- ใช้ Multi-CDN Strategy (CloudFlare, AWS CloudFront, Akamai)
- Edge Server ในหลายภูมิภาค (Asia, US, EU)
- Geo-routing: ส่งผู้ชมไปยัง Edge ที่ใกล้ที่สุด
- Auto-scaling ตาม Viewer Count

### Content Moderation / การดูแลเนื้อหา

- **AI-based:** ตรวจจับเนื้อหาไม่เหมาะสมแบบ Real-time (Video + Audio)
- **Chat Filter:** กรองคำหยาบ, Spam, Link ในแชท
- **Report System:** ผู้ชมรายงานเนื้อหาไม่เหมาะสม
- **DMCA:** ตรวจจับ Copyright Music/Video
- **Human Review:** ทีม Trust & Safety ตรวจสอบ Report

### Scalability / ความสามารถในการขยายตัว

- **Concurrent Viewers:** รองรับ 1,000,000+ Viewers ต่อ Stream
- **Concurrent Streams:** รองรับ 10,000+ Streams พร้อมกัน
- **Chat:** รองรับ 100,000+ Messages/sec (per Stream)
- Microservice Architecture + Kubernetes
- Auto-scaling ตาม Load

### Integration / การเชื่อมต่อ

- **OBS/Streamlabs:** RTMP/RTMPS Ingest
- **Social Media:** Share to Facebook, Twitter, YouTube
- **Payment:** Wallet, Card, PromptPay
- **Analytics:** Google Analytics, Custom Dashboard
- **CDN:** CloudFlare, AWS CloudFront, Akamai
- **Storage:** AWS S3 / MinIO สำหรับ VOD
