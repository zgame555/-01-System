# Ad Management System Flow / Flow ระบบจัดการโฆษณา

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบจัดการโฆษณา ครอบคลุมกระบวนการสำคัญตั้งแต่การสร้างแคมเปญ การกำหนดกลุ่มเป้าหมาย การประมูล (Bidding) การแสดงโฆษณา การติดตาม Click การวัด Conversion การจัดการงบ และการรายงาน

---

## 🔄 Core Flows / Flow หลัก

### 1. Campaign Creation Flow / Flow การสร้างแคมเปญ

```
┌─────────────────┐
│  Set Campaign   │
│  Objective      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Configure      │
│  Campaign       │
│  Details        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Ad      │
│  Groups         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Upload Ad      │
│  Creatives      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Budget &   │
│  Schedule       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review &       │
│  Submit         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Ad Review /    │
│  Approval       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Set Objective / ตั้งเป้าหมาย**
   - Awareness: การรับรู้แบรนด์
   - Consideration: Traffic, Engagement
   - Conversion: Sales, Leads, App Install

2. **Campaign Details / รายละเอียดแคมเปญ**
   - ตั้งชื่อแคมเปญ
   - เลือก Channel (Search, Display, Social, Video)
   - กำหนดระยะเวลา (Start/End Date)

3. **Ad Groups / สร้างกลุ่มโฆษณา**
   - แบ่งกลุ่มตาม Theme/Keyword
   - กำหนด Targeting ต่อกลุ่ม
   - ตั้ง Bid ต่อกลุ่ม

4. **Creatives / อัปโหลด Creative**
   - อัปโหลดรูปภาพ/วิดีโอ
   - เขียน Ad Copy (Headline, Description)
   - สร้างหลาย Variations สำหรับ A/B Test

5. **Budget & Schedule / งบและตาราง**
   - Daily Budget / Lifetime Budget
   - Bid Strategy (Manual/Auto)
   - Flight Date (วันเริ่ม-สิ้นสุด)

6. **Review & Approval / ตรวจสอบและอนุมัติ**
   - ตรวจ Ad Policy Compliance
   - Auto-review + Manual Review (ถ้า Flagged)
   - Approve/Reject พร้อมเหตุผล

---

### 2. Targeting Flow / Flow การกำหนดกลุ่มเป้าหมาย

```
┌─────────────────┐
│  Select Target  │
│  Criteria       │
└────────┬────────┘
         │
    ┌────┴─────────┬────────────┐
    │              │            │
    ▼              ▼            ▼
┌──────┐   ┌──────────┐  ┌──────────┐
│Demo- │   │Interest/ │  │Behavior  │
│graphic│  │Topic     │  │/Custom   │
└──┬───┘   └──┬───────┘  └──┬───────┘
   │          │             │
   └────┬─────┴─────────────┘
        │
        ▼
┌─────────────────┐
│  Audience       │
│  Estimation     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Placement      │
│  Selection      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Exclusion &    │
│  Negative Target│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Save Audience  │
│  Segment        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Demographic / ข้อมูลประชากร**
   - อายุ, เพศ, ที่อยู่, ภาษา
   - รายได้, การศึกษา
   - Geo-targeting (ประเทศ, จังหวัด, รัศมี)

2. **Interest & Topic / ความสนใจ**
   - Interest Categories (กีฬา, ท่องเที่ยว, เทคโนโลยี)
   - Keyword Targeting (Search Ads)
   - Contextual Targeting (เนื้อหาที่เกี่ยวข้อง)

3. **Behavior / พฤติกรรม**
   - Custom Audience (จากข้อมูลลูกค้า)
   - Lookalike Audience (คล้ายลูกค้าเดิม)
   - Retargeting (เคยเข้าเว็บ/App)

4. **Audience Estimation / ประมาณกลุ่มเป้าหมาย**
   - แสดง Estimated Reach
   - แสดง Estimated Daily Impressions
   - ปรับ Targeting ให้เหมาะสม

5. **Placement / เลือกตำแหน่ง**
   - Feed, Story, Search, Display Network
   - Device: Mobile/Desktop
   - Specific Website/App (Whitelist)

6. **Exclusion / ยกเว้น**
   - ยกเว้นลูกค้าที่ซื้อแล้ว
   - Negative Keywords (Search)
   - Block Websites/Apps ที่ไม่ต้องการ

---

### 3. Bidding Flow (CPC/CPM/CPA) / Flow การประมูล

