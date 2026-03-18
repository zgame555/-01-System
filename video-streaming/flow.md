# Video Streaming Platform (OTT) System Flow / Flow ระบบแพลตฟอร์มสตรีมมิ่งวิดีโอ (OTT)

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ Video Streaming Platform (Over-The-Top) ครอบคลุมกระบวนการสำคัญตั้งแต่การนำเข้าเนื้อหา (Content Ingestion), การจัดการแค็ตตาล็อก (Content Catalog), การสมัครสมาชิก (Subscription), การเล่นวิดีโอ (Playback), ระบบแนะนำ (Recommendation), การดูต่อ (Continue Watching), การดาวน์โหลด (Offline), การไลฟ์สตรีม (Live Streaming), การตรวจสอบเนื้อหา (Content Moderation) และการวิเคราะห์ (Analytics)

> **หมายเหตุ:** ระบบ OTT ต้องรองรับ DRM (Digital Rights Management) อย่างเคร่งครัด เพื่อป้องกันการละเมิดลิขสิทธิ์ รวมถึงต้องออกแบบ CDN Architecture ให้รองรับ traffic ในระดับ millions of concurrent streams

---

## 🔄 Core Flows / Flow หลัก

### 1. Content Ingestion Flow / Flow การนำเข้าเนื้อหาวิดีโอ

```
┌─────────────────┐
│  Content Owner   │
│  Upload Video    │
│  (Mezzanine File)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate File  │
│  - Format Check │
│  (MOV/MXF/MP4)  │
│  - Codec Check  │
│  - File Integrity│
│  (Checksum)     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Return Error (Unsupported Format / Corrupted File)
   │
   ▼
┌─────────────────┐
│  Store Original │
│  in Object      │
│  Storage (S3)   │
│  - Mezzanine    │
│  - Backup Copy  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Transcode│
│  Job (Queue)    │
│  - Job ID       │
│  - Priority     │
│  - Preset Config│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Transcode      │
│  Engine         │
│  (FFmpeg/       │
│   MediaConvert) │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────────┐
│  Generate Multiple Renditions           │
│                                         │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐   │
│  │  4K     │ │  1080p  │ │  720p   │   │
│  │  UHD    │ │  FHD    │ │  HD     │   │
│  │ 15 Mbps│ │ 8 Mbps  │ │ 5 Mbps  │   │
│  └─────────┘ └─────────┘ └─────────┘   │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐   │
│  │  480p   │ │  360p   │ │  240p   │   │
│  │  SD     │ │  Low    │ │  Mobile │   │
│  │ 2.5 Mbps│ │ 1 Mbps  │ │ 0.5 Mbps│   │
│  └─────────┘ └─────────┘ └─────────┘   │
└────────────────┬────────────────────────┘
                 │
                 ▼
┌─────────────────┐
│  Package into   │
│  Streaming      │
│  Formats        │
│  - HLS (Apple)  │
│  - DASH (MPEG)  │
│  - CMAF         │
│  (Common Media) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  DRM Encryption │
│  - Widevine     │
│  - FairPlay     │
│  - PlayReady    │
│  (CENC/CBCS)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Thumbnails     │
│  - Poster Image │
│  - Sprite Sheet │
│  (Seek Preview) │
│  - BIF File     │
│  (Trick Play)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Extract / Add  │
│  Metadata       │
│  - Duration     │
│  - Resolution   │
│  - Audio Tracks │
│  - Subtitles    │
│  (SRT/VTT/TTML) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Quality Check  │
│  (Automated)    │
│  - VMAF Score   │
│  - Audio Levels │
│  - Black Frame  │
│  - Sync Check   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Re-transcode / Alert Content Team
   │
   ▼
┌─────────────────┐
│  Store to CDN   │
│  Origin Storage │
│  - Segments     │
│  - Manifests    │
│  - Thumbnails   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Content │
│  Status:        │
│  "READY"        │
│  Notify Content │
│  Team           │
└─────────────────┘
```

**ขั้นตอนการทำงาน / Steps:**

1. **Upload Video / อัปโหลดวิดีโอ** — Content Owner อัปโหลดไฟล์ Mezzanine (ไฟล์คุณภาพสูงต้นฉบับ) ผ่าน Upload Portal หรือ API รองรับ Resumable Upload สำหรับไฟล์ขนาดใหญ่
2. **Validate File / ตรวจสอบไฟล์** — ระบบตรวจสอบ format, codec, integrity (checksum) หากไม่ผ่านจะแจ้ง error กลับ
3. **Store Original / เก็บต้นฉบับ** — เก็บไฟล์ต้นฉบับใน Object Storage (S3/GCS) พร้อม backup copy
4. **Create Transcode Job / สร้างงาน Transcode** — ส่ง job เข้า Message Queue พร้อม priority และ preset configuration
5. **Transcode / แปลงไฟล์** — Transcode Engine (FFmpeg/AWS MediaConvert/GCP Transcoder) แปลงเป็นหลาย resolution
6. **Generate Renditions / สร้างหลาย Resolution** — สร้าง 4K, 1080p, 720p, 480p, 360p, 240p ตาม Adaptive Bitrate Ladder
7. **Package / จัดแพ็กเกจ** — แพ็กเกจเป็น HLS (.m3u8 + .ts), DASH (.mpd + .m4s) หรือ CMAF
8. **DRM Encryption / เข้ารหัส DRM** — เข้ารหัสด้วย Widevine (Android/Chrome), FairPlay (Apple), PlayReady (Windows)
9. **Generate Thumbnails / สร้างภาพตัวอย่าง** — สร้าง Poster, Sprite Sheet สำหรับ seek preview, BIF file สำหรับ trick play
10. **Extract Metadata / ดึง Metadata** — ดึงข้อมูล duration, resolution, audio tracks, subtitles
11. **Quality Check / ตรวจสอบคุณภาพ** — ใช้ VMAF score ตรวจสอบคุณภาพภาพ, ตรวจ audio level, black frames, A/V sync
12. **Store to CDN / เก็บลง CDN** — อัปโหลด segments, manifests, thumbnails ไปยัง CDN Origin
13. **Mark Ready / อัปเดตสถานะ** — เปลี่ยนสถานะเป็น "READY" แจ้ง Content Team

---

### 2. Content Catalog Flow / Flow การจัดการแค็ตตาล็อกเนื้อหา

