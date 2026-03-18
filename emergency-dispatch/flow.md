# Emergency Dispatch System Flow / Flow ระบบศูนย์สั่งการฉุกเฉิน

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบศูนย์สั่งการฉุกเฉิน ครอบคลุมกระบวนการสำคัญต่างๆ ตั้งแต่การรับแจ้งเหตุ การคัดกรองความรุนแรง การสั่งการหน่วยปฏิบัติการ การติดตามสถานะ การปิดเหตุการณ์ การจัดทำรายงาน และการวิเคราะห์ข้อมูล

---

## 🔄 Core Flows / Flow หลัก

### 1. Call Intake Flow / Flow การรับแจ้งเหตุ

```
┌─────────────────┐
│  Emergency Call │
│  Received       │
│  (191/1669/199) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auto-Route     │
│  to Available   │
│  Operator       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Capture Caller │
│  Info & GPS     │
│  Location       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Classify       │
│  Incident Type  │
└────────┬────────┘
         │
    ┌────┴─────────┐
    │              │
    ▼              ▼
┌──────────┐  ┌──────────┐
│Emergency │  │Non-      │
│          │  │Emergency │
└──┬───────┘  └──┬───────┘
   │              │
   │              └──► Transfer to Non-Emergency Line
   │
   ▼
┌─────────────────┐
│  Create         │
│  Incident       │
│  Record &       │
│  Assign Priority│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Forward to     │
│  Triage Queue   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Emergency Call Received / รับสายแจ้งเหตุฉุกเฉิน**
   - รับสายจากหมายเลขฉุกเฉิน (191 ตำรวจ, 1669 การแพทย์, 199 ดับเพลิง)
   - ระบบบันทึกเวลารับสายอัตโนมัติ
   - รองรับสายจากโทรศัพท์มือถือ, โทรศัพท์บ้าน, และ VoIP
   - รองรับการแจ้งเหตุผ่าน SMS, แอปพลิเคชัน, และ IoT Sensors

2. **Auto-Route to Available Operator / กระจายสายไปยังโอเปอเรเตอร์**
   - ระบบ ACD (Automatic Call Distribution) กระจายสายอัตโนมัติ
   - จัดลำดับตาม Skill-Based Routing (ภาษา, ความเชี่ยวชาญ)
   - กรณีสายเต็ม ใช้ระบบ Queue พร้อมแจ้ง Estimated Wait Time
   - บันทึก Hold Time และ Abandon Rate

3. **Capture Caller Info & GPS Location / บันทึกข้อมูลผู้แจ้งและพิกัด**
   - ระบุตำแหน่งจาก Cell Tower Triangulation / GPS
   - บันทึกหมายเลขโทรศัพท์และข้อมูลผู้แจ้ง
   - แสดงแผนที่ตำแหน่งเหตุการณ์แบบ Real-time
   - ดึงข้อมูลสถานที่ใกล้เคียง (โรงพยาบาล, สถานีตำรวจ)

4. **Classify Incident Type / จำแนกประเภทเหตุการณ์**
   - จำแนกตามหมวดหมู่ (อาชญากรรม, อุบัติเหตุ, เพลิงไหม้, การแพทย์, ภัยธรรมชาติ)
   - ใช้ AI-Assisted Classification จาก Keywords
   - โอเปอเรเตอร์ยืนยันและปรับประเภท
   - กำหนด Incident Code ตามมาตรฐาน

5. **Create Incident Record & Assign Priority / สร้างเคสและกำหนดลำดับความสำคัญ**
   - สร้าง Incident ID (เลขที่เคส) อัตโนมัติ
   - กำหนดระดับความเร่งด่วน (P1: วิกฤต, P2: เร่งด่วน, P3: ปกติ)
   - บันทึกรายละเอียดเหตุการณ์ตามที่ผู้แจ้งให้ข้อมูล
   - ส่งต่อไปยัง Triage Queue

---

### 2. Triage Flow / Flow การคัดกรองความรุนแรง

```
┌─────────────────┐
│  Incident       │
│  Received from  │
│  Call Intake    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assess         │
│  Severity &     │
│  Threat Level   │
└────────┬────────┘
         │
    ┌────┴─────────────┐
    │         │        │
    ▼         ▼        ▼
┌──────┐  ┌──────┐  ┌──────┐
│Code  │  │Code  │  │Code  │
│Red   │  │Yellow│  │Green │
└──┬───┘  └──┬───┘  └──┬───┘
   │         │        │
   │         │        └──► Schedule Non-Urgent Response
   │         │
   │         └──► Queue for Standard Dispatch
   │
   ▼
