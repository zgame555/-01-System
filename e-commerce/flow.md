# E-Commerce Platform Flow / Flow ระบบอีคอมเมิร์ซ

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ E-Commerce Platform ครอบคลุมกระบวนการสำคัญต่างๆ ตั้งแต่การจัดการสินค้า การค้นหา ตะกร้าสินค้า การสั่งซื้อ การชำระเงิน การจัดส่ง การคืนสินค้า รีวิว สิ่งที่อยากได้ และโปรโมชั่น

---

## 🔄 Core Flows / Flow หลัก

### 1. Product Catalog Management Flow / Flow การจัดการแคตตาล็อกสินค้า

```
┌─────────────────┐
│  Seller / Admin │
│  Login          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Product │
│  Draft          │
│  - Title        │
│  - Description  │
│  - SKU          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign         │
│  Categories     │
│  - Primary      │
│  - Secondary    │
│  - Breadcrumb   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Configure      │
│  Variants       │
│  - Size         │
│  - Color        │
│  - Material     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Upload Images  │
│  & Media        │
│  - Main Image   │
│  - Gallery      │
│  - Video        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Pricing    │
│  - Base Price   │
│  - Compare At   │
│  - Cost Price   │
│  - Tax Class    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Inventory  │
│  - Stock Qty    │
│  - Warehouse    │
│  - Low Stock    │
│    Threshold    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  SEO Settings   │
│  - Meta Title   │
│  - Meta Desc    │
│  - URL Slug     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review &       │
│  Validate       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Return to Edit
   │
   ▼
┌─────────────────┐
│  Publish        │
│  Product        │
│  (status=active)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Index to       │
│  Search Engine  │
│  (Elasticsearch)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Invalidate     │
│  CDN Cache      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Seller / Admin Login / ผู้ขาย-แอดมินเข้าสู่ระบบ**
   - ผู้ขายเข้าสู่ระบบจัดการสินค้า (Seller Dashboard)
   - ตรวจสอบสิทธิ์ว่าสามารถสร้างสินค้าได้
   - ระบุร้านค้า (Store) ที่จะเพิ่มสินค้า

2. **Create Product Draft / สร้างร่างสินค้า**
   - กรอกชื่อสินค้า (Title), คำอธิบาย (Description)
   - สร้าง SKU (Stock Keeping Unit) อัตโนมัติหรือกำหนดเอง
   - กำหนดน้ำหนัก, ขนาด สำหรับคำนวณค่าจัดส่ง
   - บันทึกเป็นสถานะ `draft`

3. **Assign Categories / กำหนดหมวดหมู่**
   - เลือกหมวดหมู่หลัก (Primary Category)
   - เลือกหมวดหมู่รอง (Secondary Categories) ได้หลายรายการ
   - ระบบสร้าง Breadcrumb Path อัตโนมัติ (เช่น Electronics > Phones > Smartphones)
   - กำหนด Tags สำหรับการค้นหา

4. **Configure Variants / ตั้งค่าตัวเลือกสินค้า**
   - สร้าง Option Groups (เช่น Size, Color, Material)
   - กำหนดค่าในแต่ละ Option (เช่น S, M, L, XL)
   - ระบบ Generate Variant Combinations อัตโนมัติ
   - แต่ละ Variant มี SKU, ราคา, สต็อกแยกกัน

5. **Upload Images & Media / อัปโหลดรูปภาพและสื่อ**
   - อัปโหลดรูปหลัก (Main Image) ขั้นต่ำ 1 รูป
   - อัปโหลดรูปเพิ่มเติม (Gallery) ได้สูงสุด 10 รูป
   - รองรับวิดีโอสาธิต (Demo Video)
   - ระบบ Auto-resize และสร้าง Thumbnails หลายขนาด
   - บีบอัดรูปภาพและแปลงเป็น WebP

6. **Set Pricing / กำหนดราคา**
   - กำหนดราคาขาย (Base Price)
   - กำหนดราคาเปรียบเทียบ (Compare At Price) สำหรับแสดงส่วนลด
   - กำหนดราคาทุน (Cost Price) สำหรับคำนวณกำไร
   - เลือก Tax Class ที่เหมาะสม
   - รองรับราคาต่างกันตาม Variant

7. **Set Inventory / ตั้งค่าคลังสินค้า**
   - กำหนดจำนวนสต็อกเริ่มต้น
   - เลือกคลังสินค้า (Warehouse) ที่เก็บ
   - ตั้ง Low Stock Threshold สำหรับแจ้งเตือน
   - เลือก Inventory Tracking Mode (Track / Don't Track / Allow Backorder)

8. **SEO Settings / ตั้งค่า SEO**
   - สร้าง Meta Title (ไม่เกิน 60 ตัวอักษร)
   - สร้าง Meta Description (ไม่เกิน 160 ตัวอักษร)
   - สร้าง URL Slug ที่เป็นมิตรกับ SEO
   - กำหนด Canonical URL, Open Graph Tags

9. **Review & Validate / ตรวจสอบและยืนยัน**
   - ตรวจสอบข้อมูลที่จำเป็นครบถ้วน
   - Validate รูปแบบ SKU ไม่ซ้ำ
   - ตรวจสอบรูปภาพมีขนาดที่ถูกต้อง
   - ตรวจสอบราคาไม่เป็นค่าลบ

10. **Publish Product / เผยแพร่สินค้า**
    - เปลี่ยนสถานะจาก `draft` เป็น `active`
    - ส่งข้อมูลไปยัง Search Engine สำหรับ Indexing
    - Invalidate CDN Cache สำหรับหน้าหมวดหมู่ที่เกี่ยวข้อง
    - ส่ง Webhook แจ้ง External Systems (เช่น Google Merchant, Facebook Catalog)

---

### 2. Product Search & Filter Flow / Flow การค้นหาและกรองสินค้า

```
┌─────────────────┐
│  User Enters    │
│  Search Query   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Autocomplete   │
│  Suggestions    │
│  - Products     │
│  - Categories   │
│  - Brands       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Submit Search  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Query          │
│  Processing     │
│  - Tokenize     │
│  - Stemming     │
│  - Synonyms     │
│  - Typo Fix     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Elasticsearch  │
│  Full-Text      │
│  Search         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply Filters  │
│  (Faceted)      │
│  - Category     │
│  - Price Range  │
│  - Brand        │
│  - Rating       │
│  - Availability │
│  - Attributes   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply Sort     │
│  - Relevance    │
│  - Price ↑↓     │
│  - Newest       │
│  - Best Selling │
│  - Rating       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Pagination     │
│  - Page Number  │
│  - Items/Page   │
│  - Cursor-based │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Return Results │
│  + Facet Counts │
│  + Total Count  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Log Search     │
│  Analytics      │
│  - Query        │
│  - Results Count│
│  - Click-through│
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **User Enters Search Query / ผู้ใช้พิมพ์คำค้นหา**
   - ผู้ใช้พิมพ์คำค้นหาในช่อง Search Bar
   - รองรับการค้นหาด้วยเสียง (Voice Search)
   - รองรับการค้นหาด้วยรูปภาพ (Image Search) ผ่าน ML

2. **Autocomplete Suggestions / แนะนำคำค้นหาอัตโนมัติ**
   - แสดงผลหลังพิมพ์ 2 ตัวอักษรขึ้นไป (Debounce 300ms)
   - แนะนำสินค้า, หมวดหมู่, แบรนด์ที่ตรงกัน
   - แสดงคำค้นหายอดนิยม (Trending Searches)
   - แสดงประวัติการค้นหา (Recent Searches) ของผู้ใช้

3. **Submit Search / ส่งคำค้นหา**
   - กด Enter หรือเลือก Suggestion
   - สร้าง Search Request พร้อม Query Parameters
   - ตรวจสอบ Rate Limit เพื่อป้องกัน Abuse

4. **Query Processing / ประมวลผลคำค้นหา**
   - **Tokenization:** แยกคำค้นหาออกเป็น Tokens
   - **Stemming:** ลดคำให้เป็นรูปฐาน (เช่น "running" → "run")
   - **Synonym Expansion:** ขยายคำพ้องความหมาย (เช่น "phone" → "mobile", "cellphone")
   - **Typo Correction:** แก้คำผิดด้วย Fuzzy Matching
   - **Query Boosting:** เพิ่มน้ำหนักให้ Field สำคัญ (Title > Description > Tags)

