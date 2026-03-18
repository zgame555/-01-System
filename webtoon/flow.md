# Digital Comics / Webtoon System Flow / Flow ระบบเว็บตูนและการ์ตูนดิจิทัล

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบเว็บตูนและการ์ตูนดิจิทัล ครอบคลุมกระบวนการตั้งแต่การอัปโหลดผลงาน การเผยแพร่ตอน การปลดล็อคด้วย Coin จนถึงการจ่ายรายได้ให้ Creator

---

## 🔄 Core Flows / Flow หลัก

### 1. Creator Upload Flow / Flow การอัปโหลดผลงาน

```
┌─────────────────┐
│  Creator        │
│  Registers      │
│  & Verified     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Series  │
│  (Title/Genre/  │
│   Synopsis)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Upload Cover   │
│  Art &          │
│  Thumbnail      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Upload Episode │
│  Images         │
│  (Long Strip /  │
│   Page-by-Page) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Image          │
│  Processing     │
│  (Resize/       │
│   Compress/WebP)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Content        │
│  Review         │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Reject│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Revise &
   │              Resubmit
   ▼
┌─────────────────┐
│  Ready to       │
│  Publish        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Creator Registers / ลงทะเบียน Creator**
   - สมัคร Creator Account
   - ยืนยันตัวตน (Portfolio Review)
   - ยอมรับ Creator Agreement
   - กำหนด Revenue Share (50-70%)

2. **Create Series / สร้าง Series**
   - ตั้งชื่อ Series (ไทย/อังกฤษ)
   - เลือก Genre (Romance, Action, Fantasy, Comedy)
   - เขียน Synopsis (เรื่องย่อ)
   - ตั้งค่า Publish Schedule (รายสัปดาห์/รายเดือน)

3. **Upload Cover Art / อัปโหลดปก**
   - Series Cover (Vertical Banner)
   - Thumbnail สำหรับ Browse Page
   - Episode Thumbnail

4. **Upload Episode Images / อัปโหลดภาพตอน**
   - Long Strip Format (แนวตั้งยาว): Web/Mobile
   - Page-by-Page Format: แบบหนังสือ
   - Recommended Width: 720-800 px
   - Format: JPEG/PNG

5. **Image Processing / ประมวลผลภาพ**
   - Resize ให้เหมาะกับ Screen
   - Compress (ลดขนาดไฟล์)
   - แปลงเป็น WebP (ประหยัด Bandwidth)
   - Generate Low-res Preview

6. **Content Review / ตรวจสอบเนื้อหา**
   - ตรวจสอบตาม Content Policy
   - ตรวจสอบ Age Rating
   - ตรวจสอบ Copyright Infringement

---

### 2. Episode Publishing Flow / Flow การเผยแพร่ตอน

```
┌─────────────────┐
│  Creator        │
│  Finalizes      │
│  Episode        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Publish    │
│  Type           │
│  (Free/Coin/    │
│   Early Access) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Schedule   │
│  Date & Time    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Preview &      │
│  Confirm        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Publish        │
│  (Auto at       │
│   Scheduled     │
│   Time)         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify         │
│  Subscribers    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update         │
│  Series Page    │
│  & Rankings     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Finalize Episode / ตรวจสอบตอนก่อนเผยแพร่**
   - ตรวจสอบภาพครบ
   - ตรวจสอบลำดับถูกต้อง
   - ใส่ Author's Note (ถ้ามี)

2. **Set Publish Type / กำหนดประเภทเผยแพร่**
   - Free: อ่านฟรี (มี Ads)
   - Coin: ต้องใช้ Coin ปลดล็อค
   - Early Access: อ่านก่อนด้วย Coin (ฟรีหลัง X สัปดาห์)
   - Premium: เฉพาะ Subscriber

3. **Set Schedule / ตั้งเวลาเผยแพร่**
   - กำหนดวัน (เช่น ทุกวันจันทร์)
   - กำหนดเวลา (เช่น 00:00 น.)
   - Timezone Setting

4. **Preview & Confirm / ตรวจสอบและยืนยัน**
   - Preview ทั้งตอน (Mobile + Desktop)
   - ตรวจสอบ Coin Price
   - กดยืนยัน

5. **Publish / เผยแพร่**
   - เผยแพร่ตามเวลาที่ตั้งไว้
   - อัปเดต RSS/API
   - สร้าง Notification

6. **Notify Subscribers / แจ้งผู้ติดตาม**
   - Push Notification
   - In-app Badge
   - Email (ถ้าเปิดไว้)

7. **Update Rankings / อัปเดตอันดับ**
   - อัปเดต New Episode Badge
   - คำนวณ Popularity Score
   - อัปเดต Trending List

---

### 3. Free/Coin Unlock Flow / Flow การปลดล็อคตอน (ฟรี/Coin)