```
┌─────────────────┐
│  Content Admin   │
│  Create Title   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Content │
│  Type           │
│  - Movie        │
│  - Series       │
│  - Documentary  │
│  - Short Film   │
│  - Live Event   │
└────────┬────────┘
         │
    ┌────┴──────────┐
    │               │
    ▼               ▼
┌──────────┐  ┌──────────────┐
│  Movie   │  │  Series      │
│  (Single │  │  (Multi-     │
│   Asset) │  │   Season)    │
└──┬───────┘  └──┬───────────┘
   │              │
   │              ▼
   │         ┌──────────────┐
   │         │  Create      │
   │         │  Season      │
   │         │  - Season #  │
   │         │  - Title     │
   │         │  - Synopsis  │
   │         └──┬───────────┘
   │            │
   │            ▼
   │         ┌──────────────┐
   │         │  Add Episodes│
   │         │  - Episode # │
   │         │  - Title     │
   │         │  - Duration  │
   │         │  - Video Ref │
   │         └──┬───────────┘
   │            │
   └────────────┘
         │
         ▼
┌─────────────────┐
│  Fill Metadata  │
│  - Title (i18n) │
│  - Synopsis     │
│  - Release Year │
│  - Runtime      │
│  - Language     │
│  - Country      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign Genre   │
│  & Tags         │
│  - Primary Genre│
│  - Sub-genres   │
│  - Keywords     │
│  - Mood Tags    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add Cast &     │
│  Crew           │
│  - Directors    │
│  - Actors       │
│  - Writers      │
│  - Producers    │
│  - Roles/       │
│    Characters   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Upload Artwork │
│  - Poster       │
│  (Portrait/     │
│   Landscape)    │
│  - Banner       │
│  - Logo         │
│  - Background   │
│  (Multiple Sizes│
│   for devices)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Availability│
│  - Regions      │
│  - Start/End    │
│    Date         │
│  - License      │
│    Window       │
│  - Entitlement  │
│    Tier         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Age Rating │
│  - G / PG / PG13│
│  - R / NC17     │
│  - Content      │
│    Descriptors  │
│  (Violence/     │
│   Language/     │
│   Nudity)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Link Video     │
│  Assets         │
│  - Main Content │
│  - Trailer      │
│  - Extras       │
│  - Subtitles    │
│  - Audio Tracks │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review &       │
│  Approve        │
│  (Content QA)   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Approve│  │Reject│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Return to Editor with Notes
   │
   ▼
┌─────────────────┐
│  Publish to     │
│  Catalog        │
│  - Index in     │
│    Search       │
│  - Update       │
│    Recommendation│
│  - Invalidate   │
│    CDN Cache    │
│  - Notify       │
│    Subscribers  │
└─────────────────┘
```

**ขั้นตอนการทำงาน / Steps:**

1. **Create Title / สร้าง Title** — Content Admin สร้าง Title ใหม่ เลือกประเภท (Movie, Series, Documentary ฯลฯ)
2. **Series Structure / โครงสร้าง Series** — หากเป็น Series จะสร้าง Season แล้วเพิ่ม Episode พร้อมลิงก์ Video Asset
3. **Fill Metadata / กรอก Metadata** — กรอกข้อมูล Title (รองรับ i18n หลายภาษา), Synopsis, ปีที่ออกอากาศ, ความยาว, ภาษา, ประเทศ
4. **Assign Genre & Tags / กำหนดหมวดหมู่** — เลือก Primary Genre, Sub-genres, Keywords, Mood Tags สำหรับ Recommendation
5. **Add Cast & Crew / เพิ่มทีมงาน** — เพิ่มผู้กำกับ, นักแสดง, ผู้เขียนบท, ผู้ผลิต พร้อมระบุบทบาท
6. **Upload Artwork / อัปโหลดอาร์ตเวิร์ก** — อัปโหลดภาพ Poster (แนวตั้ง/แนวนอน), Banner, Logo หลายขนาดสำหรับแต่ละอุปกรณ์
7. **Set Availability / กำหนดการเผยแพร่** — ตั้ง Region, วันเริ่ม/สิ้นสุด, License Window, ระดับ Entitlement (Free/Premium)
8. **Set Age Rating / กำหนดเรทติ้ง** — กำหนดเรท G, PG, PG-13, R, NC-17 พร้อม Content Descriptors
9. **Link Video Assets / เชื่อมโยงไฟล์วิดีโอ** — ลิงก์ Main Content, Trailer, Extras, Subtitles, Audio Tracks
10. **Review & Approve / ตรวจสอบและอนุมัติ** — Content QA ตรวจสอบความถูกต้อง หากไม่ผ่านจะส่งกลับพร้อม notes
11. **Publish / เผยแพร่** — อัปเดต Search Index, Recommendation Engine, Invalidate CDN Cache, แจ้งเตือนผู้ใช้ที่สนใจ

---

### 3. User Subscription Flow / Flow การสมัครสมาชิก

```
┌─────────────────┐
│  User Views     │
│  Subscription   │
│  Plans          │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────────┐
│  Available Plans                        │
│                                         │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐   │
│  │  Basic  │ │ Standard│ │ Premium │   │
│  │ 720p HD │ │ 1080p   │ │ 4K UHD  │   │
│  │ 1 Screen│ │ 2 Screen│ │ 4 Screen│   │
│  │ Ads     │ │ No Ads  │ │ No Ads  │   │
│  │ ฿99/mo  │ │ ฿249/mo │ │ ฿399/mo │   │
│  └─────────┘ └─────────┘ └─────────┘   │
└────────────────┬────────────────────────┘
                 │
                 ▼
┌─────────────────┐
│  Select Plan    │
│  User Chooses   │
│  Desired Tier   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Existing │
│  Subscription   │
└────────┬────────┘
         │
    ┌────┴──────────────────┐
    │            │          │
    ▼            ▼          ▼
┌──────┐  ┌──────────┐ ┌──────────┐
│ New  │  │ Upgrade  │ │ Downgrade│
│ User │  │ (Higher) │ │ (Lower)  │
└──┬───┘  └──┬───────┘ └──┬───────┘
   │         │             │
   │         │             ▼
   │         │        ┌──────────────┐
   │         │        │  Schedule    │
   │         │        │  Downgrade   │
   │         │        │  at Period   │
   │         │        │  End         │
   │         │        └──────────────┘
   │         │
   │         ▼
   │    ┌──────────────┐
   │    │  Prorate     │
   │    │  Calculate   │
   │    │  Remaining   │
   │    │  Credits     │
   │    └──┬───────────┘
   │       │
   └───────┘
         │
         ▼
┌─────────────────┐
│  Select Payment │
│  Method         │
│  - Credit Card  │
│  - Debit Card   │
│  - Mobile Pay   │
│  - Carrier Bill │
│  - Gift Card    │
│  - In-App (IAP) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply Coupon / │
│  Promo Code     │
│  (Optional)     │
│  - Free Trial   │
│  - Discount %   │
│  - Fixed Amount │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Process        │
│  Payment        │
│  (Payment       │
│   Gateway)      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Success│  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Retry / Choose Another Method
   │
   ▼
┌─────────────────┐
│  Activate       │
│  Subscription   │
│  - Set Plan     │
│  - Start Date   │
│  - Next Billing │
│  - Max Screens  │
│  - Quality Tier │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Schedule       │
│  Auto-Renewal   │
│  (Recurring     │
│   Billing)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Welcome   │
│  Email/Push     │
│  - Plan Details │
│  - Billing Date │
│  - Getting      │
│    Started Guide│
└─────────────────┘
```

**Sub-flow: Cancellation / การยกเลิก**

```
┌─────────────────┐
│  User Requests  │
│  Cancel         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Show Retention │
│  Offers         │
│  - Pause Sub    │
│  - Discount     │
│  - Downgrade    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Accept│  │ Confirm  │
│Offer │  │ Cancel   │
└──┬───┘  └──┬───────┘
   │         │
   │         ▼
   │    ┌──────────────┐
   │    │  Cancel at   │
   │    │  Period End  │
   │    │  - Keep      │
   │    │    Access    │
   │    │    Until     │
   │    │    Expiry    │
   │    │  - Clear     │
   │    │    Downloads │
   │    │  - Remove    │
   │    │    Auto-     │
   │    │    Renewal   │
   │    └──┬───────────┘
   │       │
   │       ▼
   │    ┌──────────────┐
   │    │  Send Cancel │
   │    │  Confirmation│
   │    │  + Survey    │
   │    └──────────────┘
   │
   ▼
┌─────────────────┐
│  Apply Offer    │
│  Continue Sub   │
└─────────────────┘
```

