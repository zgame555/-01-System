# Library System Flow / Flow ระบบห้องสมุด

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบห้องสมุด ครอบคลุมกระบวนการจัดการรายการทรัพยากร การค้นหา การยืม-คืน ค่าปรับ ห้องสมุดดิจิทัล การยืมระหว่างห้องสมุด และระบบจอง

> **หมายเหตุ:** ระบบห้องสมุดต้องรองรับมาตรฐาน MARC 21 / Dublin Core สำหรับ Metadata และ Z39.50 / SRU สำหรับการสืบค้นข้ามระบบ

---

## 🔄 Core Flows / Flow หลัก

### 1. Catalog Management Flow / Flow การจัดการรายการทรัพยากร

```
┌─────────────────┐
│  Acquire New    │
│  Material       │
│  - Purchase     │
│  - Donation     │
│  - Exchange     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Receive &      │
│  Inspect        │
│  - Condition    │
│  - Match Order  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Catalog Entry  │
│  - Title/Author │
│  - ISBN/ISSN    │
│  - Subject      │
│  - MARC Record  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Classify       │
│  - DDC / LC     │
│  - Call Number  │
│  - Location     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Physical       │
│  Processing     │
│  - Barcode/RFID │
│  - Spine Label  │
│  - Security Tag │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Shelve &       │
│  Status: Avail  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Acquire New Material / จัดหาทรัพยากรใหม่**
   - สั่งซื้อจากสำนักพิมพ์/ตัวแทนจำหน่าย
   - รับบริจาคจากบุคคล/องค์กร
   - แลกเปลี่ยนกับห้องสมุดอื่น

2. **Receive & Inspect / รับและตรวจสอบ**
   - ตรวจสอบสภาพทรัพยากร
   - ตรวจสอบกับใบสั่งซื้อ (ถูกต้อง/ครบ)
   - บันทึกการรับเข้า

3. **Catalog Entry / บันทึกข้อมูลรายการ**
   - กรอกข้อมูล MARC 21 / Dublin Core
   - บันทึก ISBN/ISSN, ชื่อเรื่อง, ผู้แต่ง, สำนักพิมพ์
   - Import จาก WorldCat หรือ Z39.50 Source (ถ้ามี)

4. **Classify / จัดหมวดหมู่**
   - จัดหมวดตามระบบ DDC (Dewey) หรือ LC
   - กำหนด Call Number
   - ระบุตำแหน่งจัดเก็บ (ชั้น, ห้อง)

5. **Physical Processing / ดำเนินการทางกายภาพ**
   - ติด Barcode / RFID Tag
   - พิมพ์ Spine Label
   - ติด Security Tag ป้องกันขโมย

6. **Shelve / จัดชั้น**
   - วางบนชั้นตามตำแหน่งที่กำหนด
   - อัปเดตสถานะเป็น Available
   - พร้อมให้ยืม

---

### 2. Search & Discovery Flow / Flow การค้นหาทรัพยากร

```
┌─────────────────┐
│  User Initiates │
│  Search         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Search Type    │
│  - Simple       │
│  - Advanced     │
│  - Browse       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Search Engine  │
│  - Full-text    │
│  - Metadata     │
│  - Faceted      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Display        │
│  Results        │
│  - Relevance    │
│  - Filters      │
│  - Availability │
└────────┬────────┘
         │
    ┌────┼──────────┐
    │    │          │
    ▼    ▼          ▼
