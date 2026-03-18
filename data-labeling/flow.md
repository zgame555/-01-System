# Data Labeling System Flow / Flow ระบบติดป้ายกำกับข้อมูล

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ Data Labeling ครอบคลุมกระบวนการตั้งแต่การตั้งค่าโปรเจค การกระจายงาน การติดป้ายกำกับ (Image/Text/Audio) การควบคุมคุณภาพ Consensus, Export, Active Learning และการจัดการ Workforce

---

## 🔄 Core Flows / Flow หลัก

### 1. Project Setup Flow / Flow การตั้งค่าโปรเจค

```
┌─────────────────┐
│  Create Project │
│  (Name/Type)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define Label   │
│  Schema         │
│  (Classes/Tags/ │
│   Relations)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Configure      │
│  Annotation     │
│  Interface      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Upload Data    │
│  (Images/Texts/ │
│   Audio)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create         │
│  Guidelines     │
│  Document       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Quality    │
│  Parameters     │
│  (Overlap/      │
│   Agreement)    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Project / สร้างโปรเจค**
   - กำหนดชื่อโปรเจคและประเภท (Image, Text, Audio, Video)
   - เลือก Annotation Type (Classification, BBox, Segmentation, NER)
   - กำหนด Deadline และ Budget

2. **Define Label Schema / กำหนด Schema**
   - สร้าง Label Classes (เช่น "Cat", "Dog", "Car")
   - กำหนด Taxonomy แบบ Hierarchical
   - กำหนด Relationship Labels (ถ้ามี)

3. **Configure Interface / ตั้งค่า UI**
   - ออกแบบ Annotation Interface
   - กำหนด Hotkeys สำหรับ Labeler
   - ตั้งค่า Zoom, Pan สำหรับ Image

4. **Upload Data / อัปโหลดข้อมูล**
   - อัปโหลด Dataset (Images, Texts, Audio Files)
   - แบ่ง Dataset เป็น Batches
   - ตรวจสอบ Format และคุณภาพ

5. **Create Guidelines / สร้างคู่มือ**
   - เขียนคู่มือการติดป้ายกำกับโดยละเอียด
   - ให้ตัวอย่างที่ดีและไม่ดี
   - กำหนด Edge Cases

6. **Set Quality Parameters / กำหนดพารามิเตอร์คุณภาพ**
   - กำหนด Overlap (จำนวน Annotators ต่อ Item)
   - กำหนด Agreement Threshold
   - กำหนด Quality Check Frequency

---

### 2. Task Distribution Flow / Flow การกระจายงาน

```
┌─────────────────┐
│  Data Pool      │
│  (Unlabeled)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Priority       │
│  Assignment     │
│  (FIFO/Active   │
│   Learning)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Skill-Based    │
│  Routing        │
│  (Match         │
│   Annotator)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Batch          │
│  Creation       │
│  (N items/batch)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign to      │
│  Annotator      │
│  Queue          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify         │
│  Annotator      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Data Pool / แหล่งข้อมูล**
   - จัดการ Pool ของข้อมูลที่ยังไม่ได้ Label
   - ติดตาม Status (Unlabeled, In-progress, Completed)
   - Prioritize ข้อมูลที่สำคัญ

2. **Priority Assignment / จัดลำดับความสำคัญ**
   - FIFO (First In First Out) สำหรับ Standard
   - Active Learning Priority สำหรับ ML-driven
   - Manual Priority Override

3. **Skill-Based Routing / Route ตามทักษะ**
   - จับคู่ Task กับ Annotator ที่มีทักษะเหมาะสม
   - พิจารณา Language, Domain Expertise
   - กระจายงานอย่างเท่าเทียม

4. **Batch Creation / สร้าง Batch**
   - แบ่งงานเป็น Batch (เช่น 50 items/batch)
   - รวม Gold Standard Items สำหรับ Quality Check
   - จัด Batch ให้ Diverse

5. **Assign to Queue / กำหนดไปยัง Queue**
   - ส่งงานเข้า Queue ของ Annotator
   - จัดการ Workload Balance
   - ตั้งค่า Deadline ต่อ Batch

