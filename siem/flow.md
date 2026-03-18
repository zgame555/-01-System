# SIEM / Cybersecurity System Flow / Flow ระบบ SIEM และความปลอดภัยไซเบอร์

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ SIEM (Security Information and Event Management) ครอบคลุมกระบวนการตั้งแต่การเก็บรวบรวม log การ normalize ข้อมูล การ correlate เหตุการณ์ การตรวจจับภัยคุกคาม การแจ้งเตือน การสอบสวน การตอบสนองต่อ incident และการวิเคราะห์ทางนิติวิทยาศาสตร์ดิจิทัล

---

## 🔄 Core Flows / Flow หลัก

### 1. Log Collection Flow / Flow การเก็บรวบรวม Log

```
┌─────────────────┐
│  Data Sources   │
│  (Server, FW,   │
│   App, Cloud)   │
└────────┬────────┘
         │
    ┌────┼────────┐
    │    │        │
    ▼    ▼        ▼
┌─────┐┌─────┐┌──────┐
│Syslo││Agent││API   │
│g    ││Based││Poll  │
└──┬──┘└──┬──┘└──┬───┘
   │      │      │
   └──────┼──────┘
          │
          ▼
┌─────────────────┐
│  Message Queue  │
│  (Kafka/RMQ)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Input          │
│  Validation     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Drop  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Dead Letter Queue
   ▼
┌─────────────────┐
│  Raw Log        │
│  Storage        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Data Sources / แหล่งข้อมูล**
   - รวบรวม log จาก Server (Windows Event Log, Linux Syslog)
   - รับ log จาก Network Devices (Firewall, IDS/IPS, Router, Switch)
   - ดึง log จาก Cloud Services (AWS CloudTrail, Azure Activity Log, GCP Audit)
   - รับ Application Logs (Web Server, Database, Custom App)

2. **Collection Methods / วิธีการเก็บรวบรวม**
   - Syslog: รับ log ผ่าน Syslog protocol (UDP/TCP/TLS)
   - Agent-based: ติดตั้ง agent บน endpoint (Filebeat, Winlogbeat)
   - API Polling: ดึง log จาก REST API ตามช่วงเวลา

3. **Message Queue / คิวข้อความ**
   - ส่ง log เข้า Message Queue (Kafka/RabbitMQ) เพื่อ buffer
   - รองรับ throughput สูง (100,000+ events/sec)
   - ป้องกัน data loss ด้วย persistent queue

4. **Input Validation / การตรวจสอบข้อมูลนำเข้า**
   - ตรวจสอบรูปแบบ log (format validation)
   - ตรวจจับ duplicate events
   - ส่ง invalid events ไปยัง Dead Letter Queue สำหรับตรวจสอบ

5. **Raw Log Storage / การจัดเก็บ Log ดิบ**
   - เก็บ raw log ในรูปแบบเดิมสำหรับ forensics
   - บีบอัดและจัดเก็บตาม retention policy
   - รองรับ immutable storage สำหรับ compliance

---

### 2. Normalization Flow / Flow การ Normalize ข้อมูล

```
┌─────────────────┐
│  Raw Log        │
│  Input          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Source Type    │
│  Detection      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Parser         │
│  Selection      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Parsed│  │Parse     │
│  OK  │  │Failed    │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Fallback Parser + Alert
   ▼
┌─────────────────┐
│  Field Mapping  │
│  (CEF/ECS)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Enrichment     │
│  (GeoIP, Threat │
│   Intel, Asset) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Normalized     │
│  Event Store    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Raw Log Input / ข้อมูล Log ดิบ**
   - รับ raw log จาก collection pipeline
   - ระบุ encoding (UTF-8, ASCII, etc.)
   - แยก multi-line logs ออกเป็น single events

2. **Source Type Detection / การตรวจจับประเภทแหล่งข้อมูล**
   - ระบุ source type จาก log pattern (Firewall, Windows, Linux, etc.)
   - ใช้ source IP/hostname เพื่อระบุ device type
   - Fallback ไปใช้ generic parser หากระบุไม่ได้

3. **Parser Selection / การเลือก Parser**
   - เลือก parser ที่เหมาะสมตาม source type
   - รองรับ Regex, Grok, JSON, XML, CSV parsers
   - ใช้ custom parser สำหรับ application-specific logs

