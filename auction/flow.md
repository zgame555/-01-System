# Auction System Flow / Flow ระบบประมูล

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบประมูล (Auction) ครอบคลุมกระบวนการตั้งแต่การลงรายการสินค้า การเสนอราคา Auto-Bid/Proxy Bid ระบบนับถอยหลัง การชนะและชำระเงิน ราคาขั้นต่ำ (Reserve Price) Dutch Auction ไปจนถึง Auction Analytics

---

## 🔄 Core Flows / Flow หลัก

### 1. Item Listing Flow / Flow การลงรายการสินค้าประมูล

```
┌─────────────────┐
│  Seller         │
│  Registration   │
│  & Verification │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Auction │
│  Listing        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Upload Photos  │
│  & Description  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Auction    │
│  Parameters     │
│  (Start/Reserve/│
│   Duration)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Auction │
│  Type           │
└────────┬────────┘
         │
    ┌────┼────────┐
    │    │        │
    ▼    ▼        ▼
┌────┐┌─────┐┌──────┐
│Eng ││Dutch││Sealed│
│lish││     ││Bid   │
└──┬─┘└──┬──┘└──┬───┘
   │     │      │
   └──┬──┴──────┘
      │
      ▼
┌─────────────────┐
│  Review &       │
│  Approve        │
│  Listing        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Appr. │  │Reject│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Return for Revision
   │
   ▼
┌─────────────────┐
│  Schedule /     │
│  Go Live        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Seller Registration & Verification / ลงทะเบียนและยืนยันตัวตนผู้ขาย**
   - ยืนยันตัวตนด้วยบัตรประชาชน
   - ตรวจสอบ Seller Rating (ถ้าเป็น Returning Seller)
   - วาง Deposit / Listing Fee (ถ้ามี)
   - ยอมรับเงื่อนไขการประมูล

2. **Create Auction Listing / สร้างรายการประมูล**
   - กรอกชื่อสินค้า
   - เลือกหมวดหมู่
   - กำหนดสภาพสินค้า (New / Used / Refurbished)
   - กำหนดวิธีจัดส่งและค่าจัดส่ง

3. **Upload Photos & Description / อัปโหลดรูปและคำอธิบาย**
   - อัปโหลดรูปภาพ (ขั้นต่ำ 3 รูป)
   - เขียนคำอธิบายละเอียด
   - ระบุข้อบกพร่อง (ถ้ามี)
   - อัปโหลดวิดีโอ (ไม่บังคับ)

4. **Set Auction Parameters / กำหนดพารามิเตอร์ประมูล**
   - **Starting Price**: ราคาเริ่มต้น
   - **Reserve Price**: ราคาขั้นต่ำที่ยอมขาย (ซ่อนจากผู้ซื้อ)
   - **Buy It Now Price**: ราคาซื้อทันที (ไม่บังคับ)
   - **Bid Increment**: ขั้นต่ำของการเพิ่มราคา
   - **Duration**: ระยะเวลาประมูล (1, 3, 5, 7, 10 วัน)
   - **Start Time**: เริ่มทันทีหรือตั้งเวลา

5. **Select Auction Type / เลือกประเภทการประมูล**
   - **English Auction**: ราคาเพิ่มขึ้น, ผู้เสนอสูงสุดชนะ
   - **Dutch Auction**: ราคาลดลง, ผู้ซื้อคนแรกชนะ
   - **Sealed Bid**: เสนอราคาปิดผนึก, เปิดพร้อมกัน

6. **Review & Approve Listing / ตรวจสอบและอนุมัติ**
   - ตรวจสอบเนื้อหาไม่ผิดกฎหมาย
   - ตรวจสอบ Prohibited Items
   - ตรวจสอบรูปภาพคุณภาพ
   - ตรวจสอบ Copyright Issues

7. **Schedule / Go Live / ตั้งเวลาหรือเริ่มประมูล**
   - เผยแพร่ Listing
   - เริ่ม Countdown Timer
   - แจ้ง Watchlist Users
   - แสดงบน Featured/Category Page

---

### 2. Bidding Flow / Flow การเสนอราคา

```
┌─────────────────┐
│  Bidder Views   │
│  Auction        │
│  Listing        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify Bidder  │
│  Eligibility    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Elig. │  │Not   │
│      │  │Elig. │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Show Requirements
   │
   ▼
