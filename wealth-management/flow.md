# Wealth Management System Flow / Flow ระบบบริหารความมั่งคั่ง

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบบริหารความมั่งคั่ง (Wealth Management) ครอบคลุมกระบวนการตั้งแต่การรับลูกค้า การประเมินความเสี่ยง การจัดพอร์ตลงทุน Robo-Advisory การปรับสมดุลพอร์ต การรายงานผลตอบแทน การวางแผน Tax-Loss Harvesting ไปจนถึง Goal-Based Planning

---

## 🔄 Core Flows / Flow หลัก

### 1. Client Onboarding Flow / Flow การรับลูกค้าใหม่

```
┌─────────────────┐
│  Client         │
│  Registration   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  KYC / AML      │
│  Verification   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Request Resubmission / Reject
   │
   ▼
┌─────────────────┐
│  Accredited     │
│  Investor Check │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Suitability    │
│  Assessment     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Advisory       │
│  Agreement      │
│  Signing        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Custody &      │
│  Brokerage      │
│  Account Setup  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Initial Fund   │
│  Transfer       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Client Registration / ลงทะเบียนลูกค้า**
   - รับข้อมูลส่วนบุคคล (ชื่อ, ที่อยู่, อาชีพ)
   - บันทึกข้อมูลทางการเงิน (Net Worth, Income)
   - บันทึก Source of Wealth / Source of Funds
   - กำหนด Relationship Manager (RM)

2. **KYC / AML Verification / ตรวจสอบ KYC และ AML**
   - ตรวจสอบเอกสารยืนยันตัวตน
   - ตรวจสอบ PEP (Politically Exposed Person)
   - ตรวจสอบ Sanctions List / Watchlist
   - ตรวจสอบ Source of Wealth ว่าเหมาะสม

3. **Accredited Investor Check / ตรวจสอบคุณสมบัตินักลงทุน**
   - ตรวจสอบสถานะนักลงทุนรายใหญ่ (High Net Worth)
   - ตรวจสอบสถานะนักลงทุนสถาบัน (Institutional)
   - กำหนดประเภทนักลงทุน (Retail / Accredited / Institutional)
   - กำหนดผลิตภัณฑ์ที่เข้าถึงได้ตามประเภท

4. **Suitability Assessment / ประเมินความเหมาะสม**
   - ประเมินความรู้ด้านการลงทุน (Investment Knowledge)
   - ประเมินประสบการณ์การลงทุน (Experience)
   - ประเมินวัตถุประสงค์การลงทุน (Objectives)
   - ประเมินสถานะทางการเงิน (Financial Situation)

5. **Advisory Agreement Signing / ลงนามสัญญาที่ปรึกษา**
   - ลงนาม Investment Management Agreement (IMA)
   - ลงนาม Discretionary / Non-Discretionary Mandate
   - กำหนดขอบเขตการลงทุน (Investment Guidelines)
   - กำหนดค่าธรรมเนียม (Management Fee, Performance Fee)

6. **Custody & Brokerage Account Setup / ตั้งค่าบัญชีรับฝากและซื้อขาย**
   - เปิดบัญชี Custody Account
   - เปิดบัญชี Brokerage Account
   - เชื่อมต่อกับ Trading Platform
   - ตั้งค่าการรายงาน

7. **Initial Fund Transfer / โอนเงินลงทุนเริ่มต้น**
   - ลูกค้าโอนเงินเข้าบัญชี
   - ตรวจสอบ Source of Funds
   - บันทึก AUM (Assets Under Management)
   - พร้อมสำหรับการจัดพอร์ต

---

### 2. Risk Profiling Flow / Flow การประเมินความเสี่ยงของลูกค้า

```
┌─────────────────┐
│  Risk           │
│  Questionnaire  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Score          │
│  Calculation    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Risk Profile   │
│  Classification │
└────────┬────────┘
         │
    ┌────┼────────────┐
    │    │            │
    ▼    ▼            ▼