5. **Elasticsearch Full-Text Search / ค้นหาข้อความเต็มรูปแบบ**
   - Query ไปยัง Elasticsearch Cluster
   - ใช้ Multi-Match Query ค้นหาหลาย Fields
   - กรองเฉพาะสินค้าที่ status = `active` และ stock > 0
   - คำนวณ Relevance Score

6. **Apply Filters (Faceted) / กรองผลลัพธ์แบบ Faceted**
   - กรองตามหมวดหมู่ (Category Filter)
   - กรองตามช่วงราคา (Price Range Slider)
   - กรองตามแบรนด์ (Brand Checkbox)
   - กรองตามคะแนนรีวิว (Rating Stars)
   - กรองตามสถานะสต็อก (In Stock / Include Out of Stock)
   - กรองตาม Attributes เฉพาะหมวด (เช่น ขนาดหน้าจอ, RAM, สี)
   - แสดงจำนวนสินค้าในแต่ละ Facet (Facet Counts)

7. **Apply Sort / เรียงลำดับผลลัพธ์**
   - Relevance (ค่าเริ่มต้น): เรียงตาม Search Score
   - Price Low to High / High to Low: เรียงตามราคา
   - Newest: เรียงตามวันที่เพิ่ม
   - Best Selling: เรียงตามยอดขาย
   - Top Rated: เรียงตามคะแนนรีวิว

8. **Pagination / การแบ่งหน้า**
   - แสดงผลแบบ Page-based (20-40 รายการ/หน้า)
   - รองรับ Infinite Scroll (Cursor-based Pagination)
   - แสดงจำนวนผลลัพธ์ทั้งหมด
   - ไม่อนุญาตให้เลื่อนเกินหน้า 100 (Deep Pagination Limit)

9. **Return Results / แสดงผลลัพธ์**
   - แสดงรายการสินค้าพร้อม Thumbnail, ชื่อ, ราคา, คะแนน
   - แสดง Facet Counts สำหรับแต่ละ Filter
   - แสดง "Did you mean?" สำหรับคำค้นที่ไม่พบผล
   - แสดง "Related searches" สำหรับสินค้าที่เกี่ยวข้อง

10. **Log Search Analytics / บันทึกข้อมูลการค้นหา**
    - บันทึก Search Query, จำนวนผลลัพธ์, เวลาที่ใช้
    - บันทึก Click-through Rate (CTR) ของแต่ละผลลัพธ์
    - บันทึก "Zero Results" queries สำหรับปรับปรุง
    - ใช้ข้อมูลเพื่อ Train Search Ranking Model

---

### 3. Shopping Cart Flow / Flow ตะกร้าสินค้า

```
┌─────────────────┐
│  User Browses   │
│  Product Page   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Variant │
│  - Size         │
│  - Color        │
│  - Quantity     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Click          │
│  "Add to Cart"  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Stock    │
│  Availability   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│In    │  │Out of    │
│Stock │  │Stock     │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Show "Out of Stock"
   │              └──► Offer "Notify Me"
   │
   ▼
┌─────────────────┐
│  Identify User  │
│  - Logged In?   │
│  - Guest?       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Logged│  │Guest     │
│In    │  │User      │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Store in
   │              Session/Cookie
   ▼
┌─────────────────┐
│  Add Item to    │
│  Cart (DB)      │
│  - productId    │
│  - variantId    │
│  - quantity     │
│  - price        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Recalculate    │
│  Cart Totals    │
│  - Subtotal     │
│  - Tax          │
│  - Shipping Est │
│  - Discounts    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Show Cart      │
│  Mini / Drawer  │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────────────┐
│  Cart Actions                               │
│  ┌──────────┐ ┌──────────┐ ┌──────────────┐│
│  │ Update   │ │ Remove   │ │ Save for     ││
│  │ Quantity │ │ Item     │ │ Later        ││
│  └──────────┘ └──────────┘ └──────────────┘│
└────────┬────────────────────────────────────┘
         │
         ▼
┌─────────────────┐
│  Proceed to     │
│  Checkout       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **User Browses Product Page / ผู้ใช้เข้าชมหน้าสินค้า**
   - ดูรายละเอียดสินค้า, รูปภาพ, รีวิว
   - ระบบบันทึก View Event สำหรับ Analytics
   - แสดงสินค้าแนะนำ (Recommended Products)

2. **Select Variant / เลือกตัวเลือกสินค้า**
   - เลือก Size, Color หรือตัวเลือกอื่นๆ
   - ราคาอัปเดตตาม Variant ที่เลือก
   - แสดงสถานะสต็อกของ Variant นั้นๆ
   - กำหนดจำนวน (Quantity) ที่ต้องการ

3. **Click "Add to Cart" / กดเพิ่มลงตะกร้า**
   - ส่ง Request พร้อม productId, variantId, quantity
   - แสดง Loading State ขณะประมวลผล

4. **Check Stock Availability / ตรวจสอบสต็อก**
   - ตรวจสอบจำนวนสต็อกปัจจุบัน (Real-time)
   - เปรียบเทียบกับจำนวนที่อยู่ในตะกร้าของผู้ใช้อื่น (Soft Reservation)
   - หากสต็อกหมด แสดง "Out of Stock" และเสนอ "Notify Me When Available"
   - หากสต็อกต่ำ แสดง "Only X left in stock"

5. **Identify User / ระบุตัวตนผู้ใช้**
   - **Logged In:** บันทึกตะกร้าลง Database, ซิงก์ข้ามอุปกรณ์
   - **Guest:** บันทึกตะกร้าลง Session/Cookie (LocalStorage)
   - เมื่อ Guest Login จะ Merge ตะกร้า Guest เข้ากับตะกร้า User

6. **Add Item to Cart / เพิ่มสินค้าลงตะกร้า**
   - สร้าง/อัปเดต Cart Item Record
   - บันทึก productId, variantId, quantity, unit price ณ เวลานั้น
   - หาก Item เดิมมีอยู่แล้ว เพิ่ม quantity แทนสร้างใหม่
   - ตรวจสอบ Max Quantity per Item (เช่น ไม่เกิน 10 ชิ้น)

7. **Recalculate Cart Totals / คำนวณยอดรวมตะกร้าใหม่**
   - **Subtotal:** รวมราคาสินค้าทั้งหมด
   - **Tax:** คำนวณภาษีตาม Tax Rules ของพื้นที่
   - **Shipping Estimate:** ประมาณค่าจัดส่งจากน้ำหนัก/ที่อยู่เริ่มต้น
   - **Discounts:** ใช้ Coupon/Promotion ที่ใช้งานได้อัตโนมัติ
   - **Grand Total:** ยอดรวมสุดท้าย

8. **Show Cart Mini / Drawer / แสดงตะกร้าแบบย่อ**
   - แสดง Mini Cart (Slide-in Drawer) หลังเพิ่มสินค้าสำเร็จ
   - แสดงรายการสินค้าทั้งหมดในตะกร้า
   - แสดงยอดรวมและปุ่ม Checkout

9. **Cart Actions / การจัดการตะกร้า**
   - **Update Quantity:** เปลี่ยนจำนวนสินค้า → ตรวจสอบสต็อกและคำนวณใหม่
   - **Remove Item:** ลบสินค้าออกจากตะกร้า → ยืนยันก่อนลบ
   - **Save for Later:** ย้ายสินค้าไป Wishlist → สามารถย้ายกลับได้
   - **Apply Coupon:** ใส่รหัสคูปองส่วนลด

10. **Proceed to Checkout / ไปหน้าชำระเงิน**
    - ตรวจสอบสต็อกอีกครั้งก่อนเข้า Checkout
    - หาก Guest → แนะนำให้ Login หรือ Checkout as Guest
    - ส่งข้อมูลตะกร้าทั้งหมดไปยัง Checkout Flow

---

### 4. Checkout Flow / Flow การสั่งซื้อ-ชำระเงิน

```
┌─────────────────┐
│  Cart Review    │
│  - Items        │
│  - Quantities   │
│  - Prices       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auth Check     │
│  - Login        │
│  - Guest Email  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Shipping       │
│  Address        │
│  - Saved Addr   │
│  - New Address  │
│  - Validate     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Shipping       │
│  Method Select  │
│  - Standard     │
│  - Express      │
│  - Same Day     │
│  - Store Pickup │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply Coupon / │
│  Promo Code     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Order Summary  │
│  - Subtotal     │
│  - Shipping     │
│  - Tax          │
│  - Discount     │
│  - Grand Total  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Payment Method │
│  Selection      │
│  - Credit Card  │
│  - Bank Transfer│
│  - E-Wallet     │
│  - COD          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Process        │
│  Payment        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Success│ │Failed│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Retry / Choose
   │              Another Method
   ▼
