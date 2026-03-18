# Music Streaming System Flow / Flow ระบบสตรีมเพลง

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบสตรีมเพลง (Music Streaming System) ครอบคลุมกระบวนการสำคัญต่างๆ ตั้งแต่การอัปโหลดเพลง, การจัดการแคตตาล็อก, การเล่นเพลง, การจัดการ Playlist, การค้นหาและแนะนำเพลง, การดาวน์โหลดออฟไลน์, การคำนวณค่าลิขสิทธิ์ และระบบสมาชิก

---

## 🔄 Core Flows / Flow หลัก

### 1. Song Upload & Ingestion Flow / Flow การอัปโหลดและนำเข้าเพลง

```
┌─────────────────┐
│  Artist Upload   │
│  Audio File      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate File  │
│  Format & Size  │
│  (WAV/FLAC/MP3) │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Reject with Error Message
   │
   ▼
┌─────────────────┐
│  Audio          │
│  Transcoding    │
│  (AAC/FLAC/Opus)│
│  Multi-bitrate  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Extract &      │
│  Input Metadata │
│  (Title/Artist/ │
│   Genre/BPM)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Upload Album   │
│  Art & Lyrics   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Quality Check  │
│  (Audio Level/  │
│   Clipping/     │
│   Silence)      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Return for Re-upload
   │
   ▼
┌─────────────────┐
│  Copyright      │
│  Fingerprint    │
│  (ContentID)    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Clean │  │Duplicate │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Flag for Review
   │
   ▼
┌─────────────────┐
│  DRM Encrypt    │
│  & Store to CDN │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Publish to     │
│  Catalog        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Artist Upload Audio File / ศิลปินอัปโหลดไฟล์เสียง**
   - ศิลปินหรือค่ายเพลงอัปโหลดไฟล์ผ่าน Artist Portal
   - รองรับฟอร์แมต WAV, FLAC, AIFF (Lossless)
   - จำกัดขนาดไฟล์สูงสุด (เช่น 250MB ต่อแทร็ก)

2. **Validate File Format & Size / ตรวจสอบรูปแบบและขนาดไฟล์**
   - ตรวจสอบว่าเป็น Audio format ที่รองรับ
   - ตรวจสอบ Bit Depth (16-bit / 24-bit)
   - ตรวจสอบ Sample Rate (44.1kHz / 48kHz / 96kHz)
   - ปฏิเสธไฟล์ที่ไม่ผ่านเกณฑ์พร้อม Error Message

3. **Audio Transcoding / แปลงไฟล์เสียง**
   - แปลงเป็นหลาย Codec: AAC (128/256kbps), Opus (96/160kbps), FLAC (Lossless)
   - สร้าง Multi-bitrate variants สำหรับ Adaptive Streaming
   - เก็บไฟล์ต้นฉบับ (Master Copy) ไว้เป็น Archive

4. **Extract & Input Metadata / ดึงและกรอก Metadata**
   - ดึง Metadata จากไฟล์ (ID3 Tags)
   - กรอกข้อมูลเพิ่มเติม: ชื่อเพลง, ศิลปิน, อัลบั้ม, แนวเพลง, BPM, ISRC Code
   - ตรวจสอบความครบถ้วนของ Metadata

5. **Upload Album Art & Lyrics / อัปโหลดปกอัลบั้มและเนื้อเพลง**
   - อัปโหลดรูปปกอัลบั้ม (ขั้นต่ำ 3000x3000px, JPEG/PNG)
   - อัปโหลดเนื้อเพลง (LRC format สำหรับ Synced Lyrics)
   - สร้าง Thumbnail หลายขนาดสำหรับแต่ละ Context

6. **Quality Check / ตรวจสอบคุณภาพ**
   - วิเคราะห์ Audio Level (Loudness, LUFS)
   - ตรวจจับ Clipping, Distortion, Silence ผิดปกติ
   - ตรวจสอบ Audio Fingerprint ซ้ำกับเพลงที่มีอยู่แล้ว (ContentID)

7. **DRM Encrypt & Store to CDN / เข้ารหัส DRM และจัดเก็บ**
   - เข้ารหัสด้วย DRM (Widevine / FairPlay)
   - อัปโหลดไปยัง CDN หลายภูมิภาค
   - สร้าง Manifest file สำหรับ Adaptive Streaming

8. **Publish to Catalog / เผยแพร่สู่แคตตาล็อก**
   - ตั้งค่าวันที่เผยแพร่ (Release Date)
   - อัปเดต Search Index
   - แจ้งเตือนผู้ติดตามศิลปิน

---

### 2. Music Catalog Flow / Flow การจัดการแคตตาล็อกเพลง

```
┌─────────────────┐
│  Create Album   │
│  or Single      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Album      │
│  Metadata       │
│  (Title/Type/   │
│   Release Date) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add Tracks     │
│  (Track Listing │
│   & Order)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign Genre   │
│  & Sub-genre    │
│  (Tags/Mood)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Link Artist    │
│  & Label        │
│  (Primary/      │
│   Featured/     │
│   Composer)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Release    │
│  Date & Region  │
│  Availability   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review &       │
│  Approve        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Approve│  │Reject   │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Return with Feedback
   │
   ▼
