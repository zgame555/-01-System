# Network Management System Flow / Flow ระบบจัดการเครือข่าย

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบจัดการเครือข่าย (Network Management) ครอบคลุมกระบวนการสำคัญต่างๆ ตั้งแต่การค้นหาอุปกรณ์, การสร้าง Topology Map, การจัดการ Fault, การตรวจสอบ Performance, การ Configure อุปกรณ์, การอัปเดต Firmware และการวางแผน Capacity

---

## 🔄 Core Flows / Flow หลัก

### 1. Device Discovery Flow / Flow การค้นหาอุปกรณ์

```
┌─────────────────┐
│  Define          │
│  Discovery       │
│  Scope           │
│  (IP Range/VLAN) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Configure       │
│  Protocols       │
│  (SNMP/ICMP/     │
│   NetFlow/SSH)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Run Discovery   │
│  Scan            │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Identify        │
│  Device Type     │
│  (Router/Switch/ │
│   Firewall/AP)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Collect Device  │
│  Details         │
│  (Model/OS/      │
│   Interfaces)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Register in     │
│  Inventory       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Start           │
│  Monitoring      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Define Scope / กำหนดขอบเขต**
   - กำหนด IP ranges (e.g., 10.0.0.0/8)
   - กำหนด VLAN IDs
   - กำหนด Site / Location
   - กำหนด Excluded IPs

2. **Configure Protocols / ตั้งค่า Protocols**
   - SNMP v2c/v3 credentials
   - SSH/Telnet credentials
   - WMI credentials (Windows)
   - API tokens (Cloud devices)

3. **Run Discovery Scan / รัน Scan**
   - Ping sweep (ICMP)
   - SNMP walk
   - Port scan (TCP/UDP)
   - ARP table collection

4. **Identify Device Type / ระบุประเภทอุปกรณ์**
   - Router, Switch, Firewall, Load balancer
   - Access Point, WLC
   - Server, Storage
   - IoT devices

5. **Collect Details / เก็บรายละเอียด**
   - Vendor, Model, Serial number
   - OS version, Firmware
   - Interface list (IP, MAC, Speed)
   - Connected neighbors (CDP/LLDP)

6. **Register / ลงทะเบียน**
   - สร้าง Device record ในระบบ
   - Assign ให้ Site / Group
   - กำหนด Tags / Labels

7. **Start Monitoring / เริ่มตรวจสอบ**
   - เปิด SNMP polling
   - เปิด Syslog collection
   - ตั้ง Alert thresholds

---

### 2. Topology Map Flow / Flow การสร้าง Topology Map

```
┌─────────────────┐
│  Collect         │
│  Neighbor Data   │
│  (CDP/LLDP/ARP)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Build           │
│  Adjacency       │
│  Graph           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auto-Layout     │
│  (Layer 2/       │
│   Layer 3)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Enrich with     │
│  Status &        │
│  Metrics         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Custom   │
│  Views           │
│  (Site/VLAN/     │
│   Service)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Real-time       │
│  Status Update   │
│  (Color-coded)   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Collect Neighbor Data / เก็บข้อมูล Neighbor**
   - ดึง CDP/LLDP จากทุกอุปกรณ์
   - ดึง ARP tables
   - ดึง Routing tables
   - ดึง MAC address tables

2. **Build Adjacency Graph / สร้าง Graph**
   - สร้าง Nodes (อุปกรณ์)
   - สร้าง Edges (การเชื่อมต่อ)
   - ระบุ Link speed / type

3. **Auto-Layout / จัด Layout อัตโนมัติ**
   - Layer 2 topology (Switch level)
   - Layer 3 topology (Router level)
   - Hierarchical layout (Core → Distribution → Access)

4. **Enrich with Status / เพิ่มสถานะ**
   - แสดง Device status (Up/Down/Degraded)
   - แสดง Link utilization (%)
   - แสดง Interface errors

