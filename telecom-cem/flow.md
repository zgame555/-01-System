# Telecom CEM System Flow / Flow ระบบจัดการประสบการณ์ลูกค้าโทรคมนาคม

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบจัดการประสบการณ์ลูกค้าโทรคมนาคม (Customer Experience Management - CEM) ครอบคลุมกระบวนการสำคัญต่างๆ ตั้งแต่การเปิดบริการ, การตรวจสอบ SLA, การติดตาม Customer Journey, การตรวจจับปัญหา, การแจ้งเตือนเชิงรุก, Self-Service Portal และการรับ Feedback

---

## 🔄 Core Flows / Flow หลัก

### 1. Service Activation Flow / Flow การเปิดบริการ

```
┌─────────────────┐
│  Order Received  │
│  (New/Change/    │
│   Upgrade)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate Order  │
│  & Check         │
│  Feasibility     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Feasible│ │Not       │
│      │  │Feasible  │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Notify Customer & Alternatives
   │
   ▼
┌─────────────────┐
│  Service         │
│  Provisioning    │
│  (Network/IT)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Testing &       │
│  Verification    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Activate        │
│  Service         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Customer        │
│  Confirmation    │
│  & Onboarding    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Start QoE       │
│  Monitoring      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Order Received / รับคำสั่งซื้อ**
   - รับ Order จาก CRM / Sales
   - ประเภท: New service, Change plan, Upgrade speed
   - บันทึก Customer requirements

2. **Validate & Feasibility / ตรวจสอบ**
   - ตรวจสอบ Technical feasibility (Coverage, Port availability)
   - ตรวจสอบ Credit check (Postpaid)
   - ตรวจสอบ Address validation

3. **Service Provisioning / จัดเตรียมบริการ**
   - Configure network elements
   - Allocate resources (IP, Bandwidth)
   - Install CPE (Customer Premises Equipment) ถ้าจำเป็น

4. **Testing / ทดสอบ**
   - End-to-end connectivity test
   - Speed test
   - Service quality verification

5. **Activate / เปิดบริการ**
   - เปิดบริการใน Billing system
   - เริ่ม SLA timer
   - บันทึก Activation timestamp

6. **Customer Confirmation / ยืนยันกับลูกค้า**
   - ส่ง Welcome SMS/Email
   - โทรยืนยันความพึงพอใจ (First call)
   - ให้ข้อมูล Self-service

7. **Start QoE Monitoring / เริ่มตรวจสอบ QoE**
   - เริ่ม Proactive monitoring
   - ตั้ง QoE baselines
   - เริ่ม NPS tracking

---

### 2. SLA Monitoring Flow / Flow การตรวจสอบ SLA

```
┌─────────────────┐
│  Define SLA      │
│  Parameters      │
│  (Uptime/Speed/  │
│   Latency)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Continuous      │
│  Measurement     │
│  (Real-time)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Compare         │
│  Actual vs       │
│  SLA Target      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Within│  │Breach    │
│SLA   │  │Detected  │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Trigger Incident & Credit
   │
   ▼
┌─────────────────┐
│  Generate SLA    │
│  Report          │
│  (Monthly)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Customer SLA    │
│  Dashboard       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Define SLA / กำหนด SLA**
   - Uptime: ≥ 99.9%
   - Speed: ≥ 80% ของ Subscribed speed
   - Latency: ≤ 50ms (within country)
   - MTTR: ≤ 4 ชั่วโมง (Mean Time to Repair)

2. **Continuous Measurement / วัดผลต่อเนื่อง**
   - Active monitoring (Synthetic probes)
   - Passive monitoring (Real traffic)
   - Speed tests อัตโนมัติ
   - Latency / Jitter / Packet loss

3. **Compare / เปรียบเทียบ**
   - เปรียบเทียบค่าจริงกับ SLA targets
   - คำนวณ Availability percentage
   - คำนวณ Downtime duration

