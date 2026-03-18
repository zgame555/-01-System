# No-Code/Low-Code Platform Flow / Flow แพลตฟอร์ม No-Code/Low-Code

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของแพลตฟอร์ม No-Code/Low-Code ครอบคลุมกระบวนการสำคัญต่างๆ ตั้งแต่การสร้างแอป, Form Builder, การออกแบบ Workflow, การจัดการ Database, UI Designer, การ Deploy, การจัดการผู้ใช้ และการเชื่อมต่อกับระบบภายนอก

---

## 🔄 Core Flows / Flow หลัก

### 1. App Creation Flow / Flow การสร้างแอปพลิเคชัน

```
┌─────────────────┐
│  Create New      │
│  Project         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Choose Starter  │
│  (Blank/Template/│
│   Import)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define App      │
│  Settings        │
│  (Name/Icon/     │
│   Theme)         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Configure       │
│  Data Sources    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Design Pages    │
│  & Navigation    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add Business    │
│  Logic           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Preview &       │
│  Test            │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Publish App     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create New Project / สร้างโปรเจคใหม่**
   - ตั้งชื่อโปรเจค
   - เลือก Workspace / Team
   - กำหนด Environment (Dev/Staging/Prod)

2. **Choose Starter / เลือกจุดเริ่มต้น**
   - Blank: สร้างจากศูนย์
   - Template: เลือกจาก Template gallery (CRM, Project Mgmt, HR)
   - Import: นำเข้าจาก Spreadsheet หรือ API

3. **Define App Settings / ตั้งค่าแอป**
   - ตั้งชื่อ, Description
   - เลือก Icon และ Color theme
   - ตั้งค่า Branding (Logo, Favicon)

4. **Configure Data Sources / ตั้งค่า Data Sources**
   - เชื่อมต่อ Database (Internal/External)
   - เชื่อมต่อ API
   - Import จาก CSV/Excel

5. **Design Pages / ออกแบบหน้า**
   - สร้าง Pages และ Navigation menu
   - Drag & Drop components
   - กำหนด Responsive layout

6. **Add Business Logic / เพิ่ม Logic**
   - สร้าง Automation rules
   - กำหนด Validation
   - เพิ่ม Calculated fields

7. **Preview & Test / ทดสอบ**
   - Preview ในหลาย Device sizes
   - ทดสอบ Data flow
   - ทดสอบ Automation

8. **Publish App / เผยแพร่**
   - Deploy ไปยัง Production
   - สร้าง App URL
   - แจ้งผู้ใช้งาน

---

### 2. Form Builder Flow / Flow การสร้างฟอร์ม

```
┌─────────────────┐
│  Create New      │
│  Form            │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Drag & Drop     │
│  Form Fields     │
│  (Text/Select/   │
│   File/Date)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Configure       │
│  Validation      │
│  Rules           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set             │
│  Conditional     │
│  Logic           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Design Layout   │
│  & Styling       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Configure       │
│  Submission      │
│  Action          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Preview &       │
│  Embed           │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create New Form / สร้างฟอร์มใหม่**
   - ตั้งชื่อฟอร์ม
   - เลือก Form type (Single page / Multi-step / Wizard)
   - เลือก Template (ถ้ามี)

2. **Drag & Drop Fields / ลาก Field วาง**
   - Text Input, TextArea, Number
   - Dropdown, Radio, Checkbox, Toggle
   - Date picker, Time picker
   - File upload, Image upload
   - Signature field, Rating

3. **Configure Validation / ตั้งค่า Validation**
   - Required / Optional
   - Min/Max length
   - Pattern (Email, Phone, URL)
   - Custom validation formula

4. **Set Conditional Logic / ตั้ง Logic เงื่อนไข**
   - Show/Hide fields based on other field values
   - Enable/Disable fields
   - Skip sections
   - Auto-calculate values

5. **Design Layout / ออกแบบ Layout**
   - จัดเรียง Columns / Sections
   - ตั้งค่า Theme / Colors
   - เพิ่ม Logo, Header, Footer
   - กำหนด Success/Error messages

6. **Configure Submission / ตั้งค่าการส่ง**
   - บันทึกลง Database
   - ส่ง Email notification
   - Trigger Workflow
   - Redirect URL

