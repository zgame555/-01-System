# AI/ML Platform Flow / Flow ระบบแพลตฟอร์ม AI/ML

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ AI/ML Platform ครอบคลุมกระบวนการตั้งแต่การนำเข้าข้อมูล การเตรียม Feature การฝึกโมเดล การประเมินผล การจัดการ Model Registry การ Deploy โมเดล การ Monitor และการทำ A/B Test

---

## 🔄 Core Flows / Flow หลัก

### 1. Data Ingestion Flow / Flow การนำเข้าข้อมูล

```
┌─────────────────┐
│  Data Source     │
│  Configuration   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Connect to     │
│  Data Sources   │
│  (DB/API/File/  │
│   Stream)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Schema         │
│  Validation     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Log Error & Quarantine
   │
   ▼
┌─────────────────┐
│  Data Quality   │
│  Check          │
│  (Null/Outlier/ │
│   Duplicate)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Transform &    │
│  Normalize      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Store in       │
│  Data Lake /    │
│  Feature Store  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Data    │
│  Catalog        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Data Source Configuration / การกำหนดแหล่งข้อมูล**
   - กำหนดแหล่งข้อมูล (Database, API, File Upload, Streaming)
   - ตั้งค่า Connection String และ Credentials
   - กำหนด Schedule สำหรับ Batch Ingestion

2. **Connect to Data Sources / เชื่อมต่อแหล่งข้อมูล**
   - สร้าง Connection ไปยังแหล่งข้อมูล
   - รองรับ Batch (CSV, Parquet, JSON) และ Streaming (Kafka, Kinesis)
   - จัดการ Retry เมื่อ Connection ล้มเหลว

3. **Schema Validation / ตรวจสอบ Schema**
   - ตรวจสอบ Data Type ของแต่ละ Column
   - ตรวจสอบ Required Fields
   - เทียบกับ Expected Schema ที่กำหนดไว้

4. **Data Quality Check / ตรวจสอบคุณภาพข้อมูล**
   - ตรวจสอบ Null Values, Outliers, Duplicates
   - คำนวณ Data Quality Score
   - สร้าง Data Quality Report

5. **Transform & Normalize / แปลงและทำให้เป็นมาตรฐาน**
   - แปลง Data Type ให้ตรงตาม Schema
   - Normalize ข้อมูลให้อยู่ในรูปแบบเดียวกัน
   - Encrypt ข้อมูลที่เป็น PII (Personally Identifiable Information)

6. **Store in Data Lake / จัดเก็บใน Data Lake**
   - บันทึกข้อมูลลง Data Lake (S3, GCS, ADLS)
   - แบ่ง Partition ตามวันที่/ประเภท
   - อัปเดต Data Catalog สำหรับการค้นหา

---

### 2. Feature Engineering Flow / Flow การสร้าง Feature

```
┌─────────────────┐
│  Raw Data       │
│  Selection      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Exploratory    │
│  Data Analysis  │
│  (EDA)          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Feature        │
│  Definition     │
│  (Transform/    │
│   Aggregate)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Feature        │
│  Computation    │
│  (Spark/Pandas) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Feature        │
│  Validation     │
│  (Distribution/ │
│   Correlation)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Register in    │
│  Feature Store  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Version &      │
│  Documentation  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Raw Data Selection / เลือกข้อมูลดิบ**
   - เลือก Dataset จาก Data Lake
   - กำหนดช่วงเวลาของข้อมูล
   - Sample ข้อมูลสำหรับ EDA

2. **Exploratory Data Analysis / การวิเคราะห์ข้อมูลเชิงสำรวจ**
   - วิเคราะห์ Distribution ของแต่ละ Feature
   - ตรวจสอบ Correlation ระหว่าง Features
   - ระบุ Missing Values และ Outliers

3. **Feature Definition / นิยาม Feature**
   - กำหนด Feature Transformation (Log, Scaling, Encoding)
   - สร้าง Aggregation Features (Sum, Mean, Count)
   - สร้าง Time-based Features (Lag, Rolling Window)

4. **Feature Computation / คำนวณ Feature**
   - รัน Pipeline ด้วย Spark หรือ Pandas
   - รองรับ Batch และ Real-time Computation
   - จัดการ Large-scale Data ด้วย Distributed Computing

5. **Feature Validation / ตรวจสอบ Feature**
   - ตรวจสอบ Distribution ว่าสมเหตุสมผล
   - ตรวจสอบ Feature Importance
   - ทดสอบ Data Leakage

