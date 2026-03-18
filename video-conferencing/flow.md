# Video Conferencing System Flow / Flow ระบบประชุมทางวิดีโอ

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ Video Conferencing ครอบคลุมกระบวนการสร้างห้องประชุม การเข้าร่วม ฟีเจอร์ระหว่างประชุม Chat & Collaboration การบันทึก Breakout Room, Webinar และ Meeting Security รองรับ WebRTC, SFU/MCU Architecture และ Scale ได้ถึง 1000+ ผู้เข้าร่วม

---

## 🔄 Core Flows / Flow หลัก

### 1. Meeting Creation Flow / Flow การสร้างห้องประชุม

```
┌─────────────────┐
│  User Clicks    │
│  "New Meeting"  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Meeting │
│  Type           │
│  - Instant      │
│  - Scheduled    │
│  - Recurring    │
└────────┬────────┘
         │
    ┌────┴──────────┐
    │               │
    ▼               ▼
┌──────────┐  ┌──────────┐
│Instant   │  │Scheduled │
│(Start    │  │(Set Date/│
│ Now)     │  │ Time)    │
└──┬───────┘  └──┬───────┘
   │             │
   │             ▼
   │   ┌─────────────────┐
   │   │  Fill Meeting   │
   │   │  Details        │
   │   │  - Title        │
   │   │  - Date/Time    │
   │   │  - Duration     │
   │   │  - Timezone     │
   │   └────────┬────────┘
   │            │
   └──────┬─────┘
          │
          ▼
┌─────────────────┐
│  Invite         │
│  Participants   │
│  - Email        │
│  - Contact List │
│  - Copy Link    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Configure      │
│  Meeting        │
│  Settings       │
│  - Waiting Room │
│  - Password     │
│  - Allow Record │
│  - Mute on Join │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Recurring  │
│  (Optional)     │
│  - Daily        │
│  - Weekly       │
│  - Monthly      │
│  - Custom       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Sync Calendar  │
│  - Google Cal   │
│  - Outlook      │
│  - Apple Cal    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Meeting        │
│  Created        │
│  ► Send Invite  │
│    Email        │
│  ► Generate     │
│    Meeting Link │
│  ► Generate     │
│    Meeting ID   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **User Clicks "New Meeting" / ผู้ใช้สร้างห้องประชุม**
   - เข้าถึงจาก App/Web
   - ตรวจสอบสิทธิ์ (Free/Pro/Enterprise)

2. **Select Meeting Type / เลือกประเภท**
   - Instant: เริ่มทันที (Personal Meeting Room)
   - Scheduled: กำหนดวันเวลาล่วงหน้า
   - Recurring: ประชุมซ้ำตามรอบ

3. **Fill Meeting Details / กรอกรายละเอียด**
   - Title: หัวข้อประชุม
   - Date/Time: วันเวลา
   - Duration: ระยะเวลาโดยประมาณ
   - Timezone: เขตเวลา

4. **Invite Participants / เชิญผู้เข้าร่วม**
   - ส่ง Email Invitation
   - เลือกจาก Contact List
   - Copy Meeting Link แชร์เอง
   - เพิ่ม Co-host / Alternative Host

5. **Configure Settings / ตั้งค่า**
   - Waiting Room: เปิด/ปิด ห้องรอ
   - Password: ตั้งรหัสผ่าน
   - Allow Recording: อนุญาตบันทึก
   - Mute on Join: ปิดเสียงเมื่อเข้าร่วม
   - Camera Off on Join: ปิดกล้องเมื่อเข้าร่วม

6. **Set Recurring / ตั้งค่าประชุมซ้ำ**
   - ทุกวัน / ทุกสัปดาห์ / ทุกเดือน
   - กำหนด End Date
   - Custom Pattern

7. **Sync Calendar / ซิงค์ปฏิทิน**
   - Google Calendar
   - Microsoft Outlook
   - Apple Calendar
   - แสดงบน Calendar ของผู้เข้าร่วม

8. **Meeting Created / สร้างสำเร็จ**
   - ส่ง Email Invite พร้อม Meeting Link
   - Generate Meeting ID (เช่น 123-456-789)
   - Generate Meeting Password

---

### 2. Join Meeting Flow / Flow การเข้าร่วมประชุม

```
┌─────────────────────────────────────────┐
│  Join Method:                           │
│  ┌───────┐ ┌───────┐ ┌───────┐ ┌─────┐ │
│  │Meeting│ │Meeting│ │Calendar│ │Phone│ │
│  │Link   │ │ID     │ │Event  │ │Dial │ │
│  └───┬───┘ └───┬───┘ └───┬───┘ └──┬──┘ │
│      └─────────┴─────────┴────────┘     │
└────────────────┬────────────────────────┘
                 │
                 ▼
