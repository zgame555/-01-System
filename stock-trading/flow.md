# Stock Trading / Brokerage System Flow / Flow ระบบซื้อขายหลักทรัพย์

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบซื้อขายหลักทรัพย์ (Stock Trading / Brokerage) ครอบคลุมกระบวนการเปิดบัญชี การส่งคำสั่งซื้อขาย การจับคู่คำสั่ง (Matching Engine) การชำระราคา (Settlement) การจัดการพอร์ตโฟลิโอ ข้อมูลตลาด (Market Data) การบริหารความเสี่ยง และ IPO/Corporate Action

> **หมายเหตุ:** ระบบต้องปฏิบัติตามกฎระเบียบของ ก.ล.ต. (สำนักงานคณะกรรมการกำกับหลักทรัพย์และตลาดหลักทรัพย์) และ ตลาดหลักทรัพย์แห่งประเทศไทย (SET) รวมถึง SEC กรณีตลาดสากล

---

## 🔄 Core Flows / Flow หลัก

### 1. Account Opening Flow / Flow การเปิดบัญชีซื้อขาย

```
┌─────────────────┐
│  Customer       │
│  Registration   │
│  (Online/Branch)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Collect        │
│  Personal Info  │
│  - Name / ID   │
│  - Address      │
│  - Occupation   │
│  - Income       │
│  - Tax ID       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  KYC / CDD      │
│  Verification   │
│  - ID Card OCR  │
│  - Selfie Match │
│  - DOPA Check   │
│  - PEP / Sanct. │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Request Re-submission
   │
   ▼
┌─────────────────┐
│  Risk Profile   │
│  Assessment     │
│  - Investment   │
│    Experience   │
│  - Risk         │
│    Tolerance    │
│  - Investment   │
│    Objective    │
│  - Financial    │
│    Situation    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign Risk    │
│  Level          │
│  - Conservative │
│  - Moderate     │
│  - Aggressive   │
│  - Very Aggress.│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Account        │
│  Approval       │
│  - Compliance   │
│    Review       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Appro-│  │Reject│
│ve    │  │      │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Notify Rejection
   │
   ▼
┌─────────────────┐
│  Create Trading │
│  Account        │
│  - Account No.  │
│  - Account Type │
│    (Cash/Margin)│
│  - Trading Limit│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Fund Account   │
│  - Bank Transfer│
│  - Link Bank Acc│
│  - Initial Dep. │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Account Ready  │
│  to Trade       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Customer Registration / การลงทะเบียน**
   - สมัครผ่านเว็บไซต์, แอปพลิเคชัน, หรือสาขา
   - ระบุข้อมูลส่วนบุคคล (ชื่อ, เลขบัตรประชาชน, ที่อยู่)
   - ระบุอาชีพ, รายได้, เลขประจำตัวผู้เสียภาษี

2. **KYC / CDD Verification / การยืนยันตัวตน**
   - OCR อ่านข้อมูลจากบัตรประชาชน
   - เปรียบเทียบรูปถ่ายกับบัตรประชาชน (Facial Recognition)
   - ตรวจสอบกับ DOPA (กรมการปกครอง)
   - ตรวจสอบ PEP (บุคคลผู้มีสถานภาพทางการเมือง)
   - ตรวจสอบ Sanctions List

3. **Risk Profile Assessment / ประเมินโปรไฟล์ความเสี่ยง**
   - แบบสอบถามประสบการณ์การลงทุน
   - ระดับการยอมรับความเสี่ยง
   - วัตถุประสงค์การลงทุน (เก็งกำไร, ออม, เกษียณ)
   - ฐานะทางการเงิน

4. **Assign Risk Level / กำหนดระดับความเสี่ยง**
   - Conservative (ระมัดระวัง) — ลงทุนได้เฉพาะหุ้นขนาดใหญ่, กองทุน
   - Moderate (ปานกลาง) — เพิ่มหุ้นขนาดกลาง, ETF
   - Aggressive (เชิงรุก) — ลงทุนได้ทุกประเภท
   - Very Aggressive — รวม Derivatives, Futures

5. **Account Approval / อนุมัติบัญชี**
   - Compliance Team ตรวจสอบข้อมูล
   - ตรวจสอบ AML/CFT Requirements
   - Approve → สร้างบัญชี / Reject → แจ้งเหตุผล

6. **Create Trading Account / สร้างบัญชีซื้อขาย**
   - สร้าง Account Number
   - เลือกประเภทบัญชี: Cash Account / Margin Account
   - กำหนด Trading Limit (วงเงินซื้อขาย)

7. **Fund Account / ฝากเงินเข้าบัญชี**
   - โอนเงินผ่านธนาคาร
   - ผูกบัญชีธนาคาร (Linked Bank Account)
   - ฝากเงินเริ่มต้น (Initial Deposit)

---

### 2. Order Placement Flow / Flow การส่งคำสั่งซื้อขาย

```
┌─────────────────┐
│  Customer Opens │
│  Trading App    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Stock   │
│  - Search Symbol│
│  - View Price   │
│  - View Chart   │
│  - View Depth   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Order   │
│  Type           │
│  - Market Order │
│  - Limit Order  │
│  - Stop Order   │
│  - Stop Limit   │
│  - IOC / FOK    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Enter Order    │
│  Details        │
│  - Buy / Sell   │
│  - Quantity     │
│  - Price (Limit)│
│  - Validity     │
│    (Day/GTC)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Pre-Order      │
│  Validation     │
│  - Buying Power │
│  - Selling Power│
│  - Price Limit  │
│    (Ceiling/    │
│     Floor)      │
│  - Lot Size     │
│  - Risk Check   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Show Error Message
   │              (Insufficient Fund,
   │               Invalid Price, etc.)
   │
   ▼
