# Monitoring / Observability System Flow / Flow ระบบ Monitoring และ Observability

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ Monitoring และ Observability ครอบคลุมกระบวนการสำคัญตั้งแต่การเก็บ Metrics, Log Aggregation, Distributed Tracing, Alerting, Dashboard, Incident Management และ SLI/SLO

---

## 🔄 Core Flows / Flow หลัก

### 1. Metrics Collection Flow / Flow การเก็บ Metrics

```
┌─────────────────┐
│  Application    │
│  Instrumented   │
└────────┬────────┘
         │
    ┌────┴─────────┬────────────┐
    │              │            │
    ▼              ▼            ▼
┌──────┐   ┌──────────┐  ┌──────────┐
│App   │   │Infra     │  │Custom    │
│Metric│   │Metric    │  │Business  │
│      │   │          │  │Metric    │
└──┬───┘   └──┬───────┘  └──┬───────┘
   │          │             │
   └────┬─────┴─────────────┘
        │
        ▼
┌─────────────────┐
│  Prometheus     │
│  Scrape/Push    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Time-Series    │
│  Database       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Query &        │
│  Aggregation    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Visualization  │
│  & Alert Eval   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Application Instrumentation / เพิ่ม Metrics ในแอป**
   - เพิ่ม SDK (OpenTelemetry, Prometheus Client)
   - กำหนด Metric Types: Counter, Gauge, Histogram, Summary
   - Expose /metrics Endpoint

2. **Metric Types / ประเภท Metrics**
   - App Metrics: Request Count, Error Rate, Latency
   - Infra Metrics: CPU, Memory, Disk, Network
   - Business Metrics: Orders/min, Revenue, Active Users

3. **Collection / การเก็บ**
   - Prometheus Pull Model: Scrape ทุก 15-30 วินาที
   - Push Gateway: สำหรับ Short-lived Jobs
   - StatsD / Telegraf สำหรับ Custom Metrics

4. **Storage / จัดเก็บ**
   - Time-Series Database (Prometheus TSDB, Mimir, Thanos)
   - Retention: 15 วัน (Local), 1 ปี (Long-term Storage)
   - Downsampling สำหรับ Historical Data

5. **Query / สืบค้น**
   - PromQL สำหรับ Query Metrics
   - Aggregation: rate(), sum(), avg(), histogram_quantile()
   - Recording Rules สำหรับ Pre-computed Queries

6. **Visualization / แสดงผล**
   - Grafana Dashboards
   - Alert Rule Evaluation ทุก 1 นาที

---

### 2. Log Aggregation Flow / Flow การรวม Log

```
┌─────────────────┐
│  Application    │
│  Generate Logs  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Log Agent      │
│  (Fluent Bit/   │
│   Vector)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Parse &        │
│  Structure      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Buffer &       │
│  Transport      │
│  (Kafka)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Index &        │
│  Store          │
│  (Elastic/Loki) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Search &       │
│  Query          │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Generate Logs / สร้าง Log**
   - Structured Logging (JSON Format)
   - Log Levels: DEBUG, INFO, WARN, ERROR, FATAL
   - ใส่ Correlation ID / Trace ID ในทุก Log

2. **Log Agent / Agent เก็บ Log**
   - Fluent Bit / Fluentd / Vector
   - Tail Log Files หรือ Receive via Syslog
   - Minimal Resource Usage

3. **Parse & Structure / แปลง Log**
   - Parse จาก Raw Text เป็น Structured
   - Extract Fields (Timestamp, Level, Message)
   - Enrich ด้วย Metadata (Pod Name, Host, Service)

4. **Buffer & Transport / Buffer และส่ง**
   - Buffer ใน Memory/Disk
   - ส่งผ่าน Kafka สำหรับ Reliability
   - Backpressure Handling

5. **Index & Store / จัดเก็บ**
   - Elasticsearch: Full-text Search
   - Loki: Label-based, ประหยัด Storage
   - Retention Policy: 30-90 วัน

6. **Search & Query / ค้นหา**
   - Kibana (Elasticsearch) / Grafana (Loki)
   - Full-text Search
   - Log Correlation กับ Traces

---

### 3. Distributed Tracing Flow / Flow การติดตามแบบกระจาย

