# Data Pipeline / ETL System Flow / Flow ระบบ Data Pipeline และ ETL

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ Data Pipeline และ ETL ครอบคลุมกระบวนการสำคัญตั้งแต่การเชื่อมต่อแหล่งข้อมูล, Extract, Transform, Load, Scheduling, Data Quality, Error Handling และ Monitoring

---

## 🔄 Core Flows / Flow หลัก

### 1. Source Connection Flow / Flow การเชื่อมต่อแหล่งข้อมูล

```
┌─────────────────┐
│  Register Data  │
│  Source         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Configure      │
│  Connection     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Test           │
│  Connection     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Debug & Retry
   ▼
┌─────────────────┐
│  Schema         │
│  Discovery      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Map Source to   │
│  Target Schema  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Save & Enable  │
│  Connection     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Register Source / ลงทะเบียนแหล่งข้อมูล**
   - ระบุประเภท: Database, API, File, Stream
   - ตั้งชื่อ Connection
   - กำหนด Owner Team

2. **Configure Connection / ตั้งค่าการเชื่อมต่อ**
   - Database: Host, Port, Username, Password, Database
   - API: Base URL, API Key, Auth Method
   - File: S3 Path, File Format (CSV, JSON, Parquet)

3. **Test Connection / ทดสอบการเชื่อมต่อ**
   - ตรวจสอบ Network Connectivity
   - ตรวจสอบ Credentials
   - ตรวจสอบ Permissions

4. **Schema Discovery / ค้นพบ Schema**
   - ดึง Table/Collection List
   - ดึง Column Names & Data Types
   - ตรวจสอบ Primary Keys, Indexes

5. **Schema Mapping / แม็ป Schema**
   - แม็ป Source Columns ► Target Columns
   - กำหนด Type Conversion
   - กำหนด Default Values

6. **Enable / เปิดใช้งาน**
   - บันทึก Configuration
   - เข้ารหัส Credentials
   - ตั้งค่า Connection Pool

---

### 2. Extract Flow / Flow การดึงข้อมูล

```
┌─────────────────┐
│  Trigger        │
│  Extract Job    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Determine      │
│  Extract Mode   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Full  │  │Incremental│
│Load  │  │(CDC)     │
└──┬───┘  └──┬───────┘
   │         │
   └────┬────┘
        │
        ▼
┌─────────────────┐
│  Read from      │
│  Source         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Write to       │
│  Staging Area   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Log Extract    │
│  Metadata       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Trigger Job / เริ่มงาน Extract**
   - Schedule-based (Cron)
   - Event-based (CDC Trigger)
   - Manual Trigger

2. **Extract Mode / โหมดการดึง**
   - Full Load: ดึงข้อมูลทั้งหมด (ครั้งแรก/รายวัน)
   - Incremental: ดึงเฉพาะข้อมูลที่เปลี่ยนแปลง
   - CDC (Change Data Capture): Real-time ผ่าน Debezium/Kafka Connect

3. **Read Source / อ่านข้อมูลจากต้นทาง**
   - Database: SELECT Query with Pagination
   - API: Paginated API Calls
   - File: Read from S3/GCS

4. **Staging / เขียนไป Staging**
   - เขียนไป Staging Area (Raw Zone)
   - เก็บในรูปแบบ Parquet/Avro
   - Partitioned by Date

5. **Log Metadata / บันทึก Metadata**
   - จำนวน Records ที่ดึง
   - เวลาที่ใช้
   - Watermark (Last Extracted Timestamp)

---

### 3. Transform Flow / Flow การแปลงข้อมูล