┌─────────────────┐
│  Enter Bid      │
│  Amount         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate Bid   │
│  (≥ Current +   │
│   Increment)    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Show Min Bid Required
   │
   ▼
┌─────────────────┐
│  Place Bid      │
│  (Atomic Lock)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Current │
│  Price &        │
│  Bid History    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify         │
│  Outbid Users   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Bidder Views Auction Listing / ผู้เสนอราคาดูรายการประมูล**
   - ดูรายละเอียดสินค้า
   - ดูราคาปัจจุบัน (Current Bid)
   - ดู Bid History
   - ดูเวลาคงเหลือ

2. **Verify Bidder Eligibility / ตรวจสอบคุณสมบัติผู้เสนอราคา**
   - ตรวจสอบว่าลงทะเบียนแล้ว
   - ตรวจสอบว่าไม่ถูก Ban/Suspended
   - ตรวจสอบว่าวาง Deposit/Payment Method ไว้แล้ว
   - ตรวจสอบว่าไม่ใช่ Seller เอง (Shill Bidding Prevention)

3. **Enter Bid Amount / กรอกจำนวนเงินเสนอ**
   - แสดง Minimum Bid (Current + Increment)
   - ให้กรอก Custom Amount (≥ Minimum)
   - แสดง Quick Bid Buttons (Min, +100, +500, +1000)
   - ยืนยันก่อนส่ง Bid

4. **Validate Bid / ตรวจสอบ Bid**
   - Bid ≥ Current Price + Minimum Increment
   - Bidder ≠ Current Top Bidder (ไม่ต้อง Bid แข่งตัวเอง)
   - ตรวจสอบ Auction ยังไม่หมดเวลา
   - ตรวจสอบ Daily Bid Limit (ถ้ามี)

5. **Place Bid / วาง Bid**
   - ใช้ Atomic Lock ป้องกัน Race Condition
   - บันทึก Bid ในระบบ (Bidder ID, Amount, Timestamp)
   - Pre-authorize Payment (Hold เงิน)
   - Release Hold ของ Previous Top Bidder

6. **Update Current Price & Bid History / อัปเดตราคาปัจจุบันและประวัติ Bid**
   - อัปเดตราคาปัจจุบัน
   - อัปเดต Bid Count
   - บันทึกใน Bid History
   - แสดง Real-time บนหน้า Auction (WebSocket)

7. **Notify Outbid Users / แจ้งเตือนผู้ที่ถูกเสนอราคาสูงกว่า**
   - ส่ง Push Notification
   - ส่ง Email แจ้ง "You've been outbid"
   - แสดง "Outbid" Badge ใน Dashboard
   - แนะนำให้ตั้ง Auto-Bid

---

### 3. Auto-Bid / Proxy Bid Flow / Flow การเสนอราคาอัตโนมัติ