┌─────────────────┐
│  Order Review   │
│  & Confirmation │
│  - Summary      │
│  - Est. Cost    │
│  - Commission   │
│  - PIN / Bio    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Submit Order   │
│  to Exchange    │
│  ──► Flow 3     │
│  (Matching Eng.)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Order Status   │
│  - Pending      │
│  - Matched      │
│  - Partial Fill │
│  - Cancelled    │
│  - Rejected     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Select Stock / เลือกหลักทรัพย์**
   - ค้นหาด้วยชื่อหุ้น / Symbol (เช่น PTT, ADVANC)
   - ดูราคาปัจจุบัน (Last, Bid, Ask, High, Low)
   - ดูกราฟราคา (Candlestick, Line Chart)
   - ดู Depth of Market (Bid/Ask Queue)

2. **Select Order Type / เลือกประเภทคำสั่ง**
   - **Market Order:** ซื้อ/ขาย ณ ราคาตลาดทันที
   - **Limit Order:** กำหนดราคาสูงสุด (ซื้อ) / ต่ำสุด (ขาย)
   - **Stop Order:** เปิดคำสั่งเมื่อราคาถึงจุดที่กำหนด
   - **Stop Limit:** Stop + Limit รวมกัน
   - **IOC (Immediate or Cancel):** จับคู่ทันทีหรือยกเลิก
   - **FOK (Fill or Kill):** ต้องได้ครบหรือยกเลิกทั้งหมด

3. **Enter Order Details / กรอกรายละเอียดคำสั่ง**
   - ซื้อ (Buy) / ขาย (Sell)
   - จำนวน (Quantity) — ตาม Board Lot (100 หุ้น)
   - ราคา (Price) — สำหรับ Limit Order
   - ระยะเวลา: Day Order / GTC (Good Till Cancelled)

4. **Pre-Order Validation / ตรวจสอบก่อนส่งคำสั่ง**
   - ตรวจสอบ Buying Power (วงเงินซื้อ = เงินสด + วงเงินเครดิต)
   - ตรวจสอบ Selling Power (จำนวนหุ้นในพอร์ต)
   - ตรวจสอบ Ceiling / Floor Price (ราคาเพดาน/พื้น SET ±30%)
   - ตรวจสอบ Board Lot Size
   - Risk Check (ตรวจสอบว่าสอดคล้องกับ Risk Profile)

