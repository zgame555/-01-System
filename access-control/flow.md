# Access Control System Flow / Flow ระบบควบคุมการเข้าออก

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบควบคุมการเข้าออก ครอบคลุมกระบวนการตั้งแต่การลงทะเบียน credential การตั้งค่าประตู/โซน การร้องขอเข้าถึง การยืนยันตัวตน การบันทึก log การเข้าออก การจัดการผู้มาเยือน และการแจ้งเตือน

---

## 🔄 Core Flows / Flow หลัก

### 1. Credential Registration Flow / Flow การลงทะเบียน Credential

```
┌─────────────────┐
│  Employee /     │
│  User Request   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Identity       │
│  Verification   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Verify│  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Request Additional Documents
   ▼
┌─────────────────┐
│  Credential     │
│  Type Selection │
│  (Card/Bio/PIN) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Biometric      │
│  Enrollment     │
│  (Face/FP/Iris) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Access Level   │
│  Assignment     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Card Issuance  │
│  & Activation   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Employee / User Request / คำขอจากพนักงาน/ผู้ใช้**
   - ผู้จัดการแผนกส่งคำขอออก credential ให้พนักงาน
   - ระบุข้อมูลพนักงาน (ชื่อ, แผนก, ตำแหน่ง)
   - ระบุวันเริ่มต้นและวันหมดอายุ

2. **Identity Verification / การยืนยันตัวตน**
   - ตรวจสอบตัวตนกับฐานข้อมูล HR
   - ตรวจสอบเอกสารประจำตัว (บัตรประชาชน, Passport)
   - ตรวจสอบ background check (ถ้าจำเป็น)

3. **Credential Type Selection / การเลือกประเภท Credential**
   - เลือกประเภท: Access Card (RFID/NFC), Biometric, PIN, Mobile
   - รองรับ Multi-factor (Card + Biometric, Card + PIN)
   - กำหนดประเภทตาม security level ของโซน

4. **Biometric Enrollment / การลงทะเบียน Biometric**
   - สแกนลายนิ้วมือ (ลงทะเบียนอย่างน้อย 2 นิ้ว)
   - ถ่ายภาพใบหน้าสำหรับ Face Recognition
   - สแกน Iris (สำหรับพื้นที่ high-security)

5. **Access Level Assignment / การกำหนดระดับการเข้าถึง**
   - กำหนด Access Group ตามแผนกและตำแหน่ง
   - ตั้งค่า Time Schedule (วัน/เวลาที่เข้าได้)
   - กำหนดโซนที่สามารถเข้าถึงได้

6. **Card Issuance & Activation / การออกบัตรและเปิดใช้งาน**
   - พิมพ์บัตรพร้อมรูปถ่ายและข้อมูล
   - เข้ารหัสข้อมูลลงในชิป RFID/NFC
   - เปิดใช้งานบัตรในระบบ

---

### 2. Door / Zone Setup Flow / Flow การตั้งค่าประตู/โซน

```
┌─────────────────┐
│  Zone Planning  │
│  & Design       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Controller     │
│  Installation   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Reader Config  │
│  (Entry/Exit)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Lock & Sensor  │
│  Wiring         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Access Rule    │
│  Configuration  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Normal│  │Emergency │
│Rules │  │Override  │
└──┬───┘  └──┬───────┘
   │         │
   └────┬────┘
        │
        ▼
┌─────────────────┐
│  Testing &      │
│  Commissioning  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Zone Planning & Design / การวางแผนและออกแบบโซน**
   - แบ่งพื้นที่เป็นโซน (Public, Restricted, High-Security)
   - กำหนด Security Level สำหรับแต่ละโซน (1-5)
   - วางแผน Anti-passback zones เพื่อป้องกันการใช้บัตรซ้ำ

2. **Controller Installation / การติดตั้ง Controller**
   - ติดตั้ง Access Controller ที่ตำแหน่งที่กำหนด
   - เชื่อมต่อ Controller กับเครือข่าย (TCP/IP หรือ RS-485)
   - กำหนด Controller ID และ address

