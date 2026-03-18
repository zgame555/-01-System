# Recommendation Engine Flow / Flow ระบบแนะนำ

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ Recommendation Engine ครอบคลุมกระบวนการตั้งแต่การเก็บข้อมูลพฤติกรรมผู้ใช้ Collaborative Filtering, Content-Based Filtering, Hybrid Approach, Real-time Serving, A/B Testing, Feedback Loop และการจัดการ Cold Start

---

## 🔄 Core Flows / Flow หลัก

### 1. Data Collection Flow / Flow การเก็บข้อมูล

```
┌─────────────────┐
│  User           │
│  Interaction    │
│  (Click/View/   │
│   Purchase)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Event          │
│  Tracking       │
│  (Client SDK)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Event Stream   │
│  (Kafka)        │
└────────┬────────┘
         │
    ┌────┴────────┐
    │             │
    ▼             ▼
┌──────────┐ ┌──────────┐
│Real-time │ │Batch     │
│Processing│ │Storage   │
│(Flink)   │ │(S3/DW)   │
└────┬─────┘ └────┬─────┘
     │             │
     ▼             ▼
┌──────────┐ ┌──────────┐
│User      │ │Historical│
│Profile   │ │Analysis  │
│Update    │ │Pipeline  │
└────┬─────┘ └────┬─────┘
     │             │
     └──────┬──────┘
            ▼
┌─────────────────┐
│  Unified User   │
│  Profile Store  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **User Interaction / การโต้ตอบของผู้ใช้**
   - บันทึก Event ต่างๆ (Click, View, Purchase, Rating, Search)
   - เก็บ Context (เวลา, อุปกรณ์, ตำแหน่ง)
   - บันทึก Session Data

2. **Event Tracking / ติดตาม Event**
   - ใช้ Client SDK เก็บ Event จาก Web/Mobile
   - ส่ง Event ผ่าน Event Stream (Kafka)
   - Deduplicate Events

3. **Real-time Processing / ประมวลผลแบบ Real-time**
   - อัปเดต User Profile ทันที
   - คำนวณ Real-time Features (Recent Views, Session Interests)
   - ส่งไปยัง Real-time Recommendation Engine

4. **Batch Storage & Analysis / จัดเก็บและวิเคราะห์แบบ Batch**
   - จัดเก็บ Raw Events ใน Data Lake
   - รัน Batch Processing สำหรับ Aggregated Features
   - สร้าง User-Item Interaction Matrix

5. **Unified User Profile / โปรไฟล์ผู้ใช้รวม**
   - รวมข้อมูลจาก Real-time และ Batch
   - สร้าง User Embedding/Vector
   - จัดเก็บใน Feature Store

---

### 2. Collaborative Filtering Flow / Flow Collaborative Filtering

```
┌─────────────────┐
│  User-Item      │
│  Interaction    │
│  Matrix         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Matrix         │
│  Factorization  │
│  (ALS/SVD)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate User  │
│  & Item         │
│  Embeddings     │
└────────┬────────┘
         │
    ┌────┴────────┐
    │             │
    ▼             ▼
┌──────────┐ ┌──────────┐
│User-Based│ │Item-Based│
│CF        │ │CF        │
└────┬─────┘ └────┬─────┘
     │             │
     └──────┬──────┘
            ▼
┌─────────────────┐
│  Candidate      │
│  Generation     │
│  (Top-K)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Store in       │
│  Candidate      │
│  Cache          │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **User-Item Interaction Matrix / สร้าง Matrix ปฏิสัมพันธ์**
   - สร้าง Sparse Matrix จาก User-Item Interactions
   - กำหนด Interaction Types (Explicit: Rating, Implicit: Click, Purchase)
   - Normalize Interaction Scores

2. **Matrix Factorization / แยกปัจจัย Matrix**
   - ใช้ ALS (Alternating Least Squares) หรือ SVD
   - กำหนด Latent Factor Dimension (เช่น 128)
   - ฝึก Model บน Spark/GPU

3. **Generate Embeddings / สร้าง Embeddings**
   - สร้าง User Embedding Vector
   - สร้าง Item Embedding Vector
   - จัดเก็บใน Vector Database (Pinecone, Milvus)

4. **User-Based CF / CF แบบผู้ใช้**
   - หา Similar Users (Nearest Neighbors)
   - แนะนำ Items ที่ Similar Users ชอบ
   - ใช้ Cosine Similarity

