# Survey / Feedback System Flow / Flow ระบบแบบสำรวจและ Feedback

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ Survey / Feedback ครอบคลุมกระบวนการสำคัญตั้งแต่การสร้างแบบสำรวจ การกระจายแบบสำรวจ การเก็บคำตอบ การวิเคราะห์ผล NPS, CSAT, Anonymous Response และ Multi-language Survey

> **หมายเหตุ:** ระบบรองรับ Question Types หลากหลาย (MCQ, Rating, Matrix, Open-ended) พร้อม Logic Branching สำหรับแบบสำรวจที่ซับซ้อน และปฏิบัติตามมาตรฐาน GDPR สำหรับการจัดการข้อมูลส่วนบุคคล

---

## 🔄 Core Flows / Flow หลัก

### 1. Survey Creation Flow / Flow การสร้างแบบสำรวจ

```
┌─────────────────┐
│  Create Survey  │
│  - Title        │
│  - Description  │
│  - Category     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add Questions  │
│  - MCQ          │
│  - Rating       │
│  - Matrix       │
│  - Open-ended   │
│  - NPS          │
│  - File Upload  │
│  - Ranking      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Configure      │
│  Logic /        │
│  Branching      │
│  - Skip Logic   │
│  - Display      │
│    Logic        │
│  - Piping       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Design &       │
│  Theme          │
│  - Brand Color  │
│  - Logo         │
│  - Custom CSS   │
│  - Background   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Settings       │
│  - Anonymous    │
│  - Time Limit   │
│  - One Response │
│    per User     │
│  - Required     │
│    Fields       │
│  - Start/End    │
│    Date         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Preview        │
│  Survey         │
│  (Desktop +     │
│   Mobile)       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Save  │  │Publi-│
│Draft │  │sh    │
└──────┘  └──┬───┘
             │
             ▼
┌─────────────────┐
│  Survey Active  │
│  + Generate     │
│  Share Link     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Survey / สร้างแบบสำรวจ**
   - ตั้งชื่อแบบสำรวจ, เขียนคำอธิบาย
   - เลือกหมวดหมู่ (Customer Feedback, Employee, Market Research, Event)
   - เลือกจาก Template สำเร็จรูป (ถ้ามี) หรือสร้างใหม่ตั้งแต่ต้น

2. **Add Questions / เพิ่มคำถาม**
   - **MCQ (Multiple Choice):** เลือกตอบ 1 ข้อ หรือหลายข้อ
   - **Rating Scale:** ให้คะแนน (1-5 ดาว, 1-10 คะแนน)
   - **Matrix:** ตารางคำถามหลายข้อ ตอบในรูปแบบเดียวกัน
   - **Open-ended:** คำถามปลายเปิด (ข้อความสั้น / ข้อความยาว)
   - **NPS:** Net Promoter Score (0-10)
   - **File Upload:** ให้ผู้ตอบอัปโหลดไฟล์
   - **Ranking:** เรียงลำดับตัวเลือก
   - กำหนดคำถามบังคับ (Required) หรือไม่บังคับ

3. **Configure Logic / Branching / ตั้งค่า Logic**
   - **Skip Logic:** ข้ามไปยังคำถามถัดไปตามเงื่อนไข (เช่น ถ้าเลือก "ไม่" → ข้ามไปข้อ 5)
   - **Display Logic:** แสดงคำถามเฉพาะเมื่อตรงเงื่อนไข
   - **Piping:** แทรกคำตอบก่อนหน้าลงในคำถามถัดไป
   - **Randomization:** สุ่มลำดับตัวเลือก (ลด Bias)

4. **Design & Theme / ออกแบบ**
   - เลือก Theme / สี Brand
   - อัปโหลด Logo
   - ปรับแต่ง CSS (สำหรับ Advanced Users)
   - Preview ทั้งบน Desktop และ Mobile

5. **Settings / ตั้งค่า**
   - Anonymous: เปิด/ปิดการเก็บข้อมูลผู้ตอบ
   - Time Limit: กำหนดเวลาตอบ (ถ้ามี)
   - One Response per User: จำกัด 1 คำตอบต่อคน (ใช้ Email/IP/Cookie)
   - Start/End Date: กำหนดช่วงเวลาเปิดรับคำตอบ

---

### 2. Distribution Flow / Flow การกระจายแบบสำรวจ

```
┌─────────────────┐
│  Survey         │
│  Published      │
└────────┬────────┘
         │
    ┌────┴──────┬──────────┬──────────┬──────────┐
    │           │          │          │          │
    ▼           ▼          ▼          ▼          ▼
