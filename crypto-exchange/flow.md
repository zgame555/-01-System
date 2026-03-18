# Cryptocurrency Exchange System Flow / Flow ระบบแลกเปลี่ยนสินทรัพย์ดิจิทัล

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบแลกเปลี่ยนสินทรัพย์ดิจิทัล (Cryptocurrency Exchange) ครอบคลุมกระบวนการสมัครสมาชิกและ KYC, การจัดการกระเป๋าเงิน (Wallet), การซื้อขาย Spot, การซื้อขาย Futures/Derivatives, การฝากเงิน, การถอนเงิน, การ Staking, Liquidity Pool/DeFi และระบบรักษาความปลอดภัย

> **หมายเหตุ:** ระบบต้องปฏิบัติตามกฎระเบียบของ ก.ล.ต. (สำนักงานคณะกรรมการกำกับหลักทรัพย์และตลาดหลักทรัพย์) และ พ.ร.ก. สินทรัพย์ดิจิทัล พ.ศ. 2561 รวมถึงมาตรฐาน AML/CFT

---

## 🔄 Core Flows / Flow หลัก

### 1. User Registration & KYC Flow / Flow การสมัครสมาชิกและ KYC

```
┌─────────────────┐
│  User           │
│  Registration   │
│  - Email        │
│  - Password     │
│  - Phone No.    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Email          │
│  Verification   │
│  - Send OTP     │
│  - Verify Code  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Verif-│  │Fail  │
│ied   │  │      │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Resend / Expire
   │
   ▼
┌─────────────────┐
│  Phone          │
│  Verification   │
│  - SMS OTP      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Basic Account  │
│  Created        │
│  (Limited       │
│   Features)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  KYC Level 1    │
│  - Full Name    │
│  - Date of Birth│
│  - Address      │
│  - Nationality  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  KYC Level 2    │
│  - ID Card /    │
│    Passport     │
│  - Selfie with  │
│    ID           │
│  - Liveness     │
│    Detection    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  AML Check      │
│  - Sanctions    │
│  - PEP Check    │
│  - Adverse Media│
│  - Risk Scoring │
└────────┬────────┘
         │
    ┌────┼────────┐
    │    │        │
    ▼    ▼        ▼
┌──────┐┌────┐┌──────┐
│Pass  ││Pend││Reject│
│      ││ing ││      │
└──┬───┘└──┬─┘└──┬───┘
   │       │     │
   │       │     └──► Notify Rejection
   │       │
   │       └──► Manual Review Team
   │
   ▼
┌─────────────────┐
│  Full Account   │
│  Activated      │
│  - Full Trading │
│  - Full Deposit │
│  - Full Withdraw│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Setup 2FA      │
│  (Mandatory)    │
│  - Google Auth  │
│  - SMS          │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **User Registration / การลงทะเบียน**
   - กรอกอีเมล, ตั้งรหัสผ่าน (ขั้นต่ำ 8 ตัว + ตัวพิเศษ)
   - กรอกเบอร์โทรศัพท์
   - ยอมรับเงื่อนไขการใช้งาน (Terms of Service)

2. **Email Verification / ยืนยันอีเมล**
   - ส่งรหัส OTP (6 หลัก) ไปยังอีเมล
   - ใส่รหัสยืนยัน (หมดอายุ 15 นาที)
   - ผิดเกิน 5 ครั้ง → ล็อค 30 นาที

3. **Phone Verification / ยืนยันเบอร์โทร**
   - ส่ง SMS OTP
   - ยืนยันเบอร์โทรศัพท์

4. **Basic Account / บัญชีพื้นฐาน**
   - สร้างบัญชีพื้นฐาน (จำกัดวงเงินฝาก/ถอน)
   - ต้อง KYC เพื่อปลดล็อคฟีเจอร์ทั้งหมด

5. **KYC Level 1 / ยืนยันตัวตนระดับ 1**
   - ชื่อเต็ม, วันเกิด, ที่อยู่, สัญชาติ
   - ปลดล็อควงเงินฝาก/ถอนระดับกลาง

6. **KYC Level 2 / ยืนยันตัวตนระดับ 2**
   - อัปโหลดบัตรประชาชน / หนังสือเดินทาง
   - ถ่ายรูป Selfie พร้อมเอกสาร
   - Liveness Detection (ตรวจจับว่าเป็นคนจริง)

7. **AML Check / ตรวจสอบป้องกันฟอกเงิน**
   - ตรวจสอบ Sanctions List (OFAC, UN, EU)
   - ตรวจสอบ PEP (บุคคลเปิดเผยทางการเมือง)
   - ตรวจสอบข่าวเชิงลบ (Adverse Media)
   - คำนวณ Risk Score → Pass / Pending / Reject

8. **Setup 2FA / ตั้งค่า 2FA (บังคับ)**
   - เปิดใช้ Google Authenticator / SMS 2FA
   - บังคับสำหรับการถอนเงินและการเปลี่ยนแปลงความปลอดภัย

---

### 2. Wallet Management Flow / Flow การจัดการกระเป๋าเงิน

```
┌─────────────────┐
│  User Account   │
│  Activated      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Wallet Address │
│  (Per Crypto)   │
│  - BTC Address  │
│  - ETH Address  │
│  - USDT Address │
│  - etc.         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Wallet         │
│  Architecture   │
└────────┬────────┘
         │
    ┌────┼────────┐
    │    │        │
    ▼    ▼        ▼
