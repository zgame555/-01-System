# News Aggregation System Flow / Flow ระบบรวมข่าว

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบรวมข่าว ครอบคลุมกระบวนการตั้งแต่การลงทะเบียนแหล่งข่าว การ Crawl ข้อมูล การจัดหมวดหมู่ จนถึงการตรวจสอบข้อเท็จจริง (Fact-check)

---

## 🔄 Core Flows / Flow หลัก

### 1. Source Registration Flow / Flow การลงทะเบียนแหล่งข่าว

```
┌─────────────────┐
│  Add News       │
│  Source          │
│  (URL/RSS)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Source          │
│  (Active/       │
│   Accessible)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assess         │
│  Credibility    │
│  Score          │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Trusted│ │Untrusted│
│(≥7/10)│ │(<7/10)  │
└──┬───┘  └──┬──────┘
   │         │
   │         └──► Flag & Manual
   │              Review
   ▼
┌─────────────────┐
│  Configure      │
│  Crawl Settings │
│  (Frequency/    │
│   Selectors)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Source          │
│  Activated      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Add News Source / เพิ่มแหล่งข่าว**
   - ระบุ URL หลัก (เช่น bbc.com, thairath.co.th)
   - ระบุ RSS Feed URL (ถ้ามี)
   - ระบุ API Endpoint (ถ้ามี)
   - เลือกภาษา (ไทย, อังกฤษ)

2. **Validate Source / ตรวจสอบแหล่งข่าว**
   - ตรวจสอบ URL เข้าถึงได้
   - ตรวจสอบ RSS Valid
   - ตรวจสอบ Robots.txt (อนุญาต Crawl)
   - ตรวจสอบ Update Frequency

3. **Assess Credibility / ประเมินความน่าเชื่อถือ**
   - Domain Age & Reputation
   - WHOIS Information
   - Third-party Rating (NewsGuard, MBFC)
   - เป็น Official Media หรือไม่

4. **Configure Crawl Settings / ตั้งค่า Crawl**
   - Crawl Frequency (ทุก 15 นาที / 1 ชม. / 4 ชม.)
   - CSS Selectors สำหรับ Scraping
   - Content Fields (Title, Body, Author, Date, Image)
   - Rate Limiting (เคารพ Server)

5. **Source Activated / เปิดใช้งาน**
   - เริ่ม Crawl ตามตารางเวลา
   - Monitor Health (Response Time, Error Rate)
   - แจ้งเตือนถ้า Source Down

---

### 2. Crawling / RSS Ingestion Flow / Flow การ Crawl และรับข่าว

```
┌─────────────────┐
│  Scheduler      │
│  Triggers       │
│  Crawl Job      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Fetch RSS /    │
│  HTML Page      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│RSS   │  │HTML  │
│Parse │  │Scrape│
└──┬───┘  └──┬───┘
   │         │
   └────┬────┘
        │
        ▼
┌─────────────────┐
│  Extract        │
│  Article Data   │
│  (Title/Body/   │
│   Author/Date)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Deduplication  │
│  Check          │
│  (URL/Title     │
│   Similarity)   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│New   │  │Dup   │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Skip / Merge
   ▼
┌─────────────────┐
│  Store in       │
│  Raw Article DB │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Scheduler Triggers / Scheduler สั่ง Crawl**
   - Cron Job ทำงานตามตารางเวลา
   - เลือก Sources ที่ถึงเวลา
   - จัดลำดับ Priority (Breaking News ก่อน)

2. **Fetch Content / ดึงเนื้อหา**
   - RSS: Parse XML Feed (ง่ายและเร็ว)
   - HTML Scraping: ดึงจากเว็บไซต์โดยตรง
   - API: ดึงจาก News API (ถ้ามี)
   - Headless Browser (สำหรับ SPA)

3. **Extract Article Data / แยกข้อมูลบทความ**
   - Title: หัวข้อข่าว
   - Body: เนื้อหาข่าว (Clean HTML → Text)
   - Author: ผู้เขียน
   - Published Date: วันที่เผยแพร่
   - Image: รูปภาพหลัก
   - URL: ลิงก์ต้นฉบับ

4. **Deduplication / ตรวจจับข่าวซ้ำ**
   - URL Matching (เหมือนเดิม = ซ้ำ)
   - Title Similarity (> 80% = อาจซ้ำ)
   - Content Fingerprint (SimHash/MinHash)
   - Same Story, Different Source ► Group Together

5. **Store in Database / จัดเก็บ**
   - บันทึก Raw Article Data
   - บันทึก Source Metadata
   - Queue สำหรับ Processing ขั้นต่อไป

---

### 3. Content Processing Flow / Flow การประมวลผลเนื้อหา