```
┌─────────────────┐
│  Read from      │
│  Staging        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Data Cleaning  │
│  & Validation   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Business Logic │
│  Transform      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Enrichment     │
│  (Join/Lookup)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Aggregation    │
│  & Calculation  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Write to       │
│  Processed Zone │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Read Staging / อ่านจาก Staging**
   - อ่านข้อมูล Raw จาก Staging Area
   - กำหนด Partition ที่จะ Process
   - Schema Validation

2. **Cleaning / ทำความสะอาด**
   - ลบ Duplicate Records
   - Handle NULL Values
   - Standardize Formats (Date, Phone, Address)
   - Trim Whitespace

3. **Business Transform / แปลงตาม Business Logic**
   - คำนวณ Derived Fields
   - Apply Business Rules
   - Type Casting (String ► Date, Int ► Decimal)

4. **Enrichment / เพิ่มข้อมูล**
   - Join กับ Reference Data (Lookup Tables)
   - Geocoding (Address ► Lat/Lng)
   - Currency Conversion

5. **Aggregation / สรุปข้อมูล**
   - Daily/Monthly Aggregation
   - Running Totals
   - Moving Averages

6. **Write Processed / เขียนข้อมูลที่แปลงแล้ว**
   - เขียนไป Processed/Curated Zone
   - Partitioned by Date/Category
   - Update Metadata Catalog

---

### 4. Load Flow / Flow การโหลดข้อมูล

```
┌─────────────────┐
│  Read Processed │
│  Data           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Determine Load │
│  Strategy       │
└────────┬────────┘
         │
    ┌────┴─────────┬────────────┐
    │              │            │
    ▼              ▼            ▼
┌──────┐   ┌──────────┐  ┌──────────┐
│Append│   │Upsert    │  │Overwrite │
│      │   │(Merge)   │  │Partition │
└──┬───┘   └──┬───────┘  └──┬───────┘
   │          │             │
   └────┬─────┴─────────────┘
        │
        ▼
┌─────────────────┐
│  Load to Target │
│  (DW/Lake)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Post-load      │
│  Validation     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Catalog │
│  & Stats        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Read Processed / อ่านข้อมูลที่แปลงแล้ว**
   - อ่านจาก Processed Zone
   - Verify Record Count
   - Validate Schema

2. **Load Strategy / เลือกกลยุทธ์**
   - Append: เพิ่มข้อมูลใหม่ (Event Data)
   - Upsert/Merge: อัปเดตถ้ามี, เพิ่มถ้าไม่มี (Dimension)
   - Overwrite Partition: เขียนทับ Partition (Daily Snapshot)

3. **Load to Target / โหลดไปยังเป้าหมาย**
   - Data Warehouse (BigQuery, Redshift, Snowflake)
   - Data Lake (S3, GCS, ADLS)
   - Operational DB (PostgreSQL, MongoDB)

4. **Post-load Validation / ตรวจสอบหลัง Load**
   - Row Count Match (Source vs Target)
   - Sum/Checksum Validation
   - Sample Data Verification

5. **Update Catalog / อัปเดต Catalog**
   - อัปเดต Data Catalog (Hive Metastore, Glue Catalog)
   - อัปเดต Table Statistics
   - บันทึก Lineage

---

### 5. Schedule & Orchestration Flow / Flow การจัดตาราง