5. **Item-Based CF / CF แบบ Item**
   - หา Similar Items
   - แนะนำ Items ที่คล้ายกับที่ User เคยชอบ
   - เหมาะสำหรับ "ผู้ที่ซื้อสินค้านี้ยังซื้อ..."

6. **Candidate Generation / สร้างรายการแนะนำ**
   - รวมผลลัพธ์จาก User-Based และ Item-Based
   - เลือก Top-K Candidates
   - จัดเก็บใน Cache สำหรับ Fast Serving

---

### 3. Content-Based Filtering Flow / Flow Content-Based Filtering

```
┌─────────────────┐
│  Item Metadata  │
│  Extraction     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Feature        │
│  Engineering    │
│  (TF-IDF/       │
│   Embedding)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Build Item     │
│  Profile        │
│  Vector         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Build User     │
│  Preference     │
│  Profile        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Similarity     │
│  Computation    │
│  (Cosine/Dot)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Rank &         │
│  Filter         │
│  Candidates     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Item Metadata Extraction / สกัดข้อมูล Item**
   - ดึง Metadata ของ Item (Title, Description, Category, Tags)
   - สกัด Features จาก Text Content
   - ดึง Image Features (ถ้ามี)

2. **Feature Engineering / สร้าง Feature**
   - ใช้ TF-IDF สำหรับ Text Features
   - ใช้ Pre-trained Embeddings (BERT, Word2Vec)
   - Encode Categorical Features (Category, Brand)

3. **Build Item Profile Vector / สร้าง Vector ของ Item**
   - รวม Features ทั้งหมดเป็น Item Vector
   - Normalize Vector
   - จัดเก็บใน Vector Database

4. **Build User Preference Profile / สร้าง Profile ความชอบ**
   - สร้าง Weighted Average จาก Items ที่ User ชอบ
   - ให้น้ำหนักตาม Recency และ Interaction Type
   - อัปเดต Profile เมื่อมี Interaction ใหม่

5. **Similarity Computation / คำนวณความคล้ายคลึง**
   - คำนวณ Cosine Similarity ระหว่าง User Profile กับ Item Profile
   - ใช้ ANN (Approximate Nearest Neighbors) สำหรับ Scale
   - Filter Items ที่ User เคยเห็นแล้ว

6. **Rank & Filter / จัดอันดับและกรอง**
   - จัดอันดับ Items ตาม Similarity Score
   - กรอง Items ที่ไม่เหมาะสม (Out of Stock, Blocked)
   - ส่งรายการ Candidates ไปยัง Ranking Stage

---

### 4. Hybrid Recommendation Flow / Flow การแนะนำแบบผสม

```
┌─────────────────┐
│  Collaborative  │
│  Filtering      │
│  Candidates     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Content-Based  │
│  Candidates     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Popularity     │
│  & Trending     │
│  Candidates     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Candidate      │
│  Merging &      │
│  Dedup          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Re-ranking     │
│  Model          │
│  (Deep Learning)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Business Rule  │
│  Application    │
│  (Diversity/    │
│   Freshness)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Final          │
│  Recommendation │
│  List           │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Collect Candidates / รวบรวม Candidates**
   - รวม Candidates จาก Collaborative Filtering
   - รวม Candidates จาก Content-Based Filtering
   - เพิ่ม Popularity และ Trending Items

2. **Candidate Merging / รวม Candidates**
   - Deduplicate Items ที่ซ้ำกัน
   - รวม Scores จากหลาย Sources
   - ใช้ Weighted Combination

3. **Re-ranking Model / โมเดลจัดอันดับใหม่**
   - ใช้ Deep Learning Model (Wide & Deep, DCN)
   - Input: User Features + Item Features + Context
   - Output: Probability of Interaction

4. **Business Rule Application / ใช้กฎทางธุรกิจ**
   - Diversity: ไม่แนะนำ Category เดียวกันมากเกินไป
   - Freshness: ให้น้ำหนัก Items ใหม่
   - Promotion: Boost Items ที่กำลังโปรโมท

5. **Final Recommendation List / รายการแนะนำสุดท้าย**
   - จัดลำดับสุดท้ายของ Items
   - กำหนดจำนวน Items ตาม UI Slot
   - เพิ่ม Explanation ("Because you liked X...")

---

### 5. Real-time Serving Flow / Flow การให้บริการแบบ Real-time

