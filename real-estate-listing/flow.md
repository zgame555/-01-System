# Real Estate Listing System Flow / Flow ระบบประกาศอสังหาริมทรัพย์

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบประกาศอสังหาริมทรัพย์ ครอบคลุมกระบวนการลงทะเบียนตัวแทน การลงประกาศ การค้นหา/กรอง การสอบถาม/Lead ทัวร์เสมือนจริง และเครื่องคำนวณสินเชื่อ

> **หมายเหตุ:** ระบบต้องรองรับข้อมูลทรัพย์สินจำนวนมากและการค้นหาแบบ Geo-spatial รวมถึง SEO ที่ดีเพื่อดึงดูดผู้เข้าชม

---

## 🔄 Core Flows / Flow หลัก

### 1. Agent Registration Flow / Flow การลงทะเบียนตัวแทน

```
┌─────────────────┐
│  Agent Applies  │
│  for Account    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Submit Info    │
│  - Personal     │
│  - License No.  │
│  - Agency       │
│  - Experience   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify License │
│  & Credentials  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         └──► Request Correction
   ▼
┌─────────────────┐
│  Choose Plan    │
│  - Free (5 list)│
│  - Pro (50 list)│
│  - Premium (∞)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Setup Profile  │
│  - Photo        │
│  - Bio          │
│  - Specialty    │
│  - Service Area │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Account Active │
│  Start Listing  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Agent Applies / ตัวแทนสมัคร**
   - กรอกข้อมูลส่วนบุคคลและข้อมูลตัวแทน
   - ระบุหมายเลขใบอนุญาตนายหน้า
   - ระบุบริษัทต้นสังกัด

2. **Verify License / ตรวจสอบใบอนุญาต**
   - ตรวจกับฐานข้อมูลกรมที่ดิน/สมาคมนายหน้า
   - ตรวจว่าใบอนุญาตยังไม่หมดอายุ
   - ตรวจประวัติร้องเรียน

3. **Choose Plan / เลือกแผน**
   - Free: ลงประกาศได้ 5 รายการ
   - Pro: ลงได้ 50 รายการ + Featured Listing
   - Premium: ไม่จำกัด + Priority Placement + Analytics

4. **Setup Profile / ตั้งค่าโปรไฟล์**
   - อัปโหลดรูปถ่ายมืออาชีพ
   - เขียน Bio และความเชี่ยวชาญ
   - ระบุพื้นที่ให้บริการ

5. **Account Active / บัญชีพร้อมใช้งาน**
   - เข้าถึง Agent Dashboard
   - เริ่มลงประกาศทรัพย์สิน
   - รับ Lead จากผู้สนใจ

---

### 2. Property Listing Flow / Flow การลงประกาศทรัพย์สิน

```
┌─────────────────┐
│  Agent Creates  │
│  Listing        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Property Info  │
│  - Type (Condo/ │
│    House/Land)  │
│  - Address      │
│  - Size/Rooms   │
│  - Price        │
│  - Sale/Rent    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Upload Media   │
│  - Photos (20+) │
│  - Floor Plan   │
│  - Video Tour   │
│  - 360° Photos  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add Details    │
│  - Amenities    │
│  - Nearby Places│
│  - Description  │
│  - Map Location │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Listing    │
│  Options        │
│  - Featured?    │
│  - Duration     │
│  - Contact Pref │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review &       │
│  Moderation     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Approve│ │Reject│
└──┬───┘  └──┬───┘
   │         └──► Notify & Reason
   ▼
┌─────────────────┐
│  Published &    │
│  SEO Indexed    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Listing / สร้างประกาศ**
   - เลือกประเภท (คอนโด, บ้าน, ทาวน์เฮ้าส์, ที่ดิน, อาคารพาณิชย์)
   - ระบุที่อยู่พร้อมพิกัด GPS
   - กรอกข้อมูลพื้นฐาน (ขนาด, จำนวนห้อง, ราคา)

2. **Upload Media / อัปโหลดสื่อ**
   - ภาพถ่าย HD อย่างน้อย 10-20 รูป
   - Floor Plan (แผนผังห้อง)
   - Video Tour / 360° Interactive Photos
   - Auto-compress และ Watermark

3. **Add Details / เพิ่มรายละเอียด**
   - สิ่งอำนวยความสะดวก (สระว่ายน้ำ, ฟิตเนส, ที่จอดรถ)
   - สถานที่ใกล้เคียง (BTS, โรงเรียน, ห้าง)
   - คำอธิบายดึงดูดใจ (Copywriting)
   - Pin ตำแหน่งบนแผนที่

4. **Set Options / ตั้งค่าประกาศ**
   - Featured Listing (แสดงด้านบน)
   - ระยะเวลาประกาศ (30/60/90 วัน)
   - วิธีติดต่อ (โทร, LINE, Email)

5. **Review & Moderation / ตรวจสอบ**
   - ทีม QA ตรวจภาพ (ไม่เบลอ, ไม่มีข้อมูลผิด)
   - ตรวจราคาว่าสมเหตุสมผล
   - ตรวจข้อมูลไม่ซ้ำซ้อน

