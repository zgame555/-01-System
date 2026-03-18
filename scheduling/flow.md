# Scheduling / Calendar System Flow / Flow ระบบจัดตารางเวลาและปฏิทิน

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ Scheduling / Calendar System ครอบคลุมกระบวนการสำคัญตั้งแต่การจองนัดหมาย (Appointment Booking), การจัดการกิจกรรมในปฏิทิน (Calendar Event), การจัดการเวลาว่าง (Availability), การเลื่อนนัด (Rescheduling), การยกเลิก (Cancellation), การแจ้งเตือน (Reminder), เหตุการณ์ที่เกิดซ้ำ (Recurring Event), การจองทรัพยากร/ห้อง (Resource Booking), ระบบ Waitlist และการจัดการหลาย Timezone

> **หมายเหตุ:** ระบบจัดเก็บเวลาทั้งหมดในรูปแบบ UTC เสมอ และแปลงเป็น Local Time เมื่อแสดงผลให้ผู้ใช้ รองรับการ Sync กับ Google Calendar, Outlook Calendar และ Apple Calendar ผ่าน CalDAV / iCalendar (RFC 5545)

---

## 🔄 Core Flows / Flow หลัก

### 1. Appointment Booking Flow / Flow การจองนัดหมาย

```
┌─────────────────┐
│  Select Service │
│  / Provider     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check          │
│  Availability   │
│  (Date Range)   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Avail │  │No    │
│      │  │Slots │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Suggest Alternative Dates
   │              / Offer Waitlist
   ▼
┌─────────────────┐
│  Display        │
│  Available      │
│  Time Slots     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  User Selects   │
│  Time Slot      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate Slot  │
│  (Still Avail?) │
│  Optimistic Lock│
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Taken │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Show "Slot Taken" Error
   │              Re-fetch Availability
   ▼
┌─────────────────┐
│  Collect        │
│  Booking Info   │
│  - Name         │
│  - Contact      │
│  - Notes        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply Business │
│  Rules          │
│  - Buffer Time  │
│  - Max Per Day  │
│  - Lead Time    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Booking │
│  Record         │
│  Status:        │
│  "confirmed"    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Block Time Slot│
│  in Calendar    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send           │
│  Confirmation   │
│  (Email/SMS/    │
│   Push + ICS)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Schedule       │
│  Reminders      │
│  (24h, 1h       │
│   before)       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Select Service / Provider / เลือกบริการ-ผู้ให้บริการ**
   - ผู้ใช้เลือกประเภทบริการ (เช่น นัดพบแพทย์, ตัดผม, ให้คำปรึกษา)
   - เลือกผู้ให้บริการ (Provider) หรือให้ระบบจับคู่อัตโนมัติ
   - แสดงข้อมูลบริการ: ระยะเวลา, ราคา, สถานที่/ออนไลน์

2. **Check Availability / ตรวจสอบเวลาว่าง**
   - Query จาก Availability Table ของ Provider ตามวันที่ที่เลือก
   - ตรวจสอบ Working Hours, Blocked Times, Existing Bookings
   - คำนึงถึง Buffer Time ระหว่าง Appointments
   - ตรวจสอบ Capacity per Slot (ถ้ารองรับ Group Booking)

3. **Display Available Time Slots / แสดง Slot ที่ว่าง**
   - แสดง Time Slots ที่พร้อมจอง แปลงเป็น Local Timezone ของผู้ใช้
   - แสดงระยะเวลาของแต่ละ Slot
   - Highlight Slot แนะนำ (Earliest Available, Preferred Time)

4. **User Selects Time Slot / ผู้ใช้เลือก Slot**
   - ผู้ใช้คลิกเลือก Slot ที่ต้องการ
   - ระบบทำ Temporary Hold (5 นาที) เพื่อป้องกัน Double Booking

5. **Validate Slot (Optimistic Locking) / ตรวจสอบ Slot อีกครั้ง**
   - ใช้ Optimistic Lock ตรวจสอบว่า Slot ยังว่างอยู่
   - ป้องกัน Race Condition เมื่อมีผู้จองพร้อมกัน
   - ถ้า Slot ถูกจองไปแล้ว → แจ้งผู้ใช้ทันทีและดึง Availability ใหม่

6. **Collect Booking Info / เก็บข้อมูลการจอง**
   - รับข้อมูลผู้จอง: ชื่อ, อีเมล, เบอร์โทร
   - รับหมายเหตุ/ข้อมูลเพิ่มเติม (เช่น อาการเบื้องต้นสำหรับนัดแพทย์)
   - เชื่อมกับ User Profile ถ้าเป็นสมาชิก

7. **Apply Business Rules / ใช้กฎธุรกิจ**
   - ตรวจสอบ Buffer Time (เวลาพักระหว่าง Appointments)
   - ตรวจสอบ Maximum Bookings ต่อวันของ Provider
   - ตรวจสอบ Minimum Lead Time (จองล่วงหน้าขั้นต่ำ)
   - ตรวจสอบ Maximum Advance Booking (จองล่วงหน้าได้สูงสุดกี่วัน)

8. **Create Booking Record / สร้างรายการจอง**
   - บันทึกลง Database พร้อม Status: `confirmed`
   - สร้าง Booking ID (UUID)
   - บันทึกเวลาเป็น UTC พร้อม Timezone ของผู้จอง

9. **Block Time Slot / บล็อก Slot ในปฏิทิน**
   - อัปเดต Availability ของ Provider
   - Sync กับ External Calendar (Google/Outlook) ถ้าเชื่อมต่อ

10. **Send Confirmation / ส่งการยืนยัน**
    - ส่ง Email Confirmation พร้อมไฟล์ .ics (Calendar Invite)
    - ส่ง SMS/Push Notification
    - แจ้ง Provider ด้วย

11. **Schedule Reminders / ตั้งเวลาแจ้งเตือน**
    - ตั้งเวลา Reminder 24 ชั่วโมงก่อน
    - ตั้งเวลา Reminder 1 ชั่วโมงก่อน (ปรับได้ตามการตั้งค่า)
    - ใส่ Queue สำหรับส่งตาม Schedule

---

### 2. Calendar Event Management Flow / Flow การจัดการกิจกรรมในปฏิทิน

```
┌─────────────────┐
│  Create New     │
│  Calendar Event │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Event      │
│  Details        │
│  - Title        │
│  - Description  │
│  - Start/End    │
│  - Location/URL │
│  - Color/Label  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Recurrence │
│  (Optional)     │
│  - Daily/Weekly │
│  - Monthly      │
│  - Custom       │
│  - End Date/    │
│    Count        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add Attendees  │
│  (Optional)     │
│  - Internal     │
│  - External     │
│  - Optional/    │
│    Required     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌───────┐
│No    │  │Has    │
│Attend│  │Attend.│
└──┬───┘  └──┬────┘
   │         │
   │         ▼
   │    ┌─────────────────┐
   │    │  Check Attendee │
   │    │  Availability   │
   │    │  (Free/Busy)    │
   │    └────────┬────────┘
   │         │
   │    ┌────┴────┐
   │    │         │
   │    ▼         ▼
   │ ┌──────┐ ┌──────┐
   │ │All   │ │Some  │
   │ │Free  │ │Busy  │
   │ └──┬───┘ └──┬───┘
   │    │         │
   │    │         └──► Suggest Alternative
   │    │              Time (Find Free Slot)
   │    ▼
   │ ┌─────────────────┐
   │ │  Send            │
   │ │  Invitations    │
   │ │  (Email + ICS)  │
   │ └────────┬────────┘
   │          │
   │          ▼
   │ ┌─────────────────┐
   │ │  Collect RSVP   │
   │ │  - Accept       │
   │ │  - Decline      │
   │ │  - Tentative    │
   │ │  - Propose New  │
   │ └────────┬────────┘
   │          │
   ├──────────┘
   │
   ▼