```
┌─────────────────┐
│  API Request    │
│  (userId,       │
│   context)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Cache Lookup   │
│  (Redis)        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Hit   │  │Miss  │
└──┬───┘  └──┬───┘
   │         │
   │         ▼
   │    ┌─────────────────┐
   │    │  Fetch User     │
   │    │  Features       │
   │    │  (Feature Store)│
   │    └────────┬────────┘
   │             │
   │             ▼
   │    ┌─────────────────┐
   │    │  Run Ranking    │
   │    │  Model          │
   │    └────────┬────────┘
   │             │
   │             ▼
   │    ┌─────────────────┐
   │    │  Apply Filters  │
   │    │  & Rules        │
   │    └────────┬────────┘
   │             │
   │             ▼
   │    ┌─────────────────┐
   │    │  Cache Result   │
   │    └────────┬────────┘
   │             │
   └──────┬──────┘
          ▼
┌─────────────────┐
│  Return         │
│  Recommendations│
│  (< 100ms)      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **API Request / รับ Request**
   - รับ userId, Context (page, device, time)
   - ตรวจสอบ Authentication
   - กำหนดจำนวน Recommendations ที่ต้องการ

2. **Cache Lookup / ค้นหาจาก Cache**
   - ตรวจสอบ Redis Cache ก่อน
   - ถ้า Hit ส่งผลลัพธ์ทันที
   - ถ้า Miss ดำเนินการ Inference

3. **Fetch User Features / ดึง Feature ผู้ใช้**
   - ดึง User Profile จาก Feature Store
   - ดึง Real-time Features (Recent Interactions)
   - ดึง Context Features

4. **Run Ranking Model / รัน Ranking Model**
   - ส่ง Features เข้า Ranking Model
   - ใช้ GPU Inference สำหรับ Speed
   - Target Latency < 50ms

5. **Apply Filters & Rules / กรองและใช้กฎ**
   - กรอง Items ที่เคยซื้อแล้ว
   - ใช้ Business Rules (Diversity, Freshness)
   - กรอง Inappropriate Content

6. **Return Recommendations / ส่ง Recommendations**
   - ส่งผลลัพธ์กลับภายใน 100ms
   - Cache ผลลัพธ์ใน Redis (TTL 5-15 นาที)
   - Log Request สำหรับ Analytics

---

### 6. A/B Testing Flow / Flow การทดสอบ A/B

```
┌─────────────────┐
│  Define         │
│  Experiment     │
│  (Hypothesis)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Configure      │
│  Variants       │
│  (Control/      │
│   Treatment)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  User           │
│  Bucketing      │
│  (Hash-based)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Serve          │
│  Recommendations│
│  per Variant    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Collect        │
│  Metrics        │
│  (CTR/Conv/Rev) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Statistical    │
│  Significance   │
│  Check          │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Signif│  │Not   │
└──┬───┘  └──┬───┘
   │         └──► Continue or Stop
   ▼
┌─────────────────┐
│  Deploy Winner  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Define Experiment / กำหนด Experiment**
   - ตั้ง Hypothesis (เช่น "Hybrid Model ดีกว่า CF-only")
   - กำหนด Primary Metric (CTR, Conversion Rate, Revenue)
   - คำนวณ Required Sample Size

2. **Configure Variants / ตั้งค่า Variants**
   - Control: Algorithm ปัจจุบัน
   - Treatment: Algorithm ใหม่
   - กำหนด Traffic Split (เช่น 50/50)

3. **User Bucketing / จัดกลุ่มผู้ใช้**
   - ใช้ Hash(userId) เพื่อจัดกลุ่ม
   - ผู้ใช้ได้ Variant เดิมตลอด Experiment
   - รองรับ Multi-layered Experiments

4. **Serve per Variant / ให้บริการตาม Variant**
   - เรียก Algorithm ตาม Variant ที่กำหนด
   - บันทึก Variant ID ใน Log
   - ตรวจสอบ Sample Ratio Mismatch (SRM)

5. **Collect Metrics / เก็บ Metrics**
   - เก็บ Engagement Metrics ตาม Variant
   - คำนวณ Rolling Metrics
   - Monitor Guardrail Metrics (Latency, Error Rate)

6. **Deploy Winner / Deploy ผู้ชนะ**
   - เลือก Variant ที่ชนะอย่างมีนัยสำคัญ
   - Roll out 100%
   - สรุป Learnings

---

### 7. Feedback Loop Flow / Flow Feedback Loop

