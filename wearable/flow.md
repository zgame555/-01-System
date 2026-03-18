# Wearable / Health Tracker System Flow / Flow ระบบอุปกรณ์สวมใส่ติดตามสุขภาพ

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบอุปกรณ์สวมใส่ติดตามสุขภาพ ครอบคลุมกระบวนการจับคู่อุปกรณ์ การซิงค์ข้อมูล การวัดอัตราหัวใจ/ก้าวเดิน/การนอน ข้อมูลเชิงลึกสุขภาพ การแจ้งเตือน การตั้งเป้าหมาย ความท้าทายทางสังคม และการส่งออกข้อมูล

---

## 1. Device Pairing Flow / Flow การจับคู่อุปกรณ์

```
┌─────────────────────────┐
│  Open App & Scan          │
│  เปิดแอปและสแกนอุปกรณ์   │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Discover via Bluetooth  │
│  ค้นหาผ่าน Bluetooth     │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Select & Pair            │
│  เลือกและจับคู่          │
└────────────┬────────────┘
             │
        ┌────┴────┐
        │         │
        ▼         ▼
┌───────────┐ ┌───────────┐
│  Success  │ │  Fail     │
│  สำเร็จ   │ │  ล้มเหลว   │
└─────┬─────┘ └─────┬─────┘
      │             │
      │             └──► Retry / Reset Device
      ▼
┌─────────────────────────┐
│  Setup User Profile       │
│  ตั้งค่าโปรไฟล์ผู้ใช้    │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Initial Sync & Calibrate│
│  ซิงค์และปรับเทียบ       │
└─────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Open App & Scan / เปิดแอปและสแกน**
   - ดาวน์โหลดและเปิด Companion App (iOS/Android)
   - เปิด Bluetooth บนโทรศัพท์
   - สแกน QR Code บนอุปกรณ์ หรือค้นหาอัตโนมัติ
   - อุปกรณ์ต้องอยู่ใน Pairing Mode (กดปุ่มค้าง 3 วินาที)

2. **Pair & Authenticate / จับคู่และยืนยัน**
   - BLE Pairing ด้วย Secure Connection (LESC)
   - ยืนยันรหัส PIN ที่แสดงบนอุปกรณ์ (ถ้ามีจอ)
   - ผูก Device กับ User Account
   - อนุญาต Permissions: Notification, Location, Health

3. **Setup User Profile / ตั้งค่าโปรไฟล์**
   - กรอกข้อมูล: อายุ, เพศ, ส่วนสูง, น้ำหนัก
   - เลือกข้อมือที่สวม (ซ้าย/ขวา) สำหรับ Calibration
   - กำหนดเป้าหมายเริ่มต้น: ก้าว, แคลอรี, ชั่วโมงนอน
   - เลือก Watch Face / ตั้งค่าหน้าจอ

4. **Initial Sync / ซิงค์ครั้งแรก**
   - ซิงค์เวลา, Timezone, ภาษา จาก Phone
   - อัปเดต Firmware ล่าสุด (ถ้ามี)
   - Calibrate Sensor: ใส่อุปกรณ์เดิน 100 ก้าวเพื่อ Calibrate Step Count
   - เริ่มเก็บข้อมูล

---

## 2. Data Sync Flow / Flow การซิงค์ข้อมูล

```
┌─────────────────────────┐
│  Wearable Collects Data  │
│  อุปกรณ์เก็บข้อมูล       │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Buffer on Device         │
│  เก็บใน Buffer อุปกรณ์   │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  BLE Sync to Phone        │
│  ซิงค์ผ่าน BLE ไป Phone  │
└────────────┬────────────┘
             │
        ┌────┴────┐
        │         │
        ▼         ▼
┌───────────┐ ┌───────────┐
│ Connected │ │ No Connect│
│ เชื่อมต่อได้│ │ ไม่ได้     │
└─────┬─────┘ └─────┬─────┘
      │             │
      │             └──► Queue until connected
      ▼
┌─────────────────────────┐
│  Phone → Cloud Sync      │
│  ส่งจาก Phone ไป Cloud   │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Process & Store          │
│  ประมวลผลและจัดเก็บ      │
└─────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Wearable Data Collection / อุปกรณ์เก็บข้อมูล**
   - เก็บ Raw Sensor Data ต่อเนื่อง: Accelerometer, Gyroscope, PPG (Heart Rate)
   - ประมวลผลเบื้องต้นบน Device: Step Count, Heart Rate BPM, SpO2
   - เก็บลง Flash Memory (Buffer 7-14 วัน)
   - ข้อมูลถูก Timestamp ด้วย RTC (Real-time Clock)

