# Dating App System Flow / Flow ระบบแอปหาคู่

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบแอปหาคู่ (Dating App) ครอบคลุมกระบวนการสำคัญตั้งแต่การสร้างโปรไฟล์ การค้นหาและ Swipe ระบบ Matching การแชท ฟีเจอร์พรีเมียม การยืนยันรูปภาพ ความปลอดภัยและ Moderation การจัดการตำแหน่ง และการ Boost โปรไฟล์

> **หมายเหตุ:** ระบบ Dating App ต้องให้ความสำคัญสูงสุดกับความปลอดภัยของผู้ใช้ (User Safety), ความเป็นส่วนตัว (Privacy), ระบบแนะนำที่แม่นยำ (Recommendation Algorithm), และประสบการณ์ผู้ใช้ที่ลื่นไหล (Smooth UX)

---

## 🔄 Core Flows / Flow หลัก

### 1. Profile Creation Flow / Flow การสร้างโปรไฟล์

```
┌─────────────────┐
│  User Opens     │
│  App (First     │
│  Time)          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Registration   │
│  - Phone Number │
│  - or Email     │
│  - or Social    │
│    Login        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify Phone / │
│  Email (OTP)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Basic Info     │
│  - First Name   │
│  - Date of Birth│
│  - Gender       │
│  - Gender       │
│    Interested In│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Upload Photos  │
│  - Minimum 2    │
│  - Maximum 9    │
│  - AI Face      │
│    Detection    │
│  - No Group     │
│    Photo First  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Write Bio      │
│  - Max 500 chars│
│  - Prompts      │
│    (Optional)   │
│  - "I enjoy..." │
│  - "Looking for"│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select         │
│  Interests      │
│  - Music        │
│  - Sports       │
│  - Travel       │
│  - Food         │
│  - Movies       │
│  - Gaming ฯลฯ   │
│  (Min 3, Max 10)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Preferences│
│  - Age Range    │
│  - Distance     │
│    Range (km)   │
│  - Show Me      │
│    (Men/Women/  │
│     Everyone)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Location       │
│  Permission     │
│  (GPS)          │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Allow │  │Deny      │
│      │  │(Manual   │
│      │  │Location) │
└──┬───┘  └──┬───────┘
   │         │
   └────┬────┘
        │
        ▼
┌─────────────────┐
│  Profile        │
│  Verification   │
│  (Optional)     │
│  → Go to Photo  │
│    Verification │
│    Flow         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Profile Ready  │
│  Start          │
│  Discovering!   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Registration / ลงทะเบียน**
   - สมัครด้วยหมายเลขโทรศัพท์ (แนะนำ), อีเมล, หรือ Social Login (Apple/Google/Facebook)
   - ยืนยัน OTP ผ่าน SMS หรืออีเมล
   - ป้องกัน Fake Account ด้วย Device Fingerprint

2. **Basic Info / ข้อมูลพื้นฐาน**
   - ชื่อจริง (ไม่สามารถเปลี่ยนได้ง่าย)
   - วันเกิด (ต้องอายุ 18+ , คำนวณอายุจากวันเกิด)
   - เพศ + เพศที่สนใจ (รองรับ Non-binary Options)

3. **Upload Photos / อัปโหลดรูปภาพ**
   - ขั้นต่ำ 2 รูป, สูงสุด 9 รูป
   - AI ตรวจจับใบหน้า (ต้องมีใบหน้าในรูปแรก)
   - AI กรองรูปไม่เหมาะสม (NSFW Detection)
   - ไม่อนุญาตรูปกลุ่มเป็นรูปแรก

4. **Write Bio / เขียนข้อมูลแนะนำตัว**
   - ข้อความไม่เกิน 500 ตัวอักษร
   - Prompts ช่วยเริ่มต้น: "สิ่งที่ฉันชอบทำ...", "กำลังมองหา..."
   - กรองคำหยาบและข้อมูลส่วนตัว (เบอร์โทร, ID Line)

5. **Select Interests / เลือกความสนใจ**
   - เลือก 3-10 หัวข้อ จากหมวดหมู่ (ดนตรี, กีฬา, ท่องเที่ยว ฯลฯ)
   - ใช้ในการจับคู่ (Common Interests Matching)

6. **Set Preferences / ตั้งค่าการค้นหา**
   - ช่วงอายุ (เช่น 25-35 ปี)
   - ระยะห่าง (เช่น ภายใน 50 กม.)
   - แสดงโปรไฟล์: ชาย/หญิง/ทุกเพศ

---

### 2. Discovery / Swipe Flow / Flow การค้นหาและ Swipe

```
┌─────────────────┐
│  Open Discovery │
│  Screen         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Load Profile   │
│  Queue          │
│  (Recommendation│
│   Algorithm)    │
│                 │
│  Factors:       │
│  - Distance     │
│  - Age Pref.    │
│  - Interests    │
│  - ELO Score    │
│  - Activity     │
│  - Like History │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Display        │
│  Profile Card   │
│  - Photos       │
│  - Name, Age    │
│  - Distance     │
│  - Bio          │
│  - Interests    │
│  - Verified ✓   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  User Action    │
└────────┬────────┘
         │
    ┌────┼──────────┐
    │    │          │
    ▼    ▼          ▼