```
┌─────────────────┐
│  Show           │
│  Recommendation │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  User Action    │
│  (Click/Skip/   │
│   Dismiss/Buy)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Implicit       │
│  Feedback       │
│  Collection     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Explicit       │
│  Feedback       │
│  (Rating/       │
│   Like/Dislike) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update User    │
│  Profile        │
│  (Real-time)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Retrain        │
│  Models         │
│  (Periodic)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Evaluate &     │
│  Improve        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Show Recommendation / แสดงการแนะนำ**
   - แสดงรายการ Items ที่แนะนำ
   - บันทึก Impression Event
   - บันทึก Position ของแต่ละ Item

2. **User Action / การกระทำของผู้ใช้**
   - บันทึก Click, Skip, Dismiss, Purchase
   - คำนวณ Dwell Time (เวลาที่ดู Item)
   - บันทึก Scroll Depth

3. **Implicit Feedback / Feedback โดยนัย**
   - Click = Positive Signal
   - Long Dwell Time = Strong Positive
   - Skip/Dismiss = Negative Signal

4. **Explicit Feedback / Feedback โดยตรง**
   - Rating (1-5 Stars)
   - Like/Dislike Button
   - "Not Interested" Option

5. **Update User Profile / อัปเดตโปรไฟล์**
   - อัปเดต User Embedding แบบ Real-time
   - ปรับ Preference Weights
   - บันทึก Negative Preferences

6. **Retrain & Improve / Retrain และปรับปรุง**
   - Retrain Model ด้วยข้อมูลใหม่ (Daily/Weekly)
   - ประเมินผลเทียบกับ Model เก่า
   - ปรับปรุง Feature Engineering ตาม Feedback

---

### 8. Cold Start Handling Flow / Flow การจัดการ Cold Start

```
┌─────────────────┐
│  New User /     │
│  New Item       │
│  Detected       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│New   │  │New   │
│User  │  │Item  │
└──┬───┘  └──┬───┘
   │         │
   ▼         ▼
┌────────┐ ┌────────┐
│Onboar- │ │Item    │
│ding    │ │Feature │
│Survey  │ │Extract │
└───┬────┘ └───┬────┘
    │          │
    ▼          ▼
┌────────┐ ┌────────┐
│Populari│ │Content │
│ty-Based│ │Based   │
│Recs    │ │Match   │
└───┬────┘ └───┬────┘
    │          │
    └────┬─────┘
         ▼
┌─────────────────┐
│  Exploration    │
│  Strategy       │
│  (Bandit/       │
│   Random)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Gradual        │
│  Transition to  │
│  Personalized   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Detect Cold Start / ตรวจจับ Cold Start**
   - ตรวจสอบว่าเป็น New User หรือ New Item
   - กำหนด Threshold (เช่น < 5 Interactions = Cold Start)
   - Route ไปยัง Cold Start Strategy

2. **New User Handling / จัดการผู้ใช้ใหม่**
   - แสดง Onboarding Survey (เลือก Categories ที่สนใจ)
   - ใช้ Demographic Information (Age, Gender, Location)
   - เริ่มจาก Popularity-Based Recommendations

3. **New Item Handling / จัดการ Item ใหม่**
   - สกัด Features จาก Item Metadata
   - ใช้ Content-Based Matching กับ Existing Items
   - Boost Item ใหม่ใน Exploration

4. **Exploration Strategy / กลยุทธ์การสำรวจ**
   - ใช้ Multi-Armed Bandit (Epsilon-Greedy, Thompson Sampling)
   - ผสม Exploitation (แนะนำสิ่งที่น่าจะชอบ) กับ Exploration (สิ่งใหม่)
   - ค่อยๆ ลด Exploration Rate เมื่อมีข้อมูลมากขึ้น

5. **Gradual Transition / เปลี่ยนผ่านทีละน้อย**
   - เปลี่ยนจาก Popularity → Content-Based → Collaborative
   - ให้น้ำหนัก Personalization มากขึ้นตาม Data
   - Monitor Engagement ระหว่างช่วง Transition

---

## 📝 Notes / หมายเหตุ

- **Latency Target:** Real-time Serving ต้อง < 100ms P99
- **Diversity:** หลีกเลี่ยง Filter Bubble โดยเพิ่ม Serendipity
- **Privacy:** ไม่เก็บข้อมูลส่วนตัวโดยไม่จำเป็น ใช้ Anonymized IDs
- **Bias Mitigation:** ตรวจสอบ Popularity Bias และ Position Bias
- **Scalability:** ใช้ ANN Index (HNSW, IVF) สำหรับ Similarity Search ขนาดใหญ่
- **Offline Evaluation:** ใช้ Hit Rate, NDCG, MRR สำหรับ Offline Testing
- **Freshness:** อัปเดต Model อย่างน้อยสัปดาห์ละครั้ง
