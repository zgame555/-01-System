# Cloud Infrastructure System Flow / Flow ระบบโครงสร้างพื้นฐานคลาวด์

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบโครงสร้างพื้นฐานคลาวด์ ครอบคลุมกระบวนการสำคัญตั้งแต่การสร้าง VM, Container/K8s, Auto-Scaling, Load Balancing, Storage, Network, Billing และ Monitoring

---

## 🔄 Core Flows / Flow หลัก

### 1. VM Provisioning Flow / Flow การสร้าง Virtual Machine

```
┌─────────────────┐
│  Request VM     │
│  (Console/API)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Config  │
│  (CPU/RAM/Disk) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Image   │
│  (OS/Template)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Network &      │
│  Security Group │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Quota &        │
│  Budget Check   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Exceed│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Request Quota Increase
   ▼
┌─────────────────┐
│  Provision VM   │
│  & Boot         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Post-provision │
│  (Ansible/Chef) │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Request VM / ขอสร้าง VM**
   - สร้างผ่าน Console, CLI หรือ API
   - ระบุชื่อ, Region, Availability Zone
   - เลือก On-Demand / Reserved / Spot

2. **Select Configuration / เลือกสเปค**
   - เลือก Instance Type (t3.medium, c5.xlarge)
   - กำหนด vCPU, RAM, Storage
   - เลือก GPU (ถ้าต้องการ)

3. **Select Image / เลือก OS Image**
   - เลือก AMI / OS Template
   - Custom Image จาก Golden Image
   - กำหนด User Data / Cloud-init Script

4. **Network Setup / ตั้งค่า Network**
   - เลือก VPC และ Subnet
   - กำหนด Security Group Rules
   - Assign Public/Private IP

5. **Quota Check / ตรวจสอบโควตา**
   - ตรวจสอบ Service Quota
   - ตรวจสอบ Budget Limit
   - Approval Workflow (ถ้าเกินงบ)

6. **Provision / สร้าง VM**
   - สร้าง VM Instance
   - รอจน Status = Running
   - รัน Configuration Management (Ansible)

---

### 2. Container / Kubernetes Flow / Flow Container และ K8s

```
┌─────────────────┐
│  Create Cluster │
│  (EKS/GKE/AKS) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Configure Node │
│  Pools          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Deploy         │
│  Manifests      │
│  (Helm/Kustomize)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Service &      │
│  Ingress Setup  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Health Check   │
│  & Readiness    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Monitoring &   │
│  Logging        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Cluster / สร้าง Cluster**
   - เลือก Managed K8s Service (EKS, GKE, AKS)
   - กำหนด K8s Version
   - ตั้งค่า Control Plane

2. **Configure Node Pools / ตั้งค่า Node**
   - กำหนด Node Type (CPU/GPU Optimized)
   - ตั้งค่า Auto-scaling (min/max nodes)
   - แยก Node Pool (system, application, batch)

3. **Deploy Manifests / Deploy แอปพลิเคชัน**
   - ใช้ Helm Charts หรือ Kustomize
   - กำหนด Resource Limits (CPU/Memory)
   - ตั้งค่า HPA (Horizontal Pod Autoscaler)

4. **Service & Ingress / ตั้งค่า Network**
   - สร้าง Service (ClusterIP, LoadBalancer)
   - ตั้งค่า Ingress Controller (Nginx, ALB)
   - กำหนด TLS Certificate

5. **Health Checks / ตรวจสุขภาพ**
   - Liveness Probe: Restart ถ้า Pod ตาย
   - Readiness Probe: ไม่ส่ง Traffic ถ้ายังไม่พร้อม
   - Startup Probe: รอ Application เริ่มต้น

6. **Monitoring / ตรวจสอบ**
   - Prometheus สำหรับ Metrics
   - Fluentd/Fluent Bit สำหรับ Logs
   - Grafana Dashboard

---

### 3. Auto-Scaling Flow / Flow การปรับขนาดอัตโนมัติ

```
┌─────────────────┐
│  Collect        │
│  Metrics        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Evaluate       │
│  Scaling Policy │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Scale │  │Scale     │
│Out   │  │In        │
└──┬───┘  └──┬───────┘
   │         │
   └────┬────┘
        │
        ▼
┌─────────────────┐
│  Cooldown       │
│  Period         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Health Check   │
│  New Instances  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Load    │
│  Balancer       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Collect Metrics / เก็บ Metrics**
   - CPU Utilization
   - Memory Usage
   - Request Count / Queue Depth
   - Custom Metrics (Active Connections)

2. **Evaluate Policy / ประเมินกฎ Scaling**
   - Target Tracking: รักษา CPU 60-70%
   - Step Scaling: เพิ่มตาม Threshold
   - Scheduled Scaling: ตามตารางเวลา (Peak Hours)

3. **Scale Out / เพิ่ม Instance**
   - สร้าง Instance ใหม่จาก Launch Template
   - รอ Instance ผ่าน Health Check
   - เพิ่มเข้า Load Balancer

4. **Scale In / ลด Instance**
   - เลือก Instance ที่จะ Terminate (Oldest/Newest)
   - Drain Connections ก่อน Terminate
   - ลบออกจาก Load Balancer

5. **Cooldown / ช่วงพักระหว่าง Scaling**
   - ป้องกัน Scaling ถี่เกินไป
   - รอ 300 วินาที (ค่าเริ่มต้น)

6. **Update LB / อัปเดต Load Balancer**
   - เพิ่ม/ลบ Targets
   - ตรวจสอบ Health Check Status
   - Distribute Traffic ใหม่

---

### 4. Load Balancing Flow / Flow การกระจายโหลด

```
┌─────────────────┐
│  Client Request │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  DNS Resolution │
│  (Route53/CF)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Load Balancer  │
│  (L4/L7)        │
└────────┬────────┘
         │
    ┌────┴─────────┬────────────┐
    │              │            │
    ▼              ▼            ▼