┌──────┐┌────┐┌──────┐
│Hot   ││Warm││Cold  │
│Wallet││Wall││Wallet│
│      ││et  ││      │
└──┬───┘└──┬─┘└──┬───┘
   │       │     │
   ▼       ▼     ▼
┌──────┐┌────┐┌──────┐
│Online││Med-││Offline│
│Fast  ││ium ││Max   │
│Access││    ││Secure│
│5% of ││15% ││80% of│
│Assets││of  ││Assets│
│      ││Asst││      │
└──────┘└────┘└──────┘
         │
         ▼
┌─────────────────┐
│  Multi-Sig      │
│  Setup          │
│  - 3-of-5 Keys  │
│  - Distributed  │
│    Key Holders  │
│  - HSM (Hardware│
│    Security     │
│    Module)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Balance        │
│  Management     │
│  - Available    │
│  - In Order     │
│  - Frozen       │
│  - Staked       │
│  = Total Balance│
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Generate Wallet Address / สร้าง Wallet Address**
   - สร้าง Address เฉพาะสำหรับแต่ละ Crypto
   - รองรับหลาย Network (เช่น USDT บน ERC-20, TRC-20, BEP-20)
   - ใช้ HD Wallet (Hierarchical Deterministic)

2. **Wallet Architecture / สถาปัตยกรรม Wallet**
   - **Hot Wallet (5%):** ออนไลน์, เข้าถึงเร็ว, สำหรับ Withdrawal ทั่วไป
   - **Warm Wallet (15%):** กึ่งออนไลน์, ใช้เติมเงิน Hot Wallet
   - **Cold Wallet (80%):** ออฟไลน์, ปลอดภัยสูงสุด, เก็บทรัพย์สินส่วนใหญ่

3. **Multi-Sig Setup / ตั้งค่า Multi-Signature**
   - ใช้ 3-of-5 Multi-sig (ต้องมี 3 จาก 5 คนลงนาม)
   - กุญแจกระจายอยู่กับผู้ดูแลหลายคน
   - ใช้ HSM (Hardware Security Module) เก็บ Private Key

4. **Balance Management / การจัดการยอดคงเหลือ**
   - Available Balance (ยอดที่ใช้ได้)
   - In Order (ยอดที่ล็อคในคำสั่งซื้อ)
   - Frozen (ยอดที่ถูกอายัด)
   - Staked (ยอดที่ Stake อยู่)
   - Total Balance = Available + In Order + Frozen + Staked

---

### 3. Spot Trading Flow / Flow การซื้อขาย Spot