5. **Custom Views / สร้างมุมมอง**
   - Site-based view (แยกตามสถานที่)
   - VLAN-based view
   - Service-based view (แยกตามบริการ)
   - Geographic map view

6. **Real-time Update / อัปเดต Real-time**
   - Color coding: Green (OK), Yellow (Warning), Red (Critical)
   - Flash animation เมื่อมี Alert
   - Click-through สำหรับ Device details

---

### 3. Fault Management Flow / Flow การจัดการ Fault

```
┌─────────────────┐
│  Receive Event   │
│  (SNMP Trap/     │
│   Syslog/API)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Event           │
│  Correlation     │
│  & Deduplication │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Classify        │
│  Severity        │
│  (Critical/      │
│   Major/Minor)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Root Cause      │
│  Analysis        │
│  (RCA)           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create          │
│  Incident        │
│  Ticket          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auto-remediate  │
│  or Assign to    │
│  NOC Team        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Fixed │  │Escalate  │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► L2/L3 Support
   │
   ▼
┌─────────────────┐
│  Clear Alarm     │
│  & Close Ticket  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Receive Event / รับ Event**
   - SNMP Traps จากอุปกรณ์
   - Syslog messages
   - API notifications
   - Synthetic monitoring (Ping/HTTP checks)

2. **Event Correlation / จับคู่ Events**
   - ลบ Duplicate events
   - Correlate related events (เช่น Interface down → Multiple device unreachable)
   - Suppress flapping alarms
   - รวม Events เป็น 1 Alarm

3. **Classify Severity / จัดระดับความรุนแรง**
   - Critical: Core device down, Major outage
   - Major: Important service affected
   - Minor: Non-critical warning
   - Info: Informational event

4. **Root Cause Analysis / วิเคราะห์สาเหตุ**
   - ใช้ Topology ระบุ Root cause
   - ระบุ Upstream device ที่มีปัญหา
   - แยก Symptom ออกจาก Root cause

5. **Create Incident / สร้าง Incident ticket**
   - สร้างอัตโนมัติจาก Alarm
   - ระบุ Affected services
   - ระบุ Affected customers

6. **Remediate / แก้ไข**
   - Auto-remediate: Restart service, Failover
   - Manual: มอบหมายให้ NOC team
   - Escalate: ส่งต่อ L2/L3 support

7. **Clear & Close / ล้าง Alarm และปิด Ticket**
   - ยืนยัน Alarm cleared
   - บันทึก Resolution details
   - ปิด Incident ticket
   - อัปเดต Knowledge base

---

### 4. Performance Monitoring Flow / Flow การตรวจสอบ Performance

```
┌─────────────────┐
│  Define          │
│  Metrics &       │
│  Thresholds      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Collect Data    │
│  (SNMP Poll/     │
│   NetFlow/       │
│   Streaming)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Store in        │
│  Time-series     │
│  Database        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Analyze &       │
│  Baseline        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Visualize       │
│  Dashboards      │
│  & Graphs        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Alert on        │
│  Threshold       │
│  Breach          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate        │
│  Performance     │
│  Reports         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Define Metrics / กำหนด Metrics**
   - CPU utilization, Memory usage
   - Interface bandwidth utilization
   - Latency, Jitter, Packet loss
   - Error rates, CRC errors

2. **Collect Data / เก็บข้อมูล**
   - SNMP polling (ทุก 5 นาที)
   - NetFlow/sFlow (Traffic analysis)
   - Streaming telemetry (gNMI/gRPC)
   - Synthetic monitoring (Ping/Traceroute)

3. **Store in TSDB / จัดเก็บ**
   - บันทึกใน Time-series DB (InfluxDB/Prometheus)
   - Downsampling สำหรับข้อมูลเก่า
   - Retention policy (Raw: 30 days, Aggregated: 1 year)

4. **Analyze & Baseline / วิเคราะห์**
   - คำนวณ Baseline (ค่าเฉลี่ยปกติ)
   - Anomaly detection (ค่าผิดปกติ)
   - Trend analysis (แนวโน้ม)

