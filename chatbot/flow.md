# Chatbot / Virtual Assistant System Flow / Flow ระบบ Chatbot และ Virtual Assistant

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ Chatbot / Virtual Assistant ครอบคลุมกระบวนการสร้าง Bot, Conversation Flow, Dialog Management, Knowledge Base Integration, Human Handoff, Channel Integration, Training & Improvement และ Analytics รองรับ NLU (Dialogflow/Rasa/OpenAI), LLM Integration และ Multi-language

---

## 🔄 Core Flows / Flow หลัก

### 1. Bot Creation Flow / Flow การสร้าง Bot

```
┌─────────────────┐
│  Create New Bot │
│  - Name         │
│  - Language     │
│  - Persona      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define Intents │
│  (What user     │
│   wants to do)  │
│  - Greeting     │
│  - FAQ          │
│  - Order Status │
│  - Complaint    │
│  - Book Appt.   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add Training   │
│  Data per Intent│
│  (Examples)     │
│  ┌────────────┐ │
│  │"สวัสดี"     │ │
│  │"Hello"     │ │ ► Intent:
│  │"Hi there"  │ │   Greeting
│  │"หวัดดี"     │ │
│  └────────────┘ │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define Entities│
│  (Key Data)     │
│  - @product     │
│  - @date        │
│  - @orderNumber │
│  - @location    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create         │
│  Responses      │
│  - Text         │
│  - Quick Replies│
│  - Cards        │
│  - Carousel     │
│  - Buttons      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define         │
│  Fallback       │
│  - "Sorry, I    │
│    don't        │
│    understand"  │
│  - Suggest      │
│    Options      │
│  - Transfer to  │
│    Agent        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Train NLU      │
│  Model          │
│  - Process Data │
│  - Build Model  │
│  - Evaluate     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Test Bot       │
│  - Simulator    │
│  - Test Cases   │
│  - Edge Cases   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Fix & Retrain
   ▼
┌─────────────────┐
│  Deploy Bot     │
│  Status = Live  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create New Bot / สร้าง Bot ใหม่**
   - ตั้งชื่อ Bot
   - เลือกภาษาหลัก (ไทย/อังกฤษ/หลายภาษา)
   - กำหนด Persona (เป็นทางการ/สบายๆ/น่ารัก)
   - เลือก Avatar/Icon

2. **Define Intents / กำหนด Intents**
   - Intent = สิ่งที่ผู้ใช้ต้องการทำ
   - Greeting: ทักทาย
   - FAQ: ถามคำถามทั่วไป
   - Order Status: ถามสถานะคำสั่งซื้อ
   - Complaint: ร้องเรียน
   - Book Appointment: นัดหมาย
   - กำหนด 20-50 Intents สำหรับเริ่มต้น

3. **Add Training Data / เพิ่มข้อมูลฝึกสอน**
   - เพิ่มตัวอย่างประโยคต่อ Intent อย่างน้อย 10-20 ตัวอย่าง
   - ครอบคลุมรูปแบบต่างๆ ของคำพูด
   - รวมภาษาพูดทั่วไป/ภาษาแชท
   - รวมคำผิด/คำย่อ

4. **Define Entities / กำหนด Entities**
   - Entity = ข้อมูลสำคัญในประโยค
   - @product: ชื่อสินค้า
   - @date: วันที่/เวลา
   - @orderNumber: เลขที่คำสั่งซื้อ
   - @location: สถานที่
   - System Entities: Date, Number, Email, Phone

5. **Create Responses / สร้างคำตอบ**
   - Text: ข้อความธรรมดา
   - Quick Replies: ปุ่มตอบเร็ว
   - Cards: การ์ดแสดงข้อมูล + รูป
   - Carousel: สไลด์หลายการ์ด
   - Buttons: ปุ่มเลือก Action

6. **Define Fallback / กำหนด Fallback**
   - ข้อความเมื่อไม่เข้าใจ
   - แนะนำตัวเลือกที่เกี่ยวข้อง
   - เสนอ Transfer ไป Agent
   - ตั้ง Threshold (Confidence < 0.6 = Fallback)

7. **Train NLU Model / ฝึก NLU Model**
   - ประมวลผล Training Data
   - Build Classification Model
   - Evaluate Accuracy (เป้าหมาย > 85%)
   - Cross-Validation

8. **Test Bot / ทดสอบ Bot**
   - ทดสอบผ่าน Simulator
   - ทดสอบ Test Cases ที่กำหนด
   - ทดสอบ Edge Cases
   - ถ้าไม่ผ่าน → แก้ไขและ Retrain

9. **Deploy Bot / เผยแพร่ Bot**
   - Status = Live
   - เชื่อมต่อ Channels
   - Monitor Real-time

---

### 2. Conversation Flow / Flow การสนทนา

```
┌─────────────────┐
│  User Sends     │
│  Message        │
│  "สถานะออเดอร์   │
│   A12345"       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Preprocessing  │
│  - Tokenize     │
│  - Normalize    │
│  - Spell Check  │
│  - Language     │
│    Detect       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  NLU Processing │
│  (Natural       │
│  Language       │
│  Understanding) │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────────┐  ┌───────────┐
│Intent    │  │Entity     │
│Classifi- │  │Extraction │
│cation    │  │           │
│          │  │           │
│Intent:   │  │@orderNum: │
│check_    │  │ A12345    │
│order     │  │           │
│Conf: 0.92│  │           │
└──┬───────┘  └──┬────────┘
   │             │
   └──────┬──────┘
          │
          ▼