┌─────────────────┐
│  Determine      │
│  Required       │
│  Resources      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Multi-   │
│  Agency Need    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Single│  │Multi-    │
│Agency│  │Agency    │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Notify All Agencies
   │
   ▼
┌─────────────────┐
│  Forward to     │
│  Dispatch       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Incident Received / รับข้อมูลเหตุการณ์จากการรับแจ้ง**
   - รับข้อมูลเคสจาก Call Intake Queue
   - แสดงรายละเอียดเหตุการณ์ทั้งหมด
   - แสดงประวัติเหตุการณ์ที่เคยเกิดในพื้นที่เดียวกัน
   - ตรวจสอบเหตุการณ์ที่เกี่ยวข้องที่กำลังดำเนินอยู่

2. **Assess Severity & Threat Level / ประเมินความรุนแรงและระดับภัยคุกคาม**
   - ใช้ Triage Protocol มาตรฐาน (เช่น MPDS สำหรับการแพทย์)
   - ประเมินจำนวนผู้บาดเจ็บ/ได้รับผลกระทบ
   - ประเมินระดับอันตรายที่ยังคงดำเนินอยู่
   - กำหนดรหัสสี: แดง (วิกฤต), เหลือง (เร่งด่วน), เขียว (ไม่เร่งด่วน)

3. **Determine Required Resources / กำหนดทรัพยากรที่ต้องการ**
   - คำนวณจำนวนหน่วยที่ต้องส่งไป
   - ระบุประเภทหน่วย (รถพยาบาล, รถดับเพลิง, หน่วย SWAT)
   - ระบุอุปกรณ์พิเศษที่ต้องการ (Jaws of Life, Hazmat Suit)
   - พิจารณาสภาพอากาศและเส้นทางจราจร

4. **Check Multi-Agency Need / ตรวจสอบความจำเป็นข้ามหน่วยงาน**
   - ประเมินว่าต้องการหน่วยงานหลายหน่วยหรือไม่
   - กรณีเพลิงไหม้ + ผู้บาดเจ็บ = ดับเพลิง + การแพทย์
   - กรณีสารเคมีรั่วไหล = ดับเพลิง + Hazmat + การแพทย์
   - ประสานงานกับศูนย์สั่งการของแต่ละหน่วย

5. **Forward to Dispatch / ส่งต่อไปยังหน่วยสั่งการ**
   - ส่งข้อมูลทั้งหมดไปยัง Dispatch Console
   - แนบแผนที่และเส้นทางแนะนำ
   - ระบุ Response Time Target ตามระดับความเร่งด่วน
   - เริ่มจับเวลา Response Time

---

### 3. Dispatch Unit Flow / Flow การสั่งการหน่วยปฏิบัติการ

```
┌─────────────────┐
│  Dispatcher     │
│  Receives       │
│  Triaged Case   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Search         │
│  Available      │
│  Units (CAD)    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Unit  │  │No Unit   │
│Found │  │Available │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Escalate / Mutual Aid Request
   │
   ▼
┌─────────────────┐
│  Select Nearest │
│  & Most         │
│  Suitable Unit  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Dispatch  │
│  Alert to Unit  │
│  (MDT/Radio)    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│ACK   │  │No        │
│      │  │Response  │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Dispatch Backup Unit
   │
   ▼
┌─────────────────┐
│  Unit En Route  │
│  (Status:       │
│   Dispatched)   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Dispatcher Receives Triaged Case / ผู้สั่งการรับเคสที่ผ่านการคัดกรอง**
   - เคสปรากฏบน Dispatch Console พร้อมรายละเอียดครบ
   - แสดงแผนที่ตำแหน่งเหตุการณ์
   - แสดงข้อมูลหน่วยที่อยู่ใกล้เคียงแบบ Real-time
   - แจ้งเตือนด้วยเสียงตามระดับความเร่งด่วน

2. **Search Available Units / ค้นหาหน่วยที่พร้อมปฏิบัติ**
   - ระบบ CAD (Computer-Aided Dispatch) ค้นหาหน่วยอัตโนมัติ
   - แสดงสถานะหน่วยทั้งหมด (Available, Busy, Off-duty)
   - คำนวณระยะทางและเวลาเดินทางโดยประมาณ
   - ตรวจสอบความเชี่ยวชาญของหน่วย

3. **Select Nearest & Most Suitable Unit / เลือกหน่วยที่เหมาะสมที่สุด**
   - ใช้ Algorithm เลือกหน่วยที่ใกล้ที่สุดและเหมาะสมที่สุด
   - พิจารณาสภาพจราจรแบบ Real-time (Google Maps/HERE API)
   - พิจารณาอุปกรณ์ที่หน่วยมี
   - พิจารณาภาระงานของหน่วย (Workload Balancing)

4. **Send Dispatch Alert / ส่งคำสั่งไปยังหน่วย**
   - ส่งข้อมูลผ่าน MDT (Mobile Data Terminal) ในรถ
   - ส่งข้อมูลผ่านวิทยุสื่อสาร
   - ส่ง Push Notification ไปยังอุปกรณ์ส่วนตัว (สำรอง)
   - แสดงเส้นทางและข้อมูลเหตุการณ์บน MDT

5. **Unit Acknowledgement / หน่วยตอบรับ**
   - หน่วยกด ACK (Acknowledge) ใน MDT
   - ระบบบันทึกเวลาตอบรับ
   - อัปเดตสถานะเป็น "Dispatched / En Route"
   - กรณีไม่ตอบรับภายใน 60 วินาที สั่งการหน่วยสำรอง

---

### 4. Tracking Flow / Flow การติดตามสถานะ

```
┌─────────────────┐
│  Unit Departs   │
│  to Scene       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  GPS Tracking   │
│  (Real-time     │
│   Position)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Monitor ETA    │
│  & Route        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│On    │  │Delayed / │
│Track │  │Diverted  │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Recalculate & Notify Dispatcher
   │
   ▼