┌─────────────────┐
│  Save Event     │
│  to Database    │
│  (Store in UTC) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Sync to        │
│  External       │
│  Calendars      │
│  (Google/       │
│   Outlook/      │
│   CalDAV)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Schedule       │
│  Reminders      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create New Calendar Event / สร้างกิจกรรมใหม่**
   - เปิดหน้า Create Event จากปฏิทิน
   - รองรับ Quick Create (คลิกบน Time Slot) และ Full Form

2. **Set Event Details / กำหนดรายละเอียดกิจกรรม**
   - Title: ชื่อกิจกรรม (บังคับ)
   - Description: รายละเอียด (Markdown supported)
   - Start/End Time: เวลาเริ่มต้น-สิ้นสุด หรือ All-day Event
   - Location: สถานที่จริง หรือ Meeting URL (Zoom/Google Meet/Teams)
   - Color / Label: สี หรือ Category ของกิจกรรม
   - Visibility: Public / Private / Confidential
   - Attachments: แนบไฟล์เอกสารประกอบ

3. **Set Recurrence / กำหนดการเกิดซ้ำ** (ถ้าต้องการ)
   - รูปแบบ: Daily, Weekly, Monthly, Yearly, Custom
   - กำหนดวัน (เช่น ทุกจันทร์-พุธ-ศุกร์)
   - วันสิ้นสุด: ระบุวันที่ / จำนวนครั้ง / ไม่มีวันสิ้นสุด
   - สร้าง RRULE ตามมาตรฐาน RFC 5545

4. **Add Attendees / เพิ่มผู้เข้าร่วม** (ถ้าต้องการ)
   - เลือกผู้เข้าร่วมจาก Directory หรือพิมพ์อีเมล
   - ระบุประเภท: Required (ต้องเข้าร่วม) / Optional (ไม่บังคับ)
   - กำหนด Organizer (เจ้าของกิจกรรม)

5. **Check Attendee Availability / ตรวจสอบเวลาว่างของผู้เข้าร่วม**
   - Query Free/Busy ของผู้เข้าร่วมทุกคน
   - แสดง Overlay View (ปฏิทินซ้อนกัน)
   - ถ้ามีคนไม่ว่าง → แนะนำเวลาที่ทุกคนว่าง (Find Free Slot Algorithm)

6. **Send Invitations / ส่งคำเชิญ**
   - ส่ง Email Invitation พร้อม .ics Attachment
   - รองรับ CalDAV Invitation Protocol
   - ผู้รับสามารถ Add ลงปฏิทินตัวเองได้ทันที

7. **Collect RSVP / รับคำตอบ**
   - Accept: ตอบรับ → เพิ่มลงปฏิทินผู้เข้าร่วม
   - Decline: ปฏิเสธ → อัปเดตสถานะใน Event
   - Tentative: ยังไม่แน่ใจ → แสดงเป็น "Maybe"
   - Propose New Time: เสนอเวลาใหม่ → แจ้ง Organizer

8. **Save Event to Database / บันทึกกิจกรรม**
   - บันทึกเวลาทั้งหมดเป็น UTC
   - เก็บ Timezone ของ Organizer
   - สร้าง Event UID สำหรับ Cross-platform Reference

9. **Sync to External Calendars / ซิงค์ปฏิทินภายนอก**
   - Push ไปยัง Google Calendar ผ่าน Google Calendar API
   - Push ไปยัง Outlook ผ่าน Microsoft Graph API
   - Push ผ่าน CalDAV Protocol สำหรับ Apple Calendar / อื่นๆ
   - Two-way Sync: อัปเดตจากภายนอกกลับเข้าระบบ

10. **Schedule Reminders / ตั้งเวลาแจ้งเตือน**
    - Default: 15 นาที, 1 ชั่วโมง ก่อนกิจกรรม
    - ผู้ใช้ปรับแต่ง Reminder ได้ตามต้องการ
    - แจ้งเตือนทุก Channel ที่ผู้ใช้ตั้งค่าไว้

---

### 3. Availability Management Flow / Flow การจัดการเวลาว่าง

```
┌─────────────────┐
│  Provider       │
│  Sets Working   │
│  Hours          │
│  (Weekly        │
│   Schedule)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define Time    │
│  Slots          │
│  - Duration     │
│    (15/30/60min)│
│  - Buffer Time  │
│    Between Slots│
│  - Capacity     │
│    Per Slot     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Date-      │
│  Specific       │
│  Overrides      │
│  - Holidays     │
│  - Special Hrs  │
│  - Day Off      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Block Time     │
│  (Personal      │
│   Events /      │
│   Break Time)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Import Busy    │
│  Times from     │
│  External       │
│  Calendar       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Net Available  │
│  Slots          │
│  = Working Hrs  │
│  - Blocked      │
│  - Existing     │
│    Bookings     │
│  - Buffer       │
│  - External Cal │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Publish        │
│  Availability   │
│  (Real-time     │
│   Update)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Share Booking  │
│  Link           │
│  (Public URL)   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Set Working Hours / ตั้งค่าเวลาทำงาน**
   - กำหนดเวลาทำงานรายวัน (เช่น จ.-ศ. 09:00-18:00)
   - รองรับเวลาต่างกันในแต่ละวัน (เช่น จ. 09:00-17:00, พ. 10:00-19:00)
   - กำหนด Break Time (พักกลางวัน 12:00-13:00)

2. **Define Time Slots / กำหนด Time Slot**
   - Slot Duration: ระยะเวลาต่อ Slot (15/30/45/60 นาที)
   - Buffer Time: เวลาพักระหว่าง Slots (5/10/15 นาที)
   - Capacity per Slot: จำนวนคนที่จองพร้อมกันได้ (1 = 1-on-1, N = Group)
   - Service-based: แต่ละบริการมี Duration ต่างกันได้

3. **Set Date-Specific Overrides / ตั้งค่าพิเศษรายวัน**
   - วันหยุดนักขัตฤกษ์ → ปิดทั้งวัน
   - เวลาทำงานพิเศษ (เช่น วันเสาร์ 09:00-12:00)
   - วันลาหยุด → Block ทั้งวัน
   - รองรับ Override แบบ One-time และ Recurring

4. **Block Time / บล็อกเวลา**
   - บล็อกช่วงเวลาสำหรับกิจกรรมส่วนตัว
   - บล็อกเวลาพักเพิ่มเติม
   - บล็อกช่วง Preparation/Cleanup Time

5. **Import Busy Times from External Calendar / นำเข้าเวลาไม่ว่างจากปฏิทินภายนอก**
   - เชื่อมต่อ Google Calendar / Outlook Calendar
   - Auto-block เวลาที่มี Event ในปฏิทินภายนอก
   - Sync แบบ One-way (อ่านอย่างเดียว) หรือ Two-way
   - รองรับหลาย Calendar Sources พร้อมกัน

6. **Calculate Net Available Slots / คำนวณ Slot ที่ว่างจริง**
   - สูตร: Working Hours − Blocked Times − Existing Bookings − Buffer − External Busy
   - คำนวณแบบ Real-time ทุกครั้งที่มี Query
   - Cache ผลลัพธ์สำหรับ Date Range ที่ถูกดูบ่อย (Invalidate เมื่อมีการเปลี่ยนแปลง)

7. **Publish Availability / เผยแพร่เวลาว่าง**
   - อัปเดต Availability แบบ Real-time
   - Invalidate Cache เมื่อมีการเปลี่ยนแปลง
   - Broadcast ผ่าน WebSocket ให้หน้า Booking ที่เปิดอยู่

8. **Share Booking Link / แชร์ลิงก์จอง**
   - สร้าง Public Booking URL (เช่น `cal.app/username/service`)
   - Embed Widget สำหรับฝังในเว็บไซต์
   - QR Code สำหรับ Offline Sharing

---

### 4. Rescheduling Flow / Flow การเลื่อนนัด

```
┌─────────────────┐
│  Reschedule     │
│  Request        │
│  (User/Provider)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Reschedule     │
│  Policy         │
│  - Min Notice   │
│    Period       │
│  - Max Times    │
│    Allowed      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Allow │  │Deny  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Show Policy Violation
   │              (e.g. "Too late to reschedule")
   ▼