┌─────────────────┐
│  Select Client  │
│  - Browser      │
│  - Desktop App  │
│  - Mobile App   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Enter Password │
│  (if required)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Pre-Join       │
│  Screen         │
│  ┌────────────┐ │
│  │ 📹 Preview │ │
│  │            │ │
│  │  🎤 Mic ✓  │ │
│  │  📹 Cam ✓  │ │
│  │  🔊 Spk ✓  │ │
│  │            │ │
│  │ [Join Now] │ │
│  └────────────┘ │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Audio/Video    │
│  Device Check   │
│  - Select Mic   │
│  - Select Camera│
│  - Select       │
│    Speaker      │
│  - Test         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Click "Join"   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Waiting Room   │
│  Enabled?       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│No    │  │Yes       │
│Wait  │  │Wait Room │
└──┬───┘  └──┬───────┘
   │         │
   │         ▼
   │   ┌─────────────────┐
   │   │  Wait for Host  │
   │   │  to Admit       │
   │   │  "Please wait,  │
   │   │   the host will │
   │   │   let you in    │
   │   │   soon"         │
   │   └────────┬────────┘
   │            │
   │            ▼
   │   ┌─────────────────┐
   │   │  Host Admits /  │
   │   │  Admits All     │
   │   └────────┬────────┘
   │            │
   └──────┬─────┘
          │
          ▼
┌─────────────────┐
│  Enter Meeting  │
│  Room           │
│  ► Connected    │
│  ► See/Hear     │
│    Others       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Join Method / วิธีเข้าร่วม**
   - คลิก Meeting Link จาก Email/Chat
   - ป้อน Meeting ID + Password
   - คลิกจาก Calendar Event
   - โทรเข้า (Phone Dial-in) สำหรับ Audio Only

2. **Select Client / เลือก Client**
   - Browser (WebRTC): ไม่ต้องติดตั้ง
   - Desktop App: ประสบการณ์ดีที่สุด
   - Mobile App: iOS / Android

3. **Enter Password / ป้อนรหัสผ่าน**
   - ป้อนรหัสถ้าประชุมมี Password
   - ถ้ารหัสผิด → แจ้งเตือน Retry

4. **Pre-Join Screen / หน้าจอก่อนเข้า**
   - Preview กล้องของตัวเอง
   - เลือก เปิด/ปิด Mic ก่อนเข้า
   - เลือก เปิด/ปิด Camera ก่อนเข้า
   - เลือก Virtual Background

5. **Audio/Video Device Check / ตรวจสอบอุปกรณ์**
   - เลือก Microphone
   - เลือก Camera
   - เลือก Speaker
   - ทดสอบ Echo/Noise

6. **Waiting Room / ห้องรอ**
   - ถ้าเปิด Waiting Room → รอ Host อนุญาต
   - Host เห็นรายชื่อคนที่รอ
   - Host สามารถ Admit ทีละคน หรือ Admit All
   - สามารถส่งข้อความในห้องรอ

7. **Enter Meeting / เข้าห้องประชุม**
   - เชื่อมต่อ WebRTC Connection
   - รับ/ส่ง Video/Audio Streams
   - แสดง Gallery View / Speaker View

---

### 3. In-Meeting Flow / Flow ระหว่างประชุม

