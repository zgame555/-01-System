# NLP/Text Analytics System Flow / Flow ระบบประมวลผลภาษาธรรมชาติ

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ NLP/Text Analytics ครอบคลุมกระบวนการตั้งแต่การนำเข้าข้อความ การ Preprocess, Sentiment Analysis, Named Entity Recognition (NER), Text Classification, Summarization, Translation และ API Serving

---

## 🔄 Core Flows / Flow หลัก

### 1. Text Ingestion Flow / Flow การนำเข้าข้อความ

```
┌─────────────────┐
│  Text Source    │
│  (API/File/     │
│   Crawl/Stream) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Encoding       │
│  Detection &    │
│  Conversion     │
│  (UTF-8)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Language       │
│  Detection      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Text           │
│  Cleaning       │
│  (HTML/Special  │
│   Chars)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Length          │
│  Validation     │
│  & Truncation   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Store in       │
│  Text Database  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Text Source / แหล่งข้อความ**
   - รับข้อความจาก API, File Upload, Web Crawling, Stream
   - รองรับหลาย Format (TXT, CSV, JSON, PDF, DOCX)
   - Batch และ Real-time Ingestion

2. **Encoding Detection / ตรวจจับ Encoding**
   - ตรวจจับ Character Encoding (UTF-8, TIS-620, ASCII)
   - แปลงเป็น UTF-8 มาตรฐาน
   - จัดการ Broken Encoding

3. **Language Detection / ตรวจจับภาษา**
   - ตรวจจับภาษาของข้อความ (ไทย, อังกฤษ, จีน)
   - ใช้ fastText Language Detection
   - Tag ภาษาสำหรับ Processing ถัดไป

4. **Text Cleaning / ทำความสะอาดข้อความ**
   - ลบ HTML Tags
   - ลบ Special Characters ที่ไม่จำเป็น
   - Normalize Whitespace และ Unicode

5. **Length Validation / ตรวจสอบความยาว**
   - ตรวจสอบความยาวขั้นต่ำ/สูงสุด
   - Truncate ข้อความที่ยาวเกินไป
   - แบ่ง Document ยาวเป็น Chunks

6. **Store / จัดเก็บ**
   - บันทึกใน Database พร้อม Metadata
   - สร้าง Index สำหรับ Full-text Search
   - บันทึก Version สำหรับ Tracking

---

### 2. Text Preprocessing Flow / Flow การเตรียมข้อความ

```
┌─────────────────┐
│  Raw Text       │
│  Input          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Tokenization   │
│  (Word/Sub-word/│
│   Sentence)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Stopword       │
│  Removal        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Lemmatization /│
│  Stemming       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Vectorization  │
│  (TF-IDF/       │
│   Embedding/    │
│   BERT)         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Feature        │
│  Vector Ready   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Tokenization / การตัดคำ**
   - ตัดคำภาษาไทย (PyThaiNLP, DeepCut)
   - ตัดคำภาษาอังกฤษ (SpaCy, NLTK)
   - Sub-word Tokenization (BPE, WordPiece) สำหรับ Transformer

2. **Stopword Removal / ลบ Stopword**
   - ลบคำที่ไม่มีความหมายสำคัญ (เช่น "the", "a", "คือ", "เป็น")
   - ใช้ Custom Stopword List ตาม Domain
   - เก็บ Stopword สำหรับบาง Task (Sentiment)

3. **Lemmatization / Stemming**
   - Lemmatization: แปลงคำกลับเป็นรูปแบบพื้นฐาน
   - Stemming: ตัดรากศัพท์
   - เลือกใช้ตาม Task

4. **Vectorization / แปลงเป็น Vector**
   - TF-IDF สำหรับ Traditional ML
   - Word Embedding (Word2Vec, GloVe)
   - Contextual Embedding (BERT, GPT)