┌─────────────────┐
│  Check New      │
│  Availability   │
│  (Same Provider)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  User Selects   │
│  New Time Slot  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate New   │
│  Slot           │
│  (Optimistic    │
│   Lock)         │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Taken │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Re-select Slot
   │
   ▼
┌─────────────────┐
│  Release Old    │
│  Time Slot      │
│  (Free Up)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Move Event to  │
│  New Time Slot  │
│  (Atomic Op)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update         │
│  External       │
│  Calendars      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify All     │
│  Participants   │
│  - Updated ICS  │
│  - Email/SMS    │
│  - Push         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Re-schedule    │
│  Reminders      │
│  (New Times)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Waitlist │
│  for Released   │
│  Slot           │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Reschedule Request / คำร้องขอเลื่อนนัด**
   - ผู้จอง หรือ Provider คลิก "Reschedule" จากหน้า Booking Detail
   - ผ่าน Link ใน Email / SMS ที่ได้รับ
   - ระบุเหตุผลการเลื่อน (Optional)

2. **Validate Reschedule Policy / ตรวจสอบนโยบายการเลื่อนนัด**
   - Minimum Notice Period: ต้องเลื่อนก่อนนัดอย่างน้อย X ชั่วโมง (เช่น 24 ชม.)
   - Maximum Reschedule Count: เลื่อนได้สูงสุดกี่ครั้ง (เช่น 2 ครั้ง)
   - ถ้า Provider เป็นผู้เลื่อน → ไม่มีข้อจำกัด Notice Period
   - ถ้าฝ่าฝืนนโยบาย → แจ้ง Error พร้อมคำอธิบาย

3. **Check New Availability / ตรวจสอบเวลาว่างใหม่**
   - แสดง Availability ของ Provider เดิม
   - กรองเฉพาะ Slot ที่ยังว่างอยู่
   - ไม่นับ Slot เดิมที่กำลังจะปล่อย (ยังไม่ปล่อยจนกว่าจะยืนยันเวลาใหม่)

4. **User Selects New Time Slot / ผู้ใช้เลือก Slot ใหม่**
   - เลือก Slot ใหม่จากรายการที่แสดง
   - Temporary Hold ของ Slot ใหม่

5. **Validate New Slot / ตรวจสอบ Slot ใหม่**
   - Optimistic Lock เหมือนการจองครั้งแรก
   - ถ้า Slot ถูกจองไปแล้ว → กลับไปเลือกใหม่

6. **Release Old Time Slot / ปล่อย Slot เดิม**
   - คืน Slot เก่ากลับสู่ Available Pool
   - อัปเดต Availability Cache

7. **Move Event to New Time Slot / ย้าย Event ไปยัง Slot ใหม่**
   - ใช้ Database Transaction (Atomic Operation)
   - อัปเดต Start/End Time, อัปเดต `updatedAt`
   - เพิ่ม Reschedule Count + 1
   - บันทึก Reschedule History (Old Time → New Time, Reason, Who Initiated)

8. **Update External Calendars / อัปเดตปฏิทินภายนอก**
   - ส่ง Updated ICS ไปยังทุก Calendar ที่ Sync ไว้
   - ใช้ SEQUENCE Number ที่เพิ่มขึ้น (RFC 5545) เพื่อบอกว่าเป็น Update

9. **Notify All Participants / แจ้งผู้เกี่ยวข้องทุกคน**
   - ส่ง Updated Email Invitation (ICS SEQUENCE incremented)
   - ส่ง Push/SMS แจ้งว่ามีการเปลี่ยนแปลง
   - ระบุเวลาเก่าและเวลาใหม่อย่างชัดเจน

10. **Re-schedule Reminders / ตั้งเวลาเตือนใหม่**
    - ลบ Scheduled Reminders เดิม
    - สร้าง Reminders ใหม่ตามเวลาที่เปลี่ยน

11. **Check Waitlist / ตรวจสอบ Waitlist สำหรับ Slot ที่ปล่อย**
    - ถ้ามีคนใน Waitlist สำหรับ Slot เดิม → แจ้งเตือนอัตโนมัติ
    - ดู Flow #9 (Waitlist Flow)

---

### 5. Cancellation Flow / Flow การยกเลิกนัด