┌─────────────────┐
│  Schedule or    │
│  Publish to     │
│  Catalog        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Album or Single / สร้างอัลบั้มหรือซิงเกิล**
   - เลือกประเภท: Album, EP, Single, Compilation
   - กำหนด UPC (Universal Product Code) สำหรับอัลบั้ม
   - กำหนด ISRC (International Standard Recording Code) สำหรับแต่ละแทร็ก

2. **Set Album Metadata / กำหนด Metadata อัลบั้ม**
   - ชื่ออัลบั้ม, คำอธิบาย, ภาษา
   - ประเภท (Studio Album / Live / Remix / Soundtrack)
   - Copyright Notice, Production Year
   - Parental Advisory (Explicit / Clean)

3. **Add Tracks / เพิ่มแทร็ก**
   - เพิ่มเพลงตามลำดับ (Track Number)
   - กำหนดเพลงที่ Disc ไหน (สำหรับ Multi-disc Album)
   - ตั้ง Duration, Preview Clip (30 วินาที)

4. **Assign Genre & Sub-genre / กำหนดแนวเพลง**
   - เลือก Primary Genre (Pop, Rock, Hip-Hop, Electronic ฯลฯ)
   - เลือก Sub-genre (Indie Rock, Tropical House ฯลฯ)
   - เพิ่ม Tags: Mood (Happy, Sad, Energetic), Activity (Workout, Study)

5. **Link Artist & Label / เชื่อมโยงศิลปินและค่ายเพลง**
   - กำหนด Primary Artist, Featured Artist
   - กำหนด Songwriter, Composer, Producer
   - เชื่อมโยง Record Label
   - กำหนดสัดส่วนลิขสิทธิ์ (Royalty Split)

6. **Set Release Date & Region / กำหนดวันที่เผยแพร่**
   - ตั้งวันที่วางจำหน่าย (ล่วงหน้าหรือทันที)
   - กำหนดภูมิภาคที่เผยแพร่ (Worldwide / Specific Countries)
   - ตั้ง Pre-save / Pre-add สำหรับ Marketing

7. **Review & Approve / ตรวจสอบและอนุมัติ**
   - ทีม Content Review ตรวจสอบความครบถ้วน
   - ตรวจสอบ Copyright Compliance
   - อนุมัติหรือส่งกลับแก้ไข

8. **Schedule or Publish / ตั้งเวลาหรือเผยแพร่**
   - เผยแพร่ทันทีหรือตามเวลาที่กำหนด
   - อัปเดต Catalog Index สำหรับ Search
   - แจ้งเตือน Algorithm สำหรับ Recommendation

---

### 3. Music Playback Flow / Flow การเล่นเพลง