┌──────┐   ┌──────────┐  ┌──────────┐
│Server│   │Server    │  │Server    │
│  A   │   │  B       │  │  C       │
└──────┘   └──────────┘  └──────────┘
         │
         ▼
┌─────────────────┐
│  Health Check   │
│  (Periodic)     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Healthy│ │Unhealthy │
└──────┘  └──┬───────┘
             │
             └──► Remove from Pool
```

**ขั้นตอนการทำงาน:**

1. **Client Request / Request จากลูกค้า**
   - ผู้ใช้เข้าเว็บไซต์/API
   - DNS resolve ไปยัง Load Balancer IP
   - TLS Termination ที่ LB

2. **DNS Resolution / แปลง DNS**
   - Route53 / CloudFlare DNS
   - Geo-based Routing (ส่งไป Region ใกล้)
   - Failover DNS (ถ้า Primary ล่ม)

3. **Load Balancer / กระจาย Traffic**
   - L4 (Network LB): TCP/UDP Level
   - L7 (Application LB): HTTP/HTTPS Level
   - Algorithm: Round Robin, Least Connections, IP Hash

4. **Backend Servers / เซิร์ฟเวอร์ปลายทาง**
   - กระจาย Traffic ไปยัง Healthy Servers
   - Session Affinity (Sticky Session) ถ้าจำเป็น
   - Connection Draining เมื่อ Server ถูกถอด

5. **Health Check / ตรวจสุขภาพ**
   - ตรวจทุก 10-30 วินาที
   - HTTP GET /health ► Expect 200
   - Unhealthy Threshold: 3 ครั้งติดต่อกัน

---

### 5. Storage Management Flow / Flow จัดการ Storage

```
┌─────────────────┐
│  Storage        │
│  Request        │
└────────┬────────┘
         │
    ┌────┴─────────┬────────────┐
    │              │            │
    ▼              ▼            ▼
┌──────┐   ┌──────────┐  ┌──────────┐
│Block │   │Object    │  │File      │
│(EBS) │   │(S3)      │  │(EFS/NFS) │
└──┬───┘   └──┬───────┘  └──┬───────┘
   │          │             │
   └────┬─────┴─────────────┘
        │
        ▼
┌─────────────────┐
│  Configure      │
│  (Size/IOPS/    │
│   Lifecycle)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Backup &       │
│  Replication    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Monitor Usage  │
│  & Cost         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Storage Request / ขอ Storage**
   - กำหนดประเภทการใช้งาน
   - ประมาณขนาดและ Performance

2. **Select Type / เลือกประเภท**
   - Block Storage (EBS): Database, Boot Disk
   - Object Storage (S3): ไฟล์, Backup, Static Assets
   - File Storage (EFS): Shared Access

3. **Configure / ตั้งค่า**
   - กำหนดขนาด, IOPS, Throughput
   - ตั้ง Lifecycle Policy (S3: Standard ► IA ► Glacier)
   - ตั้ง Encryption (AES-256, KMS)

4. **Backup / สำรองข้อมูล**
   - Automated Snapshot (Daily)
   - Cross-Region Replication
   - Point-in-Time Recovery

5. **Monitor / ตรวจสอบ**
   - Usage Percentage
   - IOPS Utilization
   - Cost per GB

---

### 6. Network Management Flow / Flow จัดการ Network