3. **Reader Configuration / การตั้งค่า Reader**
   - ติดตั้ง Card Reader ทั้งฝั่งเข้าและออก
   - ตั้งค่าประเภท Reader (Card Only, Card+PIN, Biometric)
   - กำหนด LED/Buzzer feedback

4. **Lock & Sensor Wiring / การเดินสายกลอนและเซ็นเซอร์**
   - เชื่อมต่อ Electric Lock (Magnetic Lock, Strike Lock)
   - ติดตั้ง Door Sensor (เปิด/ปิด) และ REX (Request to Exit)
   - ตั้งค่า Door Held Open timeout

5. **Access Rule Configuration / การตั้งค่ากฎการเข้าถึง**
   - สร้าง Access Groups และ Time Schedules
   - กำหนด Normal Operating rules
   - ตั้งค่า Emergency Override (ปลดล็อคทุกประตูเมื่อเกิดเหตุ)

6. **Testing & Commissioning / การทดสอบและส่งมอบ**
   - ทดสอบทุก Reader, Lock, Sensor
   - ทดสอบ Anti-passback logic
   - ทดสอบ Emergency lockdown/unlock

---

### 3. Access Request Flow / Flow การร้องขอเข้าพื้นที่

```
┌─────────────────┐
│  User Presents  │
│  Credential     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Reader Reads   │
│  Credential     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Controller     │
│  Lookup         │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Found │  │Not   │
│      │  │Found │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Deny Access + Log
   ▼
┌─────────────────┐
│  Rule Engine    │
│  Evaluation     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Grant │  │Deny  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Deny + Alert (if repeated)
   ▼
┌─────────────────┐
│  Unlock Door    │
│  & Log Entry    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **User Presents Credential / ผู้ใช้แสดง Credential**
   - ผู้ใช้แตะบัตร / สแกนนิ้ว / ยืนหน้ากล้อง / กด PIN
   - รองรับ Multi-factor authentication (บัตร + นิ้ว)
   - รับ Mobile Credential ผ่าน BLE/NFC

2. **Reader Reads Credential / Reader อ่าน Credential**
   - อ่านข้อมูลจาก Card (Card Number, Facility Code)
   - จับภาพ biometric data
   - ส่งข้อมูลไป Controller ผ่าน Wiegand/OSDP

3. **Controller Lookup / Controller ค้นหาข้อมูล**
   - ค้นหา credential ในฐานข้อมูลภายใน Controller
   - หากไม่พบ query ไปยัง Central Server
   - ตรวจสอบว่า credential ยังไม่หมดอายุ/ถูกระงับ

4. **Rule Engine Evaluation / การประเมินกฎ**
   - ตรวจสอบ Access Group (ผู้ใช้มีสิทธิ์เข้าโซนนี้หรือไม่)
   - ตรวจสอบ Time Schedule (อยู่ในช่วงเวลาที่อนุญาตหรือไม่)
   - ตรวจสอบ Anti-passback (ผู้ใช้อยู่ในโซนก่อนหน้าถูกต้องหรือไม่)
   - ตรวจสอบ Occupancy Limit (จำนวนคนในโซนเต็มหรือไม่)

5. **Grant / Deny Decision / การตัดสินอนุญาต/ปฏิเสธ**
   - Grant: ปลดล็อคประตู + LED เขียว + Buzzer สั้น
   - Deny: LED แดง + Buzzer ยาว
   - หาก deny ซ้ำเกิน threshold จะแจ้งเตือน Security

6. **Log Entry / บันทึก Log**
   - บันทึกทุก transaction (Grant/Deny) พร้อม timestamp
   - บันทึก credential ID, door ID, result
   - ส่ง event ไปยัง central server แบบ real-time

---

### 4. Authentication Flow / Flow การยืนยันตัวตน

```
┌─────────────────┐
│  Credential     │
│  Received       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Format         │
│  Validation     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invld │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Reject + Log Tamper Attempt
   ▼
┌─────────────────┐
│  Factor 1:      │
│  Card / Mobile  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Factor 2:      │
│  Bio / PIN      │
│  (if required)  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Match │  │No    │
│      │  │Match │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Retry (max 3) ──► Lock Account
   ▼
