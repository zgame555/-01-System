# BI System Flow / Flow ระบบ Business Intelligence

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ BI (Business Intelligence) ครอบคลุมกระบวนการสำคัญต่างๆ ตั้งแต่การเชื่อมต่อแหล่งข้อมูล, กระบวนการ ETL/ELT, Data Warehouse, การสร้าง Dashboard, การสร้างรายงาน, Ad-hoc Query, การส่งรายงานอัตโนมัติ และระบบแจ้งเตือน

---

## 🔄 Core Flows / Flow หลัก

### 1. Data Source Connection Flow / Flow การเชื่อมต่อแหล่งข้อมูล

```
┌─────────────────┐
│  Select Data     │
│  Source Type     │
│  (DB/API/File)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Configure       │
│  Connection      │
│  Credentials     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Test            │
│  Connection      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Show Error & Retry
   │
   ▼
┌─────────────────┐
│  Schema          │
│  Discovery       │
│  (Tables/Fields) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Tables   │
│  & Columns       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Sync        │
│  Schedule        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Save & Activate │
│  Connection      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Select Data Source Type / เลือกประเภทแหล่งข้อมูล**
   - เลือกจากรายการที่รองรับ (PostgreSQL, MySQL, MongoDB, REST API, CSV, Excel, Google Sheets)
   - ระบุ Connector version
   - เลือก Connection mode (Direct / Tunnel / Cloud)

2. **Configure Connection Credentials / ตั้งค่า Credentials**
   - กรอก Host, Port, Database name
   - กรอก Username / Password หรือ API Key
   - ตั้งค่า SSL/TLS (ถ้ามี)
   - เข้ารหัส credentials ด้วย AES-256

3. **Test Connection / ทดสอบการเชื่อมต่อ**
   - ส่ง Ping ไปยัง Data Source
   - ตรวจสอบ Latency
   - ตรวจสอบ Permission (Read/Write)

4. **Schema Discovery / ค้นหา Schema**
   - ดึงรายการ Tables / Collections
   - ดึง Column names และ Data types
   - ตรวจสอบ Relationships (Foreign Keys)

5. **Select Tables & Columns / เลือกตารางและคอลัมน์**
   - เลือก Tables ที่ต้องการ Sync
   - เลือก Columns ที่ต้องการ
   - กำหนด Primary Key สำหรับ Incremental Sync

6. **Set Sync Schedule / ตั้งค่าเวลา Sync**
   - เลือกความถี่ (Real-time / Hourly / Daily / Weekly)
   - ตั้งค่า Time Zone
   - กำหนด Sync mode (Full Refresh / Incremental)

7. **Save & Activate Connection / บันทึกและเปิดใช้งาน**
   - บันทึก Configuration
   - เปิดใช้งาน Connector
   - เริ่ม Initial Sync

---

### 2. ETL/ELT Pipeline Flow / Flow กระบวนการ ETL/ELT

```
┌─────────────────┐
│  Extract Data    │
│  from Sources    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Data Profiling  │
│  & Validation    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Quarantine & Log
   │
   ▼
┌─────────────────┐
│  Transform       │
│  (Clean/Map/     │
│   Aggregate)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Data Quality    │
│  Check           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Load to         │
│  Data Warehouse  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update          │
│  Metadata &      │
│  Lineage         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Pipeline        │
│  Monitoring      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Extract Data / ดึงข้อมูลจากแหล่งข้อมูล**
   - เชื่อมต่อ Data Source ที่กำหนดไว้
   - ดึงข้อมูลตาม Incremental Key หรือ Full Refresh
   - บันทึก Raw Data ลง Staging Area
   - จัดการ Change Data Capture (CDC) สำหรับ Real-time

2. **Data Profiling & Validation / ตรวจสอบคุณภาพข้อมูล**
   - ตรวจสอบ Null values, Data types
   - ตรวจสอบ Referential Integrity
   - Detect Anomalies (ข้อมูลผิดปกติ)
   - ส่งข้อมูลไม่ผ่านไป Quarantine