```
┌─────────────────┐
│  Define DAG     │
│  (Airflow/      │
│   Dagster)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Schedule   │
│  & Dependencies │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Trigger Run    │
│  (Scheduled/    │
│   Manual)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Execute Tasks  │
│  in Order       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Retry / Alert
   ▼
┌─────────────────┐
│  Mark DAG       │
│  Complete       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Define DAG / กำหนด DAG**
   - สร้าง Directed Acyclic Graph
   - กำหนด Tasks (Extract, Transform, Load)
   - กำหนด Dependencies ระหว่าง Tasks

2. **Set Schedule / ตั้งตาราง**
   - Cron Expression (0 2 * * * = ทุกวัน 02:00)
   - กำหนด SLA (ต้องเสร็จภายใน 06:00)
   - ตั้ง Retry Policy

3. **Trigger Run / เริ่มรัน**
   - Auto: ตาม Schedule
   - Manual: Trigger แบบ Backfill
   - Event: เมื่อ Upstream Data พร้อม

4. **Execute Tasks / รัน Tasks**
   - รัน Tasks ตาม Dependencies
   - Parallel Execution ถ้าไม่มี Dependency
   - Pass Data/Context ระหว่าง Tasks

5. **Handle Failure / จัดการ Failure**
   - Auto-retry ตาม Policy (3 ครั้ง, Exponential Backoff)
   - Alert On-call ถ้า Retry หมด
   - Partial Re-run (รันเฉพาะ Task ที่ Fail)

6. **Complete / เสร็จสมบูรณ์**
   - บันทึก Duration, Record Count
   - อัปเดต Metadata
   - Trigger Downstream DAGs

---

### 6. Data Quality Flow / Flow ตรวจสอบคุณภาพข้อมูล

```
┌─────────────────┐
│  Define Quality │
│  Rules          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Run Quality    │
│  Checks        │
└────────┬────────┘
         │
    ┌────┴─────────┬────────────┐
    │              │            │
    ▼              ▼            ▼
┌──────┐   ┌──────────┐  ┌──────────┐
│Schema│   │Freshness │  │Business  │
│Check │   │Check     │  │Rule Check│
└──┬───┘   └──┬───────┘  └──┬───────┘
   │          │             │
   └────┬─────┴─────────────┘
        │
        ▼
┌─────────────────┐
│  Score &        │
│  Report         │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Pass  │  │Fail      │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Block Pipeline & Alert
   ▼
┌─────────────────┐
│  Proceed to     │
│  Next Stage     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Define Rules / กำหนดกฎคุณภาพ**
   - Completeness: NULL Rate < 5%
   - Uniqueness: Primary Key ไม่ซ้ำ
   - Validity: ค่าอยู่ใน Range ที่กำหนด
   - Freshness: ข้อมูลไม่เก่ากว่า 24 ชม.

2. **Schema Check / ตรวจ Schema**
   - ตรวจสอบ Column ครบ
   - ตรวจสอบ Data Types ถูกต้อง
   - ตรวจสอบไม่มี Schema Drift

3. **Freshness Check / ตรวจความสด**
   - ตรวจสอบ Max Timestamp
   - ตรวจสอบว่ามีข้อมูลวันนี้
   - Alert ถ้าข้อมูลหาย

4. **Business Rule Check / ตรวจ Business Rule**
   - ยอดรวมต้อง > 0
   - Date ต้องไม่อยู่ในอนาคต
   - Foreign Key ต้องมี Parent

5. **Score & Report / คะแนนและรายงาน**
   - คำนวณ Data Quality Score
   - สร้าง Report แสดงผลลัพธ์
   - Historical Trend ของ Quality Score

6. **Gate Decision / ตัดสินใจ**
   - Pass: ส่งต่อไป Next Stage
   - Fail (Critical): หยุด Pipeline, Alert ทีม
   - Fail (Warning): ส่งต่อ แต่แจ้งเตือน

---

### 7. Error Handling Flow / Flow จัดการข้อผิดพลาด