4. **Breach Handling / จัดการ Breach**
   - สร้าง Incident ticket อัตโนมัติ
   - คำนวณ SLA credit
   - แจ้งเตือน Service manager
   - บันทึกใน SLA breach log

5. **Generate Report / สร้างรายงาน**
   - Monthly SLA compliance report
   - Trending analysis
   - Improvement recommendations

6. **Customer Dashboard / Dashboard ลูกค้า**
   - แสดง Real-time SLA status
   - แสดง Historical performance
   - Self-service SLA reports

---

### 3. Customer Journey Mapping Flow / Flow การติดตาม Customer Journey

```
┌─────────────────┐
│  Track           │
│  Touchpoints     │
│  (Web/App/Call/  │
│   Store/Social)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Collect         │
│  Interaction     │
│  Data            │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Build           │
│  Customer        │
│  Timeline        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Identify        │
│  Pain Points     │
│  & Moments of    │
│  Truth           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate       │
│  Experience      │
│  Scores          │
│  (CES/CSAT/NPS)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Predict Churn   │
│  Risk            │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Trigger         │
│  Retention       │
│  Actions         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Track Touchpoints / ติดตาม Touchpoints**
   - Website visits, App usage
   - Call center interactions
   - Store visits
   - Social media mentions
   - Email / Chat interactions

2. **Collect Data / เก็บข้อมูล**
   - Click streams, Page views
   - Call recordings, Chat logs
   - Purchase history
   - Complaint history

3. **Build Timeline / สร้าง Timeline**
   - จัดเรียง Interactions ตามเวลา
   - แสดง Customer journey map
   - ระบุ Channel switching

4. **Identify Pain Points / ระบุจุดเจ็บปวด**
   - Repeated contacts (Contact for same issue)
   - Long wait times
   - Unresolved complaints
   - Service disruptions

5. **Calculate Scores / คำนวณคะแนน**
   - CES (Customer Effort Score)
   - CSAT (Customer Satisfaction Score)
   - NPS (Net Promoter Score)
   - Customer Health Score

6. **Predict Churn / พยากรณ์การเลิกใช้**
   - ML model ทำนาย Churn probability
   - ระบุ Risk factors
   - จัดกลุ่ม High/Medium/Low risk

7. **Retention Actions / ดำเนินการรักษาลูกค้า**
   - Personalized offers สำหรับ High-risk
   - Proactive call จาก Retention team
   - Special discount / Upgrade offer

---

### 4. Issue Detection Flow / Flow การตรวจจับปัญหา

```
┌─────────────────┐
│  Monitor QoE     │
│  Metrics         │
│  (Speed/Latency/ │
│   Drops)         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Anomaly         │
│  Detection       │
│  (ML-based)      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Normal│  │Anomaly   │
│      │  │Detected  │
└──┬───┘  └──┬───────┘
   │         │
   │         ▼
   │   ┌─────────────┐
   │   │ Classify     │
   │   │ Issue Type   │
   │   └──────┬──────┘
   │          │
   │          ▼
   │   ┌─────────────┐
   │   │ Assess       │
   │   │ Impact       │
   │   │ (Users/Area) │
   │   └──────┬──────┘
   │          │
   │          ▼
   │   ┌─────────────┐
   │   │ Auto-create  │
   │   │ Incident &   │
   │   │ Notify       │
   │   └─────────────┘
   │
   └──► Continue Monitoring
