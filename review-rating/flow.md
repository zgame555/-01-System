# Review / Rating System Flow / Flow ระบบรีวิวและเรตติ้ง

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบรีวิวและเรตติ้ง (Review / Rating) ครอบคลุมกระบวนการตั้งแต่การเขียนรีวิว การ Moderation การเผยแพร่ การคำนวณ Aggregate Rating การโหวต Helpful การตอบกลับของผู้ขาย ไปจนถึงการตรวจจับรีวิวปลอม

---

## 🔄 Core Flows / Flow หลัก

### 1. Submit Review Flow / Flow การเขียนรีวิว

```
┌─────────────────┐
│  Customer       │
│  Completes      │
│  Purchase       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Trigger Review │
│  Request        │
│  (After X Days) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Customer Opens │
│  Review Form    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Rate Product   │
│  (1-5 Stars)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Write Review   │
│  Text           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add Photos /   │
│  Videos         │
│  (Optional)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Rate Sub-      │
│  Criteria       │
│  (Quality/      │
│   Value/Service)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Submit Review  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Status =       │
│  Pending        │
│  Moderation     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Customer Completes Purchase / ลูกค้าซื้อสินค้าเสร็จ**
   - บันทึก Order Completion
   - เริ่มนับ Review Window (เช่น 7-30 วันหลังรับของ)
   - ตรวจสอบว่า Delivery Confirmed

2. **Trigger Review Request / ส่งคำขอให้เขียนรีวิว**
   - ส่ง Email/Push Notification หลังรับของ 3-7 วัน
   - ส่ง Reminder ถ้ายังไม่เขียน (หลัง 14 วัน)
   - ให้ Incentive (Points, Coupon) สำหรับการเขียนรีวิว
   - กำหนด Review Window (เช่น ภายใน 60 วัน)

3. **Customer Opens Review Form / ลูกค้าเปิดฟอร์มรีวิว**
   - แสดง Product Info (ชื่อ, รูป, วันที่ซื้อ)
   - แสดง Order Info สำหรับยืนยัน
   - ตรวจสอบว่าเป็น Verified Purchase

4. **Rate Product / ให้คะแนนสินค้า**
   - เลือกจำนวนดาว (1-5)
   - แสดง Label (1=แย่มาก, 2=แย่, 3=ปานกลาง, 4=ดี, 5=ยอดเยี่ยม)
   - Required Field (ต้องกรอก)

5. **Write Review Text / เขียนข้อความรีวิว**
   - กำหนด Title (ไม่บังคับ)
   - กำหนด Body (ขั้นต่ำ 20 ตัวอักษร)
   - แสดง Writing Tips / Guidelines
   - Character Limit (เช่น 5,000 ตัวอักษร)

6. **Add Photos / Videos / เพิ่มรูปภาพและวิดีโอ**
   - อัปโหลดรูปภาพ (สูงสุด 10 รูป)
   - อัปโหลดวิดีโอ (สูงสุด 1 คลิป, 60 วินาที)
   - Auto-resize และ Compress
   - ตรวจสอบ NSFW Content อัตโนมัติ

7. **Rate Sub-Criteria / ให้คะแนนย่อย**
   - คุณภาพสินค้า (Product Quality)
   - ความคุ้มค่า (Value for Money)
   - การจัดส่ง (Shipping/Delivery)
   - บริการ (Customer Service)
   - ตรงตามรายละเอียด (As Described)

8. **Submit Review / ส่งรีวิว**
   - บันทึกในระบบ
   - ตั้ง Status = Pending Moderation
   - แจ้ง Moderation Team

---

### 2. Moderation Flow / Flow การตรวจสอบรีวิว

```
┌─────────────────┐
│  Review         │
│  Submitted      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auto           │
│  Moderation     │
│  (AI/Rules)     │
└────────┬────────┘
         │
    ┌────┼────────┐
    │    │        │
    ▼    ▼        ▼