```
┌─────────────────┐
│  User Selects   │
│  Song           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check          │
│  Entitlement    │
│  (Free/Premium) │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Allow │  │Restrict  │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Show Ad / Upsell Premium
   │
   ▼
┌─────────────────┐
│  Resolve CDN    │
│  Edge Server    │
│  (Nearest Node) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Audio   │
│  Quality        │
│  (Auto/Low/     │
│   Normal/High/  │
│   Lossless)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  DRM License    │
│  Acquisition    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Start Stream   │
│  & Buffer       │
│  (Adaptive      │
│   Bitrate)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Playback       │
│  Controls       │
│  (Play/Pause/   │
│   Skip/Seek)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Display Lyrics │
│  (Synced/       │
│   Static)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Log Play Event │
│  (Stream Count/ │
│   Duration)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update         │
│  Listening      │
│  History        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **User Selects Song / ผู้ใช้เลือกเพลง**
   - เลือกเพลงจาก Search, Playlist, Album, Recommendation
   - ระบุ Track ID และ Context (จาก Playlist ไหน, Album ไหน)
   - ส่ง Playback Request ไปยัง Backend

2. **Check Entitlement / ตรวจสอบสิทธิ์การเข้าถึง**
   - ตรวจสอบ Subscription Status (Free / Premium)
   - Free User: จำกัด Skip, บังคับ Shuffle, มีโฆษณา, คุณภาพจำกัด
   - Premium User: ไม่จำกัด, ไม่มีโฆษณา, คุณภาพสูง
   - ตรวจสอบ Regional Availability ของเพลง

3. **Resolve CDN Edge Server / เลือก CDN Server ที่ใกล้ที่สุด**
   - ระบุตำแหน่งผู้ใช้ (GeoIP)
   - เลือก Edge Server ที่ใกล้ที่สุดและมี Load ต่ำ
   - สร้าง Signed URL สำหรับ Stream (มีอายุจำกัด)

4. **Select Audio Quality / เลือกคุณภาพเสียง**
   - Auto: ปรับตาม Network Bandwidth อัตโนมัติ
   - Low: 96kbps (ประหยัดข้อมูล)
   - Normal: 160kbps (ค่าเริ่มต้น)
   - High: 256kbps (Premium เท่านั้น)
   - Lossless: FLAC 16-bit/24-bit (Premium HiFi)

5. **DRM License Acquisition / รับใบอนุญาต DRM**
   - ขอ License Key จาก DRM Server
   - Decrypt เฉพาะ Segment ที่กำลังเล่น
   - License มีอายุจำกัด (เช่น 24 ชั่วโมง)

6. **Start Stream & Buffer / เริ่มสตรีมและบัฟเฟอร์**
   - ใช้ Adaptive Bitrate Streaming (DASH / HLS)
   - Pre-buffer 3-5 วินาทีก่อนเล่น
   - Crossfade กับเพลงก่อนหน้า (ถ้าเปิดใช้)
   - Gapless Playback สำหรับอัลบั้มต่อเนื่อง

7. **Playback Controls / ควบคุมการเล่น**
   - Play, Pause, Skip (Next/Previous), Seek (เลื่อนตำแหน่ง)
   - Repeat (Off / Track / Queue), Shuffle
   - Volume Control, Equalizer
   - Connect to Device (Speaker, TV, Car)

8. **Display Lyrics / แสดงเนื้อเพลง**
   - Synced Lyrics: แสดงเนื้อเพลงตาม Timeline (LRC format)
   - Static Lyrics: แสดงเนื้อเพลงทั้งหมด
   - Translation: แสดงเนื้อเพลงแปล (ถ้ามี)

9. **Log Play Event / บันทึกเหตุการณ์การเล่น**
   - นับ Stream Count (ต้องเล่นเกิน 30 วินาทีถึงนับ)
   - บันทึก Duration, Skip Rate, Completion Rate
   - ส่งข้อมูลไปคำนวณ Royalty

10. **Update Listening History / อัปเดตประวัติการฟัง**
    - บันทึกเพลงที่เล่นล่าสุด (Recently Played)
    - อัปเดต Listening Stats สำหรับ Recommendation Engine
    - อัปเดต "Wrapped" / Year-in-Review Data

---

### 4. Playlist Management Flow / Flow การจัดการ Playlist

```
┌─────────────────┐
│  Create         │
│  Playlist       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Name,      │
│  Description,   │
│  Cover Image    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Visibility │
│  (Public/       │
│   Private)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add Songs      │
│  to Playlist    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Reorder        │
│  Tracks         │
│  (Drag & Drop)  │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────┐
│  Collaborative?                     │
│                                     │
│  ┌──────────┐     ┌──────────────┐  │
│  │ Yes      │     │ No           │  │
│  │ Invite   │     │ Solo Owner   │  │
│  │ Friends  │     │ Management   │  │
│  └──────────┘     └──────────────┘  │
└────────┬────────────────────────────┘
         │
         ▼
┌─────────────────┐
│  Share Playlist │
│  (Link/Social/  │
│   Embed)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Others Follow  │
│  Playlist       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auto-update    │
│  Followers on   │
│  Changes        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Playlist / สร้าง Playlist**
   - ผู้ใช้สร้าง Playlist ใหม่
   - ระบบสร้าง Playlist ID และ Owner
   - กำหนดค่าเริ่มต้น (ว่างเปล่า, Private)

2. **Set Name, Description, Cover Image / ตั้งชื่อและคำอธิบาย**
   - ตั้งชื่อ Playlist
   - เขียนคำอธิบาย (Optional)
   - อัปโหลด Cover Image หรือใช้รูปอัตโนมัติจาก 4 เพลงแรก

3. **Set Visibility / ตั้งค่าการมองเห็น**
   - Public: ทุกคนค้นหาและเข้าถึงได้
   - Private: เฉพาะเจ้าของเท่านั้น
   - Unlisted: เข้าถึงได้เฉพาะคนที่มี Link