6. **Notify / แจ้งเตือน**
   - แจ้งเตือน Annotator เมื่อมีงานใหม่
   - แสดง Estimated Time
   - แจ้ง Urgency Level

---

### 3. Labeling Flow (Image/Text/Audio) / Flow การติดป้ายกำกับ

```
┌─────────────────┐
│  Open           │
│  Annotation     │
│  Interface      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Load Data Item │
│  & Guidelines   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Annotate       │
│  (Draw/Tag/     │
│   Transcribe)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Pre-annotation │
│  Assist         │
│  (ML Suggest)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review &       │
│  Adjust         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Submit         │
│  Annotation     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auto-save &    │
│  Progress       │
│  Update         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Open Interface / เปิด Interface**
   - เปิดหน้า Annotation Interface
   - โหลด Tool ตามประเภทงาน (Bbox, Polygon, NER, Transcription)
   - แสดง Guidelines

2. **Load Data Item / โหลดข้อมูล**
   - โหลดภาพ/ข้อความ/เสียงที่ต้อง Label
   - แสดง Context Information
   - แสดง Pre-annotation (ถ้ามี)

3. **Annotate / ติดป้ายกำกับ**
   - Image: วาด Bounding Box, Polygon, Segmentation Mask
   - Text: เลือก Span สำหรับ NER, จำแนกประเภท
   - Audio: Transcribe, Segment, Tag Speaker

4. **Pre-annotation Assist / ช่วยเหลือจาก ML**
   - แสดง ML-suggested Annotations
   - Annotator แก้ไขหรือยืนยัน
   - ลดเวลาการ Annotate ลง 50-70%

5. **Review & Adjust / ตรวจสอบและปรับ**
   - Annotator ตรวจสอบงานของตัวเอง
   - แก้ไข Annotation ที่ไม่ถูกต้อง
   - เพิ่ม Comment หรือ Flag ข้อมูลที่มีปัญหา

6. **Submit / ส่งงาน**
   - ส่ง Annotation เข้าระบบ
   - Auto-save ทุกการเปลี่ยนแปลง
   - อัปเดต Progress Bar

---

### 4. Quality Control Flow / Flow การควบคุมคุณภาพ

```
┌─────────────────┐
│  Submitted      │
│  Annotations    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Gold Standard  │
│  Check          │
│  (Pre-labeled   │
│   Test Items)   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Re-training / Warning
   ▼