┌─────┐┌──────┐┌────────┐
│View ││Place ││Request │
│Detail││Hold  ││ILL     │
└─────┘└──────┘└────────┘
```

**ขั้นตอนการทำงาน:**

1. **Initiate Search / เริ่มค้นหา**
   - Simple Search: พิมพ์คำค้นในช่องเดียว
   - Advanced Search: ระบุ Field (ชื่อ, ผู้แต่ง, ISBN, หัวเรื่อง)
   - Browse: เรียกดูตามหมวดหมู่/ผู้แต่ง

2. **Search Engine / เครื่องมือค้นหา**
   - Full-text Search (Elasticsearch)
   - ค้นหา Metadata ตามมาตรฐาน MARC
   - Faceted Search (กรองตามประเภท, ปี, ภาษา, สถานที่)

3. **Display Results / แสดงผลลัพธ์**
   - เรียงตาม Relevance Score
   - แสดงสถานะ (Available / On Loan / In Processing)
   - แสดง Filter สำหรับจำกัดผลลัพธ์

4. **Actions / การดำเนินการ**
   - View Detail: ดูข้อมูลฉบับเต็ม, สารบัญ, บทวิจารณ์
   - Place Hold: จองเมื่อหนังสือถูกยืมอยู่
   - Request ILL: ขอยืมระหว่างห้องสมุด (ถ้าไม่มีในคลัง)

---

### 3. Borrow / Return Flow / Flow การยืม-คืน

```
┌─────────────────┐
│  Member Brings  │
│  Item to Desk   │
│  or Self-Service│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Scan Member    │
│  Card / ID      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Member   │
│  Status         │
│  - Active?      │
│  - Fines Owed?  │
│  - At Limit?    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│ OK   │  │ Blocked  │
└──┬───┘  └────┬─────┘
   │           └──► Resolve Issue First
   ▼
┌─────────────────┐
│  Scan Item      │
│  Barcode / RFID │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Item     │
│  - Loanable?    │
│  - Reserved?    │
│  - Loan Period  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Loan    │
│  Record         │
│  - Due Date     │
│  - Renewals = 0 │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Print Receipt  │
│  & Deactivate   │
│  Security Tag   │
└─────────────────┘

═══════════════════
      RETURN
═══════════════════

┌─────────────────┐
│  Member Returns │
│  Item           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Scan Item      │
│  Barcode / RFID │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Due Date │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│On    │  │Overdue   │
│Time  │  └────┬─────┘
└──┬───┘       │
   │           ▼
   │     ┌──────────┐
   │     │Calculate │
   │     │Fine      │
   │     └────┬─────┘
   │          │
   └──────────┘
         │
         ▼
┌─────────────────┐
│  Inspect        │
│  Condition      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Good  │  │Damaged   │
└──┬───┘  └────┬─────┘
   │           └──► Charge Damage Fee
   ▼
┌─────────────────┐
│  Check Hold     │
│  Queue          │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│No    │  │Has Hold  │
│Hold  │  └────┬─────┘
└──┬───┘       │
   │           ▼
   │     ┌──────────┐
   │     │Notify    │
   │     │Next User │
   │     └────┬─────┘
   │          │
   └──────────┘
         │
         ▼