┌─────────────────┐
│  Check          │
│  Confidence     │
│  Score          │
└────────┬────────┘
         │
    ┌────┴──────────┬─────────────┐
    │               │             │
    ▼               ▼             ▼
┌──────────┐  ┌──────────┐  ┌──────────┐
│High      │  │Medium    │  │Low       │
│(>0.8)    │  │(0.5-0.8) │  │(<0.5)    │
│Confident │  │Uncertain │  │Unknown   │
└──┬───────┘  └──┬───────┘  └──┬───────┘
   │             │              │
   │             ▼              ▼
   │   ┌────────────┐  ┌────────────┐
   │   │Confirm     │  │Fallback    │
   │   │Intent with │  │Response    │
   │   │User        │  │+ Suggest   │
   │   │"คุณต้องการ   │  │Options     │
   │   │ เช็คสถานะ   │  │            │
   │   │ ออเดอร์ A   │  │            │
   │   │ ใช่ไหม?"   │  │            │
   │   └──────┬─────┘  └────────────┘
   │          │
   └────┬─────┘
        │
        ▼
┌─────────────────┐
│  Execute Action │
│  - Call API     │
│  - Query DB     │
│  - Fetch Data   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Response       │
│  "ออเดอร์ A12345 │
│   สถานะ: กำลัง   │
│   จัดส่ง         │
│   จะถึงภายใน     │
│   2 วัน"         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Response  │
│  to User        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Log            │
│  Conversation   │
│  for Analytics  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **User Sends Message / ผู้ใช้ส่งข้อความ**
   - รับข้อความจาก Channel (Web/LINE/Messenger)
   - Text, Image, Voice, Location, Sticker

2. **Preprocessing / ประมวลผลเบื้องต้น**
   - Tokenize: แบ่งคำ (สำคัญมากสำหรับภาษาไทย)
   - Normalize: ทำให้เป็นรูปแบบมาตรฐาน
   - Spell Check: ตรวจคำผิด
   - Language Detection: ตรวจจับภาษา

3. **NLU Processing / ประมวลผล NLU**
   - Intent Classification: จำแนกว่าผู้ใช้ต้องการอะไร
   - Entity Extraction: ดึงข้อมูลสำคัญจากประโยค
   - Sentiment Analysis: วิเคราะห์อารมณ์ (Optional)

4. **Check Confidence Score / ตรวจสอบความมั่นใจ**
   - High (>0.8): มั่นใจ → ตอบเลย
   - Medium (0.5-0.8): ไม่แน่ใจ → ถามยืนยัน
   - Low (<0.5): ไม่เข้าใจ → Fallback Response

5. **Execute Action / ดำเนินการ**
   - เรียก API (เช่น ดึงสถานะ Order)
   - Query Database
   - คำนวณ/ประมวลผล

6. **Generate Response / สร้างคำตอบ**
   - Template-based: ใช้ Template ที่กำหนด
   - Dynamic: สร้างจากข้อมูลที่ดึงมา
   - LLM-based: ใช้ AI สร้างคำตอบ (GPT/Claude)

7. **Send Response / ส่งคำตอบ**
   - ส่งกลับไปยัง Channel ที่ผู้ใช้ใช้
   - รองรับ Rich Messages (Cards, Buttons)