```
┌─────────────────┐
│  Cancel Request │
│  (User/Provider)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Cancellation   │
│  Policy         │
│  - Notice Period│
│  - Fee Window   │
└────────┬────────┘
         │
    ┌────┴─────────┐
    │         │    │
    ▼         ▼    ▼
┌──────┐ ┌─────┐ ┌──────┐
│Free  │ │Fee  │ │No    │
│Cancel│ │Apply│ │Cancel│
│      │ │     │ │Allow │
└──┬───┘ └──┬──┘ └──┬───┘
   │        │       │
   │        │       └──► Show "Cannot cancel"
   │        │            (Too close to event)
   │        ▼
   │   ┌─────────────────┐
   │   │  Calculate      │
   │   │  Cancellation   │
   │   │  Fee            │
   │   │  - % of Price   │
   │   │  - Flat Fee     │
   │   └────────┬────────┘
   │            │
   │   ┌────────┘
   │   │
   ▼   ▼
┌─────────────────┐
│  Confirm Cancel │
│  (Show Fee      │
│   if any)       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Confirm│ │Abort │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Keep Booking
   │
   ▼
┌─────────────────┐
│  Process Fee    │
│  (if applicable)│
│  - Charge       │
│  - Deduct from  │
│    Deposit      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Booking │
│  Status:        │
│  "cancelled"    │
│  + Cancel Reason│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Free Time Slot │
│  (Return to     │
│   Available)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Process Refund │
│  (if prepaid)   │
│  - Full/Partial │
│  - Credit       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Cancel         │
│  Scheduled      │
│  Reminders      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify All     │
│  Participants   │
│  (Cancellation  │
│   Notice)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify Waitlist│
│  (Slot Opened)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update         │
│  External       │
│  Calendars      │
│  (Remove Event) │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Cancel Request / คำร้องขอยกเลิก**
   - ผู้จอง หรือ Provider คลิก "Cancel" จาก Booking Detail
   - ผ่าน Link ใน Email / SMS
   - ระบุเหตุผลการยกเลิก (บังคับ/ไม่บังคับ ตาม Config)

2. **Validate Cancellation Policy / ตรวจสอบนโยบายการยกเลิก**
   - **Free Cancel Window:** ยกเลิกก่อนนัด > 48 ชม. → ฟรี
   - **Fee Window:** ยกเลิกก่อนนัด 24-48 ชม. → เสียค่าธรรมเนียม
   - **No Cancel Window:** ยกเลิกก่อนนัด < 24 ชม. → ไม่อนุญาต (หรือเสียค่าเต็ม)
   - นโยบายปรับแต่งได้ตาม Service / Provider

3. **Calculate Cancellation Fee / คำนวณค่าธรรมเนียมยกเลิก**
   - Percentage: เช่น 50% ของราคาบริการ
   - Flat Fee: เช่น 200 บาท
   - Tiered: ยิ่งใกล้วันนัดยิ่งแพง

4. **Confirm Cancellation / ยืนยันการยกเลิก**
   - แสดง Cancellation Fee (ถ้ามี) ก่อนยืนยัน
   - ผู้ใช้กด Confirm หรือ Abort
   - ถ้า Abort → กลับไปหน้า Booking Detail

5. **Process Fee / เรียกเก็บค่าธรรมเนียม** (ถ้ามี)
   - ชาร์จจากบัตรเครดิตที่ผูกไว้
   - หักจากเงินมัดจำ (Deposit)
   - เชื่อมต่อกับ Payment Gateway

6. **Update Booking Status / อัปเดตสถานะการจอง**
   - เปลี่ยน Status เป็น `cancelled`
   - บันทึก Cancel Reason, Cancelled By (User/Provider/System), Cancel Timestamp
   - Soft Delete (ไม่ลบจริง เก็บไว้สำหรับ Reporting)

7. **Free Time Slot / คืน Time Slot**
   - ปล่อย Slot กลับสู่ Available Pool
   - อัปเดต Availability Cache ทันที

8. **Process Refund / ดำเนินการคืนเงิน** (ถ้าชำระล่วงหน้า)
   - Full Refund: คืนเต็มจำนวน (ถ้ายกเลิกใน Free Window)
   - Partial Refund: คืนส่วนที่เหลือหลังหัก Fee
   - Credit: เปลี่ยนเป็น Credit สำหรับจองครั้งต่อไป

9. **Cancel Scheduled Reminders / ยกเลิก Reminders ที่ตั้งไว้**
   - ลบ Reminder Jobs ออกจาก Queue
   - ป้องกัน Reminder ถูกส่งหลังยกเลิกแล้ว

10. **Notify All Participants / แจ้งผู้เกี่ยวข้อง**
    - ส่ง Email / SMS / Push แจ้ง Cancellation
    - ระบุเหตุผล และข้อมูล Refund (ถ้ามี)
    - แจ้งทั้ง User และ Provider

11. **Notify Waitlist / แจ้ง Waitlist**
    - ถ้ามีคนรอใน Waitlist → แจ้งเตือนว่า Slot เปิดแล้ว
    - ดู Flow #9 (Waitlist Flow)

12. **Update External Calendars / อัปเดตปฏิทินภายนอก**
    - ส่ง Cancellation ICS (METHOD: CANCEL)
    - ลบ Event จาก Google Calendar / Outlook ที่ Sync ไว้

---

### 6. Reminder & Notification Flow / Flow การแจ้งเตือนก่อนกิจกรรม

```
┌─────────────────┐
│  Event Created  │
│  / Rescheduled  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Reminder Times │
│  Based on User  │
│  Preferences    │
│  - 1 week       │
│  - 1 day        │
│  - 1 hour       │
│  - 15 min       │
│  (Configurable) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Schedule Jobs  │
│  in Queue       │
│  (Delayed Jobs) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Job Triggers   │
│  at Scheduled   │
│  Time           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Event    │
│  Still Active?  │
│  (Not Cancelled/│
│   Rescheduled)  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Active│  │Cancel│
│      │  │/Moved│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Discard Reminder
   │              (No-op)
   ▼
┌─────────────────┐
│  Resolve        │
│  Channels       │
│  per User Pref  │
│  - Email        │
│  - SMS          │
│  - Push         │
│  - In-App       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Build Reminder │
│  Content        │
│  - Event Title  │
│  - Date/Time    │
│    (Local TZ)   │
│  - Location/URL │
│  - Quick Actions│
│    (Reschedule/ │
│     Cancel)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send via       │
│  Notification   │
│  System         │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Sent  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Retry (Max 3)
   │              Fallback Channel
   ▼
┌─────────────────┐
│  Log Delivery   │
│  Status         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Event Created / Rescheduled / กิจกรรมถูกสร้างหรือเลื่อน**
   - Trigger จากการสร้างหรือแก้ไข Booking/Event
   - ถ้าเป็นการเลื่อน → ลบ Reminders เดิมก่อน สร้างใหม่

2. **Calculate Reminder Times / คำนวณเวลาเตือน**
   - อ่าน User Preferences สำหรับเวลาเตือน
   - Default: 1 วัน + 1 ชั่วโมงก่อน
   - คำนวณ UTC Timestamp ที่ต้อง Trigger
   - ตรวจสอบว่า Reminder Time ไม่อยู่ในอดีต

3. **Schedule Jobs in Queue / ใส่ Job ลง Queue**
   - ใช้ Delayed Job Queue (เช่น BullMQ, SQS)
   - แต่ละ Reminder เป็น 1 Job พร้อม Delay
   - เก็บ Job ID ไว้สำหรับ Cancel ภายหลัง

4. **Job Triggers / Job ทำงานตามเวลา**
   - Queue Worker Pick up Job เมื่อถึงเวลา
   - ดึงข้อมูล Event จาก Database

5. **Check Event Still Active / ตรวจสอบสถานะ Event**
   - ตรวจว่า Event ยังมีสถานะ Active หรือไม่
   - ถ้า Cancelled / Rescheduled → ข้ามไป (No-op)
   - ป้องกันการส่ง Reminder สำหรับ Event ที่ถูกยกเลิกแล้ว

6. **Resolve Channels / กำหนดช่องทางการส่ง**
   - อ่าน User Notification Preferences
   - Email: สำหรับ Reminder ล่วงหน้า 1 วัน
   - SMS: สำหรับ Reminder 1-2 ชั่วโมงก่อน (ถ้าเปิดใช้)
   - Push Notification: สำหรับ Reminder 15-60 นาทีก่อน
   - In-App: แสดงใน App เสมอ