```
┌─────────────────┐
│  Bidder Sets    │
│  Maximum Bid    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  System Places  │
│  Minimum Bid    │
│  on Behalf      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  New Bid        │
│  Received from  │
│  Another User   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Auto-Bid │
│  Max vs New Bid │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Max > │  │Max ≤ │
│New   │  │New   │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Auto-Bid Exhausted
   │              Notify Bidder
   │
   ▼
┌─────────────────┐
│  Auto-Place     │
│  New + Increment│
│  (or Max if     │
│   close)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Price   │
│  & Continue     │
│  Monitoring     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Bidder Sets Maximum Bid / ผู้เสนอราคากำหนดราคาสูงสุด**
   - กรอกจำนวนเงินสูงสุดที่ยอมจ่าย
   - ระบบไม่เปิดเผย Maximum ให้คนอื่นเห็น
   - ยืนยันและ Pre-authorize จำนวนเงินสูงสุด
   - สามารถแก้ไข Maximum ได้ (เพิ่มอย่างเดียว)

2. **System Places Minimum Bid / ระบบวาง Bid ขั้นต่ำแทน**
   - วาง Bid = Current Price + Minimum Increment
   - ไม่วาง Bid = Maximum ทันที (ประหยัดเงินให้ผู้เสนอ)
   - แสดงเป็น "Auto-Bid Active" ใน Dashboard

3. **New Bid Received / มี Bid ใหม่เข้ามา**
   - ผู้เสนอรายอื่นเสนอราคาใหม่
   - ระบบตรวจสอบ Auto-Bid ที่ Active ทั้งหมด
   - เปรียบเทียบ New Bid กับ Maximum ของ Auto-Bidders

4. **Check Auto-Bid Max vs New Bid / เปรียบเทียบ Max กับ Bid ใหม่**
   - **Max > New Bid**: ระบบ Auto-Place Bid สูงกว่า (New + Increment)
   - **Max ≤ New Bid**: Auto-Bid หมด → แจ้งเตือนผู้ตั้ง Auto-Bid

5. **Auto-Place New Bid / ระบบวาง Bid ใหม่อัตโนมัติ**
   - วาง Bid = New Bid + Minimum Increment (ถ้า Max พอ)
   - ถ้า Max อยู่ระหว่าง New Bid กับ New + Increment → วาง Bid = Max
   - ถ้ามี 2 Auto-Bidders แข่งกัน → วิ่งจนคนใดคนหนึ่งหมด

6. **Continue Monitoring / ติดตามต่อ**
   - ระบบเฝ้าดูจนกว่า Auction จบ
   - แจ้งเตือนเมื่อใกล้หมด Max (เช่น เหลือ 10%)
   - แจ้งเตือนเมื่อ Auto-Bid ถูก Outbid

---

### 4. Auction Timer / Countdown Flow / Flow ระบบนับถอยหลัง

```
┌─────────────────┐
│  Auction Starts │
│  Timer Begins   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Display        │
│  Countdown      │
│  (Real-time)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Approaching    │
│  End            │
│  (< 5 minutes)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Bid Received   │
│  in Final       │
│  Minutes?       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Yes   │  │No    │
└──┬───┘  └──┬───┘
   │         │
   │         └──► End at Original Time
   │
   ▼
┌─────────────────┐
│  Anti-Sniping   │
│  Extension      │
│  (+2-5 min)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Continue Until │
│  No New Bids    │
│  in Extension   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auction        │
│  ENDS           │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Auction Starts / Timer Begins / เริ่มประมูลและตั้งเวลา**
   - บันทึก Start Time (UTC)
   - คำนวณ End Time
   - เริ่ม Countdown Timer (Server-Side)
   - Sync เวลากับ Client (NTP-Based)

2. **Display Countdown / แสดงเวลานับถอยหลัง**
   - แสดง Days:Hours:Minutes:Seconds
   - อัปเดตแบบ Real-time (WebSocket)
   - แสดงสี-แตกต่างตามเวลาเหลือ (เขียว → เหลือง → แดง)
   - แจ้ง "Ending Soon" เมื่อเหลือ < 1 ชม.

3. **Approaching End / ใกล้จบ**
   - ส่ง Notification ถึง Watchers "Auction ending in 5 min"
   - เน้น UI (Flashing Timer, Urgent Color)
   - แสดงจำนวน Active Bidders

4. **Anti-Sniping Extension / ขยายเวลากัน Sniping**
   - ถ้ามี Bid ใน Last 2-5 minutes → ขยายเวลาอีก 2-5 นาที
   - ป้องกันการ Snipe (เสนอราคาวินาทีสุดท้าย)
   - กำหนด Maximum Extensions (เช่น สูงสุด 5 ครั้ง)
   - แจ้งเตือนทุกคนว่าเวลาถูกขยาย

5. **Continue Until No New Bids / ต่อจนไม่มี Bid ใหม่**
   - ถ้ามี Bid ใน Extension Period → ขยายอีก
   - ถ้าไม่มี Bid ใหม่ใน Extension Period → จบ
   - ป้องกัน Infinite Extension ด้วย Max Extension Cap

6. **Auction ENDS / จบการประมูล**
   - Lock Auction (ไม่รับ Bid เพิ่ม)
   - ระบุ Winning Bid
   - ตรวจสอบ Reserve Price (ถ้ามี)
   - เริ่มกระบวนการ Post-Auction