2. **BLE Sync to Phone / ซิงค์ไป Phone**
   - ซิงค์อัตโนมัติเมื่อ BLE เชื่อมต่อ (Background Sync)
   - ซิงค์เมื่อเปิด App (Foreground Sync)
   - ใช้ GATT Protocol ส่ง Compressed Data Chunks
   - ถ้าไม่ได้เชื่อมต่อนาน → Queue ไว้ซิงค์ทีเดียว

3. **Phone to Cloud / ส่งไป Cloud**
   - Phone ส่งข้อมูลไป Cloud ผ่าน HTTPS (WiFi/Cellular)
   - ใช้ Delta Sync: ส่งเฉพาะข้อมูลที่เปลี่ยนแปลง
   - Retry Logic สำหรับ Network Failure
   - End-to-End Encryption (TLS + Application-level)

4. **Cloud Processing / ประมวลผลบน Cloud**
   - บันทึก Raw Data ลง Time-Series DB
   - คำนวณ Aggregated Metrics: Daily Steps, Avg HR, Sleep Score
   - รัน ML Models: Sleep Stage Detection, Stress Level, VO2 Max Estimate
   - ส่งผลลัพธ์กลับไป Phone App

---

## 3. Heart Rate / Steps / Sleep Tracking Flow / Flow การวัดอัตราหัวใจ ก้าวเดิน การนอน

```
┌─────────────────────────┐
│  Continuous Sensing       │
│  เซ็นเซอร์วัดต่อเนื่อง   │
└────────────┬────────────┘
             │
    ┌────────┼────────┐
    │        │        │
    ▼        ▼        ▼
┌──────┐ ┌──────┐ ┌──────┐
│  HR  │ │Steps │ │Sleep │
│หัวใจ  │ │ก้าวเดิน│ │การนอน │
└──┬───┘ └──┬───┘ └──┬───┘
   │        │        │
   ▼        ▼        ▼
┌─────────────────────────┐
│  Algorithm Processing    │
│  ประมวลผลด้วยอัลกอริทึม │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Display on Watch/App    │
│  แสดงผลบนนาฬิกา/แอป    │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Store & Trend Analysis  │
│  จัดเก็บและวิเคราะห์แนวโน้ม│
└─────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Heart Rate Monitoring / วัดอัตราหัวใจ**
   - PPG (Photoplethysmography) Sensor วัดการไหลเวียนเลือดที่ข้อมือ
   - วัดต่อเนื่องทุก 1-10 นาที (ปรับตาม Battery Mode)
   - วัดทันทีเมื่อ Workout / Stress Detection
   - คำนวณ: Resting HR, Max HR, HR Zones, HRV (Heart Rate Variability)

2. **Step Counting / นับก้าวเดิน**
   - Accelerometer + Gyroscope ตรวจจับการเคลื่อนไหว
   - Algorithm แยก Walking vs Non-walking Motion (ลดการนับผิด)
   - คำนวณ: Steps, Distance (ตาม Stride Length), Calories Burned
   - แยกประเภทกิจกรรม: เดิน, วิ่ง, ขึ้นบันได, ปั่นจักรยาน

3. **Sleep Tracking / ติดตามการนอน**
   - ตรวจจับการนอนอัตโนมัติจาก Movement + HR Pattern
   - แบ่ง Sleep Stages: Awake, Light, Deep, REM
   - คำนวณ: Total Sleep Time, Sleep Quality Score, Efficiency
   - ตรวจจับ Snoring / SpO2 Drop (Sleep Apnea Indicator)

4. **Trend Analysis / วิเคราะห์แนวโน้ม**
   - กราฟ HR รายวัน/สัปดาห์/เดือน
   - Step Count Trend เทียบกับเป้าหมาย
   - Sleep Pattern Analysis: เวลาเข้านอน/ตื่น, ระยะเวลา
   - Correlation: ออกกำลังกายมากขึ้น → นอนหลับดีขึ้น?

---

## 4. Health Insights Flow / Flow ข้อมูลเชิงลึกสุขภาพ

```
┌─────────────────────────┐
│  Collect Multi-metric     │
│  รวมข้อมูลหลายตัวชี้วัด  │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  ML Analysis              │
│  วิเคราะห์ด้วย ML        │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Generate Insights        │
│  สร้างข้อมูลเชิงลึก     │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Personalized Tips        │
│  คำแนะนำเฉพาะบุคคล      │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Weekly Health Report     │
│  รายงานสุขภาพรายสัปดาห์  │
└─────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Collect Multi-metric / รวมข้อมูลหลายตัวชี้วัด**
   - HR, HRV, Steps, Sleep, SpO2, Stress, Activity Minutes
   - ข้อมูลจาก User Input: อาหาร, น้ำ, อารมณ์, Menstrual Cycle
   - ข้อมูลสภาพแวดล้อม: อุณหภูมิ, UV Index (ถ้ามี Sensor)
   - รวมข้อมูลอย่างน้อย 7 วันก่อนสร้าง Insight