6. **Published / เผยแพร่**
   - เผยแพร่บนเว็บไซต์
   - Index สำหรับ Search Engine (SEO)
   - แจ้งผู้ที่ตั้ง Alert ไว้

---

### 3. Search & Filter Flow / Flow การค้นหาและกรอง

```
┌─────────────────┐
│  User Searches  │
│  Property       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Search Methods │
│  - Map-based    │
│  - Text Search  │
│  - Voice Search │
│  - Saved Search │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply Filters  │
│  - Location     │
│  - Price Range  │
│  - Property Type│
│  - Bedrooms     │
│  - Size (sq.m.) │
│  - Sale / Rent  │
│  - Amenities    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Sort Results   │
│  - Relevance    │
│  - Price Low-Hi │
│  - Newest First │
│  - Distance     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Display        │
│  - List View    │
│  - Map View     │
│  - Gallery View │
└────────┬────────┘
         │
    ┌────┼──────────┐
    │    │          │
    ▼    ▼          ▼
┌─────┐┌──────┐┌────────┐
│View ││Save  ││Share   │
│Detail││Favor-││Listing │
│     ││ite   ││        │
└─────┘└──────┘└────────┘
```

**ขั้นตอนการทำงาน:**

1. **Search / ค้นหา**
   - Map-based: ลากแผนที่เพื่อค้นหาพื้นที่
   - Text: พิมพ์ชื่อโครงการ, ทำเล, ย่าน
   - Voice: ค้นหาด้วยเสียง
   - Saved Search: บันทึกเงื่อนไขค้นหาประจำ

2. **Apply Filters / ใช้ตัวกรอง**
   - ทำเล (จังหวัด, เขต, แขวง, ใกล้รถไฟฟ้า)
   - ช่วงราคา (Slider)
   - ประเภท, จำนวนห้องนอน, ขนาด
   - สิ่งอำนวยความสะดวก

3. **Sort / เรียงลำดับ**
   - ตาม Relevance (AI-powered)
   - ราคาต่ำ-สูง / สูง-ต่ำ
   - ประกาศล่าสุด
   - ระยะทางจากจุดที่เลือก

4. **Display / แสดงผล**
   - List View: รายการแบบเลื่อน
   - Map View: แสดง Pin บนแผนที่
   - Gallery View: เน้นภาพถ่าย

5. **Actions / การดำเนินการ**
   - ดูรายละเอียดเต็ม
   - บันทึกลง Favorite
   - แชร์ผ่าน Social Media / LINE

---

### 4. Inquiry & Lead Flow / Flow การสอบถามและจัดการ Lead

```
┌─────────────────┐
│  User Views     │
│  Listing Detail │
└────────┬────────┘
         │
    ┌────┼──────────┐
    │    │          │
    ▼    ▼          ▼
┌─────┐┌──────┐┌────────┐
│Phone││Chat/ ││Inquiry │
│Call ││LINE  ││Form   │
└──┬──┘└──┬───┘└───┬────┘
   │      │        │
   └──────┼────────┘
          │
          ▼
┌─────────────────┐
│  Create Lead    │
│  in CRM         │
│  - Source       │
│  - Property     │
│  - Contact Info │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Agent Receives │
│  Notification   │
│  (Instant)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Agent Responds │
│  (< 30 min SLA) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Follow-up      │
│  Pipeline       │
│  New ► Contact  │
│  ► Viewing      │
│  ► Negotiation  │
│  ► Closed       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Won   │  │Lost  │
└──┬───┘  └──┬───┘
   │         └──► Log Reason
   ▼
┌─────────────────┐
│  Transaction    │
│  Completed      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **User Inquires / ผู้ใช้สอบถาม**
   - โทรศัพท์โดยตรง
   - แชทผ่าน LINE/Chat ในเว็บ
   - กรอก Inquiry Form

2. **Create Lead / สร้าง Lead**
   - บันทึกข้อมูลใน CRM อัตโนมัติ
   - ระบุ Source (ช่องทางที่มา)
   - เชื่อมกับ Property ที่สนใจ

3. **Agent Notification / แจ้งเตือนตัวแทน**
   - Push Notification ทันที
   - Email + SMS
   - SLA: ต้องตอบภายใน 30 นาที

4. **Agent Responds / ตัวแทนตอบกลับ**
   - ให้ข้อมูลเพิ่มเติม
   - นัดเข้าชมทรัพย์สิน
   - เสนอทรัพย์สินทางเลือก

5. **Lead Pipeline / Pipeline การขาย**
   - New → Contacted → Viewing → Negotiation → Closed
   - ติดตามทุกขั้นตอน
   - ตั้ง Reminder สำหรับ Follow-up

---

### 5. Virtual Tour Flow / Flow ทัวร์เสมือนจริง

```
┌─────────────────┐
│  Agent Uploads  │
│  360° Photos    │
│  or Video       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Process &      │
│  Stitch 360°    │
│  Images         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Tour    │
│  - Link Rooms   │
│  - Add Hotspots │
│  - Add Info     │
│  - Floor Plan   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Publish Tour   │
│  - Embed Link   │
│  - Standalone   │
│  - VR Support   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  User Views     │
│  Tour           │
│  - Browser      │
│  - Mobile       │
│  - VR Headset   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Track          │
│  Engagement     │
│  - Time Spent   │
│  - Rooms Viewed │
│  - Interactions │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Upload 360° Content / อัปโหลดเนื้อหา 360°**
   - ถ่ายภาพ 360° ทุกห้อง
   - ถ่ายวิดีโอ Walk-through
   - ถ่ายมุมมองภายนอก/บริเวณโดยรอบ

