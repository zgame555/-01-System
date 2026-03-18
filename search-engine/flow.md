# Search Engine System Flow / Flow ระบบ Search Engine

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ Search Engine ครอบคลุมกระบวนการสำคัญตั้งแต่การ Crawl เว็บไซต์, การสร้าง Index, การประมวลผล Query, การจัดอันดับผลลัพธ์, ระบบ Autocomplete/Suggest, Faceted Search, การแสดงผลลัพธ์, Personalized Search, Search Analytics และ Real-time Index Update

> **หมายเหตุ:** ระบบ Search Engine ต้องรองรับปริมาณ Query จำนวนมาก ด้วย Low Latency (< 200ms) จึงต้องออกแบบ Index, Cache และ Ranking Pipeline อย่างรอบคอบ พร้อมทั้งปฏิบัติตาม robots.txt และ Web Standards

---

## 🔄 Core Flows / Flow หลัก

### 1. Web Crawling Flow / Flow การ Crawl เว็บไซต์

```
┌─────────────────┐
│  Seed URLs      │
│  / Sitemap      │
│  Discovery      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check          │
│  robots.txt     │
│  - Allowed?     │
│  - Crawl-delay? │
│  - Disallow?    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Allow │  │Deny  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Skip URL, Log Reason
   │
   ▼
┌─────────────────┐
│  URL Frontier   │
│  (Priority      │
│   Queue)        │
│  - Politeness   │
│  - Priority     │
│  - Dedup Check  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Fetch Page     │
│  (HTTP GET)     │
│  - User-Agent   │
│  - Timeout      │
│  - Redirect     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│200 OK│  │Error │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Retry / Mark Dead
   │              (Max 3 Attempts)
   ▼
┌─────────────────┐
│  Parse HTML     │
│  - DOM Tree     │
│  - Charset      │
│  - Language      │
│    Detection    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Extract        │
│  Content        │
│  - Title        │
│  - Body Text    │
│  - Meta Tags    │
│  - Structured   │
│    Data (JSON-  │
│    LD/Schema)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Extract &      │
│  Normalize      │
│  Links          │
│  - Absolute URL │
│  - Dedup Filter │
│  - Domain Scope │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────────┐ ┌──────────┐
│ New URLs │ │ Content  │
│ ► Back   │ │ ► Index  │
│ to Queue │ │ Pipeline │
└──────────┘ └──────────┘
```

**ขั้นตอนการทำงาน:**

1. **Seed URL Discovery / การค้นหา URL เริ่มต้น**
   - ระบบเริ่มจาก Seed URLs ที่กำหนดไว้ หรือดึงจาก Sitemap (sitemap.xml)
   - รับ URL ใหม่จาก URL Submission API (ให้เจ้าของเว็บ Submit ได้)
   - ดึง URL จาก Web Feed (RSS/Atom) สำหรับเว็บที่อัปเดตบ่อย

2. **robots.txt Compliance / การปฏิบัติตาม robots.txt**
   - ดาวน์โหลดและ Parse robots.txt ของแต่ละ Domain ก่อน Crawl
   - ตรวจสอบ Disallow rules ว่า URL ที่จะ Crawl ได้รับอนุญาตหรือไม่
   - ปฏิบัติตาม Crawl-delay เพื่อไม่สร้างภาระให้ Server ต้นทาง
   - Cache robots.txt ไว้ตาม TTL (ปกติ 24 ชั่วโมง) แล้วรีเฟรช

3. **URL Frontier / คิวการ Crawl**
   - จัดลำดับ URL ตาม Priority (เว็บยอดนิยม / เว็บที่อัปเดตบ่อย ได้ Priority สูง)
   - Politeness Policy: จำกัดอัตราการ Crawl ต่อ Domain (เช่น 1 request/วินาที)
   - URL Deduplication: ตรวจสอบ URL ซ้ำด้วย Bloom Filter / Hash Set
   - Scheduler กระจายงานไป Worker Nodes แบบ Distributed

4. **Fetch Page / การดาวน์โหลดหน้าเว็บ**
   - ส่ง HTTP GET พร้อม User-Agent ระบุว่าเป็น Crawler
   - จัดการ HTTP Redirects (301/302) ได้สูงสุด 5 hops
   - กำหนด Timeout (เช่น 30 วินาที) ป้องกัน Hang
   - ตรวจสอบ Content-Type (รับเฉพาะ text/html, application/xhtml+xml)
   - ถ้า Error (4xx/5xx) → Retry ด้วย Exponential Backoff สูงสุด 3 ครั้ง

5. **Parse HTML & Extract Content / การแยกเนื้อหา**
   - สร้าง DOM Tree จาก HTML (ใช้ Parser ที่ทน Malformed HTML ได้)
   - ตรวจจับ Charset (UTF-8/TIS-620) และแปลง Encoding ให้เป็น UTF-8
   - ดึง Title, Meta Description, Meta Keywords, Open Graph Tags
   - ดึง Body Text โดยตัด Boilerplate (Header/Footer/Sidebar/Ad) ออก
   - ดึง Structured Data (JSON-LD, Microdata, RDFa) สำหรับ Rich Snippet

6. **Link Extraction & Queuing / การดึง Link และเข้าคิว**
   - ดึง Link ทั้งหมดจาก `<a href>` และแปลงเป็น Absolute URL
   - กรอง URL ซ้ำ, URL ที่ไม่ต้องการ (เช่น .pdf, .jpg, login pages)
   - ตรวจสอบ Domain Scope (ถ้าตั้งค่า Crawl เฉพาะบาง Domain)
   - ส่ง URL ใหม่กลับเข้า URL Frontier เพื่อ Crawl ต่อ
   - ส่ง Content ที่ดึงได้เข้า Index Pipeline

---

### 2. Indexing Flow / Flow การสร้าง Index

