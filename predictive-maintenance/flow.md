# Predictive Maintenance System Flow / Flow ระบบบำรุงรักษาเชิงพยากรณ์

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ Predictive Maintenance ครอบคลุมกระบวนการสำคัญตั้งแต่การเก็บข้อมูลเซ็นเซอร์, ตรวจจับความผิดปกติ, พยากรณ์การเสียหาย, สร้าง Work Order, วางแผนอะไหล่, ดำเนินการซ่อม และการวิเคราะห์

---

## 🔄 Core Flows / Flow หลัก

### 1. Sensor Data Collection Flow / Flow การเก็บข้อมูลเซ็นเซอร์

```
┌─────────────────┐
│  IoT Sensors    │
│  on Equipment   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Edge Gateway   │
│  Pre-process    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Stream to      │
│  Cloud/Platform │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Store in       │
│  Time-series DB │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Real-time      │
│  Dashboard      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Feed to ML     │
│  Pipeline       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **IoT Sensors / เซ็นเซอร์**
   - Vibration Sensor (แรงสั่นสะเทือน)
   - Temperature Sensor (อุณหภูมิ)
   - Pressure Sensor (ความดัน)
   - Current/Power Sensor (กระแสไฟฟ้า)
   - Acoustic Sensor (เสียง)

2. **Edge Gateway / ประมวลผลที่ Edge**
   - กรอง Noise จากข้อมูลดิบ
   - Downsample ข้อมูลความถี่สูง
   - Buffer เมื่อ Network ขาด
   - Edge Analytics (Threshold Alert)

3. **Stream / ส่งข้อมูล**
   - MQTT / OPC-UA Protocol
   - Kafka / AWS IoT Core
   - Batch + Stream Processing

4. **Store / จัดเก็บ**
   - Time-series DB (InfluxDB, TimescaleDB)
   - Data Lake สำหรับ Historical
   - Retention: Raw 30 วัน, Aggregated 5 ปี

5. **Dashboard / แดชบอร์ด**
   - Real-time Equipment Status
   - Sensor Value Trends
   - Alert History

6. **ML Pipeline / ส่งเข้า ML**
   - Feature Engineering
   - Training Data Preparation
   - Model Inference

---

### 2. Anomaly Detection Flow / Flow ตรวจจับความผิดปกติ

```
┌─────────────────┐
│  Incoming       │
│  Sensor Data    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Statistical    │
│  Analysis       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  ML Model       │
│  Inference      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Normal│  │Anomaly   │
│      │  │Detected  │
└──────┘  └──┬───────┘
             │
             ▼
┌─────────────────┐
│  Classify       │
│  Anomaly Type   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Alert &        │
│  Notification   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Incoming Data / ข้อมูลเข้ามา**
   - Continuous Stream จาก Sensors
   - Sampling Rate: 1 Hz - 10 kHz

2. **Statistical Analysis / วิเคราะห์ทางสถิติ**
   - Moving Average & Standard Deviation
   - Control Charts (UCL, LCL)
   - FFT (Fast Fourier Transform) สำหรับ Vibration

3. **ML Inference / วิเคราะห์ด้วย ML**
   - Isolation Forest / Autoencoder
   - LSTM สำหรับ Time-series
   - Ensemble Methods

4. **Anomaly Classification / จำแนกความผิดปกติ**
   - Bearing Wear
   - Imbalance / Misalignment
   - Overheating
   - Electrical Issue

5. **Alert / แจ้งเตือน**
   - Severity: Warning, Critical
   - แจ้งผ่าน CMMS/Email/SMS
   - แสดงบน Dashboard พร้อม Root Cause

---

### 3. Failure Prediction Flow / Flow พยากรณ์การเสียหาย

```
┌─────────────────┐
│  Historical     │
│  Failure Data   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Feature        │
│  Engineering    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Train ML Model │
│  (RUL/Survival) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Predict RUL    │
│  (Remaining     │
│   Useful Life)  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│RUL > │  │RUL <     │
│30days│  │30 days   │
└──────┘  └──┬───────┘
             │
             └──► Schedule Maintenance
```

**ขั้นตอนการทำงาน:**

1. **Historical Data / ข้อมูลประวัติ**
   - Failure Records (เมื่อไร, อะไรเสีย, ทำไม)
   - Maintenance Records
   - Sensor Data ก่อนเสียหาย