┌───────┐ ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐
│Share  │ │Email   │ │Embed   │ │QR Code │ │Social  │
│Link   │ │Invite  │ │Widget  │ │        │ │Media   │
└───┬───┘ └───┬────┘ └───┬────┘ └───┬────┘ └───┬────┘
    │         │          │          │          │
    ▼         ▼          ▼          ▼          ▼
┌───────┐ ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐
│Copy   │ │Send to │ │<iframe>│ │Generate│ │Share   │
│URL    │ │Contact │ │or      │ │& Print │ │Post    │
│Short  │ │List    │ │Popup   │ │QR Code │ │with    │
│Link   │ │Persona-│ │In-app  │ │Poster  │ │Link    │
│       │ │lized   │ │Survey  │ │        │ │        │
└───┬───┘ └───┬────┘ └───┬────┘ └───┬────┘ └───┬────┘
    │         │          │          │          │
    └────┬────┘──────────┘──────────┘──────────┘
         │
         ▼
┌─────────────────┐
│  Schedule       │
│  Distribution   │
│  (Optional)     │
│  - Send Now     │
│  - Send Later   │
│  - Recurring    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Track          │
│  Distribution   │
│  - Sent Count   │
│  - Open Rate    │
│  - Response     │
│    Rate         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Share Link / แชร์ลิงก์**
   - สร้าง Unique URL สำหรับแบบสำรวจ
   - สร้าง Short Link สำหรับแชร์ง่าย
   - สร้าง Custom Slug (เช่น survey.com/feedback-2025)
   - รองรับ UTM Parameters สำหรับ Tracking

2. **Email Invite / เชิญทางอีเมล**
   - นำเข้า Contact List (CSV, Integration กับ CRM)
   - ส่ง Email Invite แบบ Personalized (ชื่อผู้รับ, Custom Message)
   - Scheduled Send (ส่งทันทีหรือตั้งเวลา)
   - Follow-up Reminder สำหรับผู้ที่ยังไม่ตอบ

3. **Embed Widget / ฝังบนเว็บไซต์**
   - สร้าง `<iframe>` Code สำหรับฝังบนเว็บ
   - Popup Survey (แสดงเป็น Modal)
   - In-app Survey (แสดงภายในแอป)
   - Slide-in Widget (แสดงมุมล่างของหน้าจอ)

4. **QR Code / คิวอาร์โค้ด**
   - สร้าง QR Code อัตโนมัติ
   - ดาวน์โหลดเป็นภาพ (PNG/SVG)
   - สร้าง Poster Template พร้อม QR Code
   - เหมาะสำหรับ Physical Events, หน้าร้าน

5. **Social Media / โซเชียลมีเดีย**
   - แชร์ไปยัง Facebook, Twitter, LINE, LinkedIn
   - สร้าง Preview Card (OG Image, Title, Description)
   - Track จำนวนคลิกจากแต่ละแพลตฟอร์ม

6. **Schedule / ตั้งเวลา**
   - ส่งทันที (Send Now)
   - ตั้งเวลาส่ง (Send Later)
   - ส่งซ้ำ (Recurring: รายวัน, รายสัปดาห์, รายเดือน)

---

### 3. Response Collection Flow / Flow การเก็บคำตอบ

