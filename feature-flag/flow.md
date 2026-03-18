# Feature Flag / A-B Testing System Flow / Flow ระบบ Feature Flag และ A/B Testing

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ Feature Flag และ A/B Testing ครอบคลุมกระบวนการสำคัญตั้งแต่การสร้าง Flag, กำหนดกลุ่มเป้าหมาย, Percentage Rollout, การทดลอง A/B, วัดผล Metrics และ Kill Switch

---

## 🔄 Core Flows / Flow หลัก

### 1. Create Flag Flow / Flow การสร้าง Feature Flag

```
┌─────────────────┐
│  Define Flag    │
│  Name & Key     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Flag    │
│  Type           │
└────────┬────────┘
         │
    ┌────┴─────────┬────────────┐
    │              │            │
    ▼              ▼            ▼
┌──────┐   ┌──────────┐  ┌──────────┐
│Boolean│  │Multi-    │  │JSON     │
│(on/off)│ │variate   │  │Config   │
└──┬───┘   └──┬───────┘  └──┬───────┘
   │          │             │
   └────┬─────┴─────────────┘
        │
        ▼
┌─────────────────┐
│  Set Default    │
│  Value          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add Tags &     │
│  Description    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create in      │
│  Environment    │
│  (Dev/Staging/  │
│   Prod)         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Define Flag / กำหนด Flag**
   - ตั้งชื่อ Flag (เช่น "new-checkout-flow")
   - สร้าง Flag Key (unique identifier)
   - เขียนรายละเอียด/จุดประสงค์

2. **Select Type / เลือกประเภท**
   - Boolean: เปิด/ปิด Feature
   - Multivariate: หลายค่า (VariantA, VariantB, Control)
   - JSON Config: Configuration ที่ซับซ้อน

3. **Set Default / ตั้งค่า Default**
   - กำหนดค่าเริ่มต้น (ปกติ = false/off)
   - ค่าสำหรับกรณี SDK ไม่เชื่อมต่อ (Fallback)

4. **Tags & Description / เพิ่ม Tags**
   - กำหนด Tags (team, project, sprint)
   - ระบุ Owner
   - กำหนด Expected Lifetime

5. **Create per Environment / สร้างตาม Environment**
   - Development: เปิดสำหรับทีม Dev
   - Staging: เปิดสำหรับ QA
   - Production: เริ่มจากปิด (ค่อยๆ เปิด)

---

### 2. Target Audience Flow / Flow กำหนดกลุ่มเป้าหมาย

```
┌─────────────────┐
│  Select Flag    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define         │
│  Targeting Rules│
└────────┬────────┘
         │
    ┌────┴─────────┬────────────┐
    │              │            │
    ▼              ▼            ▼
┌──────┐   ┌──────────┐  ┌──────────┐
│User  │   │Segment   │  │Custom    │
│List  │   │Based     │  │Attribute │
└──┬───┘   └──┬───────┘  └──┬───────┘
   │          │             │
   └────┬─────┴─────────────┘
        │
        ▼
┌─────────────────┐
│  Priority &     │
│  Rule Order     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Test Targeting │
│  (Preview)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply &        │
│  Monitor        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Select Flag / เลือก Flag**
   - เลือก Flag ที่ต้องการตั้ง Target
   - เลือก Environment

2. **Define Rules / กำหนดกฎ**
   - User List: ระบุ User ID ที่ต้องการ
   - Segment: กลุ่มผู้ใช้ (Beta Testers, Premium Users)
   - Custom Attribute: country = "TH", plan = "pro"

3. **Rule Types / ประเภทกฎ**
   - email ends_with "@company.com" ► true
   - user.plan in ["pro", "enterprise"] ► true
   - user.created_at before "2025-01-01" ► true

4. **Priority / ลำดับความสำคัญ**
   - กฎแรกที่ Match จะถูกใช้
   - จัดลำดับ Rules ตามความสำคัญ
   - Fallthrough: ค่า Default ถ้าไม่ Match กฎใด

5. **Test / ทดสอบ**
   - Preview ผลลัพธ์กับ User ตัวอย่าง
   - ตรวจสอบว่ากฎทำงานถูกต้อง