4. **Field Mapping / การ Map Field**
   - Map fields เข้า Common Event Format (CEF) หรือ Elastic Common Schema (ECS)
   - Normalize timestamp ให้เป็น UTC
   - Normalize IP addresses, usernames, hostnames ให้เป็นรูปแบบมาตรฐาน

5. **Enrichment / การเพิ่มข้อมูล**
   - GeoIP: เพิ่มข้อมูลตำแหน่งจาก IP address
   - Threat Intelligence: ตรวจสอบ IP/Domain/Hash กับ threat feeds
   - Asset Database: เพิ่มข้อมูล asset (owner, criticality, OS)
   - User Directory: เพิ่มข้อมูลผู้ใช้จาก LDAP/AD

6. **Normalized Event Store / จัดเก็บ Event ที่ Normalize แล้ว**
   - เขียนลง Elasticsearch/Splunk index
   - สร้าง index ตาม timestamp (daily/weekly rotation)
   - เก็บทั้ง raw log reference และ normalized fields

---

### 3. Correlation Flow / Flow การ Correlate เหตุการณ์

```
┌─────────────────┐
│  Normalized     │
│  Events Stream  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Rule Engine    │
│  (Real-time)    │
└────────┬────────┘
         │
    ┌────┼────────┐
    │    │        │
    ▼    ▼        ▼
┌─────┐┌─────┐┌──────┐
│Singl││Multi││Statis│
│e Evt││-Evt ││tical │
│Match││Chain││Anom. │
└──┬──┘└──┬──┘└──┬───┘
   │      │      │
   └──────┼──────┘
          │
          ▼
┌─────────────────┐
│  Correlation    │
│  Result         │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Alert │  │No    │
│      │  │Match │
└──┬───┘  └──────┘
   │
   ▼
┌─────────────────┐
│  Deduplication  │
│  & Grouping     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Normalized Events Stream / สตรีมเหตุการณ์ที่ Normalize แล้ว**
   - รับ events แบบ real-time จาก normalization pipeline
   - จัดเก็บ events ใน sliding time window (5-60 นาที)
   - รองรับ parallel processing หลาย correlation rules

2. **Rule Engine / เอ็นจิ้นกฎ**
   - ประมวลผล events กับ correlation rules ที่กำหนดไว้
   - รองรับหลายประเภท: Single Event, Multi-Event Chain, Statistical Anomaly
   - ใช้ CEP (Complex Event Processing) สำหรับ pattern matching

3. **Correlation Types / ประเภทการ Correlate**
   - Single Event Match: ตรวจจับ event เดียวที่ตรงกับกฎ (เช่น login from blacklisted IP)
   - Multi-Event Chain: ตรวจจับลำดับ events (เช่น 5 failed logins + 1 success = brute force)
   - Statistical Anomaly: ตรวจจับค่าผิดปกติจากค่าเฉลี่ย (เช่น traffic spike 300%)

4. **Correlation Result / ผลลัพธ์การ Correlate**
   - สร้าง Correlation Alert พร้อม confidence score
   - แนบ source events ทั้งหมดที่เกี่ยวข้อง
   - จัดลำดับ severity (Critical, High, Medium, Low, Info)

5. **Deduplication & Grouping / การกรอง Duplicate และจัดกลุ่ม**
   - รวม alerts ที่เกี่ยวข้องกันเข้าด้วยกัน (alert aggregation)
   - กรอง duplicate alerts ภายใน time window
   - จัดกลุ่มตาม attack chain หรือ affected asset

---

### 4. Threat Detection Flow / Flow การตรวจจับภัยคุกคาม

```
┌─────────────────┐
│  Detection      │
│  Input          │
└────────┬────────┘
         │
    ┌────┼────────┐
    │    │        │
    ▼    ▼        ▼
┌─────┐┌─────┐┌──────┐
│Signa││Behav││Threat│
│ture ││ior  ││Intel │
│Based││Based││Match │
└──┬──┘└──┬──┘└──┬───┘
   │      │      │
   └──────┼──────┘
          │
          ▼
┌─────────────────┐
│  Threat         │
│  Scoring        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│High  │  │Low   │
│Score │  │Score │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Queue for Review
   ▼
┌─────────────────┐
│  MITRE ATT&CK   │
│  Mapping        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create         │
│  Security Alert │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Detection Input / ข้อมูลนำเข้าสำหรับการตรวจจับ**
   - รับ normalized events และ correlation alerts
   - รับข้อมูลจาก EDR (Endpoint Detection & Response)
   - รับข้อมูลจาก NDR (Network Detection & Response)