┌──────┐┌──────┐┌──────────┐
│Swipe ││Swipe ││Super     │
│Left  ││Right ││Like ⭐   │
│(Pass)││(Like)││(Premium) │
└──┬───┘└──┬───┘└──┬───────┘
   │       │       │
   ▼       ▼       ▼
┌──────┐┌──────┐┌──────────┐
│Record││Record││Record +  │
│"PASS"││"LIKE"││"SUPER    │
│      ││      ││ LIKE"    │
│      ││      ││Notify    │
│      ││      ││Target    │
└──┬───┘└──┬───┘└──┬───────┘
   │       │       │
   │       ▼       │
   │  ┌────────┐   │
   │  │Check   │   │
   │  │Mutual  │◄──┘
   │  │Like?   │
   │  └───┬────┘
   │ ┌────┴────┐
   │ │         │
   │ ▼         ▼
   │┌──────┐┌──────┐
   ││Match!││No    │
   ││      ││Match │
   ││      ││Yet   │
   │└──┬───┘└──────┘
   │   │
   │   └──► Go to
   │        Matching Flow
   │
   ▼
┌─────────────────┐
│  Load Next      │
│  Profile        │
│  (Continue      │
│   Swiping)      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Load Profile Queue / โหลดคิวโปรไฟล์**
   - **Recommendation Algorithm** คัดเลือกโปรไฟล์ตาม:
     - ระยะห่างจากตำแหน่งผู้ใช้
     - ตรงกับ Preference (อายุ, เพศ)
     - Interests ที่ตรงกัน (Common Interests Score)
     - ELO Score (คะแนนความนิยม)
     - Activity Score (ใช้งานล่าสุดเมื่อไหร่)
     - Collaborative Filtering (คนที่มีรสนิยมคล้ายกัน Like ใคร)
   - โหลดล่วงหน้า 20-50 โปรไฟล์ (Pre-fetch)

2. **Display Profile Card / แสดงการ์ดโปรไฟล์**
   - รูปภาพ (Swipeable Gallery)
   - ชื่อ, อายุ, ระยะห่าง
   - Bio, Interests
   - Verified Badge (ถ้ายืนยันรูปแล้ว)
   - Common Interests Highlight

3. **Swipe Actions / การ Swipe**
   - **Swipe Left (Pass):** ไม่สนใจ → บันทึก "PASS"
   - **Swipe Right (Like):** สนใจ → บันทึก "LIKE" + ตรวจสอบ Match
   - **Super Like ⭐:** สนใจมาก → แจ้งเตือนอีกฝ่ายทันที (Premium Feature)
   - **Undo:** เลิกทำ Swipe ล่าสุด (Premium Feature)

4. **Daily Limit / จำกัดรายวัน (Free Users)**
   - Like: 50 ครั้งต่อวัน (Reset เที่ยงคืน)
   - Super Like: 1 ครั้งต่อวัน
   - Premium: Unlimited Likes + 5 Super Likes/วัน

---

### 3. Matching Flow / Flow การจับคู่

