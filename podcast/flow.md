# Podcast System Flow / Flow ระบบพอดแคสต์

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบพอดแคสต์ ครอบคลุมกระบวนการตั้งแต่การอัปโหลดตอน การสร้าง RSS การกระจายเสียง จนถึงการสร้างรายได้และ Transcription

---

## 🔄 Core Flows / Flow หลัก

### 1. Episode Upload Flow / Flow การอัปโหลดตอน

```
┌─────────────────┐
│  Creator        │
│  Uploads Audio  │
│  File           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Format         │
│  (MP3/M4A/WAV)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Audio          │
│  Processing     │
│  (Normalize/    │
│   Compress)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Enter Episode  │
│  Metadata       │
│  (Title/Desc/   │
│   Show Notes)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Upload Cover   │
│  Art            │
│  (Episode-      │
│   specific)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Publish    │
│  Date           │
│  (Now/Schedule) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review &       │
│  Publish        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Upload Audio / อัปโหลดไฟล์เสียง**
   - อัปโหลด MP3, M4A, WAV, FLAC
   - จำกัดขนาด (เช่น 200 MB)
   - Drag & Drop หรือ Browse

2. **Validate Format / ตรวจสอบรูปแบบ**
   - ตรวจสอบ File Format & Codec
   - ตรวจสอบ Bitrate (≥ 128 kbps Recommended)
   - ตรวจสอบ Sample Rate (44.1 kHz)

3. **Audio Processing / ประมวลผลเสียง**
   - Loudness Normalization (-16 LUFS สำหรับ Mono)
   - Compression (ถ้า Dynamic Range กว้างเกิน)
   - สร้าง Multiple Bitrates (64, 128, 256 kbps)
   - Generate Waveform Preview

4. **Episode Metadata / ข้อมูล Episode**
   - Title (ชื่อตอน)
   - Description / Show Notes (Markdown/HTML)
   - Season Number + Episode Number
   - Tags / Categories
   - Explicit Content Flag

5. **Cover Art / ภาพปก**
   - Episode Cover (3000×3000 px, JPEG/PNG)
   - ถ้าไม่มี ► ใช้ Podcast Cover
   - ตรวจสอบ Apple Podcasts Requirements

6. **Set Publish Date / กำหนดวันเผยแพร่**
   - Publish Now: เผยแพร่ทันที
   - Schedule: ตั้งวันเวลาล่วงหน้า
   - Draft: บันทึกแบบร่าง

---

### 2. RSS Feed Generation Flow / Flow การสร้าง RSS Feed

```
┌─────────────────┐
│  Episode        │
│  Published      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  RSS XML        │
│  (Podcast 2.0)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Include        │
│  Podcast        │
│  Metadata       │
│  (iTunes Tags)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Include        │
│  Episode        │
│  Enclosure      │
│  (Audio URL)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  RSS Feed       │
│  (W3C/Apple)    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Error │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Fix & Regenerate
   │
   ▼
┌─────────────────┐
│  Deploy to      │
│  CDN            │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Ping           │
│  Directories    │
│  (Apple/Spotify)│
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Episode Published / ตอนเผยแพร่**
   - Trigger RSS Regeneration
   - รวบรวมข้อมูลทุก Episode
   - เรียงตาม Publication Date (ใหม่สุดก่อน)

2. **Generate RSS XML / สร้าง RSS**
   - สร้าง XML ตามมาตรฐาน RSS 2.0
   - ใส่ Podcast Namespace (iTunes, Podcast 2.0)
   - ใส่ Channel Info (Title, Author, Description)

3. **Include Podcast Metadata / ใส่ Metadata**
   - `<itunes:author>`, `<itunes:category>`
   - `<itunes:image>` (Podcast Cover)
   - `<itunes:explicit>`, `<itunes:type>`
   - `<podcast:funding>`, `<podcast:chapters>`

4. **Include Episode Enclosure / ใส่ไฟล์เสียง**
   - `<enclosure url="" length="" type="audio/mpeg" />`
   - `<itunes:duration>` (ความยาว)
   - `<itunes:episode>`, `<itunes:season>`

5. **Validate / ตรวจสอบ**
   - W3C RSS Validator
   - Apple Podcasts Feed Validator
   - Spotify Feed Requirements