**ขั้นตอนการทำงาน / Steps:**

1. **View Plans / ดูแพ็กเกจ** — ผู้ใช้ดูแพ็กเกจที่มี (Basic/Standard/Premium) พร้อมราคาและสิทธิประโยชน์
2. **Select Plan / เลือกแพ็กเกจ** — เลือกแพ็กเกจที่ต้องการ
3. **Check Existing / ตรวจสอบสมาชิกปัจจุบัน** — ตรวจว่าเป็น New User, Upgrade หรือ Downgrade
4. **Prorate / คำนวณส่วนต่าง** — หาก Upgrade จะคำนวณเครดิตคงเหลือ หาก Downgrade จะ schedule ไว้ท้ายรอบ
5. **Select Payment / เลือกวิธีชำระเงิน** — รองรับ Credit Card, Mobile Pay, Carrier Billing, Gift Card, In-App Purchase
6. **Apply Coupon / ใช้โปรโมชัน** — ใส่รหัสโปร Free Trial, ส่วนลด % หรือจำนวนเงินคงที่
7. **Process Payment / ชำระเงิน** — เรียก Payment Gateway หากล้มเหลวให้ลองใหม่หรือเปลี่ยนวิธี
8. **Activate / เปิดใช้งาน** — เปิดใช้งาน Subscription กำหนด plan, วันเริ่ม, วันเรียกเก็บถัดไป, จำนวนหน้าจอ
9. **Auto-Renewal / ต่ออายุอัตโนมัติ** — ตั้ง Recurring Billing เรียกเก็บอัตโนมัติทุกรอบ
10. **Welcome / ส่งข้อความต้อนรับ** — ส่ง Email/Push แจ้งรายละเอียดแพ็กเกจ วันเรียกเก็บ
11. **Cancellation / การยกเลิก** — แสดง Retention Offers ก่อน หากยืนยันยกเลิกจะยังใช้ได้จนหมดรอบ พร้อมส่ง survey

---

### 4. Video Playback Flow / Flow การเล่นวิดีโอ

```
┌─────────────────┐
│  User Selects   │
│  Content        │
│  (Movie/Episode)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check          │
│  Entitlement    │
│  - Active Sub?  │
│  - Plan Tier?   │
│  - Region OK?   │
│  - Age Gate?    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌───────────┐
│Entitled│ │Not       │
│       │  │Entitled  │
└──┬───┘  └──┬────────┘
   │         │
   │         └──► Show Paywall / Upgrade Prompt / Region Block
   │
   ▼
┌─────────────────┐
│  Request DRM    │
│  License        │
│  - Device ID    │
│  - Content ID   │
│  - License Type │
│  (Streaming/    │
│   Offline)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  DRM License    │
│  Server         │
│  - Validate     │
│    Entitlement  │
│  - Check Device │
│    Limit        │
│  - Generate     │
│    License Key  │
│  - Set Policy   │
│  (Duration/     │
│   HDCP/Output)  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Grant │  │Deny  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Device Limit Reached / License Expired
   │
   ▼
┌─────────────────┐
│  Fetch Manifest │
│  - HLS (.m3u8)  │
│  - DASH (.mpd)  │
│  from CDN Edge  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Resume   │
│  Position       │
│  (Bookmark API) │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────────┐ ┌──────┐
│Has       │ │No    │
│Bookmark  │ │History│
└──┬───────┘ └──┬───┘
   │             │
   │             └──► Start from Beginning
   │
   ▼
┌─────────────────┐
│  Prompt:        │
│  "Continue from │
│   XX:XX?"       │
│  [Resume] [Start│
│   Over]         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Initialize     │
│  Player         │
│  - Set Codec    │
│  (H.264/H.265/ │
│   VP9/AV1)     │
│  - Set Audio    │
│  (AAC/Dolby/   │
│   Atmos)       │
│  - Load Subs   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  ABR (Adaptive  │
│  Bitrate)       │
│  Algorithm      │
│  - Measure      │
│    Bandwidth    │
│  - Buffer Level │
│  - Select       │
│    Rendition    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  CDN Delivery   │
│  - Nearest Edge │
│  - Segment      │
│    Fetching     │
│  - Prefetch     │
│    Next Segment │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Decrypt &      │
│  Decode         │
│  - DRM Decrypt  │
│  - Hardware     │
│    Decode       │
│  - Render Frame │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Playback       │
│  Active         │
│  - Track Watch  │
│    Progress     │
│  - Heartbeat    │
│    (every 30s)  │
│  - ABR Switch   │
│  - Error Handle │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  On Pause/Stop/ │
│  Complete       │
│  - Save Progress│
│  - Release DRM  │
│    License      │
│  - Log Analytics│
│  - Suggest Next │
│    Content      │
└─────────────────┘
```

**ขั้นตอนการทำงาน / Steps:**

1. **Select Content / เลือกเนื้อหา** — ผู้ใช้เลือกหนังหรือตอนที่ต้องการรับชม
2. **Check Entitlement / ตรวจสอบสิทธิ์** — ตรวจว่ามี Subscription ที่ active, plan tier เพียงพอ, อยู่ใน region ที่อนุญาต, ผ่าน Age Gate
3. **Request DRM License / ขอ DRM License** — ส่ง Device ID, Content ID ไปที่ DRM Server
4. **DRM License Server / เซิร์ฟเวอร์ DRM** — ตรวจสอบ entitlement, device limit, สร้าง license key, กำหนด policy (HDCP, output protection)
5. **Fetch Manifest / ดึง Manifest** — ดึงไฟล์ .m3u8 (HLS) หรือ .mpd (DASH) จาก CDN Edge ที่ใกล้ที่สุด
6. **Check Resume / ตรวจตำแหน่งดูค้าง** — ดึง bookmark จาก API ถ้ามีจะถามว่าต้องการดูต่อหรือเริ่มใหม่
7. **Initialize Player / เตรียม Player** — ตั้งค่า Codec (H.264/H.265/VP9/AV1), Audio (AAC/Dolby Atmos), โหลด Subtitles
8. **ABR Algorithm / อัลกอริทึม ABR** — วัด bandwidth, ระดับ buffer, เลือก rendition ที่เหมาะสม
9. **CDN Delivery / ส่งผ่าน CDN** — ดึง segment จาก CDN Edge ที่ใกล้ที่สุด พร้อม prefetch segment ถัดไป
10. **Decrypt & Decode / ถอดรหัสและเล่น** — ถอดรหัส DRM, decode ด้วย hardware, render ลงหน้าจอ
11. **Playback Active / กำลังเล่น** — ติดตาม watch progress, ส่ง heartbeat ทุก 30 วินาที, สลับ bitrate ตาม bandwidth
12. **On Complete / เมื่อจบ** — บันทึก progress, ปล่อย DRM license, log analytics, แนะนำเนื้อหาถัดไป

---

### 5. Recommendation Engine Flow / Flow ระบบแนะนำเนื้อหา