3. **Transform / แปลงข้อมูล**
   - Cleaning: ลบ duplicates, แก้ไข typos
   - Mapping: แปลง data types, rename columns
   - Aggregation: คำนวณ SUM, AVG, COUNT
   - Enrichment: เพิ่มข้อมูลจากแหล่งอื่น

4. **Data Quality Check / ตรวจสอบคุณภาพข้อมูลหลัง Transform**
   - ตรวจสอบ Row count (ก่อน vs หลัง)
   - ตรวจสอบ Business Rules
   - คำนวณ Data Quality Score

5. **Load to Data Warehouse / โหลดเข้า Data Warehouse**
   - เลือก Load strategy (Insert/Upsert/Replace)
   - จัดการ Slowly Changing Dimensions (SCD)
   - อัปเดต Partition tables

6. **Update Metadata & Lineage / อัปเดต Metadata**
   - บันทึก Data Lineage (ที่มาของข้อมูล)
   - อัปเดต Data Catalog
   - บันทึก Pipeline execution log

7. **Pipeline Monitoring / ตรวจสอบ Pipeline**
   - ตรวจสอบ Status (Success/Failed/Running)
   - แจ้งเตือนเมื่อ Pipeline ล้มเหลว
   - บันทึก Execution time และ Row count

---

### 3. Data Warehouse Management Flow / Flow การจัดการ Data Warehouse

```
┌─────────────────┐
│  Define Data     │
│  Model           │
│  (Star/Snowflake)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Fact &   │
│  Dimension       │
│  Tables          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define          │
│  Relationships   │
│  & Keys          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create          │
│  Materialized    │
│  Views           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Partitioning│
│  & Indexing      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Configure       │
│  Access Control  │
│  (RBAC)          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Schedule        │
│  Maintenance     │
│  Jobs            │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Define Data Model / ออกแบบ Data Model**
   - เลือก Schema type (Star Schema / Snowflake Schema)
   - ระบุ Fact tables (เหตุการณ์/ธุรกรรม)
   - ระบุ Dimension tables (มิติข้อมูล)
   - ออกแบบ Grain (ระดับรายละเอียด)

2. **Create Fact & Dimension Tables / สร้างตาราง Fact & Dimension**
   - สร้าง DDL scripts
   - กำหนด Data types ที่เหมาะสม
   - สร้าง Surrogate keys

3. **Define Relationships & Keys / กำหนดความสัมพันธ์**
   - กำหนด Primary Key สำหรับ Dimension
   - กำหนด Foreign Key สำหรับ Fact
   - ตรวจสอบ Referential Integrity

4. **Create Materialized Views / สร้าง Materialized Views**
   - สร้าง Pre-aggregated views สำหรับ Dashboard
   - กำหนด Refresh schedule
   - Optimize query performance

5. **Set Partitioning & Indexing / ตั้งค่า Partition & Index**
   - Partition ตามวันที่ (Date-based)
   - สร้าง Index สำหรับ Query ที่ใช้บ่อย
   - กำหนด Retention policy

6. **Configure Access Control / ตั้งค่าสิทธิ์การเข้าถึง**
   - กำหนด Roles (Analyst / Manager / Admin)
   - กำหนด Row-level Security
   - กำหนด Column-level masking

7. **Schedule Maintenance Jobs / ตั้งเวลา Maintenance**
   - VACUUM/ANALYZE tables
   - Refresh Materialized Views
   - Archive ข้อมูลเก่า

---

### 4. Dashboard Creation Flow / Flow การสร้าง Dashboard

```
┌─────────────────┐
│  Select          │
│  Data Source     │
│  / Dataset       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Design Layout   │
│  (Grid/Canvas)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add             │
│  Visualizations  │
│  (Chart/Table/   │
│   KPI/Map)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Configure       │
│  Filters &       │
│  Parameters      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Refresh     │
│  & Cache Policy  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Preview &       │
│  Test            │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│OK    │  │Fix   │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Edit & Retry
   │
   ▼