5. **Order Confirmation / ยืนยันคำสั่ง**
   - แสดงสรุปคำสั่ง (หุ้น, จำนวน, ราคา, มูลค่าประมาณ)
   - แสดงค่าคอมมิชชั่น + VAT + ค่าธรรมเนียม
   - ยืนยันด้วย PIN / Biometric

6. **Submit Order / ส่งคำสั่งไปตลาด**
   - ส่งคำสั่งไปยัง Exchange (SET / mai / TFEX)
   - รอการจับคู่ (Matching Engine — Flow 3)

7. **Order Status / สถานะคำสั่ง**
   - Pending — รอจับคู่
   - Matched — จับคู่สำเร็จ
   - Partial Fill — จับคู่ได้บางส่วน
   - Cancelled — ยกเลิกแล้ว
   - Rejected — ถูกปฏิเสธโดยตลาด

---

### 3. Order Matching Engine Flow / Flow เครื่องจับคู่คำสั่ง

```
┌─────────────────┐
│  Receive Order  │
│  from Broker    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate Order │
│  - Format       │
│  - Price Range  │
│  - Trading Hour │
│  - Circuit      │
│    Breaker?     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Reject│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Return Rejection
   │
   ▼
┌─────────────────┐
│  Enter Order    │
│  Book           │
│  - Buy Side     │
│    (Bid Queue)  │
│  - Sell Side    │
│    (Ask Queue)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Match Engine   │
│  Price-Time     │
│  Priority       │
│  - Best Price   │
│    First        │
│  - Same Price → │
│    First Come   │
└────────┬────────┘
         │
    ┌────┼────────┐
    │    │        │
    ▼    ▼        ▼
┌──────┐┌────┐┌──────┐
│Full  ││Part││No    │
│Match ││ial ││Match │
│      ││Fill││      │
└──┬───┘└──┬─┘└──┬───┘
   │       │     │
   │       │     └──► Stay in Order Book
   │       │          (Wait for Match)
   │       ▼
   │  ┌────────┐
   │  │Remain  │
   │  │in Book │
   │  │(Balance│
   │  │Qty)    │
   │  └───┬────┘
   │      │
   └──────┘
         │
         ▼
┌─────────────────┐
│  Trade Executed │
│  - Trade ID     │
│  - Price        │
│  - Quantity     │
│  - Timestamp    │
│  (Microsecond)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Broadcast      │
│  - Confirm to   │
│    Buy Broker   │
│  - Confirm to   │
│    Sell Broker  │
│  - Update       │
│    Market Data  │
│  - Ticker       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send to        │
│  Clearing House │
│  ──► Flow 4     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Receive Order / รับคำสั่ง**
   - รับคำสั่งจาก Broker ผ่าน FIX Protocol / API
   - ตรวจสอบรูปแบบข้อมูล (Format Validation)
   - ตรวจสอบช่วงเวลาซื้อขาย (Trading Session)

2. **Validate Order / ตรวจสอบคำสั่ง**
   - ตรวจสอบราคาอยู่ใน Price Range (±30% สำหรับ SET)
   - ตรวจสอบว่า Circuit Breaker ไม่ได้ถูก Trigger
   - ตรวจสอบ Trading Halt สำหรับหุ้นนั้น

3. **Enter Order Book / บันทึกลง Order Book**
   - ฝั่งซื้อ (Bid Queue) เรียงจากราคาสูง → ต่ำ
   - ฝั่งขาย (Ask Queue) เรียงจากราคาต่ำ → สูง
   - ภายในราคาเดียวกัน เรียงตามเวลา (FIFO)

4. **Matching Engine / เครื่องจับคู่**
   - **Price Priority:** ราคาดีที่สุดจับคู่ก่อน
   - **Time Priority:** ราคาเท่ากัน → คำสั่งที่มาก่อนจับคู่ก่อน
   - Full Match → ทั้งฝั่งซื้อและขายได้ครบ
   - Partial Fill → ได้บางส่วน, ส่วนที่เหลือรออยู่ใน Book
   - No Match → คำสั่งรอใน Order Book

5. **Trade Executed / สรุปการซื้อขาย**
   - สร้าง Trade ID + Timestamp (ระดับ Microsecond)
   - บันทึกราคาและจำนวนที่จับคู่ได้
   - คำนวณ Trade Value

6. **Broadcast / กระจายข้อมูล**
   - ส่ง Trade Confirmation ไปยัง Broker ฝั่งซื้อและขาย
   - อัปเดต Market Data (Last Price, Volume, VWAP)
   - อัปเดต Ticker (กระดานราคา)

7. **Send to Clearing House / ส่งสำนักหักบัญชี**
   - ส่งข้อมูลการซื้อขายไปยัง Thailand Clearing House (TCH)
   - ดำเนินการ Settlement (Flow 4)

---

### 4. Trade Settlement Flow / Flow การชำระราคา

```
┌─────────────────┐
│  Trade Day (T)  │
│  Trade Executed │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Trade          │
│  Confirmation   │
│  - Match Detail │
│  - Net Position │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Clearing       │
│  (T+1)          │
│  - Netting      │
│    (Net Buy/    │
│     Net Sell)   │
│  - Obligation   │
│    Calculation  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Settlement     │
│  (T+2)          │
│  - DVP          │
│    (Delivery vs │
│     Payment)    │
└────────┬────────┘
         │
    ┌────┴────────┐
    │             │
    ▼             ▼