┌────┐┌─────┐┌──────┐
│Auto││Flag ││Auto  │
│Pass││     ││Reject│
└──┬─┘└──┬──┘└──┬───┘
   │     │      │
   │     │      └──► Notify Reviewer (Rejected)
   │     │
   │     └──► Human Review Queue
   │
   ▼
┌─────────────────┐
│  Human          │
│  Moderation     │
│  (If Needed)    │
└────────┬────────┘
         │
    ┌────┼────────┐
    │    │        │
    ▼    ▼        ▼
┌────┐┌─────┐┌──────┐
│Appr││Edit ││Reject│
│oved││     ││      │
└──┬─┘└──┬──┘└──┬───┘
   │     │      │
   │     │      └──► Notify with Reason
   │     │
   │     └──► Edit & Approve
   │
   ▼
┌─────────────────┐
│  Status =       │
│  Approved       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Review Submitted / รีวิวถูกส่งเข้ามา**
   - เข้า Moderation Pipeline
   - กำหนด Priority (Flagged Content > Normal)

2. **Auto Moderation / ตรวจสอบอัตโนมัติ**
   - **Profanity Filter**: ตรวจจับคำหยาบ
   - **Spam Detection**: ตรวจจับ Spam (Links, Repetitive Text)
   - **Sentiment Analysis**: วิเคราะห์ Sentiment ที่ผิดปกติ
   - **PII Detection**: ตรวจจับข้อมูลส่วนตัว (เบอร์โทร, อีเมล, ที่อยู่)
   - **Image Moderation**: ตรวจจับ NSFW, Irrelevant Images
   - **Relevance Check**: ตรวจสอบว่าเนื้อหาเกี่ยวข้องกับสินค้า

3. **Auto Pass / Flag / Auto Reject / ผ่าน/ตั้งค่าสถานะ/ปฏิเสธอัตโนมัติ**
   - **Auto Pass**: Confidence สูง, ไม่มี Red Flags → Publish ทันที
   - **Flag**: ไม่แน่ใจ → ส่ง Human Review
   - **Auto Reject**: ผิดนโยบายชัดเจน → ปฏิเสธ + แจ้งเหตุผล

4. **Human Moderation / ตรวจสอบโดยเจ้าหน้าที่**
   - ตรวจสอบเนื้อหาที่ถูก Flag
   - ตรวจสอบ Context ของรีวิว
   - ตัดสินใจ: Approve / Edit / Reject
   - บันทึกเหตุผลการตัดสินใจ

5. **Approved / อนุมัติ**
   - เปลี่ยน Status = Published
   - เข้าสู่ Publish & Display Flow
   - Trigger Aggregate Rating Recalculation

---

### 3. Publish & Display Flow / Flow การเผยแพร่และแสดงผล