```
┌─────────────────┐
│  Respondent     │
│  Opens Survey   │
│  (Link/Email/   │
│   QR/Embed)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Survey   │
│  Status         │
│  - Active?      │
│  - Within Date? │
│  - Quota Full?  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Open  │  │Closed│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Show "Survey Closed" Page
   │
   ▼
┌─────────────────┐
│  Check          │
│  Duplicate      │
│  (Email/IP/     │
│   Cookie)       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│New   │  │Already   │
│Resp. │  │Responded │
└──┬───┘  └────┬─────┘
   │           │
   │           └──► Show "Already Submitted"
   │
   ▼
┌─────────────────┐
│  Display        │
│  Welcome Page   │
│  - Instructions │
│  - Estimated    │
│    Time         │
│  - Privacy      │
│    Notice       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Fill Responses │
│  Page by Page   │
│  - Validate     │
│    Required     │
│  - Auto-save    │
│  - Progress Bar │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  All Responses  │
│  - Required     │
│    Fields       │
│  - Format       │
│  - Logic Rules  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Highlight Errors
   │
   ▼
┌─────────────────┐
│  Submit         │
│  Response       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Show Thank You │
│  Page           │
│  - Custom Msg   │
│  - Redirect URL │
│  - Social Share │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Store Response │
│  in Database    │
│  + Update       │
│  Analytics      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Open Survey / เปิดแบบสำรวจ**
   - ผู้ตอบเข้าผ่าน Link, Email, QR Code, หรือ Embed
   - ระบบตรวจสอบสถานะ: ยังเปิดอยู่หรือไม่, อยู่ในช่วงวันที่กำหนดหรือไม่, Quota เต็มหรือยัง
   - ตรวจสอบ Duplicate Response (Email, IP, Cookie, Browser Fingerprint)

2. **Welcome Page / หน้าต้อนรับ**
   - แสดงคำแนะนำการตอบ
   - แจ้งเวลาโดยประมาณ
   - แสดง Privacy Notice (GDPR/PDPA Compliance)
   - Consent Checkbox ก่อนเริ่มตอบ

3. **Fill Responses / กรอกคำตอบ**
   - แสดงคำถามทีละหน้า (Page by Page) หรือทั้งหมด (Single Page)
   - Auto-save คำตอบ (กรณีปิดหน้าต่างกลับมาตอบต่อได้)
   - แสดง Progress Bar บอกความคืบหน้า
   - Logic Branching ทำงานแบบ Real-time

4. **Validate / ตรวจสอบคำตอบ**
   - ตรวจ Required Fields ครบหรือไม่
   - ตรวจ Format (Email, Phone, Number Range)
   - ตรวจ Logic Rules (เช่น ถ้าตอบ A ต้องตอบ B ด้วย)
   - Highlight Error ถ้าไม่ผ่าน

5. **Submit & Thank You / ส่งและขอบคุณ**
   - บันทึก Response ลง Database
   - แสดงหน้า Thank You (ปรับแต่งข้อความได้)
   - Redirect ไปยัง URL อื่น (ถ้าตั้งค่าไว้)
   - ให้ Share Survey ต่อบน Social Media

---

### 4. Analytics / Reporting Flow / Flow การวิเคราะห์และรายงาน

```
┌─────────────────┐
│  Responses      │
│  Collected      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Real-time      │
│  Dashboard      │
│  - Total        │
│    Responses    │
│  - Response     │
│    Rate         │
│  - Completion   │
│    Rate         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Charts /       │
│  Visualization  │
│  - Bar Chart    │
│  - Pie Chart    │
│  - Word Cloud   │
│  - Heatmap      │
│  - Trend Line   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Cross-         │
│  tabulation     │
│  - Compare      │
│    Groups       │
│  - Filter by    │
│    Segment      │
│  - Pivot Table  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Sentiment      │
│  Analysis       │
│  (Open-ended)   │
│  - Positive     │
│  - Negative     │
│  - Neutral      │
│  - Key Themes   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Export Report  │
│  - PDF          │
│  - Excel/CSV    │
│  - PowerPoint   │
│  - API          │
│  - Google Sheets│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Share Report   │
│  - Public Link  │
│  - Embed        │
│  - Schedule     │
│    Auto-send    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Real-time Dashboard / แดชบอร์ดแบบ Real-time**
   - แสดงจำนวน Response ที่เข้ามาสด
   - Response Rate: จำนวนตอบ / จำนวนที่ส่ง
   - Completion Rate: จำนวนที่ตอบจบ / จำนวนที่เริ่มตอบ
   - Average Completion Time: เวลาเฉลี่ยในการตอบ
   - Drop-off Point: จุดที่คนออกจากแบบสำรวจมากที่สุด