```
┌─────────────────┐
│  Raw Article    │
│  Received       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Clean &        │
│  Normalize      │
│  Text           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  NLP Processing │
│  (NER/Keyword/  │
│   Sentiment)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Summary        │
│  (Extractive/   │
│   Abstractive)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Extract        │
│  Featured Image │
│  & Process      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Language        │
│  Detection &    │
│  Translation    │
│  (if needed)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Store          │
│  Processed      │
│  Article        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Raw Article / บทความดิบ**
   - รับจาก Crawl Pipeline
   - ดึงจาก Queue
   - เริ่มกระบวนการ Processing

2. **Clean & Normalize / ทำความสะอาดข้อความ**
   - ลบ HTML Tags ที่ไม่ต้องการ
   - ลบ Ads, Navigation, Footer
   - Normalize Unicode
   - Fix Encoding Issues (UTF-8)

3. **NLP Processing / ประมวลผลภาษา**
   - Named Entity Recognition (NER): คน, สถานที่, องค์กร
   - Keyword Extraction (TF-IDF, RAKE)
   - Sentiment Analysis (Positive/Neutral/Negative)
   - Topic Modeling (LDA)

4. **Generate Summary / สร้างสรุป**
   - Extractive: เลือกประโยคสำคัญจากเนื้อหา
   - Abstractive: สร้างข้อความสรุปใหม่ (GPT/BART)
   - สรุป 2-3 ประโยค + Headline

5. **Extract Image / แยกรูปภาพ**
   - ดึง Featured Image / OG Image
   - Resize & Compress
   - Generate Thumbnail
   - Alt Text Generation (AI)

6. **Language Processing / ประมวลผลภาษา**
   - ตรวจจับภาษาอัตโนมัติ
   - แปลข่าวต่างประเทศเป็นไทย (ถ้าต้องการ)
   - ตัดคำไทย (Word Segmentation)

---

### 4. Categorization Flow / Flow การจัดหมวดหมู่

```
┌─────────────────┐
│  Processed      │
│  Article        │
│  Received       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  ML Classifier  │
│  (Multi-label)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign         │
│  Categories     │
│  (Politics/     │
│   Business/     │
│   Sports/Tech)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign Tags    │
│  (Auto-tag from │
│   NER & Keywords│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Link Related   │
│  Articles       │
│  (Same Story)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign         │
│  Priority       │
│  (Breaking/     │
│   Normal)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Index for      │
│  Search &       │
│  Feed           │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Processed Article / บทความที่ประมวลผลแล้ว**
   - รับจาก Processing Pipeline
   - มี NER, Keywords, Sentiment พร้อมแล้ว

2. **ML Classifier / จำแนกด้วย ML**
   - Multi-label Classification
   - Categories: การเมือง, เศรษฐกิจ, กีฬา, เทคโนโลยี, บันเทิง, สุขภาพ
   - Confidence Score (ใช้ Threshold ≥ 0.7)
   - Fall back to Rule-based (ถ้า Low Confidence)

3. **Assign Categories / กำหนดหมวดหมู่**
   - Primary Category (หลัก)
   - Secondary Categories (รอง)
   - Sub-categories (เช่น กีฬา > ฟุตบอล)

4. **Assign Tags / กำหนด Tags**
   - Auto-tag จาก NER (เช่น "ไทย", "สหรัฐ")
   - Keyword-based Tags
   - Trending Tags
   - People Tags (บุคคลที่เกี่ยวข้อง)

5. **Link Related Articles / เชื่อมบทความที่เกี่ยวข้อง**
   - Same Story Grouping (Cluster ข่าวเดียวกัน)
   - Content Similarity (Cosine Similarity)
   - Timeline View (ลำดับเหตุการณ์)

6. **Assign Priority / กำหนดลำดับความสำคัญ**
   - Breaking News: แจ้งเตือนทันที
   - Trending: กำลังเป็นที่สนใจ
   - Normal: ข่าวทั่วไป

---

### 5. Personalized Feed Flow / Flow ฟีดข่าวส่วนบุคคล

```
┌─────────────────┐
│  User Opens     │
│  Feed           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Load User      │
│  Profile        │
│  (Interests/    │
│   History)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Recommendation │
│  Engine         │
│  (Content +     │
│   Collaborative)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Mix Feed       │
│  (Personal +    │
│   Trending +    │
│   Breaking)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply Diversity│
│  Filter         │
│  (Avoid Filter  │
│   Bubble)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Render Feed    │
│  (Infinite      │
│   Scroll)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Track          │
│  Engagement     │
│  (Click/Read/   │
│   Share/Time)   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Open Feed / เปิดฟีดข่าว**
   - โหลดหน้า Feed
   - ตรวจสอบ User Login Status
   - Guest: แสดง Default Feed

2. **Load User Profile / โหลด Profile ผู้ใช้**
   - ดึง Interests (หมวดที่สนใจ)
   - ดึง Reading History (อ่านอะไรบ่อย)
   - ดึง Blocked Sources (แหล่งที่ไม่สนใจ)
   - ดึง Followed Topics/Tags

3. **Recommendation Engine / เครื่องมือแนะนำ**
   - Content-based: แนะนำข่าวคล้ายที่เคยอ่าน
   - Collaborative: แนะนำจากผู้ใช้ที่คล้ายกัน
   - Trending: ข่าวที่กำลังเป็นที่สนใจ
   - Editorial Pick: ข่าวที่ Editor เลือก

4. **Mix Feed / ผสมฟีด**
   - 40% Personalized (ตามความสนใจ)
   - 25% Trending (กำลังฮิต)
   - 20% Breaking/Important (ข่าวสำคัญ)
   - 15% Discovery (ข่าวหมวดใหม่ เพื่อขยายมุมมอง)

5. **Diversity Filter / กรองความหลากหลาย**
   - ป้องกัน Filter Bubble (ไม่เอาแต่มุมเดียว)
   - ผสมข่าวจากหลาย Source
   - ผสมข่าวหลาย Category
   - แสดง "Different Perspective" (ถ้ามี)

6. **Render & Track / แสดงผลและติดตาม**
   - Infinite Scroll (โหลดเพิ่มเมื่อ Scroll)
   - Track: Click, Read Time, Share, Save
   - Feedback: Not Interested, Hide Source

---

### 6. Push Alert Flow / Flow การแจ้งเตือนข่าวด่วน

```
┌─────────────────┐
│  Breaking News  │
│  Detected       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Classify       │
│  Alert Level    │
│  (Breaking/     │
│   Developing/   │
│   Update)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Determine      │
│  Target         │
│  Audience       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Compose        │
│  Alert Message  │
│  (Title +       │
│   1-line Summary│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Push      │
│  Notification   │
│  (FCM / APNS)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Track Open     │
│  Rate &         │
│  Engagement     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Breaking News Detected / ตรวจพบข่าวด่วน**
   - หลายแหล่งรายงานพร้อมกัน (Spike Detection)
   - Source ที่เชื่อถือได้ Tag เป็น Breaking
   - Editor Manual Trigger

2. **Classify Alert Level / จำแนกระดับ**
   - Breaking: ข่าวด่วน (เกิดขึ้นเมื่อกี้)
   - Developing: ข่าวที่กำลังดำเนินอยู่
   - Update: อัปเดตข่าวเก่า

3. **Target Audience / กำหนดกลุ่มเป้าหมาย**
   - All Users: ข่าวสำคัญระดับประเทศ
   - Category Subscribers: ข่าวเฉพาะหมวด
   - Location-based: ข่าวท้องถิ่น
   - Followed Topics: ข่าวตามหัวข้อที่ติดตาม

4. **Compose Alert / เขียนข้อความแจ้งเตือน**
   - Title: สั้นกระชับ (< 50 ตัวอักษร)
   - Summary: 1 ประโยค
   - Image (ถ้ามี)
   - Deep Link ไปยังบทความ

5. **Send Push / ส่ง Push Notification**
   - FCM (Firebase Cloud Messaging) สำหรับ Android
   - APNS (Apple Push Notification) สำหรับ iOS
   - Web Push สำหรับ Desktop
   - Throttle: ไม่เกิน X ครั้ง/วัน

6. **Track Engagement / ติดตามผล**
   - Delivery Rate
   - Open Rate
   - Click-through Rate
   - Unsubscribe Rate

---

### 7. Trending Analysis Flow / Flow การวิเคราะห์ Trending

```
┌─────────────────┐
│  Collect Real-  │
│  time Signals   │
│  (Views/Shares/ │
│   Comments)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Trending Score │
│  (Velocity +    │
│   Volume)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Identify       │
│  Trending       │
│  Topics         │
│  (Clustering)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Rank           │
│  Trending       │
│  List           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Display        │
│  Trending       │
│  Section        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auto-refresh   │
│  (every 15 min) │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Collect Signals / รวบรวมสัญญาณ**
   - Page Views (ยอดอ่าน)
   - Social Shares (Facebook, Twitter, LINE)
   - Comments (จำนวนความคิดเห็น)
   - Search Volume (คำค้นหาที่เพิ่มขึ้น)

2. **Calculate Trending Score / คำนวณคะแนน Trending**
   - Velocity: อัตราการเพิ่มขึ้น (ข่าวเร็ว = คะแนนสูง)
   - Volume: จำนวนรวม
   - Recency: ข่าวใหม่กว่าได้คะแนนมากกว่า
   - Score = (Velocity × 0.4) + (Volume × 0.3) + (Recency × 0.3)

3. **Identify Trending Topics / ระบุ Topic ที่ Trending**
   - Cluster ข่าวที่เกี่ยวข้องกัน
   - ตั้งชื่อ Topic อัตโนมัติ (จาก NER/Keywords)
   - Group Source Coverage

4. **Rank Trending / จัดอันดับ**
   - Top 10/20 Trending Topics
   - Category-specific Trending
   - Regional Trending

5. **Display / แสดงผล**
   - Trending Section บน Homepage
   - Trending Bar/Sidebar
   - Trending Widget

6. **Auto-refresh / อัปเดตอัตโนมัติ**
   - อัปเดตทุก 15 นาที
   - Real-time สำหรับ Breaking Events
   - Decay Function (ข่าวเก่าลดอันดับ)

---

### 8. Fact-check Flow / Flow การตรวจสอบข้อเท็จจริง

```
┌─────────────────┐
│  Article        │
│  Flagged for    │
│  Fact-check     │
│  (Auto/User/    │
│   Editor)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  AI Pre-screen  │
│  (Claim         │
│   Detection)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign to      │
│  Fact-checker   │
│  (Human)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Research &     │
│  Verify Claims  │
│  (Sources/      │
│   Data/Expert)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign Rating  │
│  (True/Mostly   │
│   True/False/   │
│   Misleading)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Publish        │
│  Fact-check     │
│  Report         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Label Article  │
│  & Notify       │
│  Readers        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Article Flagged / บทความถูก Flag**
   - AI Detection: ตรวจจับอัตโนมัติ (Clickbait, Misinformation Pattern)
   - User Report: ผู้ใช้รายงาน
   - Editor Flag: บรรณาธิการ Flag

2. **AI Pre-screen / AI คัดกรองเบื้องต้น**
   - Claim Detection: ตรวจจับข้อกล่าวอ้าง
   - Cross-reference: เปรียบเทียบกับข่าวจากแหล่งอื่น
   - Historical Check: เคยมี Fact-check แล้วหรือยัง

3. **Assign Fact-checker / มอบหมาย Fact-checker**
   - เลือก Fact-checker ตามความเชี่ยวชาญ
   - กำหนด Deadline
   - Priority Queue

4. **Research & Verify / ค้นคว้าและตรวจสอบ**
   - ค้นหา Primary Source (เอกสารราชการ, งานวิจัย)
   - สัมภาษณ์ผู้เชี่ยวชาญ
   - ตรวจสอบ Data/Statistics
   - Image/Video Verification (Reverse Image Search)

5. **Assign Rating / ให้คะแนน**
   - True: จริง (ตรงกับข้อเท็จจริง)
   - Mostly True: ส่วนใหญ่จริง
   - Half True: จริงบางส่วน
   - Mostly False: ส่วนใหญ่ไม่จริง
   - False: ไม่จริง
   - Misleading: ทำให้เข้าใจผิด
   - Satire: เสียดสี/ล้อเลียน

6. **Publish Report / เผยแพร่รายงาน**
   - เขียน Fact-check Article
   - แนบหลักฐาน/อ้างอิง
   - เผยแพร่บนแพลตฟอร์ม

7. **Label & Notify / ติดป้ายและแจ้งเตือน**
   - ติดป้าย Fact-check Rating บนข่าวต้นฉบับ
   - แจ้ง Reader ที่เคยอ่าน/แชร์
   - แจ้ง Source/Author
   - แจ้ง Social Media Platforms

---

## 📝 Notes / หมายเหตุ

### Legal & Ethical / กฎหมายและจริยธรรม

- ปฏิบัติตาม พ.ร.บ. คอมพิวเตอร์ พ.ศ. 2560
- ปฏิบัติตาม Copyright Law (Fair Use / Excerpt Only)
- PDPA สำหรับข้อมูลผู้ใช้
- IFCN (International Fact-Checking Network) Standards
- เคารพ Robots.txt และ Terms of Service

### Content Quality / คุณภาพเนื้อหา

- Source Credibility Scoring (อัปเดตรายเดือน)
- Duplicate Detection ป้องกันข่าวซ้ำ
- Automated Fact-checking (AI-assisted)
- Editorial Guidelines สำหรับ Curated Content

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- Distributed Crawling (ไม่ Overload Source)
- Elasticsearch สำหรับ Full-text Search
- Redis สำหรับ Trending Cache
- ML Model Inference: GPU Server / Edge

### Security Considerations / ข้อควรพิจารณาด้านความปลอดภัย

- Rate Limiting สำหรับ Crawling
- DDoS Protection
- API Authentication สำหรับ Partners
- Content Integrity (ป้องกันการแก้ไข)

---

**Last Updated:** February 24, 2026