```
┌─────────────────┐
│  User Opens App │
│  / Home Screen  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Fetch User     │
│  Profile        │
│  - Watch History│
│  - Ratings      │
│  - Watchlist    │
│  - Demographics │
│  - Device Type  │
└────────┬────────┘
         │
         ▼
┌──────────────────────────────────────────────┐
│  Recommendation Pipeline (Parallel)          │
│                                              │
│  ┌──────────────┐  ┌──────────────────────┐  │
│  │ Collaborative│  │ Content-Based        │  │
│  │ Filtering    │  │ Filtering            │  │
│  │              │  │                      │  │
│  │ - Users who  │  │ - Genre Match        │  │
│  │   watched X  │  │ - Cast/Director      │  │
│  │   also       │  │ - Tags & Keywords    │  │
│  │   watched Y  │  │ - Audio/Language     │  │
│  │ - Matrix     │  │ - TF-IDF Synopsis    │  │
│  │   Factor-    │  │ - Embedding          │  │
│  │   ization    │  │   Similarity         │  │
│  └──────┬───────┘  └──────────┬───────────┘  │
│         │                     │              │
│  ┌──────────────┐  ┌──────────────────────┐  │
│  │ Trending /   │  │ Deep Learning        │  │
│  │ Popularity   │  │ Model                │  │
│  │              │  │                      │  │
│  │ - Real-time  │  │ - Neural Collab      │  │
│  │   View Count │  │   Filtering          │  │
│  │ - Velocity   │  │ - Sequence Model     │  │
│  │   Score      │  │   (What Next?)       │  │
│  │ - Social     │  │ - Multi-Task         │  │
│  │   Buzz       │  │   Learning           │  │
│  └──────┬───────┘  └──────────┬───────────┘  │
│         │                     │              │
└─────────┼─────────────────────┼──────────────┘
          │                     │
          └──────────┬──────────┘
                     │
                     ▼
┌─────────────────┐
│  Candidate      │
│  Merge &        │
│  Re-Rank        │
│  - Score Blend  │
│  - Diversity    │
│    Filter       │
│  - Freshness    │
│    Boost        │
│  - Business     │
│    Rules        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply Filters  │
│  - Region       │
│  - Age Rating   │
│  - Already      │
│    Watched      │
│  - Entitlement  │
│    Tier         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Build          │
│  Personalized   │
│  Home Screen    │
│  - Continue     │
│    Watching     │
│  - Top Picks    │
│  - Trending Now │
│  - New Releases │
│  - Because You  │
│    Watched [X]  │
│  - Genre Rows   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  A/B Test       │
│  Assignment     │
│  - Layout       │
│    Variant      │
│  - Algorithm    │
│    Variant      │
│  - Artwork      │
│    Variant      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Track          │
│  Impressions    │
│  & Clicks       │
│  (Feedback Loop)│
└─────────────────┘
```

**ขั้นตอนการทำงาน / Steps:**

1. **Fetch User Profile / ดึงโปรไฟล์ผู้ใช้** — ดึง Watch History, Ratings, Watchlist, Demographics, Device Type
2. **Collaborative Filtering / กรองแบบร่วมมือ** — ใช้ Matrix Factorization หาผู้ใช้ที่มี taste คล้ายกัน "คนที่ดู X ก็ดู Y"
3. **Content-Based Filtering / กรองจากเนื้อหา** — จับคู่ Genre, Cast, Director, Tags, TF-IDF ของ Synopsis, Embedding Similarity
4. **Trending / Popularity / ยอดนิยม** — คำนวณจาก Real-time View Count, Velocity Score (อัตราเติบโต), Social Buzz
5. **Deep Learning Model / โมเดล Deep Learning** — Neural Collaborative Filtering, Sequence Model (ดูอะไรต่อ), Multi-Task Learning
6. **Candidate Merge & Re-Rank / รวมและจัดอันดับ** — ผสม Score จากทุกแหล่ง, Diversity Filter (ไม่ซ้ำประเภท), Freshness Boost, Business Rules
7. **Apply Filters / กรองผลลัพธ์** — กรองตาม Region, Age Rating, Already Watched, Entitlement Tier
8. **Build Home Screen / สร้างหน้าแรก** — จัดเรียง rows: Continue Watching, Top Picks, Trending, New Releases, "Because You Watched"
9. **A/B Test / ทดสอบ A/B** — กำหนด variant สำหรับ Layout, Algorithm, Artwork เพื่อหาสิ่งที่ดีที่สุด
10. **Track Impressions / บันทึกผลลัพธ์** — เก็บ impressions & clicks เป็น feedback loop กลับไปปรับปรุง model

---

### 6. Continue Watching Flow / Flow การดูต่อจากที่ค้างไว้

```
┌─────────────────┐
│  During         │
│  Playback       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Save Progress  │
│  Periodically   │
│  (Every 10s)    │
│  - Content ID   │
│  - Position (s) │
│  - Duration     │
│  - Timestamp    │
│  - Device ID    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Sync Across    │
│  Devices        │
│  (Cloud Sync)   │
│  - Phone        │
│  - Tablet       │
│  - Smart TV     │
│  - Web Browser  │
│  - Game Console │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  User Pauses /  │
│  Closes App     │
│  - Final Save   │
│  - Mark Partial │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Later: User    │
│  Opens App      │
│  (Any Device)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  "Continue      │
│  Watching" Row  │
│  - Sorted by    │
│    Last Watched │
│  - Progress Bar │
│  - Time Left    │
│  - Thumbnail at │
│    Stop Point   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  User Taps      │
│  Content        │
│  - Resume at    │
│    Saved        │
│    Position     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Playback       │
│  Resumes        │
└────────┬────────┘
         │
         ▼ (Video Ends)
┌─────────────────┐
│  Content        │
│  Completed?     │
└────────┬────────┘
         │
    ┌────┴──────────┐
    │               │
    ▼               ▼
┌──────────┐  ┌──────────────┐
│  Movie   │  │  Series      │
│  (Single)│  │  Episode     │
└──┬───────┘  └──┬───────────┘
   │              │
   │              ▼
   │         ┌──────────────┐
   │         │  Check Next  │
   │         │  Episode     │
   │         └──┬───────────┘
   │            │
   │       ┌────┴────┐
   │       │         │
   │       ▼         ▼
   │  ┌────────┐ ┌────────┐
   │  │Has Next│ │Season  │
   │  │Episode │ │Finale  │
   │  └──┬─────┘ └──┬─────┘
   │     │          │
   │     ▼          ▼
   │  ┌──────────┐ ┌──────────────┐
   │  │ Show     │ │ Check Next   │
   │  │ "Next    │ │ Season       │
   │  │  Episode"│ │ Available?   │
   │  │ Countdown│ │ - Auto-play  │
   │  │ (10s)    │ │   S2E1       │
   │  └──┬───────┘ │ - "Complete" │
   │     │         │   Badge      │
   │     ▼         └──────────────┘
   │  ┌──────────┐
   │  │ Auto-play│
   │  │ Next     │
   │  │ Episode  │
   │  └──────────┘
   │
   ▼
┌─────────────────┐
│  Mark as        │
│  Watched        │
│  - Remove from  │
│    "Continue    │
│    Watching"    │
│  - Add to       │
│    "Watched"    │
│  - Update Reco  │
│    Engine       │
└─────────────────┘
```

**ขั้นตอนการทำงาน / Steps:**