7. **Build Reminder Content / สร้างเนื้อหาเตือน**
   - แปลงเวลาเป็น Local Timezone ของผู้รับ
   - ใส่ข้อมูลสำคัญ: ชื่อ Event, วัน-เวลา, สถานที่/URL
   - แนบ Quick Action Links: Reschedule, Cancel, Join Meeting
   - ใช้ Template ตาม Channel (Email HTML, SMS Text, Push JSON)

8. **Send via Notification System / ส่งผ่านระบบแจ้งเตือน**
   - เชื่อมต่อกับ Notification Service
   - ส่งแยกตาม Channel
   - รองรับ Multi-language ตาม User Locale

9. **Handle Failure & Retry / จัดการกรณีส่งล้มเหลว**
   - Retry สูงสุด 3 ครั้งด้วย Exponential Backoff
   - ถ้า Primary Channel ล้มเหลว → Fallback ไป Channel อื่น
   - บันทึก Failure Log

10. **Log Delivery Status / บันทึกสถานะการส่ง**
    - บันทึก: Sent / Delivered / Failed / Bounced
    - ใช้สำหรับ Analytics และ Troubleshooting

---

### 7. Recurring Event Flow / Flow เหตุการณ์ที่เกิดซ้ำ

```
┌─────────────────┐
│  Define         │
│  Recurrence     │
│  Pattern        │
│  (RRULE)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Parse RRULE    │
│  - FREQ         │
│    (DAILY/      │
│     WEEKLY/     │
│     MONTHLY/    │
│     YEARLY)     │
│  - INTERVAL     │
│  - BYDAY        │
│  - BYMONTHDAY   │
│  - UNTIL/COUNT  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Store Master   │
│  Event with     │
│  RRULE          │
│  (Single Record)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Occurrences    │
│  (Virtual       │
│   Expansion)    │
│  - On-demand    │
│  - Rolling      │
│    Window       │
│    (e.g. 90days)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Display in     │
│  Calendar View  │
│  (Day/Week/     │
│   Month)        │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────┐
│  User Edits an Occurrence   │
│                             │
│  ┌───────┐  ┌───────────┐  │
│  │Edit   │  │Edit All/  │  │
│  │This   │  │Future     │  │
│  │Only   │  │Events     │  │
│  └──┬────┘  └──┬────────┘  │
│     │          │            │
└─────┼──────────┼────────────┘
      │          │
      ▼          ▼
┌──────────┐ ┌──────────────┐
│Create    │ │Update Master │
│Exception │ │RRULE         │
│Record    │ │(Split if     │
│(EXDATE + │ │ editing      │
│ Override)│ │ future only) │
└──────────┘ └──────────────┘
      │          │
      └────┬─────┘
           │
           ▼
┌─────────────────┐
│  Recalculate    │
│  Occurrences    │
│  (Apply EXDATE  │
│   + Overrides)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify         │
│  Affected       │
│  Attendees      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Sync Updated   │
│  Series to      │
│  External Cal   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Define Recurrence Pattern / กำหนดรูปแบบการเกิดซ้ำ**
   - ผู้ใช้เลือกรูปแบบจาก UI: Daily, Weekly, Monthly, Yearly, Custom
   - UI แปลงเป็น RRULE (RFC 5545) อัตโนมัติ
   - ตัวอย่าง: `RRULE:FREQ=WEEKLY;BYDAY=MO,WE,FR;UNTIL=20261231T235959Z`

2. **Parse RRULE / แยกวิเคราะห์ RRULE**
   - FREQ: ความถี่ (DAILY/WEEKLY/MONTHLY/YEARLY)
   - INTERVAL: ช่วงห่าง (เช่น ทุก 2 สัปดาห์)
   - BYDAY: วันในสัปดาห์ (MO, TU, WE, TH, FR, SA, SU)
   - BYMONTHDAY: วันในเดือน (1-31)
   - UNTIL: วันสิ้นสุด / COUNT: จำนวนครั้ง

3. **Store Master Event / บันทึก Event หลัก**
   - เก็บเป็น Record เดียวพร้อม RRULE
   - ไม่สร้าง Record แยกสำหรับทุก Occurrence (ประหยัด Storage)
   - เก็บ DTSTART (วัน-เวลาเริ่มต้นครั้งแรก) + RRULE

4. **Generate Occurrences / สร้าง Occurrences**
   - **Virtual Expansion:** คำนวณ Occurrences แบบ On-demand เมื่อ Query
   - **Rolling Window:** สร้าง Occurrences ล่วงหน้า 90 วัน (Configurable)
   - ใช้ Library เช่น `rrule.js` หรือ `python-dateutil` สำหรับ Expansion
   - Apply EXDATE (วันที่ยกเว้น) และ Exception Records

5. **Display in Calendar View / แสดงในปฏิทิน**
   - แสดง Recurring Events ด้วย Icon พิเศษ (🔁)
   - Query Occurrences ตาม View Range (Day/Week/Month)
   - Lazy Load เมื่อ Navigate ไปเดือนถัดไป

6. **Edit Occurrence / แก้ไข Occurrence**
   - ถามผู้ใช้: **"This event only"** หรือ **"This and all future events"** หรือ **"All events"**
   - **This Only:** สร้าง Exception Record (EXDATE บน Master + Override Record แยก)
   - **All Future:** Split RRULE → ตัด Master เดิมที่วันที่เลือก + สร้าง Master ใหม่ด้วย RRULE ที่แก้ไข
   - **All Events:** อัปเดต Master RRULE / Details โดยตรง

7. **Recalculate Occurrences / คำนวณ Occurrences ใหม่**
   - Apply EXDATE List (วันที่ถูกลบ/แก้ไข)
   - Merge Override Records กับ Generated Occurrences
   - Invalidate Cache ของ Occurrence List

8. **Notify Affected Attendees / แจ้งผู้เข้าร่วมที่ได้รับผลกระทบ**
   - ถ้าแก้ "This Only" → แจ้งเฉพาะ Attendees ของ Occurrence นั้น
   - ถ้าแก้ "All" → แจ้งทุกคนที่เข้าร่วม Series
   - ส่ง Updated ICS พร้อม SEQUENCE ที่เพิ่มขึ้น

9. **Sync Updated Series / ซิงค์กับปฏิทินภายนอก**
   - ส่ง Updated RRULE ไปยัง External Calendars
   - ส่ง EXDATE สำหรับ Exception Dates
   - รองรับ Partial Update (ไม่ต้องส่งทั้ง Series ใหม่)

---

### 8. Resource / Room Booking Flow / Flow การจองทรัพยากร-ห้องประชุม

```
┌─────────────────┐
│  Browse         │
│  Resources      │
│  - Rooms        │
│  - Equipment    │
│  - Vehicles     │
│  - Desks        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Filter by      │
│  - Capacity     │
│  - Amenities    │
│  - Location     │
│  - Date/Time    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Resource │
│  Availability   │
│  (Calendar View)│
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Avail │  │Booked│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Show Alternative
   │              Resources / Times
   ▼
┌─────────────────┐
│  Select Time    │
│  Range          │
│  (Start - End)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Conflict       │
│  Detection      │
│  - Overlapping  │
│    Bookings     │
│  - Maintenance  │
│    Window       │
│  - Max Duration │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│No    │  │Has   │
│Confl.│  │Confl.│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Show Conflict Details
   │              Suggest Resolution
   ▼