┌─────────────────┐
│  Re-shelve or   │
│  Hold Shelf     │
└─────────────────┘
```

**ขั้นตอนการทำงาน (ยืม):**

1. **Member Identification / ระบุตัวสมาชิก**
   - สแกนบัตรสมาชิก/บัตรนักศึกษา
   - รองรับ Self-service Kiosk

2. **Check Member Status / ตรวจสอบสถานะสมาชิก**
   - สมาชิกภาพยังไม่หมดอายุ
   - ไม่มีค่าปรับค้างเกินกำหนด
   - ยืมไม่เกินจำนวนสูงสุด (เช่น 10 เล่ม)

3. **Scan Item / สแกนทรัพยากร**
   - สแกน Barcode หรือ RFID
   - ตรวจว่าอนุญาตให้ยืมได้ (ไม่ใช่ Reference Only)
   - ตรวจว่าไม่มีคนจองไว้

4. **Create Loan Record / สร้างรายการยืม**
   - บันทึกวันยืม, วันครบกำหนดคืน
   - กำหนดจำนวนครั้งต่ออายุ = 0
   - อัปเดตสถานะทรัพยากรเป็น On Loan

5. **Print Receipt / พิมพ์ใบรับ**
   - พิมพ์ใบยืม (Optional)
   - ส่ง Email/SMS ยืนยันการยืม
   - ปลด Security Tag

**ขั้นตอนการทำงาน (คืน):**

1. **Scan Item / สแกนทรัพยากร**
   - สแกน Barcode/RFID ที่เคาน์เตอร์หรือ Drop Box

2. **Check Due Date / ตรวจสอบวันกำหนดคืน**
   - คืนตรงเวลา: ดำเนินการปกติ
   - คืนเกินกำหนด: คำนวณค่าปรับ

3. **Inspect Condition / ตรวจสอบสภาพ**
   - ตรวจความเสียหาย (ฉีกขาด, เปียกน้ำ, ขีดเขียน)
   - ถ้าเสียหาย: คิดค่าเสียหายเพิ่ม

4. **Check Hold Queue / ตรวจคิวจอง**
   - ถ้ามีคนจอง: แจ้งเตือนผู้จองลำดับถัดไป
   - วางบน Hold Shelf รอรับ (7 วัน)
   - ถ้าไม่มีคนจอง: จัดกลับขึ้นชั้น

---

### 4. Fine Management Flow / Flow การจัดการค่าปรับ

```
┌─────────────────┐
│  Daily Overdue  │
│  Check (Cron)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate Fine │
│  per Day        │
│  (e.g. 5 THB)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Overdue   │
│  Notice         │
│  - Day 1        │
│  - Day 7        │
│  - Day 14       │
│  - Day 30       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Member Pays    │
│  Fine           │
│  - Cash         │
│  - Online       │
│  - Deduct       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Paid  │  │Not Paid  │
└──┬───┘  └────┬─────┘
   │           │
   ▼           ▼
┌────────┐ ┌──────────┐
│Clear   │ │Block     │
│Account │ │Account   │
└────────┘ └──────────┘
```

**ขั้นตอนการทำงาน:**

1. **Daily Overdue Check / ตรวจสอบเกินกำหนดรายวัน**
   - Cron Job ทำงานทุกวัน
   - ดึงรายการที่เกินกำหนดคืน
   - คำนวณค่าปรับสะสม

2. **Calculate Fine / คำนวณค่าปรับ**
   - คำนวณตามอัตราต่อวัน (เช่น 5 บาท/เล่ม/วัน)
   - กำหนดค่าปรับสูงสุด (Cap)
   - คิดค่าเสียหาย/สูญหายแยก

3. **Send Notices / ส่งแจ้งเตือน**
   - วันที่ 1: แจ้งเตือนทาง Email/SMS
   - วันที่ 7: แจ้งเตือนครั้งที่ 2
   - วันที่ 14: แจ้ง Warning ระงับการยืม
   - วันที่ 30+: ส่งต่อฝ่ายบริหาร

4. **Pay Fine / ชำระค่าปรับ**
   - ชำระที่เคาน์เตอร์ (เงินสด)
   - ชำระออนไลน์ (QR/Bank Transfer)
   - หักจาก Deposit (ถ้ามี)

5. **Clear or Block / เคลียร์หรือระงับ**
   - ชำระแล้ว: เคลียร์บัญชี, ปลดล็อคการยืม
   - ยังไม่ชำระ: ระงับการยืมเพิ่ม, ล็อค Transcript (สำหรับนักศึกษา)

---

### 5. Digital Library Flow / Flow ห้องสมุดดิจิทัล

```
┌─────────────────┐
│  Upload Digital │
│  Resource       │
│  - E-Book (PDF) │
│  - E-Journal    │
│  - Thesis       │
│  - Multimedia   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Metadata Entry │
│  - Dublin Core  │
│  - Keywords     │
│  - Abstract     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Access     │
│  Control        │
│  - Open Access  │
│  - Licensed     │
│  - IP Restrict  │
│  - Login Req    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  User Searches  │
│  & Finds Item   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Access   │
│  Rights         │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Allow │  │Denied    │
└──┬───┘  └────┬─────┘
   │           └──► Show Access Options
   ▼