1. **Save Progress / บันทึก Progress** — ระหว่างเล่นจะบันทึกตำแหน่งทุก 10 วินาที (Content ID, Position, Duration, Timestamp, Device)
2. **Cross-Device Sync / ซิงค์ข้ามอุปกรณ์** — ใช้ Cloud Sync เพื่อให้ดูต่อจากอุปกรณ์ไหนก็ได้ (Phone, Tablet, TV, Web, Console)
3. **Pause / Close / หยุด/ปิดแอป** — บันทึกตำแหน่งสุดท้าย ทำเครื่องหมาย Partial View
4. **Continue Watching Row / แถว "ดูต่อ"** — เรียงตามเวลาล่าสุด แสดง Progress Bar, เวลาที่เหลือ, Thumbnail ตรงจุดที่หยุด
5. **Resume / ดูต่อ** — กดแล้วเล่นต่อจากตำแหน่งที่บันทึกไว้ทันที
6. **Episode Auto-play / เล่นตอนต่อไปอัตโนมัติ** — เมื่อตอนจบจะแสดง Countdown 10 วินาทีแล้ว auto-play ตอนถัดไป
7. **Season Transition / ข้าม Season** — ถ้าจบ season จะตรวจว่ามี season ถัดไปหรือไม่ ถ้ามีจะ auto-play S2E1
8. **Mark Watched / ทำเครื่องหมายดูแล้ว** — ลบออกจาก "Continue Watching", เพิ่มใน "Watched", อัปเดต Recommendation Engine

---

### 7. Download / Offline Flow / Flow การดาวน์โหลดดูแบบออฟไลน์

```
┌─────────────────┐
│  User Taps      │
│  "Download"     │
│  on Content     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check          │
│  Entitlement    │
│  - Plan allows  │
│    downloads?   │
│  - Download     │
│    limit?       │
│  - Device limit?│
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Allow │  │Deny      │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► "Upgrade Plan" / "Limit Reached"
   │
   ▼
┌─────────────────┐
│  Check Content  │
│  Download Rights│
│  - Content Owner│
│    allows       │
│    offline?     │
│  - Region       │
│    restriction? │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Allow │  │Deny  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► "Not Available for Download"
   │
   ▼
┌─────────────────┐
│  Select Quality │
│  - High (1080p) │
│  - Medium (720p)│
│  - Low (480p)   │
│  Show Est. Size │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Request        │
│  Offline DRM    │
│  License        │
│  - Persistent   │
│    License      │
│  - Expiry Timer │
│  (48h default)  │
│  - Renewal      │
│    Required     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Download       │
│  Encrypted      │
│  Segments       │
│  - Background   │
│    Download     │
│  - Resume on    │
│    Reconnect    │
│  - Progress     │
│    Tracking     │
│  - WiFi-only    │
│    Option       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Download       │
│  Complete       │
│  - Store        │
│    Locally      │
│  - Encrypted    │
│    on Disk      │
│  - Update UI    │
│    (✓ icon)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Offline        │
│  Playback       │
│  - No Network   │
│    Required     │
│  - Local DRM    │
│    Decrypt      │
│  - Same Player  │
│    Experience   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Expiry Timer   │
│  Countdown      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────────┐ ┌──────────┐
│Still     │ │Expired   │
│Valid     │ │          │
└──┬───────┘ └──┬───────┘
   │             │
   │             ▼
   │        ┌──────────────┐
   │        │  Re-authorize│
   │        │  - Connect   │
   │        │    Online    │
   │        │  - Verify    │
   │        │    Sub       │
   │        │  - Renew     │
   │        │    License   │
   │        └──┬───────────┘
   │           │
   │      ┌────┴────┐
   │      │         │
   │      ▼         ▼
   │  ┌──────┐  ┌──────┐
   │  │Valid │  │No Sub│
   │  │Sub   │  │      │
   │  └──┬───┘  └──┬───┘
   │     │         │
   │     │         └──► Delete Downloaded Content
   │     │
   │     ▼
   │  ┌──────────────┐
   │  │  Renew       │
   │  │  License     │
   │  │  + Reset     │
   │  │  Expiry      │
   │  └──────────────┘
   │
   ▼
┌─────────────────┐
│  Continue       │
│  Offline        │
│  Playback       │
└─────────────────┘
```

**ขั้นตอนการทำงาน / Steps:**

1. **Tap Download / กดดาวน์โหลด** — ผู้ใช้กดปุ่ม Download บนเนื้อหาที่ต้องการ
2. **Check Entitlement / ตรวจสอบสิทธิ์** — ตรวจว่า plan อนุญาตดาวน์โหลดไหม, ถึง limit หรือยัง, จำนวนอุปกรณ์
3. **Check Content Rights / ตรวจสอบสิทธิ์เนื้อหา** — บางเนื้อหา Content Owner ไม่อนุญาตดาวน์โหลด หรือมีข้อจำกัด region
4. **Select Quality / เลือกคุณภาพ** — เลือก 1080p/720p/480p แสดงขนาดไฟล์โดยประมาณ
5. **Request Offline DRM License / ขอ Persistent License** — ขอ DRM License แบบ offline พร้อม expiry timer (ค่าเริ่มต้น 48 ชั่วโมง)
6. **Download Encrypted Segments / ดาวน์โหลดไฟล์เข้ารหัส** — ดาวน์โหลดเป็น background, รองรับ resume เมื่อกลับมาออนไลน์, มีตัวเลือก WiFi-only
7. **Download Complete / ดาวน์โหลดเสร็จ** — เก็บไฟล์เข้ารหัสบนเครื่อง แสดง ✓ icon
8. **Offline Playback / เล่นแบบออฟไลน์** — ไม่ต้องใช้เน็ต ถอดรหัส DRM แบบ local ประสบการณ์เหมือนออนไลน์
9. **Expiry Timer / นับเวลาหมดอายุ** — เมื่อหมดอายุต้องเชื่อมต่อออนไลน์เพื่อ re-authorize
10. **Re-authorize / ยืนยันตัวตนใหม่** — เชื่อมต่อออนไลน์ ตรวจว่ายัง subscribe อยู่ ถ้าใช่จะ renew license ถ้าไม่จะลบไฟล์

---

### 8. Live Streaming Flow / Flow การถ่ายทอดสด

```
┌─────────────────┐
│  Broadcaster    │
│  Setup          │
│  - Camera/      │
│    Encoder      │
│  - OBS/Wire-   │
│    cast/HW     │
│  - RTMP/SRT    │
│    Ingest URL  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Ingest Server  │
│  Receives       │
│  Live Stream    │
│  - RTMP         │
│  - SRT          │
│  - WebRTC       │
│  - Auth Token   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Input          │
│  Validation     │
│  - Stream Key   │
│    Valid?       │
│  - Codec OK?    │
│  - Bitrate      │
│    Within Range?│
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Reject Stream / Notify Broadcaster
   │
   ▼
┌─────────────────┐
│  Live Transcode │
│  (Real-time)    │
│  - ABR Ladder   │
│  (1080p/720p/   │
│   480p/360p)    │
│  - Low-Latency  │
│    Encode       │
│  - Audio Norm.  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Package for    │
│  Distribution   │
│  - LL-HLS       │
│  (Low-Latency   │
│   HLS)          │
│  - LL-DASH      │
│  - CMAF Chunked │
│  Segment: 1-2s  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  CDN Push       │
│  (Multi-Region) │
│  - Origin       │
│    Shield       │
│  - Edge Pop     │
│    Distribution │
│  - Anycast DNS  │
└────────┬────────┘
         │
    ┌────┴────────────────────┐
    │              │          │
    ▼              ▼          ▼
┌──────────┐ ┌──────────┐ ┌──────────┐
│  Live    │ │  Live    │ │  DVR /   │
│  Player  │ │  Chat    │ │  Timeshift│
│          │ │          │ │          │
│ - Join   │ │ - WebSoc.│ │ - Record │
│   Live   │ │ - Moder- │ │   to     │
│ - ABR    │ │   ation  │ │   Storage│
│ - DRM    │ │ - Emoji  │ │ - Seek   │
│ - Viewer │ │ - Slow   │ │   Back   │
│   Count  │ │   Mode   │ │ - Pause  │
│ - Low    │ │ - Spam   │ │   Live   │
│   Latency│ │   Filter │ │ - Catch  │
│   (2-5s) │ │ - Poll/  │ │   Up     │
│          │ │   Q&A    │ │          │
└──────────┘ └──────────┘ └──┬───────┘
                             │
                             ▼
                        ┌──────────────┐
                        │  After Live  │
                        │  Ends        │
                        └──┬───────────┘
                           │
                           ▼
                        ┌──────────────┐
                        │  VOD         │
                        │  Conversion  │
                        │  - Full      │
                        │    Recording │
                        │  - Highlights│
                        │    Clipping  │
                        │  - Chapters  │
                        │  - Metadata  │
                        │  - Thumbnail │
                        └──┬───────────┘
                           │
                           ▼
                        ┌──────────────┐
                        │  Publish as  │
                        │  VOD Content │
                        │  in Catalog  │
                        └──────────────┘
```