┌─────────────────┐
│  Threat Level   │
│  Assessment     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Authentication │
│  Complete       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Credential Received / รับ Credential**
   - รับข้อมูล credential จาก Reader
   - ระบุประเภท credential (Card, Biometric, PIN, Mobile)
   - บันทึก timestamp ของการพยายามเข้า

2. **Format Validation / ตรวจสอบรูปแบบ**
   - ตรวจสอบรูปแบบ card number (bit format, parity check)
   - ตรวจสอบ cryptographic signature (สำหรับ smart card)
   - ตรวจจับ cloned card หรือ replay attack

3. **Factor 1: Card / Mobile / ปัจจัยที่ 1: บัตร/มือถือ**
   - ตรวจสอบ card number กับฐานข้อมูล
   - ตรวจสอบ certificate สำหรับ Mobile Credential
   - ยืนยัน Facility Code ตรงกับอาคาร

4. **Factor 2: Biometric / PIN / ปัจจัยที่ 2: Biometric/PIN**
   - สแกนลายนิ้วมือ/ใบหน้า เปรียบเทียบกับ template ที่ลงทะเบียน
   - ตรวจสอบ PIN code (hashed comparison)
   - กำหนด timeout สำหรับการกรอก factor ที่ 2

5. **Retry & Lockout / การลองใหม่และล็อค**
   - อนุญาตลองใหม่ได้สูงสุด 3 ครั้ง
   - หากเกิน threshold จะ lock credential ชั่วคราว (30 นาที)
   - แจ้งเตือน Security ทันทีเมื่อ credential ถูก lock

6. **Threat Level Assessment / การประเมินระดับภัยคุกคาม**
   - ตรวจสอบ credential กับ watchlist/blacklist
   - ประเมินพฤติกรรมผิดปกติ (เวลาผิดปกติ, สถานที่ผิดปกติ)
   - ปรับ threat level ตามสถานการณ์ปัจจุบันของอาคาร

---

### 5. Entry Log & Attendance Flow / Flow การบันทึก Log และเวลาเข้าออก

```
┌─────────────────┐
│  Access Event   │
│  Generated      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Real-time      │
│  Log Storage    │
└────────┬────────┘
         │
    ┌────┼────────┐
    │    │        │
    ▼    ▼        ▼
┌─────┐┌─────┐┌──────┐
│Local││Cloud││SIEM  │
│DB   ││Sync ││Feed  │
└──┬──┘└──┬──┘└──┬───┘
   │      │      │
   └──────┼──────┘
          │
          ▼
┌─────────────────┐
│  Attendance     │
│  Calculation    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Occupancy      │
│  Tracking       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Report         │
│  Generation     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Access Event Generated / เหตุการณ์การเข้าถึง**
   - บันทึกทุกครั้งที่มีการแตะบัตร/สแกน (ทั้ง Grant และ Deny)
   - เก็บข้อมูล: User ID, Door ID, Timestamp, Result, Photo (ถ้ามี)
   - สร้าง Event ID เฉพาะสำหรับแต่ละ transaction

2. **Real-time Log Storage / การจัดเก็บ Log แบบ Real-time**
   - บันทึกลง Local Database ของ Controller ก่อน (offline capable)
   - Sync ไปยัง Cloud/Central Server แบบ real-time
   - ส่ง security events ไปยัง SIEM สำหรับ correlation

3. **Multi-destination Storage / การจัดเก็บหลายที่**
   - Local DB: สำหรับ offline operation และ fast query
   - Cloud: สำหรับ centralized management และ backup
   - SIEM: สำหรับ security monitoring และ threat detection

4. **Attendance Calculation / การคำนวณเวลาเข้าออก**
   - จับคู่ entry-exit events สำหรับคำนวณชั่วโมงทำงาน
   - ตรวจจับ missing punch (เข้าแต่ไม่ออก หรือกลับกัน)
   - ส่งข้อมูลเข้าระบบ HR/Payroll

5. **Occupancy Tracking / การติดตามจำนวนคน**
   - นับจำนวนคนในแต่ละโซนแบบ real-time
   - แจ้งเตือนเมื่อจำนวนเกิน capacity
   - แสดง heatmap การใช้พื้นที่

6. **Report Generation / การสร้างรายงาน**
   - สร้างรายงานเวลาเข้าออกรายวัน/รายเดือน
   - สร้างรายงาน access audit สำหรับ compliance
   - Export ในรูปแบบ PDF, Excel, CSV

---

### 6. Visitor Management Flow / Flow การจัดการผู้มาเยือน

```
┌─────────────────┐
│  Visitor        │
│  Pre-register   │
│  (or Walk-in)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Host           │
│  Notification   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Apprvd│  │Deny  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Notify Visitor (Denied)
   ▼