```
┌─────────────────┐
│  Design VPC     │
│  Architecture   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Subnets │
│  (Public/Priv)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Route Tables   │
│  & NAT Gateway  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Security       │
│  Groups & NACL  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  VPN / Peering  │
│  / Transit GW   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  DNS & CDN      │
│  Configuration  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Design VPC / ออกแบบ VPC**
   - กำหนด CIDR Block (10.0.0.0/16)
   - วางแผน Subnet Strategy
   - Multi-AZ สำหรับ HA

2. **Create Subnets / สร้าง Subnet**
   - Public Subnet: Load Balancer, Bastion
   - Private Subnet: Application, Database
   - Isolated Subnet: Database (ไม่มี Internet)

3. **Routing / ตั้งค่า Route**
   - Internet Gateway สำหรับ Public Subnet
   - NAT Gateway สำหรับ Private ► Internet
   - Route Table Associations

4. **Security / ความปลอดภัย**
   - Security Groups: Stateful Firewall
   - NACL: Stateless Firewall
   - Principle of Least Privilege

5. **Connectivity / การเชื่อมต่อ**
   - VPN: เชื่อมต่อ On-premise
   - VPC Peering: เชื่อมต่อระหว่าง VPC
   - Transit Gateway: Hub-and-Spoke

6. **DNS & CDN / DNS และ CDN**
   - Route53 / CloudFlare DNS
   - CloudFront / CloudFlare CDN
   - SSL/TLS Certificate Management

---

### 7. Cloud Billing Flow / Flow การจัดการค่าใช้จ่าย

```
┌─────────────────┐
│  Resource Usage  │
│  Tracking       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Cost           │
│  Allocation     │
│  (Tags/Accounts)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Budget Alert   │
│  Monitoring     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Under │  │Over      │
│Budget│  │Budget    │
└──────┘  └──┬───────┘
             │
             └──► Alert & Action
         │
         ▼
┌─────────────────┐
│  Optimization   │
│  Recommendations│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Monthly Bill   │
│  & Report       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Usage Tracking / ติดตามการใช้งาน**
   - เก็บ Usage Metrics ทุก Resource
   - แยกตาม Service, Region, Account
   - Real-time Cost Dashboard

2. **Cost Allocation / จัดสรรค่าใช้จ่าย**
   - ใช้ Tags (team, project, environment)
   - แยก Account ตาม Business Unit
   - Shared Cost Distribution

3. **Budget Alert / แจ้งเตือนงบ**
   - ตั้ง Budget ต่อเดือน/ไตรมาส
   - Alert ที่ 50%, 80%, 100% ของ Budget
   - Auto-action (Stop Instance) ที่ 120%

4. **Optimization / ปรับปรุงค่าใช้จ่าย**
   - Reserved Instances สำหรับ Steady-state
   - Spot Instances สำหรับ Batch Jobs
   - Right-sizing Recommendations
   - Idle Resource Detection

5. **Monthly Report / รายงานประจำเดือน**
   - Cost Breakdown by Service
   - Month-over-Month Comparison
   - Forecast Next Month

---

### 8. Cloud Monitoring Flow / Flow การ Monitor Cloud

```
┌─────────────────┐
│  Agent/API      │
│  Data Collection│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Metric Store   │
│  (CloudWatch/   │
│   Prometheus)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Dashboard &    │
│  Visualization  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Alerting &     │
│  Notification   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auto-healing   │
│  Actions        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Capacity       │
│  Planning       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Data Collection / เก็บข้อมูล**
   - CloudWatch Agent / Node Exporter
   - API Polling สำหรับ Managed Services
   - Custom Metrics จาก Application

2. **Metric Store / เก็บ Metrics**
   - CloudWatch Metrics / Prometheus
   - Log Aggregation (CloudWatch Logs, ELK)
   - Retention Policy (30/90/365 วัน)

3. **Dashboard / แดชบอร์ด**
   - Infrastructure Overview
   - Service Health Map
   - Cost & Usage Overview

4. **Alerting / แจ้งเตือน**
   - Threshold-based Alerts
   - Anomaly Detection
   - Composite Alerts (หลายเงื่อนไข)

5. **Auto-healing / ซ่อมอัตโนมัติ**
   - Auto-restart Unhealthy Instance
   - Auto-scale เมื่อ Load สูง
   - Lambda Trigger สำหรับ Remediation

6. **Capacity Planning / วางแผนกำลังการผลิต**
   - Forecast Usage Trends
   - Recommend Instance Types
   - Plan สำหรับ Peak Season

---

## 📝 Notes / หมายเหตุ

### Error Handling / การจัดการข้อผิดพลาด

- Multi-AZ สำหรับ High Availability
- Auto-recovery สำหรับ Instance Failure
- Circuit Breaker สำหรับ Service Dependencies
- Disaster Recovery Plan (RTO/RPO)

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- ใช้ CDN สำหรับ Static Content
- ใช้ ElastiCache/Redis สำหรับ Caching
- ใช้ Read Replicas สำหรับ Database
- Right-sizing Instances ตาม Workload

### Security Considerations / ข้อควรพิจารณาด้านความปลอดภัย

- Encryption at Rest & in Transit
- IAM Least Privilege
- VPC Security Groups & NACLs
- WAF สำหรับ Web Applications
- GuardDuty / Security Hub

### Integration Points / จุดเชื่อมต่อ

- IaC: Terraform, CloudFormation, Pulumi
- CI/CD: GitHub Actions, ArgoCD
- Monitoring: Prometheus, Grafana, Datadog
- Cost: AWS Cost Explorer, Kubecost

---

**Last Updated:** February 24, 2026
