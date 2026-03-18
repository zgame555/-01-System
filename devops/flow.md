# DevOps / CI-CD System Flow / Flow ระบบ DevOps และ CI/CD

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ DevOps และ CI/CD ครอบคลุมกระบวนการสำคัญตั้งแต่การ Commit โค้ด การ Build การ Test การ Deploy การ Rollback Infrastructure as Code การ Monitoring และ Release Management

---

## 🔄 Core Flows / Flow หลัก

### 1. Code Commit Flow / Flow การ Commit โค้ด

```
┌─────────────────┐
│  Developer      │
│  Write Code     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Run Local      │
│  Tests & Lint   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Git Commit     │
│  & Push         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Pre-commit     │
│  Hooks          │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Fix & Recommit
   │
   ▼
┌─────────────────┐
│  Create Pull    │
│  Request        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Code Review    │
│  & Approval     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Merge to       │
│  Main Branch    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Write Code / เขียนโค้ด**
   - สร้าง Feature Branch จาก Main
   - เขียนโค้ดตาม Coding Standards
   - เขียน Unit Tests

2. **Local Tests / ทดสอบในเครื่อง**
   - รัน Linter (ESLint, Pylint)
   - รัน Unit Tests
   - รัน Type Check (TypeScript, mypy)

3. **Git Commit / Commit โค้ด**
   - เขียน Commit Message ตาม Convention
   - Squash Commits ถ้าจำเป็น
   - Push ไปยัง Remote Repository

4. **Pre-commit Hooks / ตรวจสอบก่อน Commit**
   - ตรวจ Code Format (Prettier, Black)
   - ตรวจ Secret Detection
   - ตรวจ File Size Limit

5. **Pull Request / สร้าง PR**
   - เขียน PR Description
   - Link กับ Issue/Ticket
   - Assign Reviewers

6. **Code Review / รีวิวโค้ด**
   - Reviewer ตรวจสอบโค้ด
   - ตรวจ Logic, Security, Performance
   - Approve หรือ Request Changes

---

### 2. Build Flow / Flow การ Build

```
┌─────────────────┐
│  Trigger Build  │
│  (Merge/Tag)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Checkout       │
│  Source Code    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Install        │
│  Dependencies   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Compile /      │
│  Transpile      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Build Docker   │
│  Image          │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Notify & Fix
   │
   ▼
┌─────────────────┐
│  Push to        │
│  Registry       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Tag & Version  │
│  Artifact       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Trigger Build / เริ่ม Build**
   - Auto-trigger เมื่อ Merge ไปยัง Main
   - Manual trigger สำหรับ Hotfix
   - Tag-based trigger สำหรับ Release

2. **Checkout Code / ดึงโค้ด**
   - Clone Repository
   - Checkout ไปยัง Commit ที่ต้องการ
   - ดึง Submodules (ถ้ามี)

3. **Install Dependencies / ติดตั้ง Dependencies**
   - npm install / pip install / go mod download
   - ใช้ Cache สำหรับ Dependencies
   - ตรวจสอบ License Compliance

4. **Compile / คอมไพล์**
   - TypeScript ► JavaScript
   - Go Build / Java Compile
   - Bundle Frontend Assets

5. **Build Docker Image / สร้าง Docker Image**
   - Multi-stage Build เพื่อลดขนาด Image
   - Scan Vulnerabilities (Trivy, Snyk)
   - Tag Image ด้วย Git SHA + Version

6. **Push to Registry / อัปโหลด Image**
   - Push ไปยัง Container Registry (ECR, GCR, Docker Hub)
   - Tag: latest, version, git-sha
   - บันทึก Build Metadata

---

### 3. Test Flow / Flow การทดสอบ

```
┌─────────────────┐
│  Test Pipeline  │
│  Start          │
└────────┬────────┘
         │
    ┌────┴─────────┬────────────┐
    │              │            │
    ▼              ▼            ▼
┌──────┐   ┌──────────┐  ┌──────────┐
│Unit  │   │Integration│ │E2E      │
│Tests │   │Tests     │  │Tests    │
└──┬───┘   └──┬───────┘  └──┬───────┘
   │          │             │
   └────┬─────┴─────────────┘
        │
        ▼
┌─────────────────┐
│  Code Coverage  │
│  Report         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Security Scan  │
│  (SAST/DAST)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Performance    │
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
   │         └──► Block & Notify
   ▼
┌─────────────────┐
│  Quality Gate   │
│  Approved       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Unit Tests / ทดสอบหน่วย**
   - รัน Unit Tests ทั้งหมด
   - ตรวจสอบ Coverage > 80%
   - Parallel Execution สำหรับความเร็ว

2. **Integration Tests / ทดสอบการเชื่อมต่อ**
   - ทดสอบ API Endpoints
   - ทดสอบ Database Queries
   - ทดสอบกับ External Services (Mock/Stub)

3. **E2E Tests / ทดสอบ End-to-End**
   - รัน Automated UI Tests (Playwright, Cypress)
   - ทดสอบ Critical User Flows
   - รันบน Staging Environment

4. **Security Scan / สแกนความปลอดภัย**
   - SAST: Static Application Security Testing
   - DAST: Dynamic Application Security Testing
   - Dependency Vulnerability Scan

5. **Performance Test / ทดสอบประสิทธิภาพ**
   - Load Testing (k6, JMeter)
   - Stress Testing
   - ตรวจสอบ Response Time < SLA

6. **Quality Gate / ด่านคุณภาพ**
   - ตรวจสอบผลทุก Test Pass
   - Coverage ผ่านเกณฑ์
   - ไม่มี Critical/High Vulnerability

---

### 4. Deploy Flow / Flow การ Deploy

```
┌─────────────────┐
│  Deployment     │
│  Trigger        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select         │
│  Environment    │
└────────┬────────┘
         │
    ┌────┴─────────┬────────────┐
    │              │            │
    ▼              ▼            ▼