```
┌─────────────────┐
│  Select Trading │
│  Pair           │
│  (BTC/USDT,     │
│   ETH/BTC, etc.)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  View Order     │
│  Book           │
│  - Bid (Buy)    │
│  - Ask (Sell)   │
│  - Spread       │
│  - Depth Chart  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Place Order    │
│  - Market Order │
│  - Limit Order  │
│  - Stop-Limit   │
│  - OCO          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Pre-Trade      │
│  Validation     │
│  - Balance Check│
│  - Min Order    │
│  - Max Order    │
│  - Price Range  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Error Message
   │
   ▼
┌─────────────────┐
│  Lock Funds     │
│  (Move to       │
│   "In Order")   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Matching       │
│  Engine         │
│  - Price-Time   │
│    Priority     │
│  - Pro-rata     │
│    (for large)  │
└────────┬────────┘
         │
    ┌────┼────────┐
    │    │        │
    ▼    ▼        ▼
┌──────┐┌────┐┌──────┐
│Full  ││Part││No    │
│Match ││ial ││Match │
└──┬───┘└──┬─┘└──┬───┘
   │       │     │
   │       │     └──► Remain in Book
   │       │
   └───┴───┘
         │
         ▼
┌─────────────────┐
│  Trade Executed │
│  - Trade ID     │
│  - Price        │
│  - Quantity     │
│  - Timestamp    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Fee Calculation│
│  - Maker Fee    │
│    (0.1%)       │
│  - Taker Fee    │
│    (0.1%)       │
│  - VIP Discount │
│  - Token Disc.  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Balances│
│  - Credit Asset │
│  - Debit Asset  │
│  - Deduct Fee   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Trade Complete │
│  - Notify User  │
│  - Update Chart │
│  - Update Ticker│
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Select Trading Pair / เลือกคู่เหรียญ**
   - เลือกคู่ซื้อขาย (เช่น BTC/USDT, ETH/BTC, BNB/USDT)
   - ดูราคา, ปริมาณ, % เปลี่ยนแปลง 24 ชม.

2. **View Order Book / ดู Order Book**
   - ฝั่งซื้อ (Bid) — เรียงจากราคาสูงไปต่ำ
   - ฝั่งขาย (Ask) — เรียงจากราคาต่ำไปสูง
   - Spread = Ask ต่ำสุด - Bid สูงสุด
   - Depth Chart (กราฟความลึกของ Order Book)

3. **Place Order / วางคำสั่ง**
   - **Market Order:** ซื้อ/ขาย ณ ราคาตลาดทันที
   - **Limit Order:** กำหนดราคาที่ต้องการ
   - **Stop-Limit:** เปิดคำสั่ง Limit เมื่อราคาถึง Trigger
   - **OCO (One Cancels Other):** ตั้ง Take Profit + Stop Loss พร้อมกัน

4. **Pre-Trade Validation / ตรวจสอบก่อนซื้อขาย**
   - ตรวจสอบยอดเงินเพียงพอ
   - ตรวจสอบ Minimum Order Size
   - ตรวจสอบ Maximum Order Size
   - ตรวจสอบราคาอยู่ใน Price Range

5. **Lock Funds / ล็อคเงิน**
   - ย้ายยอดเงินจาก "Available" ไป "In Order"
   - ป้องกันการใช้เงินซ้ำ (Double Spending)

6. **Matching Engine / เครื่องจับคู่**
   - Price-Time Priority (ราคาดีสุด → เวลาเร็วสุด)
   - Full Match → จับคู่ครบ
   - Partial Fill → จับคู่บางส่วน, ที่เหลืออยู่ใน Book
   - No Match → รออยู่ใน Order Book

7. **Fee Calculation / คำนวณค่าธรรมเนียม**
   - Maker Fee (วาง Limit Order) — ปกติ 0.1%
   - Taker Fee (Market Order) — ปกติ 0.1%
   - VIP Discount — ตามระดับ Volume
   - Token Discount — จ่ายค่าธรรมเนียมด้วย Token ของ Exchange ลด 25%

8. **Update Balances / อัปเดตยอดคงเหลือ**
   - ผู้ซื้อ: +Crypto, -USDT, -Fee
   - ผู้ขาย: -Crypto, +USDT, -Fee
   - อัปเดตทันที (Real-time)

---

### 4. Futures / Derivatives Flow / Flow การซื้อขาย Futures/Derivatives

```
┌─────────────────┐
│  Select Futures │
│  Contract       │
│  (BTCUSDT Perp, │
│   ETHUSDT Perp) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Leverage│
│  - 1x to 125x  │
│  - Cross / Iso- │
│    lated Margin │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Margin Required│
│  - Initial Marg.│
│    = Notional / │
│      Leverage   │
│  - Maintenance  │
│    Margin       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Open Position  │
│  - Long (Buy)   │
│  - Short (Sell) │
│  - Set TP / SL  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Matching       │
│  Engine         │
│  (Same as Spot) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Position Open  │
│  - Entry Price  │
│  - Size         │
│  - Leverage     │
│  - Liq. Price   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Real-time      │
│  PnL Monitor    │
│  - Unrealized   │
│    PnL          │
│  - Margin Ratio │
│  - Mark Price   │
└────────┬────────┘
         │
    ┌────┼────────┐
    │    │        │
    ▼    ▼        ▼
┌──────┐┌────┐┌──────┐
│Safe  ││Warn││Liquid│
│      ││    ││ation │
│      ││    ││Zone  │
└──┬───┘└──┬─┘└──┬───┘
   │       │     │
   │       ▼     ▼
   │  ┌────────┐┌────────┐
   │  │Add     ││Force   │
   │  │Margin/ ││Liquidat│
   │  │Reduce  ││ion     │
   │  │Position││- Market│
   │  └───┬────┘│  Close │
   │      │     │- Insur.│
   │      │     │  Fund  │
   │      │     └───┬────┘
   │      │         │
   └──────┘         │
         │          │
         ▼          ▼
┌─────────────────┐
│  Close Position │
│  - Market Close │
│  - Limit Close  │
│  - TP/SL Trigger│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Funding Rate   │
│  Settlement     │
│  (Every 8 hours)│
│  - Long Pays    │
│    Short (or    │
│    vice versa)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Realized PnL   │
│  + Fee Deducted │
│  = Net Profit/  │
│    Loss         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Select Futures Contract / เลือกสัญญา Futures**
   - Perpetual Contract (ไม่มีวันหมดอายุ) — BTCUSDT Perp, ETHUSDT Perp
   - Quarterly Futures (หมดอายุรายไตรมาส)
   - Coin-Margined / USDT-Margined

2. **Select Leverage / เลือก Leverage**
   - Leverage ตั้งแต่ 1x ถึง 125x
   - **Cross Margin:** ใช้ Balance ทั้งหมดเป็น Margin
   - **Isolated Margin:** แยก Margin เฉพาะ Position นั้น

