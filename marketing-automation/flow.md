# Marketing Automation System Flow / Flow ระบบ Marketing Automation

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ Marketing Automation ครอบคลุมกระบวนการจัดการ Contact การทำ Email Campaign, Drip Campaign, Lead Scoring, Landing Page, Marketing Attribution, Social Media Automation และ Workflow Automation รองรับการเชื่อมต่อ CRM และการปฏิบัติตาม GDPR/PDPA

---

## 🔄 Core Flows / Flow หลัก

### 1. Contact Management Flow / Flow การจัดการ Contact

```
┌─────────────────────────────────────────┐
│  Import Contacts from:                  │
│  ┌─────┐ ┌─────┐ ┌─────┐ ┌──────────┐ │
│  │ CSV │ │ API │ │ CRM │ │Web Form  │ │
│  └──┬──┘ └──┬──┘ └──┬──┘ └────┬─────┘ │
│     └───────┴───────┴─────────┘        │
└────────────────┬────────────────────────┘
                 │
                 ▼
┌─────────────────┐
│  Validate Data  │
│  - Email Format │
│  - Required     │
│    Fields       │
│  - GDPR Consent │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Deduplicate    │
│  Check          │
│  - Email Match  │
│  - Phone Match  │
│  - Name Match   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│New   │  │Duplicate │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Merge / Update
   │              Existing Record
   ▼
┌─────────────────┐
│  Enrich Data    │
│  - Company Info │
│  - Social       │
│    Profiles     │
│  - Firmographic │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auto-Segment   │
│  - By Industry  │
│  - By Location  │
│  - By Behavior  │
│  - By Lifecycle │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply Tags     │
│  - Source       │
│  - Interest     │
│  - Campaign     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Contact Ready  │
│  for Campaigns  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Import Contacts / นำเข้า Contact**
   - CSV/Excel Upload: อัปโหลดไฟล์พร้อม Field Mapping
   - API Integration: ดึงจากระบบอื่นอัตโนมัติ
   - CRM Sync: ซิงค์จาก Salesforce/HubSpot
   - Web Form: จับจากฟอร์มบนเว็บไซต์
   - Event Registration: จากการลงทะเบียน Event

2. **Validate Data / ตรวจสอบข้อมูล**
   - ตรวจ Email Format ถูกต้อง
   - ตรวจ Required Fields ครบ
   - ตรวจ GDPR/PDPA Consent
   - ลบ Email ที่ไม่ถูกต้อง (Invalid/Disposable)

3. **Deduplicate Check / ตรวจข้อมูลซ้ำ**
   - ตรวจ Email ซ้ำ (Primary Key)
   - ตรวจ Phone ซ้ำ
   - ตรวจ Fuzzy Name Match
   - ถ้าซ้ำ → Merge หรือ Update ข้อมูลเดิม

4. **Enrich Data / เพิ่มข้อมูล**
   - ดึงข้อมูลบริษัทจาก Clearbit / ZoomInfo
   - ดึง Social Profiles
   - เพิ่ม Firmographic Data (ขนาดบริษัท, อุตสาหกรรม)
   - เพิ่ม Technographic Data (เทคโนโลยีที่ใช้)

5. **Auto-Segment / แบ่งกลุ่มอัตโนมัติ**
   - By Industry: เทคโนโลยี, การเงิน, การศึกษา
   - By Location: ประเทศ, จังหวัด
   - By Behavior: Active, Engaged, Inactive
   - By Lifecycle: Subscriber, Lead, MQL, SQL, Customer

6. **Apply Tags / ติดแท็ก**
   - Source Tag: Organic, Paid, Referral
   - Interest Tag: Product A, Product B
   - Campaign Tag: แคมเปญที่เข้าร่วม

---

### 2. Email Campaign Flow / Flow แคมเปญอีเมล

```
┌─────────────────┐
│  Create         │
│  Campaign       │
│  - Name         │
│  - Objective    │
│  - Type         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Target  │
│  Audience       │
│  - Segment      │
│  - List         │
│  - Dynamic      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Design Email   │
│  Template       │
│  - Drag & Drop  │
│  - HTML Editor  │
│  - Pre-built    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Personalize    │
│  Content        │
│  - {{firstName}}│
│  - {{company}}  │
│  - Dynamic      │
│    Content      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Setup A/B Test │
│  (Optional)     │
│  - Subject Line │
│  - Content      │
│  - Send Time    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│No AB │  │A/B Test  │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Split Audience
   │              ► Version A & B
   │              ► Test % (10-20%)
   │              ► Winner = Full Send
   ▼