---

### 5. Winning & Payment Flow / Flow การชนะและชำระเงิน

```
┌─────────────────┐
│  Auction Ends   │
│  Winner         │
│  Determined     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Reserve  │
│  Price Met?     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Met   │  │Not   │
│      │  │Met   │
└──┬───┘  └──┬───┘
   │         │
   │         └──► No Sale / Offer to Seller
   │
   ▼
┌─────────────────┐
│  Notify Winner  │
│  & Seller       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Winner Makes   │
│  Payment        │
│  (within 48h)   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Paid  │  │Not   │
│      │  │Paid  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Remind ► Strike ► Offer to 2nd
   │
   ▼
┌─────────────────┐
│  Hold in Escrow │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Seller Ships   │
│  Item           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Buyer Confirms │
│  Receipt        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Release        │
│  Payment to     │
│  Seller         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Auction Ends / Winner Determined / จบประมูล ระบุผู้ชนะ**
   - ล็อคราคาสุดท้าย
   - ระบุ Highest Bidder เป็น Winner
   - บันทึก Winning Bid Amount

2. **Check Reserve Price Met / ตรวจสอบถึง Reserve Price หรือไม่**
   - **Reserve Met**: ดำเนินการขาย
   - **Reserve Not Met**: ไม่ขาย → เสนอให้ Seller ตัดสินใจ (ขายในราคาที่ได้ หรือ Relist)

3. **Notify Winner & Seller / แจ้งเตือนผู้ชนะและผู้ขาย**
   - ส่ง Email "Congratulations! You Won"
   - ส่งรายละเอียดการชำระเงิน
   - แจ้ง Seller ให้เตรียมจัดส่ง
   - กำหนด Payment Deadline (48 ชม.)

4. **Winner Makes Payment / ผู้ชนะชำระเงิน**
   - ชำระผ่าน Credit Card / Bank Transfer / E-Wallet
   - Capture Pre-authorized Amount (ถ้า Hold ไว้แล้ว)
   - ออกใบเสร็จ
   - ถ้าไม่ชำระภายในกำหนด → Strike + เสนอให้ 2nd Highest Bidder

5. **Hold in Escrow / เก็บเงินใน Escrow**
   - เงินเข้า Escrow Account
   - ไม่ปล่อยเงินจนกว่า Buyer จะยืนยันรับของ
   - กำหนด Escrow Period (เช่น 7 วัน)

6. **Seller Ships Item / ผู้ขายจัดส่งสินค้า**
   - ผู้ขายจัดส่งภายในกำหนด (3-5 วัน)
   - อัปโหลด Tracking Number
   - ส่ง Tracking Info ให้ Buyer
   - ถ้าไม่จัดส่งทันเวลา → Strike + Refund

7. **Buyer Confirms Receipt / ผู้ซื้อยืนยันรับของ**
   - ตรวจสอบสินค้าตรงตามรายละเอียด
   - กด "Confirm Receipt"
   - ถ้ามีปัญหา → เปิด Dispute
   - Auto-Confirm หลัง 7 วัน (ถ้า Buyer ไม่กดอะไร)

8. **Release Payment to Seller / ปล่อยเงินให้ผู้ขาย**
   - โอนเงินจาก Escrow ให้ Seller
   - หักค่าธรรมเนียมแพลตฟอร์ม
   - ออกรายงานการเงิน
   - ให้ Rating/Review ซึ่งกันและกัน

---

### 6. Reserve Price Flow / Flow ราคาขั้นต่ำ

```
┌─────────────────┐
│  Seller Sets    │
│  Reserve Price  │
│  (Hidden)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auction Runs   │
│  Normally       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Display        │
│  "Reserve Not   │
│   Yet Met"      │
│  Badge          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Bid ≥ Reserve? │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Yes   │  │No    │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Continue showing badge
   │
   ▼
