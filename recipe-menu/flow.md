# Recipe / Menu Management System Flow / Flow ระบบจัดการสูตรอาหารและเมนู

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบจัดการสูตรอาหารและเมนู ครอบคลุมกระบวนการสร้างสูตร การคำนวณต้นทุน โภชนาการ การออกแบบเมนู ไปจนถึงเมนูดิจิทัล

---

## 🔄 Core Flows / Flow หลัก

### 1. Recipe Creation Flow / Flow การสร้างสูตรอาหาร

```
┌─────────────────┐
│  Chef /         │
│  Manager        │
│  Creates Recipe │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Enter Basic    │
│  Info           │
│  - Name         │
│  - Category     │
│  - Cuisine      │
│  - Yield        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add            │
│  Ingredients    │
│  - Item         │
│  - Quantity     │
│  - Unit         │
│  - Prep Method  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Write          │
│  Preparation    │
│  Steps          │
│  (with Photos)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Timing     │
│  - Prep Time    │
│  - Cook Time    │
│  - Plating Time │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auto-calculate │
│  - Cost         │
│  - Nutrition    │
│  - Allergens    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Test &         │
│  Approve        │
│  Recipe         │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Approve│ │Revise│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Modify Recipe
   │
   ▼
┌─────────────────┐
│  Publish        │
│  Recipe         │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Chef/Manager Creates Recipe / เชฟ/ผู้จัดการสร้างสูตร**
   - เลือก "New Recipe"
   - กำหนด Recipe Owner
   - กำหนด Access Level (Private/Shared)

2. **Enter Basic Info / กรอกข้อมูลพื้นฐาน**
   - ชื่อเมนู (ไทย/อังกฤษ)
   - หมวดหมู่ (Appetizer, Main, Dessert)
   - ประเภทอาหาร (Thai, Italian, Japanese)
   - Yield: จำนวนจาน/เสิร์ฟ
   - Portion Size

3. **Add Ingredients / เพิ่มวัตถุดิบ**
   - เลือกจาก Ingredient Database
   - กำหนดปริมาณ + หน่วย (กรัม, ml, ช้อนโต๊ะ)
   - วิธีเตรียม (สับ, หั่น, บด)
   - แยก Sub-recipe (เช่น ซอส แยกต่างหาก)

4. **Write Preparation Steps / เขียนขั้นตอน**
   - เรียงลำดับขั้นตอน
   - แนบรูปภาพแต่ละขั้นตอน
   - แนบวิดีโอ (ถ้ามี)
   - ระบุอุณหภูมิ, เวลา

5. **Set Timing / กำหนดเวลา**
   - Prep Time: เวลาเตรียม
   - Cook Time: เวลาปรุง
   - Plating Time: เวลาจัดจาน
   - Total Time = Prep + Cook + Plating

6. **Auto-calculate / คำนวณอัตโนมัติ**
   - ต้นทุนจากราคาวัตถุดิบ
   - คุณค่าทางโภชนาการ
   - สารก่อภูมิแพ้ (Allergens)

7. **Test & Approve Recipe / ทดสอบและอนุมัติ**
   - ทดลองทำจริง
   - ชิมและปรับปรุง
   - ถ่ายภาพจานสำเร็จ
   - หัวหน้าเชฟอนุมัติ

---

### 2. Ingredient Costing Flow / Flow การคำนวณต้นทุนวัตถุดิบ

```
┌─────────────────┐
│  Update         │
│  Ingredient     │
│  Prices         │
│  (Supplier)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Unit Cost      │
│  (per gram/ml)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply Waste    │
│  Factor         │
│  (Trim/Peel)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Recipe Cost    │
│  (Sum of All    │
│   Ingredients)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add Overhead   │
│  Cost           │
│  (Labor, Gas,   │
│   Packaging)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Food Cost %    │
│  & Selling      │
│  Price          │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Within│  │Over  │
│Target│  │Target│
│(28-35%)│ │      │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Re-engineer Recipe
   │
   ▼