4. **Add Songs to Playlist / เพิ่มเพลงเข้า Playlist**
   - เพิ่มเพลงจาก Search, Album, อื่น Playlist
   - ตรวจสอบเพลงซ้ำ (แจ้งเตือนแต่อนุญาตให้เพิ่ม)
   - จำกัดจำนวนเพลงสูงสุด (เช่น 10,000 เพลง)

5. **Reorder Tracks / เรียงลำดับแทร็ก**
   - ลากวาง (Drag & Drop) เพื่อเปลี่ยนลำดับ
   - Sort ตาม Title, Artist, Date Added, Duration
   - ลบเพลงออกจาก Playlist

6. **Collaborative Playlist / Playlist แบบร่วมมือ**
   - เปิดโหมด Collaborative
   - เชิญเพื่อนด้วย Link หรือ Username
   - กำหนดสิทธิ์: Add Only / Add & Remove
   - แสดงว่าใครเพิ่มเพลงไหน

7. **Share Playlist / แชร์ Playlist**
   - สร้าง Share Link
   - แชร์ไปยัง Social Media (Facebook, Twitter, Instagram)
   - Embed Code สำหรับเว็บไซต์
   - QR Code สำหรับแชร์ออฟไลน์

8. **Follow Playlist / ติดตาม Playlist**
   - ผู้ใช้อื่นกด Follow Playlist
   - Playlist ปรากฏใน Library ของ Follower
   - แจ้งเตือนเมื่อมีเพลงใหม่ถูกเพิ่ม
   - แสดงจำนวน Followers

---

### 5. Search & Discovery Flow / Flow การค้นหาและสำรวจเพลง

```
┌─────────────────┐
│  User Types     │
│  Search Query   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Autocomplete   │
│  Suggestions    │
│  (As-you-type)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Execute Search │
│  (Elasticsearch)│
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────┐
│  Search Results                     │
│                                     │
│  ┌────────┐ ┌────────┐ ┌────────┐  │
│  │ Songs  │ │Artists │ │Albums  │  │
│  └────────┘ └────────┘ └────────┘  │
│  ┌────────┐ ┌────────┐ ┌────────┐  │
│  │Playlists│ │Podcasts│ │Lyrics │  │
│  └────────┘ └────────┘ └────────┘  │
└────────┬────────────────────────────┘
         │
         ▼
┌─────────────────┐
│  Genre Browse   │
│  (Category      │
│   Exploration)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  New Releases   │
│  Section        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Charts &       │
│  Top Lists      │
│  (Global/Local) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Log Search     │
│  & Click Events │
│  (Improve       │
│   Ranking)      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **User Types Search Query / ผู้ใช้พิมพ์คำค้นหา**
   - รับ Input จากผู้ใช้ (ชื่อเพลง, ศิลปิน, อัลบั้ม, เนื้อเพลง)
   - รองรับหลายภาษา (ไทย, อังกฤษ, ญี่ปุ่น ฯลฯ)
   - จัดการ Typo / Spelling Correction

2. **Autocomplete Suggestions / แนะนำคำค้นหา**
   - แสดงผลแบบ Real-time ขณะพิมพ์ (Debounce 200ms)
   - แสดง Top Results: เพลง, ศิลปิน, อัลบั้ม
   - ใช้ข้อมูลจาก Trending Searches + User History

3. **Execute Search / ดำเนินการค้นหา**
   - ค้นหาผ่าน Elasticsearch / Algolia
   - Full-text Search ด้วย Relevance Scoring
   - ค้นหาจาก: Title, Artist, Album, Lyrics, Genre, Mood Tags

4. **Search Results / แสดงผลการค้นหา**
   - แบ่งตามหมวดหมู่: Songs, Artists, Albums, Playlists, Podcasts, Lyrics
   - เรียงตาม Relevance Score + Popularity
   - แสดง Snippet ของเนื้อเพลงที่ตรงกับคำค้น

5. **Genre Browse / สำรวจตามแนวเพลง**
   - แสดง Genre Categories พร้อม Cover Art
   - Sub-genres และ Mood-based Categories
   - Curated Playlists สำหรับแต่ละ Genre

6. **New Releases / เพลงใหม่**
   - แสดงเพลงที่เพิ่งเผยแพร่ (สัปดาห์นี้ / เดือนนี้)
   - แยกตาม Genre, Region
   - New Release Radar (Personalized)

7. **Charts & Top Lists / ชาร์ตและอันดับ**
   - Global Top 50 / Country Top 50
   - Genre-specific Charts
   - Viral Charts (เพลงที่กำลังมาแรง)
   - อัปเดตทุกวัน / ทุกสัปดาห์

8. **Log Search & Click Events / บันทึกเหตุการณ์**
   - บันทึก Query, Click Position, Click-Through Rate
   - ใช้ปรับปรุง Search Ranking Algorithm
   - ใช้เป็นข้อมูลสำหรับ Recommendation Engine

---

### 6. Recommendation Flow / Flow การแนะนำเพลง

```
┌─────────────────┐
│  Collect        │
│  Listening      │
│  History        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Analyze User   │
│  Preferences    │
│  (Genre/Artist/ │
│   Mood/Time)    │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────┐
│  Recommendation Engines             │
│                                     │
│  ┌──────────┐  ┌─────────────────┐  │
│  │Collabora-│  │Content-Based    │  │
│  │tive      │  │Filtering        │  │
│  │Filtering │  │(Audio Features) │  │
│  └────┬─────┘  └───────┬─────────┘  │
│       │                │            │
│       └───────┬────────┘            │
│               ▼                     │
│  ┌─────────────────────┐            │
│  │  Hybrid Model       │            │
│  │  (ML/Deep Learning) │            │
│  └─────────────────────┘            │
└────────┬────────────────────────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Discover       │
│  Weekly         │
│  (30 songs)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Daily Mix      │
│  (6 mixes by    │
│   taste cluster)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Radio Station  │
│  (Seed: Song/   │
│   Artist/Genre) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Track          │
│  Engagement     │
│  & Feedback     │
│  (Like/Skip/    │
│   Save/Share)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Refine Model   │
│  (Feedback Loop)│
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Collect Listening History / เก็บประวัติการฟัง**
   - บันทึกทุกเพลงที่เล่น พร้อม Context (เวลา, อุปกรณ์, Playlist)
   - บันทึก Implicit Signals: Skip, Repeat, Like, Save, Share
   - เก็บ Session Duration และ Listening Patterns

