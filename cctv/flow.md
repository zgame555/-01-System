# CCTV / Surveillance System Flow / Flow ระบบกล้องวงจรปิด

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบกล้องวงจรปิด ครอบคลุมกระบวนการตั้งแต่การลงทะเบียนกล้อง การดูภาพสด การบันทึก การตรวจจับความเคลื่อนไหว การวิเคราะห์ด้วย AI การเล่นย้อนหลัง การแจ้งเตือน และการส่งออกหลักฐาน

---

## 🔄 Core Flows / Flow หลัก

### 1. Camera Registration Flow / Flow การลงทะเบียนกล้อง

```
┌─────────────────┐
│  Add Camera     │
│  Request        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Network        │
│  Discovery      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Found │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Manual IP Configuration
   ▼
┌─────────────────┐
│  Authentication │
│  (ONVIF/RTSP)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Stream Config  │
│  (Resolution,   │
│   FPS, Codec)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Zone / Group   │
│  Assignment     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Health Check   │
│  & Activation   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Add Camera Request / การร้องขอเพิ่มกล้อง**
   - ผู้ดูแลระบบส่งคำขอเพิ่มกล้องใหม่ผ่าน Dashboard
   - ระบุประเภทกล้อง (PTZ, Fixed, Fisheye)
   - กรอกข้อมูลตำแหน่งติดตั้งและชื่อกล้อง

2. **Network Discovery / การค้นหากล้องในเครือข่าย**
   - ระบบสแกนหากล้องผ่านโปรโตคอล ONVIF
   - ค้นหา IP Address และ MAC Address ของกล้อง
   - หากค้นหาไม่พบ ให้ผู้ดูแลกรอก IP Address ด้วยตนเอง

3. **Authentication / การยืนยันตัวตนกล้อง**
   - ตรวจสอบ username/password ของกล้อง
   - ทดสอบการเชื่อมต่อ RTSP/ONVIF
   - ดึง capabilities ของกล้อง (resolution, PTZ support)

4. **Stream Configuration / การตั้งค่าสตรีม**
   - กำหนดความละเอียด (4K, 1080p, 720p)
   - ตั้งค่า FPS (1-30 fps) และ Codec (H.264, H.265)
   - แยก Main Stream (บันทึก) และ Sub Stream (ดูสด)

5. **Zone / Group Assignment / การกำหนดโซน/กลุ่ม**
   - จัดกล้องเข้าโซน (เช่น ล็อบบี้, ลานจอดรถ, ห้องเซิร์ฟเวอร์)
   - กำหนดกลุ่มกล้องสำหรับการจัดการ
   - ตั้งค่า Retention Policy ตามโซน

6. **Health Check & Activation / การตรวจสอบและเปิดใช้งาน**
   - ทดสอบความเสถียรของสัญญาณ
   - ตรวจสอบคุณภาพภาพ (brightness, contrast)
   - เปิดใช้งานกล้องและเริ่มบันทึก

---

### 2. Live View Flow / Flow การดูภาพสด

```
┌─────────────────┐
│  User Opens     │
│  Live View      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Permission     │
│  Check          │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Grant │  │Deny  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Access Denied Page
   ▼
┌─────────────────┐
│  Camera Status  │
│  Validation     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌───────┐
│Online│  │Offline│
└──┬───┘  └──┬────┘
   │         │
   │         └──► Show Last Frame + Alert
   ▼
┌─────────────────┐
│  Stream         │
│  Transcoding    │
│  (HLS/WebRTC)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Render Video   │
│  Player         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  PTZ / Digital  │
│  Zoom Controls  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **User Opens Live View / ผู้ใช้เปิดดูภาพสด**
   - เลือกกล้องจาก Camera Tree หรือ Floor Plan
   - รองรับ Single View, Grid View (2x2, 3x3, 4x4)
   - สามารถลาก-วางกล้องเข้า Layout ได้

2. **Permission Check / ตรวจสอบสิทธิ์**
   - ตรวจสอบว่าผู้ใช้มีสิทธิ์ดูกล้องตัวนี้หรือไม่
   - ตรวจสอบ Role-based access (Admin, Operator, Viewer)
   - ตรวจสอบ Zone-based access control

3. **Camera Status Validation / ตรวจสอบสถานะกล้อง**
   - ตรวจสอบว่ากล้องออนไลน์หรือไม่
   - หากออฟไลน์ แสดงภาพสุดท้ายพร้อมสถานะ
   - แสดง timestamp ของภาพล่าสุด