┌─────────────────┐
│  Approve        │
│  Pricing        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Update Ingredient Prices / อัปเดตราคาวัตถุดิบ**
   - รับใบเสนอราคาจาก Supplier
   - อัปเดตราคาใน Database
   - เก็บประวัติราคา (Price History)
   - คำนวณราคาเฉลี่ย (ถ้ามีหลาย Supplier)

2. **Calculate Unit Cost / คำนวณต้นทุนต่อหน่วย**
   - ราคาซื้อ ÷ ปริมาณ = ต้นทุนต่อกรัม/ml
   - แปลงหน่วย (กก. → กรัม, ลิตร → ml)

3. **Apply Waste Factor / ใช้ค่า Waste Factor**
   - กุ้ง: Waste 40% (หัว, เปลือก)
   - ผัก: Waste 10-20% (เปลือก, ราก)
   - เนื้อ: Waste 15-25% (กระดูก, มัน)
   - Edible Portion Cost = Unit Cost ÷ (1 - Waste%)

4. **Calculate Recipe Cost / คำนวณต้นทุนสูตร**
   - รวมต้นทุนวัตถุดิบทั้งหมด
   - รวม Sub-recipe Costs
   - Cost per Portion = Total ÷ Yield

5. **Add Overhead Cost / เพิ่มต้นทุนค่าใช้จ่าย**
   - Labor Cost (ค่าแรง)
   - Energy Cost (แก๊ส, ไฟฟ้า)
   - Packaging Cost (กล่อง, ถุง)
   - ค่าเสื่อมอุปกรณ์

6. **Calculate Food Cost % & Selling Price / คำนวณ Food Cost % และราคาขาย**
   - Food Cost % = (Food Cost ÷ Selling Price) × 100
   - Target: 28-35%
   - Selling Price = Food Cost ÷ Target %
   - ปรับตาม Market Price

---

### 3. Nutrition Calculation Flow / Flow การคำนวณคุณค่าโภชนาการ

```
┌─────────────────┐
│  Recipe         │
│  Ingredients    │
│  Defined        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Lookup         │
│  Nutrition DB   │
│  per Ingredient │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply          │
│  Cooking        │
│  Loss Factors   │
│  (Heat, Water)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  per Portion    │
│  - Calories     │
│  - Protein      │
│  - Fat          │
│  - Carbs        │
│  - Fiber        │
│  - Sodium       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Nutrition      │
│  Label          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check          │
│  Dietary        │
│  Compliance     │
│  (Low-sodium,   │
│   Keto, etc.)   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Recipe Ingredients Defined / ระบุวัตถุดิบในสูตร**
   - ดึงรายการวัตถุดิบจาก Recipe
   - ดึงปริมาณที่ใช้

2. **Lookup Nutrition DB / ค้นหาฐานข้อมูลโภชนาการ**
   - ใช้ USDA FoodData Central
   - ใช้ฐานข้อมูลอาหารไทย (กรมอนามัย)
   - ดึง Macro/Micronutrients

3. **Apply Cooking Loss Factors / ใช้ค่าสูญเสียจากการปรุง**
   - Vitamin C: สูญเสีย 30-50% จากความร้อน
   - น้ำระเหย: สูญเสียน้ำหนัก
   - ไขมันดูดซึม (ทอด)

4. **Calculate per Portion / คำนวณต่อจาน**
   - Calories (kcal)
   - Protein (g), Fat (g), Carbohydrates (g)
   - Fiber (g), Sugar (g)
   - Sodium (mg), Cholesterol (mg)
   - Vitamins & Minerals

5. **Generate Nutrition Label / สร้างฉลากโภชนาการ**
   - ตามรูปแบบ อย.
   - % Daily Value
   - Serving Size Information

6. **Check Dietary Compliance / ตรวจสอบ Dietary Compliance**
   - Low-sodium: < 600mg/serving
   - Low-calorie: < 500 kcal
   - Keto: < 20g Carbs
   - Vegan/Vegetarian Compliance

---

### 4. Menu Design Flow / Flow การออกแบบเมนู

```
┌─────────────────┐
│  Select         │
│  Menu Type      │
│  - À la carte   │
│  - Set Menu     │
│  - Buffet       │
│  - Seasonal     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Choose         │
│  Recipes for    │
│  Menu           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Arrange        │
│  Menu Layout    │
│  - Categories   │
│  - Order        │
│  - Highlights   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Prices     │
│  - Individual   │
│  - Set/Combo    │
│  - Happy Hour   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add            │
│  Descriptions   │
│  & Photos       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review &       │
│  Approve        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Publish to     │
│  Channels       │
│  (Print/Digital)│
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Select Menu Type / เลือกประเภทเมนู**
   - À la carte: สั่งเป็นรายจาน
   - Set Menu: เมนู Set (Lunch Set, Course)
   - Buffet: บุฟเฟ่ต์
   - Seasonal: เมนูตามฤดูกาล
   - Special Event: เมนูงานพิเศษ