┌─────────────────┐
│  Create Order   │
│  Record         │
│  (status=       │
│   confirmed)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Deduct Stock   │
│  (Hard Reserve) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Clear Cart     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Order     │
│  Confirmation   │
│  - Email        │
│  - SMS          │
│  - Push Notif   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Redirect to    │
│  Thank You Page │
│  + Order ID     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Cart Review / ตรวจสอบตะกร้า**
   - แสดงรายการสินค้าทั้งหมดพร้อมรูปภาพ, ราคา, จำนวน
   - ตรวจสอบสต็อกอีกครั้ง (Re-validate Stock)
   - ตรวจสอบราคาล่าสุด (Price ณ เวลา Checkout อาจเปลี่ยน)
   - แจ้งเตือนหากสินค้าบางรายการหมดสต็อกระหว่าง Session

2. **Auth Check / ตรวจสอบตัวตน**
   - **Logged In:** ใช้ข้อมูลที่อยู่ที่บันทึกไว้
   - **Guest:** ขอ Email Address สำหรับส่งยืนยัน
   - เสนอ Social Login (Google, Facebook, Apple) สำหรับ Quick Checkout

3. **Shipping Address / ที่อยู่จัดส่ง**
   - เลือกจากที่อยู่ที่บันทึกไว้ (Saved Addresses)
   - เพิ่มที่อยู่ใหม่ (New Address Form)
   - Validate ที่อยู่ด้วย Address Verification API
   - ตรวจสอบว่าอยู่ในพื้นที่ที่ให้บริการจัดส่ง (Serviceable Area)

4. **Shipping Method Selection / เลือกวิธีจัดส่ง**
   - **Standard (3-5 วัน):** ค่าส่งมาตรฐาน / ฟรีเมื่อถึงยอดขั้นต่ำ
   - **Express (1-2 วัน):** ค่าส่งเพิ่มเติม
   - **Same Day:** จัดส่งในวันเดียว (เฉพาะพื้นที่ที่รองรับ)
   - **Store Pickup:** รับที่หน้าร้าน (ฟรี)
   - คำนวณค่าส่งจากน้ำหนัก, ขนาด, ระยะทาง

5. **Apply Coupon / Promo Code / ใช้คูปองส่วนลด**
   - กรอกรหัสคูปอง
   - Validate กฎของคูปอง (ยอดขั้นต่ำ, หมวดหมู่, วันหมดอายุ)
   - คำนวณส่วนลดและแสดงผลทันที
   - รองรับคูปองหลายใบ (ถ้าอนุญาต)

6. **Order Summary / สรุปคำสั่งซื้อ**
   - **Subtotal:** ราคาสินค้ารวม
   - **Shipping:** ค่าจัดส่ง
   - **Tax:** ภาษีมูลค่าเพิ่ม (คำนวณตามพื้นที่)
   - **Discount:** ส่วนลดจากคูปอง/โปรโมชั่น
   - **Grand Total:** ยอดรวมสุดท้ายที่ต้องชำระ

7. **Payment Method Selection / เลือกวิธีชำระเงิน**
   - **Credit/Debit Card:** Visa, Mastercard, JCB
   - **Bank Transfer:** โอนผ่านธนาคาร / QR PromptPay
   - **E-Wallet:** TrueMoney, Rabbit LINE Pay, ShopeePay
   - **Cash on Delivery (COD):** ชำระเงินปลายทาง
   - **Installment:** ผ่อนชำระ 0% (เฉพาะบัตรที่ร่วมรายการ)

8. **Process Payment / ประมวลผลการชำระเงิน**
   - สร้าง Payment Intent กับ Payment Gateway
   - Tokenize ข้อมูลบัตร (PCI DSS Compliant)
   - ดำเนิน 3D Secure Authentication (ถ้าจำเป็น)
   - รอผลการชำระเงิน (Synchronous / Webhook)

9. **Create Order Record / สร้างบันทึกคำสั่งซื้อ**
   - สร้าง Order ID (Sequential + Random)
   - บันทึกรายละเอียดสินค้า, ที่อยู่, วิธีชำระ, วิธีจัดส่ง
   - เปลี่ยนสถานะเป็น `confirmed`
   - Deduct Stock แบบ Hard Reserve (ลดสต็อกจริง)
   - Clear ตะกร้าสินค้า

10. **Send Confirmation / ส่งการยืนยัน**
    - ส่ง Email ยืนยันคำสั่งซื้อ พร้อม Order Summary
    - ส่ง SMS แจ้งหมายเลขคำสั่งซื้อ
    - ส่ง Push Notification (ถ้ามี App)
    - Redirect ไปหน้า Thank You พร้อม Order ID และ Tracking Link

---

### 5. Order Processing Flow / Flow การดำเนินการคำสั่งซื้อ

```
┌─────────────────┐
│  Order Created  │
│  (status=       │
│   confirmed)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Payment        │
│  Verification   │
│  - Check Status │
│  - Anti-Fraud   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌───────┐
│Paid  │  │Pending│
└──┬───┘  └──┬────┘
   │         │
   │         └──► Wait / Remind
   │              └──► Auto Cancel
   │                   (after 24h)
   ▼
┌─────────────────┐
│  Fraud Check    │
│  - Risk Score   │
│  - Address Match│
│  - Velocity     │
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
   │              └──► Approve / Cancel
   ▼
┌─────────────────┐
│  Assign to      │
│  Warehouse      │
│  (Nearest to    │
│   Customer)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Pick List      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Pick Items     │
│  from Shelves   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│All   │  │Partial / │
│Found │  │Not Found │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Split Order /
   │              Contact Customer
   ▼
┌─────────────────┐
│  Quality Check  │
│  & Pack Items   │
│  - Bubble Wrap  │
│  - Box Sizing   │
│  - Invoice      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Shipping Label │
│  & AWB Number   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Handover to    │
│  Carrier        │
│  (status=       │
│   shipped)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Tracking  │
│  Notification   │
│  to Customer    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Track Delivery │
│  via Carrier API│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Delivered      │
│  (status=       │
│   delivered)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Request Review │
│  (after 3 days) │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Order Created / คำสั่งซื้อถูกสร้าง**
   - Order เข้าสู่ระบบ Order Management System (OMS)
   - สถานะเริ่มต้น: `confirmed`
   - ส่ง Event ไปยัง Order Processing Queue

2. **Payment Verification / ตรวจสอบการชำระเงิน**
   - **Credit Card / E-Wallet:** ตรวจสอบว่า Payment Status = `captured`
   - **Bank Transfer:** รอ Webhook ยืนยัน หรือตรวจสอบด้วย Statement Reconciliation
   - **COD:** ข้ามขั้นตอนนี้ (ชำระตอนรับสินค้า)
   - หาก Pending เกิน 24 ชม. → Auto Cancel และ Restore Stock

3. **Fraud Check / ตรวจสอบการทุจริต**
   - คำนวณ Risk Score จากหลายปัจจัย
   - ตรวจสอบ Billing Address ตรงกับ Card Address
   - ตรวจสอบ Velocity (จำนวนคำสั่งซื้อจาก IP/Device เดียวกัน)
   - ตรวจสอบ Device Fingerprint
   - หาก Flag → ส่งไป Manual Review Team

4. **Assign to Warehouse / มอบหมายให้คลังสินค้า**
   - เลือกคลังสินค้าที่ใกล้ลูกค้าที่สุด (Proximity Algorithm)
   - ตรวจสอบว่าคลังนั้นมีสินค้าครบ
   - หากไม่ครบ → Split Order ไปหลายคลัง
   - สร้าง Fulfillment Record

5. **Generate Pick List / สร้างรายการหยิบสินค้า**
   - รวม Order หลายรายการเป็น Batch Pick List
   - จัดเรียงตาม Zone/Aisle เพื่อลดระยะเดิน
   - กำหนด Priority (Express > Standard)
   - แสดงตำแหน่งสินค้าในคลัง (Bin Location)

6. **Pick Items / หยิบสินค้าจากชั้น**
   - สแกน Barcode เพื่อยืนยันสินค้าถูกต้อง
   - บันทึกจำนวนที่หยิบได้
   - หากสินค้าไม่พบ หรือหยิบไม่ครบ → แจ้ง Supervisor
   - แจ้งลูกค้ากรณี Partial Fulfillment

7. **Quality Check & Pack / ตรวจสอบคุณภาพและบรรจุ**
   - ตรวจสอบสินค้าไม่ชำรุด
   - เลือกขนาดกล่องที่เหมาะสม (Box Optimization)
   - บรรจุพร้อม Bubble Wrap / กันกระแทก
   - แนบใบเสร็จ/ใบกำกับภาษี
   - ติด Fragile Sticker (ถ้าจำเป็น)

8. **Generate Shipping Label / สร้างใบปะหน้าพัสดุ**
   - สร้าง AWB (Air Waybill) Number จาก Carrier API
   - พิมพ์ Shipping Label พร้อม Barcode
   - บันทึก Tracking Number ลง Order Record

9. **Handover to Carrier / ส่งมอบให้ขนส่ง**
   - สแกน Barcode ตอนส่งมอบ
   - เปลี่ยนสถานะเป็น `shipped`
   - บันทึกเวลาที่ส่งออก
   - สร้าง Manifest Report ให้ Carrier

10. **Track & Deliver / ติดตามและจัดส่ง**
    - ส่ง Tracking Notification พร้อม Link ให้ลูกค้า
    - ดึง Tracking Updates จาก Carrier API (Polling / Webhook)
    - อัปเดตสถานะ: Picked Up → In Transit → Out for Delivery → Delivered
    - เมื่อจัดส่งสำเร็จ → เปลี่ยนสถานะเป็น `delivered`
    - ส่ง Email ขอรีวิว 3 วันหลังจัดส่ง

---

### 6. Payment Integration Flow / Flow การชำระเงิน

```
┌─────────────────┐
│  Select Payment │
│  Method         │
│  - Card         │
│  - Bank         │
│  - E-Wallet     │
│  - COD          │
└────────┬────────┘
         │
    ┌────┼────────────┐
    │    │             │
    ▼    ▼             ▼