4. **Stream Transcoding / การแปลงสตรีม**
   - แปลง RTSP เป็น HLS หรือ WebRTC ตาม client
   - ปรับ bitrate ตามแบนด์วิดท์ (Adaptive Bitrate)
   - รองรับ Low Latency mode (< 1 วินาที)

5. **Render Video Player / แสดงผลวิดีโอ**
   - แสดงภาพสดพร้อม Overlay (ชื่อกล้อง, เวลา)
   - รองรับ Snapshot ขณะดูสด
   - แสดง Analytics Overlay (กรอบ Bounding Box)

---

### 3. Recording Flow / Flow การบันทึก

```
┌─────────────────┐
│  Video Stream   │
│  Input          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Recording      │
│  Schedule Check │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Record│  │Skip      │
│      │  │(Off-hour)│
└──┬───┘  └──────────┘
   │
   ▼
┌─────────────────┐
│  Encode &       │
│  Segment        │
│  (5-min chunks) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Write to       │
│  Storage (NAS/  │
│  SAN/Cloud)     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│ OK   │  │Error │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Failover Storage + Alert
   ▼
┌─────────────────┐
│  Index &        │
│  Metadata Tag   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Retention      │
│  Policy Enforce │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Video Stream Input / รับสตรีมวิดีโอ**
   - รับสตรีมจากกล้องผ่าน RTSP
   - รองรับ Main Stream (คุณภาพสูง) สำหรับบันทึก
   - ตรวจสอบคุณภาพสัญญาณก่อนบันทึก

2. **Recording Schedule Check / ตรวจสอบตารางบันทึก**
   - ตรวจสอบว่ากล้องอยู่ในช่วงเวลาที่ต้องบันทึกหรือไม่
   - รองรับ Continuous Recording (24/7) และ Schedule-based
   - Event-triggered Recording (บันทึกเมื่อมีเหตุการณ์)

3. **Encode & Segment / การเข้ารหัสและแบ่งไฟล์**
   - เข้ารหัสวิดีโอด้วย H.265/H.264
   - แบ่งไฟล์เป็นชิ้นละ 5 นาที (configurable)
   - เพิ่ม watermark ป้องกันการปลอมแปลง

4. **Write to Storage / บันทึกลงสตอเรจ**
   - เขียนไฟล์ลง NAS/SAN/Cloud Storage
   - รองรับ RAID configuration สำหรับ redundancy
   - หากเขียนไม่สำเร็จ สลับไปใช้ Failover Storage

5. **Index & Metadata Tag / สร้างดัชนีและแท็ก**
   - สร้าง index สำหรับค้นหาตามเวลา
   - แท็ก metadata (กล้อง, โซน, เวลา, เหตุการณ์)
   - บันทึก thumbnail สำหรับ preview

6. **Retention Policy Enforce / บังคับใช้นโยบายการเก็บรักษา**
   - ลบไฟล์เก่าตาม retention period (30/60/90 วัน)
   - ป้องกันไม่ให้ลบไฟล์ที่ถูก lock เป็นหลักฐาน
   - แจ้งเตือนเมื่อพื้นที่เหลือน้อย

---

### 4. Motion Detection Flow / Flow การตรวจจับความเคลื่อนไหว

```
┌─────────────────┐
│  Video Frame    │
│  Analysis       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Background     │
│  Subtraction    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Motion Region  │
│  Detection      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Motion│  │No Motion │
│Found │  │(Idle)    │
└──┬───┘  └──────────┘
   │
   ▼
┌─────────────────┐
│  Sensitivity &  │
│  Zone Filter    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Real  │  │False     │
│Event │  │Positive  │
└──┬───┘  └──────────┘
   │
   ▼
┌─────────────────┐
│  Trigger Event  │
│  & Recording    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Alert     │
│  Notification   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Video Frame Analysis / การวิเคราะห์เฟรมวิดีโอ**
   - ดึงเฟรมจาก Sub Stream (ลดภาระ CPU)
   - วิเคราะห์ทุก 1-5 เฟรมต่อวินาที (configurable)
   - ประมวลผลบน Edge Device หรือ Server

2. **Background Subtraction / การลบพื้นหลัง**
   - สร้าง Background Model จากเฟรมก่อนหน้า
   - เปรียบเทียบเฟรมปัจจุบันกับ Background Model
   - คำนวณ pixel difference เพื่อหาบริเวณที่เปลี่ยนแปลง

3. **Motion Region Detection / การตรวจจับพื้นที่เคลื่อนไหว**
   - ระบุตำแหน่งและขนาดของบริเวณที่มีการเคลื่อนไหว
   - กรอง noise จากแสง/เงา/สภาพอากาศ
   - คำนวณ Motion Score ของแต่ละบริเวณ