┌─────────────────┐
│  Schedule Send  │
│  - Date/Time    │
│  - Timezone     │
│  - Send Now     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Pre-Send Check │
│  - Spam Score   │
│  - Link Check   │
│  - Preview      │
│  - Test Send    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Campaign  │
│  (Batch Send    │
│   with Throttle)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Track Results  │
│  - Delivered    │
│  - Open Rate    │
│  - Click Rate   │
│  - Bounce       │
│  - Unsubscribe  │
│  - Conversions  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Campaign Report│
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Campaign / สร้างแคมเปญ**
   - ตั้งชื่อแคมเปญ
   - กำหนด Objective (Awareness, Engagement, Conversion)
   - เลือก Type (Newsletter, Promotion, Announcement)

2. **Select Target Audience / เลือกกลุ่มเป้าหมาย**
   - เลือกจาก Segment ที่สร้างไว้
   - เลือกจาก Static/Dynamic List
   - ใช้ Filter เพิ่มเติม
   - Exclude: Unsubscribed, Bounced, Recent Sent

3. **Design Email Template / ออกแบบเทมเพลต**
   - Drag & Drop Editor สำหรับผู้ใช้ทั่วไป
   - HTML Editor สำหรับ Developer
   - เลือก Pre-built Template
   - Responsive Design (Mobile/Desktop)

4. **Personalize Content / ปรับแต่งเนื้อหา**
   - Merge Tags: {{firstName}}, {{company}}, {{city}}
   - Dynamic Content: แสดงเนื้อหาต่างกันตาม Segment
   - Conditional Logic: ถ้า Industry = Tech → แสดง Content A

5. **Setup A/B Test / ตั้งค่า A/B Test**
   - ทดสอบ Subject Line (2-3 Variants)
   - ทดสอบ Email Content
   - ทดสอบ Send Time
   - กำหนด Test Audience % (10-20%)
   - กำหนด Winner Criteria (Open Rate / Click Rate)
   - Auto-Send Winner ให้ส่วนที่เหลือ

6. **Schedule Send / กำหนดเวลาส่ง**
   - ส่งทันที หรือ ตั้งเวลา
   - กำหนด Timezone
   - Send Time Optimization (AI เลือกเวลาที่ดีที่สุดสำหรับแต่ละคน)

7. **Pre-Send Check / ตรวจสอบก่อนส่ง**
   - Spam Score Check (SpamAssassin)
   - Link Validation
   - Email Preview (Desktop/Mobile)
   - Test Send ให้ทีมตรวจสอบ

8. **Send Campaign / ส่งแคมเปญ**
   - Batch Send พร้อม Throttle (ป้องกัน IP Blacklist)
   - ใช้ Email Service Provider (SES, SendGrid, Mailgun)
   - Handle Bounces อัตโนมัติ

9. **Track Results / ติดตามผล**
   - Delivered Rate: % ที่ส่งถึง
   - Open Rate: % ที่เปิดอ่าน
   - Click Rate: % ที่คลิกลิงก์
   - Bounce Rate: % ที่ส่งไม่ถึง (Hard/Soft)
   - Unsubscribe Rate: % ที่ยกเลิกสมัคร
   - Conversion Rate: % ที่ทำ Action ตาม Goal

---

### 3. Drip Campaign Flow / Flow แคมเปญ Drip