┌─────────────────┐
│  Publish &       │
│  Share           │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Select Data Source / เลือกแหล่งข้อมูล**
   - เลือก Dataset จาก Data Warehouse
   - สร้าง Calculated fields
   - ตั้งค่า Default filters

2. **Design Layout / ออกแบบ Layout**
   - เลือก Grid layout หรือ Free-form
   - กำหนดจำนวน Rows / Columns
   - ตั้งค่า Theme / Color palette

3. **Add Visualizations / เพิ่ม Visualization**
   - เลือกประเภท Chart (Bar, Line, Pie, Heatmap, Scatter)
   - เพิ่ม KPI cards
   - เพิ่ม Data tables
   - เพิ่ม Geographic maps

4. **Configure Filters & Parameters / ตั้งค่า Filter**
   - สร้าง Global filters (Date range, Department)
   - สร้าง Cross-filter ระหว่าง Charts
   - เพิ่ม Drill-down capability

5. **Set Refresh & Cache / ตั้งค่า Refresh**
   - กำหนด Auto-refresh interval
   - ตั้งค่า Cache TTL
   - กำหนด Query timeout

6. **Preview & Test / ทดสอบ**
   - ตรวจสอบความถูกต้องของข้อมูล
   - ทดสอบ Responsive design (Desktop/Mobile)
   - ตรวจสอบ Performance (Load time)

7. **Publish & Share / เผยแพร่**
   - Publish ไปยัง Workspace
   - กำหนดสิทธิ์การเข้าถึง
   - สร้าง Embed link (ถ้าต้องการ)
   - แจ้งเตือนผู้เกี่ยวข้อง

---

### 5. Report Generation Flow / Flow การสร้างรายงาน

```
┌─────────────────┐
│  Select Report   │
│  Template        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define          │
│  Parameters      │
│  (Date/Filter)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Execute         │
│  Queries         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Process &       │
│  Aggregate       │
│  Data            │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply           │
│  Formatting &    │
│  Layout          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate        │
│  Output          │
│  (PDF/Excel/CSV) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Deliver         │
│  (Email/Portal/  │
│   Download)      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Select Report Template / เลือก Template รายงาน**
   - เลือกจาก Template Library
   - เลือกประเภทรายงาน (Financial, Sales, HR, Operational)
   - Customize layout (ถ้าต้องการ)

2. **Define Parameters / กำหนดพารามิเตอร์**
   - กำหนดช่วงวันที่
   - เลือก Filters (Department, Region, Product)
   - กำหนด Grouping / Sorting

3. **Execute Queries / รัน Query**
   - แปลง Parameters เป็น SQL
   - รัน Query กับ Data Warehouse
   - จัดการ Timeout / Large result sets

4. **Process & Aggregate Data / ประมวลผลข้อมูล**
   - คำนวณ Subtotals, Grand totals
   - คำนวณ YoY, MoM comparisons
   - คำนวณ Percentages, Rankings

5. **Apply Formatting / จัดรูปแบบ**
   - ใส่ Headers, Footers
   - จัดรูปแบบตัวเลข (Currency, Percentage)
   - เพิ่ม Charts ในรายงาน
   - ใส่ Company branding

6. **Generate Output / สร้างไฟล์ Output**
   - สร้าง PDF สำหรับพิมพ์
   - สร้าง Excel สำหรับวิเคราะห์ต่อ
   - สร้าง CSV สำหรับ Data export

7. **Deliver / ส่งรายงาน**
   - ส่งทาง Email (Attachment/Link)
   - Upload ไปยัง Report Portal
   - เก็บใน Report Archive

---

### 6. Ad-hoc Query Flow / Flow การ Query แบบ Ad-hoc

```
┌─────────────────┐
│  Open Query      │
│  Editor          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Dataset  │
│  / Schema        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Write/Build     │
│  Query           │
│  (SQL/Visual)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Query           │
│  Validation      │
│  & Optimization  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Error │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Show Error & Suggest Fix
   │
   ▼