5. **Feature Vector Ready / Vector พร้อมใช้**
   - จัดเก็บ Vector สำหรับ Downstream Tasks
   - Cache Vectors ที่ใช้บ่อย
   - รองรับ Batch Processing

---

### 3. Sentiment Analysis Flow / Flow การวิเคราะห์ความรู้สึก

```
┌─────────────────┐
│  Input Text     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Preprocessing  │
│  & Tokenization │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Sentiment      │
│  Model          │
│  (BERT/RoBERTa/ │
│   WangchanBERTa)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Score          │
│  Computation    │
│  (Pos/Neg/Neu)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Aspect-Based   │
│  Sentiment      │
│  (Optional)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Aggregate &    │
│  Report         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Input Text / รับข้อความ**
   - รับข้อความจาก Review, Social Media, Survey
   - รองรับ Batch และ Real-time
   - รองรับหลายภาษา

2. **Preprocessing / เตรียมข้อความ**
   - Tokenize ข้อความ
   - จัดการ Emojis และ Slang
   - Normalize Text

3. **Sentiment Model / โมเดล Sentiment**
   - ใช้ Fine-tuned BERT/RoBERTa
   - WangchanBERTa สำหรับภาษาไทย
   - Output: Positive, Negative, Neutral Probabilities

4. **Score Computation / คำนวณคะแนน**
   - คำนวณ Sentiment Score (-1 ถึง +1)
   - กำหนด Label (Positive/Negative/Neutral)
   - Confidence Score

5. **Aspect-Based Sentiment / Sentiment ตาม Aspect**
   - ระบุ Aspect ในข้อความ (เช่น "อาหาร", "บริการ")
   - คำนวณ Sentiment ต่อ Aspect
   - สรุปรายด้าน

6. **Aggregate & Report / รวมผลและรายงาน**
   - รวมผล Sentiment ตามช่วงเวลา
   - สร้าง Dashboard แสดง Trend
   - แจ้งเตือนเมื่อ Negative Sentiment พุ่งสูง

---

### 4. Named Entity Recognition (NER) Flow / Flow การระบุ Named Entity

```
┌─────────────────┐
│  Input Text     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Tokenization   │
│  & POS Tagging  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  NER Model      │
│  (BiLSTM-CRF/   │
│   BERT-NER)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Entity         │
│  Extraction     │
│  (Person/Org/   │
│   Location/Date)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Entity         │
│  Linking        │
│  (Knowledge     │
│   Base)         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Structured     │
│  Output         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Input Text / รับข้อความ**
   - รับข้อความจากเอกสาร, ข่าว, Email
   - รองรับข้อความยาว (Document-level NER)
   - รองรับหลายภาษา

2. **Tokenization & POS Tagging / ตัดคำและ POS**
   - ตัดคำและกำหนด Part-of-Speech Tag
   - ใช้ BIO/BIOES Tagging Scheme
   - จัดการ Sub-word Tokens

3. **NER Model / โมเดล NER**
   - ใช้ BiLSTM-CRF หรือ BERT-based NER
   - Predict Entity Type สำหรับแต่ละ Token
   - รองรับ Custom Entity Types

4. **Entity Extraction / สกัด Entity**
   - สกัด Person, Organization, Location, Date, Money
   - รวม Tokens เป็น Entity Span
   - กำหนด Confidence Score

5. **Entity Linking / เชื่อมโยง Entity**
   - เชื่อมโยง Entity กับ Knowledge Base (Wikipedia, Wikidata)
   - Disambiguate Entity ที่มีชื่อซ้ำ
   - เพิ่ม Metadata จาก Knowledge Base

6. **Structured Output / ผลลัพธ์แบบมีโครงสร้าง**
   - Output: Entity, Type, Position, Confidence
   - รองรับ JSON Format
   - สร้าง Knowledge Graph (ถ้าต้องการ)

---

### 5. Text Classification Flow / Flow การจำแนกข้อความ

