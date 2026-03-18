# Precision Agriculture System Flow / Flow ระบบเกษตรแม่นยำ

## 1. Drone Survey Flow / Flow การสำรวจด้วยโดรน

```
┌─────────────────────────┐
│   Mission Planning       │
│   วางแผนภารกิจบิน        │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   Pre-flight Check       │
│   ตรวจสอบก่อนบิน         │
└───────────┬─────────────┘
            │
       ┌────┴────┐
       │         │
       ▼         ▼
  ┌────────┐ ┌────────┐
  │ Pass   │ │ Fail   │
  └───┬────┘ └───┬────┘
      │          │
      │          └──► Maintenance Alert / แจ้งซ่อมบำรุง
      ▼
┌─────────────────────────┐
│   Execute Flight         │
│   ดำเนินการบินสำรวจ       │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   Image Capture          │
│   ถ่ายภาพ Multispectral  │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   Data Processing        │
│   ประมวลผลภาพ & สร้างแผนที่│
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   NDVI Map Generation    │
│   สร้างแผนที่สุขภาพพืช    │
└─────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Mission Planning / วางแผนภารกิจบิน**
   - กำหนดขอบเขตพื้นที่สำรวจจาก GIS boundary
   - คำนวณเส้นทางบิน waypoints อัตโนมัติ
   - ตั้งค่าความสูงบิน ความละเอียดภาพ และ overlap ratio
   - ตรวจสอบข้อจำกัดน่านฟ้า (No-fly zone)

2. **Pre-flight Check / ตรวจสอบก่อนบิน**
   - ตรวจสอบสภาพอากาศ ลม และทัศนวิสัย
   - ตรวจแบตเตอรี่ มอเตอร์ และ GPS lock
   - ทดสอบกล้อง multispectral และ calibration panel
   - ยืนยันพื้นที่ปลอดภัยสำหรับ takeoff/landing

3. **Execute Flight / ดำเนินการบินสำรวจ**
   - ส่งโดรนขึ้นบินตามแผนภารกิจอัตโนมัติ
   - ติดตาม telemetry แบบ real-time (ตำแหน่ง แบตเตอรี่ ความสูง)
   - รองรับ manual override กรณีฉุกเฉิน
   - บันทึก flight log ทุกภารกิจ

4. **Image Capture / ถ่ายภาพ Multispectral**
   - ถ่ายภาพในย่าน NIR, Red Edge, RGB พร้อม geotag
   - ตั้งค่า shutter interval ตาม ground speed
   - ตรวจสอบคุณภาพภาพระหว่างบิน
   - เก็บ radiometric calibration data

5. **Data Processing / ประมวลผลภาพ**
   - Stitch ภาพด้วย photogrammetry engine
   - สร้าง orthomosaic map และ digital elevation model
   - คำนวณ vegetation indices (NDVI, NDRE, SAVI)
   - Export ผลลัพธ์เป็น GeoTIFF สำหรับ GIS platform

---

## 2. Soil Analysis Flow / Flow การวิเคราะห์ดิน

```
┌─────────────────────────┐
│   Sampling Plan          │
│   วางแผนจุดเก็บตัวอย่าง   │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   Field Sampling         │
│   เก็บตัวอย่างดินในแปลง   │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   Lab Analysis           │
│   วิเคราะห์ในห้องปฏิบัติการ│
└───────────┬─────────────┘
            │
       ┌────┴────┐
       │         │
       ▼         ▼
  ┌────────┐ ┌────────┐
  │Normal  │ │Deficient│
  └───┬────┘ └───┬────┘
      │          │
      │          └──► Generate Fertilizer Recommendation
      ▼
┌─────────────────────────┐
│   Update Soil Map        │
│   อัปเดตแผนที่ดิน        │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   Zone Classification    │
│   แบ่งโซนการจัดการ       │
└─────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Sampling Plan / วางแผนจุดเก็บตัวอย่าง**
   - กำหนดจุดเก็บตัวอย่างแบบ grid หรือ zone-based
   - ใช้ข้อมูล yield map เดิมกำหนดจุดวิกฤต
   - บันทึกพิกัด GPS ของทุกจุดเก็บตัวอย่าง
   - ระบุความลึกดินที่ต้องการวิเคราะห์