```
┌─────────────────┐
│  Ad Request     │
│  (User Visit)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auction        │
│  Trigger        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Eligible Ads   │
│  Selection      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate Ad   │
│  Rank Score     │
│  (Bid × Quality)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Second-Price   │
│  Auction        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Winner         │
│  Selection      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Serve Ad &     │
│  Log Impression │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Ad Request / ขอโฆษณา**
   - ผู้ใช้เข้าเว็บ/App ที่มี Ad Slot
   - ส่ง Ad Request พร้อม User Context
   - ต้องตอบภายใน 100ms

2. **Auction Trigger / เริ่มประมูล**
   - เรียก Real-time Bidding (RTB)
   - DSP ส่ง Bid Response
   - Header Bidding (ถ้ามี)

3. **Eligible Ads / คัดกรองโฆษณา**
   - ตรวจ Budget ยังเหลือ
   - ตรวจ Targeting Match
   - ตรวจ Frequency Cap

4. **Calculate Score / คำนวณคะแนน**
   - Ad Rank = Bid × Quality Score × Expected CTR
   - Quality Score: Relevance, Landing Page Experience
   - Bid Types: CPC (จ่ายต่อคลิก), CPM (จ่ายต่อพันวิว), CPA (จ่ายต่อ Conversion)

5. **Auction / ประมูล**
   - Second-Price Auction: ชนะจ่ายราคาอันดับ 2 + $0.01
   - Vickrey-Clarke-Groves (VCG) Mechanism
   - Reserve Price ขั้นต่ำ

6. **Serve Ad / แสดงโฆษณา**
   - แสดงโฆษณาของผู้ชนะ
   - บันทึก Impression Event
   - CDN สำหรับ Ad Creative

---

### 4. Ad Serving Flow / Flow การแสดงโฆษณา

```
┌─────────────────┐
│  Page/App Load  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Ad Tag / SDK   │
│  Fires          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Ad Server      │
│  Decision       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Render Ad      │
│  Creative       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Viewability    │
│  Tracking       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Log Impression │
│  & Billing      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Page Load / โหลดหน้า**
   - ผู้ใช้โหลดหน้าเว็บ/App
   - Ad Tag (JavaScript) ทำงาน
   - ส่ง Context (URL, User Data)

2. **Ad Decision / ตัดสินใจ**
   - Ad Server เลือกโฆษณา
   - ตรวจ Frequency Cap (ไม่แสดงซ้ำเกินไป)
   - A/B Test ระหว่าง Creatives

3. **Render / แสดง**
   - Display: แสดงรูป/HTML
   - Video: VAST/VPAID Player
   - Native: แสดงตาม Format ของ Publisher

4. **Viewability / วัดการมองเห็น**
   - MRC Standard: 50% pixels visible 1 วินาที (Display)
   - Video: 50% visible 2 วินาที
   - บันทึก Viewable Impression

5. **Log & Billing / บันทึกและเรียกเก็บ**
   - บันทึก Impression Event
   - คำนวณค่าใช้จ่ายตาม Bid Model
   - ส่งข้อมูลไป Billing System

---

### 5. Click Tracking Flow / Flow การติดตาม Click

```
┌─────────────────┐
│  User Clicks    │
│  Ad             │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Click Tracker  │
│  Redirect       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Click          │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Valid │  │Invalid   │
│      │  │(Bot/Fraud)│
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Discard & Log
   ▼
┌─────────────────┐
│  Redirect to    │
│  Landing Page   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Log Click &    │
│  Charge         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **User Click / ผู้ใช้คลิก**
   - คลิกโฆษณา
   - Trigger Click Tracker URL

2. **Click Tracker / ตัวติดตาม**
   - Redirect ผ่าน Tracking Server
   - บันทึก Click Metadata (Timestamp, IP, UA)

3. **Validate / ตรวจสอบ**
   - Bot Detection (User Agent, Behavior)
   - Click Fraud Detection (IP Pattern, Click Frequency)
   - ตรวจสอบ Click ซ้ำ (Deduplication)

4. **Redirect / ส่งไปยัง Landing Page**
   - 302 Redirect ไปยัง Landing Page
   - ใส่ UTM Parameters
   - ส่ง Click ID สำหรับ Conversion Tracking

5. **Log & Charge / บันทึกและเรียกเก็บ**
   - บันทึก Click Event
   - Charge ผู้โฆษณา (CPC Model)
   - อัปเดต Campaign Spend

---

### 6. Conversion Tracking Flow / Flow การติดตาม Conversion

```
┌─────────────────┐
│  User Lands     │
│  on Site        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Pixel / SDK    │
│  Fires          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  User Takes     │
│  Action         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Conversion     │
│  Event Sent     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Attribution    │
│  (Last Click/   │
│   Multi-touch)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Record         │
│  Conversion     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **User Lands / ผู้ใช้มาถึง**
   - เข้าสู่ Landing Page
   - Conversion Pixel/Tag ทำงาน
   - บันทึก Cookie/Click ID

2. **Action / ผู้ใช้ทำ Action**
   - Purchase: ซื้อสินค้า
   - Lead: กรอกฟอร์ม
   - Install: ติดตั้ง App

3. **Conversion Event / ส่ง Event**
   - Server-side Event (CAPI)
   - Client-side Pixel
   - Postback URL (สำหรับ App)