**ขั้นตอนการทำงาน / Steps:**

1. **Broadcaster Setup / ตั้งค่าผู้ถ่ายทอด** — ตั้งค่ากล้อง/Encoder, ใช้ OBS/Wirecast/Hardware Encoder, รับ RTMP/SRT Ingest URL
2. **Ingest Server / เซิร์ฟเวอร์รับสตรีม** — รับ live stream ผ่าน RTMP, SRT หรือ WebRTC พร้อมตรวจ Auth Token
3. **Input Validation / ตรวจสอบ Input** — ตรวจ Stream Key, Codec compatibility, Bitrate range
4. **Live Transcode / แปลงสดแบบ Real-time** — แปลงเป็นหลาย resolution (ABR Ladder), encode แบบ Low-Latency, normalize audio
5. **Package / จัดแพ็กเกจ** — แพ็กเป็น LL-HLS (Low-Latency HLS), LL-DASH, CMAF Chunked ขนาด segment 1-2 วินาที
6. **CDN Push / กระจาย CDN** — Push ไปหลาย region ผ่าน Origin Shield, Edge PoPs, Anycast DNS
7. **Live Player / เครื่องเล่นสด** — เข้าร่วมชม Live, ABR, DRM, แสดงจำนวนผู้ชม, Low-Latency 2-5 วินาที
8. **Live Chat / แชทสด** — WebSocket สำหรับแชท, ระบบ Moderation, Emoji, Slow Mode, Spam Filter, Poll/Q&A
9. **DVR / Timeshift / ย้อนกลับ** — บันทึกลง storage ระหว่างถ่ายทอด ให้ผู้ชมย้อนกลับ หยุดชั่วคราว หรือไล่ทัน
10. **VOD Conversion / แปลงเป็น VOD** — หลังจบ live จะแปลงเป็น VOD พร้อม Full Recording, Highlights Clipping, Chapters
11. **Publish as VOD / เผยแพร่เป็น VOD** — เพิ่มเข้า Content Catalog ให้ดูย้อนหลังได้

---

### 9. Content Moderation / Age Rating Flow / Flow การตรวจสอบเนื้อหาและเรทติ้ง

```
┌─────────────────┐
│  New Content    │
│  Uploaded       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auto           │
│  Classification │
│  (AI/ML)        │
│  - Nudity       │
│    Detection    │
│  - Violence     │
│    Detection    │
│  - Language     │
│    Analysis     │
│  - Drug/Smoking │
│  - Hate Speech  │
│  - Audio        │
│    Profanity    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Confidence     │
│  Scores         │
│  per Category   │
└────────┬────────┘
         │
    ┌────┴──────────────────────┐
    │              │            │
    ▼              ▼            ▼
┌──────────┐ ┌──────────┐ ┌──────────┐
│High      │ │Medium    │ │Low       │
│Confidence│ │Confidence│ │Confidence│
│(>90%)    │ │(50-90%)  │ │(<50%)    │
└──┬───────┘ └──┬───────┘ └──┬───────┘
   │             │            │
   │             ▼            │
   │        ┌──────────┐     │
   │        │  Manual  │     │
   │        │  Review  │     │
   │        │  Queue   │     │
   │        └──┬───────┘     │
   │           │             │
   │      ┌────┴────┐       │
   │      │         │       │
   │      ▼         ▼       │
   │  ┌──────┐  ┌──────┐   │
   │  │Approve│ │Override│   │
   │  │AI     │ │Rating │   │
   │  └──┬───┘ └──┬────┘   │
   │     │        │        │
   └─────┴────────┴────────┘
         │
         ▼
┌─────────────────┐
│  Assign Age     │
│  Rating         │
│  - G (General)  │
│  - PG           │
│  - PG-13        │
│  - R (Restrict) │
│  - NC-17        │
│  + Content      │
│    Descriptors  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Store Rating   │
│  + Descriptors  │
│  in Metadata    │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────────┐
│  Parental Controls Enforcement          │
│                                         │
│  ┌──────────────┐  ┌────────────────┐   │
│  │  Kids Profile│  │  PIN-Protected │   │
│  │              │  │  Content       │   │
│  │  - Auto-     │  │                │   │
│  │    filter    │  │  - Require PIN │   │
│  │    to G/PG   │  │    for R/NC-17 │   │
│  │  - Dedicated │  │  - Per-Profile │   │
│  │    UI        │  │    Setting     │   │
│  │  - No Search │  │  - Timeout     │   │
│  │    for Adult │  │    After 15min │   │
│  │  - Curated   │  │                │   │
│  │    Catalog   │  │                │   │
│  └──────────────┘  └────────────────┘   │
│                                         │
│  ┌──────────────┐  ┌────────────────┐   │
│  │  Maturity    │  │  Viewing       │   │
│  │  Rating      │  │  Restrictions  │   │
│  │  per Profile │  │                │   │
│  │              │  │  - Block       │   │
│  │  - Profile   │  │    Content     │   │
│  │    Level     │  │    Above       │   │
│  │    Setting   │  │    Rating      │   │
│  │  - Override  │  │  - Show        │   │
│  │    by Parent │  │    Warning     │   │
│  │              │  │    Card        │   │
│  └──────────────┘  └────────────────┘   │
└─────────────────────────────────────────┘
```

**ขั้นตอนการทำงาน / Steps:**