```
┌─────────────────┐
│  User A Likes   │
│  User B         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check: Has     │
│  User B already │
│  Liked User A?  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Yes!  │  │No        │
│Mutual│  │(Store    │
│Like  │  │Like,     │
│      │  │Wait)     │
└──┬───┘  └──────────┘
   │
   ▼
┌─────────────────┐
│  🎉 MATCH       │
│  CREATED!       │
│  - Match ID     │
│  - Timestamp    │
│  - User A + B   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Match          │
│  Animation      │
│  "It's a Match!"│
│  Show Both      │
│  Photos         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify Both    │
│  Users          │
│  - Push Notif.  │
│  - In-App Alert │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Suggest        │
│  Icebreaker     │
│  - "Ask about   │
│    their travel │
│    photos"      │
│  - "You both    │
│    like hiking" │
│  - "Send a GIF" │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Open Chat      │
│  (or Send       │
│   Message Later)│
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Mutual Like Detection / ตรวจสอบ Like ตรงกัน**
   - เมื่อ User A กด Like User B → ตรวจสอบว่า User B เคยกด Like User A หรือไม่
   - ใช้ Index บน (liked_user_id, liker_user_id) สำหรับ O(1) Lookup
   - Super Like: ข้ามขั้นตอน → แจ้ง User B ทันที (แต่ยังต้องรอ Like กลับ)

2. **Create Match / สร้าง Match**
   - สร้าง Match Record (Match ID, User A ID, User B ID, Timestamp)
   - สร้าง Conversation Room (Chat)
   - อัปเดต Match Count ของทั้งสองฝ่าย

3. **Match Animation / แสดงผล Match**
   - แสดง "It's a Match!" Animation พร้อมรูปทั้งสองคน
   - ปุ่ม "Send Message" หรือ "Keep Swiping"

4. **Notify Both Users / แจ้งเตือนทั้งสองฝ่าย**
   - Push Notification: "คุณมี Match ใหม่!"
   - ไม่เปิดเผยว่าใคร Like ก่อน (Privacy)

5. **Icebreaker Suggestion / แนะนำการเริ่มบทสนทนา**
   - AI วิเคราะห์ Interests ที่ตรงกัน → แนะนำหัวข้อ
   - "คุณทั้งคู่ชอบเดินป่า ลองถามเรื่องเส้นทางที่ชอบ"
   - แนะนำ GIF, Sticker เริ่มต้น

---

### 4. Chat Flow / Flow การแชท

```
┌─────────────────┐
│  Open Match     │
│  Conversation   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Load Chat      │
│  History        │
│  (if any)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Compose        │
│  Message        │
└────────┬────────┘
         │
    ┌────┼──────────┐
    │    │          │
    ▼    ▼          ▼
┌──────┐┌──────┐┌──────────┐
│Text  ││Photo ││Voice     │
│      ││      ││Message   │
└──┬───┘└──┬───┘└──┬───────┘
   │       │       │
   └───┬───┘       │
       │    ┌──────┘
       ▼    ▼
┌─────────────────┐
│  Content        │
│  Screening      │
│  - Spam         │
│  - Personal Info│
│    (Phone, Line)│
│  - Harassment   │
│  - NSFW Image   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Blocked│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Warning to
   │              Sender
   ▼
┌─────────────────┐
│  Send Message   │
│  (WebSocket)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Deliver to     │
│  Recipient      │
│  - Online:      │
│    Instant      │
│  - Offline:     │
│    Push Notif.  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Read Receipt   │
│  (Seen ✓✓)      │
└────────┬────────┘
         │
    ┌────┼────────────┐
    │    │             │
    ▼    ▼             ▼
┌──────┐┌──────┐ ┌──────────┐
│Report││Block ││ │Unmatch   │
│User  ││User  ││ │          │
└──┬───┘└──┬───┘ └──┬───────┘
   │       │        │
   ▼       ▼        ▼