┌──────┐┌──────┐  ┌───────┐
│Card  ││Bank  │  │E-     │
│      ││Trans │  │Wallet │
└──┬───┘└──┬───┘  └──┬────┘
   │       │         │
   ▼       │         │
┌────────┐ │         │
│Tokenize│ │         │
│Card    │ │         │
│Data    │ │         │
└──┬─────┘ │         │
   │       │         │
   ▼       ▼         ▼
┌─────────────────┐
│  Create Payment │
│  Intent         │
│  (Gateway API)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  3D Secure      │
│  Authentication │
│  (if required)  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Auth  │  │Auth  │
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Payment Failed
   │              └──► Retry
   ▼
┌─────────────────┐
│  Authorize      │
│  Payment        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Approve│ │Decline│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Insufficient
   │              Funds / Error
   ▼
┌─────────────────┐
│  Capture        │
│  Payment        │
│  (Settle Funds) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Record         │
│  Transaction    │
│  - txnId        │
│  - amount       │
│  - gateway ref  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Receipt /      │
│  Tax Invoice    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Payment   │
│  Confirmation   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Select Payment Method / เลือกวิธีชำระเงิน**
   - แสดงตัวเลือกที่ใช้ได้ตามยอดชำระและพื้นที่
   - **Credit/Debit Card:** Visa, Mastercard, JCB, AMEX
   - **Bank Transfer:** QR Code PromptPay, Online Banking
   - **E-Wallet:** TrueMoney, Rabbit LINE Pay, ShopeePay
   - **COD (Cash on Delivery):** เฉพาะยอดไม่เกินที่กำหนด
   - แสดง Saved Payment Methods (Tokenized Cards) สำหรับ Returning Customers

2. **Tokenize Card Data / เข้ารหัสข้อมูลบัตร**
   - ใช้ Payment Gateway JS SDK (Client-side Tokenization)
   - ข้อมูลบัตรไม่ผ่าน Server ของเรา (PCI DSS Level 1)
   - สร้าง Payment Token ส่งกลับ
   - เก็บ Token สำหรับ One-Click Payment ในอนาคต (ถ้าผู้ใช้อนุญาต)

3. **Create Payment Intent / สร้าง Payment Intent**
   - ส่ง Request ไปยัง Payment Gateway (Stripe / Omise / 2C2P)
   - ระบุ Amount, Currency, Payment Method
   - ระบุ Return URL สำหรับ 3D Secure Redirect
   - กำหนด Idempotency Key เพื่อป้องกัน Duplicate Payment

4. **3D Secure Authentication / ยืนยันตัวตน 3D Secure**
   - Redirect ไปยังหน้า 3DS ของธนาคาร (หรือ Modal)
   - ผู้ใช้ยืนยันผ่าน OTP / Biometric
   - ได้ Authentication Result กลับมา
   - หาก Fail → แสดง Error และให้ลองใหม่

5. **Authorize Payment / อนุมัติการชำระเงิน**
   - ส่ง Authorization Request ไปยัง Issuing Bank
   - ตรวจสอบวงเงิน, บัตรถูก Block หรือไม่, CVV ถูกต้อง
   - **Approve:** เงินถูก Hold ไว้ (ยังไม่หัก)
   - **Decline:** แจ้ง Error Code (Insufficient Funds, Card Expired, etc.)

6. **Capture Payment / หักเงินจริง**
   - Capture ทันทีหลัง Authorize (สำหรับ Digital Goods)
   - หรือ Capture ตอน Ship (สำหรับ Physical Goods)
   - เงินถูกโอนจาก Cardholder ไปยัง Merchant Account
   - รองรับ Partial Capture (กรณี Split Shipment)

7. **Record Transaction / บันทึกธุรกรรม**
   - บันทึก Transaction ID, Gateway Reference, Amount, Status
   - บันทึก Payment Method Details (Last 4 digits, Bank Name)
   - เก็บ Raw Response จาก Gateway สำหรับ Reconciliation
   - อัปเดต Order Payment Status

8. **Generate Receipt / สร้างใบเสร็จ**
   - สร้างใบเสร็จรับเงิน / ใบกำกับภาษี (Tax Invoice)
   - แนบไฟล์ PDF ในอีเมลยืนยัน
   - เก็บในระบบสำหรับ Download ภายหลัง

9. **Send Payment Confirmation / ส่งยืนยันการชำระเงิน**
   - ส่ง Email Confirmation พร้อม Receipt
   - ส่ง SMS แจ้งยอดที่ชำระสำเร็จ
   - อัปเดต Order Timeline

---

### 7. Shipping & Delivery Flow / Flow การจัดส่งและการส่งมอบ