```
┌─────────────────────────────────────────────────┐
│  MEETING ROOM INTERFACE                         │
│                                                 │
│  ┌───────────┐ ┌───────────┐ ┌───────────┐    │
│  │  User A   │ │  User B   │ │  User C   │    │
│  │  (Host)   │ │  🔇Muted  │ │  📹 On   │    │
│  │  📹 🎤    │ │  📹 On   │ │  🎤 On   │    │
│  └───────────┘ └───────────┘ └───────────┘    │
│                                                 │
│  ┌─────────────────────────────────────────┐   │
│  │           SHARED SCREEN                  │   │
│  │           (Presenter Mode)               │   │
│  └─────────────────────────────────────────┘   │
│                                                 │
│  ┌─────────────────────────────────────────┐   │
│  │ 🎤  📹  🖥️  ✋  😀  💬  ●REC  ⚙️  🔴  │   │
│  │ Mic Cam Share Hand React Chat Rec Set End│   │
│  └─────────────────────────────────────────┘   │
└─────────────────────────────────────────────────┘
```

```
┌─────────────────┐
│  In Meeting     │
│  Controls       │
└────────┬────────┘
         │
    ┌────┴──────┬───────┬────────┬────────┐
    │           │       │        │        │
    ▼           ▼       ▼        ▼        ▼
┌──────┐  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐
│Toggle│  │Toggle│ │Screen│ │Raise │ │React │
│Audio │  │Video │ │Share │ │Hand  │ │ions  │
│🎤    │  │📹    │ │🖥️    │ │✋    │ │😀👏  │
└──┬───┘  └──┬───┘ └──┬───┘ └──┬───┘ └──┬───┘
   │         │        │        │        │
   ▼         ▼        ▼        ▼        ▼
┌──────┐  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐
│Mute/ │  │On/Off│ │Select│ │Queue │ │Show  │
│Unmute│  │Camera│ │Source│ │Order │ │Float │
│Noise │  │Blur  │ │-Full │ │Host  │ │Anim. │
│Suppr.│  │Backgr│ │-Window│ │Sees  │ │      │
└──────┘  └──────┘ │-Tab  │ └──────┘ └──────┘
                   └──┬───┘
                      │
                      ▼
               ┌─────────────┐
               │  Viewers See │
               │  Shared      │
               │  Content     │
               │  + Annotations│
               │  (Optional)   │
               └──────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Toggle Audio / เปิดปิดเสียง**
   - Mute / Unmute Microphone
   - Noise Suppression (AI ตัดเสียงรบกวน)
   - Push-to-Talk (กดค้างพูด)
   - Host สามารถ Mute All / Request Unmute

2. **Toggle Video / เปิดปิดกล้อง**
   - On / Off Camera
   - Virtual Background: เลือก/อัปโหลดพื้นหลัง
   - Background Blur
   - Touch Up My Appearance (ปรับหน้า)
   - Mirror My Video

3. **Screen Share / แชร์หน้าจอ**
   - Share Full Screen
   - Share Application Window
   - Share Browser Tab (พร้อมเสียง)
   - Share Whiteboard
   - Share with Audio
   - Annotation: วาด/เขียนบนหน้าจอที่แชร์
   - Remote Control (ให้คนอื่นควบคุม)

4. **Raise Hand / ยกมือ**
   - กดยกมือเพื่อขอพูด
   - แสดงลำดับคิว
   - Host เห็นลำดับยกมือ
   - Host สามารถ Lower All Hands

5. **Reactions / แสดงอารมณ์**
   - 👍 Thumbs Up
   - 👏 Clap
   - 😀 Smile
   - ❤️ Heart
   - แสดงเป็น Animation ลอย

6. **View Modes / โหมดมุมมอง**
   - Gallery View: เห็นทุกคนเท่ากัน
   - Speaker View: เน้นคนที่กำลังพูด
   - Sidebar View: เน้น Content + ดูคนข้าง
   - Pinning: ปักคนที่ต้องการดู

---

### 4. Chat & Collaboration Flow / Flow แชทและ Collaboration

```
┌─────────────────┐
│  Open In-       │
│  Meeting Chat   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Message   │
│  - To Everyone  │
│  - To Host Only │
│  - To Specific  │
│    Person (DM)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Share Files    │
│  in Chat        │
│  - Documents    │
│  - Images       │
│  - Links        │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────┐
│  COLLABORATION TOOLS                │
│                                     │
│  ┌──────────┐  ┌──────────┐        │
│  │Whiteboard│  │Polls     │        │
│  │- Draw    │  │- Create  │        │
│  │- Text    │  │- Vote    │        │
│  │- Shapes  │  │- Results │        │
│  │- Sticky  │  │          │        │
│  └──────────┘  └──────────┘        │
│                                     │
│  ┌──────────┐  ┌──────────┐        │
│  │Q&A       │  │Notes     │        │
│  │- Ask     │  │- Shared  │        │
│  │- Upvote  │  │- Personal│        │
│  │- Answer  │  │- Export  │        │
│  └──────────┘  └──────────┘        │
└────────────────┬────────────────────┘
         │
         ▼