┌─────────────────┐
│  Execute Query   │
│  (with Limits)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Display Results │
│  & Visualize     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Save / Export   │
│  / Share         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Open Query Editor / เปิด Query Editor**
   - เปิด Web-based SQL Editor
   - แสดง Schema Explorer
   - โหลด Saved queries (ถ้ามี)

2. **Select Dataset / เลือก Dataset**
   - เลือก Database / Schema
   - Browse Tables และ Columns
   - ดู Sample data

3. **Write/Build Query / เขียน Query**
   - เขียน SQL โดยตรง
   - ใช้ Visual Query Builder (Drag & Drop)
   - Auto-complete สำหรับ Table/Column names

4. **Query Validation & Optimization / ตรวจสอบและ Optimize**
   - ตรวจสอบ Syntax
   - แสดง Execution Plan
   - แนะนำ Index / Query optimization

5. **Execute Query / รัน Query**
   - ตั้ง Row limit (ป้องกัน Large result)
   - ตั้ง Timeout
   - แสดง Progress bar

6. **Display Results / แสดงผลลัพธ์**
   - แสดงผลเป็นตาราง
   - สร้าง Quick visualization
   - Pivot data

7. **Save / Export / Share / บันทึก & แชร์**
   - Save query เป็น Snippet
   - Export ผลลัพธ์ (CSV/Excel)
   - Share query link กับทีม

---

### 7. Scheduled Report Flow / Flow การส่งรายงานอัตโนมัติ

```
┌─────────────────┐
│  Create          │
│  Report          │
│  Schedule        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Configure       │
│  Parameters      │
│  & Recipients    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Cron /      │
│  Frequency       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Scheduler       │
│  Triggers        │
│  at Scheduled    │
│  Time            │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate        │
│  Report          │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Success│  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Retry & Alert Admin
   │
   ▼
┌─────────────────┐
│  Distribute to   │
│  Recipients      │
│  (Email/Slack/   │
│   S3/FTP)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Log Delivery    │
│  Status          │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Report Schedule / สร้างกำหนดการรายงาน**
   - เลือก Report ที่ต้องการส่งอัตโนมัติ
   - ตั้งชื่อ Schedule
   - กำหนด Priority

2. **Configure Parameters & Recipients / ตั้งค่าพารามิเตอร์**
   - กำหนด Dynamic parameters (e.g., last_month, last_quarter)
   - เลือกผู้รับ (Email, Slack channel)
   - เลือก Output format (PDF/Excel)

3. **Set Cron / Frequency / กำหนดความถี่**
   - Daily (ทุกเช้า 08:00)
   - Weekly (ทุกวันจันทร์)
   - Monthly (วันที่ 1 ของเดือน)
   - Custom Cron expression

4. **Scheduler Triggers / Scheduler ทำงาน**
   - Cron job trigger ตามเวลาที่กำหนด
   - ตรวจสอบ Dependencies (Data freshness)
   - Queue job สำหรับ execution

5. **Generate Report / สร้างรายงาน**
   - รัน Queries กับ Data Warehouse
   - Render report template
   - Generate output file

6. **Distribute to Recipients / ส่งให้ผู้รับ**
   - ส่ง Email พร้อม Attachment
   - Post ไปยัง Slack channel
   - Upload ไปยัง S3/FTP
   - Push ไปยัง Report Portal

7. **Log Delivery Status / บันทึกสถานะการส่ง**
   - บันทึก Delivery timestamp
   - บันทึก Recipient status (Sent/Failed)
   - บันทึก Execution duration

---

### 8. Alert & Threshold Flow / Flow ระบบแจ้งเตือน

```
┌─────────────────┐
│  Define Alert    │
│  Rule            │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Threshold   │
│  & Condition     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Configure       │
│  Notification    │
│  Channel         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Monitor Data    │
│  Continuously    │
│  (Polling/Stream)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Evaluate        │
│  Condition       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Met   │  │Not Met   │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Continue Monitoring
   │
   ▼