```
┌─────────────────┐
│  Define Trigger  │
│  Event           │
│  - Form Submit   │
│  - Tag Added     │
│  - Purchase      │
│  - Signup        │
└────────┬─────────┘
         │
         ▼
┌─────────────────┐
│  Contact Enters │
│  Drip Sequence  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Email #1  │
│  (Welcome/Intro)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Wait Period    │
│  (e.g. 3 days) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check          │
│  Condition      │
│  (Opened Email?)│
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Yes   │  │No    │
│Opened│  │Open  │
└──┬───┘  └──┬───┘
   │         │
   ▼         ▼
┌────────┐  ┌────────┐
│Send    │  │Send    │
│Email #2│  │Reminder│
│(Deeper │  │Email   │
│Content)│  │(Re-    │
│        │  │engage) │
└───┬────┘  └───┬────┘
    │           │
    └─────┬─────┘
          │
          ▼
┌─────────────────┐
│  Wait Period    │
│  (e.g. 5 days) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Goal     │
│  Achieved?      │
│  (Purchased /   │
│   Signed Up)    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Goal  │  │Not   │
│Met   │  │Yet   │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Continue Sequence
   │              (Email #3, #4, ...)
   ▼
┌─────────────────┐
│  Exit Drip      │
│  - Tag Contact  │
│  - Move to Next │
│    Campaign     │
│  - Notify Sales │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Define Trigger Event / กำหนดเหตุการณ์ Trigger**
   - Form Submit: กรอกฟอร์มบนเว็บ
   - Tag Added: ถูกเพิ่ม Tag เฉพาะ
   - Purchase: ซื้อสินค้า
   - Signup: สมัครสมาชิก
   - Date-based: วันเกิด, วันหมดอายุ Contract

2. **Contact Enters Sequence / Contact เข้าสู่ลำดับ**
   - ตรวจสอบว่า Contact ไม่อยู่ใน Drip อื่นที่ Conflict
   - ตรวจสอบ Frequency Cap (ไม่ส่งถี่เกินไป)
   - เพิ่มเข้า Queue

3. **Send Email #1 / ส่งอีเมลแรก**
   - Welcome Email / Introduction
   - ส่งทันทีหรือตั้งเวลา
   - Personalize ตามข้อมูล Contact

4. **Wait Period / ช่วงรอ**
   - กำหนดระยะเวลารอ (1-7 วัน)
   - สามารถใช้ Smart Wait (Send at Best Time)

5. **Check Condition / ตรวจสอบเงื่อนไข**
   - ตรวจว่าเปิดอ่านไหม (Opened?)
   - ตรวจว่าคลิกไหม (Clicked?)
   - ตรวจว่าเข้าเว็บไหม (Visited Page?)
   - Branch ตามผลลัพธ์

6. **Branch Logic / แยก Logic**
   - Yes Path: ส่ง Content ที่ลึกขึ้น
   - No Path: ส่ง Re-engagement หรือ Reminder
   - สร้าง Multi-Branch ได้ไม่จำกัด

7. **Check Goal / ตรวจสอบเป้าหมาย**
   - ตรวจว่าทำ Conversion หรือยัง
   - ถ้าทำแล้ว → Exit Drip
   - ถ้ายังไม่ → ดำเนินต่อ

8. **Exit Drip / ออกจาก Drip**
   - Tag Contact ตาม Outcome
   - ย้ายไป Campaign ถัดไป
   - แจ้ง Sales Team (ถ้า MQL)
   - สรุปผล Drip Performance

---

### 4. Lead Scoring Flow / Flow การให้คะแนน Lead

```
┌─────────────────┐
│  Define Scoring │
│  Criteria       │
└────────┬────────┘
         │
    ┌────┴────────────┐
    │                 │
    ▼                 ▼
┌──────────┐  ┌───────────┐
│Demographic│ │Behavioral │
│Score      │ │Score      │
│(Fit)      │ │(Interest) │
└──┬───────┘  └──┬────────┘
   │             │
   ▼             ▼
┌──────────┐  ┌───────────┐
│+10 Title │  │+5 Open    │
│  = C-Level│ │  Email    │
│+8 Company│  │+10 Click  │
│  Size>100│  │  Link     │
│+5 Industry│ │+20 Visit  │
│  = Target│  │  Pricing  │
│+3 Location│ │+15 Download│
│  = Local │  │  eBook    │
│-5 Student│  │+25 Request│
│  Email   │  │  Demo     │
│          │  │-10 No     │
│          │  │  Activity │
│          │  │  30 days  │
└──┬───────┘  └──┬────────┘
   │             │
   └──────┬──────┘
          │
          ▼
┌─────────────────┐
│  Calculate      │
│  Total Score    │
│  = Fit +        │
│    Interest     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Classify Lead  │
└────────┬────────┘
         │
    ┌────┴────────────┬─────────────┐
    │                 │             │
    ▼                 ▼             ▼