┌─────────────────┐
│  Approval       │
│  Required?      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Auto  │  │Need  │
│Approve│ │Approv│
└──┬───┘  └──┬───┘
   │         │
   │         ▼
   │    ┌─────────────────┐
   │    │  Send Approval  │
   │    │  Request to     │
   │    │  Resource Admin │
   │    └────────┬────────┘
   │         │
   │    ┌────┴────┐
   │    │         │
   │    ▼         ▼
   │ ┌──────┐ ┌──────┐
   │ │Approv│ │Reject│
   │ └──┬───┘ └──┬───┘
   │    │         │
   │    │         └──► Notify Requester
   │    │              (Rejection Reason)
   ├────┘
   │
   ▼
┌─────────────────┐
│  Create         │
│  Resource       │
│  Booking        │
│  Record         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Block Resource │
│  Calendar       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send           │
│  Confirmation   │
│  + Calendar     │
│    Invite       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Schedule       │
│  Check-in       │
│  Reminder       │
│  (Auto-release  │
│   if no show)   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Browse Resources / เรียกดูทรัพยากร**
   - แสดงรายการทรัพยากร: ห้องประชุม, อุปกรณ์, ยานพาหนะ, โต๊ะ (Hot Desk)
   - แสดงรูปภาพ, ข้อมูลจำเพาะ, สิ่งอำนวยความสะดวก
   - แสดง Real-time Status: Available / In-use / Under Maintenance

2. **Filter Resources / กรองทรัพยากร**
   - Capacity: จำนวนที่นั่ง (เช่น ห้องรองรับ 10 คน)
   - Amenities: สิ่งอำนวยความสะดวก (โปรเจคเตอร์, Whiteboard, Video Conference)
   - Location: ตึก/ชั้น/โซน
   - Date/Time: ว่างในช่วงเวลาที่ต้องการ

3. **Check Resource Availability / ตรวจสอบเวลาว่างของทรัพยากร**
   - แสดง Calendar View ของทรัพยากร (Timeline / Gantt)
   - แสดง Booking ที่มีอยู่แล้ว (Block สีต่างๆ)
   - แสดงเวลาว่างที่สามารถจองได้

4. **Select Time Range / เลือกช่วงเวลา**
   - ผู้ใช้เลือก Start/End Time
   - รองรับ All-day Booking
   - รองรับ Multi-day Booking (เช่น ยืมอุปกรณ์ 3 วัน)

5. **Conflict Detection / ตรวจจับการจองซ้ำซ้อน**
   - ตรวจสอบ Overlapping Bookings ด้วย Range Query
   - ตรวจสอบ Maintenance Window (ช่วงซ่อมบำรุง)
   - ตรวจสอบ Maximum Duration (บางทรัพยากรจองได้ไม่เกิน X ชม.)
   - ตรวจสอบ Daily Booking Limit ต่อผู้ใช้

6. **Approval Process / กระบวนการอนุมัติ** (ถ้าจำเป็น)
   - ทรัพยากรบางประเภทต้องได้รับอนุมัติก่อน
   - ส่ง Approval Request ไปยัง Resource Admin
   - Admin Approve / Reject พร้อมเหตุผล
   - Auto-approve สำหรับ Booking ภายในเวลา Office Hours

7. **Create Resource Booking Record / สร้างรายการจองทรัพยากร**
   - บันทึก: Resource ID, User ID, Start/End Time (UTC), Purpose, Attendee Count
   - Status: `confirmed` (Auto-approve) หรือ `pending_approval`
   - สร้าง Booking Reference Number

8. **Block Resource Calendar / บล็อกปฏิทินทรัพยากร**
   - อัปเดต Resource Availability
   - แสดงใน Timeline View ทันที

9. **Send Confirmation / ส่งการยืนยัน**
   - ส่ง Email/Push Confirmation พร้อม Calendar Invite
   - แนบข้อมูลห้อง: สถานที่, Amenities, คำแนะนำการใช้
   - ส่ง QR Code สำหรับ Check-in (ถ้ามี)

10. **Schedule Check-in Reminder / ตั้งเวลาเตือน Check-in**
    - ส่ง Reminder ก่อนเวลา Booking
    - ถ้าไม่ Check-in ภายใน X นาที → Auto-release ทรัพยากร
    - คืน Slot กลับสู่ Available Pool

---

### 9. Waitlist Flow / Flow ระบบรายชื่อรอ

```
┌─────────────────┐
│  User Attempts  │
│  to Book        │
│  (Slot Full)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Offer Join     │
│  Waitlist       │
│  "Slot full.    │
│   Join waitlist │
│   for this time │
│   slot?"        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Join  │  │Skip  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Show Alternative
   │              Slots / End
   ▼
┌─────────────────┐
│  Add to         │
│  Waitlist       │
│  - Position #   │
│  - Slot Info    │
│  - User Info    │
│  - Priority     │
│  - Timestamp    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Confirm        │
│  Waitlist       │
│  Position       │
│  (Show #)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  ── Wait ──     │
│  Slot Opens     │
│  (Cancel/       │
│   Reschedule    │
│   by someone)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Identify Next  │
│  in Line        │
│  (By Priority   │
│   then FIFO)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify Next    │
│  Person         │
│  "Slot          │
│   available!    │
│   Claim within  │
│   X minutes"    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Claim │  │Expire│
│(Book)│  │/ Skip│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Notify Next Person
   │              in Waitlist
   │              (Loop until filled
   │               or list empty)
   ▼
┌─────────────────┐
│  Auto-Book or   │
│  Confirm        │
│  Booking        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Remove from    │
│  Waitlist       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Booking   │
│  Confirmation   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify         │
│  Remaining      │
│  Waitlist       │
│  (Position      │
│   Updated)      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Slot Full / Slot เต็ม**
   - ผู้ใช้พยายามจอง Slot ที่เต็มแล้ว
   - ระบบแสดงข้อความ: "Slot เต็มแล้ว ต้องการเข้าร่วม Waitlist หรือไม่?"
   - แสดงจำนวนคนใน Waitlist ปัจจุบัน

2. **Join Waitlist / เข้าร่วม Waitlist**
   - บันทึกข้อมูล: User ID, Slot Reference, Position Number, Timestamp
   - Priority: กำหนดตามประเภทสมาชิก (VIP / Premium / Regular)
   - FIFO ภายใน Priority เดียวกัน

3. **Confirm Waitlist Position / ยืนยันตำแหน่งใน Waitlist**
   - แสดง Position Number (เช่น "คุณอยู่อันดับที่ 3")
   - แสดง Estimated Wait Time (ถ้าคำนวณได้)
   - ส่ง Email/Push ยืนยันการเข้า Waitlist

4. **Slot Opens / Slot ว่างลง**
   - เกิดจาก Cancellation หรือ Reschedule ของผู้จองเดิม
   - System Event Trigger อัตโนมัติ

5. **Identify Next in Line / ระบุคนถัดไปในคิว**
   - เรียงตาม Priority (สูง → ต่ำ) จากนั้นตาม Timestamp (เก่า → ใหม่)
   - ข้ามคนที่ Cancel ออกจาก Waitlist แล้ว

6. **Notify Next Person / แจ้งคนถัดไป**
   - ส่ง Push + Email + SMS ทันที
   - ข้อความ: "Slot ว่างแล้ว! กรุณายืนยันภายใน X นาที"
   - กำหนด Claim Timeout (เช่น 30 นาที)

7. **Claim or Expire / ยืนยันหรือหมดเวลา**
   - **Claim:** ผู้ใช้คลิกยืนยัน → ดำเนินการจอง
   - **Expire/Skip:** หมดเวลา หรือ ผู้ใช้ปฏิเสธ → แจ้งคนถัดไปในคิว
   - วนซ้ำจนกว่า Slot จะถูกจอง หรือ Waitlist หมด

8. **Auto-Book / Confirm Booking / จองอัตโนมัติ**
   - ถ้าตั้งค่า Auto-Book → จองทันทีเมื่อ Slot ว่าง (ไม่ต้องรอ Claim)
   - ถ้าตั้งค่า Manual Claim → รอผู้ใช้ยืนยันก่อน

9. **Remove from Waitlist / ลบออกจาก Waitlist**
   - ลบผู้ใช้ที่จองสำเร็จออกจาก Waitlist
   - อัปเดต Position Number ของคนที่เหลือ

10. **Send Booking Confirmation / ส่งการยืนยันการจอง**
    - ส่ง Confirmation เหมือนการจองปกติ
    - ระบุว่ามาจาก Waitlist

11. **Notify Remaining Waitlist / แจ้ง Waitlist ที่เหลือ**
    - อัปเดต Position Number ใหม่
    - แจ้งผู้ที่ขยับตำแหน่ง

---

### 10. Multi-Timezone Flow / Flow การจัดการหลาย Timezone

```
┌─────────────────┐
│  Detect User    │
│  Timezone       │
│  - Browser      │
│    (Intl API)   │
│  - User Profile │
│  - IP Geoloc    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  User Creates   │
│  Event          │
│  (Local Time    │
│   Input)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Convert to UTC │
│  for Storage    │
│  + Store IANA   │
│  Timezone ID    │
│  (e.g. Asia/    │
│   Bangkok)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Store in DB    │
│  - start_utc    │
│  - end_utc      │
│  - timezone     │
│  - rrule (UTC)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Display Event  │
│  to Each User   │
│  in Their       │
│  Local Timezone │
└────────┬────────┘
         │
    ┌────┴─────────────┐
    │         │        │
    ▼         ▼        ▼