2. **Charts / Visualization / แผนภูมิ**
   - **Bar Chart:** สำหรับ MCQ, Rating
   - **Pie Chart:** สำหรับสัดส่วน
   - **Word Cloud:** สำหรับ Open-ended (คำที่ใช้บ่อย)
   - **Heatmap:** สำหรับ Matrix Questions
   - **Trend Line:** สำหรับดูแนวโน้มตามเวลา
   - ปรับแต่งสี, Filter ได้ตามต้องการ

3. **Cross-tabulation / การวิเคราะห์ข้ามกลุ่ม**
   - เปรียบเทียบคำตอบระหว่างกลุ่ม (เช่น แยกตามเพศ, อายุ, สาขา)
   - Filter Response ตาม Segment
   - สร้าง Pivot Table
   - Statistical Significance Test (Chi-square, T-test)

4. **Sentiment Analysis / วิเคราะห์อารมณ์**
   - วิเคราะห์คำตอบ Open-ended ด้วย NLP
   - แบ่งเป็น Positive / Negative / Neutral
   - สกัด Key Themes (หัวข้อที่กล่าวถึงบ่อย)
   - Tag อัตโนมัติ (Auto-categorization)

5. **Export & Share / ส่งออกและแชร์**
   - Export เป็น PDF, Excel/CSV, PowerPoint
   - สร้าง Public Report Link (สำหรับแชร์ไม่ต้อง Login)
   - Embed Report บนเว็บไซต์
   - Schedule Auto-send Report ทุกสัปดาห์/เดือน
   - API สำหรับ Integration กับ BI Tools

---

### 5. NPS (Net Promoter Score) Flow / Flow คะแนน NPS

