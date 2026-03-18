# Autonomous Driving System Flow / Flow ระบบขับขี่อัตโนมัติ

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ Autonomous Driving ครอบคลุมกระบวนการตั้งแต่การรับรู้ (Perception) จากกล้อง/LiDAR, Sensor Fusion, Object Detection, Path Planning, Decision Making, Vehicle Control, V2X Communication และ Safety Monitoring

---

## 🔄 Core Flows / Flow หลัก

### 1. Perception Flow (Camera/LiDAR) / Flow การรับรู้

```
┌─────────────────┐
│  Sensor Input   │
│  (Camera/LiDAR/ │
│   Radar/USS)    │
└────────┬────────┘
         │
    ┌────┴────────┐
    │             │
    ▼             ▼
┌──────────┐ ┌──────────┐
│Camera    │ │LiDAR     │
│Frame     │ │Point     │
│Capture   │ │Cloud     │
│(30fps)   │ │(10-20Hz) │
└────┬─────┘ └────┬─────┘
     │             │
     ▼             ▼
┌──────────┐ ┌──────────┐
│Image     │ │Point     │
│Processing│ │Cloud     │
│(Undistort│ │Processing│
│/Rectify) │ │(Filter)  │
└────┬─────┘ └────┬─────┘
     │             │
     └──────┬──────┘
            ▼
┌─────────────────┐
│  Feature        │
│  Extraction     │
│  (CNN/PointNet) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  3D Scene       │
│  Understanding  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Sensor Input / รับข้อมูล Sensor**
   - Camera: 6-8 กล้องรอบรถ (360°)
   - LiDAR: 1-5 ตัว สร้าง 3D Point Cloud
   - Radar: ตรวจจับระยะและความเร็ว
   - Ultrasonic: สำหรับระยะใกล้ (จอดรถ)

2. **Camera Processing / ประมวลผลกล้อง**
   - จับภาพ 30-60 fps
   - Undistort (แก้ Lens Distortion)
   - Rectify สำหรับ Stereo Camera

3. **LiDAR Processing / ประมวลผล LiDAR**
   - รับ Point Cloud (100K-1M points/frame)
   - กรอง Ground Points
   - Voxelization ลดจำนวน Points

4. **Feature Extraction / สกัด Feature**
   - CNN สำหรับ Image Features
   - PointNet/PointPillars สำหรับ Point Cloud
   - สร้าง Bird's Eye View (BEV)

5. **3D Scene Understanding / ทำความเข้าใจ Scene**
   - สร้าง 3D Representation ของสิ่งแวดล้อม
   - ระบุ Free Space และ Occupied Space
   - Semantic Segmentation

---

### 2. Sensor Fusion Flow / Flow การรวม Sensor

```
┌─────────────────┐
│  Camera         │
│  Detections     │
│  (2D BBoxes)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  LiDAR          │
│  Detections     │
│  (3D BBoxes)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Radar          │
│  Detections     │
│  (Velocity)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Spatial &      │
│  Temporal       │
│  Alignment      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Multi-Sensor   │
│  Fusion         │
│  (Early/Late/   │
│   Deep)         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Fused 3D       │
│  Object List    │
│  (Class/Pos/    │
│   Vel/Track ID) │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Camera Detections / ตรวจจับจากกล้อง**
   - 2D Bounding Boxes
   - Traffic Sign/Light Recognition
   - Lane Detection

2. **LiDAR Detections / ตรวจจับจาก LiDAR**
   - 3D Bounding Boxes
   - ระบุขนาดจริงของวัตถุ
   - ระยะที่แม่นยำ

3. **Radar Detections / ตรวจจับจาก Radar**
   - ข้อมูลความเร็ว (Doppler)
   - ทำงานได้ในสภาพอากาศเลวร้าย
   - ระยะไกล (> 200m)

4. **Alignment / การจัดตำแหน่ง**
   - Calibrate Sensors ให้อยู่ Coordinate Frame เดียวกัน
   - Time Synchronization (μs accuracy)
   - Spatial Transformation

5. **Fusion / การรวม**
   - Early Fusion: รวม Raw Data
   - Late Fusion: รวม Detection Results
   - Deep Fusion: ใช้ Neural Network รวม