2. **Multi-method Detection / การตรวจจับหลายวิธี**
   - Signature-based: ตรวจจับ known threats ด้วย YARA rules, Sigma rules
   - Behavior-based: ตรวจจับ UEBA anomalies (ผู้ใช้ทำพฤติกรรมผิดปกติ)
   - Threat Intel Match: เปรียบเทียบ IOC กับ threat intelligence feeds (STIX/TAXII)

3. **Threat Scoring / การให้คะแนนภัยคุกคาม**
   - คำนวณ threat score จากหลายปัจจัย
   - ปัจจัย: asset criticality, threat confidence, historical context
   - ใช้ ML model เพื่อลด false positive rate

4. **Score-based Routing / การจัดเส้นทางตามคะแนน**
   - High Score (>70): สร้าง alert ทันที + auto-response
   - Medium Score (40-70): ส่ง SOC Analyst ตรวจสอบ
   - Low Score (<40): เข้าคิว review สำหรับ threat hunting

5. **MITRE ATT&CK Mapping / การ Map กับ MITRE ATT&CK**
   - จัดหมวดหมู่ตาม Tactics (Initial Access, Execution, etc.)
   - ระบุ Techniques ที่ตรวจจับได้
   - แสดง attack chain visualization บน ATT&CK Navigator

6. **Create Security Alert / สร้าง Security Alert**
   - สร้าง alert พร้อม context ครบถ้วน (who, what, when, where)
   - กำหนด priority ตาม threat score และ asset criticality
   - ส่ง alert ไปยัง SOC Dashboard และ notification channels

---

### 5. Alert Management Flow / Flow การจัดการ Alert

```
┌─────────────────┐
│  Alert          │
│  Generated      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Triage &       │
│  Priority       │
└────────┬────────┘
         │
    ┌────┼────────┐
    │    │        │
    ▼    ▼        ▼
┌─────┐┌─────┐┌──────┐
│P1   ││P2   ││P3/P4 │
│Crit ││High ││Med/Lo│
└──┬──┘└──┬──┘└──┬───┘
   │      │      │
   │      │      └──► Auto-queue / Batch Review
   │      │
   └──┬───┘
      │
      ▼
┌─────────────────┐
│  Assign to      │
│  SOC Analyst    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Acknowledge    │
│  & Investigate  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│True  │  │False     │
│Pos.  │  │Positive  │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Close + Tune Rule
   ▼
┌─────────────────┐
│  Escalate to    │
│  Incident       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Alert Generated / Alert ถูกสร้าง**
   - รับ alert จาก threat detection และ correlation engine
   - เพิ่ม context: affected assets, users, related alerts
   - คำนวณ SLA timer ตาม priority

2. **Triage & Priority / การคัดกรองและจัดลำดับ**
   - P1 (Critical): Active breach, ransomware, data exfiltration — SLA 15 นาที
   - P2 (High): Suspicious login, malware detection — SLA 1 ชั่วโมง
   - P3 (Medium): Policy violation, unusual activity — SLA 4 ชั่วโมง
   - P4 (Low): Informational alerts — SLA 24 ชั่วโมง

3. **Assign to SOC Analyst / มอบหมายให้ SOC Analyst**
   - Auto-assign ตาม skill level และ workload
   - รองรับ round-robin และ skill-based routing
   - Escalate อัตโนมัติหาก SLA ใกล้หมด

4. **Acknowledge & Investigate / รับทราบและสอบสวน**
   - Analyst กด acknowledge เพื่อหยุด SLA timer
   - ตรวจสอบ source events, IOCs, affected systems
   - ใช้ SOAR playbook สำหรับ guided investigation

5. **True/False Positive Decision / การตัดสินว่าจริงหรือเท็จ**
   - True Positive: escalate เป็น incident
   - False Positive: ปิด alert + ปรับ detection rule เพื่อลด FP
   - บันทึก analyst notes สำหรับ knowledge base

6. **Escalate to Incident / ยกระดับเป็น Incident**
   - สร้าง Incident ticket ใน case management
   - รวม related alerts ทั้งหมดเข้า incident
   - แจ้งเตือน Incident Response Team

---

### 6. Investigation Flow / Flow การสอบสวน

```
┌─────────────────┐
│  Investigation  │
│  Initiated      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Scope          │
│  Definition     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Evidence       │
│  Collection     │
└────────┬────────┘
         │
    ┌────┼────────┐
    │    │        │
    ▼    ▼        ▼