┌─────────────────┐
│  Unit Arrives   │
│  On Scene       │
│  (Status:       │
│   On Scene)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Field Status   │
│  Updates        │
│  (SitRep)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Display on     │
│  Live Dashboard │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Unit Departs to Scene / หน่วยออกเดินทางไปที่เกิดเหตุ**
   - บันทึกเวลาออกเดินทาง
   - อัปเดตสถานะเป็น "En Route"
   - เริ่มจับเวลา Response Time
   - เปิดสัญญาณ GPS Tracking

2. **GPS Tracking / ติดตามตำแหน่ง GPS**
   - ติดตามตำแหน่งแบบ Real-time (อัปเดตทุก 5 วินาที)
   - แสดงบนแผนที่ของ Dispatch Console
   - บันทึก Breadcrumb Trail (เส้นทางที่ผ่าน)
   - ตรวจจับความเร็วและทิศทาง

3. **Monitor ETA & Route / ติดตาม ETA และเส้นทาง**
   - คำนวณ ETA แบบ Dynamic ตามสภาพจราจร
   - แจ้งเตือนหากล่าช้ากว่ากำหนด
   - เสนอเส้นทางทางเลือกอัตโนมัติ
   - แจ้ง Dispatcher หากต้องปรับแผน

4. **Unit Arrives On Scene / หน่วยถึงที่เกิดเหตุ**
   - หน่วยอัปเดตสถานะเป็น "On Scene"
   - บันทึก Actual Response Time
   - เปรียบเทียบกับ Target Response Time
   - แจ้ง Dispatcher และ Caller

5. **Field Status Updates / รายงานสถานการณ์จากพื้นที่**
   - หน่วยรายงาน Situation Report (SitRep)
   - อัปเดตจำนวนผู้บาดเจ็บ/ผู้เสียชีวิต
   - ร้องขอทรัพยากรเพิ่มเติม (ถ้าจำเป็น)
   - อัปเดตสถานะเหตุการณ์ (ควบคุมได้/ยังดำเนินอยู่)

---

### 5. Incident Resolution Flow / Flow การปิดเหตุการณ์