2. **ML Analysis / วิเคราะห์ด้วย ML**
   - Body Battery / Energy Score: คำนวณจาก HRV + Sleep + Activity
   - Stress Level: คำนวณจาก HRV Pattern
   - VO2 Max Estimate: จาก HR + Running Speed
   - Readiness Score: ความพร้อมออกกำลังกายวันนี้

3. **Personalized Tips / คำแนะนำเฉพาะบุคคล**
   - "คุณนอนน้อยกว่าปกติ 1.5 ชม. ลองเข้านอนก่อน 22:00 คืนนี้"
   - "HRV คุณสูงขึ้น 15% สัปดาห์นี้ — สุขภาพกำลังดีขึ้น"
   - "คุณยังขาดอีก 2,000 ก้าวจะถึงเป้าวันนี้ ลองเดินหลังอาหารเย็น"
   - คำแนะนำปรับตามพฤติกรรมและเป้าหมายของแต่ละคน

4. **Weekly Report / รายงานรายสัปดาห์**
   - สรุป: ก้าวเฉลี่ย, HR เฉลี่ย, ชม.นอนเฉลี่ย, Active Minutes
   - เปรียบเทียบกับสัปดาห์ก่อน (↑↓)
   - Highlight: วันที่ดีที่สุด, สถิติใหม่
   - แนวโน้ม 4 สัปดาห์ย้อนหลัง

---

## 5. Alert Flow / Flow การแจ้งเตือน

```
┌─────────────────────────┐
│  Continuous Monitoring    │
│  เฝ้าระวังต่อเนื่อง      │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Threshold Detection      │
│  ตรวจจับค่าเกินเกณฑ์     │
└────────────┬────────────┘
             │
        ┌────┴────┐
        │         │
        ▼         ▼
┌───────────┐ ┌───────────┐
│  Normal   │ │ Abnormal  │
│  ปกติ     │ │  ผิดปกติ   │
└───────────┘ └─────┬─────┘
                    │
                    ▼
┌─────────────────────────┐
│  Vibrate & Display Alert │
│  สั่นและแสดงการแจ้งเตือน │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Push to Phone App        │
│  ส่ง Notification ไป Phone│
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Emergency SOS (Optional)│
│  ส่ง SOS ฉุกเฉิน        │
└─────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Continuous Monitoring / เฝ้าระวังต่อเนื่อง**
   - วัด HR ต่อเนื่องระหว่างวัน
   - วัด SpO2 ระหว่างนอน
   - ตรวจจับ Irregular Heart Rhythm (AFib Detection)
   - ตรวจจับ Fall Detection จาก Accelerometer

2. **Threshold Detection / ตรวจจับค่าเกินเกณฑ์**
   - High HR Alert: HR > 120 BPM ขณะพัก > 10 นาที
   - Low HR Alert: HR < 40 BPM ขณะตื่น
   - Low SpO2 Alert: SpO2 < 90%
   - Irregular Rhythm: Pattern ไม่สม่ำเสมอ (Possible AFib)
   - Fall Detection: แรงกระแทกสูง + ไม่มีการเคลื่อนไหว 60 วินาที

3. **Alert Delivery / ส่งการแจ้งเตือน**
   - สั่นที่อุปกรณ์ + แสดงข้อความบนหน้าจอ
   - ส่ง Push Notification ไป Phone App
   - บันทึก Alert Event พร้อม Raw Data สำหรับหมอดู
   - ถ้า Fall Detected + ไม่ Dismiss ใน 30 วินาที → SOS

4. **Emergency SOS / ส่ง SOS ฉุกเฉิน**
   - ส่ง SMS + Location ไปยัง Emergency Contacts
   - โทรหา Emergency Contact อัตโนมัติ (ถ้าตั้งค่าไว้)
   - แชร์ Real-time Location เป็นเวลา 1 ชั่วโมง
   - บันทึก HR + SpO2 + Location สำหรับหน่วยกู้ชีพ

---

## 6. Goal Setting Flow / Flow การตั้งเป้าหมาย

```
┌─────────────────────────┐
│  Choose Goal Type         │
│  เลือกประเภทเป้าหมาย    │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Set Target Value         │
│  กำหนดค่าเป้าหมาย       │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Track Progress           │
│  ติดตามความคืบหน้า       │
└────────────┬────────────┘
             │
        ┌────┴────┐
        │         │
        ▼         ▼