┌──────┐   ┌──────────┐  ┌──────────┐
│Dev   │   │Staging   │  │Production│
└──┬───┘   └──┬───────┘  └──┬───────┘
   │          │             │
   └────┬─────┴─────────────┘
        │
        ▼
┌─────────────────┐
│  Pre-deploy     │
│  Checks         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Deploy Strategy│
│  (Blue/Green,   │
│   Canary, Roll) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Health Check   │
│  & Smoke Test   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Auto Rollback
   ▼
┌─────────────────┐
│  Promote /      │
│  Full Rollout   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Trigger / เริ่มการ Deploy**
   - Auto-deploy หลัง Tests ผ่าน (Dev/Staging)
   - Manual Approval สำหรับ Production
   - Scheduled Deploy (Maintenance Window)

2. **Select Environment / เลือก Environment**
   - Dev: ทุก Merge
   - Staging: ทุก Release Candidate
   - Production: หลัง QA Sign-off

3. **Pre-deploy Checks / ตรวจสอบก่อน Deploy**
   - ตรวจสอบ Database Migration
   - ตรวจสอบ Config/Secret พร้อม
   - ตรวจสอบ Dependencies ภายนอก

4. **Deploy Strategy / กลยุทธ์การ Deploy**
   - Blue/Green: สลับ Traffic ทั้งหมด
   - Canary: ค่อยๆ เพิ่ม Traffic (5% ► 25% ► 100%)
   - Rolling Update: อัปเดตทีละ Pod

5. **Health Check / ตรวจสุขภาพ**
   - ตรวจ HTTP Health Endpoint
   - ตรวจ Database Connection
   - รัน Smoke Tests

6. **Promote / เปิดใช้งานเต็ม**
   - เปลี่ยน Traffic 100% ไปยัง Version ใหม่
   - อัปเดต Deployment Record
   - แจ้ง Team ว่า Deploy สำเร็จ

---

### 5. Rollback Flow / Flow การ Rollback

```
┌─────────────────┐
│  Issue Detected │
│  (Alert/Manual) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assess Impact  │
│  & Severity     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Auto  │  │Manual    │
│Roll  │  │Decision  │
│back  │  │          │
└──┬───┘  └──┬───────┘
   │         │
   └────┬────┘
        │
        ▼
┌─────────────────┐
│  Revert to      │
│  Previous Ver   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  DB Migration   │
│  Rollback       │
│  (if needed)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify System  │
│  Healthy        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Post-mortem    │
│  & RCA          │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Issue Detected / ตรวจพบปัญหา**
   - Auto-detect: Health Check Fail, Error Rate Spike
   - Manual: User Report, QA พบบัก
   - Alert ส่งไปยัง On-call Engineer

2. **Assess Impact / ประเมินผลกระทบ**
   - ตรวจสอบ Error Rate, Latency
   - จำนวน Users ที่ได้รับผลกระทบ
   - ตัดสินใจ Severity (P0-P4)

3. **Rollback Execution / ดำเนินการ Rollback**
   - Auto: ถ้า Health Check Fail ใน Canary
   - Manual: ถ้าเป็น Logic Bug
   - Revert ไปยัง Last Known Good Version

4. **DB Migration Rollback / Rollback Database**
   - รัน Down Migration (ถ้ามี)
   - ตรวจสอบ Data Integrity
   - ถ้า Migration ไม่สามารถ Rollback ► Fix Forward

5. **Verify / ตรวจสอบ**
   - รัน Health Check
   - ตรวจสอบ Error Rate กลับปกติ
   - รัน Smoke Tests

6. **Post-mortem / สรุปเหตุการณ์**
   - เขียน Incident Report
   - Root Cause Analysis (RCA)
   - Action Items เพื่อป้องกัน

---

### 6. Infrastructure as Code (IaC) Flow / Flow Infrastructure as Code

```
┌─────────────────┐
│  Write IaC      │
│  (Terraform/    │
│   Pulumi)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Plan &         │
│  Preview Change │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review &       │
│  Approve        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply Changes  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Rollback & Investigate
   ▼
┌─────────────────┐
│  Update State   │
│  File           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Drift          │
│  Detection      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Write IaC / เขียน Infrastructure Code**
   - เขียน Terraform/Pulumi Configuration
   - ใช้ Modules สำหรับ Reusable Components
   - เก็บใน Git Repository