```
┌─────────────────┐
│  Raw Content    │
│  from Crawler   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Content        │
│  Analysis       │
│  - Language     │
│    Detection    │
│  - Encoding     │
│  - Duplicate    │
│    Detection    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌───────┐
│Unique│  │Duplic.│
└──┬───┘  └──┬────┘
   │         │
   │         └──► Mark Canonical URL
   │
   ▼
┌─────────────────┐
│  Text           │
│  Preprocessing  │
│  - Lowercase    │
│  - Remove HTML  │
│  - Remove Stop  │
│    Words        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Tokenization   │
│  - Word Split   │
│  - N-gram       │
│  - Thai Word    │
│    Segmentation │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Stemming /     │
│  Lemmatization  │
│  - English:     │
│    Porter/      │
│    Snowball     │
│  - Thai:        │
│    Dictionary   │
│    Based        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Build Inverted │
│  Index          │
│  - Term → Doc   │
│    List         │
│  - Term Freq.   │
│  - Positions    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Store Metadata │
│  - Doc ID       │
│  - URL          │
│  - Title        │
│  - Timestamp    │
│  - PageRank     │
│  - Content Hash │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Index   │
│  Segments       │
│  - Merge Small  │
│    Segments     │
│  - Optimize     │
│    Storage      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Replicate to   │
│  Search Nodes   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Content Analysis / การวิเคราะห์เนื้อหา**
   - รับ Raw Content จาก Crawler Pipeline
   - ตรวจจับภาษาของเนื้อหา (Language Detection) เพื่อเลือก Analyzer ที่เหมาะสม
   - ตรวจสอบ Duplicate Content ด้วย SimHash / MinHash
   - ถ้าเป็น Duplicate → กำหนด Canonical URL แล้วไม่ Index ซ้ำ
   - ตรวจสอบคุณภาพเนื้อหา (Content Quality Score) กรอง Spam/Thin Content

2. **Text Preprocessing / การเตรียมข้อความ**
   - แปลงเป็นตัวพิมพ์เล็ก (Lowercase) สำหรับภาษาอังกฤษ
   - ลบ HTML Tags, Script, Style ที่เหลืออยู่
   - ลบ Stop Words (เช่น "the", "is", "at" สำหรับภาษาอังกฤษ / "ที่", "ของ", "และ" สำหรับภาษาไทย)
   - Normalize Unicode (NFC/NFKC) รวมถึงสระ/วรรณยุกต์ภาษาไทย
   - ลบ Special Characters และ Punctuation ที่ไม่จำเป็น

3. **Tokenization / การตัดคำ**
   - ภาษาอังกฤษ: ตัดตาม Whitespace และ Punctuation
   - ภาษาไทย: ใช้ Thai Word Segmentation (เช่น ICU, deepcut, PyThaiNLP)
   - สร้าง N-gram (Bigram/Trigram) สำหรับ Phrase Search
   - สร้าง Edge N-gram สำหรับ Autocomplete (เช่น "search" → "se", "sea", "sear", ...)
   - จัดการ Compound Words และ Synonyms

4. **Stemming / Lemmatization / การลดรูปคำ**
   - ภาษาอังกฤษ: ใช้ Porter Stemmer หรือ Snowball Stemmer (เช่น "running" → "run")
   - ภาษาไทย: ใช้ Dictionary-Based Approach เพราะไม่มี Inflection แบบภาษาอังกฤษ
   - เก็บทั้ง Original Term และ Stemmed Term เพื่อรองรับ Exact Match

5. **Build Inverted Index / การสร้าง Inverted Index**
   - สร้าง Mapping จาก Term → List of Document IDs (Posting List)
   - บันทึก Term Frequency (TF) ในแต่ละ Document
   - บันทึก Position ของ Term ใน Document สำหรับ Phrase Query
   - ใช้ Variable Byte Encoding / PForDelta Compression สำหรับ Posting List
   - สร้าง Skip Lists เพื่อเร่งการ Merge Posting Lists

6. **Store Metadata / การจัดเก็บ Metadata**
   - บันทึก Document Metadata: URL, Title, Description, Timestamp, Content Hash
   - บันทึก Field-level Data: Title Field, Body Field, URL Field แยกกัน
   - คำนวณและเก็บ Static Scores (เช่น PageRank, Domain Authority)
   - เก็บ Stored Fields สำหรับ Snippet Generation (ไม่ต้อง Fetch กลับไปที่ Source)

7. **Update & Optimize Index / การอัปเดตและเพิ่มประสิทธิภาพ Index**
   - เขียน Document ใหม่ลง In-Memory Buffer → Flush เป็น Segment เมื่อเต็ม
   - Merge Small Segments เป็น Larger Segments (Background Merge Policy)
   - ลบ Deleted Documents จาก Segments (Soft Delete → Hard Delete ตอน Merge)
   - Replicate Index ไปยัง Search Nodes (Shard + Replica)

---

### 3. Query Processing Flow / Flow การประมวลผล Query

```
┌─────────────────┐
│  User Enters    │
│  Search Query   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Input          │
│  Sanitization   │
│  - XSS Clean   │
│  - Length Limit │
│  - Encoding     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Query Parsing  │
│  - Operators    │
│    (AND/OR/NOT) │
│  - Phrases ("")│
│  - Field Prefix │
│    (title:xxx)  │
│  - Wildcards    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Language       │
│  Detection      │
│  - Auto-detect  │
│  - Select       │
│    Analyzer     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Tokenize       │
│  Query Terms    │
│  (Same pipeline │
│   as Indexing)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Spell Check    │
│  - Edit         │
│    Distance     │
│  - Did You Mean │
│  - Auto-correct │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌───────────┐
│Valid │  │Suggestion │
│Query │  │"Did you   │
└──┬───┘  │ mean...?" │
   │      └───────────┘
   ▼
┌─────────────────┐
│  Query          │
│  Expansion      │
│  - Synonym      │
│    Matching     │
│  - Acronym      │
│    Expansion    │
│  - Related      │
│    Terms        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Build Query    │
│  Execution Plan │
│  - Select Shard │
│  - Optimize     │
│    Boolean Tree │
│  - Apply Boost  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Pass to        │
│  Ranking Engine │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Input Sanitization / การทำความสะอาดข้อมูลนำเข้า**
   - ลบ HTML Tags และ Script Injection (ป้องกัน XSS)
   - จำกัดความยาว Query (เช่น สูงสุด 256 ตัวอักษร)
   - Normalize Encoding เป็น UTF-8
   - ลบ Leading/Trailing Whitespace และ Multiple Spaces

2. **Query Parsing / การแยกส่วน Query**
   - ตรวจจับ Boolean Operators (AND, OR, NOT, +, -)
   - จัดการ Phrase Search (ข้อความในเครื่องหมาย "...")
   - จัดการ Field-specific Search (เช่น title:keyword, site:example.com)
   - จัดการ Wildcard (*) และ Fuzzy Search (~)
   - สร้าง Abstract Syntax Tree (AST) ของ Query

3. **Language Detection / การตรวจจับภาษา**
   - ตรวจจับภาษาของ Query อัตโนมัติ (Thai, English, Mixed)
   - เลือก Analyzer (Tokenizer + Stemmer + Stop Words) ที่ตรงกับภาษา
   - สำหรับ Mixed Language → ใช้ Multi-language Analyzer

4. **Tokenize Query / การตัดคำ Query**
   - ใช้ Pipeline เดียวกับตอน Indexing เพื่อให้ Terms ตรงกัน
   - Lowercase, Remove Stop Words, Stemming ตามภาษาที่ตรวจจับได้
   - สร้าง Term List สำหรับค้นหาใน Inverted Index

5. **Spell Check / การตรวจสอบการสะกดคำ**
   - คำนวณ Edit Distance (Levenshtein) เทียบกับ Dictionary
   - ใช้ Term Frequency ในการจัดอันดับคำแนะนำ (คำที่ใช้บ่อยได้คะแนนสูง)
   - ถ้า Query ไม่มีผลลัพธ์ → แสดง "คุณหมายถึง...?" (Did You Mean)
   - Auto-correct สำหรับ Typo ที่ชัดเจน (Confidence สูง)

6. **Query Expansion / การขยาย Query**
   - Synonym Matching: เพิ่ม Synonym ของ Terms (เช่น "รถยนต์" → "รถ", "car")
   - Acronym Expansion: ขยาย Acronym (เช่น "AI" → "Artificial Intelligence")
   - Related Terms: เพิ่ม Terms ที่เกี่ยวข้องจาก Query Log / Word Embedding
   - ปรับ Boost Weight ของ Expanded Terms ให้ต่ำกว่า Original Terms