┌──────────┐  ┌───────────┐  ┌──────────┐
│Hot Lead  │  │Warm Lead  │  │Cold Lead │
│Score>80  │  │Score 40-80│  │Score<40  │
└──┬───────┘  └──┬────────┘  └──┬───────┘
   │             │              │
   ▼             ▼              ▼
┌──────────┐  ┌───────────┐  ┌──────────┐
│Route to  │  │Continue   │  │Nurture   │
│Sales     │  │Nurturing  │  │Campaign  │
│Immediately│ │Campaigns  │  │/ Re-     │
│(MQL→SQL) │  │           │  │Engage    │
└──────────┘  └───────────┘  └──────────┘
```

**ขั้นตอนการทำงาน:**

1. **Define Scoring Criteria / กำหนดเกณฑ์การให้คะแนน**
   - แบ่งเป็น 2 มิติ: Demographic (Fit) + Behavioral (Interest)
   - กำหนดคะแนนแต่ละ Action/Attribute
   - กำหนด Decay Rules (คะแนนลดเมื่อไม่มี Activity)

2. **Demographic Score / คะแนนด้าน Profile**
   - Job Title: C-Level +10, Manager +7, Staff +3
   - Company Size: >100 +8, >50 +5, <10 +2
   - Industry: Target Industry +5
   - Location: Local +3
   - Negative: Student Email -5, Competitor -10

3. **Behavioral Score / คะแนนด้านพฤติกรรม**
   - Open Email: +5
   - Click Link: +10
   - Visit Pricing Page: +20
   - Download Content: +15
   - Request Demo: +25
   - Attend Webinar: +20
   - No Activity 30 days: -10

4. **Calculate Total Score / คำนวณคะแนนรวม**
   - Total = Demographic Score + Behavioral Score
   - คำนวณ Real-time เมื่อมี Activity ใหม่
   - เก็บ Score History

5. **Classify Lead / จัดประเภท Lead**
   - Hot Lead (>80): พร้อมซื้อ → ส่งให้ Sales ทันที
   - Warm Lead (40-80): สนใจ → ดูแลต่อด้วย Campaign
   - Cold Lead (<40): ยังไม่สนใจ → Nurture Campaign

6. **Route to Sales / ส่งให้ Sales**
   - MQL → SQL Conversion
   - สร้าง Alert ให้ Sales Team
   - สร้าง Task ใน CRM
   - ส่ง Contact Details พร้อม Activity History

---

### 5. Landing Page Flow / Flow หน้า Landing Page

```
┌─────────────────┐
│  Create Landing │
│  Page           │
│  - Drag & Drop  │
│  - Template     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Design Page    │
│  - Hero Section │
│  - Benefits     │
│  - Social Proof │
│  - CTA          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Form    │
│  - Fields       │
│  - Validation   │
│  - Progressive  │
│    Profiling    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Thank You  │
│  Page / Action  │
│  - Redirect     │
│  - Download     │
│  - Message      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Setup A/B Test │
│  (Optional)     │
│  - Headline     │
│  - CTA Button   │
│  - Layout       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Publish Page   │
│  - Custom URL   │
│  - SEO Settings │
│  - Tracking     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Visitor Lands  │
│  on Page        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Track          │
│  Conversions    │
│  - Views        │
│  - Submissions  │
│  - Conv. Rate   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Form Submitted │
│  ► Create/Update│
│    Contact      │
│  ► Trigger      │
│    Workflow     │
│  ► Add to       │
│    Campaign     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Landing Page / สร้าง Landing Page**
   - Drag & Drop Builder
   - เลือกจาก Template Gallery
   - Clone จาก Page ที่มีอยู่

2. **Design Page / ออกแบบหน้า**
   - Hero Section: Headline + Sub-headline + CTA
   - Benefits: ประโยชน์ที่ได้รับ
   - Social Proof: Testimonials, Reviews, Logos
   - CTA: Call-to-Action Button ที่ชัดเจน

3. **Create Form / สร้างฟอร์ม**
   - กำหนด Fields (Name, Email, Phone, Company)
   - Validation Rules
   - Progressive Profiling: ถามข้อมูลเพิ่มทีละนิดในครั้งถัดๆ ไป
   - Hidden Fields: UTM Parameters, Source