┌────┐┌───────┐┌─────────┐
│Cons││Moder  ││Aggre    │
│erv ││ate    ││ssive    │
└──┬─┘└──┬────┘└──┬──────┘
   │     │        │
   └──┬──┴────────┘
      │
      ▼
┌─────────────────┐
│  Map to Model   │
│  Portfolio      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Client         │
│  Confirmation   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Periodic       │
│  Re-assessment  │
│  (Annual)       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Risk Questionnaire / แบบสอบถามความเสี่ยง**
   - ถามเกี่ยวกับระยะเวลาลงทุน (Investment Horizon)
   - ถามเกี่ยวกับเป้าหมายการลงทุน (Return Expectation)
   - ถามเกี่ยวกับความทนทานต่อการขาดทุน (Loss Tolerance)
   - ถามเกี่ยวกับประสบการณ์ตลาดผันผวน (Volatility Experience)
   - ถามเกี่ยวกับสัดส่วนสินทรัพย์ลงทุน (% of Total Wealth)

2. **Score Calculation / คำนวณคะแนน**
   - ให้คะแนนแต่ละคำตอบ (Weighted Score)
   - คำนวณ Risk Tolerance Score
   - คำนวณ Risk Capacity Score
   - รวมคะแนนเป็น Overall Risk Score

3. **Risk Profile Classification / จัดกลุ่มโปรไฟล์ความเสี่ยง**
   - **Conservative (อนุรักษ์นิยม)**: Score 1-3 → เน้น Fixed Income, Preservation
   - **Moderate (ปานกลาง)**: Score 4-6 → ผสมระหว่าง Equity + Fixed Income
   - **Aggressive (เชิงรุก)**: Score 7-10 → เน้น Equity, Alternative Investments

4. **Map to Model Portfolio / จับคู่กับพอร์ตต้นแบบ**
   - เลือก Model Portfolio ที่เหมาะสม
   - แสดง Asset Allocation ที่แนะนำ
   - แสดงผลตอบแทนคาดหวังและความเสี่ยง
   - แสดง Historical Performance ของพอร์ตต้นแบบ

5. **Client Confirmation / ลูกค้ายืนยัน**
   - นำเสนอผลประเมินให้ลูกค้า
   - ลูกค้ายืนยันหรือปรับเปลี่ยน Risk Profile
   - บันทึก Suitability Acknowledgment
   - หากลูกค้าเลือก Profile ที่สูงกว่า → บันทึก Override Reason

6. **Periodic Re-assessment / ประเมินใหม่เป็นระยะ**
   - ทบทวน Risk Profile ทุกปี
   - ทบทวนเมื่อมีเหตุการณ์สำคัญ (Life Event)
   - อัปเดตตามสถานะทางการเงินที่เปลี่ยน
   - แจ้งเตือน RM เมื่อครบกำหนดทบทวน

---

### 3. Portfolio Construction Flow / Flow การจัดพอร์ตลงทุน