┌─────────────────┐
│  Display        │
│  "Reserve Met!" │
│  Badge          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auction End    │
│  Decision       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Met ► │  │Not   │
│Sale  │  │Met ► │
│      │  │No Sale│
└──────┘  └──────┘
```

**ขั้นตอนการทำงาน:**

1. **Seller Sets Reserve Price / ผู้ขายกำหนด Reserve Price**
   - ราคาขั้นต่ำที่ผู้ขายยอมขาย
   - ซ่อนจาก Bidders (ไม่แสดงจำนวนเงิน)
   - Reserve ≥ Starting Price
   - คิดค่าธรรมเนียม Reserve (บางแพลตฟอร์ม)

2. **Auction Runs Normally / ดำเนินการประมูลตามปกติ**
   - Bidders เสนอราคาได้ตามปกติ
   - ราคาเพิ่มขึ้นตาม Bid

3. **Display "Reserve Not Yet Met" / แสดงสถานะ Reserve**
   - แสดง Badge "Reserve Not Met" ให้ Bidders ทราบ
   - ไม่เปิดเผยว่า Reserve เท่าไร
   - ให้ Bidders ตัดสินใจว่าจะ Bid ต่อหรือไม่

4. **Bid ≥ Reserve / Bid ถึง Reserve**
   - เมื่อ Bid ≥ Reserve → เปลี่ยน Badge เป็น "Reserve Met!"
   - แจ้ง Seller ว่าถึง Reserve แล้ว
   - ดำเนินการประมูลต่อ (ราคาอาจสูงกว่า Reserve)

5. **Auction End Decision / ตัดสินใจเมื่อจบประมูล**
   - **Reserve Met**: ดำเนินการขายตามปกติ
   - **Reserve Not Met**: ไม่ขาย → Seller เลือก Accept/Decline/Relist

---

### 7. Dutch Auction Flow / Flow การประมูลแบบ Dutch

```
┌─────────────────┐
│  Seller Sets    │
│  Starting Price │
│  (HIGH)         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Price      │
│  Decrement      │
│  Rules          │
│  (Amount/Time)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Floor      │
│  Price          │
│  (Minimum)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auction Starts │
│  Price Drops    │
│  Gradually      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Display        │
│  Current Price  │
│  (Declining)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Buyer Clicks   │
│  "Buy Now"?     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Yes   │  │No    │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Continue Price Drop
   │              (Until Floor or Buyer)
   │
   ▼
┌─────────────────┐
│  Sale at        │
│  Current Price  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Seller Sets Starting Price / ผู้ขายกำหนดราคาเริ่มต้น (สูง)**
   - ราคาเริ่มต้นสูงกว่ามูลค่าตลาด
   - เป็นจุดเริ่มต้นที่ราคาจะค่อยๆ ลดลง

2. **Set Price Decrement Rules / กำหนดกฎการลดราคา**
   - ลดทุก X นาที/ชั่วโมง (เช่น ลด 100 บาท ทุก 10 นาที)
   - หรือลด X% ทุกรอบ
   - กำหนด Decrement Schedule (Linear / Exponential)

3. **Set Floor Price / กำหนดราคาพื้น**
   - ราคาต่ำสุดที่ยอมขาย
   - ถ้าถึง Floor แล้วไม่มีคนซื้อ → Auction จบ (No Sale)

4. **Auction Starts / Price Drops / เริ่มประมูลและราคาลดลง**
   - ราคาลดลงตาม Schedule ที่กำหนด
   - แสดง Current Price แบบ Real-time
   - แสดง Next Price Drop Countdown
   - สร้างความตื่นเต้น (FOMO)

5. **Buyer Clicks "Buy Now" / ผู้ซื้อกด "ซื้อเลย"**
   - ผู้ซื้อคนแรกที่กด "Buy Now" ชนะ
   - ไม่มีการแข่ง Bid (First Come, First Served)
   - ล็อค Price ณ จุดที่กด
   - ดำเนินการชำระเงินทันที

6. **Sale at Current Price / ขายในราคาปัจจุบัน**
   - บันทึก Final Price
   - ดำเนินการ Payment Flow
   - แจ้ง Seller
   - กรณีมีหลายชิ้น (Multi-unit Dutch) → ขายต่อจนหมด

---

### 8. Auction Analytics Flow / Flow การวิเคราะห์ข้อมูลการประมูล