┌──────┐┌──────┐ ┌──────────┐
│Send  ││Add to││ │Delete    │
│to    ││Block ││ │Match +   │
│Review││List  ││ │Chat      │
│Queue ││Hide  ││ │History   │
│      ││Profile│ │          │
└──────┘└──────┘ └──────────┘
```

**ขั้นตอนการทำงาน:**

1. **Open Conversation / เปิดการสนทนา**
   - โหลดประวัติแชท (Paginated, ล่าสุดก่อน)
   - แสดง Icebreaker ถ้ายังไม่มีข้อความ
   - แสดง Online Status (ถ้าเปิดใช้)

2. **Compose Message / เขียนข้อความ**
   - **Text:** ข้อความปกติ, Emoji, Sticker
   - **Photo:** ส่งรูปภาพ (ผ่าน NSFW Screening)
   - **Voice Message:** บันทึกเสียง (จำกัด 60 วินาที)
   - **GIF:** ส่ง GIF จาก Gallery (Giphy Integration)

3. **Content Screening / กรองเนื้อหา**
   - กรอง Spam และข้อความซ้ำ
   - ตรวจจับข้อมูลส่วนตัว (เบอร์โทร, ID Line, Social Media)
   - ตรวจจับคำหยาบ/การคุกคาม
   - NSFW Image Detection สำหรับรูปที่ส่ง

4. **Message Delivery / ส่งข้อความ**
   - ผ่าน WebSocket (Real-time)
   - Online: ส่งถึงทันที
   - Offline: เก็บใน Queue + Push Notification

5. **Read Receipt / อ่านแล้ว**
   - แสดง ✓✓ เมื่ออีกฝ่ายอ่านข้อความ
   - สามารถปิดฟีเจอร์นี้ได้ (Privacy Setting)

6. **Safety Actions / การดำเนินการด้านความปลอดภัย**
   - **Report:** รายงานผู้ใช้ (เลือกเหตุผล) → ส่งให้ทีม Review
   - **Block:** บล็อกผู้ใช้ → ซ่อนโปรไฟล์ + ลบจาก Match
   - **Unmatch:** ยกเลิก Match → ลบ Match + ประวัติแชททั้งหมด

---

### 5. Premium Features Flow / Flow ฟีเจอร์พรีเมียม

```
┌─────────────────────────────────────────────────┐
│              Premium Tiers                      │
├──────────┬──────────────┬───────────────────────┤
│          │  Gold        │  Platinum             │
│          │  199 THB/mo  │  399 THB/mo           │
├──────────┼──────────────┼───────────────────────┤
│Unlimited │     ✓        │     ✓                 │
│Likes     │              │                       │
├──────────┼──────────────┼───────────────────────┤
│See Who   │     ✓        │     ✓                 │
│Likes You │              │                       │
├──────────┼──────────────┼───────────────────────┤
│5 Super   │     ✓        │     ✓                 │
│Likes/day │              │                       │
├──────────┼──────────────┼───────────────────────┤
│Rewind    │     ✓        │     ✓                 │
│(Undo)    │              │                       │
├──────────┼──────────────┼───────────────────────┤
│1 Boost   │              │     ✓                 │
│/month    │              │                       │
├──────────┼──────────────┼───────────────────────┤
│Priority  │              │     ✓                 │
│Likes     │              │                       │
├──────────┼──────────────┼───────────────────────┤
│No Ads    │              │     ✓                 │
│          │              │                       │
├──────────┼──────────────┼───────────────────────┤
│Top Picks │              │     ✓                 │
│(Curated) │              │                       │
└──────────┴──────────────┴───────────────────────┘
```

```
┌─────────────────┐
│  User Taps      │
│  "Get Premium"  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Show Plans     │
│  - Gold         │
│  - Platinum     │
│  - Monthly /    │
│    Quarterly /  │
│    Yearly       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Plan    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Process        │
│  Payment        │
│  - In-App       │
│    Purchase     │
│    (iOS/Android)│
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
│  Activate       │
│  Premium        │
│  Features       │
│  Immediately    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auto-Renewal   │
│  (Cancel        │
│   Anytime)      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Premium Tiers / ระดับพรีเมียม**
   - **Gold (199 บาท/เดือน):** Unlimited Likes, See Who Likes You, 5 Super Likes/วัน, Undo
   - **Platinum (399 บาท/เดือน):** ทุกอย่างใน Gold + 1 Boost/เดือน, Priority Likes, ไม่มีโฆษณา, Top Picks