┌──────────┐ ┌──────────┐
│  Buyer   │ │  Seller  │
│  Side    │ │  Side    │
│  - Debit │ │  - Credit│
│  Cash    │ │  Cash    │
│  - Credit│ │  - Debit │
│  Stock   │ │  Stock   │
└────┬─────┘ └────┬─────┘
     │             │
     └──────┬──────┘
            │
            ▼
┌─────────────────┐
│  TSD Transfer   │
│  (Thailand      │
│   Securities    │
│   Depository)   │
│  - Update       │
│    Ownership    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update         │
│  Portfolio      │
│  - New Holdings │
│  - Cost Basis   │
│  - Cash Balance │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Settlement     │
│  Complete       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Trade Day (T) / วันซื้อขาย**
   - ระบบบันทึกรายการซื้อขายทั้งหมดของวัน
   - สร้าง Trade Confirmation ส่งให้ลูกค้า

2. **Clearing (T+1) / การหักบัญชี**
   - Netting: คำนวณยอดสุทธิ (Net Buy / Net Sell) ของแต่ละ Broker
   - คำนวณ Obligation (ภาระผูกพัน) ของแต่ละฝ่าย
   - ตรวจสอบ Settlement Guarantee Fund

3. **Settlement (T+2) / การชำระราคา**
   - DVP (Delivery versus Payment): ส่งมอบหุ้นพร้อมรับเงิน
   - ฝั่งผู้ซื้อ: หักเงิน + รับหุ้นเข้าพอร์ต
   - ฝั่งผู้ขาย: รับเงิน + หักหุ้นออกจากพอร์ต

4. **TSD Transfer / โอนหลักทรัพย์**
   - TSD (Thailand Securities Depository) อัปเดตทะเบียนผู้ถือหุ้น
   - เปลี่ยนแปลงกรรมสิทธิ์ในหุ้น

5. **Update Portfolio / อัปเดตพอร์ตโฟลิโอ**
   - อัปเดตจำนวนหุ้นที่ถือ (Holdings)
   - คำนวณต้นทุนเฉลี่ย (Average Cost Basis)
   - อัปเดตยอดเงินสด (Cash Balance)

---

### 5. Portfolio Management Flow / Flow การจัดการพอร์ตโฟลิโอ