```
┌─────────────────┐
│  Client Request │
│  (Trace Start)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  API Gateway    │
│  (Span 1)       │
└────────┬────────┘
         │
    ┌────┴─────────┐
    │              │
    ▼              ▼
┌──────────┐  ┌──────────┐
│Service A │  │Service B │
│(Span 2)  │  │(Span 3)  │
└──┬───────┘  └──┬───────┘
   │              │
   ▼              ▼
┌──────────┐  ┌──────────┐
│Database  │  │Service C │
│(Span 4)  │  │(Span 5)  │
└──┬───────┘  └──┬───────┘
   │              │
   └──────┬───────┘
          │
          ▼
┌─────────────────┐
│  Collect Spans  │
│  (OTel Collector)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Trace Storage  │
│  (Jaeger/Tempo) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Trace          │
│  Visualization  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Trace Start / เริ่ม Trace**
   - สร้าง Trace ID ที่ Request แรก
   - Propagate Trace ID ไปทุก Service
   - ใช้ W3C Trace Context Standard

2. **Span Creation / สร้าง Span**
   - แต่ละ Service สร้าง Span ของตัวเอง
   - บันทึก Start Time, End Time, Status
   - เพิ่ม Attributes (HTTP Method, Status Code, DB Query)

3. **Context Propagation / ส่งต่อ Context**
   - HTTP Headers: traceparent, tracestate
   - gRPC Metadata
   - Message Queue Headers

4. **Collect Spans / รวบรวม Span**
   - OpenTelemetry Collector
   - Batch Processing เพื่อลด Network I/O
   - Sampling: Head-based หรือ Tail-based

5. **Storage / จัดเก็บ**
   - Jaeger / Grafana Tempo / Zipkin
   - Retention: 7-30 วัน
   - Indexing by Service, Operation, Duration

6. **Visualization / แสดงผล**
   - Trace Timeline (Waterfall View)
   - Service Map (Dependency Graph)
   - ค้นหา Slow Traces (Latency > Threshold)

---

### 4. Alerting Flow / Flow การแจ้งเตือน

```
┌─────────────────┐
│  Alert Rule     │
│  Definition     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Evaluate Rule  │
│  (Every 1min)   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Normal│  │Threshold │
│      │  │Exceeded  │
└──────┘  └──┬───────┘
             │
             ▼
┌─────────────────┐
│  Pending        │
│  (Wait for      │
│   duration)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Firing Alert   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Route &        │
│  Deduplicate    │
│  (Alertmanager) │
└────────┬────────┘
         │
    ┌────┴─────────┬────────────┐
    │              │            │
    ▼              ▼            ▼
┌──────┐   ┌──────────┐  ┌──────────┐
│Slack │   │PagerDuty │  │Email    │
└──────┘   └──────────┘  └──────────┘
```

**ขั้นตอนการทำงาน:**

1. **Define Rules / กำหนดกฎ**
   - เขียน Alert Rules (PromQL expression)
   - กำหนด Threshold และ Duration
   - กำหนด Severity (Critical, Warning, Info)

2. **Evaluate / ประเมิน**
   - Prometheus ประเมินทุก 1 นาที
   - เปรียบเทียบ Metric กับ Threshold
   - ใช้ for clause ป้องกัน False Positive

3. **Pending / รอยืนยัน**
   - รอ Duration ที่กำหนด (เช่น 5 นาที)
   - ถ้ากลับปกติก่อน ► ไม่แจ้งเตือน
   - ถ้ายังเกิน ► ส่ง Alert

4. **Firing / ส่ง Alert**
   - ส่งไปยัง Alertmanager
   - จัด Group ตาม Label
   - Deduplicate Alert ซ้ำ

5. **Route / กระจาย Alert**
   - Critical ► PagerDuty (โทรปลุก)
   - Warning ► Slack Channel
   - Info ► Email

6. **Silence & Inhibit / ระงับ**
   - Silence: ปิด Alert ชั่วคราว (Maintenance)
   - Inhibit: ถ้า Critical ยิงแล้ว ► ไม่ส่ง Warning ซ้ำ

---

### 5. Dashboard Flow / Flow แดชบอร์ด

```
┌─────────────────┐
│  Define         │
│  Dashboard      │
│  Requirements   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Data    │
│  Sources        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Panels  │
│  & Queries      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Layout &       │
│  Variables      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Auto-      │
│  Refresh & Time │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Share &        │
│  Permission     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Requirements / กำหนดความต้องการ**
   - ระบุ Audience (Dev, Ops, Management)
   - ระบุ Key Metrics ที่ต้องแสดง
   - กำหนด Level of Detail

2. **Data Sources / เลือกแหล่งข้อมูล**
   - Prometheus สำหรับ Metrics
   - Loki/Elasticsearch สำหรับ Logs
   - Jaeger/Tempo สำหรับ Traces

3. **Create Panels / สร้าง Panel**
   - Time Series: แสดง Trend
   - Gauge: แสดงค่าปัจจุบัน
   - Table: แสดงรายละเอียด
   - Heatmap: แสดง Distribution

4. **Layout / จัด Layout**
   - จัด Panel ตามความสำคัญ (บนลงล่าง)
   - ใช้ Variables สำหรับ Filter (Namespace, Service)
   - Drill-down Links ไปยัง Dashboard อื่น

5. **Auto-refresh / ตั้งค่า Refresh**
   - Operations: Refresh ทุก 10 วินาที
   - Management: Refresh ทุก 5 นาที
   - ตั้ง Default Time Range

6. **Share / แชร์**
   - กำหนดสิทธิ์ (View, Edit, Admin)
   - แชร์ผ่าน Link / Embed
   - Export เป็น PDF/PNG สำหรับ Report

---

### 6. Incident Management Flow / Flow จัดการเหตุการณ์