```
┌─────────────────┐
│  Collect        │
│  Auction Data   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Key Metrics    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Bidder         │
│  Behavior       │
│  Analysis       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Price          │
│  Discovery      │
│  Analysis       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Fraud          │
│  Detection      │
│  Analysis       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Reports &      │
│  Dashboards     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Collect Auction Data / รวบรวมข้อมูลการประมูล**
   - รวบรวม Bid History ทุกรายการ
   - รวบรวม Auction Outcome (Sold/Not Sold)
   - รวบรวม User Behavior (Views, Watches, Bids)
   - รวบรวม Payment & Fulfillment Data

2. **Calculate Key Metrics / คำนวณตัวชี้วัดหลัก**
   - **Sell-Through Rate**: % ที่ขายได้ / ทั้งหมดที่ลง
   - **Average Final Price / Starting Price Ratio**
   - **Average Number of Bids per Auction**
   - **Average Time to First Bid**
   - **GMV (Gross Merchandise Value)**
   - **Platform Commission Revenue**

3. **Bidder Behavior Analysis / วิเคราะห์พฤติกรรมผู้เสนอราคา**
   - วิเคราะห์ Bidding Patterns (ช่วงเวลาที่ Bid มากสุด)
   - วิเคราะห์ Bid Frequency per User
   - วิเคราะห์ Win Rate per Bidder
   - วิเคราะห์ Sniping Behavior (Bid in Last Minute)

4. **Price Discovery Analysis / วิเคราะห์การค้นพบราคา**
   - เปรียบเทียบ Final Price vs Market Price
   - วิเคราะห์ Price Trend ตามหมวดหมู่
   - วิเคราะห์ Optimal Starting Price
   - วิเคราะห์ Reserve Price Impact on Sell-Through

5. **Fraud Detection Analysis / วิเคราะห์การตรวจจับการฉ้อโกง**
   - ตรวจจับ Shill Bidding (Seller Bid ของตัวเอง)
   - ตรวจจับ Bid Manipulation (Collusion)
   - ตรวจจับ Account Fraud (Fake Accounts)
   - ตรวจจับ Non-Payment Patterns

6. **Generate Reports & Dashboards / สร้างรายงานและ Dashboard**
   - Auction Performance Dashboard
   - Category-level Analytics
   - Seller Performance Report
   - Fraud Alert Dashboard
   - Revenue & Commission Report

---

## 📝 Notes / หมายเหตุ

### Real-time / การทำงานแบบเรียลไทม์
- ใช้ WebSocket สำหรับ Real-time Bid Updates
- Server Time เป็น Source of Truth (ไม่ใช้ Client Time)
- ใช้ Optimistic Locking / Atomic Operations สำหรับ Bid Placement
- ต้องรองรับ Concurrent Bids (หลายคน Bid พร้อมกัน)
- Latency ต้องต่ำ (< 100ms สำหรับ Bid Placement)

### Anti-Sniping / กันการ Snipe
- ขยายเวลา 2-5 นาทีเมื่อมี Bid ในช่วงสุดท้าย
- จำกัดจำนวนครั้งที่ขยาย (ป้องกัน Infinite Extension)
- แจ้งเตือนทุก Bidder เมื่อมีการขยายเวลา
- พิจารณา Soft Close vs Hard Close

### Fraud Prevention / ป้องกันการฉ้อโกง
- **Shill Bidding Detection**: ตรวจสอบ IP, Device, Behavior Pattern ระหว่าง Seller-Bidder
- **Bid Shielding Detection**: ตรวจจับ Bidder ที่ Bid สูงแล้วถอน
- **Account Verification**: บังคับ KYC สำหรับ High-Value Auctions
- **Bid Velocity Limit**: จำกัดจำนวน Bid ต่อนาที/ชั่วโมง
- **ML-Based Anomaly Detection**: ใช้ ML ตรวจจับ Pattern ผิดปกติ

### Scalability / ความสามารถรองรับปริมาณ
- ใช้ Redis สำหรับ Real-time Bid Counter และ Timer
- ใช้ Message Queue สำหรับ Notification Fan-out
- แยก Read/Write Database สำหรับ Bid History
- ใช้ CDN สำหรับ Auction Page (Static Content)
- Auto-Scale สำหรับ Peak Events (Celebrity Auctions, Charity Events)