2. **Plan / วางแผน**
   - รัน terraform plan
   - แสดง Resources ที่จะสร้าง/แก้ไข/ลบ
   - ตรวจสอบ Cost Estimation

3. **Review & Approve / ตรวจสอบและอนุมัติ**
   - Code Review สำหรับ IaC Changes
   - ตรวจสอบ Security Best Practices
   - Approve โดย Infrastructure Team

4. **Apply / Apply Changes**
   - รัน terraform apply
   - ดำเนินการสร้าง/แก้ไข Resources
   - บันทึก State File

5. **Verify / ตรวจสอบ**
   - ตรวจสอบ Resources ถูกสร้างถูกต้อง
   - รัน Integration Tests
   - ตรวจสอบ Network Connectivity

6. **Drift Detection / ตรวจจับการเปลี่ยนแปลง**
   - Scan เปรียบเทียบ State กับ Actual
   - Alert ถ้ามี Manual Changes
   - Auto-remediate หรือ Update IaC

---

### 7. Monitoring Flow / Flow การ Monitor

```
┌─────────────────┐
│  Collect        │
│  Metrics & Logs │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Dashboard      │
│  Visualization  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Alert Rules    │
│  Evaluation     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Normal│  │Alert     │
│      │  │Triggered │
└──────┘  └──┬───────┘
             │
             ▼
┌─────────────────┐
│  Notify On-call │
│  (PagerDuty/    │
│   Slack)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Incident       │
│  Response       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Collect Metrics / เก็บ Metrics**
   - Application Metrics (Response Time, Error Rate)
   - Infrastructure Metrics (CPU, Memory, Disk)
   - Business Metrics (Orders/min, Active Users)

2. **Dashboard / แดชบอร์ด**
   - Grafana Dashboards สำหรับแต่ละ Service
   - SLI/SLO Tracking
   - Real-time Monitoring

3. **Alert Rules / กฎการแจ้งเตือน**
   - Error Rate > 1% ► Warning
   - Error Rate > 5% ► Critical
   - Latency P99 > 2s ► Warning

4. **Notification / แจ้งเตือน**
   - Slack Channel สำหรับ Warning
   - PagerDuty สำหรับ Critical
   - Escalation Policy ถ้าไม่มี Response

5. **Incident Response / ตอบสนองเหตุการณ์**
   - Acknowledge Alert
   - ตรวจสอบและแก้ไข
   - Resolve + Post-mortem

---

### 8. Release Management Flow / Flow การจัดการ Release

```
┌─────────────────┐
│  Feature Freeze │
│  & Branch Cut   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Release        │
│  Candidate Build│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  QA Sign-off    │
│  on Staging     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Release Notes  │
│  & Changelog    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Production     │
│  Deploy         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Post-Release   │
│  Monitoring     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Tag & Archive  │
│  Release        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Feature Freeze / หยุดรับ Feature ใหม่**
   - ตัด Release Branch
   - เฉพาะ Bug Fix เท่านั้น
   - สร้าง Release Candidate

2. **RC Build / สร้าง Release Candidate**
   - Build จาก Release Branch
   - Tag เป็น v1.2.0-rc.1
   - Deploy ไปยัง Staging

3. **QA Sign-off / QA รับรอง**
   - QA ทดสอบบน Staging
   - Regression Testing
   - Sign-off เมื่อผ่านทุก Test Case

4. **Release Notes / บันทึกการเปลี่ยนแปลง**
   - สรุป Features ใหม่
   - สรุป Bug Fixes
   - สรุป Breaking Changes

5. **Production Deploy / Deploy Production**
   - Deploy ตาม Deploy Flow
   - ใช้ Canary Strategy
   - Monitor อย่างใกล้ชิด

6. **Post-Release / หลัง Release**
   - Monitor Error Rate, Latency
   - ตรวจสอบ Feedback จาก Users
   - Tag Final Release (v1.2.0)
   - Archive Release Artifacts

---

## 📝 Notes / หมายเหตุ

### Error Handling / การจัดการข้อผิดพลาด

- ทุก Pipeline Stage ต้องมี Timeout
- Retry Logic สำหรับ Flaky Tests (max 2 retries)
- Auto-rollback สำหรับ Failed Deployments
- Dead Letter Queue สำหรับ Failed Jobs

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- Parallel Test Execution
- Docker Layer Caching
- Dependency Caching
- Incremental Builds

### Security Considerations / ข้อควรพิจารณาด้านความปลอดภัย

- Secret Management (Vault, AWS Secrets Manager)
- RBAC สำหรับ CI/CD Pipeline
- Image Signing (Cosign)
- Supply Chain Security (SLSA, SBOM)
- Least Privilege สำหรับ Service Accounts

### Integration Points / จุดเชื่อมต่อ

- Source Control: GitHub, GitLab, Bitbucket
- CI/CD: GitHub Actions, GitLab CI, Jenkins, ArgoCD
- Registry: ECR, GCR, Docker Hub
- IaC: Terraform, Pulumi, AWS CDK
- Monitoring: Prometheus, Grafana, Datadog

---

**Last Updated:** February 24, 2026