┌─────────────────┐
│  Chat Log       │
│  Saved After    │
│  Meeting        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Send Message / ส่งข้อความ**
   - ส่งให้ทุกคน (Public)
   - ส่งให้ Host เท่านั้น
   - ส่งส่วนตัว (Direct Message)
   - Host สามารถ Disable Chat

2. **Share Files / แชร์ไฟล์**
   - ลากไฟล์เข้า Chat
   - แชร์ Documents, Images, Links
   - ผู้เข้าร่วมดาวน์โหลดได้

3. **Whiteboard / กระดานขาว**
   - Draw: วาดเส้นอิสระ
   - Text: พิมพ์ข้อความ
   - Shapes: สี่เหลี่ยม วงกลม ลูกศร
   - Sticky Notes: โพสต์-อิท
   - ทุกคนร่วมวาดได้ (ถ้า Host อนุญาต)
   - Export เป็น Image/PDF

4. **Polls / โหวต**
   - Host สร้างคำถาม (Single/Multiple Choice)
   - ผู้เข้าร่วมโหวต
   - แสดงผลลัพธ์ Real-time
   - Export Poll Results

5. **Q&A / ถาม-ตอบ**
   - ผู้เข้าร่วมส่งคำถาม
   - Upvote คำถามที่สนใจ
   - Host/Panelist ตอบคำถาม
   - Mark as Answered

6. **Chat Log / บันทึก Chat**
   - บันทึก Chat ทั้งหมดหลังประชุม
   - ส่งให้ผู้เข้าร่วมทาง Email
   - Export เป็น Text File

---

### 5. Recording Flow / Flow การบันทึก