┌─────────────────┐
│  Send Alert      │
│  Notification    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Log Alert &     │
│  Cooldown        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Define Alert Rule / กำหนดกฎแจ้งเตือน**
   - ตั้งชื่อ Alert rule
   - เลือก Metric / KPI ที่ต้องการเฝ้าดู
   - เลือก Data source

2. **Set Threshold & Condition / กำหนดเงื่อนไข**
   - กำหนด Threshold value (>, <, =, !=)
   - กำหนด Duration (e.g., ติดต่อกัน 5 นาที)
   - กำหนด Severity (Critical / Warning / Info)

3. **Configure Notification Channel / ตั้งค่าช่องทางแจ้งเตือน**
   - Email (ส่ง Alert email)
   - Slack / Teams (Post ไปยัง Channel)
   - SMS (สำหรับ Critical alerts)
   - Webhook (เรียก External system)

4. **Monitor Data / เฝ้าดูข้อมูล**
   - Polling mode: ตรวจสอบทุก X นาที
   - Streaming mode: Real-time evaluation
   - ใช้ Time window aggregation

5. **Evaluate Condition / ประเมินเงื่อนไข**
   - คำนวณ Metric value
   - เปรียบเทียบกับ Threshold
   - ตรวจสอบ Duration condition

6. **Send Alert Notification / ส่งการแจ้งเตือน**
   - สร้าง Alert message พร้อมรายละเอียด
   - ส่งไปยังช่องทางที่กำหนด
   - แนบ Context (Current value, Trend, Dashboard link)

7. **Log Alert & Cooldown / บันทึกและตั้ง Cooldown**
   - บันทึก Alert history
   - ตั้ง Cooldown period (ป้องกันส่งซ้ำ)
   - อัปเดต Alert status (Active/Resolved)

---

## 📝 Notes / หมายเหตุ

### Data Governance / การกำกับดูแลข้อมูล
- กำหนด Data Owner สำหรับแต่ละ Dataset
- จัดทำ Data Dictionary สำหรับทุก Tables
- ตั้งค่า Data Retention Policy ตามกฎหมาย (เช่น PDPA / GDPR)
- ทำ Data Lineage tracking เพื่อติดตามที่มาของข้อมูล

### Performance / ประสิทธิภาพ
- Dashboard ควรโหลดภายใน 3 วินาที
- ใช้ Materialized Views สำหรับ Query ที่ซับซ้อน
- ตั้งค่า Query caching เพื่อลด Load บน Data Warehouse
- กำหนด Row limit สำหรับ Ad-hoc queries (เช่น 10,000 rows)

### Security / ความปลอดภัย
- ใช้ Row-Level Security (RLS) สำหรับ Multi-tenant
- เข้ารหัส Data at rest และ In transit
- Audit log ทุกการเข้าถึงข้อมูล
- Mask sensitive data (PII) ตาม Role

### Scalability / ความสามารถในการขยาย
- ใช้ Columnar storage สำหรับ Analytical queries
- Partition large tables ตาม Date
- ใช้ Query federation สำหรับ Cross-database queries
- พิจารณา Data Lake สำหรับ Unstructured data

### Best Practices / แนวทางปฏิบัติที่ดี
- ใช้ Semantic Layer เพื่อให้ Business users เข้าใจข้อมูลง่าย
- สร้าง Data Quality dashboards เพื่อเฝ้าดูคุณภาพข้อมูล
- ทำ Version control สำหรับ SQL queries และ Dashboard
- จัดทำ Self-service BI training สำหรับผู้ใช้