```
┌─────────────────┐
│  Input Text     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Preprocessing  │
│  & Feature      │
│  Extraction     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Classification │
│  Model          │
│  (BERT/FastText/ │
│   SVM)          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Multi-label /  │
│  Multi-class    │
│  Prediction     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│High  │  │Low   │
│Conf. │  │Conf. │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Human Review Queue
   ▼
┌─────────────────┐
│  Return         │
│  Category &     │
│  Confidence     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Input Text / รับข้อความ**
   - รับข้อความจาก Email, Ticket, Document
   - กำหนด Category Taxonomy
   - รองรับ Hierarchical Categories

2. **Feature Extraction / สกัด Feature**
   - ใช้ BERT Embedding หรือ TF-IDF
   - สกัด Feature เฉพาะ Domain
   - จัดการ Text Length Variation

3. **Classification Model / โมเดลจำแนก**
   - ใช้ Fine-tuned BERT, FastText หรือ SVM
   - เลือก Multi-class หรือ Multi-label
   - รองรับ Zero-shot Classification

4. **Prediction / ทำนาย**
   - ทำนาย Category และ Confidence
   - ส่ง Low-confidence Items ไป Human Review
   - รองรับ Batch Prediction

5. **Return Result / ส่งผลลัพธ์**
   - ส่ง Category, Confidence Score
   - รองรับ Top-K Predictions
   - Log สำหรับ Model Monitoring

---

### 6. Text Summarization Flow / Flow การสรุปข้อความ

```
┌─────────────────┐
│  Input          │
│  Document       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Document       │
│  Segmentation   │
│  (Paragraph/    │
│   Section)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Key Sentence   │
│  Extraction     │
│  (Extractive)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Abstractive    │
│  Summarization  │
│  (T5/BART/      │
│   GPT)          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Length Control  │
│  & Formatting   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Quality Check  │
│  (ROUGE/        │
│   BERTScore)    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Input Document / รับเอกสาร**
   - รับเอกสารยาว (ข่าว, บทความ, รายงาน)
   - กำหนดความยาวสรุปที่ต้องการ
   - รองรับหลายภาษา

2. **Document Segmentation / แบ่งเอกสาร**
   - แบ่งเอกสารเป็น Paragraphs หรือ Sections
   - จัดการเอกสารที่ยาวเกิน Model Limit
   - ใช้ Sliding Window สำหรับ Long Documents

3. **Extractive Summarization / สรุปแบบสกัด**
   - เลือก Key Sentences จากเอกสาร
   - ใช้ TextRank หรือ BERT Extractive
   - จัดลำดับ Sentences ตาม Importance

4. **Abstractive Summarization / สรุปแบบสร้างใหม่**
   - ใช้ T5, BART หรือ GPT สร้างข้อความสรุป
   - สร้างประโยคใหม่ที่สรุปใจความ
   - รองรับ Multi-document Summarization

5. **Length Control / ควบคุมความยาว**
   - ควบคุมจำนวนคำ/ประโยคในสรุป
   - จัดรูปแบบ Output (Bullet Points, Paragraph)
   - ตัด Redundancy

6. **Quality Check / ตรวจสอบคุณภาพ**
   - ใช้ ROUGE Score วัดคุณภาพ
   - ใช้ BERTScore วัด Semantic Similarity
   - ตรวจสอบ Factual Consistency

---

### 7. Machine Translation Flow / Flow การแปลภาษา