8. **Log Conversation / บันทึกสนทนา**
   - บันทึกทั้ง Input และ Output
   - บันทึก Intent, Entities, Confidence
   - ใช้สำหรับ Analytics และ Training

---

### 3. Dialog Management Flow / Flow การจัดการบทสนทนา

```
┌─────────────────┐
│  User Starts    │
│  Conversation   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Initialize     │
│  Context        │
│  - Session ID   │
│  - User Profile │
│  - History      │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────────┐
│  MULTI-TURN CONVERSATION EXAMPLE        │
│                                         │
│  User: "จองห้องประชุม"                    │
│  Bot:  "ต้องการจองวันไหนครับ?"            │
│  ┌──────────────────────────────┐       │
│  │ Context:                     │       │
│  │  intent: book_room           │       │
│  │  slots:                      │       │
│  │   date: null     ◄ asking    │       │
│  │   time: null                 │       │
│  │   room: null                 │       │
│  │   duration: null             │       │
│  └──────────────────────────────┘       │
│                                         │
│  User: "วันศุกร์"                        │
│  Bot:  "เวลาไหนครับ?"                    │
│  ┌──────────────────────────────┐       │
│  │ Context:                     │       │
│  │  intent: book_room           │       │
│  │  slots:                      │       │
│  │   date: "2026-02-27" ✓       │       │
│  │   time: null     ◄ asking    │       │
│  │   room: null                 │       │
│  │   duration: null             │       │
│  └──────────────────────────────┘       │
│                                         │
│  User: "10 โมง ห้อง A 2 ชั่วโมง"        │
│  Bot:  "ยืนยันจอง ห้อง A..."            │
│  ┌──────────────────────────────┐       │
│  │ Context:                     │       │
│  │  intent: book_room           │       │
│  │  slots:                      │       │
│  │   date: "2026-02-27" ✓       │       │
│  │   time: "10:00" ✓            │       │
│  │   room: "A" ✓                │       │
│  │   duration: "2h" ✓           │       │
│  │  ALL SLOTS FILLED ► Confirm  │       │
│  └──────────────────────────────┘       │
└────────────────┬────────────────────────┘
         │
         ▼
┌─────────────────┐
│  Slot Filling   │
│  - Ask Missing  │
│    Slots One    │
│    by One       │
│  - Accept Multi │
│    Slots at     │
│    Once         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Confirmation   │
│  "จอง ห้อง A     │
│   วันศุกร์ 10:00 │
│   2 ชม.          │
│   ถูกต้องไหม?"   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Yes   │  │No    │
│Confirm│ │Cancel│
└──┬───┘  └──┬───┘
   │         │
   │         └──► "ต้องการแก้ไขอะไรครับ?"
   │              Branch to Edit Slot
   ▼
┌─────────────────┐
│  Execute        │
│  Booking        │
│  ► API Call     │
│  ► Confirm Msg  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Context Switch │
│  / Follow-up    │
│  "ต้องการทำอะไร  │
│   เพิ่มไหมครับ?" │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Initialize Context / เริ่มต้น Context**
   - สร้าง Session ID
   - โหลด User Profile (ถ้ามี)
   - โหลด Conversation History (ถ้ามี)
   - ตั้ง Context Variables

2. **Multi-Turn Conversation / สนทนาหลายรอบ**
   - ติดตาม Context ตลอดการสนทนา
   - จำ Intent และ Entities ที่รวบรวมมา
   - รองรับ Context Switch (เปลี่ยนหัวข้อกลางทาง)

3. **Slot Filling / เติม Slot**
   - กำหนด Required Slots สำหรับแต่ละ Intent
   - ถาม Slot ที่ยังว่างทีละอัน
   - รับหลาย Slots ในประโยคเดียวได้
   - Validate ค่าที่ได้รับ

4. **Confirmation / ยืนยัน**
   - สรุปข้อมูลทั้งหมดให้ผู้ใช้ยืนยัน
   - ถ้ายืนยัน → ดำเนินการ
   - ถ้าไม่ → ถามว่าจะแก้ไขอะไร

5. **Execute Action / ดำเนินการ**
   - เรียก API ทำงานตามที่กำหนด
   - ส่งผลลัพธ์กลับ

6. **Context Switch / Follow-up**
   - ถามว่าต้องการทำอะไรเพิ่มไหม
   - รองรับเปลี่ยนหัวข้อ
   - จบสนทนาถ้าผู้ใช้ไม่ต้องการเพิ่ม

---

### 4. Knowledge Base Integration Flow / Flow การเชื่อมต่อ Knowledge Base

```
┌─────────────────┐
│  User Asks      │
│  Question       │
│  "วิธีเปลี่ยน    │
│   รหัสผ่าน?"     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  NLU: Intent =  │
│  knowledge_query│
│  Topic: password│
│  _change        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Search KB      │
│  - Keyword      │
│    Search       │
│  - Semantic     │
│    Search       │
│  - Vector DB    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Results Found? │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Yes   │  │No Results│
│Found │  └──┬───────┘
└──┬───┘     │
   │         └──► LLM Fallback
   │              or Transfer
   │              to Agent
   ▼
