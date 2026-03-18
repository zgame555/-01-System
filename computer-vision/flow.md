# Computer Vision System Flow / Flow ระบบ Computer Vision

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ Computer Vision ครอบคลุมกระบวนการตั้งแต่การนำเข้าภาพ การ Preprocess, Object Detection, Classification, OCR, Face Recognition, Video Analytics และการ Deploy บน Edge

---

## 🔄 Core Flows / Flow หลัก

### 1. Image Ingestion Flow / Flow การนำเข้าภาพ

```
┌─────────────────┐
│  Image Source   │
│  (Camera/Upload/│
│   Stream)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Format         │
│  Detection &    │
│  Validation     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Reject & Log
   ▼
┌─────────────────┐
│  Resize &       │
│  Normalize      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Metadata       │
│  Extraction     │
│  (EXIF/GPS)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Store in       │
│  Object Storage │
│  (S3/GCS)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Index &        │
│  Catalog        │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Image Source / แหล่งที่มาของภาพ**
   - รับภาพจากกล้อง (IP Camera, CCTV), Upload, หรือ Video Stream
   - รองรับ Format: JPEG, PNG, BMP, TIFF, RAW
   - รองรับ Video Format: MP4, RTSP, HLS

2. **Format Detection & Validation / ตรวจสอบ Format**
   - ตรวจสอบ File Type และ Integrity
   - ตรวจสอบ Resolution ขั้นต่ำ
   - ตรวจสอบ File Size Limit

3. **Resize & Normalize / ปรับขนาดและ Normalize**
   - Resize ให้ตรงตาม Model Input Size
   - Normalize Pixel Values (0-1 หรือ -1 to 1)
   - สร้าง Thumbnail สำหรับ Preview

4. **Metadata Extraction / สกัด Metadata**
   - อ่าน EXIF Data (Camera, Settings, Date)
   - สกัด GPS Coordinates (ถ้ามี)
   - บันทึก Source Information

5. **Store & Index / จัดเก็บและทำ Index**
   - บันทึกใน Object Storage (S3/GCS)
   - สร้าง Unique ID สำหรับแต่ละภาพ
   - ทำ Index สำหรับการค้นหา

---

### 2. Image Preprocessing Flow / Flow การเตรียมภาพ

```
┌─────────────────┐
│  Load Raw       │
│  Image          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Color Space    │
│  Conversion     │
│  (RGB/Gray/HSV) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Noise          │
│  Reduction      │
│  (Gaussian/     │
│   Median)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Enhancement    │
│  (Contrast/     │
│   Brightness)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Data           │
│  Augmentation   │
│  (Flip/Rotate/  │
│   Crop/Scale)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Batch          │
│  Preparation    │
│  (Tensor)       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Load Raw Image / โหลดภาพดิบ**
   - โหลดภาพเข้า Memory
   - แปลง Format ให้เป็นมาตรฐาน
   - ตรวจสอบ Channel (RGB, RGBA, Grayscale)

2. **Color Space Conversion / แปลง Color Space**
   - แปลงเป็น RGB, Grayscale หรือ HSV ตามที่ Model ต้องการ
   - จัดการ Alpha Channel
   - Normalize Color Values

3. **Noise Reduction / ลด Noise**
   - ใช้ Gaussian Blur, Median Filter
   - ลด Salt-and-Pepper Noise
   - รักษา Edge Details

4. **Enhancement / ปรับปรุงคุณภาพ**
   - ปรับ Contrast (CLAHE)
   - ปรับ Brightness
   - Histogram Equalization

5. **Data Augmentation / เพิ่มข้อมูล**
   - Flip (Horizontal, Vertical)
   - Rotation, Scale, Crop
   - Color Jitter, Cutout, Mixup

6. **Batch Preparation / เตรียม Batch**
   - แปลงเป็น Tensor
   - จัดเป็น Batch ตาม Batch Size
   - ย้ายไป GPU Memory

---

### 3. Object Detection Flow / Flow การตรวจจับวัตถุ