4. **Sensitivity & Zone Filter / กรองตามความไวและโซน**
   - ตรวจสอบว่าการเคลื่อนไหวเกิดในโซนที่กำหนดหรือไม่
   - เปรียบเทียบกับ threshold ที่ตั้งไว้
   - กรอง false positive จากสัตว์เล็ก ใบไม้ ฯลฯ

5. **Trigger Event & Recording / สร้างเหตุการณ์และเริ่มบันทึก**
   - สร้าง Motion Event พร้อม timestamp และ bounding box
   - เริ่ม Event Recording (Pre-event 5s + Post-event 10s)
   - บันทึก snapshot ของเหตุการณ์

6. **Send Alert Notification / ส่งการแจ้งเตือน**
   - ส่งแจ้งเตือนตามกฎที่ตั้งไว้ (Email, Push, SMS)
   - แนบภาพ snapshot และลิงก์ดู playback
   - บันทึกเหตุการณ์ลง Event Log

---

### 5. AI Detection Flow / Flow การตรวจจับด้วย AI

```
┌─────────────────┐
│  Video Frame    │
│  Extraction     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Pre-processing │
│  (Resize, Norm) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  AI Model       │
│  Inference      │
└────────┬────────┘
         │
    ┌────┼────────┐
    │    │        │
    ▼    ▼        ▼
┌─────┐┌─────┐┌──────┐
│Face ││Object││Behav.│
│Recog││Detect││Analys│
└──┬──┘└──┬──┘└──┬───┘
   │      │      │
   └──────┼──────┘
          │
          ▼
┌─────────────────┐
│  Confidence     │
│  Threshold      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Above │  │Below │
│Thresh│  │Thresh│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Discard / Log Low Confidence
   ▼
┌─────────────────┐
│  Generate Alert │
│  & Metadata     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Video Frame Extraction / การดึงเฟรมวิดีโอ**
   - ดึงเฟรมจากสตรีมวิดีโอตามอัตราที่กำหนด
   - รองรับ GPU acceleration สำหรับ decoding
   - จัดคิวเฟรมสำหรับการประมวลผล (batch processing)

2. **Pre-processing / การเตรียมข้อมูลก่อนประมวลผล**
   - ปรับขนาดภาพให้เหมาะกับ Model Input
   - Normalize ค่าพิกเซล
   - ปรับแสง/ความคมชัด (image enhancement)

3. **AI Model Inference / การประมวลผลโมเดล AI**
   - ส่งเฟรมเข้า AI Model (TensorRT/ONNX/OpenVINO)
   - ประมวลผลหลายโมเดลพร้อมกัน (Face, Object, Behavior)
   - ใช้ GPU/NPU สำหรับ inference

4. **Multi-model Analysis / การวิเคราะห์หลายโมเดล**
   - Face Recognition: จับคู่ใบหน้ากับ Watchlist/Blacklist
   - Object Detection: ตรวจจับวัตถุต้องห้าม (อาวุธ, กระเป๋าทิ้ง)
   - Behavior Analysis: ตรวจจับพฤติกรรมผิดปกติ (วิ่ง, ล้ม, ทะเลาะ)

5. **Confidence Threshold / การกรองตาม Confidence**
   - เปรียบเทียบ confidence score กับ threshold ที่ตั้งไว้
   - ผลลัพธ์ที่ต่ำกว่า threshold จะถูก discard หรือ log ไว้
   - ปรับ threshold ได้ตามสถานการณ์

6. **Generate Alert & Metadata / สร้างการแจ้งเตือนและ Metadata**
   - สร้าง Alert พร้อม bounding box, label, confidence
   - บันทึก metadata สำหรับการค้นหาย้อนหลัง
   - ส่งแจ้งเตือนไปยัง Operator ตามระดับความรุนแรง

---

### 6. Playback Flow / Flow การเล่นย้อนหลัง

```
┌─────────────────┐
│  Playback       │
│  Request        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Permission &   │
│  Time Range     │
│  Validation     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Denied│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Access Denied / No Data
   ▼
┌─────────────────┐
│  Search Storage │
│  Index          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Load Video     │
│  Segments       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Transcode &    │
│  Stream         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Timeline +     │
│  Event Markers  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Playback Request / คำขอเล่นย้อนหลัง**
   - ผู้ใช้เลือกกล้องและช่วงเวลาที่ต้องการดู
   - รองรับการค้นหาด้วย Event Type (motion, AI alert)
   - เลือกดูจาก Timeline หรือ Calendar View

