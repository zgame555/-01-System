# Gaming Platform System Flow / Flow ระบบแพลตฟอร์มเกม

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบแพลตฟอร์มเกม ครอบคลุมกระบวนการตั้งแต่การเผยแพร่เกม การซื้อขาย การดาวน์โหลด จนถึงระบบ Matchmaking และ Social Features

---

## 🔄 Core Flows / Flow หลัก

### 1. Game Publishing Flow / Flow การเผยแพร่เกม

```
┌─────────────────┐
│  Developer      │
│  Registers      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Game    │
│  Page           │
│  (Title/Desc/   │
│   Screenshots)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Upload Game    │
│  Build          │
│  (Executable/   │
│   Installer)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Pricing    │
│  & Distribution │
│  Region         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Content        │
│  Review         │
│  (Rating/Policy)│
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Reject│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Fix Issues
   │              & Resubmit
   ▼
┌─────────────────┐
│  Game Published │
│  on Store       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Developer Registers / นักพัฒนาลงทะเบียน**
   - สมัคร Developer Account
   - ยืนยันตัวตน (KYC)
   - ยอมรับ Developer Agreement
   - ตั้งค่า Revenue Share (70/30)

2. **Create Game Page / สร้างหน้าเกม**
   - ตั้งชื่อเกม + คำอธิบาย
   - อัปโหลด Screenshots + Trailer
   - กำหนด Genre/Tags (Action, RPG, Puzzle)
   - ระบุ System Requirements

3. **Upload Game Build / อัปโหลดไฟล์เกม**
   - อัปโหลด Build (Windows, macOS, Linux)
   - กำหนด Depot (ไฟล์แยกตาม Platform)
   - ตั้ง Branch (Release, Beta, Test)
   - สร้าง Build Manifest

4. **Set Pricing / กำหนดราคา**
   - ราคาต่อ Region (THB, USD, EUR)
   - Free-to-Play / Premium / Freemium
   - กำหนด Launch Discount

5. **Content Review / ตรวจสอบเนื้อหา**
   - ตรวจสอบตาม Content Policy
   - กำหนด Age Rating (ESRB, PEGI, Thai Rating)
   - Malware Scan
   - Copyright Check

6. **Published / เผยแพร่**
   - แสดงบน Store
   - ส่ง Notification ไป Wishlist Users
   - เริ่ม Analytics Tracking

---

### 2. Store & Purchase Flow / Flow การซื้อเกม

```
┌─────────────────┐
│  User Browses   │
│  Store          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  View Game      │
│  Detail Page    │
│  (Reviews/      │
│   Screenshots)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add to Cart    │
│  / Wishlist     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Checkout       │
│  (Apply Promo   │
│   Code)         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Payment │
│  Method         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Process        │
│  Payment        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Success│ │Failed│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Retry / Change
   │              Payment Method
   ▼
┌─────────────────┐
│  Add to Library │
│  & Send Receipt │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Browse Store / เรียกดู Store**
   - Featured Games, New Releases, Top Sellers
   - Browse by Genre/Tag
   - Personalized Recommendations (ML)

2. **View Game Detail / ดูรายละเอียดเกม**
   - Screenshots + Trailer Video
   - Description + System Requirements
   - User Reviews & Rating
   - DLC / Add-ons ที่มี

3. **Add to Cart / เพิ่มในตะกร้า**
   - เพิ่มเกมลงตะกร้า
   - เพิ่ม Wishlist (แจ้งเตือนเมื่อลดราคา)
   - Bundle Deals (ซื้อหลายเกมลดราคา)

4. **Checkout / ชำระเงิน**
   - ใส่ Promo Code / Coupon
   - ใช้ Wallet Balance
   - ดู Order Summary

5. **Payment / การชำระ**
   - Credit/Debit Card
   - E-wallet (TrueMoney, PromptPay)
   - Platform Wallet (เติมเงินล่วงหน้า)
   - Gift Card

6. **Add to Library / เพิ่มในคลัง**
   - License Key สร้างอัตโนมัติ
   - เกมแสดงใน Library
   - ส่ง E-Receipt ทาง Email

---