```
┌─────────────────┐
│  Source Text    │
│  Input          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Language       │
│  Detection      │
│  (Auto-detect)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Text           │
│  Segmentation   │
│  (Sentence      │
│   Splitting)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Translation    │
│  Model          │
│  (Transformer/  │
│   mBART/NLLB)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Post-editing   │
│  & Quality      │
│  Estimation     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Good  │  │Poor  │
│Quality│  │Quality│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Human Post-edit
   ▼
┌─────────────────┐
│  Output         │
│  Translated     │
│  Text           │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Source Text / รับข้อความต้นทาง**
   - รับข้อความที่ต้องการแปล
   - กำหนดภาษาต้นทางและปลายทาง
   - รองรับ Document-level Translation

2. **Language Detection / ตรวจจับภาษา**
   - Auto-detect ภาษาต้นทาง
   - ตรวจสอบว่ารองรับ Language Pair หรือไม่
   - จัดการ Mixed-language Text

3. **Text Segmentation / แบ่งข้อความ**
   - แบ่งเป็นประโยค (Sentence Splitting)
   - จัดการ Long Sentences
   - รักษา Formatting

4. **Translation Model / โมเดลแปล**
   - ใช้ Transformer-based Model (mBART, NLLB)
   - ใช้ Beam Search สำหรับ Decoding
   - รองรับ Domain-specific Translation

5. **Post-editing & Quality / ตรวจสอบคุณภาพ**
   - ใช้ Quality Estimation Model ประเมินคุณภาพ
   - ส่งไป Human Post-edit ถ้าคุณภาพต่ำ
   - ตรวจสอบ Terminology Consistency

6. **Output / ส่งผลลัพธ์**
   - ส่งข้อความที่แปลแล้ว
   - รักษา Format ของเอกสารต้นฉบับ
   - บันทึก Translation Memory

---

### 8. NLP API Serving Flow / Flow การให้บริการ API

```
┌─────────────────┐
│  API Request    │
│  (REST/gRPC)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Authentication │
│  & Rate Limit   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Input          │
│  Validation     │
│  & Sanitization │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Route to       │
│  NLP Service    │
│  (Sentiment/NER/│
│   Classify/etc.)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Model          │
│  Inference      │
│  (GPU/CPU)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Response       │
│  Formatting     │
│  (JSON)         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Log &          │
│  Analytics      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **API Request / รับ Request**
   - รับ Request ผ่าน REST API หรือ gRPC
   - รองรับ Single และ Batch Request
   - กำหนด Task Type ที่ต้องการ

2. **Authentication & Rate Limit / ยืนยันตัวตน**
   - ตรวจสอบ API Key หรือ JWT Token
   - กำหนด Rate Limit ต่อ Client
   - จัดการ Quota

3. **Input Validation / ตรวจสอบ Input**
   - ตรวจสอบ Text Length
   - Sanitize Input (ป้องกัน Injection)
   - ตรวจสอบ Supported Languages

4. **Route to NLP Service / Route ไปยัง Service**
   - Route ตาม Task Type (Sentiment, NER, Classification)
   - Load Balancing ระหว่าง Service Instances
   - Queue สำหรับ Batch Requests

5. **Model Inference / รัน Inference**
   - รัน Model บน GPU/CPU
   - ใช้ Batching สำหรับ Throughput
   - Target Latency < 200ms

6. **Response & Logging / ส่งผลลัพธ์**
   - จัด Format Response เป็น JSON
   - บันทึก Log สำหรับ Billing และ Analytics
   - Monitor Model Performance

---

## 📝 Notes / หมายเหตุ

- **Thai NLP:** ใช้ PyThaiNLP, WangchanBERTa สำหรับภาษาไทย
- **Multilingual:** รองรับหลายภาษาด้วย Multilingual Models (mBERT, XLM-R)
- **Token Limit:** Transformer Models มี Token Limit (เช่น 512 tokens) ต้องจัดการ Long Text
- **Fine-tuning:** ควร Fine-tune Model บน Domain-specific Data
- **Cost:** GPU Inference มีค่าใช้จ่ายสูง ควรใช้ Batching และ Caching
- **Data Privacy:** ข้อความที่มีข้อมูลส่วนตัวต้อง Anonymize ก่อน Processing
- **Model Selection:** เลือก Model ตาม Trade-off ระหว่าง Accuracy, Speed, Cost