2. **Permission & Time Range Validation / ตรวจสอบสิทธิ์และช่วงเวลา**
   - ตรวจสอบสิทธิ์การเข้าถึง playback ของกล้อง
   - ตรวจสอบว่ามีข้อมูลในช่วงเวลาที่ร้องขอหรือไม่
   - ตรวจสอบ audit trail สำหรับ compliance

3. **Search Storage Index / ค้นหาดัชนีสตอเรจ**
   - ค้นหา video segments จาก index database
   - ระบุตำแหน่งไฟล์ใน storage (local/cloud)
   - โหลด thumbnail strip สำหรับ timeline preview

4. **Load Video Segments / โหลดเซ็กเมนต์วิดีโอ**
   - โหลดไฟล์วิดีโอจาก storage ตามลำดับเวลา
   - รองรับ seek ไปยังจุดใดก็ได้
   - Buffer ล่วงหน้าเพื่อลด latency

5. **Transcode & Stream / แปลงและสตรีม**
   - แปลงวิดีโอเป็น HLS/DASH สำหรับ browser
   - รองรับปรับความเร็ว (0.5x - 16x)
   - รองรับ frame-by-frame ในโหมดวิเคราะห์

6. **Timeline + Event Markers / Timeline และตัวบ่งชี้เหตุการณ์**
   - แสดง timeline พร้อม availability bar
   - แสดงจุด event markers (motion, AI, manual)
   - รองรับ picture-in-picture สำหรับดูหลายกล้อง

---

### 7. Alert Management Flow / Flow การจัดการการแจ้งเตือน

```
┌─────────────────┐
│  Event          │
│  Triggered      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Alert Rule     │
│  Evaluation     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Match │  │Skip  │
└──┬───┘  └──────┘
   │
   ▼
┌─────────────────┐
│  Priority       │
│  Classification │
│  (Critical/     │
│   High/Med/Low) │
└────────┬────────┘
         │
    ┌────┼────────┐
    │    │        │
    ▼    ▼        ▼
┌─────┐┌─────┐┌──────┐
│Push ││Email││SMS/  │
│Notif││     ││Call  │
└──┬──┘└──┬──┘└──┬───┘
   │      │      │
   └──────┼──────┘
          │
          ▼
┌─────────────────┐
│  Operator       │
│  Acknowledge    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Resolution     │
│  & Audit Log    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Event Triggered / เหตุการณ์ถูกทริกเกอร์**
   - รับ event จาก Motion Detection, AI Detection หรือ Camera Tampering
   - รวม event ที่เกิดพร้อมกันจากหลายกล้อง (event correlation)
   - บันทึก event metadata (กล้อง, เวลา, ประเภท)

2. **Alert Rule Evaluation / ประเมินกฎการแจ้งเตือน**
   - ตรวจสอบ event กับกฎที่ตั้งไว้ (time-based, zone-based)
   - กรอง duplicate alerts ภายในช่วงเวลา (deduplication)
   - ตรวจสอบ escalation rules

3. **Priority Classification / จัดลำดับความสำคัญ**
   - จำแนกระดับ: Critical, High, Medium, Low
   - Critical: บุคคลใน Blacklist, อาวุธ, ไฟไหม้
   - High: การบุกรุกพื้นที่หวงห้าม, Camera Tampering
   - Medium/Low: Motion Detection ทั่วไป

4. **Multi-channel Notification / การแจ้งเตือนหลายช่องทาง**
   - Push Notification ไปยัง Mobile App ของ Operator
   - Email แจ้งเตือนพร้อมภาพ snapshot
   - SMS/Phone Call สำหรับ Critical alerts

5. **Operator Acknowledge / การรับทราบโดยเจ้าหน้าที่**
   - Operator กดรับทราบ (acknowledge) บน Dashboard
   - หากไม่รับทราบภายในเวลาที่กำหนด จะ escalate
   - บันทึก response time ของ operator

6. **Resolution & Audit Log / การแก้ไขและบันทึกตรวจสอบ**
   - Operator ระบุผลการตรวจสอบ (จริง/เท็จ)
   - บันทึก action ที่ดำเนินการ
   - จัดเก็บลง Audit Log สำหรับ compliance

---

### 8. Evidence Export Flow / Flow การส่งออกหลักฐาน

```
┌─────────────────┐
│  Export         │
│  Request        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Authorization  │
│  & Approval     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Apprvd│  │Reject│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Notify Requester
   ▼