### 3. Download & Install Flow / Flow การดาวน์โหลดและติดตั้ง

```
┌─────────────────┐
│  User Clicks    │
│  "Install"      │
│  from Library   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify         │
│  License        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Install │
│  Location       │
│  (Drive/Path)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Download       │
│  Game Files     │
│  (CDN/P2P)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify File    │
│  Integrity      │
│  (Checksum)     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Corrupt│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Re-download
   │              Affected Files
   ▼
┌─────────────────┐
│  Install &      │
│  Configure      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Ready to       │
│  Play           │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Click Install / กดติดตั้ง**
   - เลือกเกมจาก Library
   - กดปุ่ม "Install"
   - ตรวจสอบ Disk Space

2. **Verify License / ตรวจสอบ License**
   - ตรวจสอบ Ownership
   - ตรวจสอบ Region Lock
   - ตรวจสอบ DRM (Digital Rights Management)

3. **Select Install Location / เลือกที่ติดตั้ง**
   - เลือก Drive (C:, D:)
   - สร้าง Desktop Shortcut
   - เลือก Components (เช่น High-res Textures)

4. **Download / ดาวน์โหลด**
   - ดาวน์โหลดจาก CDN (Content Delivery Network)
   - แสดง Progress Bar + ETA
   - Resume/Pause Support
   - Bandwidth Throttle (จำกัดความเร็ว)

5. **Verify Integrity / ตรวจสอบไฟล์**
   - ตรวจสอบ Checksum (SHA-256)
   - ถ้าไฟล์เสีย ► ดาวน์โหลดใหม่เฉพาะ Chunk
   - Delta Patching (ดาวน์โหลดเฉพาะส่วนที่ต่าง)

6. **Install & Configure / ติดตั้งและตั้งค่า**
   - แตกไฟล์ + ติดตั้ง Dependencies
   - ตั้งค่า Graphics Settings อัตโนมัติ
   - สร้าง Shortcut

---

### 4. Matchmaking Flow / Flow การจับคู่ผู้เล่น

```
┌─────────────────┐
│  Player Clicks  │
│  "Find Match"   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Enter          │
│  Matchmaking    │
│  Queue          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Evaluate       │
│  Player MMR     │
│  (Skill Rating) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Search for     │
│  Compatible     │
│  Players        │
│  (±MMR Range)   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Found │  │Not Found │
│Match │  │(Expand   │
│      │  │ Range)   │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Widen MMR
   │              Range & Retry
   ▼
┌─────────────────┐
│  Create Game    │
│  Session        │
│  (Server/P2P)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  All Players    │
│  Ready          │
│  ► Start Game   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Find Match / ค้นหาแมตช์**
   - เลือก Game Mode (Ranked, Casual, Custom)
   - เลือก Region (Asia, EU, NA)
   - เข้า Queue

2. **Matchmaking Queue / คิวจับคู่**
   - แสดงเวลารอ
   - สามารถยกเลิกได้
   - แสดง Estimated Wait Time

3. **Evaluate MMR / ประเมินระดับผู้เล่น**
   - MMR (Matchmaking Rating): คะแนนฝีมือ
   - ใช้ Elo/Glicko-2 Algorithm
   - คำนึงถึง Win Rate, K/D Ratio

4. **Search Compatible Players / ค้นหาผู้เล่นที่เหมาะ**
   - ค้นหาในช่วง MMR ± 100
   - ขยาย Range ทุก 30 วินาที
   - Priority: Ping < 50ms, Same Region

5. **Create Game Session / สร้าง Session**
   - จัดสรร Game Server (Dedicated/Cloud)
   - กำหนด Map/Mode
   - ส่ง Server IP ไปทุกผู้เล่น

6. **Start Game / เริ่มเกม**
   - ทุกคน Accept/Ready Up
   - Loading Screen
   - Game Starts

---

### 5. Leaderboard Flow / Flow กระดานผู้นำ