2. **Analyze User Preferences / วิเคราะห์ความชอบ**
   - สร้าง User Taste Profile (Genre Distribution, Artist Affinity)
   - วิเคราะห์ Listening Patterns ตามเวลา (เช้า/กลางวัน/กลางคืน)
   - วิเคราะห์ Mood Patterns (วันทำงาน vs วันหยุด)

3. **Collaborative Filtering / การกรองแบบร่วมมือ**
   - หา Users ที่มีรสนิยมคล้ายกัน (User-User CF)
   - หาเพลงที่ Users คล้ายกันชอบแต่ยังไม่เคยฟัง
   - ใช้ Matrix Factorization / ALS Algorithm

4. **Content-Based Filtering / การกรองตามเนื้อหา**
   - วิเคราะห์ Audio Features (Tempo, Energy, Danceability, Acousticness)
   - จับคู่เพลงที่มีลักษณะทางเสียงคล้ายกัน
   - ใช้ NLP วิเคราะห์ Lyrics Similarity

5. **Generate Discover Weekly / สร้าง Discover Weekly**
   - สร้างทุกวันจันทร์ (30 เพลง)
   - ผสมเพลงจาก Collaborative + Content-Based
   - ตรวจสอบไม่ให้ซ้ำกับเพลงที่เคยฟังบ่อย
   - ปรับสัดส่วน: 70% คาดว่าชอบ + 30% สำรวจใหม่

6. **Generate Daily Mix / สร้าง Daily Mix**
   - สร้าง 6 Mixes ตาม Taste Clusters ที่แตกต่างกัน
   - แต่ละ Mix มีธีม (Genre / Mood / Era)
   - ผสมเพลงที่ชอบ + เพลงใหม่ที่คาดว่าจะชอบ
   - อัปเดตทุกวัน

7. **Generate Radio Station / สร้างสถานีวิทยุ**
   - Seed จาก: เพลง, ศิลปิน, แนวเพลง, หรือ Playlist
   - สร้าง Infinite Queue ของเพลงที่เกี่ยวข้อง
   - ปรับตาม Real-time Feedback (Like / Skip)

8. **Track Engagement & Feedback / ติดตามการมีส่วนร่วม**
   - วัด Engagement: Play Rate, Skip Rate, Save Rate
   - รับ Explicit Feedback: Like, Dislike, Hide
   - คำนวณ Recommendation Quality Score

9. **Refine Model / ปรับปรุงโมเดล**
   - Feedback Loop: ใช้ข้อมูลการตอบสนองปรับปรุงโมเดล
   - A/B Testing ระหว่าง Algorithm versions
   - Retrain Model เป็นระยะ (Daily / Weekly)

---

### 7. Offline Download Flow / Flow การดาวน์โหลดออฟไลน์