6. **Register in Feature Store / ลงทะเบียนใน Feature Store**
   - บันทึก Feature Definition และ Metadata
   - กำหนด Version ของ Feature Set
   - สร้าง Documentation สำหรับทีม

---

### 3. Model Training Flow / Flow การฝึกโมเดล

```
┌─────────────────┐
│  Experiment     │
│  Setup          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Data Split     │
│  (Train/Val/    │
│   Test)         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Algorithm      │
│  Selection      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Hyperparameter │
│  Tuning         │
│  (Grid/Bayesian)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Model Training │
│  (GPU/CPU       │
│   Cluster)      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Conv- │  │Not   │
│erged │  │Conv. │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Adjust & Retrain
   │
   ▼
┌─────────────────┐
│  Log Metrics    │
│  & Artifacts    │
│  (MLflow)       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Experiment Setup / ตั้งค่า Experiment**
   - สร้าง Experiment ใน MLflow/W&B
   - กำหนด Objective (Classification, Regression, etc.)
   - เลือก Feature Set จาก Feature Store

2. **Data Split / แบ่งข้อมูล**
   - แบ่งข้อมูลเป็น Train (70%), Validation (15%), Test (15%)
   - ใช้ Stratified Split สำหรับ Imbalanced Data
   - ตรวจสอบไม่ให้เกิด Data Leakage

3. **Algorithm Selection / เลือก Algorithm**
   - เลือก Algorithm ที่เหมาะสม (XGBoost, Neural Network, etc.)
   - พิจารณา Trade-off ระหว่าง Accuracy และ Interpretability
   - ทดสอบ Baseline Model ก่อน

4. **Hyperparameter Tuning / ปรับแต่ง Hyperparameter**
   - ใช้ Grid Search, Random Search หรือ Bayesian Optimization
   - กำหนด Search Space สำหรับแต่ละ Hyperparameter
   - รัน Cross-Validation

5. **Model Training / ฝึกโมเดล**
   - ฝึกโมเดลบน GPU/CPU Cluster
   - ติดตาม Training Loss และ Validation Loss
   - Early Stopping เมื่อ Validation Loss ไม่ลดลง

6. **Log Metrics & Artifacts / บันทึก Metrics และ Artifacts**
   - บันทึก Metrics (Accuracy, F1, AUC) ลง MLflow
   - บันทึก Model Artifacts (Weights, Config)
   - บันทึก Training Parameters ทั้งหมด

---

### 4. Model Evaluation Flow / Flow การประเมินโมเดล

```
┌─────────────────┐
│  Load Trained   │
│  Model          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Test Set       │
│  Prediction     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Compute        │
│  Metrics        │
│  (Accuracy/F1/  │
│   AUC/RMSE)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Bias &         │
│  Fairness       │
│  Analysis       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Explainability │
│  (SHAP/LIME)    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Iterate & Retrain
   ▼
┌─────────────────┐
│  Generate       │
│  Evaluation     │
│  Report         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Load Trained Model / โหลดโมเดลที่ฝึกแล้ว**
   - โหลด Model Artifacts จาก MLflow
   - ตรวจสอบ Model Version และ Configuration
   - เตรียม Test Dataset

2. **Test Set Prediction / ทำนายด้วย Test Set**
   - รัน Inference บน Test Set
   - บันทึก Predictions และ Probabilities
   - วัดเวลา Inference (Latency)

3. **Compute Metrics / คำนวณ Metrics**
   - คำนวณ Accuracy, Precision, Recall, F1-Score
   - สร้าง Confusion Matrix
   - คำนวณ AUC-ROC สำหรับ Classification

4. **Bias & Fairness Analysis / วิเคราะห์อคติและความเป็นธรรม**
   - ตรวจสอบ Bias ตาม Demographic Groups
   - คำนวณ Fairness Metrics (Equal Opportunity, Demographic Parity)
   - ระบุ Protected Attributes ที่อาจมีปัญหา

5. **Explainability / อธิบายผลลัพธ์**
   - ใช้ SHAP Values อธิบาย Feature Importance
   - ใช้ LIME สำหรับ Local Explanation
   - สร้าง Feature Importance Plot

6. **Generate Evaluation Report / สร้างรายงานประเมิน**
   - สรุปผลลัพธ์ทั้งหมดในรายงาน
   - เปรียบเทียบกับ Baseline Model
   - แนะนำ Next Steps (Deploy หรือ Iterate)

---

### 5. Model Registry Flow / Flow การจัดการ Model Registry