```
┌─────────────────┐
│  Order Ready    │
│  for Shipment   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Shipping Rate  │
│  - Weight       │
│  - Dimensions   │
│  - Distance     │
│  - Carrier Rates│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Select Best    │
│  Carrier        │
│  - Cost         │
│  - Speed        │
│  - Reliability  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Shipping Label │
│  via Carrier API│
│  - AWB Number   │
│  - Barcode      │
│  - Address      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Schedule       │
│  Pickup /       │
│  Drop-off       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Carrier        │
│  Picks Up       │
│  Package        │
│  (status=       │
│   in_transit)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Track Package  │
│  - Picked Up    │
│  - In Transit   │
│  - At Hub       │
│  - Out for      │
│    Delivery     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Delivery       │
│  Attempt        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Deliver│ │Failed    │
│Success│ │Attempt   │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Reschedule /
   │              Return to Hub
   │              (Max 3 attempts)
   ▼
┌─────────────────┐
│  Proof of       │
│  Delivery       │
│  - Signature    │
│  - Photo        │
│  - OTP          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Order   │
│  (status=       │
│   delivered)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify         │
│  Customer       │
│  "Delivered"    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Start Return   │
│  Window         │
│  (e.g. 7 days) │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Order Ready for Shipment / คำสั่งซื้อพร้อมจัดส่ง**
   - สินค้า Pack เรียบร้อย พร้อม Shipping Label
   - สถานะ Order: `processing` → `ready_to_ship`

2. **Calculate Shipping Rate / คำนวณค่าจัดส่ง**
   - คำนวณจากน้ำหนักจริง (Actual Weight) และน้ำหนักมิติ (Volumetric Weight)
   - ใช้สูตร: Volumetric = (L × W × H) / 5000
   - เปรียบเทียบราคาจากหลาย Carrier
   - รวมค่าบริการเสริม (ประกันภัย, COD Fee, Surcharge)

3. **Select Best Carrier / เลือกผู้ขนส่งที่ดีที่สุด**
   - เปรียบเทียบตามเกณฑ์: ราคา, ความเร็ว, ความน่าเชื่อถือ
   - ใช้ Carrier Rating จากประวัติการจัดส่ง
   - พิจารณาพื้นที่ให้บริการ (Coverage Area)
   - Auto-select หรือ Manual Override โดย Ops Team

4. **Generate Shipping Label / สร้างใบปะหน้าพัสดุ**
   - เรียก Carrier API เพื่อสร้าง AWB Number
   - Generate Barcode / QR Code
   - พิมพ์ Label ขนาด 10x15 cm
   - บันทึก Tracking Number ลง Order

5. **Schedule Pickup / Drop-off / นัดรับ-ส่งพัสดุ**
   - **Pickup:** นัด Carrier มารับที่คลังตามเวลาที่กำหนด
   - **Drop-off:** ส่งพัสดุไปที่จุดรับของ Carrier
   - สร้าง Pickup Request ผ่าน Carrier API

6. **Carrier Picks Up / ขนส่งรับพัสดุ**
   - สแกน Barcode ยืนยันรับพัสดุ
   - เปลี่ยนสถานะเป็น `in_transit`
   - Carrier เริ่ม Tracking Updates

7. **Track Package / ติดตามพัสดุ**
   - ดึง Tracking Events จาก Carrier API (Webhook / Polling)
   - อัปเดตสถานะ:
     - `picked_up` → Carrier รับพัสดุแล้ว
     - `in_transit` → อยู่ระหว่างขนส่ง
     - `at_hub` → ถึงศูนย์กระจายสินค้า
     - `out_for_delivery` → กำลังจัดส่ง
   - ส่ง Notification ให้ลูกค้าทุกครั้งที่สถานะเปลี่ยน

8. **Delivery Attempt / ความพยายามจัดส่ง**
   - พนักงานจัดส่งนำส่งที่ที่อยู่
   - หากจัดส่งไม่สำเร็จ (ไม่มีคนรับ, ที่อยู่ผิด)
   - ลองจัดส่งซ้ำได้สูงสุด 3 ครั้ง
   - หากครบ 3 ครั้ง → Return to Sender

9. **Proof of Delivery / หลักฐานการจัดส่ง**
   - **Signature:** ลายเซ็นผู้รับ (Digital Pad)
   - **Photo:** ถ่ายรูปพัสดุที่หน้าบ้าน
   - **OTP:** ผู้รับกรอก OTP ยืนยัน
   - บันทึก Proof of Delivery (POD) ลงระบบ

10. **Update & Notify / อัปเดตและแจ้งเตือน**
    - เปลี่ยนสถานะ Order เป็น `delivered`
    - บันทึกวันเวลาจัดส่งสำเร็จ
    - ส่ง Email/SMS/Push แจ้งลูกค้าว่าได้รับสินค้าแล้ว
    - เริ่มนับ Return Window (เช่น 7 วัน)
    - กำหนดเวลาส่ง Review Request

---

### 8. Return & Refund Flow / Flow การคืนสินค้าและคืนเงิน

```
┌─────────────────┐
│  Customer       │
│  Request Return │
│  - Select Items │
│  - Reason       │
│  - Photos       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Return Request │
│  - Within Window│
│  - Eligible Item│
│  - Policy Check │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Eligible│ │Not   │
│        │ │Eligible│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Reject with
   │              Reason
   ▼
┌─────────────────┐
│  Review by      │
│  Support Team   │
│  (if needed)    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Approve│ │Reject│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Notify Customer
   │              with Reason
   ▼
┌─────────────────┐
│  Generate       │
│  Return Label   │
│  (Prepaid)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Customer Ships │
│  Item Back      │
│  - Drop Off     │
│  - Pickup       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Warehouse      │
│  Receives Item  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Inspect Item   │
│  - Condition    │
│  - Match Order  │
│  - Photos       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Pass  │  │Fail      │
│QC    │  │(Damaged) │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Partial Refund /
   │              Return to Customer
   ▼
┌─────────────────┐
│  Process Refund │
│  - Original     │
│    Method       │
│  - Store Credit │
│  - Exchange     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Restock Item   │
│  (if condition  │
│   = new)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify         │
│  Customer       │
│  "Refund        │
│   Processed"    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update         │
│  Inventory &    │
│  Analytics      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Customer Request Return / ลูกค้าขอคืนสินค้า**
   - เข้าหน้า Order History → เลือก Order → กด "Request Return"
   - เลือกสินค้าที่ต้องการคืน (บางรายการหรือทั้งหมด)
   - เลือกเหตุผล: ชำรุด, ไม่ตรงตามรูป, ขนาดไม่พอดี, เปลี่ยนใจ
   - อัปโหลดรูปภาพประกอบ (สำหรับกรณีชำรุด)

2. **Validate Return Request / ตรวจสอบคำขอคืน**
   - ตรวจสอบว่าอยู่ใน Return Window (เช่น 7-30 วัน)
   - ตรวจสอบว่าสินค้านั้นมีสิทธิ์คืน (ไม่ใช่ Final Sale, สินค้าเฉพาะบุคคล)
   - ตรวจสอบนโยบายการคืนสินค้าตาม Category

3. **Review by Support / ตรวจสอบโดยทีมสนับสนุน**
   - กรณีเหตุผล "ชำรุด" หรือ "ไม่ตรงตามรูป" → อัตโนมัติอนุมัติ
   - กรณี "เปลี่ยนใจ" → อาจต้อง Manual Review
   - พิจารณาประวัติการคืนของลูกค้า (Abuse Detection)
   - **Approve:** ดำเนินการต่อ
   - **Reject:** แจ้งเหตุผลให้ลูกค้า

4. **Generate Return Label / สร้างใบปะหน้าคืนสินค้า**
   - สร้าง Prepaid Return Shipping Label
   - ส่ง Label ให้ลูกค้าทาง Email
   - ค่าส่งคืน: ฟรี (กรณีสินค้าชำรุด) / ลูกค้ารับผิดชอบ (กรณีเปลี่ยนใจ)

5. **Customer Ships Item Back / ลูกค้าส่งสินค้ากลับ**
   - **Drop Off:** ลูกค้าส่งที่จุดรับพัสดุ
   - **Pickup:** นัด Carrier ไปรับที่บ้าน
   - ลูกค้าใช้ Return Label ที่ได้รับ
   - ระบบติดตามสถานะพัสดุคืน

6. **Warehouse Receives Item / คลังสินค้ารับสินค้าคืน**
   - สแกน Barcode / AWB Number
   - บันทึกวันที่รับเข้า
   - จัดคิว Inspection

7. **Inspect Item / ตรวจสอบสภาพสินค้า**
   - ตรวจสอบสภาพ: New, Like New, Damaged, Defective
   - ถ่ายรูปประกอบ
   - ตรวจสอบว่าตรงกับ Order (SKU, Variant)
   - **Pass:** สินค้าสภาพดี → Refund เต็มจำนวน
   - **Fail:** สินค้าเสียหายจากลูกค้า → Partial Refund / ส่งกลับลูกค้า