6. **Apply / ใช้งาน**
   - Apply Rules ทันที (Real-time)
   - Monitor Flag Evaluation Count
   - Track User Distribution

---

### 3. Percentage Rollout Flow / Flow การเปิด Feature ทีละเปอร์เซ็นต์

```
┌─────────────────┐
│  Set Initial    │
│  Rollout (5%)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Monitor        │
│  Error Rate     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│OK    │  │Issue │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Rollback to 0%
   ▼
┌─────────────────┐
│  Increase to    │
│  25%            │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Monitor &      │
│  Validate       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Increase to    │
│  50% ► 100%     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Full Rollout   │
│  Complete       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Initial Rollout / เริ่ม Rollout**
   - เปิด 5% ของ Users
   - ใช้ Consistent Hashing (User เดิมได้ค่าเดิม)
   - Monitor อย่างใกล้ชิด

2. **Monitor / ตรวจสอบ**
   - Error Rate ไม่เพิ่ม
   - Latency ไม่เพิ่ม
   - User Feedback
   - Business Metrics ไม่ลด

3. **Gradual Increase / เพิ่มทีละน้อย**
   - 5% ► 25% ► 50% ► 75% ► 100%
   - แต่ละขั้นรออย่างน้อย 1-24 ชม.
   - ตรวจสอบ Metrics ทุกขั้น

4. **Rollback / ถอยกลับ**
   - ถ้าพบปัญหา ลด Percentage เป็น 0%
   - ผลทันที (Real-time Update)
   - สืบสวน Root Cause

5. **Full Rollout / เปิดเต็ม**
   - เปิด 100%
   - วางแผน Clean up Flag จากโค้ด
   - Archive Flag

---

### 4. A/B Experiment Flow / Flow การทดลอง A/B

```
┌─────────────────┐
│  Create         │
│  Experiment     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define         │
│  Hypothesis     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Setup Variants │
│  & Traffic Split│
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Control│ │Variant│
│(50%) │  │(50%) │
└──┬───┘  └──┬───┘
   │         │
   └────┬────┘
        │
        ▼
┌─────────────────┐
│  Run Experiment │
│  (Min Duration) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Analyze        │
│  Results        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Decision:      │
│  Ship / Revert  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Experiment / สร้างการทดลอง**
   - ตั้งชื่อ Experiment
   - กำหนด Primary Metric (เช่น Conversion Rate)
   - กำหนด Secondary Metrics

2. **Hypothesis / ตั้งสมมติฐาน**
   - "Variant ใหม่จะเพิ่ม Conversion Rate 10%"
   - กำหนด Minimum Detectable Effect (MDE)
   - คำนวณ Sample Size ที่ต้องการ

3. **Setup Variants / ตั้งค่า Variants**
   - Control: พฤติกรรมปัจจุบัน
   - Variant A/B/C: พฤติกรรมใหม่
   - Traffic Split: 50/50 หรือ 33/33/33

4. **Run / รันการทดลอง**
   - กำหนด Minimum Duration (7-14 วัน)
   - ไม่เปลี่ยน Traffic Split ระหว่างรัน
   - Monitor ว่าไม่มี SRM (Sample Ratio Mismatch)

5. **Analyze / วิเคราะห์**
   - คำนวณ Statistical Significance (p-value < 0.05)
   - คำนวณ Confidence Interval
   - ตรวจสอบ Guardrail Metrics (ไม่ลด)

6. **Decision / ตัดสินใจ**
   - Significant + Positive: Ship (เปิด 100%)
   - Not Significant: อาจรันต่อหรือยกเลิก
   - Significant + Negative: Revert

---

### 5. Metrics & Analytics Flow / Flow วัดผลและวิเคราะห์