2. **See Who Likes You / ดูว่าใคร Like คุณ**
   - แสดง Grid ของคนที่กด Like (แต่คุณยังไม่ Swipe)
   - สามารถ Like/Pass ได้ทันที (ไม่ต้องรอเจอใน Queue)

3. **Priority Likes / Like แบบ Priority**
   - Like ของ Premium Users จะถูกแสดงก่อนในคิวของอีกฝ่าย
   - เพิ่มโอกาสถูก Swipe Right

4. **Payment / การชำระเงิน**
   - In-App Purchase (Apple App Store / Google Play)
   - รองรับ Card, PromptPay (นอก App Store)
   - Recurring Subscription (ยกเลิกได้ตลอดเวลา)
   - ส่วนลดสำหรับแพ็คเกจ 3 เดือน / 12 เดือน

---

### 6. Photo Verification Flow / Flow การยืนยันรูปภาพ

```
┌─────────────────┐
│  User Requests  │
│  Verification   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Show Random    │
│  Pose to Copy   │
│  e.g. ✌️ Peace  │
│  e.g. 👋 Wave   │
│  e.g. 🤙 Shaka  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  User Takes     │
│  Selfie in      │
│  Requested Pose │
│  (Front Camera) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  AI Analysis    │
│  - Face Detect  │
│  - Pose Match   │
│  - Liveness     │
│    Detection    │
│    (Anti-spoof) │
│  - Compare with │
│    Profile      │
│    Photos       │
└────────┬────────┘
         │
    ┌────┴──────────┐
    │               │
    ▼               ▼
┌──────────┐  ┌──────────┐
│Match     │  │No Match  │
│(>90%     │  │or Spoof  │
│Confidence)│ │Detected  │
└──┬───────┘  └──┬───────┘
   │             │
   │             └──► "Verification
   │                  Failed"
   │                  + Retry
   ▼
┌─────────────────┐
│  Grant Verified │
│  Badge ✓        │
│  on Profile     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Profile Shows  │
│  "Verified" ✓   │
│  - More Trust   │
│  - Higher in    │
│    Recommendations│
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Show Random Pose / แสดงท่าทางสุ่ม**
   - ระบบสุ่มท่าทาง (Peace Sign, Wave, Thumbs Up ฯลฯ)
   - ป้องกันการใช้รูปถ่ายหน้าจอ (ต้องทำท่าเฉพาะ)

2. **Take Selfie / ถ่ายรูป**
   - ถ่ายด้วยกล้องหน้า (ป้องกันใช้รูปคนอื่น)
   - ต้องทำท่าตามที่กำหนด

3. **AI Analysis / วิเคราะห์ด้วย AI**
   - **Face Detection:** ตรวจจับใบหน้าในรูป
   - **Pose Matching:** ตรวจสอบว่าทำท่าตามที่กำหนด
   - **Liveness Detection:** ป้องกัน Spoofing (ใช้รูปถ่ายของรูปถ่าย, Deep Fake)
   - **Face Comparison:** เปรียบเทียบใบหน้ากับรูปในโปรไฟล์ (>90% Confidence)

4. **Verified Badge / ตรา Verified**
   - แสดงเครื่องหมาย ✓ บนโปรไฟล์
   - เพิ่มความน่าเชื่อถือ
   - อันดับสูงขึ้นในระบบแนะนำ (Algorithm Boost)

---

### 7. Safety & Moderation Flow / Flow ความปลอดภัยและการดูแล

```
┌─────────────────────────────────────────────────┐
│            Safety Features                      │
└────────────────┬────────────────────────────────┘
                 │
    ┌────────────┼────────────┐
    │            │            │
    ▼            ▼            ▼
┌──────────┐┌──────────┐┌──────────┐
│  Report  ││  Block   ││  AI      │
│  User    ││  User    ││  Screening│
└────┬─────┘└────┬─────┘└────┬─────┘
     │           │           │
     ▼           ▼           ▼
```

```
┌─────────────────────────────────────────┐
│         Report Flow                     │
└────────────────┬────────────────────────┘
                 │
                 ▼