┌─────┐┌─────┐┌──────┐
│Log  ││Net  ││Endpt │
│Query││Capt ││Artif.│
└──┬──┘└──┬──┘└──┬───┘
   │      │      │
   └──────┼──────┘
          │
          ▼
┌─────────────────┐
│  Timeline       │
│  Reconstruction │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Root Cause     │
│  Analysis       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Investigation  │
│  Report         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Investigation Initiated / เริ่มการสอบสวน**
   - เปิด investigation case จาก alert หรือ incident
   - มอบหมาย lead investigator
   - ตั้ง scope และ timeline เบื้องต้น

2. **Scope Definition / การกำหนดขอบเขต**
   - ระบุ affected systems, users, time range
   - กำหนด investigation questions (Who, What, When, How)
   - ระบุ data sources ที่ต้องวิเคราะห์

3. **Evidence Collection / การเก็บรวบรวมหลักฐาน**
   - Log Query: ค้นหา events จาก SIEM, firewall, proxy logs
   - Network Capture: ดึง PCAP จาก NDR/packet capture
   - Endpoint Artifacts: เก็บ memory dump, process list, file hashes จาก EDR

4. **Timeline Reconstruction / การสร้าง Timeline**
   - สร้าง timeline ของเหตุการณ์ตามลำดับเวลา
   - Correlate events จากหลาย sources
   - ระบุ initial access point และ lateral movement

5. **Root Cause Analysis / การวิเคราะห์สาเหตุ**
   - ระบุ attack vector (phishing, exploit, insider)
   - ระบุ vulnerabilities ที่ถูก exploit
   - ระบุ impact (data breach, service disruption)

6. **Investigation Report / รายงานการสอบสวน**
   - สรุปผลการสอบสวน (executive summary)
   - รายละเอียด timeline และ technical findings
   - ข้อเสนอแนะการแก้ไขและป้องกัน

---

### 7. Incident Response Flow / Flow การตอบสนองต่อ Incident

```
┌─────────────────┐
│  Incident       │
│  Declared       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Severity       │
│  Assessment     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Sev 1 │  │Sev 2+│
│Major │  │Minor │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Standard IR Process
   ▼
┌─────────────────┐
│  Containment    │
│  Actions        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Eradication    │
│  & Clean-up     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Recovery &     │
│  Validation     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Post-Incident  │
│  Review (PIR)   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Incident Declared / ประกาศ Incident**
   - ประกาศ incident อย่างเป็นทางการ
   - เรียก Incident Response Team (IRT)
   - เปิด communication channel (War Room, Slack channel)

2. **Severity Assessment / การประเมินความรุนแรง**
   - Sev 1 (Major): Data breach, ransomware, service outage — CEO notification
   - Sev 2 (Significant): Malware spread, account compromise — CISO notification
   - Sev 3 (Minor): Isolated malware, policy violation — Manager notification

3. **Containment Actions / การควบคุมสถานการณ์**
   - Network: isolate affected segments, block malicious IPs
   - Endpoint: quarantine infected machines, disable accounts
   - Application: disable compromised services, rotate credentials
   - ใช้ SOAR automation สำหรับ rapid containment

4. **Eradication & Clean-up / การกำจัดและทำความสะอาด**
   - ลบ malware, backdoor, persistence mechanisms
   - Patch vulnerabilities ที่ถูก exploit
   - Reset compromised credentials ทั้งหมด

5. **Recovery & Validation / การกู้คืนและตรวจสอบ**
   - Restore systems จาก clean backup
   - ตรวจสอบว่า threat ถูกกำจัดหมดแล้ว
   - Monitor อย่างใกล้ชิดเป็นเวลา 72 ชั่วโมงหลังกู้คืน

6. **Post-Incident Review / การทบทวนหลัง Incident**
   - จัดประชุม Post-Incident Review (PIR) ภายใน 5 วัน
   - สรุปบทเรียน (Lessons Learned)
   - อัปเดต detection rules, playbooks, policies

---

### 8. Forensics Flow / Flow การวิเคราะห์ทางนิติวิทยาศาสตร์ดิจิทัล

```
┌─────────────────┐
│  Forensics      │
│  Request        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Legal Hold &   │
│  Authorization  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Apprvd│  │Deny  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Close Request
   ▼