2. **Choose Recipes for Menu / เลือกสูตรสำหรับเมนู**
   - เลือกจาก Recipe Library
   - ตรวจสอบ Ingredient Availability
   - สร้างความหลากหลาย (Balance)

3. **Arrange Menu Layout / จัดวางเมนู**
   - จัดหมวดหมู่ (Starter, Main, Dessert, Drink)
   - จัดลำดับภายในหมวด
   - กำหนด Featured Items
   - กำหนด Chef's Recommendation

4. **Set Prices / กำหนดราคา**
   - ราคาปกติ
   - ราคา Set/Combo (ประหยัดกว่า)
   - Happy Hour Pricing
   - Member/Loyalty Pricing

5. **Add Descriptions & Photos / เพิ่มคำอธิบายและรูปภาพ**
   - คำอธิบายน่ากิน (Enticing Description)
   - Food Photography คุณภาพสูง
   - ระบุ Dietary Icons (Vegan, Gluten-free)
   - ระบุ Spice Level

6. **Review & Approve / ทบทวนและอนุมัติ**
   - ตรวจสอบ Pricing Consistency
   - ตรวจสอบ Food Photography
   - ตรวจสอบ Allergen Info
   - ผู้จัดการอนุมัติ

7. **Publish to Channels / เผยแพร่**
   - ส่งพิมพ์ (Print Menu)
   - อัปเดต Digital Menu
   - อัปเดต Website/App
   - อัปเดต Delivery Platforms

---

### 5. Allergy Tagging Flow / Flow การแท็กสารก่อภูมิแพ้