7. **Preview & Embed / ดูตัวอย่างและฝัง**
   - Preview ทุก Device
   - สร้าง Embed code (iframe)
   - สร้าง Shareable link
   - QR Code สำหรับ Mobile

---

### 3. Workflow Design Flow / Flow การออกแบบ Workflow

```
┌─────────────────┐
│  Define          │
│  Trigger         │
│  (Event/Schedule/│
│   Manual)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add Action      │
│  Steps           │
│  (Visual Builder)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Conditions  │
│  & Branching     │
│  (If/Else)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Configure       │
│  Approvals       │
│  & Assignments   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add             │
│  Notifications   │
│  & Actions       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Test            │
│  Workflow        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Debug & Fix
   │
   ▼
┌─────────────────┐
│  Activate        │
│  Workflow        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Define Trigger / กำหนด Trigger**
   - Event-based: เมื่อ Record ถูกสร้าง/แก้ไข/ลบ
   - Schedule-based: ทุกวัน/สัปดาห์/เดือน
   - Manual: เรียกใช้ด้วยปุ่ม
   - Webhook: เรียกจากระบบภายนอก

2. **Add Action Steps / เพิ่มขั้นตอน**
   - Create/Update/Delete Record
   - Send Email / SMS
   - Call API (HTTP Request)
   - Wait / Delay
   - Set Variable

3. **Set Conditions / ตั้งเงื่อนไข**
   - If/Else branching
   - Switch/Case
   - Loop (For each record)
   - Filter conditions

4. **Configure Approvals / ตั้งค่าการอนุมัติ**
   - กำหนด Approver (Fixed / Dynamic)
   - Sequential / Parallel approval
   - กำหนด SLA (Timeout)
   - Escalation rules

5. **Add Notifications / เพิ่มการแจ้งเตือน**
   - Email notifications
   - In-app notifications
   - Slack / Teams messages
   - SMS alerts

6. **Test Workflow / ทดสอบ**
   - ทดสอบด้วย Test data
   - ตรวจสอบทุก Branch
   - ตรวจสอบ Error handling

7. **Activate / เปิดใช้งาน**
   - Enable workflow
   - Monitor execution logs
   - Set error notifications

---

### 4. Database Management Flow / Flow การจัดการ Database

```
┌─────────────────┐
│  Create Table    │
│  (Visual)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define Fields   │
│  & Types         │
│  (Text/Number/   │
│   Date/Relation) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set             │
│  Relationships   │
│  (1:N / M:N)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Configure       │
│  Views           │
│  (Grid/Kanban/   │
│   Calendar/Form) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Permissions │
│  (Field-level)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Import / Sync   │
│  Data            │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Table / สร้างตาราง**
   - ตั้งชื่อ Table
   - เลือกจาก Template หรือสร้างใหม่
   - สร้างจาก CSV/Excel import

2. **Define Fields / กำหนด Fields**
   - Text (Single line / Long text / Rich text)
   - Number (Integer / Decimal / Currency / Percentage)
   - Date, DateTime, Duration
   - Single Select, Multi Select
   - Checkbox, Rating, URL, Email
   - Attachment, User, Formula, Rollup, Lookup

3. **Set Relationships / กำหนดความสัมพันธ์**
   - Link to another table (1:N)
   - Many-to-Many relationship
   - Lookup fields (ดึงข้อมูลจากตารางที่เชื่อม)
   - Rollup fields (คำนวณจากตารางที่เชื่อม)

4. **Configure Views / ตั้งค่ามุมมอง**
   - Grid view: ตาราง spreadsheet
   - Kanban view: Board แบบ Trello
   - Calendar view: ปฏิทิน
   - Gallery view: การ์ด
   - Form view: ฟอร์มกรอกข้อมูล

5. **Set Permissions / กำหนดสิทธิ์**
   - Table-level: View / Edit / Create / Delete
   - Field-level: Read / Write / Hidden
   - Row-level: ตาม Creator / Team / Condition

6. **Import / Sync Data / นำเข้าข้อมูล**
   - Import จาก CSV/Excel
   - Sync กับ Google Sheets
   - Sync กับ External database
   - API access สำหรับ CRUD

---

### 5. UI Designer Flow / Flow การออกแบบ UI