```
┌─────────────────┐
│  Customer Opens │
│  Portfolio      │
│  Dashboard      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Holdings       │
│  Overview       │
│  - Stock List   │
│  - Quantity     │
│  - Avg Cost     │
│  - Market Value │
│  - Unrealized   │
│    P&L          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  P&L Summary    │
│  - Unrealized   │
│  - Realized     │
│  - Dividend Inc.│
│  - Total Return │
│  - % Change     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Asset          │
│  Allocation     │
│  - By Sector    │
│  - By Industry  │
│  - By Stock     │
│  - Pie Chart    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Performance    │
│  Chart          │
│  - Daily        │
│  - Weekly       │
│  - Monthly      │
│  - YTD          │
│  - Benchmark    │
│    Comparison   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Dividend       │
│  Tracking       │
│  - Upcoming XD  │
│  - Dividend Hist│
│  - Yield %      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Tax Report     │
│  - Capital Gains│
│  - Dividend Tax │
│  - WHT Summary  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Holdings Overview / ภาพรวมหุ้นที่ถือ**
   - แสดงรายการหุ้นทั้งหมดในพอร์ต
   - จำนวนหุ้น, ต้นทุนเฉลี่ย, มูลค่าตลาดปัจจุบัน
   - กำไร/ขาดทุนที่ยังไม่รับรู้ (Unrealized P&L)

2. **P&L Summary / สรุปกำไรขาดทุน**
   - Unrealized P&L (จากหุ้นที่ถืออยู่)
   - Realized P&L (จากหุ้นที่ขายไปแล้ว)
   - เงินปันผลที่ได้รับ (Dividend Income)
   - Total Return (ผลตอบแทนรวม)

3. **Asset Allocation / สัดส่วนการลงทุน**
   - แยกตามกลุ่มอุตสาหกรรม (Sector)
   - แยกตามหมวดธุรกิจ (Industry)
   - แสดง Pie Chart สัดส่วน

4. **Performance Chart / กราฟผลตอบแทน**
   - เปรียบเทียบผลตอบแทนพอร์ตกับ SET Index
   - ดูได้ตามช่วงเวลา (Day, Week, Month, YTD, All Time)

5. **Dividend Tracking / ติดตามเงินปันผล**
   - วันขึ้นเครื่องหมาย XD ที่จะถึง
   - ประวัติการจ่ายเงินปันผล
   - Dividend Yield (%)

6. **Tax Report / รายงานภาษี**
   - สรุป Capital Gains/Losses
   - ภาษีเงินปันผลที่หัก ณ ที่จ่าย (WHT)
   - ใช้ประกอบการยื่นภาษีประจำปี

---

### 6. Market Data Flow / Flow ข้อมูลตลาด

```
┌─────────────────┐
│  Exchange       │
│  (SET / TFEX)   │
│  Generates Data │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Market Data    │
│  Feed           │
│  - FIX / FAST   │
│  - WebSocket    │
│  - Multicast    │
└────────┬────────┘
         │
    ┌────┼────────────┬──────────┐
    │    │            │          │
    ▼    ▼            ▼          ▼
┌──────┐┌──────┐ ┌──────┐ ┌──────────┐
│Real- ││Depth │ │Histo-│ │Technical │
│time  ││of    │ │rical │ │Indicators│
│Price ││Market│ │Data  │ │          │
└──┬───┘└──┬───┘ └──┬───┘ └────┬─────┘
   │       │        │          │
   ▼       ▼        ▼          ▼
┌──────┐┌──────┐ ┌──────┐ ┌──────────┐
│Last  ││5 Best││ OHLCV │ │MA, RSI,  │
│Bid   ││Bid/  ││ Daily │ │MACD,     │
│Ask   ││Ask   ││Weekly │ │Bollinger,│
│High  ││Volume││Monthly│ │Volume    │
│Low   ││Queue ││       │ │Profile   │
│Volume││      ││       │ │          │
└──┬───┘└──┬───┘ └──┬───┘ └────┬─────┘
   │       │        │          │
   └───────┴────────┴──────────┘
                │
                ▼
┌─────────────────┐
│  Display on     │
│  Trading App    │
│  - Price Board  │
│  - Charts       │
│  - Watchlist    │
│  - Alert        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Market Data Feed / ข้อมูลตลาดแบบ Feed**
   - รับข้อมูลจาก SET ผ่าน FIX / FAST Protocol
   - Distribute ผ่าน WebSocket ไปยัง Client
   - Multicast สำหรับ Internal Systems

2. **Real-time Price / ราคาเรียลไทม์**
   - Last Price (ราคาล่าสุด)
   - Best Bid / Best Ask (ราคาเสนอซื้อ/ขายดีสุด)
   - High / Low (ราคาสูงสุด/ต่ำสุด ของวัน)
   - Volume (ปริมาณซื้อขาย)
   - Value (มูลค่าซื้อขาย)