4. **Set Thank You Action / กำหนดหลังส่งฟอร์ม**
   - Redirect ไปหน้าอื่น
   - Download ไฟล์ (eBook, Whitepaper)
   - แสดงข้อความขอบคุณ

5. **Setup A/B Test / ตั้งค่า A/B Test**
   - ทดสอบ Headline
   - ทดสอบ CTA Button (สี, ข้อความ)
   - ทดสอบ Layout
   - กำหนด Traffic Split % และ Duration

6. **Publish Page / เผยแพร่หน้า**
   - กำหนด Custom URL
   - ตั้งค่า SEO (Title, Meta Description)
   - เพิ่ม Tracking Code (Google Analytics, Facebook Pixel)

7. **Track Conversions / ติดตาม Conversion**
   - Page Views: จำนวนคนเข้าชม
   - Form Submissions: จำนวนคนกรอกฟอร์ม
   - Conversion Rate: % ที่ Convert (เป้าหมาย > 20%)

8. **Form Submitted / ฟอร์มถูกส่ง**
   - สร้าง/อัปเดต Contact
   - Trigger Workflow (ส่ง Email, Add Tag, Score)
   - เพิ่มเข้า Campaign/Drip

---

### 6. Marketing Attribution Flow / Flow การวัดผลการตลาด

```
┌─────────────────┐
│  Visitor Arrives│
│  (Track Source) │
│  - UTM Params   │
│  - Referrer     │
│  - Cookie       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Track Every    │
│  Touchpoint     │
│  - Page Visit   │
│  - Email Open   │
│  - Ad Click     │
│  - Social       │
│  - Event        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Build Customer │
│  Journey        │
│  Timeline       │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────────┐
│  CUSTOMER JOURNEY EXAMPLE               │
│                                         │
│  Day 1    Day 5    Day 12   Day 20     │
│  ┌───┐   ┌───┐   ┌───┐   ┌───┐       │
│  │Ad │►  │Blog│►  │Email│►  │Demo│► $  │
│  │Click│  │Visit│  │Click│  │Call│ Deal│
│  └───┘   └───┘   └───┘   └───┘       │
│                                         │
│  First    Multi    Last    Revenue     │
│  Touch    Touch    Touch   $10,000     │
└────────────────┬────────────────────────┘
         │
         ▼
┌─────────────────┐
│  Apply          │
│  Attribution    │
│  Model          │
└────────┬────────┘
         │
    ┌────┴──────────┬─────────────┐
    │               │             │
    ▼               ▼             ▼
┌──────────┐  ┌──────────┐  ┌──────────┐
│First     │  │Last      │  │Multi-    │
│Touch     │  │Touch     │  │Touch     │
│100% to   │  │100% to   │  │Split     │
│First     │  │Last      │  │Credit    │
│Channel   │  │Channel   │  │Across    │
└──────────┘  └──────────┘  └──────────┘
         │
         ▼
┌─────────────────┐
│  Calculate ROI  │
│  per Channel    │
│  - Spend        │
│  - Revenue      │
│  - ROI %        │
│  - CAC          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Attribution    │
│  Report &       │
│  Dashboard      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Track Source / ติดตามแหล่งที่มา**
   - UTM Parameters: source, medium, campaign, content, term
   - HTTP Referrer
   - First-Party Cookie (Cross-Session Tracking)
   - Device Fingerprint (ถ้าไม่มี Cookie)

2. **Track Every Touchpoint / ติดตามทุก Touchpoint**
   - Website Visit: หน้าที่เข้าชม + เวลาอยู่
   - Email: Open, Click
   - Ad: Impression, Click
   - Social Media: Engagement
   - Event: Registration, Attendance

3. **Build Customer Journey / สร้าง Customer Journey**
   - เรียง Touchpoints ตามเวลา
   - สร้าง Timeline ของ Customer
   - แสดง Path to Conversion

4. **Apply Attribution Model / ใช้โมเดล Attribution**
   - **First Touch**: ให้เครดิต 100% กับ Touchpoint แรก
   - **Last Touch**: ให้เครดิต 100% กับ Touchpoint สุดท้าย
   - **Linear**: แบ่งเท่ากันทุก Touchpoint
   - **Time Decay**: ให้น้ำหนักมากกับ Touchpoint ล่าสุด
   - **U-Shape**: First 40% + Last 40% + Middle 20%
   - **W-Shape**: First 30% + Lead Creation 30% + Opportunity 30% + Rest 10%

5. **Calculate ROI per Channel / คำนวณ ROI แต่ละช่องทาง**
   - Marketing Spend: ค่าใช้จ่ายต่อช่องทาง
   - Revenue Generated: รายได้ที่เกิด
   - ROI % = (Revenue - Spend) / Spend × 100
   - CAC = Customer Acquisition Cost

6. **Attribution Report / รายงาน Attribution**
   - Channel Performance Dashboard
   - Campaign Comparison
   - Revenue Attribution per Channel
   - Budget Recommendation

---

### 7. Social Media Automation Flow / Flow Social Media Automation

```
┌─────────────────┐
│  Create Content │
│  - Text         │
│  - Image/Video  │
│  - Hashtags     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select         │
│  Platforms      │
│  - Facebook     │
│  - Instagram    │
│  - Twitter/X    │
│  - LinkedIn     │
│  - TikTok       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Customize per  │
│  Platform       │
│  - Char Limit   │
│  - Image Size   │
│  - Hashtags     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Schedule Post  │
│  - Date/Time    │
│  - Best Time    │
│    Suggestion   │
│  - Queue        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Approval       │
│  Workflow       │
│  (Optional)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auto-Publish   │
│  to All         │
│  Platforms      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Track          │
│  Engagement     │
│  - Likes        │
│  - Comments     │
│  - Shares       │
│  - Reach        │
│  - Clicks       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Social         │
│  Analytics      │
│  Dashboard      │
│  - Performance  │
│  - Best Content │
│  - Best Time    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Content / สร้างเนื้อหา**
   - เขียน Post Text
   - แนบ Image/Video
   - เพิ่ม Hashtags
   - ใช้ AI Generate Caption (Optional)