```
┌─────────────────┐
│  Review         │
│  Approved       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Index for      │
│  Search &       │
│  Filter         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Display on     │
│  Product Page   │
└────────┬────────┘
         │
    ┌────┼────────┐
    │    │        │
    ▼    ▼        ▼
┌────┐┌─────┐┌──────┐
│Sort││Filte││Photo │
│    ││r    ││Only  │
└──┬─┘└──┬──┘└──┬───┘
   │     │      │
   └──┬──┴──────┘
      │
      ▼
┌─────────────────┐
│  Show Verified  │
│  Purchase Badge │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Review         │
│  Snippets       │
│  (SEO/Schema)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Cache &        │
│  Serve          │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Review Approved / รีวิวได้รับอนุมัติ**
   - เปลี่ยน Status = Published
   - บันทึก Published Timestamp
   - แจ้ง Reviewer ว่ารีวิวเผยแพร่แล้ว

2. **Index for Search & Filter / สร้าง Index สำหรับค้นหาและกรอง**
   - Index ข้อความรีวิวใน Search Engine (Elasticsearch)
   - สร้าง Facets สำหรับ Filter (Stars, With Photo, Verified)
   - Index Keywords / Tags
   - อัปเดต Review Count

3. **Display on Product Page / แสดงบนหน้าสินค้า**
   - **Sort Options**: ใหม่สุด, มีประโยชน์สุด, คะแนนสูง→ต่ำ, คะแนนต่ำ→สูง
   - **Filter Options**: ตาม Stars, With Photo, Verified Purchase
   - **Search Within Reviews**: ค้นหาคำในรีวิว
   - แสดง Rating Distribution (กราฟแท่ง 1-5 ดาว)

4. **Show Verified Purchase Badge / แสดง Badge ซื้อจริง**
   - แสดง "Verified Purchase" สำหรับรีวิวที่มี Order ยืนยัน
   - แสดง Purchase Date
   - เพิ่มความน่าเชื่อถือ

5. **Generate Review Snippets / สร้าง Snippet สำหรับ SEO**
   - สร้าง Schema.org Review Markup
   - สร้าง Aggregate Rating Markup
   - แสดง Star Rating ใน Google Search Results
   - สร้าง Rich Snippets

6. **Cache & Serve / Cache และแสดงผล**
   - Cache Review Page (Redis / CDN)
   - Invalidate Cache เมื่อมีรีวิวใหม่
   - Lazy Load Reviews (แสดง 10 แรก, โหลดเพิ่มเมื่อ Scroll)
   - ใช้ Pagination สำหรับรีวิวจำนวนมาก

---

### 4. Aggregate Rating Calculation Flow / Flow การคำนวณ Rating รวม

```
┌─────────────────┐
│  New Review     │
│  Published /    │
│  Updated /      │
│  Deleted        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Fetch All      │
│  Published      │
│  Ratings        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply          │
│  Weighting      │
│  Algorithm      │
└────────┬────────┘
         │
    ┌────┼────────┐
    │    │        │
    ▼    ▼        ▼
┌────┐┌─────┐┌──────┐
│Rece││Veri ││Help  │
│ncy ││fied ││ful   │
└──┬─┘└──┬──┘└──┬───┘
   │     │      │
   └──┬──┴──────┘
      │
      ▼
┌─────────────────┐
│  Calculate      │
│  Weighted       │
│  Average        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply Bayesian │
│  Average        │
│  (Low Review    │
│   Count Adj.)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Product │
│  Rating &       │
│  Distribution   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Propagate to   │
│  Search/Listing │
│  /Cache         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Trigger Recalculation / สิ่งที่กระตุ้นการคำนวณใหม่**
   - รีวิวใหม่ถูก Publish
   - รีวิวถูกแก้ไข (Edit Rating)
   - รีวิวถูกลบ (Delete / Unpublish)
   - Scheduled Recalculation (เช่น ทุกชั่วโมง)

2. **Fetch All Published Ratings / ดึงคะแนนที่ Publish แล้วทั้งหมด**
   - ดึง Rating ทั้งหมดของ Product
   - กรองเฉพาะ Status = Published
   - ดึง Metadata (Date, Verified, Helpful Count)

3. **Apply Weighting Algorithm / ใช้อัลกอริทึมถ่วงน้ำหนัก**
   - **Recency Weight**: รีวิวใหม่มี Weight มากกว่า (เช่น ≤ 6 เดือน = 1.2x)
   - **Verified Purchase Weight**: ซื้อจริง = 1.5x, ไม่ Verify = 1.0x
   - **Helpful Votes Weight**: รีวิวที่ถูก Vote Helpful มากกว่า = Weight สูงกว่า
   - สามารถเพิ่ม Length Weight (รีวิวละเอียดมี Weight มากกว่า)

4. **Calculate Weighted Average / คำนวณค่าเฉลี่ยถ่วงน้ำหนัก**
   - Σ(Rating × Weight) / Σ(Weight)
   - ปัดเศษ 1 ตำแหน่ง (เช่น 4.3)
   - คำนวณ Distribution (จำนวนแต่ละดาว)