┌─────────────────┐
│  Extract        │
│  Relevant       │
│  Answer         │
│  (RAG:          │
│  Retrieval      │
│  Augmented      │
│  Generation)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Response       │
│  with Citation  │
│  "วิธีเปลี่ยน    │
│   รหัสผ่าน:      │
│   1. ไปที่ Settings│
│   2. คลิก..."   │
│   [อ้างอิง:     │
│   KB-001]       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Ask Feedback   │
│  "คำตอบนี้        │
│   ช่วยได้ไหม?"   │
│  [👍] [👎]      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Helpful│ │Not   │
│       │ │Helpful│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Offer Agent
   │              Transfer
   ▼
┌─────────────────┐
│  Log Feedback   │
│  for Training   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **User Asks Question / ผู้ใช้ถามคำถาม**
   - รับคำถามจากผู้ใช้
   - NLU จำแนก Intent = knowledge_query
   - ดึง Topic/Keywords

2. **Search Knowledge Base / ค้นหา KB**
   - Keyword Search: ค้นจากคำ
   - Semantic Search: ค้นจากความหมาย (Vector Similarity)
   - ใช้ Vector Database (Pinecone, Weaviate, pgvector)
   - Hybrid Search: ผสม Keyword + Semantic

3. **RAG (Retrieval Augmented Generation) / สร้างคำตอบจาก RAG**
   - ดึง Context ที่เกี่ยวข้องจาก KB
   - ส่ง Context + Question ให้ LLM
   - LLM สร้างคำตอบจาก Context (ไม่ Hallucinate)
   - เพิ่ม Citation/Reference

4. **Generate Response with Citation / สร้างคำตอบพร้อมอ้างอิง**
   - แสดงคำตอบเป็นขั้นตอน
   - อ้างอิง Source (KB Article ID)
   - แนบ Link ไป Article เต็ม

5. **Ask Feedback / ถาม Feedback**
   - ถามว่าคำตอบมีประโยชน์ไหม
   - 👍 Helpful / 👎 Not Helpful
   - ถ้า Not Helpful → เสนอ Transfer ไป Agent

6. **Log Feedback / บันทึก Feedback**
   - บันทึกผลตอบรับ
   - ใช้ปรับปรุง KB Content
   - ใช้ Fine-tune Search Algorithm

---

### 5. Human Handoff Flow / Flow การส่งต่อให้เจ้าหน้าที่