┌─────────────────┐
│  Check-in &     │
│  ID Scan        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Temp Badge     │
│  Issuance       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Escort /       │
│  Self-Navigate  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check-out &    │
│  Badge Return   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Visitor Pre-register / การลงทะเบียนล่วงหน้า**
   - Host ลงทะเบียนผู้มาเยือนผ่านระบบ (ชื่อ, บริษัท, วัตถุประสงค์)
   - ระบุวันเวลาที่จะมาเยือนและระยะเวลา
   - รองรับ Walk-in visitor ที่ไม่ได้ลงทะเบียนล่วงหน้า

2. **Host Notification / แจ้งเตือน Host**
   - ส่ง notification ไปยัง Host เมื่อผู้มาเยือนมาถึง
   - Host อนุมัติหรือปฏิเสธผ่าน App/Email
   - ตั้ง timeout สำหรับการรออนุมัติ

3. **Check-in & ID Scan / เช็คอินและสแกนบัตร**
   - สแกนบัตรประชาชน/Passport ด้วย OCR
   - ถ่ายรูปผู้มาเยือน
   - ตรวจสอบกับ watchlist/blacklist
   - ลงนาม NDA/Visitor Agreement (ถ้าจำเป็น)

4. **Temporary Badge Issuance / ออกบัตรชั่วคราว**
   - ออกบัตรผู้มาเยือนพร้อมสิทธิ์เข้าพื้นที่ที่กำหนด
   - ตั้ง expiration time ตามระยะเวลาเยือน
   - กำหนดโซนที่เข้าถึงได้ (จำกัดเฉพาะพื้นที่ที่เกี่ยวข้อง)

5. **Escort / Self-Navigate / การนำทาง**
   - มอบหมาย escort สำหรับ high-security zones
   - แสดง wayfinding บน visitor app สำหรับ self-navigate
   - ติดตามตำแหน่งผู้มาเยือนแบบ real-time

6. **Check-out & Badge Return / เช็คเอาท์และคืนบัตร**
   - ผู้มาเยือนคืนบัตรที่ lobby
   - ระบบ deactivate badge ทันที
   - แจ้ง Host ว่าผู้มาเยือนออกแล้ว
   - หากไม่ check-out ภายในเวลาที่กำหนด จะแจ้งเตือน Security

---

### 7. Alert & Emergency Flow / Flow การแจ้งเตือนและเหตุฉุกเฉิน