```
┌─────────────────┐
│  Host Clicks    │
│  "Record"       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select         │
│  Recording      │
│  Location       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────────┐  ┌──────────┐
│Cloud     │  │Local     │
│Recording │  │Recording │
└──┬───────┘  └──┬───────┘
   │             │
   │             └──► Save to
   │                  Computer
   ▼
┌─────────────────┐
│  Recording      │
│  Started        │
│  ● REC          │
│  [All notified] │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  During         │
│  Recording:     │
│  - Video/Audio  │
│  - Screen Share │
│  - Chat (opt.)  │
│  - Active       │
│    Speaker View │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Pause /        │
│  Resume         │
│  (Optional)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Stop Recording │
│  / Meeting Ends │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Process        │
│  Recording      │
│  - Encode Video │
│  - Generate     │
│    Transcript   │
│  - AI Summary   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auto           │
│  Transcription  │
│  - Speech to    │
│    Text         │
│  - Multi-lang   │
│  - Timestamps   │
│  - Speaker ID   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Recording      │
│  Available      │
│  ► Share Link   │
│  ► Download     │
│  ► Set Access   │
│  ► Trim/Edit    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Host Clicks "Record" / Host กดบันทึก**
   - เฉพาะ Host/Co-host กด Record ได้
   - ตรวจสอบ Consent (แจ้ง Notification ให้ทุกคน)
   - แสดง ● REC บนหน้าจอ

2. **Select Recording Location / เลือกที่จัดเก็บ**
   - Cloud: บันทึกบน Server (พร้อม Process)
   - Local: บันทึกบน Computer ของ Host

3. **During Recording / ระหว่างบันทึก**
   - บันทึก Video + Audio ของทุกคน
   - บันทึก Screen Share
   - บันทึก Chat (ถ้าเปิด)
   - Active Speaker View: เน้นคนที่กำลังพูด

4. **Pause / Resume / หยุดชั่วคราว**
   - Pause: หยุดบันทึกชั่วคราว
   - Resume: เริ่มบันทึกต่อ
   - สร้างเป็นไฟล์เดียว (ไม่แยกไฟล์)

5. **Stop Recording / หยุดบันทึก**
   - กด Stop หรือจบประชุม
   - เริ่ม Processing

6. **Process Recording / ประมวลผล**
   - Encode Video (MP4 / WebM)
   - Generate Thumbnail
   - AI Summary: สรุปเนื้อหาประชุม
   - Extract Action Items

7. **Auto Transcription / ถอดเสียงอัตโนมัติ**
   - Speech-to-Text (Whisper / Google STT)
   - รองรับหลายภาษา (ไทย/อังกฤษ)
   - Timestamps ทุกประโยค
   - Speaker Identification

8. **Recording Available / บันทึกพร้อมใช้**
   - Share Link: ส่งลิงก์ให้ผู้เข้าร่วม
   - Download: ดาวน์โหลด Video + Transcript
   - Set Access: กำหนดสิทธิ์เข้าถึง
   - Trim/Edit: ตัดต่อ Video (เบื้องต้น)

---

### 6. Breakout Room Flow / Flow ห้องย่อย

```
┌─────────────────┐
│  Host Creates   │
│  Breakout Rooms │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Configure      │
│  Rooms          │
│  - Number of    │
│    Rooms        │
│  - Room Names   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign         │
│  Participants   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────────┐  ┌──────────┐
│Auto      │  │Manual    │
│(Random)  │  │(Pick)    │
└──┬───────┘  └──┬───────┘
   │             │
   └──────┬──────┘
          │
          ▼
┌─────────────────┐
│  Set Timer      │
│  (Optional)     │
│  e.g. 15 min    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Open Breakout  │
│  Rooms          │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────────┐
│  BREAKOUT ROOMS                         │
│                                         │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐  │
│  │ Room 1  │ │ Room 2  │ │ Room 3  │  │
│  │ Alice   │ │ Dave    │ │ Grace   │  │
│  │ Bob     │ │ Eve     │ │ Henry   │  │
│  │ Carol   │ │ Frank   │ │ Ivy     │  │
│  │ [15:00] │ │ [15:00] │ │ [15:00] │  │
│  └─────────┘ └─────────┘ └─────────┘  │
│                                         │
│  Host: [Visit] [Broadcast] [Close All] │
└────────────────┬────────────────────────┘
         │
         ▼
┌─────────────────┐
│  In Breakout:   │
│  - Independent  │
│    Meeting      │
│  - Own Chat     │
│  - Screen Share │
│  - Ask for Help │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Host Actions:  │
│  - Visit Any    │
│    Room         │
│  - Broadcast    │
│    Message      │
│  - Move People  │
│  - Close Rooms  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Timer Ends /   │
│  Host Closes    │
│  Rooms          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  All Return to  │
│  Main Meeting   │
│  (60 sec        │
│   countdown)    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Host Creates Breakout Rooms / Host สร้างห้องย่อย**
   - กำหนดจำนวนห้อง (1-50)
   - ตั้งชื่อห้อง (Team A, Team B, ...)

2. **Assign Participants / มอบหมายผู้เข้าร่วม**
   - Auto (Random): แบ่งอัตโนมัติเท่าๆ กัน
   - Manual: Host เลือกเองว่าใครอยู่ห้องไหน
   - Self-Select: ให้ผู้เข้าร่วมเลือกเอง