```
┌─────────────────┐
│  User Requests  │
│  Download       │
│  (Song/Playlist)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check          │
│  Subscription   │
│  (Premium Only) │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Allow │  │Deny      │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Prompt Upgrade to Premium
   │
   ▼
┌─────────────────┐
│  Check Download │
│  Limit          │
│  (Max 10,000    │
│   songs)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Download       │
│  Encrypted      │
│  Audio Files    │
│  (DRM Protected)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Store in       │
│  Secure Local   │
│  Storage        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Offline        │
│  Playback       │
│  (No Internet   │
│   Required)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Periodic Sync  │
│  (Online Check  │
│   every 30 days)│
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Active│  │Expired   │
│Sub   │  │Sub       │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Remove Downloaded Files
   │
   ▼
┌─────────────────┐
│  Continue       │
│  Offline Access │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **User Requests Download / ผู้ใช้ขอดาวน์โหลด**
   - เลือกเพลงเดี่ยว, อัลบั้ม, หรือ Playlist
   - เลือกคุณภาพดาวน์โหลด (Normal / High / Very High)
   - เริ่มกระบวนการดาวน์โหลด

2. **Check Subscription / ตรวจสอบสมาชิก**
   - ฟีเจอร์ Download ใช้ได้เฉพาะ Premium
   - Free User: แสดง Upsell สำหรับ Premium
   - ตรวจสอบ Subscription ยังไม่หมดอายุ

3. **Check Download Limit / ตรวจสอบจำนวนจำกัด**
   - จำกัดสูงสุด 10,000 เพลง / อุปกรณ์
   - จำกัดจำนวนอุปกรณ์ที่ดาวน์โหลดได้ (เช่น 5 เครื่อง)
   - แจ้งเตือนเมื่อใกล้ถึง Limit

4. **Download Encrypted Audio Files / ดาวน์โหลดไฟล์เข้ารหัส**
   - ดาวน์โหลดไฟล์ที่เข้ารหัส DRM (Widevine / FairPlay)
   - ดาวน์โหลดแบบ Background (ไม่รบกวนการใช้งาน)
   - รองรับ Pause / Resume Download
   - แสดง Progress Bar

5. **Store in Secure Local Storage / จัดเก็บใน Secure Storage**
   - เก็บไฟล์ใน Encrypted Container
   - ไม่สามารถ Export หรือ Copy ไฟล์ได้
   - จัดเก็บ Metadata, Album Art, Lyrics ร่วมด้วย

6. **Offline Playback / เล่นแบบออฟไลน์**
   - เล่นเพลงที่ดาวน์โหลดได้โดยไม่ต้องมี Internet
   - แสดงเฉพาะเพลงที่ดาวน์โหลดใน Offline Mode
   - Playback Controls ทำงานปกติ

7. **Periodic Sync / ซิงค์เป็นระยะ**
   - ต้องเชื่อมต่อ Internet อย่างน้อยทุก 30 วัน
   - ตรวจสอบ Subscription Status
   - อัปเดต DRM License
   - ซิงค์ Playlist Changes (เพลงใหม่/ลบ)

8. **Expiry Handling / จัดการเมื่อหมดอายุ**
   - หาก Subscription หมดอายุ: ลบไฟล์ที่ดาวน์โหลดทั้งหมด
   - หากเพลงถูกถอนออกจาก Platform: แจ้งเตือนและลบ
   - หากเกิน 30 วันไม่ Sync: ล็อกการเข้าถึง

---

### 8. Royalty & Payout Flow / Flow ค่าลิขสิทธิ์และการจ่ายเงิน

```
┌─────────────────┐
│  Collect Stream │
│  Events         │
│  (Play > 30s)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate &     │
│  Deduplicate    │
│  Stream Counts  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Revenue Pool   │
│  (Total Sub     │
│   Revenue - Fee)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Per-Stream     │
│  Rate           │
│  (Pool / Total  │
│   Streams)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Royalty per    │
│  Track          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply Royalty  │
│  Split          │
│  (Artist/Label/ │
│   Publisher/    │
│   Songwriter)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Royalty        │
│  Statement      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Process        │
│  Payout         │
│  (Monthly)      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Above │  │Below     │
│Min   │  │Threshold │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Roll Over to Next Month
   │
   ▼
┌─────────────────┐
│  Transfer to    │
│  Artist Bank    │
│  Account        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Collect Stream Events / เก็บเหตุการณ์การสตรีม**
   - บันทึกทุก Play Event ที่เล่นเกิน 30 วินาที
   - บันทึก: Track ID, User ID, Country, Timestamp, Duration
   - เก็บข้อมูลจาก Free + Premium Users แยกกัน