```
┌─────────────────┐
│  Reader Selects │
│  Locked Episode │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Unlock   │
│  Status         │
└────────┬────────┘
         │
    ┌────┴──────────┐
    │       │       │
    ▼       ▼       ▼
┌──────┐┌──────┐┌──────┐
│Free  ││Wait  ││Coin  │
│(Old  ││Free  ││Unlock│
│Episode)│(Timer)│      │
└──┬───┘└──┬───┘└──┬───┘
   │       │       │
   │       │       ▼
   │       │  ┌─────────────┐
   │       │  │Check Coin   │
   │       │  │Balance      │
   │       │  └──────┬──────┘
   │       │    ┌────┴────┐
   │       │    │         │
   │       │    ▼         ▼
   │       │ ┌──────┐ ┌──────┐
   │       │ │Enough│ │Not   │
   │       │ │      │ │Enough│
   │       │ └──┬───┘ └──┬───┘
   │       │    │         │
   │       │    │         └──► Buy Coins
   │       │    │
   └───────┴────┘
                │
                ▼
┌─────────────────┐
│  Unlock &       │
│  Start Reading  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Select Locked Episode / เลือกตอนที่ล็อค**
   - แสดง Lock Icon บนตอน
   - แสดงราคา Coin
   - แสดง Free Date (ถ้ามี)

2. **Check Unlock Status / ตรวจสอบสถานะ**
   - ตรวจสอบว่าผู้ใช้ปลดล็อคแล้วหรือยัง
   - ตรวจสอบว่าถึงวัน Free หรือยัง
   - ตรวจสอบ Subscription Status

3. **Unlock Methods / วิธีปลดล็อค**
   - Free (Old Episode): ตอนเก่าอ่านฟรี
   - Wait Free: รอ Timer (เช่น 1 ตอน/24 ชม.)
   - Coin Unlock: ใช้ Coin ปลดล็อคทันที

4. **Check Coin Balance / ตรวจสอบยอด Coin**
   - ตรวจสอบ Coin คงเหลือ
   - ถ้ามีพอ ► หัก Coin
   - ถ้าไม่พอ ► แนะนำซื้อ Coin

5. **Unlock / ปลดล็อค**
   - บันทึกการปลดล็อค (ถาวร)
   - หัก Coin จาก Balance
   - เริ่มอ่านได้ทันที

---

### 4. Reading Experience Flow / Flow ประสบการณ์การอ่าน

```
┌─────────────────┐
│  Open Episode   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Load Images    │
│  (Lazy Loading/ │
│   Progressive)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Scroll         │
│  Reading Mode   │
│  (Vertical/     │
│   Horizontal)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Reader         │
│  Settings       │
│  (Brightness/   │
│   Night Mode)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Track Reading  │
│  Progress       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Episode End    │
│  ► Next Episode │
│  / Rate / Share │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Open Episode / เปิดตอน**
   - โหลด Episode Data
   - แสดง Episode Title + Number
   - บันทึก Reading Start

2. **Load Images / โหลดภาพ**
   - Lazy Loading (โหลดเมื่อ Scroll ถึง)
   - Progressive Loading (Low-res ก่อน ► High-res)
   - Pre-fetch ภาพถัดไป 2-3 ภาพ
   - WebP/AVIF สำหรับประหยัด Bandwidth

3. **Reading Mode / โหมดอ่าน**
   - Vertical Scroll (แนวตั้ง — เว็บตูน)
   - Horizontal Swipe (แนวนอน — มังงะ)
   - Double Tap to Zoom
   - Pinch to Zoom

4. **Reader Settings / ตั้งค่า Reader**
   - Brightness Control
   - Night/Dark Mode
   - Background Color (White/Black/Sepia)
   - Scroll Speed

5. **Track Progress / บันทึกความก้าวหน้า**
   - บันทึกตำแหน่งล่าสุด
   - Sync ระหว่าง Devices
   - Reading History

6. **Episode End / จบตอน**
   - แสดงปุ่ม "Next Episode"
   - แสดง Rating Prompt
   - แสดง Share Button
   - แนะนำ Series คล้ายกัน

---

### 5. Comment Flow / Flow การแสดงความคิดเห็น

```
┌─────────────────┐
│  Reader         │
│  Finishes       │
│  Episode        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Open Comment   │
│  Section        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Write Comment  │
│  (Text/Emoji/   │
│   Sticker)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auto           │
│  Moderation     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Flag  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Hold / Delete
   │
   ▼
┌─────────────────┐
│  Comment        │
│  Published      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Like / Reply   │
│  Interaction    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Finish Episode / อ่านจบตอน**
   - แสดง Comment Section ท้ายตอน
   - แสดง Comment Count
   - เรียงตาม Best / Newest

2. **Open Comments / เปิดส่วนแสดงความคิดเห็น**
   - โหลด Comments (Paginated)
   - แสดง Top Comments
   - แสดง Creator's Pinned Comment

3. **Write Comment / เขียนความคิดเห็น**
   - พิมพ์ข้อความ
   - ใส่ Emoji / Sticker
   - Spoiler Tag (ซ่อนสปอยล์)
   - @mention ผู้ใช้อื่น

4. **Auto Moderation / ตรวจสอบอัตโนมัติ**
   - Spam Filter
   - Profanity Filter
   - Spoiler Detection
   - Link Check

5. **Published / เผยแพร่**
   - แสดงใน Comment Section
   - แจ้ง Creator (ถ้าเปิดไว้)
   - แจ้งผู้ถูก @mention

6. **Interaction / โต้ตอบ**
   - Like Comment
   - Reply to Comment
   - Report Comment
   - Creator Reply (Badge พิเศษ)

---

### 6. Coin Purchase Flow / Flow การซื้อ Coin

```
┌─────────────────┐
│  User Opens     │
│  Coin Store     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Coin    │
│  Package        │
│  (10/50/100/    │
│   500 Coins)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply Bonus    │
│  / First Buy    │
│  Promotion      │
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
   │         └──► Retry
   ▼