7. **Build Query Execution Plan / การสร้างแผนค้นหา**
   - เลือก Shard ที่ต้อง Query (ถ้าใช้ Routing)
   - Optimize Boolean Tree (เช่น Reorder AND clauses ให้ Clause ที่มี Posting List สั้นมาก่อน)
   - Apply Field Boost (เช่น Title match × 3, Body match × 1)
   - กำหนด Early Termination Threshold สำหรับ Performance
   - ส่ง Execution Plan ไปยัง Ranking Engine

---

### 4. Search Ranking Flow / Flow การจัดอันดับผลลัพธ์

```
┌─────────────────┐
│  Receive Query  │
│  Execution Plan │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Phase 1:       │
│  Candidate      │
│  Retrieval      │
│  (Inverted      │
│   Index Lookup) │
│  - Boolean      │
│    Matching     │
│  - Top-K by     │
│    BM25 Score   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Phase 2:       │
│  Initial        │
│  Scoring        │
│  - TF-IDF /     │
│    BM25         │
│  - Field Weight │
│    (Title ×3,   │
│     Body ×1)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Phase 3:       │
│  Static Signals │
│  - PageRank     │
│  - Domain       │
│    Authority    │
│  - URL Depth    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Phase 4:       │
│  Freshness      │
│  Signal         │
│  - Last Modified│
│  - Publish Date │
│  - Crawl Recency│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Phase 5:       │
│  User           │
│  Engagement     │
│  Signals        │
│  - Click Rate   │
│  - Dwell Time   │
│  - Bounce Rate  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Phase 6:       │
│  ML Re-ranking  │
│  - Learning to  │
│    Rank (LTR)   │
│  - Feature      │
│    Vector       │
│  - Model Score  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Combine Scores │
│  (Weighted Sum) │
│  Sort by Final  │
│  Score DESC     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Return Top-N   │
│  Results        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Candidate Retrieval / การดึงเอกสารที่เป็นไปได้**
   - ค้นหา Terms ใน Inverted Index เพื่อดึง Posting Lists
   - Merge Posting Lists ตาม Boolean Logic (AND/OR)
   - ใช้ WAND (Weighted AND) หรือ Block-Max WAND สำหรับ Top-K Retrieval
   - จำกัดจำนวน Candidates (เช่น Top 1,000) เพื่อ Performance

2. **Initial Scoring: TF-IDF / BM25 / การคำนวณคะแนนเบื้องต้น**
   - **TF (Term Frequency):** ความถี่ของ Term ใน Document (ยิ่งบ่อยยิ่งเกี่ยวข้อง)
   - **IDF (Inverse Document Frequency):** คำที่หายากมีน้ำหนักสูงกว่าคำทั่วไป
   - **BM25:** ปรับปรุงจาก TF-IDF โดยมี Saturation (TF ไม่โตไม่จำกัด) และ Document Length Normalization
   - คำนวณแยกตาม Field: Title (boost ×3), Body (×1), URL (×2), H1-H3 (×2)
   - สูตร BM25: `score = Σ IDF(q) × (TF(q,d) × (k1+1)) / (TF(q,d) + k1 × (1 - b + b × |d|/avgdl))`

3. **Static Signals / สัญญาณคงที่**
   - **PageRank:** วัดความสำคัญของหน้าเว็บจากจำนวนและคุณภาพของ Inbound Links
   - **Domain Authority:** คะแนนความน่าเชื่อถือของ Domain (คำนวณจาก Link Profile)
   - **URL Depth:** URL ที่สั้นกว่า / อยู่ใกล้ Root มักมีความสำคัญกว่า
   - คะแนนเหล่านี้คำนวณล่วงหน้า (Offline) และเก็บใน Document Metadata

4. **Freshness Signal / สัญญาณความใหม่**
   - **Last Modified Date:** วันที่แก้ไขล่าสุดของหน้าเว็บ
   - **Publish Date:** วันที่เผยแพร่ (ดึงจาก Structured Data / Meta Tags)
   - **Crawl Recency:** ระยะเวลาตั้งแต่ Crawl ล่าสุด
   - Freshness Weight ปรับตาม Query Type (เช่น News Query ต้องการ Freshness สูง)

5. **User Engagement Signals / สัญญาณพฤติกรรมผู้ใช้**
   - **Click-Through Rate (CTR):** อัตราการคลิกผลลัพธ์นี้เมื่อแสดงให้เห็น
   - **Dwell Time:** เวลาที่ผู้ใช้อยู่ในหน้าเว็บก่อนกลับมาหน้าค้นหา
   - **Bounce Rate:** อัตราการกลับมาหน้าค้นหาทันที (สัญญาณเชิงลบ)
   - **Pogo-sticking:** การคลิกเข้า-ออกหลายผลลัพธ์ (บ่งบอกว่าผลลัพธ์ไม่ตรง)
   - ใช้ Smoothing สำหรับ Documents ที่มี Engagement Data น้อย

6. **ML Re-ranking / การจัดอันดับใหม่ด้วย Machine Learning**
   - สร้าง Feature Vector จากทุก Signal (BM25, PageRank, Freshness, CTR, ...)
   - ใช้ Learning to Rank (LTR) Model: LambdaMART, RankNet, หรือ Neural Ranker
   - Train จาก Human Judgment Data และ Click Logs
   - Model Output → Final Relevance Score ต่อ Document
   - A/B Test Model ใหม่เทียบกับ Model เดิมก่อน Deploy

7. **Score Combination & Return Results / การรวมคะแนนและส่งผลลัพธ์**
   - รวมคะแนนจากทุก Phase ด้วย Weighted Sum (น้ำหนักปรับได้)
   - Sort ตาม Final Score จากมากไปน้อย
   - Apply Diversity: ลดการแสดงผลลัพธ์จาก Domain เดียวกันหลายรายการ
   - ส่ง Top-N Results (พร้อม Score, Metadata) ไปยัง Display Layer

---

### 5. Autocomplete / Suggest Flow / Flow ระบบเสนอคำค้นหา

```
┌─────────────────┐
│  User Types     │
│  Characters     │
│  in Search Box  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Debounce       │
│  (Wait 150-     │
│   300ms after   │
│   last keystroke│
│   before fire)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Local    │
│  Cache (Client) │
│  - Recent       │
│    Searches     │
│  - Prefix Match │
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
   │    │  API Request    │
   │    │  GET /suggest   │
   │    │  ?q=prefix&     │
   │    │   limit=10      │
   │    └────────┬────────┘
   │             │
   │             ▼
   │    ┌─────────────────┐
   │    │  Check Server   │
   │    │  Cache (Redis)  │
   │    └────────┬────────┘
   │             │
   │        ┌────┴────┐
   │        │         │
   │        ▼         ▼
   │    ┌──────┐  ┌──────┐
   │    │Hit   │  │Miss  │
   │    └──┬───┘  └──┬───┘
   │       │         │
   │       │         ▼
   │       │    ┌─────────────────┐
   │       │    │  Prefix Match   │
   │       │    │  (Trie /        │
   │       │    │   Completion    │
   │       │    │   Suggester)    │
   │       │    └────────┬────────┘
   │       │             │
   │       │             ▼
   │       │    ┌─────────────────┐
   │       │    │  Merge Sources  │
   │       │    │  - Popular      │
   │       │    │    Queries      │
   │       │    │  - Trending     │
   │       │    │  - Personal     │
   │       │    │    History      │
   │       │    └────────┬────────┘
   │       │             │
   │       │             ▼
   │       │    ┌─────────────────┐
   │       │    │  Rank & Filter  │
   │       │    │  - Popularity   │
   │       │    │  - Recency      │
   │       │    │  - Personalize  │
   │       │    │  - Safe Search  │
   │       │    └────────┬────────┘
   │       │             │
   │       │             ▼
   │       │    ┌─────────────────┐
   │       │    │  Cache Result   │
   │       │    │  in Redis       │
   │       │    │  (TTL: 5 min)   │
   │       │    └────────┬────────┘
   │       │             │
   │       ◄─────────────┘
   │
   ▼