┌─────────────────┐
│  View / Borrow  │
│  Digital Copy   │
│  - Online Read  │
│  - Download     │
│  - DRM Loan     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Track Usage    │
│  & Statistics   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Upload Digital Resource / อัปโหลดทรัพยากรดิจิทัล**
   - อัปโหลด E-Book (PDF/EPUB), E-Journal, วิทยานิพนธ์
   - รองรับ Multimedia (วิดีโอ, เสียง)
   - ตรวจสอบ Format และ File Integrity

2. **Metadata Entry / บันทึก Metadata**
   - กรอกตามมาตรฐาน Dublin Core
   - ระบุ Keywords, Abstract
   - เชื่อมกับ MARC Record (ถ้ามีฉบับกายภาพ)

3. **Set Access Control / กำหนดสิทธิ์เข้าถึง**
   - Open Access: เข้าถึงได้ทุกคน
   - Licensed: ต้องมี Subscription
   - IP Restricted: เข้าได้เฉพาะ IP ในมหาวิทยาลัย
   - Login Required: ต้องเป็นสมาชิก

4. **Access Verification / ตรวจสอบสิทธิ์**
   - ตรวจสอบ License/Subscription
   - ตรวจ IP Address
   - ตรวจ Login Status

5. **View / Borrow Digital Copy / ดู/ยืมดิจิทัล**
   - Online Reader (อ่านใน Browser)
   - Download (สำหรับ Open Access)
   - DRM Loan: ยืม E-Book แบบมีกำหนดคืน (หายไปอัตโนมัติ)

6. **Track Usage / ติดตามการใช้งาน**
   - บันทึกจำนวนครั้งที่ดู/ดาวน์โหลด
   - สร้างรายงาน COUNTER (สำหรับ Database Vendors)
   - วิเคราะห์ทรัพยากรยอดนิยม

---

### 6. Inter-Library Loan (ILL) Flow / Flow การยืมระหว่างห้องสมุด

```
┌─────────────────┐
│  Member Cannot  │
│  Find Item      │
│  Locally        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Submit ILL     │
│  Request        │
│  - Title        │
│  - Author       │
│  - Preferred Lib│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Search Partner │
│  Libraries      │
│  (Union Catalog)│
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Found │  │Not Found │
└──┬───┘  └────┬─────┘
   │           └──► Notify Member
   ▼
┌─────────────────┐
│  Send Request   │
│  to Lending     │
│  Library        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Accept│  │Reject│
└──┬───┘  └──┬───┘
   │         └──► Try Next Library
   ▼
┌─────────────────┐
│  Ship / Send    │
│  Digital Copy   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Receive &      │
│  Notify Member  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Member Uses    │
│  (Limited Time) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Return to      │
│  Lending Library│
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Submit ILL Request / ยื่นคำขอยืมระหว่างห้องสมุด**
   - สมาชิกขอยืมทรัพยากรที่ไม่มีในคลัง
   - ระบุข้อมูลทรัพยากรที่ต้องการ
   - เลือกห้องสมุดที่ต้องการ (ถ้าทราบ)

2. **Search Partner Libraries / ค้นหาห้องสมุดเครือข่าย**
   - ค้นผ่าน Union Catalog
   - ตรวจสอบความพร้อมของทรัพยากร
   - จัดลำดับตามความใกล้/ค่าใช้จ่าย

3. **Send Request / ส่งคำขอ**
   - ส่งคำขอไปยังห้องสมุดที่มี
   - ระบุระยะเวลาที่ต้องการ
   - ห้องสมุดปลายทางตอบรับ/ปฏิเสธ

4. **Ship / จัดส่ง**
   - ส่งทรัพยากรทางไปรษณีย์/ขนส่ง
   - หรือส่ง Digital Copy (สำหรับบทความ)
   - ติดตามสถานะการจัดส่ง

5. **Member Uses / สมาชิกใช้งาน**
   - ใช้งานภายในระยะเวลาที่กำหนด
   - ไม่อนุญาตให้ต่ออายุ (ส่วนใหญ่)
   - ดูแลรักษาสภาพให้ดี

6. **Return / คืน**
   - คืนที่ห้องสมุดต้นทาง
   - ห้องสมุดจัดส่งกลับห้องสมุดต้นสังกัด
   - บันทึกการคืนสำเร็จ

---

### 7. Reservation Flow / Flow ระบบจอง

```
┌─────────────────┐
│  Item Currently │
│  On Loan        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Member Places  │
│  Hold / Reserve │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Queue    │
│  Position       │
│  (1st, 2nd...)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Item Returned  │
│  by Borrower    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  System Notifies│
│  Next in Queue  │
│  (Email/SMS)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Hold Shelf     │
│  (7 days max)   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Pickup│  │Expired   │
└──┬───┘  └────┬─────┘
   │           └──► Move to Next in Queue
   ▼