2. **Validate & Deduplicate / ตรวจสอบและกรองข้อมูลซ้ำ**
   - ตรวจจับ Fraudulent Streams (Bot, Repeat Abuse)
   - ลบ Duplicate Events
   - ตรวจสอบ Anomalies (Spike ผิดปกติ)

3. **Calculate Revenue Pool / คำนวณ Pool รายได้**
   - รวมรายได้จาก Subscription ทั้งหมดในเดือนนั้น
   - หัก Platform Fee (เช่น 30%)
   - รวมรายได้จากโฆษณา (สำหรับ Free Tier)

4. **Calculate Per-Stream Rate / คำนวณอัตราต่อ Stream**
   - Pro-rata Model: Revenue Pool / Total Streams
   - อัตราต่อ Stream อาจแตกต่างตาม Country
   - Premium Streams มีค่ามากกว่า Free Streams

5. **Calculate Royalty per Track / คำนวณค่าลิขสิทธิ์ต่อเพลง**
   - Royalty = Number of Streams × Per-Stream Rate
   - คิดแยกตาม Territory (Country)
   - สร้างรายงานรายละเอียดต่อ Track

6. **Apply Royalty Split / แบ่งค่าลิขสิทธิ์**
   - Recording Rights (Master): ศิลปิน + ค่ายเพลง
   - Publishing Rights: นักแต่งเพลง + สำนักพิมพ์
   - สัดส่วนตามสัญญา (เช่น 80/20 Artist/Label)
   - กรณี Collaboration: แบ่งตามสัดส่วนที่ตกลง

7. **Generate Royalty Statement / สร้างรายงานค่าลิขสิทธิ์**
   - รายงานรายเดือน: Streams, Revenue, Breakdown by Track/Country
   - แสดงใน Artist Dashboard
   - Export เป็น CSV / PDF

8. **Process Payout / ดำเนินการจ่ายเงิน**
   - จ่ายเงินรายเดือน (เช่น วันที่ 15 ของเดือนถัดไป)
   - ตรวจสอบ Minimum Payout Threshold (เช่น $10)
   - หากไม่ถึง Threshold: ยกยอดไปเดือนถัดไป
   - โอนเงินผ่าน Bank Transfer, PayPal, หรือ Wire Transfer

---

### 9. Subscription Flow / Flow ระบบสมาชิก