```
┌─────────────────┐
│  Input Image    │
│  / Video Frame  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Preprocessing  │
│  (Resize/Norm)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Feature        │
│  Extraction     │
│  (Backbone:     │
│   ResNet/EfficientNet)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Detection Head │
│  (YOLO/SSD/     │
│   Faster R-CNN) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Non-Maximum    │
│  Suppression    │
│  (NMS)          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Post-process   │
│  (Filter by     │
│   Confidence)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Output:        │
│  Bounding Boxes │
│  + Labels +     │
│  Confidence     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Input Image / รับภาพ**
   - รับภาพหรือ Video Frame
   - รองรับ Batch Processing
   - รองรับ Real-time Stream

2. **Preprocessing / เตรียมภาพ**
   - Resize ให้ตรงตาม Model Input (เช่น 640x640)
   - Normalize Pixel Values
   - Letterbox Padding (รักษา Aspect Ratio)

3. **Feature Extraction / สกัด Feature**
   - ใช้ Backbone Network (ResNet, EfficientNet, CSPDarknet)
   - สร้าง Feature Maps หลายระดับ (FPN)
   - Extract Multi-scale Features

4. **Detection Head / หัวตรวจจับ**
   - ใช้ YOLO, SSD หรือ Faster R-CNN
   - Predict Bounding Boxes, Class Labels, Confidence Scores
   - ทำนายจากหลาย Scale

5. **Non-Maximum Suppression / NMS**
   - กรอง Overlapping Boxes
   - เลือก Box ที่มี Confidence สูงสุด
   - กำหนด IoU Threshold (เช่น 0.5)

6. **Output / ผลลัพธ์**
   - ส่ง Bounding Boxes, Labels, Confidence Scores
   - Visualize ผลลัพธ์บนภาพ (ถ้าต้องการ)
   - บันทึกผลลัพธ์สำหรับ Analytics

---

### 4. Image Classification Flow / Flow การจำแนกภาพ

```
┌─────────────────┐
│  Input Image    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Preprocessing  │
│  (Resize/Norm/  │
│   CenterCrop)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  CNN Backbone   │
│  (ResNet/ViT/   │
│   EfficientNet) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Classification │
│  Head           │
│  (Softmax/      │
│   Sigmoid)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Top-K          │
│  Predictions    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│High  │  │Low   │
│Conf. │  │Conf. │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Flag for Review
   ▼
┌─────────────────┐
│  Return Result  │
│  & Confidence   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Input & Preprocessing / รับภาพและเตรียม**
   - รับภาพจาก API หรือ Batch
   - Resize, Center Crop, Normalize
   - แปลงเป็น Tensor

2. **CNN Backbone / โครงสร้าง CNN**
   - ผ่าน Backbone (ResNet-50, Vision Transformer, EfficientNet)
   - สกัด Feature Vector
   - ใช้ Transfer Learning จาก Pre-trained Model

3. **Classification Head / หัวจำแนก**
   - ใช้ Softmax สำหรับ Single-label
   - ใช้ Sigmoid สำหรับ Multi-label
   - Output: Probability per Class

4. **Top-K Predictions / ผลลัพธ์ Top-K**
   - เลือก Top-K Classes ที่มี Probability สูงสุด
   - กำหนด Confidence Threshold
   - Flag ภาพที่ Confidence ต่ำ

5. **Return Result / ส่งผลลัพธ์**
   - ส่ง Label, Confidence Score
   - Log Prediction สำหรับ Monitoring
   - รองรับ Batch Results

---

### 5. OCR (Optical Character Recognition) Flow / Flow การอ่านตัวอักษร