┌─────────────────┐
│  Select Report  │
│  Reason:        │
│  - Fake Profile │
│  - Inappropriate│
│    Content      │
│  - Harassment   │
│  - Scam         │
│  - Underage     │
│  - Other        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add Details    │
│  (Optional)     │
│  - Screenshots  │
│  - Description  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Submit Report  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  AI Pre-Screen  │
│  - Severity     │
│    Score        │
│  - Priority     │
│    Level        │
└────────┬────────┘
         │
    ┌────┴──────────┐
    │               │
    ▼               ▼
┌──────────┐  ┌──────────┐
│High      │  │Low-Med   │
│Severity  │  │Severity  │
│(Urgent)  │  │          │
└──┬───────┘  └──┬───────┘
   │             │
   │             └──► Queue for
   │                  Manual Review
   ▼
┌─────────────────┐
│  Immediate      │
│  Action:        │
│  - Shadow Ban   │
│  - Hide Profile │
│  - Restrict     │
│    Messaging    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Manual Review  │
│  by Trust &     │
│  Safety Team    │
└────────┬────────┘
         │
    ┌────┴──────────┐
    │               │
    ▼               ▼
┌──────────┐  ┌──────────┐
│Violation │  │No        │
│Confirmed │  │Violation │
└──┬───────┘  └──┬───────┘
   │             │
   │             └──► Restore Account
   │
   ▼
┌─────────────────┐
│  Take Action:   │
│  - Warning      │
│  - Temp. Ban    │
│    (7-30 days)  │
│  - Permanent Ban│
│  - Report to    │
│    Authorities  │
│    (if illegal) │
└─────────────────┘
```

```
┌─────────────────────────────────────────┐
│         AI Screening Pipeline           │
└────────────────┬────────────────────────┘
                 │
                 ▼
┌─────────────────┐
│  Photo Upload   │
│  Screening      │
│  - NSFW Detect  │
│  - Face Detect  │
│  - Minor Detect │
│  - Fake/Stock   │
│    Photo Detect │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Text Screening │
│  - Harassment   │
│  - Hate Speech  │
│  - Scam Pattern │
│  - Personal Info│
│    Solicitation │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Behavior       │
│  Analysis       │
│  - Mass Swiping │
│  - Spam Messages│
│  - Multiple     │
│    Reports      │
│  - Bot Pattern  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Report User / รายงานผู้ใช้**
   - เลือกเหตุผล: โปรไฟล์ปลอม, เนื้อหาไม่เหมาะสม, คุกคาม, หลอกลวง, อายุต่ำกว่า 18
   - แนบหลักฐาน (Screenshots)
   - ส่ง Report โดยอีกฝ่ายไม่รู้ (Anonymous)

2. **AI Pre-Screen / AI คัดกรองเบื้องต้น**
   - ให้คะแนน Severity Score
   - High Severity (คุกคาม, อายุต่ำกว่า 18) → ดำเนินการทันที
   - Low-Med Severity → เข้าคิว Manual Review

3. **Immediate Action / ดำเนินการทันที**
   - **Shadow Ban:** ผู้ใช้ยังใช้งานได้แต่โปรไฟล์ไม่แสดงให้คนอื่น
   - **Hide Profile:** ซ่อนโปรไฟล์จากการค้นหา
   - **Restrict Messaging:** จำกัดการส่งข้อความ

4. **Manual Review / ตรวจสอบโดยเจ้าหน้าที่**
   - ทีม Trust & Safety ตรวจสอบ Report
   - SLA: High Priority < 2 ชั่วโมง, Normal < 24 ชั่วโมง
   - ผลการตรวจสอบ: Warning, Temp Ban, Permanent Ban

5. **AI Screening Pipeline / ระบบ AI คัดกรอง**
   - **Photo Screening:** NSFW, ตรวจจับเด็ก, รูปปลอม/Stock Photo
   - **Text Screening:** คุกคาม, Hate Speech, รูปแบบหลอกลวง
   - **Behavior Analysis:** Swipe ผิดปกติ, Spam, Bot Pattern

---

### 8. Location Management Flow / Flow การจัดการตำแหน่ง