```
┌─────────────────┐
│  Define         │
│  Investment     │
│  Universe       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Strategic      │
│  Asset          │
│  Allocation     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Security       │
│  Selection      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Portfolio      │
│  Optimization   │
│  (MVO/BL)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Compliance     │
│  Pre-Trade      │
│  Check          │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Adjust Allocation
   │
   ▼
┌─────────────────┐
│  Order          │
│  Execution      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Post-Trade     │
│  Settlement     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Define Investment Universe / กำหนดจักรวาลการลงทุน**
   - กำหนดสินทรัพย์ที่ลงทุนได้ (Equities, Bonds, Funds, ETFs, Alternatives)
   - กรองตาม Liquidity Requirements
   - กรองตาม ESG Criteria (ถ้าลูกค้าต้องการ)
   - กรองตาม Regulatory Restrictions

2. **Strategic Asset Allocation / จัดสรรสินทรัพย์เชิงกลยุทธ์**
   - กำหนด Long-term Target Allocation ตาม Risk Profile
   - กำหนดสัดส่วน Equity / Fixed Income / Alternatives / Cash
   - กำหนด Geographic Allocation (Domestic / International)
   - กำหนด Sector/Industry Allocation

3. **Security Selection / คัดเลือกหลักทรัพย์**
   - วิเคราะห์ Fundamental (PE, PB, ROE, Dividend Yield)
   - วิเคราะห์ Technical Indicators
   - ใช้ Quantitative Screening Model
   - พิจารณา Fund Rating (Morningstar, etc.)

4. **Portfolio Optimization / ปรับพอร์ตให้เหมาะสมที่สุด**
   - ใช้ Mean-Variance Optimization (MVO)
   - ใช้ Black-Litterman Model สำหรับ Views
   - คำนวณ Efficient Frontier
   - พิจารณา Tracking Error Budget

5. **Compliance Pre-Trade Check / ตรวจสอบ Compliance ก่อนซื้อขาย**
   - ตรวจสอบ Concentration Limit (สัดส่วนต่อหลักทรัพย์)
   - ตรวจสอบ Sector Limit
   - ตรวจสอบ Investment Restriction ตาม IMA
   - ตรวจสอบ Regulatory Limit

6. **Order Execution / ส่งคำสั่งซื้อขาย**
   - สร้าง Order ในระบบ OMS (Order Management System)
   - เลือกวิธีส่งคำสั่ง (Market / Limit / TWAP / VWAP)
   - ส่งคำสั่งไปยัง Broker / Exchange
   - ติดตามการจับคู่คำสั่ง (Fill Status)

7. **Post-Trade Settlement / การชำระราคาหลังซื้อขาย**
   - ยืนยันรายการซื้อขาย (Trade Confirmation)
   - ชำระราคา T+2 (Equities) หรือ T+1 (Bonds)
   - อัปเดต Portfolio Holdings
   - บันทึกรายการใน Custody Account

---

### 4. Robo-Advisory Flow / Flow ระบบที่ปรึกษาอัตโนมัติ

```
┌─────────────────┐
│  User           │
│  Sign Up        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Online Risk    │
│  Assessment     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Algorithm      │
│  Selects Model  │
│  Portfolio      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Display        │
│  Recommended    │
│  Portfolio      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Accept│  │Modify│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Adjust Preferences ──┐
   │                                   │
   │◄──────────────────────────────────┘
   │
   ▼
┌─────────────────┐
│  Fund Account   │
│  & Auto-Invest  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Continuous     │
│  Monitoring &   │
│  Auto-Rebalance │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **User Sign Up / สมัครใช้งาน**
   - สมัครผ่าน Web/Mobile App
   - KYC แบบ Digital (e-KYC)
   - เชื่อมต่อบัญชีธนาคาร
   - กำหนดยอดลงทุนเริ่มต้น (Minimum Investment)

2. **Online Risk Assessment / ประเมินความเสี่ยงออนไลน์**
   - ตอบแบบสอบถาม 10-15 ข้อ
   - ระบบคำนวณ Risk Score อัตโนมัติ
   - แสดงผลลัพธ์ Risk Profile ทันที
   - ให้ความรู้เกี่ยวกับความเสี่ยงการลงทุน

3. **Algorithm Selects Model Portfolio / อัลกอริทึมเลือกพอร์ตต้นแบบ**
   - จับคู่ Risk Score กับ Model Portfolio
   - คำนวณ Asset Allocation อัตโนมัติ
   - เลือก ETF/Fund ที่เหมาะสม (Low-cost Index Funds)
   - ปรับตาม Tax Efficiency

4. **Display Recommended Portfolio / แสดงพอร์ตที่แนะนำ**
   - แสดง Asset Allocation แบบ Visual (Pie Chart)
   - แสดง Expected Return & Risk
   - แสดง Historical Backtest
   - แสดงค่าธรรมเนียมทั้งหมด (All-in Fee)