┌─────────────────┐
│  Display        │
│  Suggestions    │
│  (Dropdown)     │
│  - Highlighted  │
│    Match        │
│  - Category     │
│  - Icon         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Debounce / การหน่วงเวลา**
   - ไม่ส่ง Request ทุกครั้งที่ผู้ใช้กดปุ่ม → รอ 150-300ms หลังการกดปุ่มสุดท้าย
   - ยกเลิก Request ก่อนหน้าที่ยังไม่ได้ Response (Cancel Previous Request)
   - ลดภาระ Server และป้องกัน Race Condition ของ Response

2. **Client-side Cache / แคชฝั่ง Client**
   - เก็บ Suggestion ล่าสุดใน Memory / LocalStorage
   - ถ้า Prefix ที่พิมพ์ตรงกับที่แคชไว้ → แสดงผลทันทีไม่ต้องรอ Server
   - เก็บ Recent Searches ของผู้ใช้สำหรับ Personalization

3. **Prefix Matching / การจับคู่คำนำหน้า**
   - ใช้ Trie Data Structure หรือ Elasticsearch Completion Suggester
   - ค้นหา Queries ที่เริ่มต้นด้วย Prefix ที่ผู้ใช้พิมพ์
   - รองรับ Fuzzy Matching (พิมพ์ผิดเล็กน้อยยังแนะนำได้)
   - จำกัดผลลัพธ์สูงสุด 10 รายการ

4. **Merge Multiple Sources / การรวมแหล่งข้อมูล**
   - **Popular Queries:** Query ที่ถูกค้นหาบ่อย (นับจาก Query Logs)
   - **Trending Queries:** Query ที่มีปริมาณเพิ่มขึ้นอย่างรวดเร็ว
   - **Personal History:** ประวัติการค้นหาของผู้ใช้คนนั้น
   - **Product/Entity Suggestions:** ชื่อสินค้า, สถานที่, บุคคล ที่ตรงกับ Prefix

5. **Rank, Filter & Personalization / การจัดอันดับและกรอง**
   - จัดอันดับตาม Popularity Score × Recency × Personalization Weight
   - กรอง Inappropriate Content (Safe Search Filter)
   - เพิ่ม Weight ให้ Query ที่ผู้ใช้เคยค้นหา
   - แยกตาม Category/Type (เช่น "สินค้า", "บทความ", "คำค้นหา")

6. **Caching Strategy / กลยุทธ์การแคช**
   - Server Cache (Redis): TTL 5 นาที สำหรับ Popular Prefixes
   - Precompute Suggestions สำหรับ Prefix ยอดนิยม (Top 10,000)
   - Warm Cache เมื่อ Trending Queries เปลี่ยน
   - Client Cache: เก็บ Response ไว้ใน Memory ตลอด Session

7. **Display / การแสดงผล**
   - แสดง Dropdown ใต้ Search Box ทันทีที่ได้ผลลัพธ์
   - Highlight ส่วนที่ตรงกับ Prefix ด้วยตัวหนา
   - แสดง Icon/Category ข้างคำแนะนำ (เช่น ไอคอนนาฬิกา สำหรับ Recent Search)
   - รองรับ Keyboard Navigation (Arrow Up/Down, Enter)

---

### 6. Faceted Search / Filter Flow / Flow การค้นหาแบบ Facet และ Filter

```
┌─────────────────┐
│  User Submits   │
│  Search Query   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Execute Main   │
│  Search Query   │
│  (Get Result    │
│   Set)          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Extract Facets │
│  from Results   │
│  - Category     │
│  - Price Range  │
│  - Brand        │
│  - Rating       │
│  - Date Range   │
│  - Location     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Count per      │
│  Facet Value    │
│  (Aggregation)  │
│  - Category:    │
│    Electronics  │
│    (1,234)      │
│  - Brand:       │
│    Samsung (56) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Display Facets │
│  in Sidebar     │
│  with Counts    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  User Selects   │
│  Filter(s)      │
│  - Checkbox     │
│  - Range Slider │
│  - Date Picker  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply Filter   │
│  to Query       │
│  (Add Filter    │
│   Clauses)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Re-execute     │
│  Search with    │
│  Filters        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Recalculate    │
│  Facet Counts   │
│  (Reflect       │
│   Active        │
│   Filters)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update UI      │
│  - Results      │
│  - Facet Counts │
│  - Active       │
│    Filters Tag  │
│  - URL Params   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Execute Main Search / การค้นหาหลัก**
   - ค้นหาจาก Query ที่ผู้ใช้พิมพ์ (ไม่มี Filter)
   - ได้ Result Set เต็มสำหรับการคำนวณ Facets
   - ใช้ Elasticsearch Aggregation หรือ Solr Faceting

2. **Extract Facets / การดึง Facet**
   - กำหนด Facet Fields ที่ต้องการแสดง (เช่น Category, Brand, Price, Rating)
   - Facet เป็น Field ที่มีค่าจำกัด (Finite Values) หรือเป็น Range
   - ดึงค่าที่เป็นไปได้ทั้งหมดจาก Result Set

3. **Count per Facet Value / การนับจำนวนต่อ Facet**
   - นับจำนวน Documents ในแต่ละ Facet Value (Aggregation)
   - เช่น Category: "Electronics" (1,234), "Clothing" (567)
   - สำหรับ Numeric Field → สร้าง Range Buckets (เช่น ราคา 0-100, 100-500, 500+)
   - เรียงลำดับ Facet Values ตามจำนวน (มากไปน้อย) หรือตาม Alphabet

4. **Display Facets / การแสดง Facet**
   - แสดง Facet ใน Sidebar พร้อมจำนวน Documents
   - ใช้ Checkbox สำหรับ Multi-select Facet (เช่น Brand)
   - ใช้ Range Slider สำหรับ Numeric Range (เช่น Price)
   - ใช้ Date Picker สำหรับ Date Range
   - ซ่อน Facet Values ที่มีจำนวน 0

5. **Apply Filters / การใช้ตัวกรอง**
   - เมื่อผู้ใช้เลือก Filter → เพิ่ม Filter Clause เข้า Query
   - รองรับ Multi-select (เลือกหลาย Brand พร้อมกัน → OR Logic)
   - รองรับ Cross-facet Filtering (Brand AND Price Range → AND Logic)
   - อัปเดต URL Parameters เพื่อให้ Shareable / Bookmarkable

6. **Re-execute with Filters / การค้นหาใหม่พร้อม Filter**
   - ส่ง Query ใหม่พร้อม Filter Clauses ไปยัง Search Engine
   - ใช้ Post-filter (Filter หลังจาก Score) สำหรับ Facet ปัจจุบัน
   - ใช้ Filter Query (fq) สำหรับ Facet อื่นเพื่อให้ Count ถูกต้อง

7. **Recalculate Facet Counts / การคำนวณ Facet ใหม่**
   - คำนวณ Count ใหม่โดยคำนึงถึง Filters ที่เลือกอยู่
   - Facet ที่ถูก Filter → แสดง Count เฉพาะผลลัพธ์ที่ผ่าน Filter อื่น
   - ป้องกัน "Dead-end" (ผู้ใช้เลือก Filter แล้วไม่มีผลลัพธ์)
   - อัปเดต UI: Results, Facet Counts, Active Filter Tags

---

### 7. Search Results Display Flow / Flow การแสดงผลลัพธ์การค้นหา

```
┌─────────────────┐
│  Receive Ranked │
│  Results from   │
│  Ranking Engine │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Snippet        │
│  Generation     │
│  - Extract Best │
│    Matching     │
│    Passage      │
│  - Truncate to  │
│    ~160 chars   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Keyword        │
│  Highlighting   │
│  - Bold Match   │
│    Terms in     │
│    Title        │
│  - Bold Match   │
│    in Snippet   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Rich Snippet   │
│  Enhancement    │
│  - Star Rating  │
│  - Price        │
│  - Thumbnail    │
│  - Breadcrumb   │
│  - Sitelinks    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Pagination     │
│  - Page Size    │
│    (10/20/50)   │
│  - Total Count  │
│  - Page Nav     │
│  - Deep Paging  │
│    Guard        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Related        │
│  Searches       │
│  - Co-occurring │
│    Queries      │
│  - "People also │
│    search for"  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Render Search  │
│  Results Page   │
│  (SERP)         │
│  - Query Info   │
│  - Results List │
│  - Facets       │
│  - Pagination   │
│  - Suggestions  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Snippet Generation / การสร้าง Snippet**
   - ดึง Stored Content ของ Document (Title, Body Text Preview)
   - หา Passage ที่ Match กับ Query Terms มากที่สุด
   - ตัดให้ได้ความยาวประมาณ 150-160 ตัวอักษร โดยไม่ตัดกลางคำ
   - ถ้า Document ไม่มี Stored Content → ใช้ Meta Description
   - สำหรับ Structured Data → สร้าง Rich Snippet (Rating, Price, etc.)