8. **Process Refund / ดำเนินการคืนเงิน**
   - **Original Payment Method:** คืนเงินผ่านช่องทางเดิม (3-14 วันทำการ)
   - **Store Credit:** เครดิตร้านค้า (ใช้ได้ทันที)
   - **Exchange:** แลกเปลี่ยนสินค้าใหม่
   - สร้าง Refund Transaction Record
   - เรียก Payment Gateway Refund API

9. **Restock Item / นำสินค้ากลับเข้าสต็อก**
   - สินค้าสภาพ New → เพิ่มกลับเข้า Available Stock
   - สินค้าสภาพ Like New → เข้า Refurbished / Open Box Stock
   - สินค้า Damaged → เข้ากระบวนการเคลม Supplier หรือ Write Off

10. **Notify & Update / แจ้งเตือนและอัปเดต**
    - ส่ง Email/SMS แจ้งลูกค้าว่า Refund ดำเนินการแล้ว
    - แจ้งระยะเวลาที่เงินจะเข้าบัญชี
    - อัปเดต Inventory Count
    - บันทึกใน Return Analytics (เหตุผลการคืน, อัตราการคืน per SKU)

---

### 9. Review & Rating Flow / Flow การรีวิวและให้คะแนน

```
┌─────────────────┐
│  Order          │
│  Delivered      │
│  (Wait 3 days)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Review    │
│  Request        │
│  (Email/Push)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Customer       │
│  Writes Review  │
│  - Star Rating  │
│    (1-5)        │
│  - Title        │
│  - Body Text    │
│  - Photos       │
│  - Video        │
│  - Pros / Cons  │
│  - Size Fit     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Submit Review  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Content        │
│  Moderation     │
│  - Profanity    │
│  - Spam Check   │
│  - Fake Review  │
│  - Policy       │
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
   │              └──► Approve / Reject
   ▼
┌─────────────────┐
│  Publish Review │
│  (status=       │
│   published)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Product │
│  Aggregate      │
│  Rating         │
│  - Avg Stars    │
│  - Total Count  │
│  - Distribution │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify Seller  │
│  (New Review)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Seller         │
│  Response       │
│  (Optional)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Other Users    │
│  - Helpful Vote │
│  - Report       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Order Delivered / คำสั่งซื้อจัดส่งแล้ว**
   - รอ 3 วันหลังจัดส่งเพื่อให้ลูกค้าได้ใช้สินค้า
   - ตรวจสอบว่าลูกค้ายังไม่ได้รีวิวสินค้าชิ้นนี้

2. **Send Review Request / ส่งคำขอรีวิว**
   - ส่ง Email พร้อม Direct Link ไปหน้ารีวิว
   - ส่ง Push Notification (In-App)
   - เสนอ Incentive: คูปองส่วนลด, Loyalty Points (สำหรับรีวิวพร้อมรูปภาพ)
   - Reminder อีกครั้งหลัง 7 วัน (ถ้ายังไม่ได้รีวิว)

3. **Customer Writes Review / ลูกค้าเขียนรีวิว**
   - **Star Rating (1-5):** คะแนนภาพรวม
   - **Title:** หัวข้อรีวิว (ไม่เกิน 100 ตัวอักษร)
   - **Body Text:** เนื้อหารีวิว (ขั้นต่ำ 20 ตัวอักษร)
   - **Photos/Video:** อัปโหลดรูปภาพ/วิดีโอจริง (สูงสุด 5 รูป, 1 วิดีโอ)
   - **Pros / Cons:** ข้อดี/ข้อเสีย (Structured Format)
   - **Size Fit:** เล็กกว่าปกติ / พอดี / ใหญ่กว่าปกติ (สำหรับเสื้อผ้า/รองเท้า)

4. **Submit Review / ส่งรีวิว**
   - Validate ข้อมูลที่จำเป็น (Rating, Body Text)
   - บันทึกเป็นสถานะ `pending_moderation`

5. **Content Moderation / ตรวจสอบเนื้อหา**
   - **Profanity Filter:** กรองคำหยาบ/ไม่เหมาะสม
   - **Spam Detection:** ตรวจจับรีวิวสแปม (ข้อความซ้ำ, Link)
   - **Fake Review Detection:** ตรวจจับรีวิวปลอม (ML Model)
   - **Policy Check:** ตรวจว่าไม่ละเมิดนโยบาย (ข้อมูลส่วนบุคคล, เนื้อหาไม่เกี่ยวข้อง)
   - Auto-approve หาก Confidence Score สูง
   - Flag สำหรับ Manual Review หาก Suspicious

6. **Publish Review / เผยแพร่รีวิว**
   - เปลี่ยนสถานะเป็น `published`
   - แสดงบนหน้าสินค้า
   - แสดง Badge "Verified Purchase" สำหรับ Buyer จริง

7. **Update Product Aggregate Rating / อัปเดตคะแนนรวม**
   - คำนวณ Average Star Rating ใหม่
   - อัปเดตจำนวนรีวิวทั้งหมด
   - สร้าง Rating Distribution (1★: X%, 2★: Y%, ...)
   - อัปเดต Search Index (Rating เป็นปัจจัยในการ Sort)

8. **Notify Seller / แจ้งเตือนผู้ขาย**
   - ส่ง Notification ว่ามีรีวิวใหม่
   - แจ้งเตือนพิเศษสำหรับรีวิว 1-2 ดาว (Negative Review Alert)
   - แสดงใน Seller Dashboard

9. **Seller Response / การตอบกลับของผู้ขาย**
   - ผู้ขายสามารถตอบกลับรีวิวได้ 1 ครั้งต่อรีวิว
   - ผ่าน Moderation เช่นเดียวกัน
   - แสดงเป็น "Seller Response" ใต้รีวิว

10. **Helpful Vote & Report / โหวตและรายงาน**
    - ผู้ใช้อื่นกด "Helpful" / "Not Helpful"
    - จัดเรียงรีวิวตาม Helpfulness Score
    - กด "Report" หากพบเนื้อหาไม่เหมาะสม → ส่ง Manual Review

---

### 10. Wishlist Flow / Flow สิ่งที่อยากได้

```
┌─────────────────┐
│  User Browses   │
│  Product        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Click Heart /  │
│  "Add to        │
│   Wishlist"     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auth Check     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Logged│  │Guest │
│In    │  │      │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Prompt Login
   │              └──► Save to
   │                   LocalStorage
   ▼
┌─────────────────┐
│  Add to         │
│  Wishlist (DB)  │
│  - productId    │
│  - variantId    │
│  - addedAt      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Show Feedback  │
│  (Heart Filled) │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────────────┐
│  Wishlist Actions                           │
│  ┌──────────┐ ┌──────────┐ ┌──────────────┐│
│  │ View     │ │ Share    │ │ Create       ││
│  │ Wishlist │ │ Wishlist │ │ Collections  ││
│  └──────────┘ └──────────┘ └──────────────┘│
└────────┬────────────────────────────────────┘
         │
         ▼
┌─────────────────┐
│  Monitor        │
│  Product Changes│
│  - Price Drop   │
│  - Back in Stock│
│  - Low Stock    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌────────┐┌───────────┐
│Price   ││Back in    │
│Drop    ││Stock      │
└──┬─────┘└──┬────────┘
   │         │
   ▼         ▼
┌─────────────────┐
│  Send Alert     │
│  Notification   │
│  (Email/Push)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Move to Cart   │
│  (One Click)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Remove from    │
│  Wishlist       │
│  (Auto / Manual)│
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **User Browses Product / ผู้ใช้เข้าดูสินค้า**
   - แสดงไอคอน Heart (♡) บนหน้าสินค้าและใน Product Listing
   - หาก Item อยู่ใน Wishlist แล้ว แสดง Filled Heart (♥)

2. **Click "Add to Wishlist" / กดเพิ่มใน Wishlist**
   - Toggle: กดครั้งแรก = เพิ่ม, กดอีกครั้ง = ลบ
   - แสดง Animation Feedback (Heart Pulse)

3. **Auth Check / ตรวจสอบตัวตน**
   - **Logged In:** บันทึกลง Database ทันที
   - **Guest:** แนะนำให้ Login ก่อน
   - Guest สามารถบันทึกชั่วคราวใน LocalStorage
   - เมื่อ Login → Merge LocalStorage Wishlist เข้า DB