5. **Fund Account & Auto-Invest / เติมเงินและลงทุนอัตโนมัติ**
   - โอนเงินเข้าบัญชีลงทุน
   - ซื้อหน่วยลงทุนตาม Allocation ที่กำหนด
   - ตั้ง DCA (Dollar-Cost Averaging) อัตโนมัติ
   - ตั้งค่า Auto-Invest เมื่อเงินเข้า

6. **Continuous Monitoring & Auto-Rebalance / ติดตามและปรับสมดุลอัตโนมัติ**
   - ติดตาม Portfolio Drift ทุกวัน
   - ปรับสมดุลอัตโนมัติเมื่อ Drift เกิน Threshold
   - แจ้งเตือนลูกค้าเมื่อมีการปรับ
   - รายงานผลตอบแทนเป็นระยะ

---

### 5. Rebalancing Flow / Flow การปรับสมดุลพอร์ตลงทุน

```
┌─────────────────┐
│  Trigger        │
│  Rebalance      │
└────────┬────────┘
         │
    ┌────┼────────┐
    │    │        │
    ▼    ▼        ▼
┌────┐┌─────┐┌──────┐
│Time││Drift││Event │
│Base││Base ││Based │
└──┬─┘└──┬──┘└──┬───┘
   │     │      │
   └──┬──┴──────┘
      │
      ▼
┌─────────────────┐
│  Calculate      │
│  Current vs     │
│  Target Alloc   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Trade List     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Tax Impact     │
│  Analysis       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Pre-Trade      │
│  Compliance     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Adjust Trade List
   │
   ▼
┌─────────────────┐
│  Execute        │
│  Rebalance      │
│  Trades         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Post-Rebalance │
│  Report         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Trigger Rebalance / สิ่งที่กระตุ้นการปรับสมดุล**
   - **Time-Based**: ปรับสมดุลตามรอบ (Monthly / Quarterly / Annually)
   - **Drift-Based**: ปรับเมื่อ Allocation Drift เกิน Threshold (เช่น ±5%)
   - **Event-Based**: ปรับเมื่อมีเงินเข้า/ออก, เปลี่ยน Risk Profile, Market Event

2. **Calculate Current vs Target Allocation / เปรียบเทียบ Allocation ปัจจุบันกับเป้าหมาย**
   - คำนวณ Current Weight ของแต่ละ Asset Class
   - เปรียบเทียบกับ Target Weight
   - คำนวณ Deviation (Drift) แต่ละ Asset Class
   - ระบุ Over-weight / Under-weight Positions

3. **Generate Trade List / สร้างรายการซื้อขาย**
   - คำนวณจำนวนที่ต้องซื้อ/ขายแต่ละหลักทรัพย์
   - พิจารณา Lot Size / Minimum Trade Size
   - จัดลำดับความสำคัญการซื้อขาย
   - พิจารณา Transaction Cost

4. **Tax Impact Analysis / วิเคราะห์ผลกระทบภาษี**
   - ตรวจสอบ Capital Gain/Loss ที่จะเกิดจากการขาย
   - คำนวณ Tax Liability
   - พิจารณา Tax-Loss Harvesting Opportunities
   - เปรียบเทียบ Tax Cost vs Drift Cost

5. **Execute Rebalance Trades / ส่งคำสั่งปรับสมดุล**
   - ส่งคำสั่งขาย Over-weight Positions ก่อน
   - รอ Settlement แล้วซื้อ Under-weight Positions
   - หรือส่งพร้อมกันถ้ามี Cash Buffer
   - ติดตาม Fill Rate

6. **Post-Rebalance Report / รายงานหลังปรับสมดุล**
   - สรุปรายการซื้อขายที่เกิดขึ้น
   - แสดง New Allocation vs Target
   - แสดง Trading Cost
   - แสดง Tax Impact
   - ส่งรายงานให้ลูกค้า

---

### 6. Performance Reporting Flow / Flow การรายงานผลตอบแทน

```
┌─────────────────┐
│  Collect        │
│  Market Data    │
│  & Valuations   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Portfolio      │
│  Returns        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Attribution    │
│  Analysis       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Benchmark      │
│  Comparison     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Risk Metrics   │
│  Calculation    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Client Report  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Deliver to     │
│  Client         │
│  (Portal/Email) │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Collect Market Data & Valuations / รวบรวมข้อมูลตลาดและมูลค่า**
   - ดึงราคาตลาดล่าสุด (End-of-Day / Real-time)
   - คำนวณ NAV ของกองทุน
   - Mark-to-Market สำหรับ OTC Instruments
   - รวบรวม Corporate Actions (Dividend, Split)