```
┌─────────────────┐
│  NPS Question   │
│  "How likely    │
│   are you to    │
│   recommend?"   │
│  Scale: 0 - 10  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Respondent     │
│  Selects Score  │
│  (0-10)         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Follow-up      │
│  Question       │
│  "Why did you   │
│   choose this   │
│   score?"       │
│  (Open-ended)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Classify       │
│  Respondent     │
└────────┬────────┘
         │
    ┌────┴──────┬──────────┐
    │           │          │
    ▼           ▼          ▼
┌───────┐ ┌────────┐ ┌────────┐
│Detrac-│ │Passive │ │Promo-  │
│tor    │ │(7-8)   │ │ter     │
│(0-6)  │ │        │ │(9-10)  │
└───┬───┘ └───┬────┘ └───┬────┘
    │         │          │
    └────┬────┘──────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  NPS Score      │
│  = %Promoters   │
│  - %Detractors  │
│  Range: -100    │
│    to +100      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Segment        │
│  Analysis       │
│  - By Product   │
│  - By Region    │
│  - By Time      │
│  - By Channel   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Trigger        │
│  Actions        │
│  - Detractor    │
│    Alert        │
│  - Follow-up    │
│    for Low      │
│    Scores       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  NPS Trend      │
│  Dashboard      │
│  (Track Over    │
│   Time)         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **NPS Question / คำถาม NPS**
   - แสดงคำถามมาตรฐาน: "คุณมีแนวโน้มที่จะแนะนำ [Brand] ให้เพื่อน/คนรู้จักมากน้อยเพียงใด?"
   - ให้คะแนน 0-10
   - Follow-up: "อะไรเป็นเหตุผลหลักที่ให้คะแนนนี้?" (Open-ended)

2. **Classify / จำแนกกลุ่ม**
   - **Detractors (0-6):** ผู้ไม่พึงพอใจ อาจบอกต่อเชิงลบ
   - **Passives (7-8):** พึงพอใจแต่ไม่กระตือรือร้น อาจเปลี่ยนไปใช้คู่แข่ง
   - **Promoters (9-10):** ผู้สนับสนุน จะแนะนำบอกต่อ

3. **Calculate NPS / คำนวณ NPS**
   - สูตร: NPS = %Promoters - %Detractors
   - ช่วง: -100 ถึง +100
   - NPS > 0 = ดี, NPS > 50 = ดีเยี่ยม, NPS > 70 = ระดับโลก
   - Benchmark เทียบกับค่าเฉลี่ยอุตสาหกรรม

4. **Segment Analysis / วิเคราะห์แยกกลุ่ม**
   - แยก NPS ตามผลิตภัณฑ์, ภูมิภาค, ช่องทาง
   - เปรียบเทียบ NPS ตาม Time Period (เดือนต่อเดือน, ไตรมาสต่อไตรมาส)
   - หา Correlation ระหว่าง NPS กับ Revenue/Retention

5. **Trigger Actions / กระตุ้นการดำเนินการ**
   - Detractor Alert: แจ้ง Customer Success Team ทันทีเมื่อมีคะแนนต่ำ
   - Auto Follow-up: ส่งอีเมลติดตามลูกค้าที่ให้คะแนนต่ำ
   - Close the Loop: ติดต่อ Detractor เพื่อแก้ปัญหา
   - Track Recovery: วัดผลว่า Detractor กลับมาเป็น Promoter หรือไม่

---

### 6. CSAT (Customer Satisfaction) Flow / Flow คะแนนความพึงพอใจ

```
┌─────────────────┐
│  CSAT Question  │
│  "How satisfied │
│   are you with  │
│   [experience]?"│
│  Scale: 1-5     │
│  (or Emoji)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Respondent     │
│  Rates          │
│  ⭐⭐⭐⭐⭐      │
│  (1=Very        │
│   Unsatisfied   │
│   5=Very        │
│   Satisfied)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Optional       │
│  Follow-up      │
│  "What can we   │
│   improve?"     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  CSAT Score     │
│  = (Satisfied + │
│   Very Satisfied│
│   ) / Total     │
│   x 100%        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Classify       │
│  Score          │
└────────┬────────┘
         │
    ┌────┴──────┬──────────┐
    │           │          │
    ▼           ▼          ▼
┌───────┐ ┌────────┐ ┌────────┐
│Low    │ │Medium  │ │High    │
│(1-2)  │ │(3)     │ │(4-5)   │
└───┬───┘ └───┬────┘ └───┬────┘
    │         │          │
    ▼         │          │
┌───────────┐ │          │
│Trigger    │ │          │
│Follow-up  │ │          │
│Alert to   │ │          │
│Support    │ │          │
│Team       │ │          │
└───┬───────┘ │          │
    │         │          │
    └────┬────┘──────────┘
         │
         ▼
┌─────────────────┐
│  CSAT           │
│  Dashboard      │
│  - Score Trend  │
│  - By Touch-    │
│    point        │
│  - By Agent     │
│  - By Product   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Improvement    │
│  Action Items   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **CSAT Question / คำถาม CSAT**
   - คำถามมาตรฐาน: "คุณพึงพอใจกับ [ประสบการณ์/บริการ] นี้มากน้อยเพียงใด?"
   - ใช้ Scale 1-5 (ดาว, Emoji, หรือตัวเลข)
   - แสดงหลังจาก Touchpoint สำคัญ (หลังซื้อสินค้า, หลังติดต่อ Support, หลังใช้ Feature)