3. **Set Timer / ตั้งเวลา**
   - กำหนดเวลาสิ้นสุดห้องย่อย
   - Countdown แสดงในห้องย่อย
   - แจ้งเตือน 1 นาทีก่อนหมดเวลา

4. **Open Breakout Rooms / เปิดห้องย่อย**
   - ผู้เข้าร่วมถูกย้ายเข้าห้องย่อยอัตโนมัติ
   - หรือส่ง Invitation ให้เข้าเอง

5. **In Breakout Room / ในห้องย่อย**
   - ประชุมอิสระเหมือนห้องหลัก
   - มี Chat แยกของห้องย่อย
   - Screen Share ได้
   - กด "Ask for Help" เรียก Host

6. **Host Actions / Host ทำได้**
   - Visit: เข้าไปดูห้องย่อยใดก็ได้
   - Broadcast Message: ส่งข้อความไปทุกห้อง
   - Move Participants: ย้ายคนข้ามห้อง
   - Close Rooms: ปิดห้องย่อยทั้งหมด

7. **Return to Main / กลับห้องหลัก**
   - Countdown 60 วินาทีก่อนปิด
   - ทุกคนถูกย้ายกลับห้องหลักอัตโนมัติ

---

### 7. Webinar Flow / Flow เว็บบินาร์

```
┌─────────────────┐
│  Create Webinar │
│  - Title        │
│  - Date/Time    │
│  - Description  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define Roles   │
└────────┬────────┘
         │
    ┌────┴──────────┬─────────────┐
    │               │             │
    ▼               ▼             ▼
┌──────────┐  ┌──────────┐  ┌──────────┐
│Host      │  │Panelist  │  │Attendee  │
│- Full    │  │- Audio/  │  │- View    │
│  Control │  │  Video   │  │  Only    │
│- Manage  │  │- Screen  │  │- Q&A     │
│  All     │  │  Share   │  │- Chat    │
│          │  │- Q&A     │  │- Raise   │
│          │  │  Answer  │  │  Hand    │
└──────────┘  └──────────┘  └──────────┘
         │
         ▼
┌─────────────────┐
│  Setup          │
│  Registration   │
│  - Form Fields  │
│  - Confirmation │
│    Email        │
│  - Approval     │
│    (Auto/Manual)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Promote        │
│  Webinar        │
│  - Registration │
│    Page         │
│  - Email Invite │
│  - Social Media │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Attendees      │
│  Register       │
│  ► Confirmation │
│    Email Sent   │
│  ► Reminder     │
│    Emails       │
│    (1 day, 1 hr)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Webinar Starts │
│  - Practice     │
│    Session      │
│    (Host/Panel  │
│     Only)       │
│  ► Then Open    │
│    to Attendees │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Live Webinar   │
│  - Presentation │
│  - Q&A          │
│  - Polls        │
│  - Chat         │
│  - Recording    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  End Webinar    │
│  ► Thank You    │
│    Page         │
│  ► Follow-up    │
│    Email        │
│  ► Recording    │
│    Available    │
│  ► Analytics    │
│    Report       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Webinar / สร้าง Webinar**
   - ตั้ง Title, Date/Time, Description
   - กำหนดจำนวน Attendee สูงสุด (100 - 10,000+)
   - เลือก Template

2. **Define Roles / กำหนดบทบาท**
   - Host: ควบคุมทั้งหมด (1-2 คน)
   - Panelist: พูด/แชร์หน้าจอ/ตอบ Q&A (1-20 คน)
   - Attendee: ดู/ฟัง/ถาม Q&A/โหวต (100-10,000+ คน)

3. **Setup Registration / ตั้งค่าลงทะเบียน**
   - สร้าง Registration Form (ชื่อ, Email, บริษัท)
   - ตั้งค่า Confirmation Email
   - Auto-Approve หรือ Manual Approve

4. **Promote Webinar / โปรโมท**
   - สร้าง Registration Page
   - ส่ง Email Invite
   - แชร์บน Social Media
   - Embed Registration Form บนเว็บ

5. **Attendees Register / ผู้เข้าร่วมลงทะเบียน**
   - กรอก Registration Form
   - ได้รับ Confirmation Email + Calendar Event
   - ได้รับ Reminder (1 วันก่อน, 1 ชม.ก่อน)

6. **Webinar Starts / เริ่ม Webinar**
   - Practice Session: Host/Panelist ทดสอบก่อน
   - เปิดให้ Attendees เข้า
   - เริ่ม Presentation

7. **Live Webinar / Webinar สด**
   - Panelists พูด/แชร์หน้าจอ
   - Attendees ส่ง Q&A
   - Host สร้าง Polls
   - Chat (ถ้าเปิด)
   - Recording ทำงานอยู่

8. **End Webinar / จบ Webinar**
   - แสดง Thank You Page
   - ส่ง Follow-up Email (พร้อม Recording Link)
   - Recording Available
   - Analytics: Registrants, Attendees, Duration, Q&A, Poll Results

---

### 8. Meeting Security Flow / Flow ความปลอดภัย

```
┌─────────────────┐
│  Security       │
│  Configuration  │
└────────┬────────┘
         │
    ┌────┴──────┬────────┬────────┐
    │           │        │        │
    ▼           ▼        ▼        ▼