2. **Calculate Portfolio Returns / คำนวณผลตอบแทนพอร์ต**
   - คำนวณ Time-Weighted Return (TWR)
   - คำนวณ Money-Weighted Return (MWR / IRR)
   - คำนวณ Since Inception Return
   - คำนวณ YTD, 1Y, 3Y, 5Y Returns

3. **Attribution Analysis / วิเคราะห์ที่มาของผลตอบแทน**
   - วิเคราะห์ Asset Allocation Effect
   - วิเคราะห์ Security Selection Effect
   - วิเคราะห์ Currency Effect
   - วิเคราะห์ Interaction Effect

4. **Benchmark Comparison / เปรียบเทียบกับ Benchmark**
   - เลือก Benchmark ที่เหมาะสม (SET Index, MSCI World, Blended)
   - คำนวณ Excess Return (Alpha)
   - คำนวณ Tracking Error
   - คำนวณ Information Ratio

5. **Risk Metrics Calculation / คำนวณตัวชี้วัดความเสี่ยง**
   - คำนวณ Standard Deviation (Volatility)
   - คำนวณ Sharpe Ratio
   - คำนวณ Maximum Drawdown
   - คำนวณ VaR (Value at Risk)
   - คำนวณ Sortino Ratio

6. **Generate Client Report / สร้างรายงานให้ลูกค้า**
   - สร้าง Portfolio Summary (Holdings, Allocation)
   - สร้าง Performance Chart
   - สร้าง Transaction Summary
   - สร้าง Fee Summary

7. **Deliver to Client / ส่งมอบรายงาน**
   - เผยแพร่บน Client Portal
   - ส่ง Email พร้อม PDF Report
   - แจ้ง RM สำหรับ Meeting Review
   - จัดเก็บใน Document Archive

---

### 7. Tax-Loss Harvesting Flow / Flow การวางแผนขายขาดทุนเพื่อลดภาษี