2. **Follow-up / คำถามติดตาม**
   - สำหรับ Low Score (1-2): "อะไรที่ทำให้คุณไม่พึงพอใจ?"
   - สำหรับ High Score (4-5): "อะไรที่ทำให้คุณประทับใจ?"
   - Open-ended เพื่อให้ได้ Insight เชิงลึก

3. **Calculate CSAT / คำนวณ CSAT**
   - สูตร: CSAT = (จำนวนที่ตอบ 4-5) / (จำนวนตอบทั้งหมด) x 100%
   - เป้าหมาย: CSAT > 80% ถือว่าดี
   - Benchmark เทียบกับค่าเฉลี่ยอุตสาหกรรม

4. **Trigger Alert / แจ้งเตือนอัตโนมัติ**
   - Low Score (1-2) → แจ้ง Support Team ทันที
   - สร้าง Ticket อัตโนมัติสำหรับ Follow-up
   - Escalation Rule: ถ้าไม่ติดต่อกลับภายใน X ชั่วโมง → Escalate

5. **Dashboard & Action / แดชบอร์ดและแผนปรับปรุง**
   - ดู CSAT Trend ตามเวลา
   - แยก CSAT ตาม Touchpoint (Checkout, Support, Onboarding)
   - แยก CSAT ตาม Agent/Team
   - สร้าง Action Items จาก Insight ที่ได้

---

### 7. Anonymous Response Flow / Flow การตอบแบบไม่ระบุตัวตน

```
┌─────────────────┐
│  Survey Creator │
│  Enables        │
│  Anonymous Mode │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Anonymous      │
│  Link           │
│  (No Tracking   │
│   Params)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Respondent     │
│  Opens Link     │
│  - No Login     │
│    Required     │
│  - No Cookies   │
│    Stored       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Display        │
│  Privacy        │
│  Assurance      │
│  Banner         │
│  "Your response │
│   is 100%       │
│   anonymous"    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Fill Survey    │
│  - No PII       │
│    Collected    │
│  - No IP        │
│    Logging      │
│  - No Email     │
│    Required     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Submit         │
│  Response       │
│  (Anonymized    │
│   Record)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Store with     │
│  Random ID      │
│  Only           │
│  (No User Link) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Creator Sees   │
│  Aggregated     │
│  Results Only   │
│  (No Individual │
│   Tracking)     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Enable Anonymous Mode / เปิดโหมดไม่ระบุตัวตน**
   - ผู้สร้างแบบสำรวจเลือกเปิด Anonymous Mode
   - ระบบปิดการเก็บ PII (Personally Identifiable Information) ทั้งหมด
   - ไม่เก็บ IP Address, Email, Cookie, Browser Fingerprint

2. **Generate Anonymous Link / สร้างลิงก์แบบไม่ระบุตัวตน**
   - สร้าง Link ที่ไม่มี Tracking Parameters
   - ไม่ต้อง Login เพื่อตอบ
   - ไม่ Set Cookie ใดๆ

3. **Privacy Assurance / การรับรองความเป็นส่วนตัว**
   - แสดง Banner ชัดเจนว่า "คำตอบของคุณเป็นความลับ 100%"
   - อธิบายว่าไม่มีการเก็บข้อมูลระบุตัวตน
   - เพิ่มความมั่นใจให้ผู้ตอบ (ได้คำตอบที่ตรงใจมากขึ้น)

4. **Store Anonymized / บันทึกแบบไม่ระบุตัวตน**
   - บันทึก Response ด้วย Random UUID เท่านั้น
   - ไม่ผูกกับ User Account ใดๆ
   - ไม่สามารถ Trace Back ไปยังผู้ตอบได้
   - ข้อจำกัด: ไม่สามารถส่ง Reminder หรือ Follow-up ได้

5. **Aggregated Results / ผลรวม**
   - ผู้สร้างเห็นเฉพาะผลรวม (Aggregate) ไม่เห็นรายบุคคล
   - ป้องกัน Identification จาก Small Sample (ถ้าตอบน้อยกว่า X คน → ไม่แสดงผลเพื่อความปลอดภัย)

---

### 8. Multi-language Survey Flow / Flow แบบสำรวจหลายภาษา

```
┌─────────────────┐
│  Create Base    │
│  Survey         │
│  (Primary       │
│   Language)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add            │
│  Languages      │
│  - Thai         │
│  - English      │
│  - Japanese     │
│  - Chinese      │
│  - etc.         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Translate      │
│  Content        │
└────────┬────────┘
         │
    ┌────┴──────┬──────────┐
    │           │          │
    ▼           ▼          ▼