┌──────┐  ┌──────┐ ┌──────┐ ┌──────────┐
│Wait  │  │Pass  │ │Auth  │ │End-to-End│
│Room  │  │word  │ │Users │ │Encryption│
│      │  │      │ │Only  │ │(E2EE)    │
└──────┘  └──────┘ └──────┘ └──────────┘
         │
         ▼
┌─────────────────┐
│  Meeting        │
│  Started        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Host Controls  │
│  During Meeting │
└────────┬────────┘
         │
    ┌────┴──────┬────────┬────────┐
    │           │        │        │
    ▼           ▼        ▼        ▼
┌──────┐  ┌──────┐ ┌──────┐ ┌──────┐
│Lock  │  │Remove│ │Mute  │ │Disable│
│Meeting│ │Parti-│ │All   │ │Featur│
│      │  │cipant│ │      │ │es    │
└──┬───┘  └──┬───┘ └──┬───┘ └──┬───┘
   │         │        │        │
   ▼         ▼        ▼        ▼
┌──────┐  ┌──────┐ ┌──────┐ ┌──────┐
│No New│  │Kicked│ │Force │ │No    │
│Join  │  │Out + │ │Mute  │ │Screen│
│Allow │  │Report│ │All   │ │Share │
│      │  │      │ │Partic│ │No    │
│      │  │      │ │      │ │Chat  │
│      │  │      │ │      │ │No    │
│      │  │      │ │      │ │Rename│
└──────┘  └──────┘ └──────┘ └──────┘
         │
         ▼
┌─────────────────────────────────────────┐
│  ENCRYPTION LAYERS                      │
│                                         │
│  ┌───────────────────────────────────┐  │
│  │ TLS 1.3 (Transport Encryption)   │  │
│  │  ┌─────────────────────────────┐  │  │
│  │  │ SRTP (Media Encryption)     │  │  │
│  │  │  ┌───────────────────────┐  │  │  │
│  │  │  │ E2EE (Optional)       │  │  │  │
│  │  │  │ Only participants can │  │  │  │
│  │  │  │ decrypt media         │  │  │  │
│  │  │  └───────────────────────┘  │  │  │
│  │  └─────────────────────────────┘  │  │
│  └───────────────────────────────────┘  │
└─────────────────────────────────────────┘
         │
         ▼
┌─────────────────┐
│  Audit Log      │
│  - Join/Leave   │
│  - Actions      │
│  - Security     │
│    Events       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Security Configuration / ตั้งค่าความปลอดภัย**
   - Waiting Room: ทุกคนต้องรอ Host อนุญาต
   - Password: ต้องมีรหัสผ่านเข้าประชุม
   - Authenticated Users Only: เฉพาะ User ที่ Login
   - E2EE: เข้ารหัสแบบ End-to-End