3. **Calculate Margin / คำนวณ Margin**
   - Initial Margin = Notional Value / Leverage
   - Maintenance Margin = จำนวนขั้นต่ำที่ต้องมีเพื่อรักษา Position
   - Liquidation Price คำนวณจาก Margin + ราคาเข้า

4. **Open Position / เปิด Position**
   - Long (ซื้อ) — คาดว่าราคาจะขึ้น
   - Short (ขาย) — คาดว่าราคาจะลง
   - ตั้ง Take Profit (TP) / Stop Loss (SL)

5. **Real-time PnL Monitor / ติดตามกำไรขาดทุนเรียลไทม์**
   - Unrealized PnL = (Mark Price - Entry Price) × Size
   - Margin Ratio = Maintenance Margin / Account Balance
   - Mark Price (ราคาอ้างอิง ป้องกัน Manipulation)

6. **Liquidation / การบังคับปิด Position**
   - Margin Ratio ถึงระดับ Liquidation → Auto-Liquidate
   - ปิด Position ด้วย Market Order
   - ถ้าขาดทุนเกิน Margin → ใช้ Insurance Fund ชดเชย
   - ถ้า Insurance Fund หมด → ADL (Auto-Deleverage) ฝั่งตรงข้าม

7. **Funding Rate / อัตรา Funding**
   - คำนวณทุก 8 ชั่วโมง (00:00, 08:00, 16:00 UTC)
   - Positive Rate → Long จ่าย Short
   - Negative Rate → Short จ่าย Long
   - รักษาราคา Perpetual ให้ใกล้เคียงราคา Spot

8. **Close Position / ปิด Position**
   - Market Close → ปิดทันทีที่ราคาตลาด
   - Limit Close → ปิดที่ราคาที่กำหนด
   - TP/SL Trigger → ปิดอัตโนมัติเมื่อถึงเป้าหมาย
   - Realized PnL = Net Profit/Loss - Fees

---

### 5. Deposit Flow / Flow การฝากเงิน

```
┌─────────────────┐
│  Select Deposit │
│  Type           │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Crypto│  │Fiat (THB)│
│      │  │          │
└──┬───┘  └────┬─────┘
   │           │
   ▼           ▼
┌──────────┐ ┌──────────┐
│Select    │ │Select    │
│Coin &    │ │Bank      │
│Network   │ │- Transfer│
│- BTC     │ │- PromptPay
│- ETH     │ │- Card    │
│- USDT    │ │          │
│  (ERC20/ │ └────┬─────┘
│   TRC20/ │      │
│   BEP20) │      ▼
└────┬─────┘ ┌──────────┐
     │       │Generate  │
     ▼       │Reference │
┌──────────┐ │No. / QR  │
│Show      │ └────┬─────┘
│Deposit   │      │
│Address   │      ▼
│+ QR Code │ ┌──────────┐
└────┬─────┘ │Customer  │
     │       │Transfers │
     ▼       │to Exchange│
┌──────────┐ │Bank Acc  │
│Detect    │ └────┬─────┘
│On-chain  │      │
│Transaction│     ▼
│- Mempool │ ┌──────────┐
│- Monitor │ │Verify    │
│  Address │ │Bank      │
└────┬─────┘ │Transfer  │
     │       └────┬─────┘
     ▼            │
┌──────────┐      │
│Wait      │      │
│Confirmat-│      │
│ions      │      │
│- BTC: 3  │      │
│- ETH: 12 │      │
│- USDT: 12│      │
└────┬─────┘      │
     │            │
     └──────┬─────┘
            │
            ▼
┌─────────────────┐
│  AML Screening  │
│  - Address Risk │
│  - Transaction  │
│    Analysis     │
│  - Chainalysis  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Clean │  │Susp- │
│      │  │icious│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Hold + Manual Review
   │
   ▼
┌─────────────────┐
│  Credit Account │
│  - Update Bal.  │
│  - Notify User  │
│  - Txn History  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Select Deposit Type / เลือกประเภทการฝาก**
   - Crypto → เลือกเหรียญและ Network
   - Fiat (THB) → เลือกธนาคาร / PromptPay

2. **Crypto Deposit / ฝาก Crypto**
   - ระบบแสดง Deposit Address + QR Code
   - **สำคัญ:** ผู้ใช้ต้องเลือก Network ให้ถูกต้อง (ส่งผิด Network = สูญเงิน)
   - ตรวจจับธุรกรรมบน Blockchain (Monitor Mempool + Address)

3. **Confirmations / รอการยืนยัน**
   - BTC: 3 Confirmations (~30 นาที)
   - ETH: 12 Confirmations (~3 นาที)
   - USDT (TRC-20): 20 Confirmations (~1 นาที)
   - จำนวน Confirmation ขึ้นอยู่กับมูลค่าธุรกรรม (ยิ่งสูงยิ่งต้องรอมาก)

4. **Fiat Deposit / ฝากเงินบาท**
   - สร้างเลขอ้างอิง (Reference Number)
   - ลูกค้าโอนเงินไปยังบัญชี Exchange
   - ระบบตรวจสอบยอดโอน (Auto-matching หรือ Manual)

5. **AML Screening / ตรวจสอบ AML**
   - ตรวจสอบ Address Risk Score (ผ่าน Chainalysis / Elliptic)
   - วิเคราะห์ที่มาของเงิน (Source of Funds)
   - ธุรกรรมสะอาด → เครดิตบัญชี
   - ธุรกรรมน่าสงสัย → Hold + Manual Review

6. **Credit Account / เครดิตเข้าบัญชี**
   - อัปเดต Balance ทันที
   - ส่ง Notification แจ้งผู้ใช้
   - บันทึกประวัติธุรกรรม

---

### 6. Withdrawal Flow / Flow การถอนเงิน

```
┌─────────────────┐
│  Initiate       │
│  Withdrawal     │
│  - Select Coin  │
│  - Enter Address│
│  - Enter Amount │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Whitelist      │
│  Check          │
│  - Is Address   │
│    Whitelisted? │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│White-│  │Not White- │
│listed│  │listed    │
└──┬───┘  └────┬─────┘
   │           │
   │           └──► Add to Whitelist
   │                (24h Cooldown)
   │
   ▼