┌──────┐ ┌──────┐ ┌──────┐
│User A│ │User B│ │User C│
│UTC+7 │ │UTC-5 │ │UTC+9 │
│15:00 │ │03:00 │ │17:00 │
│(BKK) │ │(NYC) │ │(TYO) │
└──────┘ └──────┘ └──────┘
    │         │        │
    └────┬────┘────────┘
         │
         ▼
┌─────────────────┐
│  Cross-TZ       │
│  Scheduling     │
│  (Find Common   │
│   Free Time)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Handle DST     │
│  (Daylight      │
│   Saving Time)  │
│  Transitions    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Reminder in    │
│  User's Local   │
│  Time           │
│  (Pre-computed  │
│   UTC Trigger)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calendar Sync  │
│  (UTC → Local   │
│   on External   │
│   Calendar)     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Detect User Timezone / ตรวจจับ Timezone ของผู้ใช้**
   - ลำดับความสำคัญ: User Profile Setting → Browser `Intl.DateTimeFormat().resolvedOptions().timeZone` → IP Geolocation
   - เก็บเป็น IANA Timezone ID (เช่น `Asia/Bangkok`, `America/New_York`)
   - ไม่เก็บเป็น UTC Offset (เพราะ Offset เปลี่ยนตาม DST)

2. **User Creates Event in Local Time / ผู้ใช้สร้าง Event ในเวลาท้องถิ่น**
   - UI รับ Input เป็น Local Time ของผู้ใช้
   - แสดง Timezone ปัจจุบันของผู้ใช้ให้เห็น
   - ผู้ใช้สามารถเปลี่ยน Timezone ของ Event ได้ (กรณีนัดในเมืองอื่น)

3. **Convert to UTC for Storage / แปลงเป็น UTC ก่อนบันทึก**
   - ใช้ Library เช่น `luxon`, `date-fns-tz`, `pytz` สำหรับ Conversion
   - เก็บ UTC Timestamp + IANA Timezone ID คู่กันเสมอ
   - คำนวณ DST Offset ณ เวลาที่ Event เกิดขึ้น (ไม่ใช่เวลาปัจจุบัน)

4. **Store in Database / บันทึกลง Database**
   - `start_utc`: TIMESTAMP WITH TIME ZONE (UTC)
   - `end_utc`: TIMESTAMP WITH TIME ZONE (UTC)
   - `timezone`: VARCHAR (IANA Timezone ID ของ Organizer)
   - RRULE: เก็บเป็น UTC-based

5. **Display in User's Local Timezone / แสดงผลในเวลาท้องถิ่นของผู้ใช้**
   - แปลง UTC → Local Time ของผู้ดู
   - ผู้ใช้ในแต่ละ Timezone เห็นเวลาต่างกัน
   - ตัวอย่าง: Meeting 08:00 UTC → Bangkok 15:00, New York 03:00, Tokyo 17:00

6. **Cross-Timezone Scheduling / การนัดข้าม Timezone**
   - แสดง Overlay ของ Working Hours ทุกคน (แปลงเป็น UTC)
   - หา Common Available Window ที่ทุกคนว่างและอยู่ใน Working Hours
   - Highlight เวลาที่ "ไม่สะดวก" (นอก Working Hours) สำหรับแต่ละ Timezone
   - แนะนำ Slot ที่เหมาะสมที่สุด

7. **Handle DST Transitions / จัดการการเปลี่ยน DST**
   - เมื่อ DST เปลี่ยน: Recurring Event ที่ "ทุกวันจันทร์ 10:00" ต้องคงเวลา Local ไว้
   - ใช้ IANA Timezone Database (tz) ที่อัปเดตล่าสุด
   - Wall Time Semantics: "10:00 AM Bangkok time" คงที่ แม้ UTC Offset เปลี่ยน
   - แจ้งเตือนผู้ใช้เมื่อ Event อาจได้รับผลกระทบจาก DST Change

8. **Reminder in User's Local Time / แจ้งเตือนในเวลาท้องถิ่น**
   - คำนวณ Reminder Trigger Time เป็น UTC
   - แสดงเวลาในเนื้อหา Reminder เป็น Local Time ของผู้รับ
   - คำนึงถึง DST ที่อาจเปลี่ยนระหว่างวันที่สร้าง Reminder กับวันที่ Event

9. **Calendar Sync / ซิงค์ปฏิทิน**
   - ส่ง UTC ไปยัง External Calendar
   - External Calendar แสดงเป็น Local Time ของผู้ใช้อัตโนมัติ
   - ใส่ VTIMEZONE Component ใน ICS File

---

## 📝 Notes / หมายเหตุ

### Best Practices / แนวทางปฏิบัติที่ดี