```
┌─────────────────┐
│  App Requests   │
│  Location       │
│  Permission     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Always││  │While     │
│Allow ││  │Using /   │
│      ││  │Manual    │
└──┬───┘  └──┬───────┘
   │         │
   └────┬────┘
        │
        ▼
┌─────────────────┐
│  GPS Detection  │
│  - Latitude     │
│  - Longitude    │
│  - Accuracy     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Obfuscate      │
│  Location       │
│  - Round to     │
│    ~1 km radius │
│  - Never show   │
│    exact GPS    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Distance       │
│  Between Users  │
│  (Haversine     │
│   Formula)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Display        │
│  Approximate    │
│  Distance       │
│  "~5 km away"   │
└────────┬────────┘
         │
    ┌────┼────────────┐
    │    │             │
    ▼    ▼             ▼
┌──────┐┌──────┐ ┌──────────┐
│Travel││Privacy││Hide      │
│Mode  ││Zone  ││Distance  │
│(Prem)││      ││(Premium) │
└──┬───┘└──┬───┘ └──┬───────┘
   │       │        │
   ▼       ▼        ▼
┌──────┐┌──────┐ ┌──────────┐
│Set   ││Define││ │Only Show │
│Custom││Area  ││ │"Nearby"  │
│Loc.  ││to    ││ │without   │
│(Any  ││Hide  ││ │Exact km  │
│City) ││From  ││ │          │
└──────┘└──────┘ └──────────┘
```

**ขั้นตอนการทำงาน:**

1. **GPS Detection / ตรวจจับตำแหน่ง**
   - ขอ Permission จากผู้ใช้ (Always / While Using)
   - ดึงพิกัด GPS (Latitude, Longitude)
   - อัปเดตตำแหน่งเมื่อเปิดแอป + ทุก 30 นาที (Background)

2. **Obfuscate Location / ปกปิดตำแหน่งที่แท้จริง**
   - ไม่แสดงพิกัด GPS ที่แท้จริง (Privacy Protection)
   - ปัดเศษเป็นรัศมี ~1 กม. (Fuzzy Location)
   - ไม่แสดงตำแหน่งเมื่อผู้ใช้ Active

3. **Distance Calculation / คำนวณระยะห่าง**
   - ใช้ Haversine Formula คำนวณระยะห่างระหว่าง 2 จุดบนโลก
   - แสดงเป็น "~5 กม." (โดยประมาณ)
   - ใช้ Geospatial Index (PostGIS / Redis Geo) สำหรับ Query ที่เร็ว

4. **Travel Mode / โหมดเดินทาง (Premium)**
   - เปลี่ยนตำแหน่งไปเมืองอื่นได้ (เช่น ก่อนเดินทาง)
   - Swipe ล่วงหน้าในเมืองปลายทาง
   - แสดง Badge "Passport" ว่ากำลังเดินทาง

5. **Privacy Zone / โซนความเป็นส่วนตัว**
   - กำหนดพื้นที่ที่ไม่ต้องการให้แสดงโปรไฟล์ (เช่น ที่ทำงาน, บ้าน)
   - เมื่ออยู่ใน Zone → ซ่อนจากการค้นหา

---

### 9. Profile Boost / Promotion Flow / Flow การ Boost โปรไฟล์