2. **Feature Engineering / สร้าง Features**
   - Rolling Statistics (Mean, Max, Std)
   - Frequency Domain Features
   - Time Since Last Maintenance
   - Operating Hours

3. **Train Model / ฝึก Model**
   - RUL Prediction (Regression)
   - Survival Analysis (Weibull, Cox)
   - Classification (Fail/Not in X days)

4. **Predict RUL / พยากรณ์ RUL**
   - คำนวณ Remaining Useful Life
   - Confidence Interval
   - Update ทุก 24 ชั่วโมง

5. **Schedule / วางแผนซ่อม**
   - RUL < 30 วัน: Plan Maintenance
   - RUL < 7 วัน: Urgent
   - RUL < 1 วัน: Emergency Stop
   - Optimize Maintenance Window

---

### 4. Work Order Generation Flow / Flow สร้าง Work Order

```
┌─────────────────┐
│  Prediction     │
│  Alert          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auto-generate  │
│  Work Order     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Include        │
│  Diagnosis &    │
│  Recommendation │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign to      │
│  Technician     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Schedule       │
│  Maintenance    │
│  Window         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Approve &      │
│  Dispatch       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Alert / แจ้งเตือน**
   - ระบบ Prediction ส่ง Alert
   - ระบุ Equipment, Component, Severity

2. **Generate WO / สร้าง Work Order**
   - Auto-create ใน CMMS
   - ระบุ Priority (RUL-based)
   - แนบ Sensor Data & Diagnosis

3. **Diagnosis / วินิจฉัย**
   - แนะนำ Root Cause ที่น่าจะเป็น
   - แนะนำขั้นตอนการซ่อม
   - แนะนำอะไหล่ที่ต้องใช้

4. **Assign / มอบหมาย**
   - เลือก Technician ตามทักษะ
   - ตรวจสอบ Availability
   - แจ้งผ่าน Mobile App

5. **Schedule / จัดตาราง**
   - หาช่วงเวลาที่ Production หยุด
   - Minimize Downtime Impact
   - Coordinate กับ Production Planning

6. **Approve / อนุมัติ**
   - Supervisor อนุมัติ
   - Dispatch Work Order
   - แจ้ง Parts Availability

---

### 5. Parts Planning Flow / Flow วางแผนอะไหล่

```
┌─────────────────┐
│  Predict Parts  │
│  Demand         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Parts    │
│  Inventory      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│In    │  │Out of    │
│Stock │  │Stock     │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Urgent PO
   ▼
┌─────────────────┐
│  Reserve Parts  │
│  for WO         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Kit Parts for  │
│  Technician     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update         │
│  Safety Stock   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Predict Demand / พยากรณ์ความต้องการ**
   - คำนวณจาก Predicted Failures
   - Historical Parts Usage
   - Lead Time Consideration

2. **Check Inventory / ตรวจสต็อก**
   - ตรวจ On-hand Quantity
   - ตรวจ Reserved Quantity
   - ตรวจ On-order Quantity

3. **Procurement / จัดซื้อ**
   - ถ้าไม่พอ ► สร้าง Purchase Requisition
   - Urgent PO สำหรับ Critical Parts
   - Blanket PO สำหรับ Common Parts

4. **Reserve / จอง**
   - จองอะไหล่ไว้สำหรับ Work Order
   - ป้องกันไม่ให้ใช้ไปกับงานอื่น

5. **Kit / เตรียมชุดอะไหล่**
   - รวมอะไหล่ทั้งหมดที่ต้องใช้
   - เตรียม Tooling
   - ส่งไปยังจุดซ่อม

6. **Update Safety Stock / ปรับ Safety Stock**
   - ปรับ Min/Max Level ตาม Prediction
   - Critical Parts: เก็บ Safety Stock สูง
   - ทบทวนทุกไตรมาส

---

### 6. Maintenance Execution Flow / Flow การดำเนินการซ่อมบำรุง