```
┌─────────────────┐
│  Document /     │
│  Image Input    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Deskew &       │
│  Rotation       │
│  Correction     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Text Region    │
│  Detection      │
│  (EAST/CRAFT)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Text Line      │
│  Segmentation   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Character      │
│  Recognition    │
│  (CRNN/TrOCR)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Post-process   │
│  (Spell Check/  │
│   Language Det.) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Structured     │
│  Output         │
│  (Text/JSON)    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Document Input / รับเอกสาร**
   - รับภาพเอกสาร (Scan, Photo, PDF)
   - รองรับหลายภาษา (ไทย, อังกฤษ, จีน)
   - ตรวจสอบคุณภาพภาพ

2. **Deskew & Correction / แก้ไขการเอียง**
   - ตรวจจับมุมเอียงของเอกสาร
   - หมุนภาพให้ตรง
   - แก้ไข Perspective Distortion

3. **Text Region Detection / ตรวจจับพื้นที่ข้อความ**
   - ใช้ EAST หรือ CRAFT Model
   - ตรวจจับ Bounding Boxes ของข้อความ
   - แยก Text Region จาก Non-text Region

4. **Text Line Segmentation / แบ่งบรรทัด**
   - แบ่ง Text Region เป็น Lines
   - จัดเรียงตาม Reading Order
   - จัดการ Multi-column Layout

5. **Character Recognition / อ่านตัวอักษร**
   - ใช้ CRNN หรือ TrOCR Model
   - รองรับ Handwritten และ Printed Text
   - Output: Text + Confidence per Character

6. **Post-processing / ประมวลผลหลัง**
   - ตรวจสอบ Spell Check
   - ตรวจจับภาษา
   - จัดรูปแบบ Output (Plain Text, JSON, Structured Data)

---

### 6. Face Recognition Flow / Flow การจดจำใบหน้า

```
┌─────────────────┐
│  Image / Video  │
│  Input          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Face Detection │
│  (MTCNN/        │
│   RetinaFace)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Face Alignment │
│  (Landmark      │
│   Detection)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Face Embedding │
│  (ArcFace/      │
│   FaceNet)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Database       │
│  Matching       │
│  (Vector Search)│
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Match │  │No    │
│Found │  │Match │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Register New / Alert
   ▼
┌─────────────────┐
│  Return         │
│  Identity &     │
│  Confidence     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Image Input / รับภาพ**
   - รับภาพหรือ Video Frame
   - รองรับหลายใบหน้าในภาพเดียว
   - ตรวจสอบคุณภาพภาพ (Blur, Lighting)

2. **Face Detection / ตรวจจับใบหน้า**
   - ใช้ MTCNN หรือ RetinaFace
   - ตรวจจับตำแหน่งใบหน้าในภาพ
   - กรอง False Positives

3. **Face Alignment / จัดตำแหน่งใบหน้า**
   - ตรวจจับ Facial Landmarks (ตา, จมูก, ปาก)
   - หมุนและ Crop ใบหน้าให้ตรง
   - Normalize ขนาดใบหน้า

4. **Face Embedding / สร้าง Embedding**
   - ใช้ ArcFace หรือ FaceNet
   - สร้าง 128/512-dimensional Vector
   - Embedding เป็นตัวแทนของใบหน้า

5. **Database Matching / จับคู่กับฐานข้อมูล**
   - ค้นหา Nearest Neighbor ใน Face Database
   - ใช้ Cosine Similarity
   - กำหนด Threshold สำหรับ Match

6. **Return Result / ส่งผลลัพธ์**
   - ส่ง Identity, Confidence Score
   - ส่ง Bounding Box ของใบหน้า
   - Log สำหรับ Audit Trail

---

### 7. Video Analytics Flow / Flow การวิเคราะห์วิดีโอ