2. **Keyword Highlighting / การเน้นคำค้นหา**
   - เน้น (Bold / `<em>`) Query Terms ที่ปรากฏใน Title และ Snippet
   - รองรับ Stemmed Matches (เช่น ค้นหา "running" → เน้นคำ "run" ด้วย)
   - Highlight ใน URL ด้วย (เช่น example.com/**keyword**/page)
   - ใช้ HTML Entity Encoding ป้องกัน XSS ใน Highlighted Text

3. **Rich Snippet Enhancement / การเพิ่ม Rich Snippet**
   - **Star Rating:** แสดงดาวจาก Schema.org Review Markup
   - **Price:** แสดงราคาจาก Product Schema
   - **Thumbnail:** แสดงรูปภาพจาก Open Graph / Schema.org
   - **Breadcrumb:** แสดงเส้นทางจาก Breadcrumb Structured Data
   - **Sitelinks:** แสดงลิงก์ย่อยสำหรับเว็บที่มี Authority สูง

4. **Pagination / การแบ่งหน้า**
   - แบ่งผลลัพธ์เป็นหน้า (Default: 10 ผลลัพธ์/หน้า)
   - แสดงจำนวนผลลัพธ์โดยประมาณ ("ประมาณ 1,234,000 ผลลัพธ์")
   - ใช้ Cursor-based Pagination สำหรับ Deep Paging (แทน Offset)
   - จำกัด Maximum Pages (เช่น ไม่เกิน 100 หน้า) เพื่อ Performance
   - แสดง Page Navigation (Previous / 1 2 3 ... / Next)

5. **Related Searches / การค้นหาที่เกี่ยวข้อง**
   - วิเคราะห์ Co-occurring Queries จาก Query Logs (คนที่ค้นหา X มักค้นหา Y ด้วย)
   - ใช้ Word Embedding / Topic Model หา Related Terms
   - แสดง "People also search for" หรือ "คำค้นหาที่เกี่ยวข้อง"
   - แสดงท้าย SERP หรือเมื่อผู้ใช้เลื่อนลงมาถึง

6. **Render SERP / การแสดงหน้าผลลัพธ์**
   - แสดง Query Info: จำนวนผลลัพธ์, เวลาที่ใช้ค้นหา (เช่น "0.42 วินาที")
   - แสดง Results List: Title (link), URL (breadcrumb), Snippet, Rich Data
   - แสดง Facets/Filters ใน Sidebar
   - แสดง Pagination ท้ายหน้า
   - แสดง "Did You Mean" / Spell Correction ที่ด้านบน (ถ้ามี)
   - Lazy Load Images / Thumbnails สำหรับ Performance

---

### 8. Personalized Search Flow / Flow การค้นหาแบบส่วนตัว