6. **Fused Object List / รายการวัตถุที่รวมแล้ว**
   - Class (Car, Pedestrian, Cyclist, etc.)
   - Position (x, y, z)
   - Velocity และ Heading
   - Track ID สำหรับ Tracking

---

### 3. Object Detection & Tracking Flow / Flow การตรวจจับและติดตามวัตถุ

```
┌─────────────────┐
│  Fused Sensor   │
│  Data           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  3D Object      │
│  Detection      │
│  (PointPillars/ │
│   CenterPoint)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Multi-Object   │
│  Tracking       │
│  (Kalman Filter/│
│   DeepSORT)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Motion         │
│  Prediction     │
│  (Trajectory)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Intent         │
│  Prediction     │
│  (Lane Change/  │
│   Turn/Stop)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Occupancy      │
│  Grid Map       │
│  Update         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **3D Detection / ตรวจจับ 3D**
   - ใช้ PointPillars, CenterPoint, BEVFormer
   - ตรวจจับวัตถุทุกประเภท
   - Output: 3D BBox, Class, Confidence

2. **Multi-Object Tracking / ติดตามหลายวัตถุ**
   - Kalman Filter สำหรับ State Estimation
   - Data Association (Hungarian Algorithm)
   - Track Lifecycle (Birth, Active, Death)

3. **Motion Prediction / ทำนายการเคลื่อนที่**
   - ทำนาย Trajectory 3-8 วินาทีข้างหน้า
   - ใช้ RNN/Transformer สำหรับ Prediction
   - คำนวณ Multiple Possible Trajectories

4. **Intent Prediction / ทำนายเจตนา**
   - ทำนายว่ารถจะเปลี่ยนเลน, เลี้ยว, หยุด
   - ทำนายพฤติกรรมคนเดินเท้า
   - ใช้ Context (Traffic Light, Crosswalk)

5. **Occupancy Grid / แผนที่ Occupancy**
   - อัปเดต Grid Map แสดง Free/Occupied
   - Probabilistic Representation
   - ใช้สำหรับ Path Planning

---

### 4. Path Planning Flow / Flow การวางแผนเส้นทาง

```
┌─────────────────┐
│  HD Map         │
│  Localization   │
│  (GPS/IMU/      │
│   Visual SLAM)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Global Route   │
│  Planning       │
│  (A* / Dijkstra)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Behavioral     │
│  Planning       │
│  (Lane Keep/    │
│   Change/Turn)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Local Path     │
│  Planning       │
│  (Lattice/RRT/  │
│   Optimization) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Trajectory     │
│  Optimization   │
│  (Smooth/Safe/  │
│   Comfortable)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Collision      │
│  Check &        │
│  Validation     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Localization / ระบุตำแหน่ง**
   - GPS + IMU + Visual Odometry
   - เทียบกับ HD Map (cm accuracy)
   - ทำงานได้แม้ GPS ไม่ดี

2. **Global Route / เส้นทางระดับ Global**
   - คำนวณเส้นทางจากต้นทางถึงปลายทาง
   - ใช้ A* หรือ Dijkstra
   - พิจารณาสภาพจราจร

3. **Behavioral Planning / วางแผนพฤติกรรม**
   - ตัดสินใจ: Keep Lane, Change Lane, Turn, Stop
   - ใช้ State Machine หรือ Decision Tree
   - พิจารณากฎจราจร

4. **Local Path Planning / วางแผนเส้นทางท้องถิ่น**
   - สร้าง Candidate Paths หลายเส้น
   - ใช้ Lattice Planner หรือ RRT
   - หลบสิ่งกีดขวาง

5. **Trajectory Optimization / ปรับแต่ง Trajectory**
   - Smooth: ไม่หักมุมกะทันหัน
   - Safe: ระยะห่างปลอดภัย
   - Comfortable: ลด Jerk สำหรับผู้โดยสาร

6. **Collision Check / ตรวจสอบการชน**
   - ตรวจสอบ Trajectory กับ Predicted Objects
   - ตรวจสอบ Static Obstacles
   - Abort ถ้าพบความเสี่ยง

---

### 5. Decision Making Flow / Flow การตัดสินใจ