2. **Select Platforms / เลือก Platform**
   - เลือกหลาย Platform พร้อมกัน
   - Facebook, Instagram, Twitter/X, LinkedIn, TikTok, LINE
   - กำหนด Platform-Specific Settings

3. **Customize per Platform / ปรับแต่งต่อ Platform**
   - Twitter/X: จำกัด 280 ตัวอักษร
   - Instagram: เน้น Visual + Hashtags 30 อัน
   - LinkedIn: Professional Tone
   - ปรับ Image Size ตาม Platform

4. **Schedule Post / ตั้งเวลาโพสต์**
   - กำหนดวันเวลา
   - Best Time Suggestion จาก AI
   - ใช้ Content Queue (เรียงคิว)
   - Content Calendar View

5. **Approval Workflow / ขั้นตอนอนุมัติ**
   - ส่งให้ Manager/Client อนุมัติ
   - Approve / Request Changes
   - Version Control

6. **Auto-Publish / เผยแพร่อัตโนมัติ**
   - ส่งไปทุก Platform ตามเวลาที่กำหนด
   - ใช้ Platform API
   - Handle Errors (Re-try)

7. **Track Engagement / ติดตามการมีส่วนร่วม**
   - Likes, Comments, Shares
   - Reach & Impressions
   - Link Clicks
   - Follower Growth

8. **Social Analytics Dashboard / แดชบอร์ด**
   - Performance Overview
   - Best Performing Content
   - Best Posting Time
   - Audience Demographics

---

### 8. Workflow Automation Flow / Flow Workflow Automation