```
┌─────────────────┐
│  Detect Need    │
│  for Human      │
│  Handoff        │
└────────┬────────┘
         │
    ┌────┴──────────┬─────────────┐
    │               │             │
    ▼               ▼             ▼
┌──────────┐  ┌──────────┐  ┌──────────┐
│User      │  │Bot Can't │  │Sentiment │
│Requests  │  │Resolve   │  │Negative  │
│Agent     │  │(3x       │  │(Angry/   │
│"ขอคุยกับ  │  │Fallback) │  │Frustrated│
│ คน"      │  │          │  │)         │
└──┬───────┘  └──┬───────┘  └──┬───────┘
   │             │              │
   └──────┬──────┴──────────────┘
          │
          ▼
┌─────────────────┐
│  Prepare        │
│  Context for    │
│  Agent          │
│  - Conversation │
│    Summary      │
│  - User Info    │
│  - Intent       │
│  - Entities     │
│  - Sentiment    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Agent    │
│  Availability   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Online│  │Offline   │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► "ขณะนี้เจ้าหน้าที่
   │              ไม่อยู่ กรุณาทิ้ง
   │              ข้อความ/โทร/
   │              Email"
   ▼
┌─────────────────┐
│  Route to       │
│  Available      │
│  Agent          │
│  - Skill-Based  │
│  - Queue        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Notify User    │
│  "กำลังเชื่อมต่อ │
│   กับเจ้าหน้าที่  │
│   กรุณารอสักครู่" │
│  [Queue: 2]     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Agent Picks Up │
│  ► See Context  │
│  ► See Chat     │
│    History      │
│  ► See User     │
│    Profile      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Live Chat      │
│  Agent ↔ User   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Resolution     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Resolved│ │Return   │
│Close  │  │to Bot   │
│Chat   │  │(Resume) │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Bot Resumes
   │              Conversation
   ▼
┌─────────────────┐
│  CSAT Survey    │
│  + Feedback     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Detect Need for Handoff / ตรวจจับความจำเป็น**
   - **User Requests**: ผู้ใช้ขอคุยกับคน ("ขอคุยกับเจ้าหน้าที่", "ต้องการ Agent")
   - **Bot Can't Resolve**: Fallback ติดต่อกัน 3 ครั้ง
   - **Negative Sentiment**: ตรวจจับอารมณ์โกรธ/หงุดหงิด
   - **Complex Query**: ปัญหาซับซ้อนเกินความสามารถ Bot
   - **Business Rule**: บางหัวข้อต้องคุยกับคนเท่านั้น (เช่น Complaint)

2. **Prepare Context / เตรียม Context**
   - สรุปการสนทนาที่ผ่านมา
   - ข้อมูล User (ชื่อ, Email, Account)
   - Intent ที่ตรวจจับ
   - Entities ที่รวบรวม
   - Sentiment Score

3. **Check Agent Availability / ตรวจสอบเจ้าหน้าที่**
   - ตรวจว่ามี Agent Online ไหม
   - ตรวจ Queue ว่ายาวแค่ไหน
   - ถ้า Offline → แจ้งให้ทิ้งข้อความ/โทร/Email

4. **Route to Agent / ส่งต่อให้ Agent**
   - Skill-Based Routing: ส่งตามความเชี่ยวชาญ
   - Queue: เข้าคิวรอ
   - Priority: Priority ตาม VIP/Sentiment

5. **Agent Picks Up / Agent รับ**
   - เห็น Context/Summary ทันที
   - เห็น Chat History ทั้งหมด
   - เห็น User Profile
   - ไม่ต้องถามข้อมูลซ้ำ

6. **Live Chat / แชทสด**
   - Agent สนทนากับ User โดยตรง
   - Agent ใช้ Canned Responses
   - Agent ใช้ KB Search

7. **Resolution / จบการสนทนา**
   - Resolved: ปิด Chat + CSAT Survey
   - Return to Bot: ส่งกลับ Bot ดำเนินต่อ

---

### 6. Channel Integration Flow / Flow การเชื่อมต่อช่องทาง

```
┌─────────────────────────────────────────────────┐
│  OMNICHANNEL INTEGRATION                        │
│                                                 │
│  ┌───────┐ ┌───────┐ ┌───────┐ ┌───────┐      │
│  │Web    │ │LINE   │ │FB     │ │WhatsApp│      │
│  │Widget │ │       │ │Messngr│ │       │      │
│  └───┬───┘ └───┬───┘ └───┬───┘ └───┬───┘      │
│      │         │         │         │           │
│      └─────────┴─────────┴─────────┘           │
│                    │                            │
│                    ▼                            │
│  ┌─────────────────────────────────────────┐   │
│  │  Channel Adapter Layer                   │   │
│  │  - Normalize Message Format             │   │
│  │  - Map Rich Message Types               │   │
│  │  - Handle Platform Limits               │   │
│  └─────────────────────────────────────────┘   │
│                    │                            │
│                    ▼                            │
│  ┌─────────────────────────────────────────┐   │
│  │  Unified Bot Engine                      │   │
│  │  (Single Logic, Multi-Channel)           │   │
│  └─────────────────────────────────────────┘   │
└─────────────────────────────────────────────────┘
```

```
┌─────────────────┐
│  Select Channel │
│  to Integrate   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Configure      │
│  Channel        │
│  - API Keys     │
│  - Webhook URL  │
│  - Permissions  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Map Message    │
│  Types          │
│  ┌────────────┐ │
│  │Bot Response│ │
│  │  ↓ MAP     │ │
│  │LINE: Flex  │ │
│  │FB: Template│ │
│  │Web: Custom │ │
│  │WA: Template│ │
│  └────────────┘ │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Test           │
│  Integration    │
│  - Send Test Msg│
│  - Receive Test │
│  - Rich Message │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Go Live        │
│  on Channel     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Monitor        │
│  Channel        │
│  Health         │
│  - Uptime       │
│  - Error Rate   │
│  - Response Time│
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Select Channel / เลือกช่องทาง**
   - Web Widget: ติดตั้งบนเว็บไซต์
   - LINE Official Account: เชื่อมผ่าน Messaging API
   - Facebook Messenger: เชื่อมผ่าน Graph API
   - WhatsApp Business: เชื่อมผ่าน WhatsApp Business API
   - Custom API: เชื่อมผ่าน REST API