```

**ขั้นตอนการทำงาน:**

1. **Monitor QoE / เฝ้าดู QoE**
   - Download/Upload speed
   - Latency, Jitter
   - Call drop rate
   - Video buffering rate
   - App performance

2. **Anomaly Detection / ตรวจจับ Anomaly**
   - ML model เทียบกับ Baseline
   - Statistical deviation detection
   - Pattern recognition

3. **Classify Issue / จำแนกปัญหา**
   - Network issue (Outage, Congestion)
   - Device issue (CPE malfunction)
   - Service issue (Billing error, Provisioning)
   - Content issue (DNS, CDN)

4. **Assess Impact / ประเมินผลกระทบ**
   - จำนวนลูกค้าที่ได้รับผลกระทบ
   - พื้นที่ที่ได้รับผลกระทบ
   - ระดับความรุนแรง (P1/P2/P3)

5. **Create Incident / สร้าง Incident**
   - สร้าง Ticket อัตโนมัติ
   - มอบหมายทีมแก้ไข
   - แจ้ง Affected customers (Proactive)

---

### 5. Proactive Alert Flow / Flow การแจ้งเตือนเชิงรุก

```
┌─────────────────┐
│  Detect          │
│  Potential       │
│  Issue           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Determine       │
│  Affected        │
│  Customers       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Craft           │
│  Personalized    │
│  Message         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Alert      │
│  (SMS/Push/      │
│   Email/App)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Provide         │
│  Self-service    │
│  Options         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Track           │
│  Resolution &    │
│  Send Update     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Post-incident   │
│  Follow-up       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Detect Issue / ตรวจจับปัญหา**
   - Network outage detected
   - Planned maintenance upcoming
   - Billing anomaly
   - Usage threshold approaching

2. **Determine Affected / ระบุลูกค้าที่ได้รับผลกระทบ**
   - ค้นหาจาก Network topology
   - ค้นหาจาก Service area
   - กรองตาม Service type

3. **Craft Message / สร้างข้อความ**
   - ข้อความภาษาไทย/อังกฤษ
   - ระบุปัญหาชัดเจน
   - ระบุเวลาคาดว่าจะแก้ไขได้ (ETA)
   - ให้ทางเลือก (Self-service)

4. **Send Alert / ส่งการแจ้งเตือน**
   - SMS สำหรับทุกคน
   - Push notification (App users)
   - Email สำหรับ Enterprise
   - In-app banner

5. **Self-service Options / ทางเลือก Self-service**
   - ตรวจสอบสถานะปัญหา
   - Troubleshooting guides
   - Chat with AI bot
   - Book callback

6. **Track & Update / ติดตามและอัปเดต**
   - อัปเดตสถานะเป็นระยะ
   - แจ้งเมื่อแก้ไขเสร็จ
   - ขอโทษและให้ Credit (ถ้าเหมาะสม)

7. **Post-incident Follow-up / ติดตามหลังเหตุการณ์**
   - ส่ง Survey ถามความพึงพอใจ
   - โทรติดตาม VIP customers
   - บันทึก Lessons learned

---

### 6. Self-Service Portal Flow / Flow พอร์ทัลบริการตนเอง

```
┌─────────────────┐
│  Customer Login  │
│  (App/Web)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  View Account    │
│  Dashboard       │
│  (Usage/Balance/ │
│   Bills)         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Self-service    │
│  Actions         │
│  ┌─────────────┐ │
│  │• Pay bill   │ │
│  │• Change plan│ │
│  │• Add-on     │ │
│  │• Report     │ │
│  │  issue      │ │
│  │• Usage alert│ │
│  └─────────────┘ │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  AI Chatbot      │
│  Assistance      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Resolved│ │Escalate │
│      │  │to Agent  │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Live Chat / Call
   │
   ▼
┌─────────────────┐
│  Collect         │
│  Feedback        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Login / เข้าสู่ระบบ**
   - Login ด้วย Phone number + OTP
   - Biometric login (Fingerprint/Face)
   - SSO สำหรับ Enterprise

2. **View Dashboard / ดู Dashboard**
   - ยอดใช้งาน Data/Voice/SMS
   - ยอดค้างชำระ
   - ประวัติ Bills
   - แพ็กเกจปัจจุบัน

3. **Self-service Actions / ดำเนินการด้วยตนเอง**
   - ชำระค่าบริการ (Multiple payment methods)
   - เปลี่ยนแพ็กเกจ (Instant activation)
   - ซื้อ Add-on packages
   - แจ้งปัญหา / ส่ง Ticket
   - ตั้ง Usage alerts

4. **AI Chatbot / ผู้ช่วย AI**
   - ตอบคำถามทั่วไป
   - Troubleshoot ปัญหาเบื้องต้น
   - แนะนำ Plan ที่เหมาะสม
   - ช่วย Navigate ในระบบ

5. **Escalate / ส่งต่อ**
   - ส่งต่อให้ Live agent (Chat/Call)
   - โอนข้อมูล Context ให้ Agent
   - จอง Callback slot

6. **Feedback / รับ Feedback**
   - Rating หลังจบ Interaction
   - NPS survey
   - Feature request

---

### 7. Customer Feedback Flow / Flow การรับ Feedback

```
┌─────────────────┐
│  Trigger         │
│  Survey          │
│  (Post-call/     │
│   Post-visit/    │
│   Periodic)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Survey     │
│  (SMS/Email/     │
│   In-App/IVR)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Collect         │
│  Response        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Analyze         │
│  Sentiment &     │
│  Score           │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Positive│ │Negative │
│      │  │/ Detractor│
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Trigger Recovery Action
   │
   ▼