- **UTC Everywhere:** เก็บเวลาทั้งหมดเป็น UTC ใน Database แปลงเป็น Local Time เฉพาะตอนแสดงผล
- **IANA Timezone ID:** ใช้ IANA Timezone ID (เช่น `Asia/Bangkok`) แทน UTC Offset (เช่น `+07:00`) เพราะ Offset เปลี่ยนตาม DST
- **Idempotent Operations:** การจอง, เลื่อน, ยกเลิก ต้อง Idempotent (ทำซ้ำได้โดยไม่เกิดผลข้างเคียง)
- **Optimistic Locking:** ใช้ Optimistic Lock ป้องกัน Double Booking แทน Pessimistic Lock (ดีกว่าสำหรับ Read-heavy Workload)
- **Event Sourcing:** พิจารณาใช้ Event Sourcing สำหรับ Booking History (สร้าง, เลื่อน, ยกเลิก) เพื่อ Audit Trail ที่สมบูรณ์
- **RFC 5545 Compliance:** ใช้มาตรฐาน iCalendar (RFC 5545) สำหรับ RRULE, EXDATE, VTIMEZONE เพื่อความเข้ากันได้กับ Calendar Clients ทั่วไป
- **Graceful Degradation:** ถ้า External Calendar Sync ล้มเหลว ระบบภายในต้องทำงานได้ปกติ
- **User Consent:** ขอ Permission ก่อนส่ง Reminder ทุกครั้ง ให้ผู้ใช้ควบคุมช่องทางและความถี่

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- **Availability Query:** ใช้ Range Query + Index บน `(provider_id, start_utc, end_utc)` สำหรับ Slot Lookup
- **Recurring Event Expansion:** ใช้ Virtual Expansion (คำนวณ On-demand) แทนการ Materialize ทุก Occurrence เพื่อลด Storage
- **Caching:** Cache Availability ของ Popular Providers (Invalidate เมื่อมีการจองใหม่/ยกเลิก)
- **Database Indexes:** Composite Index บน `(resource_id, start_utc, end_utc)` สำหรับ Conflict Detection
- **Connection Pooling:** ใช้ Connection Pool สำหรับ Database Connections
- **Rate Limiting:** จำกัด Booking API Requests ต่อ User (ป้องกัน Bot Booking)
- **Bulk Operations:** ใช้ Batch Insert/Update สำหรับ Recurring Event Occurrences ที่ต้อง Materialize
- **Calendar Sync Queue:** ใช้ Message Queue สำหรับ External Calendar Sync (Async, ไม่ Block User)
- **Pagination:** ใช้ Cursor-based Pagination สำหรับ Event List / Booking History
- **Reminder Queue:** ใช้ Delayed Job Queue (BullMQ/SQS) สำหรับ Scheduled Reminders แทน Polling

### Integration with Google Calendar / Outlook / การเชื่อมต่อกับ Google Calendar และ Outlook

| Platform | Protocol | API | Use Case |
| --- | --- | --- | --- |
| Google Calendar | OAuth 2.0 + REST | Google Calendar API v3 | CRUD Events, Free/Busy Query, Push Notification (Webhook) |
| Microsoft Outlook | OAuth 2.0 + REST | Microsoft Graph API | CRUD Events, Free/Busy, Change Notification (Subscription) |
| Apple Calendar | CalDAV (RFC 4791) | CalDAV Protocol | CRUD Events, Free/Busy, Two-way Sync |
| Generic Calendar | iCalendar (RFC 5545) | .ics File / CalDAV | Import/Export Events, Email Invitations |

**Sync Strategy:**
- **Two-way Sync:** ระบบ ↔ External Calendar (ใช้ Webhook / Push Notification เพื่อรับ Change)
- **Conflict Resolution:** Last-write-wins หรือ Prompt User เมื่อมี Conflict
- **Sync Frequency:** Real-time ผ่าน Webhook + Full Sync ทุก 15 นาทีเป็น Fallback
- **Token Management:** เก็บ OAuth Refresh Token อย่างปลอดภัย (Encrypted), Auto-refresh เมื่อ Access Token หมดอายุ
- **Scope Minimization:** ขอเฉพาะ Scope ที่จำเป็น (เช่น `calendar.events` ไม่ใช่ `calendar` ทั้งหมด)

### Security Considerations / ข้อควรพิจารณาด้านความปลอดภัย

- **Authentication & Authorization:** ทุก API ต้องผ่าน JWT Verification, ตรวจสอบ Ownership ก่อนแก้ไข/ยกเลิก Booking
- **Data Privacy:** ข้อมูล Booking อาจมี Personal Data → เข้ารหัส At-rest, ปฏิบัติตาม GDPR/PDPA
- **Rate Limiting:** จำกัด Booking Creation Rate ต่อ User / IP เพื่อป้องกัน Abuse
- **Input Validation:** Validate ทุก Input (Date Range ต้องอยู่ในอนาคต, Duration ต้อง > 0)
- **IDOR Prevention:** ตรวจสอบ Authorization ว่าผู้ใช้มีสิทธิ์เข้าถึง Booking/Event นี้หรือไม่
- **Booking Link Security:** Public Booking Link ไม่ควรเปิดเผย Provider's Personal Calendar
- **OAuth Token Security:** เก็บ External Calendar OAuth Token ด้วย Encryption, ไม่ Expose ผ่าน API
- **Webhook Validation:** Validate Incoming Webhooks จาก Google/Outlook ด้วย Signature Verification
- **Audit Log:** บันทึก Action ทั้งหมด (Create, Update, Cancel, Reschedule) พร้อม Actor, Timestamp, IP

### Error Handling Strategy / กลยุทธ์การจัดการข้อผิดพลาด

- **Retry with Exponential Backoff:** สำหรับ External Calendar Sync ที่ล้มเหลว (1s → 2s → 4s → 8s, Max 5 Retries)
- **Dead Letter Queue:** Sync/Reminder Jobs ที่ Retry หมดแล้ว → เข้า DLQ สำหรับ Manual Review
- **Circuit Breaker:** ถ้า External Calendar API Error > 50% ภายใน 1 นาที → หยุด Sync ชั่วคราว
- **Graceful Timeout:** กำหนด Timeout สำหรับทุก External Call (Calendar API: 10s, Notification: 5s)
- **Conflict Resolution:** Double Booking Conflict → Reject Late Booking + แจ้ง User ทันที
- **Stale Cache Handling:** ถ้า Availability Cache เก่าเกินไป → Invalidate + Re-fetch จาก Database

### Monitoring Metrics / เมตริกสำหรับตรวจสอบ

| Metric | คำอธิบาย | Alert Threshold |
| --- | --- | --- |
| Booking Success Rate | อัตราการจองสำเร็จ | < 95% |
| Double Booking Rate | อัตราการจองซ้ำซ้อน | > 0% (ต้องเป็น 0) |
| Availability Query Latency (p99) | เวลาตอบสนองของ Availability API | > 500ms |
| Calendar Sync Latency | เวลาตั้งแต่ Event Change ถึง External Sync สำเร็จ | > 30s |
| Reminder Delivery Rate | อัตราการส่ง Reminder สำเร็จ | < 98% |
| Waitlist Conversion Rate | อัตราการจองสำเร็จจาก Waitlist | Tracking only |
| Cancellation Rate | อัตราการยกเลิก | > 20% (ตรวจสอบสาเหตุ) |
| No-show Rate | อัตราการไม่มาตามนัด | > 10% |

---

**Last Updated:** February 24, 2026