2. **Configure Channel / ตั้งค่าช่องทาง**
   - ป้อน API Keys / Access Tokens
   - ตั้ง Webhook URL
   - กำหนด Permissions
   - ตั้ง Greeting Message

3. **Map Message Types / แปลง Message Types**
   - Bot Response → Channel-Specific Format
   - LINE: Flex Message, Rich Menu
   - Facebook: Templates, Quick Replies
   - WhatsApp: Message Templates (Pre-Approved)
   - Web: Custom HTML/CSS

4. **Test Integration / ทดสอบ**
   - ส่ง/รับข้อความทดสอบ
   - ทดสอบ Rich Messages
   - ทดสอบ Edge Cases

5. **Go Live / เปิดใช้งาน**
   - เปิด Bot บน Channel
   - Monitor Error Rate

6. **Monitor Channel Health / ติดตามสุขภาพ**
   - Uptime: % ที่ Bot ทำงานได้
   - Error Rate: % ข้อผิดพลาด
   - Response Time: เวลาตอบ

---

### 7. Training & Improvement Flow / Flow การฝึกสอนและปรับปรุง

```
┌─────────────────┐
│  Collect        │
│  Conversation   │
│  Data           │
│  (Daily)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review         │
│  Conversations  │
│  - Unresolved   │
│  - Low          │
│    Confidence   │
│  - Negative     │
│    Feedback     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Identify       │
│  Failures       │
│  - Wrong Intent │
│  - Missing      │
│    Intent       │
│  - Wrong Entity │
│  - Bad Response │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────────┐
│  FAILURE ANALYSIS DASHBOARD             │
│                                         │
│  ┌─────────────────────────────────┐   │
│  │ Unresolved: 15% ████████░░░░░  │   │
│  │ Fallback:   8%  ████░░░░░░░░░  │   │
│  │ Neg. CSAT:  5%  ██░░░░░░░░░░░  │   │
│  └─────────────────────────────────┘   │
│                                         │
│  Top Unresolved Topics:                │
│  1. Returns Policy (45 convos)         │
│  2. Pricing Query (32 convos)          │
│  3. Technical Bug (28 convos)          │
└────────────────┬────────────────────────┘
         │
         ▼
┌─────────────────┐
│  Add Training   │
│  Data           │
│  - New Examples │
│  - Fix Labels   │
│  - New Intents  │
│  - New Entities │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Retrain Model  │
│  - New Version  │
│  - A/B Test     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Evaluate       │
│  Performance    │
│  - Accuracy     │
│  - F1 Score     │
│  - Confusion    │
│    Matrix       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Better│  │Worse     │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Rollback to
   │              Previous Model
   ▼
┌─────────────────┐
│  Deploy New     │
│  Model Version  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Continuous     │
│  Monitoring     │
│  & Improvement  │
│  Cycle          │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Collect Conversation Data / รวบรวมข้อมูลสนทนา**
   - รวบรวมทุกวัน
   - แยก Resolved vs Unresolved
   - แยกตาม Confidence Score
   - แยกตาม User Feedback

2. **Review Conversations / ทบทวนสนทนา**
   - ดูสนทนาที่ Unresolved
   - ดูสนทนาที่ Low Confidence
   - ดูสนทนาที่ได้ Negative Feedback
   - หาสนทนาที่ Bot ตอบผิด

3. **Identify Failures / ระบุปัญหา**
   - Wrong Intent: จำแนก Intent ผิด
   - Missing Intent: ไม่มี Intent สำหรับคำถามนี้
   - Wrong Entity: ดึง Entity ผิด
   - Bad Response: คำตอบไม่ตรงประเด็น

4. **Add Training Data / เพิ่มข้อมูลฝึกสอน**
   - เพิ่มตัวอย่างใหม่ให้ Intent ที่มีปัญหา
   - แก้ Label ที่ผิด
   - สร้าง Intent ใหม่ (ถ้าจำเป็น)
   - เพิ่ม Entity ใหม่

5. **Retrain Model / ฝึก Model ใหม่**
   - สร้าง Model Version ใหม่
   - A/B Test: ทดสอบกับ Model เดิม
   - Shadow Mode: ทดสอบแบบไม่ส่งผลจริง

6. **Evaluate Performance / ประเมินผล**
   - Accuracy: ความถูกต้องรวม
   - F1 Score: สมดุล Precision/Recall
   - Confusion Matrix: ดู Intent ที่สับสน
   - เปรียบเทียบ Old vs New Model

7. **Deploy/Rollback / เผยแพร่/ย้อนกลับ**
   - ถ้าดีขึ้น → Deploy Model ใหม่
   - ถ้าแย่ลง → Rollback ไป Model เดิม

8. **Continuous Improvement / ปรับปรุงต่อเนื่อง**
   - วน Loop นี้ทุกสัปดาห์/เดือน
   - ติดตาม KPIs อย่างต่อเนื่อง

---

### 8. Analytics Flow / Flow การวิเคราะห์

```
┌─────────────────┐
│  Collect        │
│  Metrics        │
│  (Real-time)    │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────────┐
│  CHATBOT ANALYTICS DASHBOARD            │
│                                         │
│  ┌─────────────────────────────────┐   │
│  │ Total Conversations: 12,450    │   │
│  │ Resolution Rate:     78%       │   │
│  │ Avg Response Time:   1.2s     │   │
│  │ User Satisfaction:   4.2/5    │   │
│  └─────────────────────────────────┘   │
│                                         │
│  ┌──────────┐  ┌──────────────────┐    │
│  │Top Intents│  │Conversations    │    │
│  │          │  │Over Time        │    │
│  │FAQ    35%│  │                 │    │
│  │Order  25%│  │  ╱╲   ╱╲       │    │
│  │Greet  20%│  │╱    ╲╱   ╲╱╲   │    │
│  │Help   15%│  │              ╲  │    │
│  │Other   5%│  │  M T W T F S S │    │
│  └──────────┘  └──────────────────┘    │
│                                         │
│  ┌──────────┐  ┌──────────────────┐    │
│  │Handoff % │  │Drop-off Points  │    │
│  │          │  │                 │    │
│  │Bot: 78%  │  │Step 1: 5%      │    │
│  │Agent: 22%│  │Step 2: 12%     │    │
│  │          │  │Step 3: 3%      │    │
│  └──────────┘  └──────────────────┘    │
└────────────────┬────────────────────────┘
         │
         ▼