1. **Content Uploaded / อัปโหลดเนื้อหาใหม่** — เมื่อมีเนื้อหาใหม่เข้าระบบ จะเข้าสู่กระบวนการตรวจสอบอัตโนมัติ
2. **Auto Classification / จำแนกอัตโนมัติ** — ใช้ AI/ML ตรวจจับ Nudity, Violence, Language, Drug/Smoking, Hate Speech, Audio Profanity
3. **Confidence Scores / คะแนนความมั่นใจ** — สร้างคะแนนความมั่นใจแต่ละหมวดหมู่
4. **High Confidence (>90%) / ความมั่นใจสูง** — อนุมัติอัตโนมัติ กำหนด rating ทันที
5. **Medium Confidence (50-90%) / ความมั่นใจปานกลาง** — ส่งเข้าคิว Manual Review ให้ผู้ตรวจสอบมนุษย์ตัดสิน
6. **Manual Review / ตรวจสอบด้วยมนุษย์** — ผู้ตรวจสอบอนุมัติผล AI หรือ override rating
7. **Assign Age Rating / กำหนดเรทติ้ง** — กำหนด G, PG, PG-13, R, NC-17 พร้อม Content Descriptors (Violence, Language, Nudity)
8. **Kids Profile / โปรไฟล์เด็ก** — กรองอัตโนมัติเฉพาะ G/PG, UI เฉพาะเด็ก, ไม่แสดงเนื้อหาผู้ใหญ่ในการค้นหา
9. **PIN Protection / ป้องกันด้วย PIN** — เนื้อหา R/NC-17 ต้องใส่ PIN, ตั้งค่าได้ต่อ Profile, หมดอายุหลัง 15 นาที
10. **Maturity Rating per Profile / เรทติ้งต่อโปรไฟล์** — ตั้งระดับ maturity ต่อ profile ได้ ผู้ปกครอง override ได้
11. **Viewing Restrictions / ข้อจำกัดการดู** — บล็อกเนื้อหาเกินเรท, แสดง Warning Card ก่อนเล่น

---

### 10. Analytics & Engagement Flow / Flow การวิเคราะห์และการมีส่วนร่วม

```
┌─────────────────┐
│  Data Sources   │
│  (Real-time)    │
└────────┬────────┘
         │
    ┌────┴──────────────────────────┐
    │         │          │          │
    ▼         ▼          ▼          ▼
┌────────┐┌────────┐┌────────┐┌────────┐
│Player  ││App     ││Backend ││CDN     │
│Events  ││Events  ││Events  ││Logs    │
│        ││        ││        ││        │
│- Play  ││- Page  ││- Auth  ││- Req/s │
│- Pause ││  View  ││- Sub   ││- Bytes │
│- Seek  ││- Search││  Change││  Sent  │
│- Buffer││- Click ││- Error ││- Cache │
│- Error ││- Scroll││        ││  Hit   │
│- QoS   ││        ││        ││        │
└───┬────┘└───┬────┘└───┬────┘└───┬────┘
    │         │         │         │
    └─────────┴─────────┴─────────┘
                   │
                   ▼
┌─────────────────┐
│  Event Ingestion│
│  Pipeline       │
│  (Kafka/Kinesis)│
│  - Schema       │
│    Validation   │
│  - Enrichment   │
│  - Dedup        │
└────────┬────────┘
         │
    ┌────┴──────────┐
    │               │
    ▼               ▼
┌──────────┐  ┌──────────────┐
│Real-time │  │  Batch       │
│Processing│  │  Processing  │
│(Flink/   │  │  (Spark/     │
│ Spark    │  │   BigQuery)  │
│ Streaming│  │              │
│          │  │  - Daily     │
│- Live    │  │    Aggreg.   │
│  Viewer  │  │  - User      │
│  Count   │  │    Cohorts   │
│- Trending│  │  - Content   │
│  Score   │  │    Perf.     │
│- Alerts  │  │  - Revenue   │
│          │  │    Report    │
└──┬───────┘  └──┬───────────┘
   │              │
   └──────────────┘
         │
         ▼
┌─────────────────────────────────────────┐
│  Analytics Dashboard                    │
│                                         │
│  ┌──────────────┐  ┌────────────────┐   │
│  │  View Count  │  │  Watch Time    │   │
│  │              │  │                │   │
│  │  - Total     │  │  - Total Hours │   │
│  │    Views     │  │  - Avg per     │   │
│  │  - Unique    │  │    User        │   │
│  │    Viewers   │  │  - Per Content │   │
│  │  - Per Region│  │  - Per Device  │   │
│  └──────────────┘  └────────────────┘   │
│                                         │
│  ┌──────────────┐  ┌────────────────┐   │
│  │  Completion  │  │  Drop-off      │   │
│  │  Rate        │  │  Analysis      │   │
│  │              │  │                │   │
│  │  - % Watched │  │  - Minute-by-  │   │
│  │    >90%      │  │    Minute      │   │
│  │  - By Genre  │  │    Retention   │   │
│  │  - By Plan   │  │  - Common Exit │   │
│  │  - By Device │  │    Points      │   │
│  │              │  │  - Heatmap     │   │
│  └──────────────┘  └────────────────┘   │
│                                         │
│  ┌──────────────┐  ┌────────────────┐   │
│  │  QoS Metrics │  │  Business KPIs │   │
│  │              │  │                │   │
│  │  - Start Time│  │  - MRR / ARR   │   │
│  │  - Rebuffer  │  │  - Churn Rate  │   │
│  │    Rate      │  │  - LTV         │   │
│  │  - Bitrate   │  │  - CAC         │   │
│  │    Average   │  │  - ARPU        │   │
│  │  - Error Rate│  │  - Trial Conv. │   │
│  └──────────────┘  └────────────────┘   │
└─────────────────────────────────────────┘
         │
         ▼
┌─────────────────┐
│  A/B Testing    │
│  Framework      │
│  - Experiment   │
│    Definition   │
│  - User Segment │
│    Assignment   │
│  - Metric       │
│    Tracking     │
│  - Statistical  │
│    Significance │
│  - Auto Winner  │
│    Selection    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Actionable     │
│  Insights       │
│  - Content      │
│    Acquisition  │
│    Decisions    │
│  - UI/UX        │
│    Optimization │
│  - Personalize  │
│    Marketing    │
│  - Predict      │
│    Churn Risk   │
└─────────────────┘
```

**ขั้นตอนการทำงาน / Steps:**

1. **Data Sources / แหล่งข้อมูล** — เก็บ events จาก 4 แหล่ง: Player (Play, Pause, Seek, Buffer, QoS), App (Page View, Search, Click), Backend (Auth, Sub Change), CDN (Req/s, Bytes, Cache Hit)
2. **Event Ingestion Pipeline / ท่อนำเข้าข้อมูล** — ผ่าน Kafka/Kinesis ทำ Schema Validation, Enrichment (เพิ่ม user/content data), Deduplication
3. **Real-time Processing / ประมวลผลแบบ Real-time** — ใช้ Flink/Spark Streaming คำนวณ Live Viewer Count, Trending Score, Alerts
4. **Batch Processing / ประมวลผลแบบ Batch** — ใช้ Spark/BigQuery ทำ Daily Aggregation, User Cohorts, Content Performance, Revenue Report
5. **View Count / จำนวนการดู** — Total Views, Unique Viewers, Per Region
6. **Watch Time / เวลาดู** — Total Hours, Average per User, Per Content, Per Device
7. **Completion Rate / อัตราดูจบ** — เปอร์เซ็นต์ที่ดูมากกว่า 90%, แยกตาม Genre, Plan, Device
8. **Drop-off Analysis / วิเคราะห์การเลิกดู** — Minute-by-Minute Retention, Common Exit Points, Heatmap
9. **QoS Metrics / ตัวชี้วัดคุณภาพ** — Video Start Time, Rebuffer Rate, Average Bitrate, Error Rate
10. **Business KPIs / ตัวชี้วัดธุรกิจ** — MRR/ARR, Churn Rate, LTV, CAC, ARPU, Trial Conversion
11. **A/B Testing / ทดสอบ A/B** — สร้าง Experiment, กำหนด User Segment, ติดตาม Metrics, ตรวจ Statistical Significance, เลือกผู้ชนะอัตโนมัติ
12. **Actionable Insights / ข้อมูลเชิงปฏิบัติ** — นำไปใช้ตัดสินใจซื้อ content, ปรับ UI/UX, ทำ personalized marketing, ทำนาย churn