┌─────────────────┐
│  2FA            │
│  Verification   │
│  - Google Auth  │
│  - Email Code   │
│  - SMS Code     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Verif-│  │Failed│
│ied   │  │      │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Block + Alert
   │
   ▼
┌─────────────────┐
│  AML Check      │
│  - Destination  │
│    Address Risk │
│  - Amount Check │
│  - Velocity     │
│    Check        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Flag  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Manual Review
   │
   ▼
┌─────────────────┐
│  Process        │
│  Withdrawal     │
│  - Debit Balance│
│  - Deduct Fee   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Sign & Broad-  │
│  cast Txn       │
│  - Hot Wallet   │
│    Auto Sign    │
│  - Cold Wallet  │
│    Manual Sign  │
│    (if large)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Blockchain     │
│  Confirmation   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Withdrawal     │
│  Complete       │
│  - Txn Hash     │
│  - Notify User  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Initiate Withdrawal / เริ่มถอน**
   - เลือกเหรียญ + Network
   - กรอก Destination Address
   - กรอกจำนวนที่ต้องการถอน
   - แสดงค่าธรรมเนียม (Network Fee) + จำนวนที่จะได้รับ

2. **Whitelist Check / ตรวจสอบ Whitelist**
   - Address อยู่ใน Whitelist → ดำเนินการต่อ
   - ไม่อยู่ใน Whitelist → เพิ่มใน Whitelist (มี Cooldown 24 ชม.)
   - ป้องกันการถอนไป Address แปลกปลอมกรณีบัญชีถูกแฮก

3. **2FA Verification / ยืนยัน 2FA**
   - ใส่รหัส Google Authenticator
   - ใส่รหัสยืนยันจากอีเมล
   - ใส่ SMS OTP
   - ยืนยันไม่สำเร็จ → บล็อกการถอน + ส่ง Alert

4. **AML Check / ตรวจสอบ AML**
   - ตรวจสอบ Risk Score ของ Destination Address
   - ตรวจสอบจำนวนเงินกับเกณฑ์ (>฿50,000 ต้องรายงาน)
   - Velocity Check (ถอนบ่อยผิดปกติ?)
   - Flag → ส่ง Manual Review

5. **Process Withdrawal / ดำเนินการถอน**
   - หัก Balance จากบัญชีผู้ใช้
   - หักค่าธรรมเนียม Network

6. **Sign & Broadcast / ลงนามและส่งธุรกรรม**
   - จำนวนน้อย → Hot Wallet Auto Sign
   - จำนวนมาก → Cold Wallet Manual Sign (ต้อง Multi-Sig)
   - Broadcast Transaction ไปยัง Blockchain Network

7. **Completion / เสร็จสิ้น**
   - รอ Blockchain Confirmation
   - แจ้ง Transaction Hash ให้ผู้ใช้ตรวจสอบ
   - อัปเดตประวัติธุรกรรม

---

### 7. Staking Flow / Flow การ Staking