┌─────────────────┐
│  Key Metrics    │
│  Tracked        │
└────────┬────────┘
         │
    ┌────┴──────┬────────┬────────┐
    │           │        │        │
    ▼           ▼        ▼        ▼
┌──────┐  ┌──────┐ ┌──────┐ ┌──────┐
│Conver│  │Resol │ │User  │ │Top   │
│sation│  │ution │ │Satis │ │Intents│
│Count │  │Rate  │ │CSAT  │ │& Drop│
│      │  │      │ │      │ │off   │
└──────┘  └──────┘ └──────┘ └──────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Reports        │
│  - Daily        │
│  - Weekly       │
│  - Monthly      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Actionable     │
│  Insights       │
│  - Improve Bot  │
│  - Add Intents  │
│  - Fix Drop-off │
│  - Staff Agent  │
│    Schedule     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Collect Metrics / รวบรวม Metrics**
   - รวบรวม Real-time จากทุก Channel
   - Store ใน Analytics Database
   - Process ผ่าน Stream Processing

2. **Key Metrics / Metrics หลัก**
   - **Total Conversations**: จำนวนสนทนาทั้งหมด
   - **Resolution Rate**: % ที่ Bot แก้ปัญหาได้เอง (เป้าหมาย > 70%)
   - **Avg Response Time**: เวลาตอบเฉลี่ย
   - **User Satisfaction (CSAT)**: คะแนนความพึงพอใจ (1-5)
   - **Handoff Rate**: % ที่ส่งต่อให้ Agent
   - **Containment Rate**: % ที่ Bot Handle ได้ไม่ต้อง Handoff