```
┌─────────────────┐
│  Scan Portfolio  │
│  for Unrealized │
│  Losses         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Identify       │
│  Harvesting     │
│  Candidates     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Wash     │
│  Sale Rule      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│OK    │  │Wash  │
│      │  │Sale  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Skip / Defer
   │
   ▼
┌─────────────────┐
│  Find           │
│  Replacement    │
│  Security       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Tax Impact     │
│  Calculation    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Execute Sell   │
│  & Buy Replace  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Record Tax     │
│  Lots & Report  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Scan Portfolio for Unrealized Losses / สแกนพอร์ตหาขาดทุนที่ยังไม่รับรู้**
   - คำนวณ Unrealized Gain/Loss ทุกหลักทรัพย์
   - ระบุหลักทรัพย์ที่มี Unrealized Loss
   - จัดลำดับตามขนาดขาดทุน
   - พิจารณา Tax Lot ที่ดีที่สุดสำหรับการขาย

2. **Identify Harvesting Candidates / ระบุหลักทรัพย์ที่ควรขาย**
   - กรองเฉพาะที่ขาดทุนเพียงพอ (มากกว่า Transaction Cost)
   - พิจารณา Holding Period (Short-term vs Long-term)
   - พิจารณาผลกระทบต่อ Portfolio Allocation
   - ประเมิน Net Tax Benefit

3. **Check Wash Sale Rule / ตรวจสอบกฎ Wash Sale**
   - ตรวจสอบว่าไม่ได้ซื้อหลักทรัพย์เดียวกันใน 30 วันก่อนหน้า
   - ตรวจสอบว่าจะไม่ซื้อคืนภายใน 30 วัน
   - ตรวจสอบ Substantially Identical Securities
   - ถ้าเข้าเงื่อนไข Wash Sale → ข้ามไป

4. **Find Replacement Security / หาหลักทรัพย์ทดแทน**
   - เลือกหลักทรัพย์ที่มี Correlation สูงแต่ไม่ Identical
   - เช่น เปลี่ยนจาก ETF ผู้ให้บริการ A เป็น B (ดัชนีเดียวกัน)
   - รักษา Exposure ต่อ Asset Class/Sector เดิม
   - พิจารณา Tracking Error ของ Replacement

5. **Tax Impact Calculation / คำนวณผลกระทบภาษี**
   - คำนวณ Realized Loss จากการขาย
   - คำนวณ Tax Savings (Loss × Tax Rate)
   - หัก Transaction Cost
   - คำนวณ Net Tax Benefit

6. **Execute Sell & Buy Replacement / ส่งคำสั่งขายและซื้อทดแทน**
   - ขายหลักทรัพย์ที่ขาดทุน
   - ซื้อ Replacement Security ในจำนวนเทียบเท่า
   - บันทึก Cost Basis ของ Replacement
   - อัปเดต Tax Lot Records

7. **Record Tax Lots & Report / บันทึก Tax Lot และรายงาน**
   - บันทึก Realized Loss ในระบบภาษี
   - สร้างรายงาน Tax-Loss Harvesting Summary
   - เตรียมข้อมูลสำหรับ Tax Filing
   - ติดตาม Carryforward Losses

---

### 8. Goal-Based Planning Flow / Flow การวางแผนตามเป้าหมาย

```
┌─────────────────┐
│  Define         │
│  Financial      │
│  Goals          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Quantify Each  │
│  Goal           │
│  (Amount/Time)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Gap Analysis   │
│  (Current vs    │
│   Required)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Monte Carlo    │
│  Simulation     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Recommend      │
│  Strategy per   │
│  Goal           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Allocate       │
│  Assets to      │
│  Goal Buckets   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Monitor        │
│  Progress &     │
│  Adjust         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Define Financial Goals / กำหนดเป้าหมายทางการเงิน**
   - ระบุเป้าหมายแต่ละข้อ (เกษียณ, ซื้อบ้าน, การศึกษาบุตร, ท่องเที่ยว)
   - จัดลำดับความสำคัญ (Priority Ranking)
   - กำหนดประเภทเป้าหมาย (Essential / Aspirational / Legacy)
   - ระบุ Flexibility ของแต่ละเป้าหมาย

2. **Quantify Each Goal / กำหนดจำนวนเงินและระยะเวลา**
   - กำหนดจำนวนเงินที่ต้องการ (Target Amount)
   - กำหนดระยะเวลา (Time Horizon)
   - ปรับค่า Inflation (Future Value)
   - พิจารณา Lifestyle Inflation

3. **Gap Analysis / วิเคราะห์ส่วนต่าง**
   - คำนวณสินทรัพย์ปัจจุบัน (Current Assets)
   - คำนวณเงินออมรายเดือน (Monthly Savings)
   - คำนวณส่วนต่างที่ต้องปิด (Funding Gap)
   - ระบุว่าต้องลงทุนเพิ่มเท่าไร / ผลตอบแทนเท่าไร