2. **Field Sampling / เก็บตัวอย่างดินในแปลง**
   - เก็บตัวอย่างดินตามจุดที่กำหนด พร้อม barcode label
   - บันทึกสภาพแปลง ความชื้นผิวดิน และพืชคลุมดิน
   - ถ่ายภาพจุดเก็บตัวอย่างพร้อม geotag
   - จัดเก็บตัวอย่างในอุณหภูมิควบคุมเพื่อส่งห้องปฏิบัติการ

3. **Lab Analysis / วิเคราะห์ในห้องปฏิบัติการ**
   - วิเคราะห์ pH, OM, N, P, K, EC และธาตุอาหารรอง
   - ตรวจสอบ texture (sand, silt, clay ratio)
   - วิเคราะห์ CEC และ base saturation
   - ส่งผลวิเคราะห์กลับระบบพร้อม QC flag

4. **Zone Classification / แบ่งโซนการจัดการ**
   - ใช้ Kriging interpolation สร้างแผนที่คุณสมบัติดิน
   - จัดกลุ่มโซนตาม management zone algorithm
   - คำนวณสูตรปุ๋ยแนะนำเฉพาะโซน
   - สร้าง prescription map สำหรับ variable rate application

---

## 3. Weather Integration Flow / Flow การเชื่อมต่อข้อมูลสภาพอากาศ

```
┌─────────────────────────┐
│   Weather Station Sync   │
│   ซิงค์สถานีอากาศ        │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   Data Validation        │
│   ตรวจสอบคุณภาพข้อมูล    │
└───────────┬─────────────┘
            │
       ┌────┴────┐
       │         │
       ▼         ▼
  ┌────────┐ ┌────────┐
  │Valid   │ │Invalid │
  └───┬────┘ └───┬────┘
      │          │
      │          └──► Flag & Use Fallback Source
      ▼
┌─────────────────────────┐
│   Forecast Processing    │
│   ประมวลผลพยากรณ์        │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   Alert Generation       │
│   สร้างการแจ้งเตือน      │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   Farm Decision Support  │
│   สนับสนุนการตัดสินใจ     │
└─────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Weather Station Sync / ซิงค์สถานีอากาศ**
   - รับข้อมูลจากสถานี on-site ทุก 15 นาที
   - ดึงข้อมูลจาก API กรมอุตุนิยมวิทยาและ third-party
   - บันทึกอุณหภูมิ ความชื้น ลม ฝน แสงแดด
   - ซิงค์ข้อมูลย้อนหลังกรณี connection drop

2. **Data Validation / ตรวจสอบคุณภาพข้อมูล**
   - ตรวจจับค่าผิดปกติ (outlier detection) ด้วย statistical bounds
   - เปรียบเทียบข้อมูลข้ามสถานีใกล้เคียง
   - ตรวจสอบ sensor drift และ calibration status
   - ใช้ข้อมูลสำรองจากแหล่งอื่นกรณี sensor ล้มเหลว

3. **Forecast Processing / ประมวลผลพยากรณ์**
   - รวม ensemble forecast จากหลายแหล่ง
   - คำนวณ evapotranspiration (ET₀) ด้วย Penman-Monteith
   - พยากรณ์ GDD (Growing Degree Days) ล่วงหน้า 7 วัน
   - ประเมินความเสี่ยงโรคพืชตามสภาพอากาศ

4. **Alert Generation / สร้างการแจ้งเตือน**
   - แจ้งเตือนน้ำค้างแข็ง พายุ และฝนหนัก
   - แจ้งเตือนช่วงเวลาที่เหมาะสมสำหรับฉีดพ่น
   - แจ้งเตือนภัยแล้งและความเครียดความร้อน
   - ส่งผ่าน push notification, SMS และ LINE

---

## 4. Variable Rate Application Flow / Flow การให้ปัจจัยแบบแปรผัน

```
┌─────────────────────────┐
│   Load Prescription Map  │
│   โหลดแผนที่สั่งงาน      │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   Equipment Calibration  │
│   สอบเทียบอุปกรณ์        │
└───────────┬─────────────┘
            │
       ┌────┴────┐
       │         │
       ▼         ▼
  ┌────────┐ ┌────────┐
  │ Pass   │ │ Fail   │
  └───┬────┘ └───┬────┘
      │          │
      │          └──► Recalibrate Equipment
      ▼