```
┌─────────────────┐
│  Select Page     │
│  Template        │
│  (Dashboard/List/│
│   Detail/Form)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Drag & Drop     │
│  Components      │
│  (Table/Chart/   │
│   Card/Button)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Bind Data       │
│  to Components   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Configure       │
│  Actions &       │
│  Events          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Style &         │
│  Theme           │
│  Customization   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Responsive      │
│  Design          │
│  (Desktop/       │
│   Tablet/Mobile) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Preview &       │
│  Iterate         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Select Page Template / เลือก Template หน้า**
   - Dashboard: KPI cards + Charts
   - List page: Data table + Filters
   - Detail page: Form + Related data
   - Landing page: Hero + Features

2. **Drag & Drop Components / ลากวาง Components**
   - Data: Table, List, Detail, Form
   - Visualization: Chart, Metric, Progress
   - Layout: Container, Tabs, Accordion, Modal
   - Navigation: Menu, Breadcrumb, Pagination
   - Input: Button, Text input, Dropdown

3. **Bind Data / เชื่อมข้อมูล**
   - เชื่อม Table component กับ Data source
   - Map fields กับ Columns
   - กำหนด Filters, Sorting
   - ใส่ Dynamic values

4. **Configure Actions / ตั้งค่า Actions**
   - On Click: Navigate, Open modal, Run workflow
   - On Submit: Save data, Call API
   - On Change: Update related components
   - On Load: Fetch data, Set defaults

5. **Style & Theme / ตกแต่ง**
   - กำหนด Colors, Fonts
   - ใช้ CSS custom styling
   - ปรับแต่ง Spacing, Borders, Shadows
   - Dark mode support

6. **Responsive Design / ออกแบบ Responsive**
   - ปรับ Layout สำหรับ Desktop
   - ปรับ Layout สำหรับ Tablet
   - ปรับ Layout สำหรับ Mobile
   - Hide/Show components ตาม Breakpoint

7. **Preview & Iterate / ดูตัวอย่างและปรับปรุง**
   - Preview ในแต่ละ Device
   - ทดสอบ Interactions
   - ปรับแก้จน Satisfied

---

### 6. Deployment Flow / Flow การ Deploy

```
┌─────────────────┐
│  Version Check   │
│  & Save          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Environment     │
│  Selection       │
│  (Dev/Staging/   │
│   Production)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Pre-deploy      │
│  Validation      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Fix Issues
   │
   ▼
┌─────────────────┐
│  Deploy to       │
│  Target          │
│  Environment     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Health Check    │
│  & Smoke Test    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Configure       │
│  Custom Domain   │
│  & SSL           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Monitor &       │
│  Rollback        │
│  (if needed)     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Version Check / ตรวจสอบ Version**
   - บันทึก Version ปัจจุบัน
   - สร้าง Snapshot ก่อน Deploy
   - ตรวจสอบ Unsaved changes

2. **Environment Selection / เลือก Environment**
   - Development: สำหรับทดสอบ
   - Staging: สำหรับ UAT
   - Production: สำหรับใช้งานจริง

3. **Pre-deploy Validation / ตรวจสอบก่อน Deploy**
   - ตรวจสอบ Data source connections
   - ตรวจสอบ Broken references
   - ตรวจสอบ Permission settings
   - ตรวจสอบ API endpoints

4. **Deploy / ดำเนินการ Deploy**
   - Deploy application
   - Migrate database schema (ถ้ามีเปลี่ยนแปลง)
   - Update static assets

5. **Health Check / ตรวจสอบสุขภาพ**
   - ตรวจสอบ App accessible
   - ตรวจสอบ Data loading
   - ทดสอบ Critical flows

6. **Custom Domain / ตั้งค่า Domain**
   - กำหนด Custom domain
   - ตั้งค่า SSL certificate
   - กำหนด DNS records

7. **Monitor & Rollback / ตรวจสอบและ Rollback**
   - ตรวจสอบ Error logs
   - ตรวจสอบ Performance
   - Rollback ไปยัง Version ก่อนหน้า (ถ้ามีปัญหา)

---

### 7. User Management Flow / Flow การจัดการผู้ใช้