┌─────────────────┐
│  Checkout       │
│  as Normal      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Place Hold / จองทรัพยากร**
   - สมาชิกจองผ่าน OPAC หรือเคาน์เตอร์
   - ระบบเพิ่มเข้าคิว (FIFO)
   - แจ้งลำดับคิวและเวลาคาดว่าจะได้รับ

2. **Item Returned / ทรัพยากรถูกคืน**
   - เมื่อมีคนคืน ระบบตรวจว่ามีคิวจองหรือไม่
   - ถ้ามี: ย้ายไป Hold Shelf แทนที่จะจัดขึ้นชั้น
   - ติด Label ระบุชื่อผู้จอง

3. **Notify / แจ้งเตือน**
   - ส่ง Email/SMS แจ้งผู้จอง
   - ให้ระยะเวลามารับ (เช่น 7 วัน)
   - เตือนซ้ำก่อนหมดเวลา

4. **Pickup or Expire / รับหรือหมดอายุ**
   - มารับภายในกำหนด: ยืมตามปกติ
   - ไม่มารับ: ย้ายไปผู้จองลำดับถัดไป
   - ถ้าไม่มีคนจองแล้ว: จัดกลับขึ้นชั้น

---

## 📝 Notes / หมายเหตุ

### Error Handling / การจัดการข้อผิดพลาด

- ทุก Flow ต้องมี Error Handling ครบถ้วน
- RFID/Barcode อ่านไม่ได้: ให้พิมพ์ ID ด้วยมือ
- ระบบ Self-service ต้องมี Fallback ไปที่เคาน์เตอร์
- Audit Log ทุกธุรกรรมยืม-คืน

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- ใช้ Elasticsearch สำหรับ Full-text Search
- ใช้ Cache สำหรับ Catalog Records ยอดนิยม
- ใช้ CDN สำหรับ Digital Content
- ใช้ Batch Processing สำหรับ Overdue Check รายวัน
- Optimize Search Index สำหรับ Faceted Search

### Security Considerations / ข้อควรพิจารณาด้านความปลอดภัย

- DRM Protection สำหรับ E-Book/E-Journal
- IP-based Access Control สำหรับ Licensed Content
- ปฏิบัติตามลิขสิทธิ์ (Copyright) อย่างเคร่งครัด
- PDPA: ปกป้องข้อมูลการยืมของสมาชิก
- RFID Security Gate ที่ทางออก
- Audit Trail สำหรับการยืม/คืน/ปรับ

### Integration Points / จุดเชื่อมต่อกับระบบอื่น

- ระบบ SIS/HR สำหรับตรวจสอบสถานะสมาชิก
- Z39.50 / SRU สำหรับค้นหาข้ามห้องสมุด
- ระบบ Payment สำหรับชำระค่าปรับ
- OCLC WorldCat สำหรับ Import MARC Records
- ระบบ EZproxy สำหรับ Remote Access ฐานข้อมูล

---

**Last Updated:** February 24, 2026