```
┌─────────────────┐
│  User Submits   │
│  Search Query   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Identify User  │
│  - Logged In?   │
│    → User ID    │
│  - Anonymous?   │
│    → Session /  │
│      Cookie     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Load User      │
│  Profile        │
│  - Search       │
│    History      │
│  - Click        │
│    Behavior     │
│  - Preferences  │
│  - Interests    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Context        │
│  Signals        │
│  - Location     │
│    (Geo IP)     │
│  - Language     │
│  - Device Type  │
│  - Time of Day  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Personalize    │
│  Query          │
│  - Boost Topics │
│    of Interest  │
│  - Boost Local  │
│    Results      │
│  - Re-weight    │
│    Features     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Execute        │
│  Personalized   │
│  Ranking        │
│  (Standard      │
│   Ranking +     │
│   Personal      │
│   Boost)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  A/B Test       │
│  Assignment     │
│  - Control:     │
│    No Personal  │
│  - Variant:     │
│    Personalized │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Return         │
│  Personalized   │
│  Results        │
│  + Log for      │
│    Analytics    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **User Identification / การระบุตัวผู้ใช้**
   - ผู้ใช้ที่ Login → ใช้ User ID ดึง Profile จาก Database
   - ผู้ใช้ Anonymous → ใช้ Session ID / Cookie เก็บ Behavior ชั่วคราว
   - รองรับ Cross-device: ถ้า Login → Merge Profile จากหลายอุปกรณ์
   - ปฏิบัติตาม Privacy Policy (GDPR/PDPA) ให้ผู้ใช้ Opt-out ได้

2. **Load User Profile / การโหลดโปรไฟล์ผู้ใช้**
   - **Search History:** ประวัติ Query ที่เคยค้นหา (เก็บ 90 วันล่าสุด)
   - **Click Behavior:** Documents ที่เคยคลิก, Dwell Time, Categories ที่สนใจ
   - **Explicit Preferences:** ภาษา, หมวดหมู่ที่ชอบ, Safe Search Setting
   - **Inferred Interests:** สร้าง Interest Vector จาก Click History (Topic Model)
   - เก็บ Profile ใน Redis สำหรับ Low Latency Access

3. **Context Signals / สัญญาณบริบท**
   - **Location:** ตรวจจับจาก Geo IP → Boost ผลลัพธ์ใกล้เคียง
   - **Language:** ภาษาของ Browser / OS → เลือกภาษาผลลัพธ์
   - **Device Type:** Mobile / Desktop → ปรับ Layout และ Result Types
   - **Time of Day:** สำหรับ Time-sensitive Content (เช่น ร้านอาหาร → ช่วงกลางวัน)

4. **Personalize Query / การปรับ Query ตามผู้ใช้**
   - Boost Topics ที่ผู้ใช้สนใจ (เช่น ถ้าชอบ Tech → Boost Tech Content)
   - Boost Local Results ตาม Location (เช่น ค้นหา "ร้านกาแฟ" → แสดงร้านใกล้บ้าน)
   - Re-weight Ranking Features ตาม User Segment
   - ไม่ Personalize มากเกินไป → เก็บ Diversity ของผลลัพธ์ (Filter Bubble Prevention)

5. **Personalized Ranking / การจัดอันดับแบบส่วนตัว**
   - นำ Standard Ranking Score + Personal Boost Score รวมกัน
   - Personal Boost = f(Interest Similarity, Location Proximity, Recency)
   - น้ำหนัก Personal Boost อยู่ที่ 10-30% ของ Total Score (ไม่ Override Relevance)
   - ถ้าผู้ใช้ Opt-out → ใช้ Standard Ranking เท่านั้น

6. **A/B Testing / การทดสอบ A/B**
   - สุ่มผู้ใช้เข้า Control Group (ไม่ Personalize) หรือ Variant Group (Personalize)
   - วัด Metrics: CTR, Dwell Time, Search Satisfaction, Queries per Session
   - ใช้ Statistical Significance Test ก่อน Deploy Personalization ใหม่
   - รองรับ Multi-variate Testing สำหรับหลาย Personalization Strategies

7. **Log & Feedback Loop / การบันทึกและ Feedback**
   - บันทึก Query + Results + Click + Personalization Config ลง Analytics
   - ใช้ Click Data อัปเดต User Profile (Feedback Loop)
   - Retrain Interest Model เป็นระยะ (เช่น ทุก 24 ชั่วโมง)
   - วิเคราะห์ Personalization Impact ต่อ Search Quality

---

### 9. Search Analytics Flow / Flow การวิเคราะห์การค้นหา

```
┌─────────────────┐
│  User Performs   │
│  Search Action  │
│  (Query/Click/  │
│   Scroll)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Capture Event  │
│  - Query Text   │
│  - Timestamp    │
│  - User ID      │
│  - Session ID   │
│  - Device Info  │
│  - Results      │
│    Shown        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send to Event  │
│  Stream         │
│  (Kafka /       │
│   Kinesis)      │
└────────┬────────┘
         │
    ┌────┴─────────────┐
    │                  │
    ▼                  ▼
┌──────────┐    ┌──────────┐
│Real-time │    │Batch     │
│Pipeline  │    │Pipeline  │
│(Flink /  │    │(Spark /  │
│ Storm)   │    │ Hadoop)  │
└────┬─────┘    └────┬─────┘
     │               │
     ▼               ▼
┌──────────┐    ┌──────────┐
│Live      │    │Daily /   │
│Dashboard │    │Weekly    │
│- QPS     │    │Reports   │
│- Latency │    │- Top     │
│- Errors  │    │  Queries │
└──────────┘    │- CTR     │
                │- Zero    │
                │  Results │
                └────┬─────┘
                     │
                     ▼
                ┌──────────┐
                │Insights  │
                │& Alerts  │
                │- Trending│
                │- Anomaly │
                │- Quality │
                │  Score   │
                └──────────┘
```

**ขั้นตอนการทำงาน:**

1. **Query Logging / การบันทึก Query**
   - บันทึกทุก Search Event: Query Text, Timestamp, User/Session ID
   - บันทึก Context: Device, Location, Language, Referrer
   - บันทึก Results: Documents แสดงผล, Position, Scores
   - ใช้ Async Logging (ไม่กระทบ Search Latency)
   - Anonymize/Hash User Data ตาม Privacy Policy

2. **Click-Through Tracking / การติดตามการคลิก**
   - บันทึกทุกครั้งที่ผู้ใช้คลิกผลลัพธ์: Query, Clicked URL, Position, Timestamp
   - คำนวณ **CTR (Click-Through Rate):** Clicks / Impressions ต่อ Position
   - วัด **Mean Reciprocal Rank (MRR):** ตำแหน่งเฉลี่ยของ First Click
   - ตรวจจับ **Skip Patterns:** ผลลัพธ์ที่ถูกข้ามบ่อย → อาจ Relevance ต่ำ

3. **Zero Result Query Analysis / การวิเคราะห์ Query ที่ไม่มีผลลัพธ์**
   - ตรวจจับ Query ที่ Return 0 Results
   - จัดกลุ่มตาม Category: Typo, Missing Content, Niche Query
   - สร้าง Report สำหรับ Content Team → เพิ่มเนื้อหาที่ขาด
   - ปรับ Spell Check / Synonym Dictionary ตาม Zero Result Patterns

4. **Popular Searches / การวิเคราะห์คำค้นหายอดนิยม**
   - นับ Query Frequency แบบ Real-time (ใช้ Count-Min Sketch / HyperLogLog)
   - สร้าง Top Queries Report: Daily, Weekly, Monthly
   - ตรวจจับ **Trending Queries:** Query ที่ Volume เพิ่มผิดปกติ
   - ใช้ Popular Queries เป็น Input สำหรับ Autocomplete

5. **Real-time Pipeline / Pipeline แบบ Real-time**
   - Stream Events ผ่าน Kafka / Kinesis
   - ประมวลผลด้วย Apache Flink / Storm สำหรับ Live Metrics
   - แสดง Live Dashboard: QPS (Queries per Second), p99 Latency, Error Rate
   - แจ้งเตือนเมื่อ Metrics ผิดปกติ (เช่น Latency spike, Error rate สูง)

6. **Batch Pipeline / Pipeline แบบ Batch**
   - ประมวลผล Query Logs ด้วย Spark / Hadoop ทุกวัน
   - สร้าง Reports: Top Queries, CTR per Position, Zero Result Rate
   - คำนวณ Search Quality Metrics: NDCG, MAP, MRR
   - วิเคราะห์ Long-tail Queries, Session Analysis, Funnel Analysis

7. **Insights & Alerts / ข้อมูลเชิงลึกและการแจ้งเตือน**
   - **Trending Detection:** ตรวจจับ Query ที่กำลังเป็นที่นิยม (Spike Detection)
   - **Anomaly Detection:** ตรวจจับความผิดปกติ (เช่น QPS ลดลงกะทันหัน)
   - **Quality Score:** คำนวณ Overall Search Quality Score จากหลาย Metrics
   - สร้าง Actionable Insights สำหรับทีม: ปรับ Synonyms, เพิ่ม Content, Fix Ranking

---

### 10. Real-time Index Update Flow / Flow การอัปเดต Index แบบ Real-time

```
┌─────────────────┐
│  Document       │
│  Change Event   │
│  - Create       │
│  - Update       │
│  - Delete       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Publish to     │
│  Message Queue  │
│  (Kafka Topic:  │
│   index-updates)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Index Update   │
│  Consumer       │
│  (Worker Pool)  │
└────────┬────────┘
         │
    ┌────┴─────────────┐
    │                  │
    ▼                  ▼