```
┌─────────────────┐
│  Define Trigger │
│  - Contact      │
│    Created      │
│  - Tag Added    │
│  - Form Submit  │
│  - Date-Based   │
│  - Score Change │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Trigger Fires  │
│  (Event Occurs) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check          │
│  Conditions     │
│  - IF Contact   │
│    has Tag X    │
│  - IF Score > N │
│  - IF Segment   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Match │  │No    │
│      │  │Match │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Exit / Alternative Path
   ▼
┌─────────────────┐
│  Execute        │
│  Actions        │
└────────┬────────┘
         │
    ┌────┴──────┬───────┬────────┐
    │           │       │        │
    ▼           ▼       ▼        ▼
┌──────┐  ┌──────┐ ┌──────┐ ┌──────┐
│Send  │  │Add   │ │Update│ │Notify│
│Email │  │Tag / │ │Score │ │CRM / │
│      │  │Remove│ │      │ │Sales │
└──────┘  └──────┘ └──────┘ └──────┘
         │
         ▼
┌─────────────────┐
│  Wait / Delay   │
│  (Optional)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Branch Logic   │
│  (IF/ELSE)      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Path A│  │Path B│
│      │  │      │
└──┬───┘  └──┬───┘
   │         │
   └────┬────┘
        │
        ▼
┌─────────────────┐
│  End Workflow    │
│  / Loop Back    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Define Trigger / กำหนด Trigger**
   - Contact Created: เมื่อสร้าง Contact ใหม่
   - Tag Added: เมื่อเพิ่ม Tag ให้ Contact
   - Form Submitted: เมื่อกรอกฟอร์ม
   - Date-Based: ตามวันที่ (Birthday, Renewal Date)
   - Score Changed: เมื่อ Lead Score เปลี่ยน
   - Custom Event: Webhook จากระบบอื่น

2. **Trigger Fires / Trigger ทำงาน**
   - ระบบตรวจจับ Event
   - สร้าง Workflow Instance
   - เริ่มประมวลผล

3. **Check Conditions / ตรวจสอบเงื่อนไข**
   - ตรวจ Contact Properties
   - ตรวจ Tags
   - ตรวจ Score
   - ตรวจ Segment Membership
   - ตรวจ Activity History

4. **Execute Actions / ทำ Actions**
   - **Send Email**: ส่ง Email ที่กำหนด
   - **Add/Remove Tag**: จัดการ Tag
   - **Update Score**: เพิ่ม/ลดคะแนน
   - **Update Field**: อัปเดตข้อมูล Contact
   - **Notify Team**: ส่งแจ้งเตือนให้ทีม
   - **CRM Action**: สร้าง Deal/Task ใน CRM
   - **Webhook**: เรียก API ระบบอื่น

5. **Wait/Delay / รอ**
   - Wait ตามเวลา (1 day, 3 days, 1 week)
   - Wait จนกว่าจะเกิด Event (Until Email Opened)

6. **Branch Logic / แยก Logic**
   - IF/ELSE: แยกตาม Condition
   - Multi-Branch: แยกหลายทาง
   - A/B Split: แบ่ง Traffic

7. **End Workflow / สิ้นสุด**
   - End: จบ Workflow
   - Loop Back: กลับไปทำซ้ำ
   - Move to Another Workflow

---

## 📝 Notes / หมายเหตุ

### CRM Integration / การเชื่อมต่อ CRM

- ซิงค์ Contact ทั้งสองทาง (Bi-directional Sync)
- ส่ง MQL ไปยัง CRM อัตโนมัติ
- อัปเดต Lead Score ใน CRM
- Track Deal Status กลับมาคำนวณ ROI

### GDPR / PDPA Compliance / การปฏิบัติตามกฎหมาย

- เก็บ Consent Record ทุกครั้ง
- Double Opt-in สำหรับ Email Subscription
- Unsubscribe Link ในทุก Email
- Data Subject Access Request (DSAR) Support
- Right to be Forgotten (Data Deletion)
- Cookie Consent Banner บน Landing Page

### Email Deliverability / การส่ง Email ให้ถึง

- ตั้งค่า SPF, DKIM, DMARC Records
- Warm Up IP Address ใหม่ก่อนส่งจำนวนมาก
- ทำความสะอาด Email List เป็นระยะ
- ติดตาม Bounce Rate (เป้าหมาย < 2%)
- ติดตาม Spam Complaint Rate (เป้าหมาย < 0.1%)

### Performance Optimization / การเพิ่มประสิทธิภาพ

- ใช้ Message Queue (RabbitMQ/Kafka) สำหรับ Email Sending
- ใช้ Background Jobs สำหรับ Workflow Processing
- ใช้ Redis Cache สำหรับ Lead Score Calculation
- ใช้ CDN สำหรับ Landing Page Assets
- ใช้ Database Partitioning สำหรับ Event Data ขนาดใหญ่

### Analytics & Reporting / การวิเคราะห์

- Real-time Dashboard สำหรับ Campaign Performance
- Cohort Analysis สำหรับ Drip Campaign
- Funnel Analysis สำหรับ Conversion Path
- Revenue Attribution Report
- Channel ROI Comparison

---

**Last Updated:** February 24, 2026