```
┌─────────────────┐
│  User Activates │
│  "Boost"        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Boost   │
│  Duration       │
│  - 30 min (Free │
│    with Premium)│
│  - 1 hour       │
│    (59 THB)     │
│  - 3 hours      │
│    (149 THB)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Process        │
│  Payment        │
│  (or use Free   │
│   Boost)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Activate       │
│  Boost          │
│  - Priority in  │
│    Discovery    │
│    Queue        │
│  - Shown to     │
│    more Users   │
│  - Start Timer  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  During Boost:  │
│                 │
│  ┌───────────┐  │
│  │ Profile   │  │
│  │ appears   │  │
│  │ in TOP of │  │
│  │ Discovery │  │
│  │ Queue for │  │
│  │ nearby    │  │
│  │ users     │  │
│  └───────────┘  │
│                 │
│  ⏱ Timer Running│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Boost Expires  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Show Analytics │
│  - Profile Views│
│  - Likes        │
│    Received     │
│  - Matches Made │
│  - Compared to  │
│    Normal       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Select Boost Duration / เลือกระยะเวลา Boost**
   - 30 นาที: ฟรีสำหรับ Premium (1 ครั้ง/เดือน)
   - 1 ชั่วโมง: 59 บาท
   - 3 ชั่วโมง: 149 บาท
   - แนะนำช่วงเวลาที่มีผู้ใช้เยอะ (Peak Hours: 20:00-23:00)

2. **Activate Boost / เปิดใช้ Boost**
   - โปรไฟล์ถูกจัดลำดับสูงสุดในคิว Discovery
   - แสดงให้ผู้ใช้ในพื้นที่มากขึ้น (10x Visibility)
   - เริ่มจับเวลา

3. **During Boost / ระหว่าง Boost**
   - โปรไฟล์ปรากฏที่ด้านบนสุดของ Discovery Queue
   - แสดง Boost Icon บนโปรไฟล์ (ให้ผู้ใช้เองเห็น)
   - Real-time Counter: จำนวนคนดูโปรไฟล์

4. **Boost Analytics / สถิติหลัง Boost**
   - จำนวนครั้งที่โปรไฟล์ถูกดู (Profile Views)
   - จำนวน Like ที่ได้รับ
   - จำนวน Match ที่เกิดขึ้น
   - เปรียบเทียบกับช่วงปกติ (เช่น "เพิ่มขึ้น 10x")

---

## 📌 Notes / หมายเหตุสำคัญ

### Algorithm / อัลกอริทึม

- **ELO-based Rating:** คะแนนความน่าสนใจ (ปรับจากพฤติกรรม Like/Pass)
- **Collaborative Filtering:** แนะนำจากคนที่มีรสนิยมคล้ายกัน
- **Content-based:** จับคู่ตาม Interests, Bio Keywords
- **Freshness Boost:** ผู้ใช้ใหม่ได้คะแนนเพิ่มชั่วคราว (Cold Start)
- **Decay Factor:** ลดคะแนนถ้าไม่ Active (กระตุ้นการใช้งาน)
- ป้องกัน Echo Chamber: แทรก Diverse Profiles

### Privacy / ความเป็นส่วนตัว

- ไม่แสดงตำแหน่ง GPS ที่แท้จริง (Fuzzy Location)
- ไม่บอกว่าใคร Like ก่อน (ยกเว้น Premium)
- ซ่อน Last Active (Optional Setting)
- ซ่อนจาก Facebook Friends / Phone Contacts (Block Contacts)
- Data Retention: ลบข้อมูล 30 วันหลัง Delete Account
- PDPA Compliance (พ.ร.บ. คุ้มครองข้อมูลส่วนบุคคล)

### Safety / ความปลอดภัย

- **Photo Verification:** ยืนยันตัวตนด้วย AI
- **AI Content Moderation:** กรองรูป/ข้อความไม่เหมาะสม Real-time
- **Report & Block:** รายงาน/บล็อกได้ทุกที่ในแอป
- **Safety Tips:** แสดงคำแนะนำก่อนพบกันจริง
- **Share Date Details:** แชร์รายละเอียดนัดหมายกับเพื่อน (Safety Feature)
- **Emergency Button:** ปุ่มฉุกเฉินในแอป (โทร 191 / ส่ง Location)

### Performance / ประสิทธิภาพ

- **Swipe Response:** < 100ms
- **Match Detection:** < 500ms
- **Profile Loading:** Pre-fetch 20-50 Profiles
- **Chat Delivery:** < 200ms (WebSocket)
- **Discovery Query:** < 200ms (Geospatial Index)
- **Concurrent Users:** รองรับ 1,000,000+ DAU

### Geospatial / ระบบภูมิสารสนเทศ

- **Database:** PostgreSQL + PostGIS หรือ Redis Geo
- **Index:** R-Tree / GeoHash สำหรับ Range Query
- **Distance:** Haversine Formula
- **Clustering:** Group Users by Grid Cell สำหรับ Performance
- **Update Frequency:** อัปเดตตำแหน่งทุก 30 นาที + เมื่อเปิดแอป