```
┌─────────────────┐
│  Game Match     │
│  Ends           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Match Results  │
│  (Win/Loss/     │
│   Score)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Player  │
│  Stats          │
│  (MMR/ELO)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update         │
│  Leaderboard    │
│  Rankings       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Season   │
│  Rank Promotion │
│  / Demotion     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Rank  │  │No    │
│Change│  │Change│
└──┬───┘  └──────┘
   │
   ▼
┌─────────────────┐
│  Notify Player  │
│  & Award Badge  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Match Ends / แมตช์จบ**
   - คำนวณผลแมตช์ (Win/Loss/Draw)
   - บันทึก Match Statistics
   - บันทึก Replay Data

2. **Calculate Results / คำนวณผล**
   - Kill/Death/Assist (KDA)
   - Damage Dealt, Objectives
   - MVP / Match Highlights

3. **Update Player Stats / อัปเดตสถิติ**
   - คำนวณ MMR ใหม่ (Elo Algorithm)
   - อัปเดต Win Rate, Games Played
   - อัปเดต Average Score

4. **Update Leaderboard / อัปเดต Leaderboard**
   - Global Leaderboard (Top 500)
   - Regional Leaderboard
   - Friends Leaderboard
   - Weekly/Monthly/All-time

5. **Season Rank / อันดับ Season**
   - Bronze → Silver → Gold → Platinum → Diamond → Master
   - Promotion Series (ชนะ 3/5 เลื่อน Rank)
   - Demotion Protection (ป้องกันตกอันดับชั่วคราว)

6. **Notify & Reward / แจ้งเตือนและรางวัล**
   - แจ้ง Rank Up/Down
   - ได้รับ Season Badge
   - ได้รับ Rank Rewards (Skin, Border, Icon)

---

### 6. In-App Purchase Flow / Flow การซื้อของในเกม

```
┌─────────────────┐
│  Open In-Game   │
│  Store          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Browse Items   │
│  (Skins/Coins/  │
│   Battle Pass)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Item    │
│  & Confirm      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Choose Payment │
│  (Real Money /  │
│   Virtual       │
│   Currency)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Process        │
│  Transaction    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Success│ │Failed│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Retry
   ▼
┌─────────────────┐
│  Grant Item     │
│  to Inventory   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Receipt &      │
│  Transaction    │
│  Log            │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Open Store / เปิด Store ในเกม**
   - แสดง Featured Items
   - Daily/Weekly Rotating Shop
   - Limited Time Offers

2. **Browse Items / เรียกดูไอเทม**
   - Skins / Cosmetics (ไม่กระทบ Gameplay)
   - Virtual Currency (Coins/Gems)
   - Battle Pass (Season Pass)
   - Loot Box (ถ้ามี — แสดง Drop Rate)

3. **Select & Confirm / เลือกและยืนยัน**
   - แสดง Preview (ลองสวมใส่)
   - แสดงราคา
   - กดยืนยัน

4. **Payment / ชำระเงิน**
   - Real Money: Credit Card, E-wallet
   - Virtual Currency: ใช้ Coins/Gems ที่มี
   - Platform Wallet Balance

5. **Process Transaction / ดำเนินการ**
   - Validate Purchase (ไม่ซื้อซ้ำ)
   - Process Payment
   - Server-side Verification (ป้องกัน Hack)

6. **Grant Item / มอบไอเทม**
   - เพิ่มเข้า Player Inventory
   - แจ้ง Notification
   - สามารถ Equip ได้ทันที

7. **Receipt / ใบเสร็จ**
   - บันทึก Transaction Log
   - ส่ง Email Receipt
   - สามารถขอ Refund ได้ภายใน 14 วัน (ถ้ายังไม่ใช้)

---

### 7. Achievement System Flow / Flow ระบบ Achievement