3. **Depth of Market / ข้อมูลเชิงลึก**
   - 5 Best Bid / 5 Best Ask (5 ราคาเสนอซื้อ/ขายดีสุด)
   - Volume ในแต่ละราคา
   - จำนวนคำสั่งในแต่ละราคา

4. **Historical Data / ข้อมูลย้อนหลัง**
   - OHLCV (Open, High, Low, Close, Volume)
   - ข้อมูลรายวัน, รายสัปดาห์, รายเดือน
   - ใช้สร้างกราฟ Candlestick

5. **Technical Indicators / ตัวชี้วัดทางเทคนิค**
   - MA (Moving Average) — SMA, EMA
   - RSI (Relative Strength Index)
   - MACD (Moving Average Convergence Divergence)
   - Bollinger Bands
   - Volume Profile

6. **Display / แสดงผล**
   - กระดานราคา (Price Board)
   - กราฟแบบต่างๆ (Candlestick, Line, Bar)
   - Watchlist (รายการติดตาม)
   - Price Alert (แจ้งเตือนเมื่อราคาถึงเป้าหมาย)

---

### 7. Risk Management Flow / Flow การบริหารความเสี่ยง

```
┌─────────────────┐
│  Real-time      │
│  Position       │
│  Monitoring     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Margin         │
│  Requirement    │
│  - Initial Marg.│
│  - Maintenance  │
│    Margin       │
│  - Mark-to-     │
│    Market       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Margin   │
│  Status         │
└────────┬────────┘
         │
    ┌────┼────────┐
    │    │        │
    ▼    ▼        ▼
┌──────┐┌────┐┌──────┐
│Safe  ││Warn││Danger│
│Zone  ││ing ││Zone  │
│>150% ││Zone││<120% │
│      ││120-││      │
│      ││150%││      │
└──┬───┘└──┬─┘└──┬───┘
   │       │     │
   │       ▼     ▼
   │  ┌────────┐┌────────┐
   │  │Margin  ││Force   │
   │  │Call    ││Liquid- │
   │  │Warning ││ation   │
   │  │- Notify││- Auto  │
   │  │- T+3   ││  Sell  │
   │  │  to Top││- Market│
   │  │  Up    ││  Order │
   │  └───┬────┘└───┬────┘
   │      │         │
   │ ┌────┴────┐    │
   │ │         │    │
   │ ▼         ▼    │
   │┌──────┐┌─────┐ │
   ││Top Up││Fail │ │
   ││OK   ││to   │ │
   ││     ││Top  │ │
   │└──┬──┘│Up   │ │
   │   │   └──┬──┘ │
   │   │      │    │
   │   │      └────┘
   │   │         │
   └───┘         │
         │       │
         ▼       ▼
┌─────────────────┐
│  Position Limit │
│  Check          │
│  - Per Stock %  │
│  - Per Sector % │
│  - Concentration│
│    Limit        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Risk Report    │
│  - VaR          │
│  - Stress Test  │
│  - Scenario     │
│    Analysis     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Real-time Position Monitoring / ติดตาม Position แบบเรียลไทม์**
   - ติดตามมูลค่า Position ทั้งหมดของลูกค้าแต่ละราย
   - Mark-to-Market ทุก Tick (ปรับมูลค่าตามราคาตลาด)
   - คำนวณ Exposure ของ Broker รวม

2. **Calculate Margin Requirement / คำนวณ Margin**
   - Initial Margin — วงเงินขั้นต่ำในการเปิด Position
   - Maintenance Margin — วงเงินขั้นต่ำในการรักษา Position
   - Margin Ratio = Equity / Margin Requirement × 100%

3. **Check Margin Status / ตรวจสอบสถานะ Margin**
   - Safe Zone (>150%) → ปกติ
   - Warning Zone (120-150%) → เตือน
   - Danger Zone (<120%) → Margin Call / Force Sell

4. **Margin Call / เรียก Margin**
   - ส่ง Notification แจ้งลูกค้าให้เพิ่มเงิน
   - ให้เวลา T+3 วันทำการในการ Top Up
   - ถ้า Top Up สำเร็จ → กลับสู่ Safe Zone
   - ถ้าไม่ Top Up → Force Liquidation

5. **Force Liquidation / บังคับขาย**
   - ระบบส่งคำสั่งขายอัตโนมัติ (Market Order)
   - ขายจนกว่า Margin กลับสู่ระดับที่กำหนด
   - แจ้งลูกค้าถึงการบังคับขาย

6. **Position Limit Check / ตรวจสอบขีดจำกัด Position**
   - จำกัดสัดส่วนต่อหุ้น (ไม่เกิน X% ของพอร์ต)
   - จำกัดสัดส่วนต่อกลุ่มอุตสาหกรรม
   - Concentration Limit (ป้องกันการกระจุกตัว)

7. **Risk Report / รายงานความเสี่ยง**
   - VaR (Value at Risk) — ขาดทุนสูงสุดที่อาจเกิด
   - Stress Test — จำลองสถานการณ์วิกฤต
   - Scenario Analysis — วิเคราะห์ผลกระทบจากเหตุการณ์ต่างๆ

---

### 8. IPO / Corporate Action Flow / Flow IPO และ Corporate Action

```
┌─────────────────────────────────────────┐
│                                         │
│  ┌─────────────┐     ┌───────────────┐  │
│  │ IPO         │     │ Corporate     │  │
│  │ Subscription│     │ Action        │  │
│  └──────┬──────┘     └───────┬───────┘  │
│         │                    │           │
└─────────┼────────────────────┼───────────┘
          │                    │
          ▼                    ▼