┌─────────────────────────┐
│   Field Execution        │
│   ปฏิบัติงานในแปลง       │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   As-Applied Logging     │
│   บันทึกผลการปฏิบัติงาน  │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   Variance Report        │
│   รายงานส่วนต่าง         │
└─────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Load Prescription Map / โหลดแผนที่สั่งงาน**
   - นำเข้า prescription map จากระบบวิเคราะห์ดิน/พืช
   - แปลงเป็นรูปแบบที่เครื่องจักร ISOBUS รองรับ
   - ตรวจสอบ rate limits ไม่เกินขีดจำกัดอุปกรณ์
   - ส่งไฟล์ไปยัง controller ของเครื่องจักร

2. **Equipment Calibration / สอบเทียบอุปกรณ์**
   - ทดสอบ flow rate ของหัวฉีดแต่ละหัว
   - ตรวจสอบ GPS accuracy ของ auto-steer
   - สอบเทียบ speed sensor และ application rate
   - บันทึกผล calibration เข้าระบบ

3. **Field Execution / ปฏิบัติงานในแปลง**
   - ควบคุมอัตราการให้ปุ๋ย/สาร ตามตำแหน่ง GPS แบบ real-time
   - ปรับ rate อัตโนมัติตามความเร็วเครื่องจักร
   - แสดง guidance line และ coverage map บนจอ
   - บันทึก section control เพื่อลดการซ้อนทับ

4. **As-Applied Logging / บันทึกผลการปฏิบัติงาน**
   - บันทึก actual rate ที่ใช้จริงทุกจุด GPS
   - เปรียบเทียบ prescribed vs applied rate
   - คำนวณปริมาณวัสดุที่ใช้จริงทั้งหมด
   - สร้าง as-applied map สำหรับเก็บประวัติ

---

## 5. IoT Sensor Network Flow / Flow เครือข่ายเซ็นเซอร์ IoT

```
┌─────────────────────────┐
│   Sensor Deployment      │
│   ติดตั้งเซ็นเซอร์        │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   Data Transmission      │
│   ส่งข้อมูลผ่าน LoRaWAN  │
└───────────┬─────────────┘
            │
       ┌────┴────┐
       │         │
       ▼         ▼
  ┌────────┐ ┌────────┐
  │Success │ │Timeout │
  └───┬────┘ └───┬────┘
      │          │
      │          └──► Retry & Store Locally
      ▼
┌─────────────────────────┐
│   Edge Processing        │
│   ประมวลผลที่ Edge Gateway│
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   Cloud Ingestion        │
│   รับข้อมูลเข้า Cloud    │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   Anomaly Detection      │
│   ตรวจจับความผิดปกติ     │
└─────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Sensor Deployment / ติดตั้งเซ็นเซอร์**
   - วางเซ็นเซอร์วัดความชื้นดิน อุณหภูมิ EC ตามโซน
   - ติดตั้ง weather station ประจำแปลง
   - ตั้งค่า node ID, sampling interval และ thresholds
   - ทดสอบ signal strength และ battery level

2. **Data Transmission / ส่งข้อมูลผ่าน LoRaWAN**
   - ส่งข้อมูลผ่าน LoRaWAN gateway ทุก 30 นาที
   - ใช้ adaptive data rate ตาม signal quality
   - เก็บข้อมูล buffer ใน local memory กรณีส่งไม่ได้
   - รองรับ OTA firmware update ผ่าน LoRaWAN Class C

3. **Edge Processing / ประมวลผลที่ Edge Gateway**
   - กรองข้อมูล noise และ duplicate packets
   - คำนวณค่าเฉลี่ย rolling average ระดับแปลง
   - ตรวจจับ threshold breach แจ้งเตือนทันที
   - Forward ข้อมูลที่ผ่านการกรองไปยัง cloud

4. **Anomaly Detection / ตรวจจับความผิดปกติ**
   - ใช้ ML model ตรวจจับ pattern ผิดปกติ
   - แยกแยะ sensor fault vs actual field anomaly
   - สร้าง alert พร้อมระดับความรุนแรง
   - แนะนำ action plan ตามประเภทความผิดปกติ

---

## 6. Automated Irrigation Flow / Flow ระบบชลประทานอัตโนมัติ

```
┌─────────────────────────┐
│   Moisture Monitoring    │
│   ตรวจวัดความชื้นดิน     │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   ET Calculation         │
│   คำนวณการคายระเหย      │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   Irrigation Scheduling  │
│   วางตารางให้น้ำ         │
└───────────┬─────────────┘
            │
       ┌────┴────┐
       │         │
       ▼         ▼
  ┌────────┐ ┌────────┐
  │ Needed │ │ Skip   │
  └───┬────┘ └───┬────┘
      │          │
      │          └──► Log Skip Reason
      ▼