```
┌─────────────────┐
│  Current        │
│  Situation      │
│  Assessment     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Traffic Rule   │
│  Compliance     │
│  (Speed/Sign/   │
│   Light)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Risk           │
│  Assessment     │
│  (Collision     │
│   Probability)  │
└────────┬────────┘
         │
    ┌────┴────────┐
    │    │        │
    ▼    ▼        ▼
┌────┐┌─────┐┌──────┐
│Low ││Med  ││High  │
│Risk││Risk ││Risk  │
└─┬──┘└──┬──┘└──┬───┘
  │      │      │
  │      │      └──► Emergency Stop
  │      └──► Cautious Mode
  └──► Normal Driving
         │
         ▼
┌─────────────────┐
│  Action         │
│  Selection      │
│  (Accelerate/   │
│   Brake/Steer)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send to        │
│  Vehicle        │
│  Control        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Situation Assessment / ประเมินสถานการณ์**
   - สรุป Objects รอบรถ
   - ระบุ Lane Position
   - ตรวจสอบสภาพถนน

2. **Traffic Rule Compliance / ปฏิบัติตามกฎจราจร**
   - ปฏิบัติตาม Speed Limit
   - หยุดที่ Stop Sign / Red Light
   - ให้ทางคนข้ามถนน

3. **Risk Assessment / ประเมินความเสี่ยง**
   - คำนวณ Time-to-Collision (TTC)
   - คำนวณ Distance to Objects
   - ประเมิน Collision Probability

4. **Action Selection / เลือก Action**
   - Low Risk: ขับปกติ
   - Medium Risk: ชะลอ, เตรียมพร้อม
   - High Risk: เบรกฉุกเฉิน / หลบ

5. **Send to Control / ส่งคำสั่ง**
   - ส่ง Desired Speed, Steering Angle
   - ส่งไปยัง Vehicle Control Module
   - Update Rate: 100Hz+

---

### 6. Vehicle Control Flow / Flow การควบคุมรถ

```
┌─────────────────┐
│  Desired        │
│  Trajectory     │
│  (Speed/Path)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Longitudinal   │
│  Control        │
│  (Throttle/     │
│   Brake)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Lateral        │
│  Control        │
│  (Steering)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Vehicle        │
│  Dynamics       │
│  Model          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Actuator       │
│  Command        │
│  (CAN Bus)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Feedback       │
│  Loop           │
│  (PID/MPC)      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Desired Trajectory / Trajectory ที่ต้องการ**
   - รับ Path และ Speed จาก Planning
   - Waypoints ทุก 0.1 วินาที
   - รวม Acceleration Profile

2. **Longitudinal Control / ควบคุมตามยาว**
   - ควบคุมคันเร่ง/เบรก
   - ใช้ PID หรือ MPC Controller
   - Maintain ระยะห่างจากรถข้างหน้า

3. **Lateral Control / ควบคุมตามขวาง**
   - ควบคุมพวงมาลัย
   - Stanley Controller / Pure Pursuit
   - ให้รถอยู่กลางเลน

4. **Vehicle Dynamics / พลศาสตร์รถ**
   - Bicycle Model / Full Vehicle Model
   - คำนึงถึง Tire Friction
   - ปรับตาม Road Condition

5. **Actuator Command / สั่งการ Actuator**
   - ส่งคำสั่งผ่าน CAN Bus
   - Throttle Position, Brake Pressure, Steering Angle
   - Redundant Communication

6. **Feedback Loop / ลูปป้อนกลับ**
   - อ่าน Actual Speed, Steering Angle
   - คำนวณ Error
   - ปรับ Control Input ทุก 10ms

---

### 7. V2X Communication Flow / Flow การสื่อสาร V2X