```
┌─────────────────┐
│  Incident       │
│  Controlled /   │
│  Resolved       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  On-Scene       │
│  Commander      │
│  Confirms       │
│  Resolution     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Handover to    │
│  Follow-up      │
│  Agency         │
│  (if needed)    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│No    │  │Handover  │
│Follow│  │Required  │
│up    │  │          │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Transfer Case to Agency
   │
   ▼
┌─────────────────┐
│  Release Units  │
│  (Status:       │
│   Available)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Close Incident │
│  Record         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Incident Controlled / Resolved / เหตุการณ์ถูกควบคุม/แก้ไขแล้ว**
   - หน่วยปฏิบัติการรายงานว่าเหตุการณ์ถูกควบคุมแล้ว
   - ไม่มีภัยคุกคามเพิ่มเติม
   - ผู้บาดเจ็บได้รับการช่วยเหลือครบ
   - สถานที่เกิดเหตุปลอดภัย

2. **On-Scene Commander Confirms / ผู้บัญชาการหน้างานยืนยัน**
   - ผู้บัญชาการหน้างานยืนยันการปิดเหตุอย่างเป็นทางการ
   - บันทึกสรุปเหตุการณ์เบื้องต้น
   - ระบุความเสียหายและผู้ได้รับผลกระทบ
   - ลงนามดิจิทัลในรายงาน

3. **Handover to Follow-up Agency / ส่งมอบให้หน่วยงานติดตาม**
   - ส่งมอบเคสให้หน่วยสืบสวน (กรณีอาชญากรรม)
   - ส่งมอบให้ Insurance Adjuster (กรณีอุบัติเหตุ)
   - ส่งมอบให้หน่วยฟื้นฟู (กรณีภัยธรรมชาติ)
   - บันทึกการส่งมอบในระบบ

4. **Release Units / ปล่อยหน่วยกลับ**
   - อัปเดตสถานะหน่วยเป็น "Available"
   - บันทึกเวลาที่ใช้ในเหตุการณ์
   - ตรวจสอบสภาพอุปกรณ์
   - เติมเสบียง/อุปกรณ์ที่ใช้ไป

5. **Close Incident Record / ปิดเคส**
   - อัปเดตสถานะเคสเป็น "Closed"
   - บันทึก Resolution Type (แก้ไขแล้ว, ส่งต่อ, ยกเลิก)
   - คำนวณ Total Response Time และ Resolution Time
   - จัดเก็บ Audio Recording ของสายแจ้งเหตุ

---

### 6. Report Flow / Flow การจัดทำรายงาน

```
┌─────────────────┐
│  Incident       │
│  Closed         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Collect Field  │
│  Reports from   │
│  All Units      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Compile        │
│  Incident       │
│  Report         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Supervisor     │
│  Review &       │
│  Approval       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Approve│  │Revision  │
│      │  │Required  │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Return for Correction
   │
   ▼
┌─────────────────┐
│  Archive &      │
│  Distribute     │
│  Report         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Incident Closed / เหตุการณ์ถูกปิด**
   - ระบบทริกเกอร์กระบวนการจัดทำรายงานอัตโนมัติ
   - ดึงข้อมูลเหตุการณ์ทั้งหมดจากระบบ
   - กำหนดเจ้าหน้าที่รับผิดชอบจัดทำรายงาน
   - กำหนด Deadline การส่งรายงาน

2. **Collect Field Reports / รวบรวมรายงานจากหน่วยปฏิบัติการ**
   - รวบรวมรายงานจากทุกหน่วยที่เกี่ยวข้อง
   - รวบรวมรูปภาพ/วิดีโอจากพื้นที่เกิดเหตุ
   - รวบรวม Body Camera Footage (ถ้ามี)
   - รวบรวมข้อมูลจาก IoT Sensors

3. **Compile Incident Report / รวบรวมเป็นรายงานเหตุการณ์**
   - สรุป Timeline เหตุการณ์ตั้งแต่ต้นจนจบ
   - ระบุทรัพยากรที่ใช้และค่าใช้จ่าย
   - ระบุผลลัพธ์ (ผู้บาดเจ็บ, ผู้เสียชีวิต, ความเสียหาย)
   - ระบุ Lessons Learned

4. **Supervisor Review & Approval / หัวหน้าตรวจสอบและอนุมัติ**
   - หัวหน้าตรวจสอบความถูกต้องครบถ้วน
   - ตรวจสอบว่าปฏิบัติตาม SOP
   - อนุมัติหรือส่งกลับแก้ไข
   - ลงนามดิจิทัลอนุมัติ

5. **Archive & Distribute Report / จัดเก็บและส่งรายงาน**
   - จัดเก็บในระบบ Document Management
   - ส่งรายงานให้หน่วยงานที่เกี่ยวข้อง
   - ส่งข้อมูลให้สำนักงานสถิติ
   - เผยแพร่สรุปเหตุการณ์ (กรณีสาธารณะ)

---

### 7. Analytics Flow / Flow การวิเคราะห์ข้อมูล