┌───────┐ ┌────────┐ ┌────────┐
│Manual │ │Auto    │ │Import  │
│Trans- │ │Trans-  │ │Trans-  │
│lation │ │late    │ │lation  │
│       │ │(AI/API)│ │(File)  │
└───┬───┘ └───┬────┘ └───┬────┘
    │         │          │
    └────┬────┘──────────┘
         │
         ▼
┌─────────────────┐
│  Review         │
│  Translations   │
│  (Side-by-side  │
│   Editor)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Publish        │
│  Multi-lang     │
│  Survey         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Respondent     │
│  Opens Survey   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Language        │
│  Selector       │
│  - Auto-detect  │
│    (Browser     │
│     Lang)       │
│  - Manual       │
│    Select       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Display Survey │
│  in Selected    │
│  Language       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Submit         │
│  Response       │
│  (with Language │
│   Metadata)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Merge Results  │
│  Across         │
│  Languages      │
│  (Unified       │
│   Analysis)     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Base Survey / สร้างแบบสำรวจภาษาหลัก**
   - สร้างแบบสำรวจในภาษาหลัก (Primary Language)
   - ตั้งค่าคำถาม, Logic, Design ทั้งหมดในภาษาหลัก
   - เป็น Master Template สำหรับแปลเป็นภาษาอื่น

2. **Add Languages / เพิ่มภาษา**
   - เลือกภาษาที่ต้องการเพิ่ม
   - ระบบสร้าง Translation Template อัตโนมัติ
   - รองรับภาษาหลัก + ภาษาเพิ่มเติมไม่จำกัด

3. **Translate Content / แปลเนื้อหา**
   - **Manual Translation:** แปลเองทีละ Field
   - **Auto Translate:** ใช้ AI/API (Google Translate, DeepL) แปลอัตโนมัติ
   - **Import Translation:** นำเข้าไฟล์แปล (CSV, XLIFF, PO)
   - ตรวจสอบคำแปลด้วย Side-by-side Editor (เห็นภาษาต้นฉบับ-ภาษาแปลคู่กัน)

4. **Language Selector / เลือกภาษา**
   - **Auto-detect:** ตรวจจับภาษา Browser ของผู้ตอบ → แสดงภาษานั้นอัตโนมัติ
   - **Manual Select:** แสดง Language Dropdown ให้ผู้ตอบเลือกเอง
   - สามารถเปลี่ยนภาษาระหว่างตอบได้
   - URL Parameter สำหรับบังคับภาษา (เช่น ?lang=th)

5. **Merge Results / รวมผลข้ามภาษา**
   - คำตอบจากทุกภาษารวมอยู่ใน Dataset เดียว
   - บันทึก Language Metadata ของแต่ละ Response
   - วิเคราะห์แยก/รวมตามภาษาได้
   - Open-ended Responses: แปลกลับเป็นภาษาหลักสำหรับ Unified Analysis

---

## 📝 Notes / หมายเหตุเพิ่มเติม