┌─────────────────┐  ┌─────────────────┐
│  IPO Announce   │  │  Corporate      │
│  - Company Info │  │  Action         │
│  - Price Range  │  │  Announce       │
│  - Offer Period │  │  - Type         │
│  - Allocation   │  │  - Record Date  │
│    Method       │  │  - Ex Date      │
└────────┬────────┘  └────────┬────────┘
         │                    │
         ▼                    │
┌─────────────────┐           │
│  Customer       │           │
│  Subscribe      │      ┌────┼────────┐
│  - Enter Qty    │      │    │        │
│  - Lock Fund    │      ▼    ▼        ▼
│  - Submit       │  ┌──────┐┌────┐┌──────┐
└────────┬────────┘  │Divid-││Stock││Rights│
         │           │end   ││Split││Issue │
         ▼           └──┬───┘└──┬─┘└──┬───┘
┌─────────────────┐     │      │     │
│  Allocation     │     ▼      ▼     ▼
│  - Lottery /    │  ┌──────┐┌────┐┌──────┐
│    Pro-rata     │  │Calc &││Adj.││Sub-  │
│  - Allot Result │  │Pay   ││Qty ││scribe│
│                 │  │Div.  ││&   ││or    │
└────────┬────────┘  │      ││Price││Waive │
         │           └──┬───┘└──┬─┘└──┬───┘
    ┌────┴────┐         │      │     │
    │         │         └──────┴─────┘
    ▼         ▼                │
┌──────┐  ┌──────┐             │
│Allot-│  │Not   │             ▼
│ted   │  │Allot │      ┌──────────────┐
│      │  │ted   │      │  Update      │
└──┬───┘  └──┬───┘      │  Portfolio   │
   │         │           │  - Holdings  │
   │         └──► Refund │  - Cost Basis│
   │              Fund   │  - Cash      │
   │                     └──────────────┘
   ▼
┌─────────────────┐
│  Credit Shares  │
│  to Account     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  First Trading  │
│  Day            │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

**IPO Subscription / การจองซื้อ IPO:**

1. **IPO Announcement / ประกาศ IPO**
   - ข้อมูลบริษัท, ธุรกิจ, การเงิน
   - ช่วงราคาเสนอขาย (Price Range)
   - ช่วงเวลาจองซื้อ (Offer Period)
   - วิธีจัดสรร (Lottery / Pro-rata)