---

## 📝 Notes / หมายเหตุ

### CDN Architecture / สถาปัตยกรรม CDN

- **Multi-CDN Strategy:** ใช้หลาย CDN provider (CloudFront, Akamai, Fastly, Cloudflare) เพื่อความ redundancy และ cost optimization
- **Origin Shield:** ใช้ Origin Shield layer ป้องกัน Origin Server จากโหลดสูง ลด origin fetch ลง 90%+
- **Edge PoPs:** กระจาย Points of Presence ทั่วโลก ให้ content อยู่ใกล้ผู้ใช้มากที่สุด (latency < 50ms)
- **Prefetch / Predictive:** พรีโหลด segment ถัดไปล่วงหน้า และ predictive caching ตาม patterns การดู
- **Token Authentication:** ใช้ signed URL / token สำหรับทุก segment request ป้องกัน hotlinking
- **Real-time Switching:** สลับ CDN แบบ real-time ตาม QoS metrics (latency, error rate, throughput)

### DRM (Digital Rights Management) / การจัดการสิทธิ์ดิจิทัล

| DRM System | Platform | Encryption | License Server |
| --- | --- | --- | --- |
| **Widevine** | Android, Chrome, Smart TV | CENC (AES-128 CTR) | Google License Server |
| **FairPlay** | iOS, macOS, Safari, Apple TV | CBCS (AES-128 CBC) | Apple FPS Server |
| **PlayReady** | Windows, Xbox, Smart TV | CENC (AES-128 CTR) | Microsoft License Server |

- **Multi-DRM:** ใช้ CPIX (Content Protection Information Exchange) เป็นมาตรฐานในการจัดการ key สำหรับหลาย DRM
- **CENC (Common Encryption):** เข้ารหัสครั้งเดียว ถอดรหัสได้ด้วยหลาย DRM system
- **Security Levels:** Widevine L1 (Hardware TEE), L2 (Software CDM), L3 (Software Only) — 4K content ต้อง L1 เท่านั้น
- **HDCP Enforcement:** กำหนด HDCP version ตาม resolution (HDCP 2.2 สำหรับ 4K)
- **License Rotation:** หมุน encryption key เป็นระยะเพื่อลดผลกระทบหาก key รั่วไหล
- **Forensic Watermarking:** ฝัง invisible watermark ระบุตัวตนผู้ใช้ที่แชร์เนื้อหาอย่างผิดกฎหมาย

### Performance / ประสิทธิภาพ

- **Video Start Time:** < 2 วินาที (P95) — ใช้ preload manifest + first segment, low-latency CDN
- **Rebuffer Rate:** < 0.5% — ใช้ ABR algorithm ที่ปรับตัวเร็ว, buffer ahead 30 วินาที+
- **Time to First Frame:** < 1.5 วินาที — ใช้ preconnect CDN, prefetch manifest
- **ABR Switch Time:** < 500ms — ใช้ CMAF low-latency chunks, ลด segment duration
- **Concurrent Streams:** รองรับ 1M+ concurrent ด้วย horizontal scaling + CDN offload
- **API Response Time:** < 200ms (P95) สำหรับ metadata, < 100ms สำหรับ bookmark/progress
- **Search Latency:** < 300ms — ใช้ Elasticsearch/Algolia + caching
- **Recommendation:** < 500ms — ใช้ pre-computed recommendations + real-time scoring layer

### Scalability / ความสามารถในการขยาย

- **Microservices Architecture:** แยก service ตาม domain (Catalog, Playback, Subscription, Recommendation, Analytics)
- **Auto-scaling:** ใช้ Kubernetes HPA (Horizontal Pod Autoscaler) ปรับจำนวน pod ตาม CPU/Memory/Custom Metrics
- **Database Sharding:** แบ่ง user data ตาม user_id hash, content data ตาม region
- **Read Replicas:** ใช้ Read Replica สำหรับ Catalog queries, Recommendation reads
- **Event-Driven:** ใช้ Kafka/SQS สำหรับ async processing (transcoding, analytics, notifications)
- **Caching Layers:**
  - L1: Application-level cache (in-memory)
  - L2: Redis/Memcached (session, user preferences, hot content)
  - L3: CDN Edge cache (manifests, segments, thumbnails)
- **Global Distribution:** Multi-region deployment (US, EU, APAC) ด้วย DNS-based routing

### Monetization Models / รูปแบบการสร้างรายได้

| Model | คำย่อ | คำอธิบาย | ตัวอย่าง |
| --- | --- | --- | --- |
| **Subscription VOD** | SVOD | สมัครสมาชิกรายเดือน/ปี ดูไม่จำกัด | Netflix, Disney+ |
| **Ad-Supported VOD** | AVOD | ดูฟรีมีโฆษณา | YouTube, Tubi |
| **Transactional VOD** | TVOD | ซื้อ/เช่าเป็นรายเรื่อง | iTunes, Google Play |
| **Freemium** | — | ฟรีบางส่วน premium ที่เหลือ | Peacock, Hulu |
| **Hybrid** | — | ผสม SVOD + AVOD (ราคาถูกลง + โฆษณา) | Netflix Basic with Ads |
| **Premium VOD** | PVOD | ฉายพร้อมโรง/ก่อน ราคาสูง | Theater-at-home |

**Ad Integration (AVOD/Hybrid):**
- **SSAI (Server-Side Ad Insertion):** แทรกโฆษณาฝั่ง server ป้องกัน ad blocker ให้ประสบการณ์ seamless
- **CSAI (Client-Side Ad Insertion):** แทรกฝั่ง client ยืดหยุ่นกว่าแต่ถูก block ได้
- **Ad Pods:** จัดกลุ่มโฆษณา pre-roll (ก่อนเล่น), mid-roll (กลางคลิป), post-roll (หลังจบ)
- **Frequency Capping:** จำกัดจำนวนครั้งที่ผู้ใช้เห็นโฆษณาเดียวกัน
- **Programmatic:** ใช้ VAST/VPAID/VMAP สำหรับ programmatic ad serving

### Technology Stack (Recommended) / เทคโนโลยีที่แนะนำ

| Layer | Technology | Purpose |
| --- | --- | --- |
| **Video Pipeline** | FFmpeg, AWS MediaConvert, GCP Transcoder | Transcoding |
| **Packaging** | Shaka Packager, Bento4 | HLS/DASH packaging + DRM |
| **DRM** | BuyDRM, PallyCon, Axinom | Multi-DRM license server |
| **CDN** | CloudFront, Akamai, Fastly | Content delivery |
| **Player** | Shaka Player, ExoPlayer, AVPlayer, Bitmovin | Client-side playback |
| **Streaming** | Kafka, Amazon Kinesis | Event streaming |
| **Processing** | Apache Flink, Spark Streaming | Real-time analytics |
| **Search** | Elasticsearch, Algolia | Content search |
| **Recommendation** | TensorFlow, PyTorch, AWS Personalize | ML models |
| **Storage** | S3, GCS | Object storage |
| **Database** | PostgreSQL, DynamoDB, Redis, Cassandra | Data storage |
| **Orchestration** | Kubernetes, ECS | Container orchestration |
| **Monitoring** | Prometheus, Grafana, Datadog, Conviva | Observability + QoE |

---

**Last Updated:** February 24, 2026