5. **Apply Bayesian Average / ใช้ Bayesian Average ปรับค่า**
   - ป้องกันสินค้าที่มีรีวิวน้อยได้ Rating สูง/ต่ำผิดปกติ
   - สูตร: (C × M + Σ Ratings) / (C + N)
     - C = จำนวนรีวิวขั้นต่ำที่เชื่อถือได้
     - M = ค่าเฉลี่ยของทุกสินค้า
     - N = จำนวนรีวิวของสินค้านี้
   - เมื่อ N มาก → ค่าเข้าใกล้ค่าเฉลี่ยจริง

6. **Update Product Rating & Distribution / อัปเดตคะแนนสินค้า**
   - อัปเดต Average Rating
   - อัปเดต Rating Count
   - อัปเดต Distribution (5★: 60%, 4★: 25%, ...)
   - อัปเดต Sub-Criteria Averages

7. **Propagate to Search/Listing/Cache / กระจายไปยังระบบอื่น**
   - อัปเดต Search Index
   - อัปเดต Product Listing Page
   - อัปเดต Category/Search Result Page
   - Invalidate Cache

---

### 5. Helpful Votes Flow / Flow การโหวตรีวิวที่มีประโยชน์

```
┌─────────────────┐
│  User Reads     │
│  Review         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Click          │
│  "Helpful" /    │
│  "Not Helpful"  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify Vote    │
│  Eligibility    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Can   │  │Cannot│
│Vote  │  │Vote  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Show Login / Already Voted
   │
   ▼
┌─────────────────┐
│  Record Vote    │
│  (Atomic)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update         │
│  Helpful Count  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Recalculate    │
│  Review         │
│  Sort Order     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **User Reads Review / ผู้ใช้อ่านรีวิว**
   - แสดงปุ่ม "Helpful" / "Not Helpful" ใต้รีวิว
   - แสดงจำนวน Helpful Votes ปัจจุบัน (เช่น "25 คนเห็นว่ามีประโยชน์")

2. **Click "Helpful" / "Not Helpful" / กดปุ่ม**
   - ผู้ใช้กดปุ่มเพื่อแสดงความเห็น
   - สามารถเปลี่ยนใจได้ (Toggle)
   - Undo ได้ภายในระยะเวลาที่กำหนด

3. **Verify Vote Eligibility / ตรวจสอบสิทธิ์โหวต**
   - ต้อง Login แล้ว
   - ไม่ใช่ Review Owner (โหวตรีวิวตัวเองไม่ได้)
   - ยังไม่เคยโหวตรีวิวนี้ (1 คน = 1 โหวต)
   - ตรวจสอบ Rate Limit (ป้องกัน Bot)

4. **Record Vote / บันทึกโหวต**
   - บันทึก User ID, Review ID, Vote Type, Timestamp
   - ใช้ Atomic Operation ป้องกัน Double Vote
   - บันทึก Source (Web/App)

5. **Update Helpful Count / อัปเดตจำนวน Helpful**
   - Increment/Decrement Counter
   - คำนวณ Helpfulness Ratio (Helpful / Total Votes)
   - อัปเดตแบบ Real-time

6. **Recalculate Review Sort Order / คำนวณลำดับรีวิวใหม่**
   - ใช้ Wilson Score Interval สำหรับจัดลำดับ
   - รีวิวที่ Helpful มากขึ้นไปอยู่ด้านบน
   - ป้องกัน New Reviews ถูกกดดันลง (Recency Factor)
   - อัปเดต Default Sort Order

---

### 6. Seller Response Flow / Flow การตอบกลับของผู้ขาย

```
┌─────────────────┐
│  New Review     │
│  Published      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify Seller  │
│  of New Review  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Seller Reads   │
│  Review         │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Posit.│  │Negat.│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Priority Response
   │
   ▼
┌─────────────────┐
│  Seller Writes  │
│  Response       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Response       │
│  Moderation     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Appr. │  │Reject│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Notify Seller to Revise
   │
   ▼