2. **Customer Subscribe / ลูกค้าจองซื้อ**
   - กรอกจำนวนหุ้นที่ต้องการ
   - ล็อคเงินในบัญชี (Fund Locking)
   - ยืนยันคำสั่งจอง

3. **Allocation / การจัดสรร**
   - จับสลาก (Lottery) หรือจัดสรรตามสัดส่วน (Pro-rata)
   - ได้รับจัดสรร → Credit หุ้นเข้าบัญชี
   - ไม่ได้รับจัดสรร → คืนเงิน

**Corporate Action / การดำเนินการของบริษัท:**

4. **Dividend Payment / จ่ายเงินปันผล**
   - ถือหุ้นก่อนวัน XD (Ex-Dividend Date)
   - คำนวณเงินปันผล (จำนวนหุ้น × ปันผลต่อหุ้น)
   - หักภาษี ณ ที่จ่าย (10%)
   - โอนเงินเข้าบัญชี

5. **Stock Split / การแตกหุ้น**
   - ปรับจำนวนหุ้นตามอัตราส่วน (เช่น 1:2 → จำนวนเป็น 2 เท่า)
   - ปรับราคาตามสัดส่วน (ราคาลดลงครึ่งหนึ่ง)
   - มูลค่ารวมไม่เปลี่ยน

6. **Rights Issue / สิทธิจองซื้อหุ้นเพิ่มทุน**
   - ได้รับสิทธิตามสัดส่วนหุ้นที่ถือ
   - จองซื้อ (Subscribe) หรือสละสิทธิ (Waive)
   - ชำระเงินค่าจองซื้อ
   - รับหุ้นเพิ่มทุนเข้าพอร์ต

---

## 📝 Notes / หมายเหตุ

### Exchange Integration / การเชื่อมต่อตลาดหลักทรัพย์

| ตลาด | Protocol | คำอธิบาย |
| --- | --- | --- |
| SET (ตลาดหลักทรัพย์แห่งประเทศไทย) | FIX 4.4, SET API | ซื้อขายหุ้น, ETF, Warrant |
| mai (ตลาดหลักทรัพย์ เอ็ม เอ ไอ) | FIX 4.4 | หุ้นขนาดกลาง-เล็ก |
| TFEX (ตลาดอนุพันธ์) | FIX 4.4 | Futures, Options |
| NYSE / NASDAQ | FIX 4.2+ | ตลาดสหรัฐอเมริกา (ถ้ารองรับ) |

### Latency / ความหน่วงของระบบ

- **Order Submission → Exchange:** < 1ms (Co-located) / < 5ms (Remote)
- **Market Data Feed → Display:** < 50ms
- **Matching Engine:** < 100 microseconds per match
- **Portfolio Update:** < 500ms หลังจาก Trade Confirmed
- **WebSocket Push:** < 100ms สำหรับ Price Update

### Regulatory (ก.ล.ต. / SEC) / กฎระเบียบ

- **KYC / CDD:** ตรวจสอบตัวตนลูกค้าตาม พ.ร.บ. ป้องกันการฟอกเงิน
- **Suitability Assessment:** ประเมินความเหมาะสมก่อนแนะนำการลงทุน
- **Best Execution:** ต้องให้ราคาดีที่สุดแก่ลูกค้า
- **Short Selling Rules:** กฎเกณฑ์การขายชอร์ต
- **Insider Trading Prevention:** ป้องกันการซื้อขายโดยใช้ข้อมูลภายใน
- **Daily Report to SET:** ส่งรายงานประจำวันไปตลาด
- **Client Money Segregation:** แยกเงินลูกค้าออกจากเงินบริษัท

### Performance / ประสิทธิภาพ

- **Throughput:** รองรับ 100,000+ orders/วินาที (Matching Engine)
- **Concurrent Users:** 100,000+ ผู้ใช้พร้อมกัน
- **Market Data:** กระจายข้อมูลไปยัง 100,000+ clients ภายใน 100ms
- **Availability:** 99.99% Uptime (ยกเว้นช่วง Maintenance)
- **Database:** Time-series DB (InfluxDB) สำหรับ Market Data, PostgreSQL สำหรับ Trading