### Question Types / ประเภทคำถาม

- **MCQ (Multiple Choice Question):** เลือกตอบ 1 ข้อ (Single Select) หรือหลายข้อ (Multi Select)
- **Rating Scale:** ให้คะแนน 1-5, 1-7, 1-10 (ดาว, Emoji, ตัวเลข, Slider)
- **Matrix/Grid:** ตารางคำถามหลายข้อ ตอบในแกนเดียวกัน (เช่น Satisfaction x ด้านต่างๆ)
- **Open-ended:** ข้อความสั้น (Short Text) หรือข้อความยาว (Long Text)
- **NPS:** Net Promoter Score (0-10) พร้อมคำถาม Follow-up
- **Ranking:** เรียงลำดับตัวเลือกจากมากไปน้อย (Drag & Drop)
- **File Upload:** อัปโหลดรูป, เอกสาร (จำกัดขนาดไฟล์ได้)
- **Date/Time Picker:** เลือกวันที่/เวลา
- **Dropdown:** เลือกจากรายการยาว (ประหยัดพื้นที่)
- **Constant Sum:** แจกคะแนน/สัดส่วนรวมเท่ากับ 100

### Logic Branching / การแตกแขนงคำถาม

- **Skip Logic:** ข้ามคำถาม/หน้าตามเงื่อนไข
- **Display Logic:** แสดง/ซ่อนคำถามตามเงื่อนไข
- **Piping:** แทรกคำตอบก่อนหน้าลงในคำถามถัดไป (เช่น "คุณบอกว่าชอบ [คำตอบข้อก่อน], ช่วยอธิบายเพิ่มเติม...")
- **Randomization:** สุ่มลำดับตัวเลือก/คำถาม (ลด Order Bias)
- **Quota Logic:** ปิดแบบสำรวจเมื่อได้ตัวอย่างครบตาม Quota (เช่น เพศชาย 50 คน)

### Responsive Design / การออกแบบ Responsive

- รองรับทุกอุปกรณ์ (Desktop, Tablet, Mobile)
- Mobile-first Design (คำถามแสดงผลได้ดีบนมือถือ)
- Touch-friendly UI (ปุ่มใหญ่พอสำหรับนิ้วสัมผัส)
- Offline Mode: ตอบได้แม้ไม่มีอินเทอร์เน็ต (Sync เมื่อออนไลน์)

### Integration / การเชื่อมต่อ

- **CRM:** Salesforce, HubSpot สำหรับ Import Contact, Link Response กับ Customer Record
- **Email Marketing:** Mailchimp, SendGrid สำหรับ Distribution
- **Slack/Teams:** แจ้งเตือนเมื่อมี Response ใหม่
- **Zapier/Make:** Automation Workflow (เช่น New Response → Create Task)
- **Google Analytics:** Track Survey Page Views, Conversion
- **Webhook:** ส่ง Response Data ไปยัง External System แบบ Real-time
- **API:** RESTful API สำหรับ Custom Integration

### GDPR / PDPA Compliance / การปฏิบัติตามกฎหมายคุ้มครองข้อมูล

- **Consent:** แสดง Consent Form ก่อนเก็บข้อมูล
- **Right to Access:** ผู้ตอบขอดูข้อมูลของตนเองได้
- **Right to Delete:** ผู้ตอบขอลบข้อมูลของตนเองได้
- **Data Retention:** กำหนดระยะเวลาเก็บข้อมูล (Auto-delete เมื่อหมดอายุ)
- **Data Export:** Export ข้อมูลส่วนบุคคลในรูปแบบมาตรฐาน (JSON/CSV)
- **Anonymization:** เปิดโหมด Anonymous เพื่อไม่เก็บ PII
- **Data Processing Agreement (DPA):** มี DPA สำหรับลูกค้าองค์กร
- **Server Location:** ระบุตำแหน่ง Server ที่เก็บข้อมูล (EU, US, Asia)