┌─────────────────┐
│  Publish        │
│  Response       │
│  Under Review   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify         │
│  Reviewer       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **New Review Published / รีวิวใหม่ถูกเผยแพร่**
   - ระบบตรวจจับรีวิวใหม่
   - จัดกลุ่มตาม Sentiment (Positive/Negative/Neutral)
   - จัดลำดับ Priority (Negative ก่อน)

2. **Notify Seller / แจ้งเตือนผู้ขาย**
   - ส่ง Email/Dashboard Notification
   - แสดง Summary (Stars, ข้อความย่อ)
   - Highlight Negative Reviews
   - แสดง Response Time SLA (เช่น ตอบภายใน 48 ชม.)

3. **Seller Reads Review / ผู้ขายอ่านรีวิว**
   - ดูรายละเอียดรีวิวทั้งหมด
   - ดู Order History ของ Reviewer
   - ดูรีวิวอื่นๆ ของ Reviewer (ดูว่า Serial Complainer หรือไม่)

4. **Seller Writes Response / ผู้ขายเขียนคำตอบ**
   - เขียนคำตอบ (จำกัด 1 Response ต่อ 1 Review)
   - แนะนำ Response Template (ขอบคุณ / ขออภัย / เสนอแก้ไข)
   - ห้ามเปิดเผยข้อมูลส่วนตัวของ Reviewer
   - ห้ามข่มขู่หรือใช้ภาษาไม่เหมาะสม

5. **Response Moderation / ตรวจสอบคำตอบ**
   - ตรวจสอบเนื้อหาคำตอบ
   - ตรวจสอบว่าไม่มี PII ของ Reviewer
   - ตรวจสอบว่าไม่มี Profanity
   - ตรวจสอบว่าไม่มีการข่มขู่

6. **Publish Response / เผยแพร่คำตอบ**
   - แสดงใต้รีวิวนั้น
   - แสดง "Seller Response" Badge
   - แสดง Response Date

7. **Notify Reviewer / แจ้งเตือน Reviewer**
   - ส่ง Email/Push แจ้งว่าผู้ขายตอบกลับ
   - ให้โอกาส Reviewer อัปเดตรีวิว (ถ้าปัญหาถูกแก้ไข)

---

### 7. Fake Review Detection Flow / Flow การตรวจจับรีวิวปลอม