4. **Monte Carlo Simulation / จำลองสถานการณ์แบบ Monte Carlo**
   - จำลอง 10,000+ สถานการณ์ตลาด
   - คำนวณ Probability of Success สำหรับแต่ละเป้าหมาย
   - แสดง Best/Worst/Expected Case
   - ระบุ Confidence Level (เช่น 80% โอกาสบรรลุ)

5. **Recommend Strategy per Goal / แนะนำกลยุทธ์ต่อเป้าหมาย**
   - เป้าหมายระยะสั้น (< 3 ปี): เน้น Fixed Income, Money Market
   - เป้าหมายระยะกลาง (3-10 ปี): ผสม Equity + Bond
   - เป้าหมายระยะยาว (> 10 ปี): เน้น Equity + Alternatives
   - แนะนำ Savings Rate ที่เหมาะสม

6. **Allocate Assets to Goal Buckets / จัดสรรสินทรัพย์ตาม Goal Bucket**
   - แบ่งเงินลงทุนเป็น Bucket ตามเป้าหมาย
   - จัดสรร Asset Allocation แต่ละ Bucket
   - เลือกหลักทรัพย์ที่เหมาะสม
   - ตั้งค่า Auto-Contribution แต่ละ Bucket

7. **Monitor Progress & Adjust / ติดตามความคืบหน้าและปรับเปลี่ยน**
   - แสดง Goal Progress Dashboard (% ที่บรรลุ)
   - แจ้งเตือนเมื่อ Off-Track
   - แนะนำการปรับ (เพิ่มเงินออม / ปรับ Allocation / ขยายเวลา)
   - ทบทวนเป้าหมายเมื่อมี Life Event (แต่งงาน, มีบุตร, เปลี่ยนงาน)

---

## 📝 Notes / หมายเหตุ

### Fiduciary Duty / หน้าที่ตามกฎหมาย
- ต้องทำหน้าที่เพื่อประโยชน์สูงสุดของลูกค้า (Best Interest)
- ต้องเปิดเผย Conflict of Interest ทั้งหมด
- ต้องให้คำแนะนำที่เหมาะสมกับ Risk Profile (Suitability)
- ต้องจัดทำ Best Execution สำหรับคำสั่งซื้อขาย
- ต้องเก็บบันทึกการให้คำแนะนำทั้งหมด (Record Keeping)

### Regulatory Compliance / การปฏิบัติตามกฎระเบียบ
- ปฏิบัติตาม พ.ร.บ.หลักทรัพย์และตลาดหลักทรัพย์
- ปฏิบัติตาม ก.ล.ต. (SEC) Rules สำหรับ Investment Advisory
- ปฏิบัติตาม AML/CFT Requirements
- รายงาน Suspicious Transaction Report (STR)
- ปฏิบัติตาม PDPA สำหรับข้อมูลลูกค้า

### Investment Models / แบบจำลองการลงทุน
- **Modern Portfolio Theory (MPT)**: การกระจายความเสี่ยง + Efficient Frontier
- **Black-Litterman Model**: ผสม Market Equilibrium + Investor Views
- **Factor Investing**: ลงทุนตาม Factor (Value, Momentum, Quality, Size)
- **Risk Parity**: จัดสรรตามสัดส่วนความเสี่ยง ไม่ใช่จำนวนเงิน
- **Liability-Driven Investing (LDI)**: จัดการสินทรัพย์ให้ตรงกับหนี้สิน

### Integration / การเชื่อมต่อระบบ
- **Market Data Provider**: Bloomberg, Reuters, SET Datafeed
- **Order Management System (OMS)**: ส่งคำสั่งซื้อขาย
- **Custody System**: บันทึก Holdings, Corporate Actions
- **CRM System**: ข้อมูลลูกค้า, RM Assignment
- **Compliance System**: Pre/Post Trade Compliance Check
- **Tax System**: คำนวณและรายงานภาษี
- **Reporting Engine**: สร้างรายงานอัตโนมัติ