```
┌─────────────────┐
│  Aggregate      │
│  Incident Data  │
│  (Daily/Weekly/ │
│   Monthly)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  ETL Pipeline   │
│  (Extract,      │
│   Transform,    │
│   Load)         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Run Analytics  │
│  Models         │
└────────┬────────┘
         │
    ┌────┴─────────┐
    │              │
    ▼              ▼
┌──────────┐  ┌──────────┐
│Trend     │  │Anomaly   │
│Analysis  │  │Detection │
└──┬───────┘  └──┬───────┘
   │              │
   │              └──► Generate Alert for Unusual Pattern
   │
   ▼
┌─────────────────┐
│  Generate       │
│  Dashboard &    │
│  KPI Reports    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Recommend      │
│  Resource       │
│  Optimization   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Aggregate Incident Data / รวบรวมข้อมูลเหตุการณ์**
   - รวบรวมข้อมูลเหตุการณ์ทั้งหมดจากระบบ
   - รวมข้อมูล Response Time, Resolution Time
   - รวมข้อมูลพิกัดเหตุการณ์
   - รวมข้อมูลการใช้ทรัพยากร

2. **ETL Pipeline / กระบวนการ ETL**
   - Extract ข้อมูลจาก Operational Database
   - Transform เป็นรูปแบบที่เหมาะกับการวิเคราะห์
   - Load เข้า Data Warehouse / Data Lake
   - Data Quality Check & Cleansing

3. **Run Analytics Models / ประมวลผลโมเดลวิเคราะห์**
   - วิเคราะห์ Trend ของเหตุการณ์ (เพิ่มขึ้น/ลดลง)
   - วิเคราะห์ Hotspot (พื้นที่ที่เกิดเหตุบ่อย)
   - วิเคราะห์ Peak Hours (ช่วงเวลาที่เกิดเหตุมากที่สุด)
   - Predictive Analytics สำหรับวางแผนล่วงหน้า

4. **Generate Dashboard & KPI Reports / สร้าง Dashboard และรายงาน KPI**
   - สร้าง Real-time Dashboard สำหรับผู้บริหาร
   - แสดง KPI (Average Response Time, Resolution Rate, SLA Compliance)
   - สร้าง Heat Map แสดงจุดเกิดเหตุ
   - สร้างกราฟแนวโน้มรายเดือน/รายปี

5. **Recommend Resource Optimization / แนะนำการจัดสรรทรัพยากร**
   - แนะนำตำแหน่งที่เหมาะสมสำหรับวางหน่วย
   - แนะนำจำนวนหน่วยที่ควรมีในแต่ละเวร
   - แนะนำการปรับเส้นทางตอบสนอง
   - ประเมินผลกระทบของการเปลี่ยนแปลง (What-if Analysis)

---

## 📝 Notes / หมายเหตุ

### Error Handling / การจัดการข้อผิดพลาด

- ระบบรับแจ้งเหตุต้องมี 99.999% Uptime (Downtime ไม่เกิน 5 นาที/ปี)
- กรณีระบบ CAD ล่ม ต้อง Failover ไปยังระบบสำรองภายใน 30 วินาที
- กรณี GPS ขาดหาย ต้องใช้ตำแหน่งสุดท้ายที่ทราบ + Cell Tower
- ทุก Call Recording ต้องมี Backup แบบ Real-time

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- Call Intake ต้องรับสายภายใน 10 วินาที (มาตรฐาน NENA)
- Dispatch ต้องส่งหน่วยภายใน 60 วินาทีหลังรับเคส (P1)
- GPS Tracking อัปเดตทุก 5 วินาทีสำหรับทุกหน่วย
- Dashboard ต้อง Refresh ทุก 3 วินาที
- ใช้ In-Memory Database (Redis) สำหรับ Real-time Status

### Security Considerations / ข้อควรพิจารณาด้านความปลอดภัย

- ข้อมูลเหตุการณ์จัดเป็นความลับระดับหน่วยงาน
- การเข้าถึงระบบ CAD ต้องผ่าน VPN และ MFA
- Audio Recording เข้ารหัสด้วย AES-256
- Audit Trail ทุกการเข้าถึงและการเปลี่ยนแปลงข้อมูล
- ป้องกันการ Spoof ตำแหน่ง GPS

### Integration Points / จุดเชื่อมต่อ

- **CAD System (Computer-Aided Dispatch)**: ระบบสั่งการหลัก
- **AVL (Automatic Vehicle Location)**: ติดตาม GPS หน่วยปฏิบัติการ
- **RMS (Records Management System)**: จัดเก็บรายงานเหตุการณ์
- **GIS (Geographic Information System)**: ข้อมูลแผนที่และพื้นที่
- **โรงพยาบาล**: สถานะเตียงว่าง, แผนกฉุกเฉิน
- **กรมอุตุนิยมวิทยา**: ข้อมูลสภาพอากาศ
- **ระบบจราจร (SCATS/ATMS)**: สภาพจราจร, สั่งเปิดสัญญาณพิเศษ
- **ระบบ CCTV**: ดูภาพจากกล้องวงจรปิดในพื้นที่

---

**Last Updated:** February 24, 2026