```
┌─────────────────┐
│  Review         │
│  Enters System  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Feature        │
│  Extraction     │
└────────┬────────┘
         │
    ┌────┼────────────┐
    │    │            │
    ▼    ▼            ▼
┌────┐┌───────┐┌─────────┐
│Text││Behav  ││Account  │
│Feat││ior    ││Profile  │
└──┬─┘└──┬────┘└──┬──────┘
   │     │        │
   └──┬──┴────────┘
      │
      ▼
┌─────────────────┐
│  ML Model       │
│  Prediction     │
│  (Fake Score)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Threshold      │
│  Check          │
└────────┬────────┘
         │
    ┌────┼────────┐
    │    │        │
    ▼    ▼        ▼
┌────┐┌─────┐┌──────┐
│Low ││Med  ││High  │
│Risk││Risk ││Risk  │
└──┬─┘└──┬──┘└──┬───┘
   │     │      │
   │     │      └──► Auto-Remove + Flag Account
   │     │
   │     └──► Human Review
   │
   └──► Publish Normally
         │
         ▼
┌─────────────────┐
│  Continuous     │
│  Learning &     │
│  Model Update   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Review Enters System / รีวิวเข้าสู่ระบบ**
   - ทุกรีวิวผ่าน Fake Detection Pipeline
   - ทั้งรีวิวใหม่และรีวิวที่ถูก Report

2. **Feature Extraction / สกัดลักษณะเฉพาะ**
   - **Text Features**:
     - Sentiment Consistency (Rating vs Text Sentiment)
     - Generic vs Specific Language
     - Copy-Paste Detection (เทียบกับรีวิวอื่น)
     - Grammar / Spelling Patterns
     - Review Length vs Average
   - **Behavior Features**:
     - Time to Review (ซื้อแล้วรีวิวเร็วผิดปกติ)
     - Review Frequency (รีวิวหลายสินค้าในเวลาสั้น)
     - Rating Pattern (ให้ 5 ดาวหมดทุกรีวิว)
     - Burst Pattern (รีวิว 5 ดาวพร้อมกันหลายคน)
   - **Account Profile**:
     - Account Age
     - Purchase History
     - Review History
     - IP / Device Fingerprint
     - Social Graph (เชื่อมโยงกับ Seller?)

3. **ML Model Prediction / ทำนายด้วย ML Model**
   - ใช้ Ensemble Model (Random Forest + Neural Network)
   - คำนวณ Fake Score (0-1)
   - พิจารณาทั้ง Individual + Group Pattern

4. **Threshold Check / ตรวจสอบเกณฑ์**
   - **Low Risk (Score < 0.3)**: Publish ตามปกติ
   - **Medium Risk (Score 0.3-0.7)**: ส่ง Human Review
   - **High Risk (Score > 0.7)**: Auto-Remove + Flag Account

5. **Actions for Detected Fakes / การดำเนินการกับรีวิวปลอม**
   - Remove รีวิว
   - Flag Account สำหรับ Investigation
   - Penalize Seller (ถ้า Seller จ้างรีวิวปลอม)
   - Ban Repeat Offenders
   - Recalculate Aggregate Rating

6. **Continuous Learning & Model Update / เรียนรู้และอัปเดต Model**
   - เก็บข้อมูล Human Moderator Decisions
   - Retrain Model เป็นระยะ (Monthly)
   - อัปเดต Rules ตาม New Patterns
   - A/B Test Model Versions

---

## 📝 Notes / หมายเหตุ

### Trust & Transparency / ความน่าเชื่อถือและความโปร่งใส
- แสดง "Verified Purchase" Badge เพื่อสร้างความน่าเชื่อถือ
- แสดง Total Review Count และ Rating Distribution อย่างชัดเจน
- ไม่ลบรีวิว Negative เว้นแต่ผิดนโยบาย
- แสดง Seller Response Rate (% ที่ตอบกลับ)
- เปิดเผย Moderation Policy ให้ผู้ใช้ทราบ

### ML Detection / การตรวจจับด้วย Machine Learning
- ใช้ NLP สำหรับ Text Analysis (Sentiment, Topic, Similarity)
- ใช้ Graph Analysis สำหรับ Network Detection (กลุ่มที่รีวิวปลอมร่วมกัน)
- ใช้ Time-Series Analysis สำหรับ Burst Detection
- ต้อง Balance ระหว่าง Precision (ไม่ลบรีวิวจริง) กับ Recall (จับรีวิวปลอมได้มาก)
- ต้อง Retrain Model เป็นประจำ เพราะ Fake Patterns เปลี่ยนแปลง

### SEO / การปรับแต่งเพื่อ Search Engine
- ใช้ Schema.org Review & AggregateRating Markup
- แสดง Star Rating ใน Google Search Results (Rich Snippets)
- ใช้ User-Generated Content (UGC) เพิ่ม Long-Tail Keywords
- รีวิวช่วยเพิ่ม Fresh Content สำหรับ Crawling
- ใส่ rel="ugc" สำหรับ Links ในรีวิว

### Performance / ประสิทธิภาพ
- Cache Aggregate Rating (Invalidate เมื่อมีรีวิวใหม่)
- Lazy Load Reviews (แสดง 10 แรก แล้วโหลดเพิ่ม)
- ใช้ Pagination / Infinite Scroll
- Pre-compute Rating Distribution (ไม่คำนวณ On-the-fly)
- ใช้ CDN สำหรับ Review Images/Videos
- ใช้ Read Replicas สำหรับ High Read Volume