```
┌─────────────────┐
│  Model          │
│  Registration   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Version        │
│  Assignment     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Stage          │
│  Transition     │
│  (None ► Staging│
│   ► Production) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Approval       │
│  Workflow       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Appro-│  │Rejec-│
│ved   │  │ted   │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Return to Development
   ▼
┌─────────────────┐
│  Artifact       │
│  Storage        │
│  (S3/GCS)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Lineage        │
│  Tracking       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Model Registration / ลงทะเบียนโมเดล**
   - ลงทะเบียนโมเดลใน Registry (MLflow Model Registry)
   - บันทึก Model Name, Description, Tags
   - แนบ Training Experiment Reference

2. **Version Assignment / กำหนดเวอร์ชัน**
   - กำหนด Version Number อัตโนมัติ
   - บันทึก Metadata (Dataset Version, Feature Set Version)
   - แนบ Evaluation Metrics

3. **Stage Transition / เปลี่ยน Stage**
   - เปลี่ยน Stage จาก None → Staging → Production
   - ต้องผ่าน Approval ก่อนเลื่อน Stage
   - Archive Model เก่าเมื่อมี Version ใหม่

4. **Approval Workflow / กระบวนการอนุมัติ**
   - ML Engineer Review ผลลัพธ์และ Code
   - Data Scientist ตรวจสอบ Methodology
   - Business Owner อนุมัติ Business Impact

5. **Artifact Storage / จัดเก็บ Artifact**
   - บันทึก Model Weights, Config, Preprocessing Pipeline
   - จัดเก็บใน Object Storage (S3/GCS)
   - รองรับ Multi-format (ONNX, TensorFlow SavedModel, PyTorch)

6. **Lineage Tracking / ติดตาม Lineage**
   - บันทึก Data Lineage (ข้อมูลมาจากไหน)
   - บันทึก Code Version (Git Commit)
   - บันทึก Environment (Dependencies, Docker Image)

---

### 6. Model Deployment Flow / Flow การ Deploy โมเดล

```
┌─────────────────┐
│  Select Model   │
│  from Registry  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Build Serving  │
│  Container      │
│  (Docker)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Deploy to      │
│  Serving Infra  │
│  (K8s/Lambda/   │
│   SageMaker)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Health Check   │
│  & Smoke Test   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Rollback
   ▼
┌─────────────────┐
│  Traffic        │
│  Routing        │
│  (Canary/Blue-  │
│   Green)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  API Endpoint   │
│  Ready          │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Select Model from Registry / เลือกโมเดลจาก Registry**
   - เลือก Model Version ที่ได้รับอนุมัติ
   - ตรวจสอบ Stage เป็น Production
   - ดาวน์โหลด Artifacts

2. **Build Serving Container / สร้าง Container สำหรับ Serving**
   - สร้าง Docker Image พร้อม Model และ Dependencies
   - รวม Preprocessing Pipeline ไว้ด้วย
   - Optimize สำหรับ Inference (TensorRT, ONNX Runtime)

3. **Deploy to Serving Infrastructure / Deploy ไปยัง Infrastructure**
   - Deploy บน Kubernetes, AWS SageMaker หรือ Lambda
   - กำหนด Resource (CPU/GPU, Memory)
   - ตั้งค่า Auto-scaling

4. **Health Check & Smoke Test / ตรวจสอบสุขภาพ**
   - ตรวจสอบ Endpoint พร้อมทำงาน
   - ส่ง Sample Request เพื่อตรวจสอบ
   - ตรวจสอบ Latency อยู่ในเกณฑ์

5. **Traffic Routing / จัดการ Traffic**
   - ใช้ Canary Deployment (เริ่มจาก 5% traffic)
   - ค่อยๆ เพิ่ม Traffic ถ้าผลลัพธ์ดี
   - Rollback อัตโนมัติถ้า Error Rate สูง

6. **API Endpoint Ready / Endpoint พร้อมใช้งาน**
   - เปิดให้ Client เรียกใช้ผ่าน REST/gRPC
   - สร้าง API Documentation
   - กำหนด Rate Limiting และ Authentication

---

### 7. Model Monitoring Flow / Flow การ Monitor โมเดล