```
┌─────────────────┐
│  V2V            │
│  (Vehicle-to-   │
│   Vehicle)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  V2I            │
│  (Vehicle-to-   │
│   Infrastructure│
│   /Traffic Light)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  V2P            │
│  (Vehicle-to-   │
│   Pedestrian)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  V2N            │
│  (Vehicle-to-   │
│   Network/Cloud)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Message        │
│  Processing     │
│  & Validation   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Integrate      │
│  with Planning  │
│  Module         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **V2V / รถ-ต่อ-รถ**
   - รับตำแหน่งและความเร็วจากรถคันอื่น
   - แจ้งเตือนเมื่อรถข้างหน้าเบรกกะทันหัน
   - Cooperative Perception

2. **V2I / รถ-ต่อ-โครงสร้างพื้นฐาน**
   - รับ Signal Phase จากไฟจราจร
   - Green Light Optimal Speed Advisory
   - Road Work Zone Alert

3. **V2P / รถ-ต่อ-คนเดินเท้า**
   - รับตำแหน่งจากสมาร์ทโฟนคนเดินเท้า
   - แจ้งเตือนคนเดินเท้าใกล้
   - ช่วยตรวจจับในจุดบอด

4. **V2N / รถ-ต่อ-เครือข่าย**
   - รับข้อมูลสภาพจราจร Real-time
   - อัปเดต HD Map
   - Send Telemetry to Cloud

5. **Message Processing / ประมวลผลข้อความ**
   - ตรวจสอบ Message Authenticity
   - กรอง Invalid Messages
   - Prioritize ตาม Urgency

6. **Integrate with Planning / รวมกับ Planning**
   - ส่งข้อมูล V2X เข้า Planning Module
   - ปรับ Behavior ตาม V2X Data
   - เพิ่ม Awareness นอกเหนือ Sensor Range

---

### 8. Safety Monitor Flow / Flow การ Monitor ความปลอดภัย

```
┌─────────────────┐
│  System Health  │
│  Monitor        │
│  (CPU/GPU/Sensor│
│   /Network)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Redundancy     │
│  Check          │
│  (Dual System)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Safety         │
│  Envelope       │
│  Monitor        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Safe  │  │Unsafe│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Minimal Risk Condition
   │              (Safe Stop)
   ▼
┌─────────────────┐
│  Driver         │
│  Monitoring     │
│  (Attention/    │
│   Handover)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Event Data     │
│  Recorder       │
│  (Black Box)    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **System Health / สุขภาพระบบ**
   - ตรวจสอบ CPU/GPU Temperature และ Load
   - ตรวจสอบ Sensor Status (ทุกตัวทำงาน)
   - ตรวจสอบ Network Latency

2. **Redundancy Check / ตรวจสอบ Redundancy**
   - Dual Computer System ทำงานคู่กัน
   - เปรียบเทียบผลลัพธ์
   - Failover อัตโนมัติ

3. **Safety Envelope / ขอบเขตปลอดภัย**
   - ตรวจสอบ Speed Limit
   - ตรวจสอบ Lateral Acceleration
   - ตรวจสอบ Minimum Following Distance

4. **Minimal Risk Condition / สภาวะความเสี่ยงต่ำสุด**
   - เมื่อระบบพบปัญหา → ชะลอและจอดข้างทาง
   - เปิดไฟฉุกเฉิน
   - แจ้ง Remote Operator

5. **Driver Monitoring / ตรวจสอบผู้ขับ**
   - ตรวจจับสายตา (Eye Tracking)
   - ตรวจจับความง่วง
   - แจ้งเตือนให้พร้อม Takeover

6. **Event Data Recorder / บันทึกข้อมูลเหตุการณ์**
   - บันทึก Sensor Data ย้อนหลัง 30 วินาที
   - บันทึก Decision Logs
   - ใช้สำหรับ Post-incident Analysis

---

## 📝 Notes / หมายเหตุ

- **SAE Levels:** ระบบนี้ออกแบบสำหรับ Level 3-4 (Conditional/High Automation)
- **Functional Safety:** ปฏิบัติตาม ISO 26262 (ASIL-D สำหรับ Safety-critical)
- **SOTIF:** ปฏิบัติตาม ISO 21448 (Safety of the Intended Functionality)
- **Cybersecurity:** ปฏิบัติตาม ISO 21434 สำหรับ Automotive Cybersecurity
- **Simulation:** ทดสอบด้วย Simulation (CARLA, LGSVL) ก่อน Real-world Testing
- **Edge Cases:** สร้าง Scenario Library สำหรับ Edge Cases ที่พบยาก
- **OTA Updates:** รองรับ Over-the-Air Update สำหรับ Software
- **Latency:** End-to-end Latency จาก Perception ถึง Control ต้อง < 100ms