```
┌─────────────────┐
│  Alert          │
│  Triggered      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  On-call        │
│  Acknowledge    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Triage &       │
│  Classify       │
│  (P0/P1/P2/P3)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Investigate    │
│  & Diagnose     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Mitigate /     │
│  Fix            │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Resolve &      │
│  Verify         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Post-mortem    │
│  & Action Items │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Alert Triggered / Alert ถูกส่ง**
   - Prometheus/Grafana ส่ง Alert
   - PagerDuty สร้าง Incident
   - Escalation ถ้าไม่มีคน Acknowledge

2. **Acknowledge / รับทราบ**
   - On-call Engineer รับทราบ Incident
   - เริ่มจับเวลา Response
   - สร้าง War Room Channel (Slack)

3. **Triage / จัดลำดับความสำคัญ**
   - P0: System Down ► ทุกคนมาช่วย
   - P1: Major Impact ► แก้ไขภายใน 1 ชม.
   - P2: Minor Impact ► แก้ไขภายใน 4 ชม.
   - P3: Low Impact ► แก้ไขภายใน Business Day

4. **Investigate / สืบสวน**
   - ดู Dashboards, Logs, Traces
   - ตรวจสอบ Recent Deployments
   - ตรวจสอบ External Dependencies

5. **Mitigate / แก้ไข**
   - Rollback Deployment
   - Scale Up Resources
   - Enable Circuit Breaker
   - Apply Hotfix

6. **Resolve / แก้ปัญหา**
   - ยืนยันว่าระบบกลับปกติ
   - ปิด Incident
   - สรุป Timeline

7. **Post-mortem / สรุปเหตุการณ์**
   - เขียน Post-mortem Document
   - Root Cause Analysis
   - Action Items เพื่อป้องกันซ้ำ
   - แชร์กับทีม

---

### 7. SLI / SLO Management Flow / Flow จัดการ SLI/SLO

```
┌─────────────────┐
│  Define SLIs    │
│  (What to       │
│   measure)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set SLOs       │
│  (Target %)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Error Budget   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Monitor SLI    │
│  Real-time      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Within│  │Budget    │
│Budget│  │Burning   │
└──────┘  └──┬───────┘
             │
             ▼
┌─────────────────┐
│  Alert &        │
│  Freeze Deploy  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Monthly SLO    │
│  Report         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Define SLIs / กำหนดตัวชี้วัด**
   - Availability: % ของ Request ที่ Success
   - Latency: % ของ Request ที่ < 200ms
   - Throughput: Request/sec ที่ Handle ได้
   - Correctness: % ของ Response ที่ถูกต้อง

2. **Set SLOs / กำหนดเป้าหมาย**
   - Availability SLO: 99.9% (8.76 ชม./ปี Downtime)
   - Latency SLO: P99 < 500ms
   - ตกลงกับ Stakeholders

3. **Error Budget / คำนวณ Error Budget**
   - 99.9% SLO = 0.1% Error Budget
   - 0.1% × 30 วัน × 24 ชม. × 60 นาที = 43.2 นาที/เดือน
   - ติดตาม Remaining Budget

4. **Monitor / ตรวจสอบ**
   - คำนวณ SLI แบบ Real-time
   - แสดงบน Dashboard
   - Burn Rate Alert (ใช้ Budget เร็วเกินไป)

5. **Budget Alert / แจ้งเตือน Budget**
   - Alert เมื่อ Burn Rate สูง
   - หยุด Deploy ชั่วคราว (Deploy Freeze)
   - โฟกัสแก้ Reliability

6. **Monthly Report / รายงานประจำเดือน**
   - สรุป SLI vs SLO
   - Error Budget Remaining
   - Incidents ที่กระทบ SLO
   - แผนปรับปรุง

---

## 📝 Notes / หมายเหตุ

### Error Handling / การจัดการข้อผิดพลาด

- Monitoring System ต้องมี Self-monitoring
- Alert ต้อง Deduplicate เพื่อไม่ให้ Alert Fatigue
- Dead Man's Switch: Alert ถ้า Monitoring หยุดทำงาน
- Graceful Degradation สำหรับ High-cardinality Metrics

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- Sampling สำหรับ High-volume Traces (10-50%)
- Recording Rules สำหรับ Complex PromQL
- Log Compression สำหรับ Storage
- Retention Policy ที่เหมาะสม

### Security Considerations / ข้อควรพิจารณาด้านความปลอดภัย

- ไม่เก็บ Sensitive Data ใน Metrics/Logs (PII, Passwords)
- RBAC สำหรับ Dashboard Access
- Encrypt Data at Rest & in Transit
- Audit Log สำหรับ Alert/Dashboard Changes

### Integration Points / จุดเชื่อมต่อ

- Metrics: Prometheus, Mimir, Thanos, Datadog
- Logs: Elasticsearch, Loki, Splunk
- Traces: Jaeger, Tempo, Zipkin, X-Ray
- Alerting: PagerDuty, OpsGenie, Slack
- Dashboards: Grafana, Kibana, Datadog

---

**Last Updated:** February 24, 2026