5. **Visualize / แสดงผล**
   - Real-time dashboards (Grafana)
   - Traffic graphs
   - Top-N reports (Top talkers, Top applications)
   - Heatmaps

6. **Alert / แจ้งเตือน**
   - แจ้งเตือนเมื่อเกิน Threshold
   - แจ้งเตือนเมื่อ Anomaly detected
   - Multi-channel: Email, SMS, Slack, PagerDuty

7. **Reports / รายงาน**
   - Daily/Weekly/Monthly performance reports
   - SLA compliance reports
   - Capacity utilization reports

---

### 5. Configuration Management Flow / Flow การ Configure อุปกรณ์

```
┌─────────────────┐
│  Create Config   │
│  Template        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define          │
│  Variables       │
│  & Parameters    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate        │
│  Config          │
│  (Per Device)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review &        │
│  Approve         │
│  (Change Mgmt)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Backup Current  │
│  Config          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Push Config     │
│  to Device       │
│  (SSH/NETCONF)   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Success│  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Rollback to Backup
   │
   ▼
┌─────────────────┐
│  Verify &        │
│  Compliance      │
│  Check           │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Template / สร้าง Template**
   - สร้าง Config template (Jinja2/Mako)
   - กำหนด Sections (Interface, Routing, Security)
   - Version control template

2. **Define Variables / กำหนดตัวแปร**
   - Hostname, IP addresses
   - VLAN IDs, Subnet masks
   - Routing parameters
   - ดึงจาก CMDB / IPAM

3. **Generate Config / สร้าง Config**
   - Render template + variables
   - สร้าง Config สำหรับแต่ละอุปกรณ์
   - Preview config changes

4. **Review & Approve / อนุมัติ**
   - Change request ในระบบ Change management
   - Peer review โดย Network engineer
   - อนุมัติโดย Change manager
   - กำหนด Maintenance window

5. **Backup Current Config / สำรอง Config**
   - ดึง Running config จากอุปกรณ์
   - บันทึก Backup ในระบบ
   - เปรียบเทียบ Running vs Startup config

6. **Push Config / ส่ง Config**
   - ส่ง Config ผ่าน SSH / NETCONF / REST API
   - ใช้ Ansible / Napalm / Nornir
   - Batch push สำหรับหลายอุปกรณ์

7. **Verify & Compliance / ตรวจสอบ**
   - ตรวจสอบ Config applied ถูกต้อง
   - Compliance check กับ Security policies
   - ตรวจสอบ Service ทำงานปกติ

---

### 6. Firmware Update Flow / Flow การอัปเดต Firmware

```
┌─────────────────┐
│  Check Available │
│  Updates         │
│  (Vendor Portal) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review          │
│  Release Notes   │
│  & CVEs          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Test in Lab     │
│  Environment     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Report Bug to Vendor
   │
   ▼
┌─────────────────┐
│  Schedule        │
│  Maintenance     │
│  Window          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Stage Firmware  │
│  on Devices      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Execute         │
│  Upgrade         │
│  (Rolling/       │
│   Parallel)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Post-upgrade    │
│  Verification    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Check Updates / ตรวจสอบ Update**
   - ตรวจสอบ Vendor portal
   - ตรวจสอบ Security advisories (CVE)
   - เปรียบเทียบ Current vs Latest version

2. **Review Release Notes / อ่าน Release notes**
   - ตรวจสอบ Bug fixes
   - ตรวจสอบ New features
   - ตรวจสอบ Known issues
   - ประเมิน Impact / Risk

3. **Test in Lab / ทดสอบใน Lab**
   - อัปเกรดใน Lab environment
   - ทดสอบ Functionality
   - ทดสอบ Compatibility กับ Config ปัจจุบัน

4. **Schedule Window / กำหนดเวลา**
   - เลือก Maintenance window (Off-peak)
   - แจ้ง Stakeholders
   - เตรียม Rollback plan