4. **Add to Wishlist / เพิ่มใน Wishlist**
   - บันทึก productId, variantId (ถ้าเลือก), timestamp
   - ป้องกัน Duplicate (ไม่เพิ่มซ้ำ)
   - จำกัดจำนวนสูงสุด (เช่น 200 รายการ)

5. **Show Feedback / แสดงผลตอบรับ**
   - เปลี่ยนไอคอน Heart เป็น Filled
   - แสดง Toast Notification "Added to Wishlist"
   - อัปเดต Wishlist Counter ใน Navbar

6. **Wishlist Actions / การจัดการ Wishlist**
   - **View Wishlist:** หน้ารวมสินค้าทั้งหมดใน Wishlist
   - **Share Wishlist:** สร้าง Shareable Link (Public / Private)
   - **Create Collections:** จัดกลุ่มเป็นหมวด (เช่น "Birthday Wishlist", "Home Decor")
   - **Sort/Filter:** เรียงตามราคา, วันที่เพิ่ม, Availability

7. **Monitor Product Changes / ติดตามการเปลี่ยนแปลง**
   - ระบบตรวจสอบสินค้าใน Wishlist ทุกวัน (Cron Job)
   - ตรวจจับ: Price Drop, Back in Stock, Low Stock, About to End Sale

8. **Send Alert Notification / ส่งการแจ้งเตือน**
   - **Price Drop Alert:** "สินค้าที่คุณสนใจลดราคา 30%!"
   - **Back in Stock Alert:** "สินค้าที่คุณรอกลับมามีสต็อกแล้ว!"
   - **Low Stock Alert:** "เหลือเพียง 3 ชิ้นสุดท้าย!"
   - ส่งผ่าน Email, Push Notification, In-App
   - รวม Deep Link ไปยังหน้าสินค้า

9. **Move to Cart / ย้ายไปตะกร้า**
   - กดปุ่ม "Move to Cart" เพื่อเพิ่มสินค้าลงตะกร้าทันที
   - ตรวจสอบสต็อกก่อนเพิ่ม
   - รองรับ "Move All to Cart" (เพิ่มทั้งหมดที่มีสต็อก)

10. **Remove from Wishlist / ลบออกจาก Wishlist**
    - **Manual:** กด Heart อีกครั้ง หรือกดปุ่ม Remove
    - **Auto:** ลบอัตโนมัติหลังซื้อสินค้าสำเร็จ
    - ลบสินค้าที่ถูก Discontinue ออกและแจ้งลูกค้า

---

### 11. Coupon & Promotion Flow / Flow คูปองและโปรโมชั่น