4. **Attribution / ระบุที่มา**
   - Last Click: ให้เครดิต Click สุดท้าย
   - First Click: ให้เครดิต Click แรก
   - Multi-touch: แบ่งเครดิตหลาย Touchpoint
   - Time Decay: ให้น้ำหนัก Touchpoint ใกล้ Conversion

5. **Record / บันทึก**
   - บันทึก Conversion กับ Campaign/Ad Group/Ad
   - คำนวณ Conversion Value
   - อัปเดต ROAS (Return on Ad Spend)

---

### 7. Budget Management Flow / Flow จัดการงบประมาณ

```
┌─────────────────┐
│  Set Campaign   │
│  Budget         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Daily Budget   │
│  Pacing         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Monitor Spend  │
│  vs Budget      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Under │  │Near/Over │
│Budget│  │Budget    │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Throttle / Pause
   ▼
┌─────────────────┐
│  Auto-optimize  │
│  Allocation     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  End of Day     │
│  Reconcile      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Set Budget / ตั้งงบ**
   - Daily Budget: งบต่อวัน
   - Lifetime Budget: งบทั้งแคมเปญ
   - Shared Budget: งบรวมหลายแคมเปญ

2. **Pacing / ควบคุมการใช้**
   - Standard: กระจายสม่ำเสมอทั้งวัน
   - Accelerated: ใช้เร็วที่สุด
   - ปรับตาม Peak Hours

3. **Monitor / ตรวจสอบ**
   - Real-time Spend Tracking
   - Budget Alert (80%, 100%)
   - Forecast Budget Exhaustion

4. **Throttle / ชะลอ**
   - Pause Campaign เมื่อถึง Budget
   - ลด Bid เมื่อใกล้ Budget
   - จัดสรรใหม่ไป Ad Group ที่ Performance ดี

5. **Auto-optimize / ปรับอัตโนมัติ**
   - จัดสรรงบไป Ad Group/Creative ที่ดีที่สุด
   - CPA Optimization
   - Bid Adjustment ตาม Time/Device/Location

6. **Reconcile / สรุปยอด**
   - สรุป Actual Spend vs Budget
   - คำนวณ Over-delivery Adjustment
   - อัปเดต Remaining Budget

---

### 8. Reporting Flow / Flow การรายงาน

```
┌─────────────────┐
│  Collect Raw    │
│  Event Data     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Aggregate &    │
│  Process        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate KPIs │
│  (CTR,CPC,ROAS) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Reports        │
└────────┬────────┘
         │
    ┌────┴─────────┬────────────┐
    │              │            │
    ▼              ▼            ▼
┌──────┐   ┌──────────┐  ┌──────────┐
│Dash  │   │Scheduled │  │Custom    │
│board │   │Report    │  │Export    │
└──────┘   └──────────┘  └──────────┘
```

**ขั้นตอนการทำงาน:**

1. **Collect Data / เก็บข้อมูล**
   - Impressions, Clicks, Conversions
   - Spend, Revenue
   - Viewability, Engagement

2. **Aggregate / รวมข้อมูล**
   - รวมตาม Campaign, Ad Group, Ad, Keyword
   - รวมตาม Time (Hour, Day, Week, Month)
   - Breakdowns (Device, Location, Placement)

3. **Calculate KPIs / คำนวณ KPI**
   - CTR = Clicks / Impressions × 100
   - CPC = Spend / Clicks
   - CPA = Spend / Conversions
   - ROAS = Revenue / Spend

4. **Reports / สร้างรายงาน**
   - Dashboard: Real-time Overview
   - Scheduled: ส่ง Email รายวัน/สัปดาห์
   - Custom: ดาวน์โหลด CSV/PDF

5. **Insights / ข้อเสนอแนะ**
   - Top Performing Ads
   - Underperforming Segments
   - Budget Reallocation แนะนำ

---

## 📝 Notes / หมายเหตุ

### Error Handling / การจัดการข้อผิดพลาด

- Ad Serving ต้องตอบภายใน 100ms (Timeout = No Ad)
- Click Fraud Detection ต้องทำ Real-time
- Budget Over-spend Protection
- Conversion Deduplication

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- CDN สำหรับ Ad Creative Delivery
- Real-time Bidding ต้อง < 100ms Latency
- Batch Processing สำหรับ Reporting
- Pre-aggregated Data สำหรับ Dashboard

### Security Considerations / ข้อควรพิจารณาด้านความปลอดภัย

- Ad Fraud Detection & Prevention
- Privacy Compliance (GDPR, PDPA)
- Consent Management
- Data Clean Room สำหรับ Cross-platform Attribution

### Integration Points / จุดเชื่อมต่อ

- Ad Platforms: Google Ads, Meta Ads, TikTok Ads
- Analytics: Google Analytics, Adobe Analytics
- DMP/CDP: Segment, mParticle
- Billing: Payment Gateway, Invoicing System

---

**Last Updated:** February 24, 2026