```
┌─────────────────┐
│  User Views     │
│  Plans          │
│  (Free/Premium) │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────┐
│  Select Plan                        │
│                                     │
│  ┌────────┐ ┌────────┐ ┌────────┐  │
│  │ Free   │ │Premium │ │Family  │  │
│  │ (Ad-   │ │(Indivi-│ │(Up to  │  │
│  │ support│ │ dual)  │ │ 6)     │  │
│  │ ed)    │ │        │ │        │  │
│  └────────┘ └────────┘ └────────┘  │
│  ┌────────┐ ┌────────┐             │
│  │Student │ │Duo     │             │
│  │(Verify)│ │(2 ppl) │             │
│  └────────┘ └────────┘             │
└────────┬────────────────────────────┘
         │
         ▼
┌─────────────────┐
│  Enter Payment  │
│  Method         │
│  (Card/Wallet/  │
│   Carrier)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Start Free     │
│  Trial (30 days)│
│  (Optional)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Trial Ends     │
│  ► Auto-Charge  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Pay   │  │Payment   │
│Success│  │Failed    │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Retry / Dunning / Downgrade
   │
   ▼
┌─────────────────┐
│  Activate       │
│  Premium        │
│  Features       │
│  (Ad-free/      │
│   HQ Audio/     │
│   Download/     │
│   Unlimited)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Monthly        │
│  Renewal Cycle  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Cancel?        │
│  ► Access until │
│    Period End   │
│  ► Revert to   │
│    Free Tier   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **User Views Plans / ผู้ใช้ดูแพลน**
   - แสดงตารางเปรียบเทียบแพลนทั้งหมด
   - Free: มีโฆษณา, คุณภาพจำกัด, ไม่มี Download, Shuffle-only (Mobile)
   - Premium Individual: ไม่มีโฆษณา, คุณภาพสูง, Download, On-demand
   - Family: เหมือน Premium + สูงสุด 6 บัญชี
   - Student: ราคาพิเศษ (ต้องยืนยันสถานะนักเรียน)
   - Duo: สำหรับ 2 คนที่อยู่ด้วยกัน

2. **Select Plan / เลือกแพลน**
   - เลือกแพลนที่ต้องการ
   - เลือกรอบการชำระ: รายเดือน / รายปี (ส่วนลด)
   - Student Plan: ยืนยันผ่าน SheerID / Student Verification

3. **Enter Payment Method / กรอกข้อมูลการชำระเงิน**
   - Credit/Debit Card, Digital Wallet, Carrier Billing
   - ตรวจสอบ Payment Method ถูกต้อง
   - เก็บข้อมูลอย่างปลอดภัย (PCI DSS Compliant)

4. **Start Free Trial / เริ่มทดลองใช้ฟรี**
   - ทดลองใช้ Premium 30 วัน (ครั้งแรกเท่านั้น)
   - แจ้งเตือน 3 วัน / 1 วัน ก่อนหมดทดลอง
   - ยกเลิกได้ตลอดเวลาระหว่างทดลอง

5. **Trial Ends & Auto-Charge / สิ้นสุดทดลองและเรียกเก็บเงิน**
   - เรียกเก็บเงินอัตโนมัติเมื่อหมดทดลอง
   - หากชำระสำเร็จ: เข้าสู่ Billing Cycle ปกติ
   - หากชำระไม่สำเร็จ: Retry 3 ครั้ง ► Grace Period ► Downgrade to Free

6. **Activate Premium Features / เปิดใช้ฟีเจอร์ Premium**
   - ปิดโฆษณาทั้งหมด
   - เปิดคุณภาพเสียง High / Lossless
   - เปิดฟีเจอร์ Offline Download
   - ปลดล็อก On-demand Play, Unlimited Skips

7. **Monthly Renewal Cycle / รอบต่ออายุรายเดือน**
   - เรียกเก็บเงินอัตโนมัติทุกเดือน
   - ส่ง Receipt ทางอีเมล
   - แสดงใน Billing History

8. **Cancellation / การยกเลิก**
   - ยกเลิกได้ตลอดเวลา
   - ใช้งาน Premium ได้จนหมดรอบที่ชำระแล้ว
   - หลังหมดรอบ: กลับเป็น Free Tier (เพลงดาวน์โหลดจะถูกลบ)
   - แสดง Retention Offer (ส่วนลด / แพลนอื่น)

---

## 📝 Notes / หมายเหตุ

### Audio Codec & Streaming

| Codec | Bitrate | Usage |
|-------|---------|-------|
| AAC | 128-256 kbps | Standard Streaming |
| Opus | 96-160 kbps | Low-bandwidth / Mobile |
| FLAC | 600-1400 kbps | Lossless / HiFi |
| Ogg Vorbis | 96-320 kbps | Alternative Codec |

- ใช้ Adaptive Bitrate Streaming (DASH / HLS) เพื่อปรับคุณภาพตาม Bandwidth
- Pre-buffer ขั้นต่ำ 3 วินาทีเพื่อลด Startup Latency
- Gapless Playback สำหรับอัลบั้มต่อเนื่อง

### CDN Architecture

- ใช้ Multi-CDN Strategy (CloudFront + Fastly + Akamai) เพื่อ Redundancy
- Edge Caching สำหรับเพลงยอดนิยม (Hot Content)
- Origin Shield เพื่อลด Load ที่ Origin Server
- Geo-routing เพื่อเลือก Edge Server ใกล้ผู้ใช้ที่สุด

### DRM (Digital Rights Management)

- **Widevine** (Google): Android, Chrome, Smart TV
- **FairPlay** (Apple): iOS, Safari, Apple TV
- **PlayReady** (Microsoft): Windows, Xbox
- License Server จัดการ Key Distribution
- Content Key หมุนเวียนเป็นระยะเพื่อความปลอดภัย

### Scalability

- **Microservices Architecture**: แยก Service ตาม Domain (Playback, Catalog, Recommendation)
- **Event-Driven**: ใช้ Kafka/RabbitMQ สำหรับ Play Events, Royalty Calculation
- **Database**: PostgreSQL (Catalog, Users) + Cassandra (Play History, Metrics)
- **Cache**: Redis สำหรับ Session, Playlist, Hot Content Metadata
- **Search**: Elasticsearch สำหรับ Full-text Search + Autocomplete
- **ML Pipeline**: Spark/Flink สำหรับ Recommendation Model Training

### Copyright & Legal Compliance

- ใช้ Audio Fingerprinting (Acoustic ID / ContentID) ตรวจจับเพลงซ้ำ
- DMCA Takedown Process สำหรับเนื้อหาละเมิดลิขสิทธิ์
- ปฏิบัติตาม Licensing Agreements กับค่ายเพลงและ PROs
- เก็บ Audit Trail สำหรับ Royalty Calculation
- ปฏิบัติตาม GDPR / PDPA สำหรับข้อมูลผู้ใช้