5. **Stage Firmware / เตรียม Firmware**
   - Upload firmware ไปยังอุปกรณ์
   - Verify checksum (MD5/SHA256)
   - ตรวจสอบ Storage space

6. **Execute Upgrade / ดำเนินการอัปเกรด**
   - Rolling upgrade: ทีละตัว (ลด Impact)
   - Parallel upgrade: พร้อมกัน (ลดเวลา)
   - Reboot อุปกรณ์

7. **Post-upgrade Verification / ตรวจสอบหลังอัปเกรด**
   - ตรวจสอบ Firmware version ใหม่
   - ตรวจสอบ Services ทำงานปกติ
   - ตรวจสอบ Performance baseline
   - อัปเดต Inventory records

---

### 7. Capacity Planning Flow / Flow การวางแผน Capacity

```
┌─────────────────┐
│  Collect         │
│  Historical      │
│  Usage Data      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Analyze         │
│  Trends &        │
│  Patterns        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Forecast        │
│  Future Demand   │
│  (ML/Statistical)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Identify        │
│  Bottlenecks     │
│  & At-risk       │
│  Resources       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Plan Capacity   │
│  Upgrades        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Budget &        │
│  Procurement     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Execute &       │
│  Monitor         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Collect Historical Data / เก็บข้อมูลย้อนหลัง**
   - Bandwidth utilization (6-12 เดือนย้อนหลัง)
   - Device resource usage (CPU/Memory)
   - User growth rate
   - Traffic patterns (Peak/Off-peak)

2. **Analyze Trends / วิเคราะห์แนวโน้ม**
   - คำนวณ Growth rate
   - ระบุ Seasonal patterns
   - วิเคราะห์ Peak utilization

3. **Forecast Demand / พยากรณ์ความต้องการ**
   - ใช้ Statistical models (Linear regression)
   - ใช้ ML models (Time-series forecasting)
   - คำนึงถึง Business plans (New services, expansion)

4. **Identify Bottlenecks / ระบุคอขวด**
   - Links ที่ใช้งาน > 70%
   - Devices ที่ CPU > 80%
   - Ports ที่ใกล้เต็ม
   - License limits

5. **Plan Upgrades / วางแผนอัปเกรด**
   - Upgrade link bandwidth (1G → 10G)
   - เพิ่มอุปกรณ์
   - เพิ่ม License
   - ปรับ Architecture

6. **Budget & Procurement / งบประมาณและจัดซื้อ**
   - ประมาณ Cost
   - ขอ Budget approval
   - เริ่ม Procurement process

7. **Execute & Monitor / ดำเนินการ**
   - ติดตั้งอุปกรณ์/Link ใหม่
   - ตรวจสอบ Capacity เพิ่มขึ้น
   - ตรวจสอบอย่างต่อเนื่อง

---

## 📝 Notes / หมายเหตุ

### Standards & Protocols / มาตรฐานและโปรโตคอล
- SNMP v3 สำหรับ Secure monitoring
- NETCONF/YANG สำหรับ Configuration management
- gNMI/gRPC สำหรับ Streaming telemetry
- Syslog (RFC 5424) สำหรับ Log collection

### Tools & Technology / เครื่องมือ
- NMS: Zabbix, PRTG, SolarWinds, Nagios
- Automation: Ansible, Terraform, Nornir
- Visualization: Grafana, Kibana
- IPAM: NetBox, phpIPAM

### Security / ความปลอดภัย
- ใช้ SNMP v3 (Authentication + Encryption)
- ใช้ SSH แทน Telnet
- ACL สำหรับ Management access
- ใช้ Radius/TACACS+ สำหรับ AAA

### Best Practices / แนวทางปฏิบัติที่ดี
- Discovery scan ทุกสัปดาห์เพื่อหาอุปกรณ์ใหม่
- Config backup ทุกวัน
- Performance baseline ทุก Quarter
- Change management สำหรับทุกการเปลี่ยนแปลง