6. **Deploy & Ping / เผยแพร่และแจ้ง**
   - อัปโหลด RSS ไป CDN
   - WebSub/PubSubHubbub Ping
   - แจ้ง Apple Podcasts, Spotify, Google Podcasts

---

### 3. Distribution Flow / Flow การกระจาย

```
┌─────────────────┐
│  RSS Feed       │
│  Updated        │
└────────┬────────┘
         │
    ┌────┴──────────────────┐
    │       │       │       │
    ▼       ▼       ▼       ▼
┌──────┐┌──────┐┌──────┐┌──────┐
│Apple ││Spotify││Google││Others│
│Podcast││      ││Podcast││(Stitcher│
│      ││      ││      ││ etc) │
└──┬───┘└──┬───┘└──┬───┘└──┬───┘
   │       │       │       │
   └───────┴───────┴───┬───┘
                       │
                       ▼
┌─────────────────┐
│  Platforms      │
│  Crawl RSS      │
│  & Update       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Episode        │
│  Available on   │
│  All Platforms  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Push           │
│  Notification   │
│  to Subscribers │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **RSS Updated / อัปเดต RSS**
   - RSS Feed มีตอนใหม่
   - Ping ไปทุก Directory
   - WebSub Notification

2. **Platform Distribution / กระจายไปแพลตฟอร์ม**
   - Apple Podcasts: Crawl ทุก 24 ชม. (หรือเร็วกว่าเมื่อ Ping)
   - Spotify: ผ่าน Spotify for Podcasters
   - Google Podcasts: Google Crawl
   - Others: Stitcher, Overcast, Pocket Casts

3. **Platform Crawl / แพลตฟอร์มดึงข้อมูล**
   - ดึง RSS Feed
   - Parse Episode Data
   - ดาวน์โหลด Audio File ไป CDN ของตัวเอง

4. **Available on Platforms / พร้อมบนทุกแพลตฟอร์ม**
   - แสดง Episode ใหม่
   - อัปเดต Episode List
   - ใช้เวลา 1-24 ชม. (ขึ้นกับแพลตฟอร์ม)

5. **Notify Subscribers / แจ้ง Subscriber**
   - Push Notification (Mobile App)
   - Email Notification (ถ้าเปิดไว้)
   - Badge Update on App Icon

---

### 4. Playback Flow / Flow การเล่นเสียง

```
┌─────────────────┐
│  User Selects   │
│  Episode        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Load Player    │
│  & Audio Stream │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Buffer &       │
│  Start Playback │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Player         │
│  Controls       │
│  (Play/Pause/   │
│   Skip/Speed)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Track          │
│  Listening      │
│  Progress       │
│  (Resume Later) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Episode        │
│  Complete       │
│  ► Auto Next    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Select Episode / เลือกตอน**
   - เลือกจาก Podcast Page
   - เลือกจาก Queue/Playlist
   - Resume จากจุดที่หยุดฟัง

2. **Load & Stream / โหลดและ Stream**
   - Stream จาก CDN (ไม่ต้องดาวน์โหลดทั้งหมด)
   - Adaptive Bitrate (ปรับตาม Network)
   - Offline Download (ดาวน์โหลดไว้ฟังออฟไลน์)

3. **Playback / เล่นเสียง**
   - Buffer 5-10 วินาที ก่อนเริ่ม
   - Background Playback (ฟังขณะทำอย่างอื่น)
   - Lock Screen Controls

4. **Player Controls / ปุ่มควบคุม**
   - Play / Pause
   - Skip Forward/Back (15/30 วินาที)
   - Playback Speed (0.5x, 1x, 1.5x, 2x)
   - Sleep Timer
   - Chapter Navigation (ถ้ามี)

5. **Track Progress / บันทึกความก้าวหน้า**
   - บันทึก Playback Position
   - Sync ระหว่าง Devices
   - Mark as Played/Unplayed

6. **Auto Next / เล่นตอนถัดไป**
   - Auto-play Episode ถัดไป
   - ตาม Queue/Playlist Order
   - แจ้ง "Up Next" Notification

---

### 5. Subscription Flow / Flow การติดตาม