┌──────────┐    ┌──────────┐
│Delta     │    │Full      │
│Indexing  │    │Re-index  │
│(Single   │    │(Batch    │
│ Doc)     │    │ Rebuild) │
└────┬─────┘    └────┬─────┘
     │               │
     ▼               │
┌──────────┐         │
│Process   │         │
│Document  │         │
│- Analyze │         │
│- Tokenize│         │
│- Build   │         │
│  Partial │         │
│  Index   │         │
└────┬─────┘         │
     │               │
     ▼               │
┌──────────┐         │
│Write to  │         │
│In-Memory │         │
│Buffer    │         │
│(Translog)│         │
└────┬─────┘         │
     │               │
     ▼               │
┌──────────────┐     │
│Near-Real-Time│     │
│Refresh       │     │
│(Every 1s)    │     │
│- Flush Buffer│     │
│  to Segment  │     │
│- Make        │     │
│  Searchable  │     │
└──────┬───────┘     │
       │             │
       ▼             │
┌──────────────┐     │
│Replicate to  │◄────┘
│Replica Shards│
└──────┬───────┘
       │
       ▼
┌──────────────┐
│Verify        │
│Consistency   │
│- Primary vs  │
│  Replica     │
│- Version     │
│  Check       │
│- Conflict    │
│  Resolution  │
└──────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Document Change Event / เหตุการณ์เปลี่ยนแปลงเอกสาร**
   - Source System (CMS, Database, API) ส่ง Change Event เมื่อ Document ถูกสร้าง/แก้ไข/ลบ
   - Event ประกอบด้วย: Document ID, Change Type (CREATE/UPDATE/DELETE), Payload, Timestamp
   - ใช้ Change Data Capture (CDC) เช่น Debezium สำหรับ Database Changes
   - ใช้ Webhook สำหรับ External Content Sources

2. **Message Queue / คิวข้อความ**
   - Publish Change Events ไป Kafka Topic (`index-updates`)
   - Kafka ทำหน้าที่ Buffer และรับประกัน Ordering per Partition (by Document ID)
   - รองรับ Replay: ถ้า Consumer ล้ม สามารถ Replay จาก Offset ที่ค้างไว้
   - ใช้ Schema Registry สำหรับ Event Schema Evolution

3. **Delta Indexing / การ Index แบบเฉพาะส่วน**
   - สำหรับ Single Document Change → ไม่ต้อง Re-index ทั้งหมด
   - ประมวลผล Document เดียว: Analyze, Tokenize, Build Partial Index
   - **Create:** เพิ่ม Document ใหม่เข้า Index
   - **Update:** ทำ Soft Delete เอกสารเก่า + เพิ่มเวอร์ชันใหม่
   - **Delete:** ทำ Soft Delete (Mark as Deleted) → Hard Delete ตอน Segment Merge

4. **In-Memory Buffer & Translog / Buffer และ Translog**
   - เขียน Document ลง In-Memory Buffer ก่อน (เร็วมาก)
   - เขียน Transaction Log (Translog) ลง Disk เพื่อ Durability
   - ถ้า Node ล้ม → Recover จาก Translog ได้
   - Buffer จะถูก Flush เป็น Segment เมื่อเต็มหรือตาม Schedule

5. **Near-Real-Time (NRT) Refresh / การรีเฟรชแบบเกือบ Real-time**
   - ทุก 1 วินาที (ค่า Default ของ Elasticsearch) → Flush Buffer เป็น New Segment
   - Segment ใหม่จะ Searchable ทันทีหลัง Refresh
   - ผู้ใช้จะเห็น Document ใหม่ภายใน 1-2 วินาทีหลัง Change Event
   - สามารถปรับ Refresh Interval ตามความต้องการ (เช่น 100ms สำหรับ Near-instant)

6. **Replication / การทำสำเนา**
   - หลังจากเขียน Primary Shard → Replicate ไปยัง Replica Shards
   - Replica ทำให้ Search มี High Availability (ถ้า Primary ล้ม → Replica ขึ้นมาแทน)
   - Full Re-index: สร้าง Index ใหม่ทั้งหมดแบบ Background → Swap Alias เมื่อเสร็จ
   - ใช้ Blue-Green Indexing สำหรับ Full Re-index (ไม่กระทบ Search ที่กำลังให้บริการ)

7. **Consistency Verification / การตรวจสอบความสอดคล้อง**
   - ตรวจสอบ Version ของ Document: ป้องกัน Out-of-order Updates
   - ใช้ Optimistic Concurrency Control (Version Number / Sequence Number)
   - Conflict Resolution: Last-Write-Wins หรือ Custom Merge Logic
   - Periodic Consistency Check: เทียบจำนวน Documents ระหว่าง Source กับ Index
   - Alert เมื่อพบ Inconsistency → Trigger Selective Re-index

---

## 📝 Notes / หมายเหตุ

### Performance & Caching / ประสิทธิภาพและการแคช

- **Search Latency Target:** p50 < 50ms, p95 < 200ms, p99 < 500ms
- **Query Cache:** Cache ผลลัพธ์ของ Query ที่ถูกค้นหาบ่อย (Redis, TTL 5-30 นาที)
- **Filter Cache:** Cache Bitsets ของ Filter ที่ใช้บ่อย (ไม่เปลี่ยนบ่อย)
- **Field Data Cache:** Cache Field Values สำหรับ Sorting และ Aggregation
- **Request Cache:** Cache ผลลัพธ์ Aggregation ที่ไม่เปลี่ยนบ่อย
- **Autocomplete Cache:** Precompute และ Cache Suggestions สำหรับ Top Prefixes
- **Warm-up Strategy:** Warm Cache ล่วงหน้าเมื่อ Deploy Node ใหม่
- **Connection Pooling:** ใช้ Connection Pool สำหรับ Search Node Connections

### Scalability / ความสามารถในการขยาย

- **Horizontal Scaling:** เพิ่ม Search Nodes สำหรับ Read Throughput
- **Sharding Strategy:** แบ่ง Index ตาม Hash ของ Document ID หรือตาม Time-based
- **Shard Sizing:** แนะนำ 10-50 GB ต่อ Shard สำหรับ Elasticsearch
- **Replica Count:** อย่างน้อย 1 Replica ต่อ Shard สำหรับ High Availability
- **Coordinator Node:** ใช้ Coordinator Node สำหรับ Query Distribution
- **Cross-Cluster Search:** รองรับ Search ข้าม Cluster สำหรับ Multi-region
- **Auto-Scaling:** ปรับจำนวน Search Nodes ตาม QPS (Queries per Second)
- **Rate Limiting:** จำกัด QPS ต่อ User / API Key เพื่อป้องกัน Abuse