```
┌─────────────────┐
│  Error Occurs   │
│  in Pipeline    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Classify       │
│  Error Type     │
└────────┬────────┘
         │
    ┌────┴─────────┬────────────┐
    │              │            │
    ▼              ▼            ▼
┌──────┐   ┌──────────┐  ┌──────────┐
│Transient│ │Data     │  │System   │
│(Timeout)│ │Error    │  │Error    │
└──┬───┘   └──┬───────┘  └──┬───────┘
   │          │             │
   ▼          ▼             ▼
┌──────┐   ┌──────────┐  ┌──────────┐
│Retry │   │Dead      │  │Alert &  │
│Auto  │   │Letter    │  │Escalate │
│      │   │Queue     │  │         │
└──┬───┘   └──┬───────┘  └──┬───────┘
   │          │             │
   └────┬─────┴─────────────┘
        │
        ▼
┌─────────────────┐
│  Log & Track    │
│  Error          │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Error Classification / จำแนกข้อผิดพลาด**
   - Transient: Network Timeout, Connection Reset
   - Data Error: Invalid Format, Missing Required Field
   - System Error: Out of Memory, Disk Full

2. **Transient Error / ข้อผิดพลาดชั่วคราว**
   - Auto Retry: 3 ครั้ง, Exponential Backoff
   - Circuit Breaker ถ้า Fail ซ้ำ
   - Alert ถ้า Retry หมด

3. **Data Error / ข้อผิดพลาดด้านข้อมูล**
   - ส่ง Record ที่ผิดไป Dead Letter Queue
   - ดำเนินการ Pipeline ต่อกับ Records ที่ดี
   - Alert ถ้า Error Rate > Threshold

4. **System Error / ข้อผิดพลาดของระบบ**
   - Alert ทีม DevOps ทันที
   - ตรวจสอบ Resources (Memory, Disk, CPU)
   - Scale Up ถ้าจำเป็น

5. **Logging / บันทึก**
   - Log Error Details (Stack Trace, Input Data)
   - Track Error Count, Rate
   - Dashboard สำหรับ Error Monitoring

---

### 8. Pipeline Monitoring Flow / Flow การ Monitor Pipeline

```
┌─────────────────┐
│  Pipeline Run   │
│  Start          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Track Progress │
│  (Tasks/Steps)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Collect Run    │
│  Metrics        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  SLA Check      │
│  (On-time?)     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│On    │  │Late /    │
│Time  │  │Stuck     │
└──────┘  └──┬───────┘
             │
             └──► Alert & Investigate
         │
         ▼
┌─────────────────┐
│  Dashboard &    │
│  History        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Pipeline Start / เริ่มรัน**
   - บันทึก Run ID, Start Time
   - บันทึก Input Parameters
   - แจ้ง Status = Running

2. **Track Progress / ติดตามความคืบหน้า**
   - แสดง Task Status (Pending, Running, Done, Failed)
   - แสดง Task Duration
   - Gantt Chart สำหรับ Dependencies

3. **Collect Metrics / เก็บ Metrics**
   - Records Processed per Second
   - Memory/CPU Usage
   - Data Volume (Bytes Read/Written)

4. **SLA Check / ตรวจสอบ SLA**
   - ตรวจสอบเทียบกับ Expected Duration
   - Alert ถ้ารันนานเกินปกติ (2x Average)
   - Alert ถ้าไม่เสร็จก่อน SLA

5. **Dashboard / แดชบอร์ด**
   - Pipeline Health Overview
   - Run History (Success Rate)
   - Data Freshness Tracker
   - Cost per Run

---

## 📝 Notes / หมายเหตุ

### Error Handling / การจัดการข้อผิดพลาด

- ใช้ Idempotent Processing (รันซ้ำได้โดยไม่เสียข้อมูล)
- Dead Letter Queue สำหรับ Bad Records
- Checkpoint/Resume สำหรับ Long-running Jobs
- Data Lineage สำหรับ Impact Analysis

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- Partitioning สำหรับ Parallel Processing
- Columnar Format (Parquet) สำหรับ Analytical Workloads
- Incremental Processing แทน Full Load
- Pushdown Predicates เพื่อลด Data Transfer

### Security Considerations / ข้อควรพิจารณาด้านความปลอดภัย

- Encrypt Credentials ใน Secret Manager
- PII Masking/Hashing ระหว่าง Transform
- Access Control ตาม Data Classification
- Audit Log ทุกการเข้าถึงข้อมูล

### Integration Points / จุดเชื่อมต่อ

- Orchestration: Apache Airflow, Dagster, Prefect
- Processing: Apache Spark, dbt, Flink
- Storage: S3, GCS, BigQuery, Snowflake, Redshift
- Quality: Great Expectations, dbt Tests, Soda
- Catalog: DataHub, Apache Atlas, Amundsen

---

**Last Updated:** February 24, 2026