┌─────────────────┐
│  Aggregate &     │
│  Report          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Close Loop      │
│  (Thank/Follow)  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Trigger Survey / เริ่มส่ง Survey**
   - หลังจบสาย Call center
   - หลังมาใช้บริการที่ Shop
   - Periodic (รายเดือน/ไตรมาส)
   - หลังแก้ไขปัญหาเสร็จ

2. **Send Survey / ส่ง Survey**
   - SMS link survey
   - Email survey
   - In-App popup
   - IVR post-call survey

3. **Collect Response / เก็บคำตอบ**
   - NPS (0-10 scale)
   - CSAT (1-5 star)
   - Free-text comment
   - Specific area ratings

4. **Analyze / วิเคราะห์**
   - Sentiment analysis (Positive/Negative/Neutral)
   - Text analysis สำหรับ Comments
   - คำนวณ NPS score
   - แยกตาม Touchpoint / Region

5. **Recovery Action / ดำเนินการกู้คืน**
   - Detractor (NPS 0-6): Contact ภายใน 24 ชม.
   - Passive (NPS 7-8): Send thank you + offer
   - Promoter (NPS 9-10): Request referral

6. **Report / รายงาน**
   - สร้าง NPS dashboard
   - สร้าง Trend report
   - แยกตาม Region / Service / Channel

7. **Close Loop / ปิด Loop**
   - ขอบคุณลูกค้าที่ตอบ Survey
   - แจ้งว่าได้ดำเนินการตาม Feedback
   - ติดตามผล Improvement

---

## 📝 Notes / หมายเหตุ

### CEM Strategy / กลยุทธ์ CEM
- ใช้ Customer-centric approach ทุกขั้นตอน
- Proactive > Reactive: แจ้งเตือนก่อนลูกค้าติดต่อ
- Personalization: ปรับบริการตาม Customer segment
- Omnichannel: ประสบการณ์เดียวกันทุกช่องทาง

### Key Metrics / ตัวชี้วัดสำคัญ
- NPS (Net Promoter Score): เป้าหมาย > 40
- CSAT: เป้าหมาย > 4.0/5.0
- FCR (First Call Resolution): เป้าหมาย > 80%
- CES (Customer Effort Score): เป้าหมาย < 3.0

### Technology / เทคโนโลยี
- AI/ML สำหรับ Churn prediction
- NLP สำหรับ Sentiment analysis
- Real-time streaming สำหรับ QoE monitoring
- Recommendation engine สำหรับ Personalization

### Best Practices / แนวทางปฏิบัติที่ดี
- Closed-loop feedback: ทุก Complaint ต้องมี Resolution
- Journey-based approach: มอง End-to-end ไม่ใช่แค่ Touchpoint
- Employee engagement: พนักงานที่พอใจ → ลูกค้าที่พอใจ
- Data-driven decisions: ใช้ข้อมูลในการตัดสินใจทุกครั้ง