```
┌─────────────────┐
│  User Discovers │
│  Podcast        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  View Podcast   │
│  Page           │
│  (Episodes/     │
│   About/Reviews)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Click          │
│  "Subscribe" /  │
│  "Follow"       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add to         │
│  Library        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auto-download  │
│  New Episodes   │
│  (if enabled)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Receive        │
│  Notifications  │
│  on New         │
│  Episodes       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Discover / ค้นพบ Podcast**
   - ค้นหาใน App
   - Recommendations จาก Algorithm
   - แชร์จากเพื่อน / Social Media

2. **View Podcast Page / ดูหน้า Podcast**
   - ดูรายการ Episodes
   - อ่าน About / Description
   - ดู Reviews & Ratings
   - ฟัง Trailer (ถ้ามี)

3. **Subscribe / ติดตาม**
   - กดปุ่ม Subscribe/Follow
   - เพิ่มเข้า Library
   - อัปเดต Subscriber Count

4. **Auto-download / ดาวน์โหลดอัตโนมัติ**
   - ดาวน์โหลดตอนใหม่อัตโนมัติ
   - ตั้งค่า Wi-Fi Only
   - จำกัดจำนวน (เช่น เก็บ 5 ตอนล่าสุด)

5. **Notifications / แจ้งเตือน**
   - Push Notification เมื่อมีตอนใหม่
   - Badge Count อัปเดต
   - Email Digest (รายสัปดาห์)

---

### 6. Analytics Flow / Flow การวิเคราะห์

```
┌─────────────────┐
│  Collect        │
│  Listening      │
│  Events         │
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
│  Calculate      │
│  Key Metrics    │
│  (Downloads/    │
│   Listens/      │
│   Retention)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Audience       │
│  Demographics   │
│  (Age/Location/ │
│   Device)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Display        │
│  Dashboard      │
│  (Creator       │
│   Studio)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Export         │
│  Reports        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Collect Events / เก็บ Events**
   - Download Event (IAB Compliant)
   - Play Event, Pause Event
   - Seek Event, Complete Event
   - Byte-range Request Analysis

2. **Process & Aggregate / ประมวลผล**
   - Deduplicate Downloads (IAB 2.0 Guidelines)
   - Aggregate by Episode, Date, Platform
   - Filter Bots/Crawlers

3. **Key Metrics / ตัวชี้วัดหลัก**
   - Total Downloads / Unique Listeners
   - Average Listen Duration
   - Completion Rate (% ฟังจนจบ)
   - Episode Performance Comparison

4. **Audience Demographics / ข้อมูลผู้ฟัง**
   - Geographic Distribution (Country/City)
   - Listening App (Apple, Spotify, etc.)
   - Device Type (iOS, Android, Desktop)
   - Listening Time (เช้า/กลางวัน/กลางคืน)

5. **Dashboard / แสดง Dashboard**
   - Trend Graph (7 วัน, 30 วัน, 1 ปี)
   - Top Episodes Ranking
   - Subscriber Growth
   - Revenue (ถ้ามี Monetization)

6. **Export / ส่งออกรายงาน**
   - CSV/PDF Export
   - API สำหรับ Third-party Tools
   - Sponsor Report (สำหรับส่งผู้สนับสนุน)

---

### 7. Monetization Flow / Flow การสร้างรายได้