3. **Top Intents / Intent ที่พบบ่อย**
   - จัดอันดับ Intent ที่ถูกถามมากที่สุด
   - ตรวจจับ Intent ใหม่ที่ยังไม่มี
   - ดู Trend ตามเวลา

4. **Drop-off Analysis / วิเคราะห์จุดที่ผู้ใช้หลุดไป**
   - หาจุดที่ผู้ใช้หยุดสนทนา
   - ดูว่าขั้นตอนไหนที่มีปัญหา
   - ปรับปรุง Flow ที่มี Drop-off สูง

5. **Generate Reports / สร้างรายงาน**
   - Daily Report: ภาพรวมรายวัน
   - Weekly Report: Trend + Comparison
   - Monthly Report: Summary + Recommendations

6. **Actionable Insights / ข้อเสนอแนะ**
   - Intent ไหนควรเพิ่ม Training Data
   - Flow ไหนควรปรับปรุง
   - เวลาไหนควรเพิ่ม Agent
   - Feature ไหนควรเพิ่ม

---

## 📝 Notes / หมายเหตุ

### NLU Engines / NLU ที่แนะนำ

- **Dialogflow (Google)**: ใช้ง่าย, รองรับภาษาไทย, Integrate กับ Google Cloud
- **Rasa**: Open Source, Customize ได้มาก, Self-hosted
- **OpenAI GPT**: สร้างคำตอบ Natural, ใช้ร่วมกับ RAG
- **Amazon Lex**: Integrate กับ AWS Services
- **Custom NLU**: ฝึก Model เอง (PyTorch/TensorFlow)

### LLM Integration / การเชื่อมต่อ LLM

- ใช้ LLM (GPT-4/Claude) สำหรับ:
  - สร้างคำตอบที่ Natural
  - สรุปการสนทนา
  - ตอบคำถามจาก Knowledge Base (RAG)
  - แปลภาษาอัตโนมัติ
- ข้อควรระวัง:
  - Hallucination: ต้องมี Guardrails
  - Cost: คำนวณ Token Usage
  - Latency: อาจช้ากว่า Rule-based
  - Privacy: ข้อมูลส่งไป External API

### Multi-language Support / รองรับหลายภาษา

- Thai Word Segmentation: ใช้ PyThaiNLP / deepcut
- Language Detection: ตรวจจับภาษาอัตโนมัติ
- Translation: แปลภาษาก่อน Process (ถ้าจำเป็น)
- Multi-lingual Model: ใช้ Model ที่รองรับหลายภาษา

### Performance Optimization / การเพิ่มประสิทธิภาพ

- ใช้ Redis Cache สำหรับ Session State
- ใช้ Message Queue สำหรับ Async Processing
- ใช้ Connection Pool สำหรับ NLU Service
- เป้าหมาย Response Time < 2 วินาที
- ใช้ CDN สำหรับ Web Widget Assets
- Auto-scaling สำหรับ Peak Hours

### Privacy & Security / ความเป็นส่วนตัวและความปลอดภัย

- เข้ารหัสข้อมูลสนทนา (Encryption at Rest & Transit)
- ไม่เก็บข้อมูลส่วนบุคคลที่ไม่จำเป็น
- Data Retention Policy: ลบข้อมูลตามกำหนด
- PDPA Compliance: ขอ Consent ก่อนเก็บข้อมูล
- PII Masking: ซ่อนข้อมูลส่วนบุคคลใน Logs
- Audit Log: บันทึกการเข้าถึงข้อมูล

### Integration Points / จุดเชื่อมต่อ

- **CRM**: Salesforce, HubSpot (ดึง/บันทึกข้อมูลลูกค้า)
- **Help Desk**: Zendesk, Freshdesk (สร้าง Ticket จาก Chat)
- **Payment**: Stripe, Omise (ชำระเงินในแชท)
- **Calendar**: Google Calendar (จองนัดหมาย)
- **E-commerce**: Shopify, WooCommerce (ตรวจสอบ Order)
- **Knowledge Base**: Confluence, Notion (ค้นหาคำตอบ)

---

**Last Updated:** February 24, 2026