2. **Lock Meeting / ล็อคห้องประชุม**
   - ล็อคไม่ให้คนใหม่เข้าร่วม
   - ผู้เข้าร่วมปัจจุบันยังอยู่ได้
   - Unlock ได้ตลอดเวลา

3. **Remove Participant / ลบผู้เข้าร่วม**
   - Host ลบ (Kick) คนออกจากห้อง
   - สามารถ Block ไม่ให้เข้าร่วมอีก
   - Report to Admin (ถ้ามีพฤติกรรมไม่เหมาะสม)

4. **Mute All / ปิดเสียงทุกคน**
   - Force Mute ทุกคน
   - Allow/Disallow Unmute: กำหนดว่าให้ Unmute เองได้ไหม
   - Mute คนเฉพาะราย

5. **Disable Features / ปิดฟีเจอร์**
   - ปิด Screen Share (ให้แค่ Host แชร์ได้)
   - ปิด Chat
   - ปิดการเปลี่ยนชื่อ (Rename)
   - ปิด Annotation
   - ปิด Private Chat

6. **Encryption / การเข้ารหัส**
   - TLS 1.3: เข้ารหัส Transport Layer
   - SRTP: เข้ารหัส Media Stream
   - E2EE: เฉพาะผู้เข้าร่วมเท่านั้นที่ถอดรหัสได้ (Server ไม่สามารถดูได้)

7. **Audit Log / บันทึกการตรวจสอบ**
   - บันทึก Join/Leave ของทุกคน
   - บันทึก Actions (Recording, Screen Share)
   - บันทึก Security Events (Kicked, Locked)

---

## 📝 Notes / หมายเหตุ

### WebRTC Architecture / สถาปัตยกรรม WebRTC

- **P2P**: สำหรับ 1-on-1 Call (Peer-to-Peer)
- **SFU (Selective Forwarding Unit)**: สำหรับ Group Call (แนะนำ)
  - Server รับ Stream จากทุกคน แล้วส่งต่อเลือกให้แต่ละคน
  - ใช้ Bandwidth น้อยกว่า MCU
- **MCU (Multipoint Control Unit)**: สำหรับ Large Scale
  - Server Mix Video/Audio แล้วส่ง Stream เดียวให้ทุกคน
  - ใช้ CPU Server มาก แต่ Bandwidth Client น้อย

### Latency Optimization / การลด Latency

- ใช้ Global Media Server (หลาย Region)
- ใช้ TURN Server สำหรับ NAT Traversal
- Adaptive Bitrate: ปรับคุณภาพตาม Bandwidth
- Simulcast: ส่ง Video หลาย Resolution พร้อมกัน
- เป้าหมาย: Latency < 200ms

### Scalability / การ Scale

- 1:1 Call → P2P (ไม่ต้อง Server)
- 2-10 คน → SFU (1 Server)
- 10-100 คน → SFU Cluster
- 100-1000 คน → SFU + CDN-based Distribution
- 1000+ คน → Webinar Mode (1-way Broadcast) + CDN

### Integration Points / จุดเชื่อมต่อ

- **Calendar**: Google Calendar, Outlook (ซิงค์ Event)
- **Chat**: Slack, Microsoft Teams (ส่ง Meeting Link)
- **CRM**: Salesforce (บันทึก Meeting ใน Activity)
- **LMS**: เชื่อมต่อระบบ E-Learning
- **SSO**: SAML/OAuth2 สำหรับ Enterprise Login

### Performance Optimization / การเพิ่มประสิทธิภาพ

- ใช้ Hardware Acceleration (GPU) สำหรับ Video Encoding
- ใช้ VP9/AV1 Codec สำหรับคุณภาพดีขึ้นที่ Bandwidth เท่าเดิม
- ใช้ Opus Codec สำหรับ Audio (Low Latency)
- ใช้ Load Balancer สำหรับ Media Server Cluster
- ใช้ Redis สำหรับ Signaling State

---

**Last Updated:** February 24, 2026