```
┌─────────────────┐
│  Technician     │
│  Receives WO    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Lockout/       │
│  Tagout (LOTO)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Diagnose &     │
│  Inspect        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Perform        │
│  Repair /       │
│  Replace        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Test & Verify  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Additional Repair
   ▼
┌─────────────────┐
│  Return to      │
│  Service        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Close WO &     │
│  Record Data    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Receive WO / รับ Work Order**
   - Technician เปิด WO บน Mobile App
   - ดู Diagnosis & Parts Required
   - ยืนยันรับงาน

2. **LOTO / ล็อคเครื่อง**
   - Lockout/Tagout ตามมาตรฐานความปลอดภัย
   - ตรวจสอบ Zero Energy
   - บันทึก LOTO Record

3. **Diagnose / วินิจฉัย**
   - ตรวจสอบจริงเทียบกับ Prediction
   - ยืนยัน Root Cause
   - ระบุงานเพิ่มเติม (ถ้ามี)

4. **Repair / ซ่อม**
   - เปลี่ยนอะไหล่
   - ปรับแต่ง (Alignment, Calibration)
   - บันทึกสิ่งที่ทำ

5. **Test / ทดสอบ**
   - ทดสอบการทำงาน
   - ตรวจค่าเซ็นเซอร์กลับปกติ
   - รัน Test Production

6. **Return to Service / กลับเดินเครื่อง**
   - ถอด LOTO
   - เปิดเครื่องเดินปกติ
   - Monitor 24 ชม.แรก

7. **Close WO / ปิด Work Order**
   - บันทึก Actual Time, Parts Used
   - อัปเดต Equipment History
   - Feedback ไปยัง ML Model

---

### 7. Analytics & Improvement Flow / Flow วิเคราะห์และปรับปรุง

```
┌─────────────────┐
│  Collect        │
│  Maintenance    │
│  Data           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  KPIs           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Model          │
│  Performance    │
│  Evaluation     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Cost-Benefit   │
│  Analysis       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Retrain Model  │
│  (if needed)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Continuous     │
│  Improvement    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Collect Data / เก็บข้อมูล**
   - Actual Failures vs Predicted
   - Maintenance Duration
   - Parts Used & Cost
   - Downtime Hours

2. **KPIs / ตัวชี้วัด**
   - MTBF (Mean Time Between Failures)
   - MTTR (Mean Time to Repair)
   - Unplanned Downtime Reduction %
   - Prediction Accuracy (Precision/Recall)

3. **Model Evaluation / ประเมิน Model**
   - Precision: กี่ % ที่ Predict ว่าเสียแล้วเสียจริง
   - Recall: กี่ % ที่เสียแล้ว Model ตรวจจับได้
   - False Positive Rate

4. **Cost-Benefit / วิเคราะห์ต้นทุน-ผลประโยชน์**
   - Savings = Avoided Downtime × Cost/Hour
   - ROI = (Savings - PdM System Cost) / PdM Cost
   - Comparison: Reactive vs Preventive vs Predictive

5. **Retrain / ฝึก Model ใหม่**
   - เพิ่มข้อมูล Failure ใหม่
   - ปรับ Features
   - A/B Test Model Versions

6. **Improvement / ปรับปรุง**
   - ขยายไป Equipment อื่น
   - เพิ่ม Sensor Types
   - ปรับ Maintenance Strategy

---

## 📝 Notes / หมายเหตุ

### Error Handling / การจัดการข้อผิดพลาด

- Sensor Failure: ตรวจจับ Sensor ที่หยุดส่งข้อมูล
- False Positive: ลด Alert Fatigue ด้วย Threshold Tuning
- Model Drift: ตรวจจับเมื่อ Model Performance ลดลง
- Network Loss: Edge Buffer + Auto-sync

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- Edge Computing สำหรับ Real-time Anomaly Detection
- Batch Inference สำหรับ RUL Prediction (ทุก 24 ชม.)
- Time-series Compression สำหรับ Historical Data
- Model Optimization (ONNX, TensorRT)

### Security Considerations / ข้อควรพิจารณาด้านความปลอดภัย

- OT/IT Network Segmentation
- Encrypted MQTT Communication
- Access Control สำหรับ Equipment Data
- Firmware Security สำหรับ IoT Devices

### Integration Points / จุดเชื่อมต่อ

- IoT Platform: AWS IoT, Azure IoT Hub, ThingWorx
- CMMS: SAP PM, Maximo, UpKeep
- SCADA/PLC: OPC-UA, Modbus
- ERP: SAP, Oracle (Work Orders, Parts)
- ML Platform: MLflow, SageMaker, Vertex AI

---

**Last Updated:** February 24, 2026