```
┌─────────────────┐
│  Ingredient     │
│  Added to       │
│  Recipe         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auto-detect    │
│  Allergens      │
│  from Ingredient│
│  Database       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check 14       │
│  Major          │
│  Allergens      │
│  - Gluten       │
│  - Dairy        │
│  - Nuts         │
│  - Shellfish    │
│  - Egg          │
│  - Soy...       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Cross-         │
│  contamination  │
│  Risk Check     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Allergen       │
│  Matrix         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Display on     │
│  Menu &         │
│  POS System     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Ingredient Added to Recipe / เพิ่มวัตถุดิบในสูตร**
   - ทุกครั้งที่เพิ่ม/แก้ไขวัตถุดิบ
   - Trigger Allergen Re-check

2. **Auto-detect Allergens / ตรวจจับ Allergen อัตโนมัติ**
   - ค้นหาใน Ingredient Allergen Database
   - รวม Sub-recipe Allergens
   - รวม Hidden Allergens (เช่น เนยใน Bread)

3. **Check 14 Major Allergens / ตรวจ 14 Allergen หลัก**
   - Gluten (กลูเตน)
   - Dairy/Milk (นม)
   - Egg (ไข่)
   - Peanuts (ถั่วลิสง)
   - Tree Nuts (ถั่วเปลือกแข็ง)
   - Fish (ปลา)
   - Shellfish (สัตว์เปลือกแข็ง)
   - Soy (ถั่วเหลือง)
   - Wheat (ข้าวสาลี)
   - Sesame (งา)
   - Mustard, Celery, Lupin, Sulphites

4. **Cross-contamination Risk Check / ตรวจสอบการปนเปื้อน**
   - Shared Equipment (เตาเดียวกับ Gluten)
   - Shared Fryer (น้ำมันทอดร่วม)
   - "May Contain" Warning

5. **Generate Allergen Matrix / สร้าง Allergen Matrix**
   - ตารางสรุป Allergen ต่อเมนู
   - Color-coded Icons
   - PDF สำหรับ Print

6. **Display on Menu & POS / แสดงบนเมนูและ POS**
   - Icons บนเมนู (🥜🥛🌾)
   - POS แจ้งเตือนเมื่อสั่ง
   - Kitchen Display แสดง Allergen Alert

---

### 6. Recipe Scaling Flow / Flow การปรับขนาดสูตร

```
┌─────────────────┐
│  Input          │
│  Target Yield   │
│  (# of Portions)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Scaling        │
│  Factor         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Scale          │
│  Ingredients    │
│  (× Factor)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Adjust         │
│  Non-linear     │
│  Items          │
│  (Spice, Salt,  │
│   Yeast)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Recalculate    │
│  Cost &         │
│  Nutrition      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Prep Sheet     │
│  for Kitchen    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Input Target Yield / ระบุจำนวนที่ต้องการ**
   - จำนวนจาน/เสิร์ฟ
   - จำนวนคน (Event Catering)
   - Batch Size

2. **Calculate Scaling Factor / คำนวณค่า Scaling**
   - Factor = Target Yield ÷ Original Yield
   - เช่น 100 จาน ÷ 10 จาน = 10x

3. **Scale Ingredients / ปรับปริมาณวัตถุดิบ**
   - ทุก Ingredient × Factor
   - แปลงหน่วยให้เหมาะสม (กรัม → กก.)
   - ปัดเศษให้ใช้งานจริงได้

4. **Adjust Non-linear Items / ปรับรายการที่ไม่เป็นเชิงเส้น**
   - เกลือ/เครื่องเทศ: Scale 75-80%
   - Yeast: Scale ไม่เป็นเชิงเส้น
   - Gelatin: ปรับตาม Volume
   - Baking Soda/Powder: ปรับตามสูตร

5. **Recalculate Cost & Nutrition / คำนวณต้นทุนและโภชนาการใหม่**
   - ต้นทุนรวมใหม่
   - ตรวจสอบ Bulk Pricing
   - Nutrition ต่อ Portion (ไม่เปลี่ยน)

6. **Generate Prep Sheet / สร้าง Prep Sheet**
   - รายการวัตถุดิบ + ปริมาณ
   - เวลาเตรียมโดยประมาณ
   - Equipment ที่ต้องใช้
   - ส่งให้ Kitchen Staff

---

### 7. Recipe Version Control Flow / Flow การควบคุมเวอร์ชันสูตร

```
┌─────────────────┐
│  Chef Modifies  │
│  Existing       │
│  Recipe         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create New     │
│  Version        │
│  (v1 → v2)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Track          │
│  Changes        │
│  - Ingredients  │
│  - Steps        │
│  - Yield        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Compare        │
│  Versions       │
│  (Diff View)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Test New       │
│  Version        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Approve│ │Revert│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Revert to Previous
   │
   ▼
┌─────────────────┐
│  Activate       │
│  New Version    │
│  & Archive Old  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Chef Modifies Recipe / เชฟแก้ไขสูตร**
   - เปลี่ยนวัตถุดิบ
   - ปรับปริมาณ
   - แก้ไขขั้นตอน

2. **Create New Version / สร้างเวอร์ชันใหม่**
   - Version Number อัตโนมัติ (v1.0, v1.1, v2.0)
   - บันทึก Modified By + Date
   - บันทึกเหตุผลที่เปลี่ยน

3. **Track Changes / ติดตามการเปลี่ยนแปลง**
   - Diff ของ Ingredients
   - Diff ของ Steps
   - Impact on Cost/Nutrition

4. **Compare Versions / เปรียบเทียบเวอร์ชัน**
   - Side-by-side Comparison
   - Highlight สิ่งที่เปลี่ยน
   - Cost Comparison

5. **Test New Version / ทดสอบเวอร์ชันใหม่**
   - ทำอาหารจริง
   - ชิมและประเมิน
   - Staff Tasting

6. **Activate New Version / เปิดใช้เวอร์ชันใหม่**
   - เปลี่ยน Active Version
   - อัปเดตเมนู/POS
   - Archive เวอร์ชันเก่า

---

### 8. Digital Menu Flow / Flow เมนูดิจิทัล

```
┌─────────────────┐
│  Customer       │
│  Scans QR Code  │
│  at Table       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Load Digital   │
│  Menu           │
│  (Responsive)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Browse         │
│  Categories     │
│  & Items        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  View Item      │
│  Details        │
│  - Photo        │
│  - Description  │
│  - Price        │
│  - Allergens    │
│  - Nutrition    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Filter         │
│  - Dietary      │
│  - Allergen-free│
│  - Price Range  │
│  - Spice Level  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add to Cart    │
│  (with Options) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Place Order    │
│  (Direct to     │
│   Kitchen)      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Customer Scans QR Code / ลูกค้าสแกน QR**
   - QR Code บนโต๊ะ
   - เปิดเมนูใน Browser (ไม่ต้องลง App)
   - ระบุ Table Number อัตโนมัติ

2. **Load Digital Menu / โหลดเมนูดิจิทัล**
   - Responsive Design (มือถือ/แท็บเล็ต)
   - Multi-language (ไทย/อังกฤษ/จีน/ญี่ปุ่น)
   - แสดง Real-time Availability

3. **Browse Categories & Items / เรียกดูหมวดหมู่**
   - Swipe/Scroll ดูเมนู
   - แสดง Featured/Popular Items
   - แสดง Chef's Recommendation

4. **View Item Details / ดูรายละเอียดเมนู**
   - ภาพอาหารคุณภาพสูง
   - คำอธิบาย
   - ราคา
   - Allergen Icons
   - Nutrition Info (Expandable)

5. **Filter / กรองเมนู**
   - Vegetarian/Vegan
   - Gluten-free, Dairy-free
   - ช่วงราคา
   - ระดับความเผ็ด

6. **Add to Cart / ใส่ตะกร้า**
   - เลือก Options (ระดับเผ็ด, ข้าวเพิ่ม)
   - Customize (ไม่ใส่ผัก, เพิ่มเนื้อ)
   - ระบุจำนวน

7. **Place Order / สั่งอาหาร**
   - ตรวจสอบรายการ
   - ส่ง Order ไป Kitchen Display
   - ได้รับ Order Confirmation

---

## 📝 Notes / หมายเหตุ

### Standards & Compliance / มาตรฐานที่เกี่ยวข้อง

- **Codex Alimentarius**: มาตรฐานอาหารระหว่างประเทศ
- **อย. (FDA Thailand)**: ฉลากโภชนาการ
- **EU FIC Regulation**: 14 Major Allergens
- **USDA FoodData Central**: ฐานข้อมูลโภชนาการ

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- ใช้ Image Optimization สำหรับ Food Photos
- ใช้ CDN สำหรับ Digital Menu
- ใช้ Progressive Loading สำหรับ Menu Pages
- Cache Nutrition Calculations

### Integration Points / จุดเชื่อมต่อ

- **POS System**: ส่งเมนูและราคาไป POS
- **Inventory**: ตรวจสอบ Stock วัตถุดิบ
- **Delivery Platforms**: Sync เมนูกับ Grab/LINE MAN
- **Accounting**: ส่งข้อมูลต้นทุนเข้าระบบบัญชี

---

**Last Updated:** February 24, 2026