```
┌─────────────────┐
│  Security Event │
│  Detected       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Event          │
│  Classification │
└────────┬────────┘
         │
    ┌────┼────────┐
    │    │        │
    ▼    ▼        ▼
┌─────┐┌─────┐┌──────┐
│Info ││Warn ││Critic│
│     ││     ││al    │
└──┬──┘└──┬──┘└──┬───┘
   │      │      │
   │      │      └──► Emergency Protocol
   │      │
   └──────┼──────┐
          │      │
          ▼      ▼
   ┌──────────┐┌─────────┐
   │Notify    ││Lockdown │
   │Security  ││/ Unlock │
   │Team      ││All Doors│
   └────┬─────┘└────┬────┘
        │           │
        └─────┬─────┘
              │
              ▼
   ┌─────────────────┐
   │  Incident       │
   │  Report &       │
   │  Review         │
   └─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Security Event Detected / ตรวจพบเหตุการณ์ด้านความปลอดภัย**
   - Forced Door Open (เปิดประตูโดยไม่มีสิทธิ์)
   - Door Held Open (ประตูเปิดค้างนานเกินกำหนด)
   - Multiple Failed Attempts (พยายามเข้าแล้วไม่สำเร็จหลายครั้ง)
   - Tailgating Detection (ตามเข้าโดยไม่แตะบัตร)
   - Anti-passback Violation

2. **Event Classification / การจำแนกเหตุการณ์**
   - Info: Door held open, credential near expiry
   - Warning: Multiple failed attempts, anti-passback violation
   - Critical: Forced entry, blacklisted person, fire alarm

3. **Emergency Protocol / พิธีการฉุกเฉิน**
   - Fire: ปลดล็อคทุกประตูทันที (Emergency Unlock)
   - Intrusion: ล็อคทุกประตูทันที (Lockdown)
   - Active Threat: ล็อคโซนเฉพาะ (Selective Lockdown)

4. **Notify Security Team / แจ้งเตือนทีม Security**
   - ส่ง push notification พร้อมรายละเอียดเหตุการณ์
   - แสดง pop-up บน Guard Tour station
   - ส่ง SMS/Call สำหรับ critical events
   - เปิดกล้อง CCTV ที่เกี่ยวข้องอัตโนมัติ

5. **Lockdown / Unlock All Doors / ล็อค/ปลดล็อคประตู**
   - รองรับ Zone-based lockdown
   - Manual override โดย authorized personnel
   - Muster point tracking (นับจำนวนคนที่อพยพ)

6. **Incident Report & Review / รายงานและทบทวนเหตุการณ์**
   - สร้าง incident report อัตโนมัติ
   - แนบ CCTV footage ที่เกี่ยวข้อง
   - Review และอัปเดต security policy ตามบทเรียน

---

## 📝 Notes / หมายเหตุ

### Error Handling / การจัดการข้อผิดพลาด
- หาก Controller ขาดการเชื่อมต่อกับ Server ให้ทำงานแบบ offline ด้วยข้อมูลที่ cache ไว้
- หาก Reader ไม่ตอบสนอง ให้แจ้งเตือน maintenance team ทันที
- หาก Door Sensor ไม่ทำงาน ให้ถือว่าประตูเปิดอยู่ (fail-secure)
- Sync ข้อมูลกลับเมื่อ connection กลับมาปกติ

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ
- Controller ต้องตัดสินใจ Grant/Deny ภายใน 500ms
- รองรับ offline operation อย่างน้อย 48 ชั่วโมง
- Cache credential database ไว้ที่ Controller (รองรับ 100,000+ credentials)
- ใช้ OSDP protocol แทน Wiegand เพื่อความเร็วและความปลอดภัย
- Biometric matching ต้องเสร็จภายใน 1 วินาที

### Security Considerations / ข้อควรพิจารณาด้านความปลอดภัย
- เข้ารหัสการสื่อสารระหว่าง Reader และ Controller (OSDP Secure Channel)
- เข้ารหัส biometric template ก่อนจัดเก็บ (AES-256)
- ป้องกัน card cloning ด้วย DESFire EV3 หรือ SEOS credential
- ใช้ tamper switch ที่ Reader และ Controller
- ไม่เก็บ biometric raw data เก็บเฉพาะ template เท่านั้น

### Integration Points / จุดเชื่อมต่อ
- **CCTV System**: เชื่อมกับกล้องวงจรปิดเพื่อบันทึกภาพขณะแตะบัตร
- **Fire Alarm System**: รับสัญญาณไฟไหม้เพื่อปลดล็อคประตูหนีไฟ
- **HR System**: ดึงข้อมูลพนักงานและส่งข้อมูลเวลาเข้าออก
- **Elevator Control**: ควบคุมชั้นที่ลิฟต์สามารถไปได้ตามสิทธิ์
- **SIEM**: ส่ง access events สำหรับ security monitoring
- **Parking System**: เชื่อมกับระบบที่จอดรถสำหรับ vehicle access

---

**Last Updated:** February 24, 2026