```
┌─────────────────┐
│  Select Asset   │
│  to Stake       │
│  - ETH          │
│  - SOL          │
│  - DOT          │
│  - ADA          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  View Staking   │
│  Options        │
│  - APY %        │
│  - Lock Period  │
│  - Min Stake    │
│  - Flexible /   │
│    Fixed        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Lock    │
│  Period         │
│  - Flexible     │
│    (Anytime)    │
│  - 30 Days      │
│  - 60 Days      │
│  - 90 Days      │
│  - 120 Days     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Enter Stake    │
│  Amount         │
│  - Min Required │
│  - Max Cap      │
│  - Est. Reward  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Confirm &      │
│  Stake          │
│  - Lock Tokens  │
│  - Move to      │
│    "Staked" Bal │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Staking Active │
│  - Start Date   │
│  - End Date     │
│  - Daily Reward │
│    Accrual      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────────┐ ┌──────────┐
│  Earn    │ │  Early   │
│  Rewards │ │  Unstake │
│  (Daily) │ │  (Penalty│
└────┬─────┘ │  if Fixed│
     │       └────┬─────┘
     │            │
     └──────┬─────┘
            │
            ▼
┌─────────────────┐
│  Lock Period    │
│  Ends           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Unstake        │
│  - Return Tokens│
│  - to Available │
│    Balance      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Claim Rewards  │
│  - Total Earned │
│  - Auto-compound│
│    (Optional)   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Select Asset / เลือกเหรียญที่จะ Stake**
   - เลือกจากรายการเหรียญที่รองรับ (ETH, SOL, DOT, ADA, etc.)
   - ดูอัตราผลตอบแทน (APY) ของแต่ละเหรียญ

2. **View Staking Options / ดูตัวเลือก Staking**
   - APY (Annual Percentage Yield) — ผลตอบแทนต่อปี
   - Lock Period — ระยะเวลาล็อค
   - Minimum Stake — จำนวนขั้นต่ำ
   - Flexible (ถอนได้ตลอด) / Fixed (ล็อคระยะเวลา)

3. **Select Lock Period / เลือกระยะเวลาล็อค**
   - Flexible: ถอนได้ตลอดเวลา (APY ต่ำกว่า)
   - 30/60/90/120 วัน: ล็อคตามกำหนด (APY สูงกว่า)
   - ยิ่งล็อคนาน → APY ยิ่งสูง

4. **Enter Stake Amount / กรอกจำนวน**
   - ตรวจสอบ Minimum/Maximum
   - แสดง Estimated Reward (ผลตอบแทนโดยประมาณ)

5. **Confirm & Stake / ยืนยันและ Stake**
   - ล็อค Token ไว้ใน Staking Contract
   - ย้ายยอดจาก "Available" ไป "Staked"

6. **Earn Rewards / รับผลตอบแทน**
   - ผลตอบแทนสะสมทุกวัน (Daily Accrual)
   - Auto-compound (ทบต้น) — ทำให้ APY สูงขึ้น
   - ดูผลตอบแทนสะสมได้แบบ Real-time

7. **Unstake & Claim / ถอนและรับผลตอบแทน**
   - ครบกำหนด → Unstake ได้โดยไม่มีค่าปรับ
   - Early Unstake → มีค่าปรับ (เฉพาะ Fixed Term)
   - Claim Rewards → รับผลตอบแทนเข้า Available Balance

---

### 8. Liquidity Pool / DeFi Flow / Flow Liquidity Pool และ DeFi

```
┌─────────────────┐
│  Select         │
│  Liquidity Pool │
│  - ETH/USDT    │
│  - BTC/USDT    │
│  - etc.         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  View Pool Info │
│  - APY          │
│  - TVL (Total   │
│    Value Locked)│
│  - Volume 24h   │
│  - Fee Tier     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Provide        │
│  Liquidity      │
│  - Token A Amt  │
│  - Token B Amt  │
│  - Ratio 50:50  │
│  - Slippage     │
│    Tolerance    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Confirm &      │
│  Add Liquidity  │
│  - Lock Tokens  │
│  - Receive      │
│    LP Tokens    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  LP Position    │
│  Active         │
│  - Pool Share % │
│  - Fee Earned   │
│  - IL Tracker   │
│    (Impermanent │
│     Loss)       │
└────────┬────────┘
         │
    ┌────┴────────┐
    │             │
    ▼             ▼
┌──────────┐ ┌──────────┐
│  Yield   │ │  Monitor │
│  Farming │ │  Imperma-│
│  - Stake │ │  nent    │
│  LP Token│ │  Loss    │
│  - Extra │ │  - Price │
│  Rewards │ │  Diverge │
│          │ │  - Est.  │
│          │ │  Loss %  │
└────┬─────┘ └────┬─────┘
     │             │
     └──────┬──────┘
            │
            ▼
┌─────────────────┐
│  Withdraw       │
│  Liquidity      │
│  - Return LP    │
│    Tokens       │
│  - Receive      │
│    Token A + B  │
│  - Collect Fees │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Net Return     │
│  = Fees Earned  │
│  + Farm Rewards │
│  - Impermanent  │
│    Loss         │
│  = Total Profit │
│    / Loss       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Select Liquidity Pool / เลือก Liquidity Pool**
   - เลือก Trading Pair (เช่น ETH/USDT, BTC/USDT)
   - ดู APY, TVL, Volume 24h

2. **View Pool Info / ดูข้อมูล Pool**
   - APY — ผลตอบแทนรวม (Trading Fee + Farm Rewards)
   - TVL (Total Value Locked) — มูลค่ารวมที่ล็อคใน Pool
   - Fee Tier — อัตราค่าธรรมเนียม (0.05%, 0.3%, 1%)