┌─────────────────┐
│  Credit Coins   │
│  to Wallet      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Issue Receipt  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Open Coin Store / เปิด Coin Store**
   - แสดง Coin Balance ปัจจุบัน
   - แสดง Package ต่างๆ
   - แสดง Promotion ที่มี

2. **Select Package / เลือก Package**
   - 10 Coins = 35 บาท
   - 50 Coins = 159 บาท (ได้ +5 Bonus)
   - 100 Coins = 299 บาท (ได้ +15 Bonus)
   - 500 Coins = 1,399 บาท (ได้ +100 Bonus)

3. **Promotion / โปรโมชัน**
   - First Purchase Bonus (2x Coins)
   - Daily Login Bonus (Free Coins)
   - Event Bonus (Limited Time)

4. **Payment / ชำระเงิน**
   - In-App Purchase (Apple/Google)
   - Credit/Debit Card
   - E-wallet / PromptPay
   - Carrier Billing

5. **Process / ดำเนินการ**
   - Server Verification (ป้องกัน Hack)
   - Apple/Google Receipt Validation
   - Fraud Detection

6. **Credit Coins / เติม Coin**
   - เพิ่ม Coin เข้า Wallet
   - แจ้ง Notification
   - บันทึก Transaction Log

---

### 7. Creator Payout Flow / Flow การจ่ายรายได้ให้ Creator

```
┌─────────────────┐
│  Collect        │
│  Revenue Data   │
│  (Monthly)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Coin Usage     │
│  per Series     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply Revenue  │
│  Share Split    │
│  (Creator %:    │
│   Platform %)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add Ad Revenue │
│  Share          │
│  (Free Episodes)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Deduct Tax     │
│  (Withholding)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Payout         │
│  Statement      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Transfer to    │
│  Creator        │
│  Bank Account   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Collect Revenue Data / รวบรวมข้อมูลรายได้**
   - นับ Coin Usage ต่อ Episode
   - นับ Ad Views/Clicks (Free Episodes)
   - นับ Subscription Revenue Share

2. **Calculate per Series / คำนวณต่อ Series**
   - Total Coins Used × Coin Value (THB)
   - Unique Readers × Episode
   - Page Views

3. **Revenue Share / แบ่งรายได้**
   - Creator: 50-70% (ตาม Contract)
   - Platform: 30-50%
   - Exclusive Deal: อาจได้ Minimum Guarantee

4. **Ad Revenue / รายได้จากโฆษณา**
   - CPM-based (Cost per Mille)
   - แบ่งตามสัดส่วน Traffic
   - รวมเข้ารายได้ Creator

5. **Tax Deduction / หักภาษี**
   - หักภาษี ณ ที่จ่าย (Withholding Tax)
   - ออกหนังสือรับรองหัก ภาษี (50 ทวิ)
   - รายงาน สรรพากร

6. **Payout Statement / ใบแจ้งยอด**
   - สรุปรายได้รายเดือน
   - แจกแจง Revenue Source
   - แสดง Net Amount

7. **Bank Transfer / โอนเงิน**
   - โอนเข้าบัญชี Creator
   - ภายในวันที่ 15 ของเดือนถัดไป
   - Minimum Payout: 1,000 บาท

---

## 📝 Notes / หมายเหตุ

### Content Policy / นโยบายเนื้อหา

- Age Rating: All Ages, 13+, 16+, 18+
- ห้ามเนื้อหา Hate Speech, Violence ที่รุนแรงเกินไป
- Copyright Protection (DMCA)
- Content Warning สำหรับเนื้อหาละเอียดอ่อน

### Image Optimization / การปรับแต่งภาพ

- WebP/AVIF สำหรับลดขนาดไฟล์ 30-50%
- Lazy Loading + Progressive JPEG
- CDN สำหรับ Image Delivery
- Responsive Images (srcset)

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- Image CDN (Multi-region)
- Pre-fetch Next Episode Images
- Infinite Scroll Reader
- Offline Reading (Cache Episode)

### Security Considerations / ข้อควรพิจารณาด้านความปลอดภัย

- Image Hotlink Protection
- Screenshot Prevention (DRM)
- Rate Limiting สำหรับ API
- Payment Fraud Detection
- PDPA Compliance สำหรับข้อมูลผู้ใช้

---

**Last Updated:** February 24, 2026