```
┌─────────────────┐
│  Define Roles    │
│  & Permissions   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Invite Users    │
│  (Email/Link)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  User            │
│  Registration    │
│  / SSO Login     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign Role     │
│  & Group         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Configure       │
│  Data Access     │
│  (Row-level)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Audit &         │
│  Activity Log    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Define Roles / กำหนด Roles**
   - Admin: เข้าถึงทุกอย่าง
   - Editor: แก้ไข Data & UI
   - User: ใช้งาน App
   - Viewer: ดูข้อมูลอย่างเดียว
   - Custom roles ตามต้องการ

2. **Invite Users / เชิญผู้ใช้**
   - ส่ง Email invitation
   - สร้าง Invite link
   - Bulk invite จาก CSV

3. **User Registration / ลงทะเบียน**
   - Email/Password registration
   - SSO (Google, Microsoft, SAML)
   - Magic link login

4. **Assign Role & Group / กำหนด Role**
   - มอบ Role ให้ผู้ใช้แต่ละคน
   - สร้าง Groups (Departments/Teams)
   - กำหนด Group permissions

5. **Configure Data Access / ตั้งค่าสิทธิ์ข้อมูล**
   - Row-level security (เห็นเฉพาะ Records ของตัวเอง)
   - Department-level access
   - กำหนด Field-level visibility

6. **Audit & Activity Log / บันทึกกิจกรรม**
   - บันทึก Login/Logout
   - บันทึก Data changes
   - บันทึก Permission changes
   - Export audit logs

---

### 8. Integration Flow / Flow การเชื่อมต่อระบบภายนอก

```
┌─────────────────┐
│  Browse          │
│  Integration     │
│  Marketplace     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select &        │
│  Configure       │
│  Connector       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Authenticate    │
│  (OAuth/         │
│   API Key)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Map Data        │
│  Fields          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Sync        │
│  Direction       │
│  (In/Out/Both)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Test            │
│  Integration     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Debug & Fix
   │
   ▼
┌─────────────────┐
│  Activate &      │
│  Monitor         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Browse Marketplace / เลือก Integration**
   - เลือกจาก Built-in connectors (Google, Slack, Stripe, Salesforce)
   - ค้นหา REST API connector
   - ค้นหา Webhook connector

2. **Configure Connector / ตั้งค่า Connector**
   - กรอก API endpoint / Base URL
   - ตั้งค่า Headers / Parameters
   - เลือก Data format (JSON / XML)

3. **Authenticate / ยืนยันตัวตน**
   - OAuth 2.0 flow
   - API Key
   - Basic Auth
   - Token-based

4. **Map Data Fields / จับคู่ Fields**
   - Map source fields → destination fields
   - Set data type conversions
   - กำหนด Default values

5. **Set Sync Direction / กำหนดทิศทาง**
   - Inbound: ดึงข้อมูลเข้า
   - Outbound: ส่งข้อมูลออก
   - Bidirectional: ซิงค์ทั้งสองทาง
   - กำหนด Sync frequency

6. **Test Integration / ทดสอบ**
   - ทดสอบ Connection
   - ทดสอบ Data sync
   - ตรวจสอบ Error handling

7. **Activate & Monitor / เปิดใช้งาน**
   - Enable integration
   - ตรวจสอบ Sync logs
   - แจ้งเตือนเมื่อ Sync ล้มเหลว

---

## 📝 Notes / หมายเหตุ

### Platform Capabilities / ความสามารถของแพลตฟอร์ม
- รองรับ Responsive design (Desktop/Tablet/Mobile)
- รองรับ Multi-language / Localization
- รองรับ White-labeling (Custom branding)
- Version control สำหรับ App changes

### Limitations / ข้อจำกัด
- Complex business logic อาจต้องใช้ Custom code
- Performance อาจช้ากว่า Native app สำหรับ Heavy workloads
- Vendor lock-in: ยากต่อการ Migrate ข้อมูลออก
- Limited customization สำหรับ Advanced UI

### Security / ความปลอดภัย
- HTTPS/TLS encryption
- SSO integration (SAML/OIDC)
- Data encryption at rest
- SOC 2 / GDPR compliance
- Regular security audits

### Best Practices / แนวทางปฏิบัติที่ดี
- เริ่มจาก Simple MVP ก่อน แล้วค่อยเพิ่มฟีเจอร์
- ใช้ Naming conventions ที่ชัดเจน
- ทำ Version control ทุกครั้งก่อน Deploy
- สร้าง User documentation / Training materials
- ใช้ Staging environment ทดสอบก่อน Production