3. **Provide Liquidity / ให้สภาพคล่อง**
   - ใส่ Token A และ Token B ในอัตราส่วน 50:50 (มูลค่า)
   - ตั้ง Slippage Tolerance (0.1% - 5%)
   - ตรวจสอบ Price Impact

4. **Receive LP Tokens / รับ LP Tokens**
   - ได้รับ LP Token เป็นหลักฐานการให้สภาพคล่อง
   - LP Token แทนสัดส่วนใน Pool

5. **Yield Farming / ฟาร์มผลตอบแทน**
   - นำ LP Token ไป Stake ใน Farm
   - รับ Reward เพิ่มเติม (Exchange Token)
   - Double Dip: ได้ทั้ง Trading Fee + Farm Reward

6. **Monitor Impermanent Loss / ติดตาม Impermanent Loss**
   - เกิดเมื่อราคา Token ใน Pool เปลี่ยนแปลง
   - ราคา Diverge มาก → IL สูง
   - ดูค่า IL โดยประมาณแบบ Real-time
   - ถ้า Fee Earned > IL → ยังคุ้ม

7. **Withdraw Liquidity / ถอนสภาพคล่อง**
   - คืน LP Token → รับ Token A + Token B กลับ
   - จำนวน Token ที่ได้กลับอาจต่างจากตอนฝาก (เพราะ IL)
   - เก็บ Trading Fee ที่สะสม

8. **Net Return / ผลตอบแทนสุทธิ**
   - Net = Fees Earned + Farm Rewards - Impermanent Loss
   - ถ้า Net > 0 → กำไร
   - ถ้า Net < 0 → ขาดทุน

---

### 9. Security Flow / Flow ระบบรักษาความปลอดภัย

```
┌─────────────────┐
│  Security       │
│  Layers         │
└────────┬────────┘
         │
    ┌────┼────────────┬──────────┬──────────┐
    │    │            │          │          │
    ▼    ▼            ▼          ▼          ▼
┌──────┐┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐
│ 2FA  ││Anti- │ │API   │ │W/D   │ │Cold  │
│      ││Phish-│ │Key   │ │White-│ │Stora-│
│      ││ing   │ │Mgmt  │ │list  │ │ge    │
└──┬───┘└──┬───┘ └──┬───┘ └──┬───┘ └──┬───┘
   │       │        │        │        │
   ▼       ▼        ▼        ▼        ▼
┌──────┐┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐
│Google││Custom│ │Create│ │Add   │ │80%   │
│Auth  ││Code  │ │API   │ │Addre-│ │Assets│
│+SMS  ││in    │ │Key   │ │ss to │ │in    │
│+Email││Emails│ │Pair  │ │White-│ │Cold  │
│      ││      │ │      │ │list  │ │      │
└──┬───┘└──┬───┘ └──┬───┘ └──┬───┘ └──┬───┘
   │       │        │        │        │
   ▼       ▼        ▼        ▼        ▼
┌──────┐┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐
│Login ││Verify││Set   │ │24h   │ │Multi │
│W/D   ││Code  ││Permi-│ │Cool  │ │Sig   │
│Change││Before││ssions│ │down  │ │3-of-5│
│Set   ││Click ││& IP  │ │Period│ │HSM   │
│tings ││      ││White │ │      │ │      │
└──────┘└──────┘ └──────┘ └──────┘ └──────┘

┌─────────────────┐
│  Additional     │
│  Security       │
│  Measures       │
└────────┬────────┘
         │
    ┌────┼────────────┬──────────┐
    │    │            │          │
    ▼    ▼            ▼          ▼
┌──────┐┌──────┐ ┌──────┐ ┌──────────┐
│DDoS  ││Rate  │ │WAF   │ │Anomaly   │
│Prot- ││Limit-│ │      │ │Detection │
│ection││ing   │ │      │ │          │
└──┬───┘└──┬───┘ └──┬───┘ └────┬─────┘
   │       │        │          │
   ▼       ▼        ▼          ▼
┌──────┐┌──────┐ ┌──────┐ ┌──────────┐
│Cloud-││API   │ │SQL   │ │Unusual   │
│flare/││Req/  │ │Inject││Login/    │
│AWS   ││Sec   │ │XSS   │ │Trading   │
│Shield││Limit │ │Block │ │Pattern   │
│      ││      │ │      │ │→ Alert   │
└──────┘└──────┘ └──────┘ └──────────┘
```

**ขั้นตอนการทำงาน:**

1. **2FA (Two-Factor Authentication) / การยืนยันตัวตน 2 ชั้น**
   - Google Authenticator (TOTP)
   - SMS OTP + Email OTP
   - บังคับใช้สำหรับ: Login, Withdrawal, Security Settings Change
   - รองรับ Hardware Key (YubiKey) สำหรับ VIP

2. **Anti-Phishing Code / รหัสป้องกันฟิชชิ่ง**
   - ผู้ใช้ตั้งรหัสส่วนตัว (เช่น "MyCode123")
   - ทุกอีเมลจาก Exchange จะแสดงรหัสนี้
   - ถ้าอีเมลไม่มีรหัส = อีเมลปลอม