```
┌─────────────────┐
│  Collect        │
│  Prediction     │
│  Logs           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Data Drift     │
│  Detection      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Model          │
│  Performance    │
│  Tracking       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Concept Drift  │
│  Detection      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Stable│  │Drift │
│      │  │Detect│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Trigger Retraining
   ▼
┌─────────────────┐
│  Dashboard &    │
│  Alerting       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Collect Prediction Logs / เก็บ Log การทำนาย**
   - บันทึก Input Features, Predictions, Latency
   - จัดเก็บ Ground Truth เมื่อได้รับ Feedback
   - บันทึก Request Metadata (User, Timestamp)

2. **Data Drift Detection / ตรวจจับ Data Drift**
   - เปรียบเทียบ Distribution ของ Input กับ Training Data
   - ใช้ Statistical Tests (KS Test, PSI)
   - แจ้งเตือนเมื่อ Drift เกินค่า Threshold

3. **Model Performance Tracking / ติดตาม Performance**
   - คำนวณ Metrics จริงเมื่อได้ Ground Truth
   - เปรียบเทียบกับ Baseline Performance
   - ติดตาม Trend ของ Performance ตามเวลา

4. **Concept Drift Detection / ตรวจจับ Concept Drift**
   - ตรวจสอบว่า Relationship ระหว่าง Feature กับ Target เปลี่ยนไปหรือไม่
   - ใช้ Statistical Tests และ Sliding Window
   - ระบุ Feature ที่ Drift

5. **Dashboard & Alerting / Dashboard และการแจ้งเตือน**
   - แสดง Real-time Metrics บน Dashboard (Grafana)
   - ตั้งค่า Alert เมื่อ Performance ลดลง
   - แจ้งเตือนทีมผ่าน Slack/Email

6. **Trigger Retraining / เรียก Retraining**
   - สั่ง Retrain อัตโนมัติเมื่อตรวจพบ Drift
   - ใช้ข้อมูลล่าสุดในการ Retrain
   - เปรียบเทียบ New Model กับ Current Model

---

### 8. A/B Testing Flow / Flow การทดสอบ A/B

```
┌─────────────────┐
│  Experiment     │
│  Design         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define         │
│  Variants       │
│  (Control/      │
│   Treatment)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Traffic        │
│  Allocation     │
│  (50/50 or      │
│   Custom)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Run            │
│  Experiment     │
│  (Collect Data) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Statistical    │
│  Analysis       │
│  (t-test/       │
│   Chi-square)   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Signif│  │Not   │
│icant │  │Signif│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Extend or Stop
   ▼
┌─────────────────┐
│  Roll Out       │
│  Winner         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Experiment Design / ออกแบบ Experiment**
   - กำหนด Hypothesis (โมเดลใหม่ดีกว่าโมเดลเก่า)
   - กำหนด Primary Metric (CTR, Conversion, Revenue)
   - คำนวณ Sample Size ที่ต้องการ

2. **Define Variants / กำหนด Variant**
   - ตั้งค่า Control (โมเดลปัจจุบัน)
   - ตั้งค่า Treatment (โมเดลใหม่)
   - สร้าง Feature Flag สำหรับควบคุม

3. **Traffic Allocation / จัดสรร Traffic**
   - แบ่ง Traffic ตาม Ratio ที่กำหนด
   - ใช้ Consistent Hashing เพื่อให้ User ได้ Variant เดิม
   - Gradual Rollout เริ่มจาก Traffic น้อย

4. **Run Experiment / รัน Experiment**
   - เก็บข้อมูล Predictions และ Outcomes
   - ตรวจสอบ Data Quality ระหว่างทดสอบ
   - Monitor สำหรับ Guardrail Metrics

5. **Statistical Analysis / วิเคราะห์ทางสถิติ**
   - ทดสอบ Statistical Significance (p-value < 0.05)
   - คำนวณ Confidence Interval
   - ตรวจสอบ Practical Significance (Effect Size)

6. **Roll Out Winner / เลือก Variant ที่ชนะ**
   - Deploy Winner Model เป็น Production
   - Archive Experiment Results
   - สร้าง Post-experiment Report

---

## 📝 Notes / หมายเหตุ

- **Data Governance:** ข้อมูลทั้งหมดต้องผ่านการตรวจสอบ Privacy และ Compliance ก่อนนำมาใช้
- **Reproducibility:** ทุก Experiment ต้อง Reproducible โดยการบันทึก Environment, Data Version, Code Version
- **Cost Management:** ใช้ Spot Instances สำหรับ Training เพื่อลดค่าใช้จ่าย GPU
- **Model Governance:** ทุกโมเดลที่ Deploy ต้องผ่าน Review และ Approval
- **Security:** Model Endpoint ต้องมี Authentication และ Rate Limiting
- **Automation:** ใช้ CI/CD Pipeline สำหรับ Model Training และ Deployment (MLOps)
- **Collaboration:** ใช้ Feature Store เพื่อให้ทีมสามารถแชร์ Feature ได้