```
┌─────────────────┐
│  Track Flag     │
│  Evaluations    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Collect User   │
│  Events         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Join Flag      │
│  Data + Events  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Statistical    │
│  Analysis       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Dashboard &    │
│  Reports        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Insights &     │
│  Recommendations│
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Track Evaluations / ติดตาม Flag Evaluations**
   - บันทึกทุกครั้งที่ Flag ถูกเรียก
   - บันทึก User ID, Variant, Timestamp

2. **Collect Events / เก็บ Events**
   - Conversion Events (Purchase, Sign-up)
   - Engagement Events (Click, View, Scroll)
   - Revenue Events

3. **Join Data / รวมข้อมูล**
   - เชื่อม Flag Evaluation กับ User Events
   - คำนวณ Metric ต่อ Variant
   - Segmentation Analysis

4. **Analysis / วิเคราะห์**
   - Z-test / T-test สำหรับ Significance
   - Bayesian Analysis (ถ้าต้องการ)
   - Bonferroni Correction สำหรับ Multiple Metrics

5. **Dashboard / แดชบอร์ด**
   - Experiment Results Overview
   - Metric Trends per Variant
   - Cumulative Lift Chart

6. **Insights / ข้อเสนอแนะ**
   - แนะนำ Ship/Revert
   - ระบุ Segment ที่ได้ผลดี/ไม่ดี
   - สรุป Learnings

---

### 6. Kill Switch Flow / Flow ปิด Feature ฉุกเฉิน

```
┌─────────────────┐
│  Issue Detected │
│  in Production  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Identify       │
│  Related Flag   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Toggle Flag    │
│  OFF (Kill)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Propagate to   │
│  All SDKs       │
│  (< 30 sec)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify Issue   │
│  Resolved       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Post-mortem    │
│  & Fix          │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Issue Detected / ตรวจพบปัญหา**
   - Error Rate Spike
   - Customer Complaints
   - Monitoring Alert

2. **Identify Flag / ระบุ Flag ที่เกี่ยวข้อง**
   - ตรวจสอบ Recent Flag Changes
   - เทียบ Timeline กับ Issue
   - ระบุ Flag ที่น่าสงสัย

3. **Kill Switch / ปิด Flag ทันที**
   - Toggle Flag เป็น OFF
   - ไม่ต้องรอ Code Deploy
   - ทำได้ภายในวินาที

4. **Propagate / กระจายการเปลี่ยนแปลง**
   - SDK Polling (ทุก 30 วินาที)
   - Server-Sent Events (Real-time)
   - CDN Invalidation (Edge)

5. **Verify / ตรวจสอบ**
   - ตรวจสอบ Error Rate กลับปกติ
   - ตรวจสอบ Metrics กลับปกติ
   - ยืนยันกับทีมที่ได้รับผลกระทบ

6. **Post-mortem / สรุปเหตุการณ์**
   - วิเคราะห์ Root Cause
   - แก้ Bug
   - วางแผน Rollout ใหม่ (ถ้ายังต้องการ Feature)

---

## 📝 Notes / หมายเหตุ

### Error Handling / การจัดการข้อผิดพลาด

- SDK ต้องมี Fallback Value เมื่อเชื่อมต่อ Server ไม่ได้
- Cache Flag Values ใน Local Storage
- Graceful Degradation: ใช้ Default เมื่อ Service Down
- Flag Evaluation ต้องไม่กระทบ Application Performance (< 1ms)

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- SDK Cache Flag Values (In-memory)
- Lazy Loading สำหรับ Flags ที่ไม่ใช้
- Batch Evaluation สำหรับ Server-side
- CDN Edge สำหรับ Flag Config Distribution

### Security Considerations / ข้อควรพิจารณาด้านความปลอดภัย

- RBAC: ใครสามารถสร้าง/แก้ไข/ลบ Flag ได้
- Audit Log ทุกการเปลี่ยนแปลง Flag
- เข้ารหัส Sensitive Flag Values
- Approval Workflow สำหรับ Production Changes

### Integration Points / จุดเชื่อมต่อ

- Feature Flag: LaunchDarkly, Unleash, Flagsmith, GrowthBook
- Analytics: Amplitude, Mixpanel, Google Analytics
- CI/CD: เปิด Flag หลัง Deploy
- Monitoring: Alert เมื่อ Flag Impact Error Rate

---

**Last Updated:** February 24, 2026