┌───────────┐ ┌───────────┐
│ Achieved  │ │ Not Yet   │
│ สำเร็จ    │ │ ยังไม่ถึง   │
└─────┬─────┘ └─────┬─────┘
      │             │
      │             └──► Motivational Nudge / กระตุ้น
      ▼
┌─────────────────────────┐
│  Celebrate & Badge        │
│  ฉลองและรับเหรียญ       │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Adaptive Goal Adjustment│
│  ปรับเป้าหมายอัตโนมัติ   │
└─────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Choose Goal Type / เลือกประเภทเป้าหมาย**
   - Daily Steps: 8,000 / 10,000 / Custom
   - Active Minutes: 30 / 60 / 150 (WHO Recommendation) นาที/สัปดาห์
   - Sleep: 7-9 ชั่วโมง/คืน
   - Water Intake: 2-3 ลิตร/วัน
   - Weight: ลด/เพิ่ม/คงที่

2. **Track Progress / ติดตามความคืบหน้า**
   - แสดง Progress Ring บนหน้าจอ Watch (เช่น Apple Activity Rings)
   - แสดง % ของเป้าหมายแต่ละประเภท
   - Milestone Notification: "คุณเดินครบ 5,000 ก้าวแล้ว — เหลืออีกครึ่งทาง!"
   - แสดง Streak (จำนวนวันติดต่อกันที่ทำได้ตามเป้า)

3. **Motivational Nudge / กระตุ้น**
   - แจ้งเตือนตอนบ่าย: "คุณยังเดินได้ 40% ของเป้า — ลองเดินตอนเย็น"
   - Inactivity Alert: สั่นเตือนถ้านั่งนิ่ง > 1 ชั่วโมง
   - เปรียบเทียบกับวันเดียวกันสัปดาห์ที่แล้ว
   - ส่ง Motivational Quote / Fun Fact

4. **Celebrate & Adjust / ฉลองและปรับเป้า**
   - Animation บนนาฬิกา + Haptic Feedback เมื่อถึงเป้า
   - รับ Badge/Achievement: "10 วัน Streak!", "100,000 ก้าวในสัปดาห์"
   - ระบบแนะนำปรับเป้าขึ้นถ้าทำได้ต่อเนื่อง 2 สัปดาห์
   - ปรับลงถ้าทำได้ < 50% ต่อเนื่อง (ไม่ให้ท้อ)

---

## 7. Social Challenge Flow / Flow ความท้าทายทางสังคม

```
┌─────────────────────────┐
│  Create/Join Challenge   │
│  สร้างหรือเข้าร่วม      │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Invite Friends           │
│  เชิญเพื่อน             │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Challenge Period Start  │
│  เริ่มช่วงแข่งขัน        │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Real-time Leaderboard   │
│  กระดานคะแนน Real-time  │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Challenge Ends           │
│  จบการแข่งขัน            │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Results & Rewards        │
│  ผลลัพธ์และรางวัล        │
└─────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create/Join Challenge / สร้างหรือเข้าร่วม**
   - ประเภท: Weekend Warrior (ก้าวรวมเสาร์-อาทิตย์), Weekly Step Race, Sleep Challenge
   - กำหนดระยะเวลา: 1 วัน, 1 สัปดาห์, 1 เดือน
   - กำหนดเป้าหมาย: ก้าวสูงสุด, Active Minutes สูงสุด
   - เข้าร่วม Challenge สาธารณะ หรือสร้าง Private Challenge

2. **Invite & Compete / เชิญเพื่อนและแข่งขัน**
   - เชิญผ่าน: ลิงก์, QR Code, In-app Contact
   - แสดง Leaderboard: อันดับ, ก้าวสะสม, % ของเป้า
   - ส่ง Taunt/Cheer ให้เพื่อน (Emoji/Sticker)
   - แจ้งเตือนเมื่อถูกแซง: "น้องมิว แซงคุณแล้ว! เดินอีก 500 ก้าว"

3. **Results & Rewards / ผลลัพธ์และรางวัล**
   - สรุปอันดับเมื่อ Challenge จบ
   - รับ Trophy/Badge เฉพาะ Challenge
   - แชร์ผลลัพธ์ไป Social Media
   - สะสม Points/XP สำหรับ Leveling System

---

## 8. Data Export Flow / Flow การส่งออกข้อมูล

```
┌─────────────────────────┐
│  Select Data Range        │
│  เลือกช่วงข้อมูล         │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Choose Data Types        │
│  เลือกประเภทข้อมูล      │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Choose Export Format     │
│  เลือกรูปแบบไฟล์         │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Generate & Download      │
│  สร้างและดาวน์โหลด       │
└────────────┬────────────┘
             │
        ┌────┴────┐
        │         │
        ▼         ▼