┌─────────────────┐
│  Select Time    │
│  Range & Camera │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Integrity      │
│  Verification   │
│  (Hash Check)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Transcode &    │
│  Watermark      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Package &      │
│  Deliver        │
│  (USB/Download) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Chain of       │
│  Custody Log    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Export Request / คำขอส่งออกหลักฐาน**
   - ผู้ใช้ส่งคำขอพร้อมระบุเหตุผล (คดี, การสอบสวน)
   - ระบุหมายเลขคดีหรือ Reference Number
   - แนบเอกสารอนุมัติ (ถ้าจำเป็น)

2. **Authorization & Approval / การอนุมัติ**
   - ตรวจสอบสิทธิ์ผู้ขอ
   - ส่งคำขอไปยังผู้มีอำนาจอนุมัติ
   - บันทึก approval chain สำหรับ audit

3. **Select Time Range & Camera / เลือกช่วงเวลาและกล้อง**
   - กำหนดช่วงเวลาที่ต้องการ export
   - เลือกกล้องที่เกี่ยวข้อง (เลือกได้หลายตัว)
   - Preview ข้อมูลก่อน export

4. **Integrity Verification / ตรวจสอบความสมบูรณ์**
   - คำนวณ hash (SHA-256) ของไฟล์ต้นฉบับ
   - ตรวจสอบว่าไฟล์ไม่ถูกแก้ไข (tamper detection)
   - สร้าง integrity certificate

5. **Transcode & Watermark / แปลงไฟล์และใส่ลายน้ำ**
   - แปลงเป็นรูปแบบมาตรฐาน (MP4/AVI)
   - ใส่ watermark (ชื่อผู้ขอ, วันที่, หมายเลขคดี)
   - เพิ่ม timestamp overlay ที่ไม่สามารถลบได้

6. **Package & Deliver / บรรจุและส่งมอบ**
   - บรรจุไฟล์วิดีโอ + metadata + integrity certificate
   - รองรับ delivery ผ่าน USB, Secure Download, หรือ Cloud
   - เข้ารหัสไฟล์ด้วย AES-256 (ถ้าจำเป็น)

7. **Chain of Custody Log / บันทึก Chain of Custody**
   - บันทึกทุกขั้นตอนตั้งแต่ร้องขอจนถึงส่งมอบ
   - บันทึกผู้ที่เข้าถึงหลักฐาน
   - สร้างรายงาน Chain of Custody สำหรับใช้ในศาล

---

## 📝 Notes / หมายเหตุ

### Error Handling / การจัดการข้อผิดพลาด
- หากกล้องขาดการเชื่อมต่อ ระบบจะพยายาม reconnect อัตโนมัติทุก 30 วินาที
- หาก storage เต็ม ระบบจะแจ้งเตือน Critical Alert และลบไฟล์เก่าสุดที่ไม่ถูก lock
- หาก AI Model ล้มเหลว ระบบจะ fallback ไปใช้ Motion Detection แบบพื้นฐาน
- บันทึก error log ทั้งหมดลง centralized logging system

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ
- ใช้ GPU acceleration สำหรับ AI inference และ transcoding
- จำกัดจำนวน concurrent live view sessions ตาม server capacity
- ใช้ edge computing เพื่อลดภาระ bandwidth ไปยัง central server
- ใช้ HLS adaptive bitrate เพื่อรองรับ client ที่มีแบนด์วิดท์ต่างกัน
- แยก recording storage (write-heavy) กับ playback storage (read-heavy)

### Security Considerations / ข้อควรพิจารณาด้านความปลอดภัย
- เข้ารหัสสตรีมวิดีโอด้วย TLS/SRTP ระหว่างกล้องและ server
- ใช้ RBAC (Role-Based Access Control) สำหรับทุกการเข้าถึง
- บันทึก audit log ทุกการเข้าถึงวิดีโอ (ดูสด, playback, export)
- ป้องกัน video tampering ด้วย digital signature และ hash verification
- จำกัดจำนวน login attempts และใช้ MFA สำหรับ admin accounts

### Integration Points / จุดเชื่อมต่อ
- **Access Control System**: เชื่อมกับระบบควบคุมการเข้าออกเพื่อ correlate events
- **Alarm System**: รับ trigger จากระบบเตือนภัยเพื่อเปิดดูกล้องอัตโนมัติ
- **SIEM**: ส่ง security events ไปยังระบบ SIEM สำหรับ centralized monitoring
- **IAM**: ใช้ระบบ IAM กลางสำหรับ authentication และ authorization
- **Notification System**: ใช้ระบบ notification กลางสำหรับส่งแจ้งเตือน
- **Cloud Storage**: รองรับ hybrid storage (on-premise + cloud)

---

**Last Updated:** February 24, 2026