```
┌─────────────────┐
│  Admin Creates  │
│  Promotion      │
│  - Type         │
│  - Rules        │
│  - Duration     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Configure      │
│  Coupon Details │
│  - Code         │
│  - Discount Type│
│    (% / Fixed / │
│     Free Ship)  │
│  - Min Purchase │
│  - Max Discount │
│  - Usage Limit  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Rules &    │
│  Conditions     │
│  - Categories   │
│  - Products     │
│  - User Segment │
│  - First Order  │
│  - Date Range   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Activate       │
│  Promotion      │
│  (status=active)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Distribute     │
│  Coupon Code    │
│  - Email        │
│  - Banner       │
│  - Social Media │
│  - Affiliate    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Customer       │
│  Enters Code    │
│  at Checkout    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Coupon         │
│  - Active?      │
│  - Not Expired? │
│  - Min Purchase │
│    Met?         │
│  - Usage Limit  │
│    Not Exceeded?│
│  - Eligible     │
│    Items?       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Show Error
   │              Message
   ▼
┌─────────────────┐
│  Calculate      │
│  Discount       │
│  - Percentage   │
│  - Fixed Amount │
│  - Free Ship    │
│  - BOGO         │
│  - Bundle       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply Discount │
│  to Order Total │
│  (Cap at Max    │
│   Discount)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Order Placed   │
│  → Record       │
│  Coupon Usage   │
│  - userId       │
│  - orderId      │
│  - discountAmt  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Coupon  │
│  Usage Counter  │
│  (usageCount++) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Analytics      │
│  - Redemption   │
│    Rate         │
│  - Revenue      │
│    Impact       │
│  - AOV Change   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Admin Creates Promotion / แอดมินสร้างโปรโมชั่น**
   - เลือกประเภทโปรโมชั่น:
     - **Percentage Discount:** ลด X%
     - **Fixed Amount:** ลด X บาท
     - **Free Shipping:** ส่งฟรี
     - **BOGO (Buy One Get One):** ซื้อ 1 แถม 1
     - **Bundle Deal:** ซื้อครบชุดลดราคา
     - **Tiered Discount:** ยิ่งซื้อมาก ยิ่งลดมาก
   - กำหนดระยะเวลา Start Date / End Date

2. **Configure Coupon Details / ตั้งค่ารายละเอียดคูปอง**
   - **Coupon Code:** สร้างรหัส (Manual เช่น "SAVE20" หรือ Auto-generate)
   - **Discount Type:** % หรือ Fixed Amount
   - **Minimum Purchase Amount:** ยอดขั้นต่ำที่ต้องซื้อ
   - **Maximum Discount Cap:** ส่วนลดสูงสุด (สำหรับ %)
   - **Usage Limit:**
     - Total: ใช้ได้ทั้งหมดกี่ครั้ง
     - Per User: แต่ละคนใช้ได้กี่ครั้ง

3. **Set Rules & Conditions / กำหนดกฎและเงื่อนไข**
   - **Product Rules:** ใช้ได้กับสินค้าหรือหมวดหมู่ที่กำหนด
   - **User Segment:** เฉพาะลูกค้าใหม่, VIP, หรือทุกคน
   - **First Order Only:** เฉพาะออร์เดอร์แรก
   - **Combinable:** สามารถใช้ร่วมกับคูปองอื่นได้หรือไม่
   - **Stackable:** ใช้ร่วมกับ Promotion อื่นได้หรือไม่

4. **Activate Promotion / เปิดใช้งานโปรโมชั่น**
   - เปลี่ยนสถานะเป็น `active`
   - ระบบเริ่ม Apply อัตโนมัติ (สำหรับ Auto-Apply Promotions)
   - แสดง Banner/Badge บนหน้าสินค้าที่ร่วมรายการ

5. **Distribute Coupon Code / กระจายรหัสคูปอง**
   - ส่งรหัสคูปองผ่าน Email Marketing Campaign
   - แสดง Banner บนเว็บไซต์/แอป
   - แชร์ผ่าน Social Media
   - ส่งให้ Affiliate Partners
   - แสดง Pop-up สำหรับ New Visitor

6. **Customer Enters Code / ลูกค้ากรอกรหัส**
   - กรอกรหัสในช่อง "Promo Code" ที่หน้า Checkout
   - หรือ Auto-apply จาก URL Parameter (?coupon=SAVE20)
   - หรือ Auto-apply ตาม Cart Rules

7. **Validate Coupon / ตรวจสอบคูปอง**
   - ✅ คูปองยังใช้งานได้ (Active) หรือไม่
   - ✅ ยังไม่หมดอายุ (Not Expired) หรือไม่
   - ✅ ยอดซื้อถึงขั้นต่ำ (Min Purchase Met) หรือไม่
   - ✅ จำนวนการใช้ยังไม่เต็ม (Usage Limit) หรือไม่
   - ✅ ผู้ใช้ยังไม่ใช้เกินจำนวนที่กำหนด (Per User Limit) หรือไม่
   - ✅ สินค้าในตะกร้าตรง Eligible Items หรือไม่
   - หาก Invalid → แสดง Error Message ที่ชัดเจน

8. **Calculate Discount / คำนวณส่วนลด**
   - **Percentage:** ยอดสินค้าที่ร่วมรายการ × %
   - **Fixed Amount:** หักตามจำนวนที่กำหนด
   - **Free Shipping:** ค่าจัดส่ง = 0
   - **BOGO:** สินค้าถูกที่สุดฟรี
   - **Bundle:** คำนวณราคาพิเศษสำหรับชุด
   - จำกัดส่วนลดไม่เกิน Max Discount Cap

9. **Apply & Place Order / ใช้ส่วนลดและสั่งซื้อ**
   - หักส่วนลดจาก Order Total
   - บันทึก Coupon Usage: userId, orderId, discount amount
   - เพิ่ม Usage Counter ของคูปอง
   - หากคูปองใช้ครบ → เปลี่ยนสถานะเป็น `exhausted`

10. **Analytics / วิเคราะห์ผล**
    - **Redemption Rate:** จำนวนที่ใช้ / จำนวนที่แจกจ่าย
    - **Revenue Impact:** รายได้ที่เพิ่ม/ลดจากโปรโมชั่น
    - **AOV (Average Order Value) Change:** ยอดเฉลี่ยเปลี่ยนแปลงอย่างไร
    - **Customer Acquisition:** ลูกค้าใหม่ที่ได้จากโปรโมชั่น
    - **Profit Margin Impact:** ผลกระทบต่อกำไร

---

## 📝 Notes / หมายเหตุ

### Best Practices / แนวทางปฏิบัติที่ดี

- **Idempotency:** ทุก API ที่เกี่ยวกับการชำระเงินและสร้าง Order ต้อง Idempotent (ส่งซ้ำได้โดยไม่เกิดผลข้างเคียง)
- **Eventual Consistency:** ใช้ Event-Driven Architecture สำหรับการอัปเดตข้ามระบบ (Stock, Search Index, Analytics)
- **Circuit Breaker:** ใช้ Circuit Breaker Pattern สำหรับ External Services (Payment Gateway, Carrier API, Search Engine)
- **Saga Pattern:** ใช้ Saga Pattern สำหรับ Distributed Transactions (เช่น Checkout ที่เกี่ยวข้องกับ Payment, Stock, Order)
- **CQRS:** แยก Read/Write Model สำหรับ Product Catalog (Write ลง DB หลัก, Read จาก Elasticsearch)
- **Optimistic Locking:** ใช้ Version Control สำหรับ Cart และ Inventory เพื่อป้องกัน Race Condition
- **Dead Letter Queue:** จัดการ Failed Events ด้วย DLQ เพื่อไม่ให้ข้อมูลสูญหาย

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- **Caching Strategy:**
  - Product Catalog: CDN Cache (TTL 5 min) + Redis Cache (TTL 1 hr)
  - Search Results: Application Cache (TTL 1 min, vary by query)
  - Cart: Redis (Per User, TTL 30 days)
  - Session: Redis Cluster (TTL 24 hr)
- **Database Optimization:**
  - Read Replicas สำหรับ Product Queries
  - Sharding สำหรับ Order Data (ตาม userId หรือ date range)
  - Partitioning สำหรับ Analytics Data (ตามเดือน)
  - Connection Pooling (PgBouncer / ProxySQL)
- **Search Performance:**
  - Elasticsearch Cluster สำหรับ Full-Text Search
  - Search Index อัปเดตแบบ Near Real-Time (< 1 sec)
  - Warm Cache สำหรับ Popular Queries
  - Limit Deep Pagination (Max 10,000 results)
- **Image & Media:**
  - CDN สำหรับ Static Assets ทั้งหมด
  - Lazy Loading สำหรับ Product Images
  - WebP Format + Responsive Sizes (srcset)
  - Image Compression Pipeline (< 200KB per image)
- **Queue & Background Jobs:**
  - Order Processing: Queue-based (RabbitMQ / SQS)
  - Email/Notification: Async via Queue
  - Inventory Sync: Batch Processing ทุก 5 นาที
  - Search Index Update: Near Real-Time Event Stream

### SEO Considerations / ข้อควรพิจารณาด้าน SEO

- **Product Pages:**
  - Unique Title Tag, Meta Description สำหรับทุกสินค้า
  - Structured Data (Schema.org: Product, Offer, AggregateRating, Review)
  - Canonical URL เพื่อป้องกัน Duplicate Content
  - Clean URL Structure: `/category/subcategory/product-slug`
- **Category Pages:**
  - Faceted Navigation ไม่สร้าง Duplicate Pages (ใช้ `noindex` สำหรับ Filter Combinations)
  - Pagination ใช้ `rel=prev/next` หรือ Load More
  - Breadcrumb Structured Data
- **Technical SEO:**
  - SSR (Server-Side Rendering) หรือ SSG (Static Site Generation) สำหรับ Product/Category Pages
  - XML Sitemap อัปเดตอัตโนมัติ (แยกตาม Product, Category, Brand)
  - robots.txt จัดการ Crawl Budget (Block Filter URLs, Internal Search)
  - Core Web Vitals: LCP < 2.5s, FID < 100ms, CLS < 0.1
- **Content SEO:**
  - Product Descriptions ไม่ซ้ำกัน (ไม่ Copy จาก Manufacturer)
  - User-Generated Content (Reviews) ช่วยเพิ่ม Long-Tail Keywords
  - Internal Linking: Related Products, Recently Viewed, Cross-Sell

### Security Considerations / ข้อควรพิจารณาด้านความปลอดภัย

- **Payment Security:**
  - PCI DSS Compliance Level 1 (ไม่เก็บ Card Data บน Server)
  - Tokenization สำหรับ Saved Cards
  - 3D Secure 2.0 สำหรับ Card Transactions
  - Fraud Detection System (Rules-based + ML)
- **Data Protection:**
  - Encrypt PII (Personally Identifiable Information) at Rest
  - HTTPS/TLS 1.3 สำหรับ Data in Transit
  - PDPA Compliance (ขอความยินยอม, สิทธิ์ลบข้อมูล, Data Portability)
  - GDPR Compliance (สำหรับลูกค้าใน EU)
- **Application Security:**
  - Input Validation & Sanitization ทุก Endpoint
  - CSRF Protection สำหรับ Form Submissions
  - Rate Limiting: Login (5/min), API (100/min), Checkout (10/min)
  - SQL Injection Prevention (Parameterized Queries)
  - XSS Prevention (Content Security Policy)
- **Access Control:**
  - RBAC (Role-Based Access Control): Admin, Seller, Customer, Support
  - API Key + JWT Authentication
  - IP Whitelisting สำหรับ Admin Panel
  - Audit Log ทุกการเปลี่ยนแปลงข้อมูลสำคัญ
- **Bot & Abuse Prevention:**
  - CAPTCHA สำหรับ Registration, Review, Checkout
  - Bot Detection สำหรับ Inventory Hoarding
  - Coupon Abuse Detection (Velocity Checks)
  - Account Takeover Prevention (Device Fingerprint, Anomaly Detection)

### Error Handling / การจัดการข้อผิดพลาด

- ทุก Flow ต้องมี Error Handling ที่ครอบคลุม
- ใช้ Database Transaction + Rollback สำหรับ Critical Operations (Payment, Stock Deduction)
- ใช้ Retry with Exponential Backoff สำหรับ External Service Calls
- Dead Letter Queue สำหรับ Failed Async Jobs
- Log ทุก Error พร้อม Context สำหรับ Debugging (Correlation ID)
- แสดง User-friendly Error Messages (ไม่เปิดเผย Technical Details)
- Fallback Strategy: หาก Search ล่ม ใช้ DB Query แทน, หาก CDN ล่ม ใช้ Origin Server

### Monitoring & Observability / การติดตามและสังเกตการณ์

- **Metrics (Prometheus + Grafana):**
  - Checkout Conversion Rate
  - Payment Success/Failure Rate
  - Order Processing Time (P50, P95, P99)
  - Search Latency & Zero Results Rate
  - Cart Abandonment Rate
- **Logging (ELK Stack):**
  - Structured Logging (JSON Format)
  - Correlation ID สำหรับ Distributed Tracing
  - PII Masking ใน Logs
- **Alerting:**
  - Payment Failure Rate > 5% → Alert
  - Checkout Error Rate > 2% → Alert
  - Stock Discrepancy Detected → Alert
  - Search Latency P99 > 2s → Alert
- **Distributed Tracing (Jaeger / OpenTelemetry):**
  - Trace ทั้ง Request Lifecycle (Frontend → API → DB → External Services)
  - ระบุ Bottleneck ได้อย่างรวดเร็ว

---

**Last Updated:** February 24, 2026