```
┌─────────────────┐
│  Player         │
│  Action in Game │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Event Tracker  │
│  Captures       │
│  Activity       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Against  │
│  Achievement    │
│  Conditions     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Met   │  │Not   │
│      │  │Met   │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Update Progress
   │              (e.g. 45/100 kills)
   ▼
┌─────────────────┐
│  Unlock         │
│  Achievement    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Award XP /     │
│  Badge / Item   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Display Pop-up │
│  & Notification │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Player Action / กิจกรรมผู้เล่น**
   - Kill Enemy, Complete Quest, Win Match
   - Collect Items, Reach Level
   - Play X Hours, Login X Days

2. **Event Tracker / ติดตามเหตุการณ์**
   - Server-side Event Tracking
   - Increment Counter
   - Check Conditions Real-time

3. **Check Conditions / ตรวจสอบเงื่อนไข**
   - Simple: "Kill 100 enemies"
   - Compound: "Win 10 matches in a row"
   - Time-based: "Complete in under 5 minutes"
   - Hidden: ไม่แสดงจนกว่าจะทำสำเร็จ

4. **Unlock Achievement / ปลดล็อค**
   - Mark Achievement as Unlocked
   - Record Unlock Timestamp
   - Update Achievement List

5. **Award / มอบรางวัล**
   - XP (Experience Points)
   - Badge / Trophy
   - Exclusive Item / Skin
   - Achievement Points (Gamerscore)

6. **Notification / แจ้งเตือน**
   - In-game Pop-up
   - Sound Effect
   - แชร์ไปโซเชียล (Optional)

---

### 8. Social Features Flow / Flow ฟีเจอร์สังคม

```
┌─────────────────┐
│  Send Friend    │
│  Request        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Recipient      │
│  Accept/Decline │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Accept│  │Decline│
└──┬───┘  └──────┘
   │
   ▼
┌─────────────────┐
│  Friends List   │
│  (Online Status)│
└────────┬────────┘
         │
    ┌────┴──────────┐
    │       │       │
    ▼       ▼       ▼
┌──────┐┌──────┐┌──────┐
│Chat  ││Invite││View  │
│      ││to    ││Profile│
│      ││Game  ││      │
└──┬───┘└──┬───┘└──┬───┘
   │       │       │
   └───────┴───┬───┘
               │
               ▼
┌─────────────────┐
│  Activity       │
│  Feed           │
│  (Friends'      │
│   Activities)   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Friend Request / ขอเป็นเพื่อน**
   - ค้นหาด้วย Username / Player ID
   - ส่ง Friend Request
   - แนบ Message (Optional)

2. **Accept/Decline / ตอบรับ/ปฏิเสธ**
   - แจ้ง Notification ไปผู้รับ
   - Accept: เพิ่มใน Friends List ทั้ง 2 ฝ่าย
   - Decline: ไม่แจ้งผู้ส่ง

3. **Friends List / รายชื่อเพื่อน**
   - แสดง Online/Offline Status
   - แสดง Currently Playing (เกมอะไร)
   - แสดง Last Online

4. **Chat / แชท**
   - Text Chat (1-on-1, Group)
   - Voice Chat (Party Voice)
   - Send Emojis/Stickers

5. **Invite to Game / เชิญเข้าเกม**
   - ส่ง Game Invite
   - Join Party/Lobby
   - เล่นด้วยกัน

6. **Activity Feed / ฟีดกิจกรรม**
   - เพื่อนซื้อเกมใหม่
   - เพื่อนได้ Achievement
   - เพื่อนเริ่มเล่นเกม
   - เพื่อนเขียน Review

---

## 📝 Notes / หมายเหตุ

### Anti-Cheat / ป้องกันโกง

- Client-side Anti-cheat (Kernel-level)
- Server-side Validation ทุก Action
- Behavior Analysis (Aimbot Detection, Speed Hack)
- Report System + Manual Review

### Regional Compliance / การปฏิบัติตามกฎหมายท้องถิ่น

- Loot Box: แสดง Drop Rate (Required ในหลายประเทศ)
- Age Verification สำหรับเนื้อหา Mature
- Spending Limits สำหรับผู้เยาว์
- PDPA / GDPR Compliance

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- CDN สำหรับ Game Downloads (Multi-region)
- WebSocket สำหรับ Real-time Features
- Game Server: Low-latency (< 50ms)
- Redis สำหรับ Leaderboard & Session Cache

### Security Considerations / ข้อควรพิจารณาด้านความปลอดภัย

- DRM Protection (Digital Rights Management)
- Payment: PCI DSS Compliant
- Account Security: 2FA, Login History
- DDoS Protection สำหรับ Game Servers

---

**Last Updated:** February 24, 2026