┌─────────────────────────┐
│   Valve Control          │
│   ควบคุมวาล์วให้น้ำ      │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   Water Usage Logging    │
│   บันทึกปริมาณน้ำที่ใช้   │
└─────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Moisture Monitoring / ตรวจวัดความชื้นดิน**
   - อ่านค่าความชื้นดินจากเซ็นเซอร์ทุกโซน
   - คำนวณ soil water deficit จาก field capacity
   - พิจารณาความชื้นดินที่ความลึกหลายระดับ
   - แจ้งเตือนเมื่อความชื้นต่ำกว่า MAD threshold

2. **ET Calculation / คำนวณการคายระเหย**
   - คำนวณ reference ET₀ จากข้อมูลอากาศ
   - ปรับด้วย crop coefficient (Kc) ตามระยะเจริญเติบโต
   - หัก effective rainfall จากปริมาณน้ำฝนจริง
   - คำนวณ net irrigation requirement ต่อโซน

3. **Irrigation Scheduling / วางตารางให้น้ำ**
   - กำหนดลำดับโซนตามความเร่งด่วน
   - หลีกเลี่ยงช่วงเวลาค่าไฟสูง (peak tariff)
   - ปรับตารางอัตโนมัติตามพยากรณ์ฝน
   - ตรวจสอบ water pressure และ pump capacity

4. **Valve Control / ควบคุมวาล์วให้น้ำ**
   - เปิด-ปิดวาล์วโซนตามตาราง ผ่าน MQTT command
   - ตรวจจับ flow rate ผิดปกติ (ท่อแตก/อุดตัน)
   - ปรับ pulse irrigation สำหรับดินทราย
   - หยุดอัตโนมัติเมื่อถึงปริมาณน้ำที่กำหนด

---

## 7. Yield Prediction Flow / Flow การพยากรณ์ผลผลิต

```
┌─────────────────────────┐
│   Data Collection        │
│   รวบรวมข้อมูลปัจจัย     │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   Feature Engineering    │
│   สร้าง Feature Set      │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   Model Inference        │
│   ทำนายผลผลิต            │
└───────────┬─────────────┘
            │
       ┌────┴────┐
       │         │
       ▼         ▼
  ┌────────┐ ┌────────┐
  │ High   │ │ Low    │
  │Confidence│ │Confidence│
  └───┬────┘ └───┬────┘
      │          │
      │          └──► Request Additional Data
      ▼
┌─────────────────────────┐
│   Yield Map Generation   │
│   สร้างแผนที่ผลผลิต      │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   Business Planning      │
│   วางแผนธุรกิจ           │
└─────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Data Collection / รวบรวมข้อมูลปัจจัย**
   - รวมข้อมูล NDVI time-series ตลอดฤดูกาล
   - รวมข้อมูลสภาพอากาศ ฝนสะสม และ GDD
   - รวมข้อมูลดิน ปุ๋ย สารเคมี และการให้น้ำ
   - รวมข้อมูล historical yield จากฤดูกาลก่อน

2. **Feature Engineering / สร้าง Feature Set**
   - คำนวณ vegetation index trajectory features
   - สร้าง weather anomaly indicators
   - คำนวณ cumulative stress index ตลอดฤดู
   - Normalize features ตาม field-level statistics

3. **Model Inference / ทำนายผลผลิต**
   - รัน ensemble model (XGBoost + LSTM + CNN)
   - คำนวณ prediction interval และ confidence score
   - เปรียบเทียบกับ benchmark yield ระดับภูมิภาค
   - ระบุปัจจัยที่มีผลกระทบสูงสุด (feature importance)

4. **Business Planning / วางแผนธุรกิจ**
   - ประมาณรายได้จากผลผลิตที่พยากรณ์
   - วางแผน logistics การเก็บเกี่ยวและขนส่ง
   - ทำสัญญาขายล่วงหน้าตามปริมาณคาดการณ์
   - ปรับแผนการเงินและ cash flow ตามฤดูกาล

---

## 8. Analytics Dashboard Flow / Flow แดชบอร์ดวิเคราะห์

```
┌─────────────────────────┐
│   Data Aggregation       │
│   รวบรวมข้อมูลทุกแหล่ง   │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   ETL Processing         │
│   แปลงและจัดระเบียบข้อมูล │
└───────────┬─────────────┘
            │
       ┌────┴────┐
       │         │
       ▼         ▼
  ┌────────┐ ┌────────┐
  │Success │ │Error   │
  └───┬────┘ └───┬────┘
      │          │
      │          └──► Retry & Alert Data Team
      ▼