### Relevancy Tuning / การปรับแต่ง Relevancy

- **Boost Configuration:** ปรับ Field Weights (Title, Body, URL) ผ่าน Config ไม่ต้อง Re-deploy
- **Synonym Dictionary:** Maintain Synonym File (ปรับได้โดยไม่ต้อง Re-index)
- **Stop Words List:** ปรับตามภาษาและ Domain (เช่น E-commerce มี Stop Words ต่างจาก News)
- **Custom Scoring Functions:** ใช้ Function Score / Script Score สำหรับ Business Logic
- **Relevance Testing:** ใช้ Relevance Test Suite (Query + Expected Top Results) ทดสอบก่อน Deploy
- **Offline Evaluation:** คำนวณ NDCG, MAP, MRR จาก Human Judgments
- **Online Evaluation:** A/B Test Ranking Changes วัด CTR, Dwell Time, Satisfaction
- **Query Classification:** จำแนกประเภท Query (Navigational, Informational, Transactional) → ใช้ Ranking Strategy ต่างกัน

### Security / ความปลอดภัย

- **Input Sanitization:** ป้องกัน Injection ใน Query (SQL/NoSQL/Elasticsearch Injection)
- **Rate Limiting:** จำกัดจำนวน Requests ต่อ IP / User / API Key
- **Authentication:** ใช้ API Key / JWT สำหรับ Search API
- **Authorization:** Document-level Security (ผู้ใช้เห็นเฉพาะ Documents ที่มีสิทธิ์)
- **Audit Logging:** บันทึก Query Logs สำหรับ Security Audit
- **Data Encryption:** Encrypt Index at Rest (AES-256) และ In Transit (TLS 1.3)
- **PII Protection:** ไม่ Index ข้อมูลส่วนบุคคล (PII) หรือ Mask ก่อน Index
- **Safe Search:** กรอง Inappropriate Content ออกจากผลลัพธ์ (Content Classification)
- **DDoS Protection:** ใช้ WAF และ Rate Limiting ป้องกัน Search API

### Elasticsearch / Algolia / Search Engine Integration / การเชื่อมต่อ Search Engine

| Feature | Elasticsearch | Algolia | Solr | Meilisearch |
| --- | --- | --- | --- | --- |
| **Deployment** | Self-hosted / Cloud | SaaS Only | Self-hosted | Self-hosted |
| **Latency** | 10-100ms | 1-20ms | 10-100ms | 1-50ms |
| **Scalability** | Excellent (Sharding) | Managed | Good (SolrCloud) | Moderate |
| **Full-text Search** | Excellent | Excellent | Excellent | Good |
| **Analytics** | Kibana Built-in | Built-in Dashboard | Limited | Basic |
| **Faceted Search** | Aggregations | Built-in Facets | Faceting API | Filterable Attributes |
| **Autocomplete** | Completion Suggester | InstantSearch | Suggester | Search-as-you-type |
| **Thai Language** | ICU Plugin | Limited | ICU Tokenizer | Limited |
| **Pricing** | Free (Self-host) | Per Query | Free (Self-host) | Free (Self-host) |
| **Best For** | Large Scale / Custom | Speed / SaaS | Enterprise / Legacy | Lightweight / Simple |

**Elasticsearch Integration Tips:**
- ใช้ Index Aliases สำหรับ Zero-downtime Re-indexing
- กำหนด Mapping อย่างชัดเจน (ไม่ใช้ Dynamic Mapping ใน Production)
- ใช้ Bulk API สำหรับ Batch Indexing
- ตั้ง Circuit Breaker เพื่อป้องกัน OOM
- Monitor ด้วย `_cluster/health`, `_cat/shards`, `_nodes/stats`

**Algolia Integration Tips:**
- ใช้ InstantSearch.js / React InstantSearch สำหรับ Frontend
- ตั้ง Searchable Attributes, Custom Ranking ใน Dashboard
- ใช้ Rules สำหรับ Merchandising (Promote/Hide Results)
- ตั้ง Synonyms และ Alternatives ผ่าน API

### Integration Points / จุดเชื่อมต่อกับระบบอื่น

| ระบบที่เชื่อมต่อ | ลักษณะการเชื่อมต่อ | รายละเอียด |
| --- | --- | --- |
| CMS / Content Service | Event-driven (CDC/Webhook) | รับ Document Changes สำหรับ Real-time Indexing |
| User Management | REST API | ดึง User Profile สำหรับ Personalization |
| Authentication | JWT Verification | ตรวจสอบสิทธิ์ Search API และ Document-level Access |
| Analytics Platform | Event Streaming (Kafka) | ส่ง Query/Click Events สำหรับ Reporting |
| Redis | TCP | Cache: Query Results, Suggestions, User Profiles |
| Message Queue (Kafka) | Kafka Protocol | Index Update Events, Analytics Events |
| ML Platform | gRPC / REST | LTR Model Serving, Query Classification |
| CDN (CloudFlare) | HTTPS | Cache Static Search Results, API Gateway |
| Monitoring (Prometheus) | Pull Metrics | Search Latency, QPS, Error Rate, Index Size |

### Error Handling Strategy / กลยุทธ์การจัดการข้อผิดพลาด

- **Search Timeout:** กำหนด Timeout 5 วินาที → Return Partial Results ถ้า Timeout
- **Shard Failure:** ถ้า Shard ไม่ตอบ → Return Partial Results จาก Shards ที่ตอบ + Warning
- **Index Update Failure:** Retry 3 ครั้ง ด้วย Exponential Backoff → Dead Letter Queue
- **Circuit Breaker:** ถ้า Error Rate > 50% → Open Circuit → Return Cached Results / Fallback
- **Graceful Degradation:** ถ้า Personalization Service ล้ม → ใช้ Standard Ranking แทน
- **Monitoring & Alerting:** แจ้งเตือนเมื่อ Latency สูง, QPS ลด, Error Rate เพิ่ม

### Monitoring Metrics / เมตริกสำหรับตรวจสอบ

| Metric | คำอธิบาย | Alert Threshold |
| --- | --- | --- |
| Search Latency (p99) | เวลาตอบ Query | > 500ms |
| QPS (Queries/sec) | ปริมาณ Query ต่อวินาที | ลดลง > 30% จาก Baseline |
| Error Rate | อัตราความผิดพลาด | > 1% |
| Zero Result Rate | อัตรา Query ที่ไม่มีผลลัพธ์ | > 10% |
| Index Lag | Delay ระหว่าง Change Event ถึง Searchable | > 30 วินาที |
| Cache Hit Rate | อัตราการ Hit Cache | < 70% |
| Shard Health | สถานะ Shard (Green/Yellow/Red) | Yellow หรือ Red |
| JVM Heap Usage | การใช้ Memory ของ Search Nodes | > 85% |
| Disk Usage | พื้นที่ดิสก์ของ Index | > 80% |
| Indexing Rate | จำนวน Documents ที่ Index ต่อวินาที | ลดลง > 50% |

---

**Last Updated:** February 24, 2026