┌─────────────────┐
│  Evidence       │
│  Acquisition    │
│  (Forensic Copy)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Integrity      │
│  Verification   │
│  (Hash Chain)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Deep Analysis  │
│  (Memory, Disk, │
│   Network)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Expert Report  │
│  & Chain of     │
│  Custody        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Forensics Request / คำขอวิเคราะห์ทางนิติวิทยาศาสตร์**
   - รับคำขอจาก Incident Response, Legal, หรือ HR
   - ระบุ scope: ระบบที่ต้องวิเคราะห์, ช่วงเวลา, วัตถุประสงค์
   - กำหนด priority ตามความเร่งด่วนของคดี

2. **Legal Hold & Authorization / การอายัดหลักฐานและขออนุมัติ**
   - ออกคำสั่ง Legal Hold เพื่อป้องกันการลบข้อมูล
   - ขออนุมัติจาก Legal/Compliance team
   - บันทึก authorization chain สำหรับ court admissibility

3. **Evidence Acquisition / การเก็บหลักฐาน**
   - สร้าง forensic image (bit-by-bit copy) ของ disk
   - Capture memory dump ก่อนปิดเครื่อง
   - เก็บ network traffic captures (PCAP)
   - เก็บ cloud instance snapshots

4. **Integrity Verification / การตรวจสอบความสมบูรณ์**
   - คำนวณ hash (SHA-256) ของหลักฐานทุกชิ้น
   - เปรียบเทียบ hash ก่อนและหลัง acquisition
   - สร้าง hash chain สำหรับ chain of custody

5. **Deep Analysis / การวิเคราะห์เชิงลึก**
   - Memory Analysis: ตรวจหา malware, injected code, credentials
   - Disk Analysis: recover deleted files, analyze file system artifacts
   - Network Analysis: reconstruct sessions, extract transferred files
   - Log Analysis: correlate events จากหลาย sources

6. **Expert Report & Chain of Custody / รายงานผู้เชี่ยวชาญ**
   - สร้างรายงานที่ใช้ในชั้นศาลได้ (court-admissible report)
   - บันทึก chain of custody ครบทุกขั้นตอน
   - แนบ IOCs และข้อเสนอแนะการป้องกัน

---

## 📝 Notes / หมายเหตุ

### Error Handling / การจัดการข้อผิดพลาด
- หาก log collection agent ล้มเหลว ระบบจะแจ้งเตือนและ retry อัตโนมัติ
- หาก parser ไม่สามารถ parse log ได้ จะส่งไป Dead Letter Queue พร้อม alert
- หาก correlation engine overload จะ queue events และ scale out workers
- รองรับ graceful degradation เมื่อ threat intel feeds ไม่พร้อมใช้งาน

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ
- ออกแบบให้รองรับ 100,000+ Events Per Second (EPS)
- ใช้ Kafka สำหรับ event buffering เพื่อรองรับ burst traffic
- ใช้ hot/warm/cold storage tiers เพื่อลดต้นทุน storage
- Correlation rules ควรประมวลผลภายใน 5 วินาทีหลังรับ event
- ใช้ Elasticsearch cluster สำหรับ fast search (< 3 วินาทีสำหรับ 90-day query)

### Security Considerations / ข้อควรพิจารณาด้านความปลอดภัย
- เข้ารหัส log ทั้ง in-transit (TLS 1.3) และ at-rest (AES-256)
- ใช้ RBAC สำหรับการเข้าถึง SIEM (Analyst, Senior Analyst, Admin)
- บันทึก audit log ทุกการ query และ export ข้อมูลจาก SIEM
- ป้องกันการ tamper log ด้วย write-once storage และ digital signature
- แยก SIEM infrastructure ออกจาก production network (isolated management network)

### Integration Points / จุดเชื่อมต่อ
- **Firewall / IDS/IPS**: รับ log สำหรับ network security monitoring
- **EDR (Endpoint Detection)**: รับ endpoint events และ telemetry
- **Threat Intelligence Platform**: รับ IOC feeds (STIX/TAXII)
- **SOAR (Security Orchestration)**: ส่ง alerts สำหรับ automated response
- **Ticketing System (Jira/ServiceNow)**: สร้าง incident tickets อัตโนมัติ
- **CCTV / Access Control**: รับ physical security events สำหรับ correlation
- **IAM System**: รับ authentication/authorization events

---

**Last Updated:** February 24, 2026