```
┌─────────────────┐
│  Creator        │
│  Enables        │
│  Monetization   │
└────────┬────────┘
         │
    ┌────┴──────────────┐
    │       │       │   │
    ▼       ▼       ▼   ▼
┌──────┐┌──────┐┌──────┐┌──────┐
│Ads / ││Paid  ││Donor-││Merch │
│Sponsor││Sub   ││ation ││      │
└──┬───┘└──┬───┘└──┬───┘└──┬───┘
   │       │       │       │
   └───────┴───────┴───┬───┘
                       │
                       ▼
┌─────────────────┐
│  Track Revenue  │
│  & Payouts      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Monthly        │
│  Payment to     │
│  Creator        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Enable Monetization / เปิดการสร้างรายได้**
   - ตั้งค่า Payment Info (บัญชีธนาคาร)
   - ยอมรับ Monetization Agreement
   - เลือกรูปแบบรายได้

2. **Ads / Sponsorship / โฆษณา**
   - Pre-roll (ก่อนเริ่มตอน)
   - Mid-roll (กลางตอน)
   - Post-roll (ท้ายตอน)
   - Dynamic Ad Insertion (DAI)
   - Host-read Ads (อ่านเอง)

3. **Paid Subscription / สมาชิกแบบจ่ายเงิน**
   - Exclusive Episodes (ตอนพิเศษ)
   - Ad-free Listening
   - Early Access
   - Bonus Content

4. **Donations / บริจาค**
   - Listener Support (เช่น Buy Me a Coffee)
   - Patreon Integration
   - Platform Tipping

5. **Track Revenue / ติดตามรายได้**
   - Ad Revenue (CPM-based)
   - Subscription Revenue
   - Donation Revenue
   - Monthly Statement

6. **Payout / จ่ายเงินให้ Creator**
   - คำนวณ Net Revenue (หลังหัก Platform Fee)
   - จ่ายรายเดือน
   - Minimum Payout Threshold

---

### 8. Transcription Flow / Flow การถอดเสียงเป็นข้อความ

```
┌─────────────────┐
│  Episode Audio  │
│  Uploaded       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send to        │
│  Speech-to-Text │
│  Engine         │
│  (Whisper/      │
│   Google STT)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate Raw   │
│  Transcript     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Speaker        │
│  Diarization    │
│  (Who said what)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review &       │
│  Edit           │
│  (Creator)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Publish        │
│  Transcript     │
│  with Episode   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Index for      │
│  Search (SEO)   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Audio Uploaded / อัปโหลดเสียง**
   - Trigger Transcription Pipeline
   - ส่งไฟล์เสียงไป STT Engine
   - รองรับ Multi-language

2. **Speech-to-Text / แปลงเสียงเป็นข้อความ**
   - ใช้ Whisper (OpenAI) หรือ Google STT
   - ตรวจจับภาษาอัตโนมัติ
   - Timestamp ทุกประโยค

3. **Raw Transcript / ข้อความดิบ**
   - ข้อความพร้อม Timestamp
   - ตัดเป็น Paragraph
   - ระบุ Confidence Score

4. **Speaker Diarization / แยกผู้พูด**
   - ระบุ Speaker 1, Speaker 2, ...
   - Label ชื่อผู้พูด (Manual Map)
   - ใช้สำหรับ Interview / Multi-host

5. **Review & Edit / ทบทวนและแก้ไข**
   - Creator ตรวจสอบความถูกต้อง
   - แก้ไขชื่อเฉพาะ (Proper Nouns)
   - แก้ไขข้อความที่แปลงผิด

6. **Publish Transcript / เผยแพร่**
   - แสดงพร้อม Episode
   - Click-to-seek (คลิกข้อความ ► กระโดดไปจุดนั้น)
   - Download as TXT/SRT

7. **Index for Search / สร้าง Index สำหรับค้นหา**
   - Full-text Search ข้าม Episode
   - SEO (Google ค้นหาเจอ)
   - เพิ่ม Accessibility (ผู้บกพร่องทางการได้ยิน)

---

## 📝 Notes / หมายเหตุ

### Podcast Standards / มาตรฐานพอดแคสต์

- RSS 2.0 + iTunes Namespace
- Podcast 2.0 Namespace (Chapters, Transcripts, Funding)
- IAB Podcast Measurement 2.0 (Download Counting)
- ID3 Tags สำหรับ MP3 Metadata

### Platform Requirements / ข้อกำหนดแพลตฟอร์ม

- Apple Podcasts: RSS Feed, 3000×3000 Cover Art
- Spotify: ผ่าน Spotify for Podcasters หรือ RSS
- Google Podcasts: RSS + Google Search Console

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- CDN สำหรับ Audio Delivery (Multi-region)
- Adaptive Streaming สำหรับ Low Bandwidth
- Audio Processing: Background Job Queue
- RSS Cache (Regenerate เมื่อมีการเปลี่ยนแปลง)

### Security Considerations / ข้อควรพิจารณาด้านความปลอดภัย

- ปกป้อง RSS Feed จาก Scraping
- DRM สำหรับ Premium Content
- DMCA Takedown Process
- PDPA Compliance สำหรับ Listener Data

---

**Last Updated:** February 24, 2026