```
┌─────────────────┐
│  Video Stream   │
│  Input          │
│  (RTSP/HLS)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Frame          │
│  Extraction     │
│  (Keyframe/     │
│   Every N)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Object         │
│  Detection      │
│  per Frame      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Object         │
│  Tracking       │
│  (DeepSORT/     │
│   ByteTrack)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Activity /     │
│  Event          │
│  Recognition    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Normal│  │Alert │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Trigger Alarm
   ▼
┌─────────────────┐
│  Analytics      │
│  Dashboard      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Video Stream Input / รับ Video Stream**
   - รับจาก IP Camera (RTSP), HLS Stream
   - รองรับหลายกล้องพร้อมกัน
   - Buffer Management สำหรับ Real-time

2. **Frame Extraction / สกัด Frame**
   - สกัด Keyframe หรือทุกๆ N Frame
   - ปรับ Frame Rate ตามความต้องการ
   - ลด Resolution สำหรับ Processing ที่เร็วขึ้น

3. **Object Detection / ตรวจจับวัตถุ**
   - ตรวจจับวัตถุในแต่ละ Frame
   - ระบุ Class (Person, Vehicle, Animal)
   - ส่ง Bounding Boxes ไปยัง Tracker

4. **Object Tracking / ติดตามวัตถุ**
   - ใช้ DeepSORT หรือ ByteTrack
   - กำหนด Unique ID ให้แต่ละวัตถุ
   - ติดตามเส้นทางการเคลื่อนที่

5. **Activity Recognition / จดจำกิจกรรม**
   - ตรวจจับ Abnormal Behavior (วิ่ง, ทะเลาะ)
   - นับจำนวนคน/รถ (People Counting)
   - ตรวจจับการข้าม Line (Line Crossing)

6. **Analytics Dashboard / Dashboard วิเคราะห์**
   - แสดง Real-time Video พร้อม Overlay
   - แสดงสถิติ (จำนวนคน, Traffic Flow)
   - แจ้งเตือนเมื่อตรวจพบ Event

---

### 8. Edge Deployment Flow / Flow การ Deploy บน Edge

```
┌─────────────────┐
│  Model          │
│  Optimization   │
│  (Quantization/ │
│   Pruning)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Model          │
│  Conversion     │
│  (TensorRT/     │
│   ONNX/TFLite)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Edge Device    │
│  Compatibility  │
│  Test           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  OTA Deploy     │
│  to Edge        │
│  (Jetson/RPi/   │
│   Coral)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Local          │
│  Inference      │
│  (Real-time)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Result Sync    │
│  to Cloud       │
│  (When Online)  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Model Optimization / Optimize โมเดล**
   - Quantization (FP32 → INT8) ลดขนาดและเพิ่มความเร็ว
   - Pruning ตัด Weight ที่ไม่สำคัญ
   - Knowledge Distillation สร้าง Model เล็กจาก Model ใหญ่

2. **Model Conversion / แปลง Model**
   - แปลงเป็น TensorRT สำหรับ NVIDIA
   - แปลงเป็น TFLite สำหรับ Mobile
   - แปลงเป็น ONNX สำหรับ Cross-platform

3. **Compatibility Test / ทดสอบความเข้ากัน**
   - ทดสอบบน Target Edge Device
   - ตรวจสอบ Accuracy หลัง Optimization
   - วัด Inference Speed และ Memory Usage

4. **OTA Deploy / Deploy แบบ OTA**
   - ส่ง Model ไปยัง Edge Device ผ่าน OTA (Over-the-Air)
   - ใช้ Incremental Update
   - Rollback ถ้า Deploy ล้มเหลว

5. **Local Inference / Inference บนอุปกรณ์**
   - รัน Inference แบบ Real-time บน Edge
   - ไม่ต้องพึ่งพา Internet
   - Low Latency (< 30ms)

6. **Result Sync / Sync ผลลัพธ์**
   - ส่งผลลัพธ์กลับ Cloud เมื่อ Online
   - Buffer ผลลัพธ์เมื่อ Offline
   - Sync Metrics สำหรับ Monitoring

---

## 📝 Notes / หมายเหตุ

- **GPU Requirement:** Object Detection และ Face Recognition ต้องใช้ GPU สำหรับ Real-time
- **Privacy:** Face Recognition ต้องมี Consent และเป็นไปตาม PDPA/GDPR
- **Model Update:** ควร Retrain Model เมื่อมี Domain Shift หรือ New Classes
- **Edge vs Cloud:** เลือก Edge สำหรับ Low Latency, Cloud สำหรับ Heavy Processing
- **Data Annotation:** ต้องมี Labeled Data คุณภาพสูงสำหรับ Training
- **Latency:** Real-time Video Analytics ต้อง < 33ms per Frame (30 FPS)