┌───────────┐ ┌───────────┐
│ Download  │ │  Share     │
│ ดาวน์โหลด │ │  แชร์      │
└───────────┘ └─────┬─────┘
                    │
                    ▼
┌─────────────────────────┐
│  Third-party Integration │
│  เชื่อมกับแอปอื่น        │
└─────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Select Data / เลือกข้อมูล**
   - เลือกช่วงเวลา: 7 วัน, 30 วัน, 90 วัน, 1 ปี, ทั้งหมด
   - เลือกประเภท: Heart Rate, Steps, Sleep, Workouts, SpO2
   - เลือก Granularity: รายนาที, รายชั่วโมง, รายวัน
   - Preview ข้อมูลก่อน Export

2. **Choose Format / เลือกรูปแบบ**
   - CSV: สำหรับ Excel / Google Sheets
   - JSON: สำหรับ Developer / API Integration
   - PDF: สำหรับแพทย์ / พิมพ์ (พร้อมกราฟ)
   - TCX/GPX: สำหรับ Workout (Route + HR)
   - FHIR: สำหรับ Electronic Health Record

3. **Generate & Deliver / สร้างและส่งมอบ**
   - ประมวลผล Export (อาจใช้เวลา 1-5 นาทีสำหรับ Large Dataset)
   - ดาวน์โหลดไป Phone หรือส่ง Email
   - สร้าง Shareable Link (หมดอายุ 7 วัน)
   - ไฟล์ถูกเข้ารหัส (Password-protected ถ้าเลือก)

4. **Third-party Integration / เชื่อมกับแอปอื่น**
   - Apple Health / Google Health Connect: ซิงค์อัตโนมัติ
   - Strava / Nike Run Club: ส่ง Workout Data
   - MyFitnessPal: ส่ง Calories Burned
   - HealthKit/FHIR: แชร์กับแพทย์/โรงพยาบาล

---

## 📝 Notes / หมายเหตุ

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ
- ใช้ BLE 5.0+ สำหรับ Throughput ที่ดีขึ้นและ Power Consumption ต่ำ
- On-device ML (TinyML) สำหรับ Activity Recognition ลด Cloud Dependency
- Adaptive Sampling Rate: วัด HR ถี่ขึ้นเมื่อ Workout, ห่างขึ้นเมื่อพัก
- Compress Data ก่อนซิงค์ (ลด BLE Transfer Time 60-70%)

### Security / ความปลอดภัย
- เข้ารหัส Health Data ทั้ง At-rest (AES-256) และ In-transit (TLS 1.3)
- BLE Pairing ด้วย Secure Connection (LESC) ป้องกัน Eavesdropping
- Biometric Lock สำหรับ App ที่แสดง Health Data
- ปฏิบัติตาม HIPAA (US) / PDPA (ไทย) สำหรับข้อมูลสุขภาพ

### Battery Optimization / การประหยัดแบตเตอรี่
- Adaptive HR Sampling: ทุก 1 นาทีขณะ Workout, ทุก 10 นาทีขณะพัก
- ปิด Always-on Display ตอนกลางคืนอัตโนมัติ
- Low Power Mode: ลดฟีเจอร์เมื่อแบต < 20%
- เป้าหมาย Battery Life: 5-14 วันต่อการชาร์จ

### Best Practices / แนวทางปฏิบัติที่ดี
- ใช้ Gamification (Badges, Streaks, Levels) เพิ่ม Engagement
- แจ้งเตือนไม่เกิน 5 ครั้ง/วัน เพื่อไม่ให้รำคาญ
- ให้ผู้ใช้ควบคุม Data Sharing ได้ทุกจุด (Consent Management)
- Validate HR Accuracy กับ Medical-grade Device ก่อน Launch