┌─────────────────────────┐
│   KPI Calculation        │
│   คำนวณตัวชี้วัด         │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   Dashboard Rendering    │
│   แสดงผล Dashboard      │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│   Report Distribution    │
│   กระจายรายงาน           │
└─────────────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Data Aggregation / รวบรวมข้อมูลทุกแหล่ง**
   - ดึงข้อมูลจาก IoT sensors, drone surveys, soil labs
   - รวมข้อมูลสภาพอากาศและตลาดราคาพืช
   - นำเข้าข้อมูลต้นทุน ปุ๋ย สารเคมี แรงงาน
   - ซิงค์ข้อมูล ERP/accounting ระดับฟาร์ม

2. **ETL Processing / แปลงและจัดระเบียบข้อมูล**
   - ทำ data cleansing และ deduplication
   - แปลงหน่วยให้เป็นมาตรฐานเดียวกัน
   - จัดกลุ่มข้อมูลตามฟาร์ม แปลง โซน และฤดูกาล
   - บันทึกลง data warehouse พร้อม partitioning

3. **KPI Calculation / คำนวณตัวชี้วัด**
   - คำนวณ yield per rai, cost per kg, water use efficiency
   - คำนวณ ROI ของปัจจัยการผลิตแต่ละชนิด
   - เปรียบเทียบ performance ข้ามฤดูกาลและข้ามแปลง
   - ติดตาม sustainability metrics (carbon, water footprint)

4. **Report Distribution / กระจายรายงาน**
   - สร้าง automated weekly/monthly report
   - ส่ง executive summary ให้ผู้บริหาร
   - แชร์ field-level insights ให้ทีมภาคสนาม
   - Export ข้อมูลสำหรับ regulatory compliance

---

## Notes / หมายเหตุ

### Compliance / การปฏิบัติตามกฎระเบียบ
- ข้อมูลสารเคมีต้องเป็นไปตาม พ.ร.บ.วัตถุอันตราย และ GAP certification
- บันทึกการใช้โดรนต้องเป็นไปตามข้อกำหนด กสทช. และ สำนักงานการบินพลเรือน
- ข้อมูลแปลงเกษตรต้องรองรับ PDPA สำหรับข้อมูลเกษตรกร
- รายงานผลผลิตต้องเป็นไปตามมาตรฐาน กรมวิชาการเกษตร

### Performance / ประสิทธิภาพ
- IoT data ingestion ต้องรองรับ 10,000 data points/minute
- Dashboard queries ต้อง respond ภายใน 3 วินาที
- Drone image processing pipeline ต้องเสร็จภายใน 2 ชั่วโมงต่อ 100 rai
- Irrigation valve response time ต้องไม่เกิน 5 วินาที

### Integration / การเชื่อมต่อ
- รองรับ ISOBUS protocol สำหรับเครื่องจักรเกษตร
- เชื่อมต่อ API กรมอุตุนิยมวิทยา และ GISTDA satellite data
- รองรับ data exchange มาตรฐาน AgGateway ADAPT framework
- เชื่อมต่อ ERP/accounting ผ่าน REST API

### Best Practices / แนวปฏิบัติที่ดี
- ใช้ edge computing ลด latency สำหรับ real-time irrigation control
- เก็บ raw sensor data แยกจาก processed data เสมอ
- ทำ model retraining ทุกสิ้นฤดูกาลด้วย actual yield data
- ใช้ digital twin สำหรับ simulation ก่อนปรับ prescription map จริง