┌─────────────────┐
│  Reviewer       │
│  Inspection     │
│  (Sample-based) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Inter-Annotator│
│  Agreement      │
│  (Cohen's Kappa/│
│   Fleiss' Kappa)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Quality        │
│  Score          │
│  Computation    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Accept /       │
│  Reject /       │
│  Rework         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Gold Standard Check / ตรวจสอบด้วย Gold Standard**
   - แทรก Pre-labeled Items ใน Batch
   - เปรียบเทียบ Annotation กับ Ground Truth
   - คำนวณ Accuracy ของ Annotator

2. **Reviewer Inspection / การตรวจสอบโดย Reviewer**
   - สุ่มตรวจ Annotations (เช่น 10% ของ Batch)
   - Reviewer ให้คะแนนคุณภาพ
   - ระบุ Common Mistakes

3. **Inter-Annotator Agreement / ความสอดคล้องระหว่าง Annotators**
   - คำนวณ Cohen's Kappa (2 Annotators)
   - คำนวณ Fleiss' Kappa (Multiple Annotators)
   - กำหนด Threshold (เช่น Kappa > 0.7)

4. **Quality Score / คะแนนคุณภาพ**
   - คำนวณ Overall Quality Score ต่อ Annotator
   - ติดตาม Trend คุณภาพตามเวลา
   - สร้าง Leaderboard

5. **Accept / Reject / Rework**
   - Accept: คุณภาพผ่านเกณฑ์
   - Reject: ไม่ผ่าน ต้อง Rework
   - Rework: ส่งกลับให้แก้ไข

---

### 5. Consensus Flow / Flow การหา Consensus

```
┌─────────────────┐
│  Multiple       │
│  Annotations    │
│  (Same Item)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Agreement      │
│  Calculation    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Agree │  │Dis-  │
│      │  │agree │
└──┬───┘  └──┬───┘
   │         │
   │         ▼
   │    ┌─────────────────┐
   │    │  Adjudication   │
   │    │  by Expert      │
   │    └────────┬────────┘
   │             │
   └──────┬──────┘
          ▼
┌─────────────────┐
│  Merge          │
│  Annotations    │
│  (Majority Vote/│
│   Union/Expert) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Final          │
│  Ground Truth   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Multiple Annotations / หลาย Annotations**
   - รวบรวม Annotations จากหลาย Annotators
   - จัดกลุ่มตาม Item ID
   - ตรวจสอบ Overlap Coverage

2. **Agreement Calculation / คำนวณ Agreement**
   - คำนวณ Agreement ระหว่าง Annotators
   - ใช้ IoU สำหรับ Bounding Box
   - ใช้ Exact Match สำหรับ Classification

3. **Adjudication / ตัดสิน**
   - ส่ง Disagreement Items ไป Expert
   - Expert ตัดสินหรือเลือก Annotation ที่ดีที่สุด
   - บันทึก Adjudication Decision

4. **Merge Annotations / รวม Annotations**
   - Majority Vote สำหรับ Classification
   - Union/Intersection สำหรับ Bounding Box
   - Expert Decision สำหรับ Complex Cases

5. **Final Ground Truth / Ground Truth สุดท้าย**
   - บันทึกเป็น Final Label
   - พร้อมสำหรับ Export
   - บันทึก Confidence Level

---

### 6. Export Flow / Flow การส่งออก

```
┌─────────────────┐
│  Select Dataset │
│  & Filters      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Choose Export  │
│  Format         │
│  (COCO/Pascal   │
│   VOC/YOLO/JSON)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Data           │
│  Transformation │
│  & Formatting   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Train/Val/Test │
│  Split          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Statistics     │
│  Report         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Download /     │
│  Push to        │
│  Storage        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Select Dataset / เลือก Dataset**
   - เลือก Project และ Filters (Status, Quality)
   - กำหนด Date Range
   - เลือก Label Classes ที่ต้องการ

2. **Choose Format / เลือก Format**
   - COCO JSON สำหรับ Object Detection
   - Pascal VOC XML สำหรับ Detection
   - YOLO Format สำหรับ YOLO Models
   - Custom JSON/CSV

3. **Data Transformation / แปลงข้อมูล**
   - แปลง Annotations เป็น Format ที่เลือก
   - Normalize Coordinates
   - แปลง Label Names เป็น IDs

4. **Train/Val/Test Split / แบ่งข้อมูล**
   - แบ่งข้อมูลตาม Ratio ที่กำหนด
   - Stratified Split ตาม Class Distribution
   - ตรวจสอบไม่ให้ Data Leak

5. **Generate Report / สร้างรายงาน**
   - สร้างรายงานสถิติ (Class Distribution, Annotation Count)
   - สร้าง Data Sheet
   - บันทึก Export Metadata

6. **Download / Push / ดาวน์โหลด**
   - ดาวน์โหลดเป็น ZIP
   - Push ไปยัง S3/GCS
   - Integrate กับ ML Pipeline

---

### 7. Active Learning Flow / Flow Active Learning

```
┌─────────────────┐
│  Train Initial  │
│  Model          │
│  (Small Labeled │
│   Data)         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Predict on     │
│  Unlabeled      │
│  Data           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Uncertainty    │
│  Sampling       │
│  (Least         │
│   Confident)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Most    │
│  Informative    │
│  Samples        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Human          │
│  Annotation     │
│  (Priority)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add to         │
│  Training Set   │
│  & Retrain      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Target│  │Not   │
│Met   │  │Met   │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Repeat Cycle
   ▼
┌─────────────────┐
│  Final Model    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Train Initial Model / ฝึกโมเดลเริ่มต้น**
   - ฝึก Model ด้วย Labeled Data ชุดเล็ก
   - Evaluate Baseline Performance
   - กำหนด Target Performance

2. **Predict on Unlabeled / ทำนายข้อมูลไม่มี Label**
   - รัน Inference บน Unlabeled Pool
   - บันทึก Prediction Probabilities
   - คำนวณ Uncertainty Scores

3. **Uncertainty Sampling / สุ่มตามความไม่แน่ใจ**
   - Least Confident: เลือก Items ที่ Model ไม่แน่ใจ
   - Margin Sampling: เลือก Items ที่ Top-2 Probabilities ใกล้กัน
   - Entropy Sampling: เลือก Items ที่มี Entropy สูง

4. **Select Informative Samples / เลือก Samples**
   - เลือก Top-N Samples ที่ Informative ที่สุด
   - Diversify Samples (ไม่เลือกแบบเดียวกัน)
   - ส่งไปยัง Human Annotation Queue

5. **Human Annotation / มนุษย์ติดป้าย**
   - Annotators Label เฉพาะ Selected Samples
   - ลดจำนวนข้อมูลที่ต้อง Label 30-50%
   - เร่ง Turnaround Time

6. **Retrain & Evaluate / Retrain และประเมิน**
   - เพิ่ม Newly Labeled Data ใน Training Set
   - Retrain Model
   - ถ้า Target Performance ยังไม่ถึง ทำ Cycle ใหม่

---

### 8. Workforce Management Flow / Flow การจัดการ Workforce

```
┌─────────────────┐
│  Recruit        │
│  Annotators     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Qualification  │
│  Test           │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Training / Reject
   ▼
┌─────────────────┐
│  Onboarding     │
│  & Training     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Skill          │
│  Assessment     │
│  & Assignment   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Performance    │
│  Monitoring     │
│  (Speed/Quality)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Compensation   │
│  & Incentive    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Recruit / สรรหา**
   - สรรหา Annotators จากแพลตฟอร์ม
   - กำหนดคุณสมบัติ (Language, Domain)
   - รองรับ In-house และ Crowdsource

2. **Qualification Test / ทดสอบคุณสมบัติ**
   - ให้ทำ Test Set (Pre-labeled Data)
   - วัด Accuracy และ Speed
   - กำหนด Passing Threshold (เช่น > 90%)

3. **Onboarding & Training / อบรม**
   - อบรม Annotation Guidelines
   - ฝึกใช้ Tool
   - ทำ Practice Tasks

4. **Skill Assessment / ประเมินทักษะ**
   - ประเมินทักษะเฉพาะทาง (Medical, Legal, etc.)
   - กำหนด Skill Level (Junior, Senior, Expert)
   - Assign ตาม Skill Match

5. **Performance Monitoring / ติดตาม Performance**
   - ติดตาม Speed (Items/Hour)
   - ติดตาม Quality Score
   - แจ้งเตือนเมื่อ Quality ลดลง

6. **Compensation / ค่าตอบแทน**
   - จ่ายตาม Item Count หรือ Hour
   - Bonus สำหรับคุณภาพสูง
   - Gamification (Leaderboard, Badge)

---

## 📝 Notes / หมายเหตุ

- **Data Security:** ข้อมูลที่มี PII ต้อง Anonymize ก่อนส่งให้ Annotator ภายนอก
- **Consistency:** ใช้ Detailed Guidelines เพื่อลด Annotation Inconsistency
- **Scalability:** ใช้ Pre-annotation (ML-assisted) เพื่อเพิ่ม Throughput
- **Cost Optimization:** ใช้ Active Learning เพื่อลดจำนวนข้อมูลที่ต้อง Label
- **Version Control:** ทำ Version Control สำหรับ Annotation Schema และ Guidelines
- **Audit Trail:** บันทึกทุกการเปลี่ยนแปลงสำหรับ Audit
- **Multi-modal:** รองรับการ Label ข้อมูลหลายประเภทในโปรเจคเดียวกัน