3. **API Key Management / จัดการ API Key**
   - สร้าง API Key Pair (Key + Secret)
   - ตั้ง Permission (Read Only, Trade, Withdrawal)
   - IP Whitelist สำหรับ API Access
   - Expiry Date (ตั้งวันหมดอายุ)

4. **Withdrawal Whitelist / รายการ Address ที่อนุญาต**
   - เพิ่ม Address ใหม่ → 24 ชม. Cooldown
   - ถอนได้เฉพาะ Address ใน Whitelist
   - ลบ Address → ต้องยืนยัน 2FA

5. **Cold Storage / การเก็บรักษาแบบออฟไลน์**
   - 80% ของทรัพย์สินทั้งหมดเก็บใน Cold Wallet
   - ใช้ Multi-Signature (3-of-5)
   - HSM (Hardware Security Module) เก็บ Private Key
   - การถอนจาก Cold Wallet ต้องอนุมัติหลายชั้น

6. **DDoS Protection / ป้องกัน DDoS**
   - ใช้ Cloudflare / AWS Shield
   - Rate Limiting ต่อ IP / ต่อ Account
   - WAF (Web Application Firewall) ป้องกัน SQL Injection, XSS

7. **Anomaly Detection / ตรวจจับความผิดปกติ**
   - Login จาก IP / Device ใหม่ → Email Alert + ยืนยัน
   - Trading Pattern ผิดปกติ → Flag for Review
   - Withdrawal ยอดสูงผิดปกติ → Delay + Manual Review
   - Account Lockdown อัตโนมัติเมื่อตรวจพบภัยคุกคาม

---

## 📝 Notes / หมายเหตุ

### Blockchain Integration / การเชื่อมต่อ Blockchain

| Blockchain | Consensus | Block Time | Confirmations | คำอธิบาย |
| --- | --- | --- | --- | --- |
| Bitcoin (BTC) | PoW | ~10 min | 3-6 | เหรียญหลัก |
| Ethereum (ETH) | PoS | ~12 sec | 12-64 | Smart Contract, DeFi |
| BNB Chain (BSC) | PoSA | ~3 sec | 15 | ค่าธรรมเนียมต่ำ |
| Solana (SOL) | PoH + PoS | ~0.4 sec | 32 | ความเร็วสูง |
| Tron (TRX) | DPoS | ~3 sec | 20 | USDT TRC-20 |
| Polygon (MATIC) | PoS | ~2 sec | 128 | Layer 2 Ethereum |

### Security (Cold Storage, Multi-Sig) / ความปลอดภัย

- **Hot Wallet:** ≤5% ของทรัพย์สินทั้งหมด, สำหรับ Withdrawal อัตโนมัติ
- **Cold Wallet:** ≥80% ของทรัพย์สินทั้งหมด, ออฟไลน์ 100%
- **Multi-Signature:** ต้องมีผู้อนุมัติหลายคน (3-of-5 หรือ 4-of-7)
- **HSM:** เก็บ Private Key ใน Hardware Security Module
- **Key Ceremony:** พิธีสร้าง Key มีพยานและบันทึกวิดีโอ
- **Penetration Testing:** ทดสอบเจาะระบบทุก 6 เดือน
- **Bug Bounty Program:** รางวัลสำหรับผู้รายงานช่องโหว่

### Regulatory / กฎระเบียบ

| กฎระเบียบ | คำอธิบาย |
| --- | --- |
| พ.ร.ก. สินทรัพย์ดิจิทัล พ.ศ. 2561 | กฎหมายหลักที่กำกับดูแล Digital Asset Exchange |
| ก.ล.ต. (SEC Thailand) | หน่วยงานกำกับดูแลตลาดทุนและสินทรัพย์ดิจิทัล |
| ปปง. (AMLO) | สำนักงานป้องกันและปราบปรามการฟอกเงิน |
| Travel Rule | ส่งข้อมูลผู้ส่ง/ผู้รับเมื่อโอนเกินเกณฑ์ |
| PDPA | พ.ร.บ. คุ้มครองข้อมูลส่วนบุคคล |
| Tax Reporting | รายงานภาษีกำไรจากสินทรัพย์ดิจิทัล (15% WHT) |

### Scalability / ความสามารถรองรับ

- **Matching Engine:** รองรับ 1,000,000+ orders/วินาที
- **WebSocket Connections:** 500,000+ concurrent connections
- **API Throughput:** 100,000+ requests/วินาที
- **Market Data Latency:** < 10ms จาก Matching Engine → User
- **Database:** Time-series DB สำหรับ Market Data, PostgreSQL + Redis สำหรับ Trading
- **Architecture:** Microservices + Event-driven (Kafka)
- **Deployment:** Kubernetes + Auto-scaling
- **CDN:** Global CDN สำหรับ Static Content + WebSocket Edge Servers