2. **Process / ประมวลผล**
   - Stitch ภาพเข้าด้วยกัน
   - ปรับแสง/สี ให้สวยงาม
   - สร้าง Low/High Resolution Versions

3. **Create Tour / สร้างทัวร์**
   - เชื่อมห้องต่างๆ เข้าด้วยกัน (Navigation)
   - เพิ่ม Hotspot ข้อมูล (กดดูรายละเอียดจุดต่างๆ)
   - เชื่อมกับ Floor Plan
   - เพิ่ม Ambient Sound (Optional)

4. **Publish / เผยแพร่**
   - Embed ในหน้า Listing
   - สร้าง Standalone Link สำหรับแชร์
   - รองรับ VR Headset

5. **Track Engagement / ติดตามการมีส่วนร่วม**
   - เวลาที่ใช้ในแต่ละห้อง
   - ห้องไหนดูนานที่สุด
   - จำนวนคนดูและ Interaction

---

### 6. Mortgage Calculator Flow / Flow เครื่องคำนวณสินเชื่อ

```
┌─────────────────┐
│  User Opens     │
│  Calculator     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Input          │
│  - Price        │
│  - Down Payment │
│  - Interest %   │
│  - Loan Term    │
│    (years)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  - Monthly Pmt  │
│  - Total Interest│
│  - Total Cost   │
│  - Amortization │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Display        │
│  Results        │
│  - Pie Chart    │
│  - Schedule Tbl │
│  - Comparison   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Save  │  │Connect   │
│Result│  │to Bank / │
│      │  │Mortgage  │
│      │  │Advisor   │
└──────┘  └──────────┘
```

**ขั้นตอนการทำงาน:**

1. **Input Parameters / กรอกข้อมูล**
   - ราคาทรัพย์สิน (Auto-fill จาก Listing)
   - เงินดาวน์ (% หรือจำนวนเงิน)
   - อัตราดอกเบี้ย (ค่าเริ่มต้นจากตลาด)
   - ระยะเวลากู้ (10/15/20/25/30 ปี)

2. **Calculate / คำนวณ**
   - ค่างวดรายเดือน (PMT Formula)
   - ดอกเบี้ยรวมตลอดอายุสัญญา
   - ยอดรวมที่ต้องจ่าย
   - ตาราง Amortization (เงินต้น vs ดอกเบี้ย)

3. **Display Results / แสดงผลลัพธ์**
   - Pie Chart (เงินต้น vs ดอกเบี้ย)
   - ตาราง Payment Schedule
   - เปรียบเทียบหลายสถานการณ์ (ดาวน์ 10% vs 20%)

4. **Actions / การดำเนินการ**
   - บันทึกผลคำนวณ
   - ติดต่อธนาคาร/ที่ปรึกษาสินเชื่อ
   - ขอ Pre-approval

---

## 📝 Notes / หมายเหตุ

### Error Handling / การจัดการข้อผิดพลาด

- ทุก Flow ต้องมี Error Handling ครบถ้วน
- Image Upload: Auto-retry + Resume สำหรับไฟล์ใหญ่
- Search: Fallback ไป Simple Search ถ้า Elasticsearch ล่ม
- Lead: Queue สำหรับแจ้งเตือนเมื่อ Notification Service ขัดข้อง

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- ใช้ Elasticsearch + Geo-spatial Index สำหรับ Property Search
- ใช้ CDN สำหรับรูปภาพ/วิดีโอ (Image Optimization: WebP, AVIF)
- ใช้ Cache สำหรับ Search Results ยอดนิยม
- Lazy Loading สำหรับ Image Gallery
- Server-Side Rendering (SSR) สำหรับ SEO
- Database Partitioning ตามพื้นที่

### Security Considerations / ข้อควรพิจารณาด้านความปลอดภัย

- ปฏิบัติตาม PDPA สำหรับข้อมูลผู้ใช้และ Lead
- ตรวจสอบ Listing ก่อนเผยแพร่ (ป้องกันข้อมูลหลอกลวง)
- Watermark รูปภาพทรัพย์สิน
- Rate Limiting สำหรับ Search API
- ป้องกัน Scraping (Bot Detection)
- Verify Agent License สม่ำเสมอ

### Integration Points / จุดเชื่อมต่อกับระบบอื่น

- Google Maps / HERE Maps สำหรับ Map & Location
- ระบบกรมที่ดินสำหรับตรวจสอบโฉนด
- ธนาคารสำหรับ Mortgage Pre-approval
- LINE OA / Facebook Messenger สำหรับ Chat
- Analytics (Google Analytics, Mixpanel) สำหรับ User Behavior

---

**Last Updated:** February 24, 2026
