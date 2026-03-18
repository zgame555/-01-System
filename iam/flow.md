# IAM System Flow / Flow ระบบ Identity & Access Management

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ Identity & Access Management (IAM) ครอบคลุมกระบวนการสำคัญต่างๆ ตั้งแต่การสมัครสมาชิก การยืนยันตัวตน การจัดการสิทธิ์ การจัดการ Session และ API Key ไปจนถึง Single Sign-On และ Audit Log

---

## 🔄 Core Flows / Flow หลัก

### 1. User Registration Flow / Flow การสมัครสมาชิก

```
┌─────────────────┐
│  User Submits   │
│  Registration   │
│  Form           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Input Data     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Return Validation Errors
   │
   ▼
┌─────────────────┐
│  Check          │
│  Duplicate      │
│  (Email/Phone)  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│New   │  │Duplicate │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Return "Already Exists" Error
   │
   ▼
┌─────────────────┐
│  Hash Password  │
│  (bcrypt/argon2)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create User    │
│  Record         │
│  (status:       │
│   pending)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Verification   │
│  Token          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send           │
│  Verification   │
│  Email / SMS    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  User Clicks    │
│  Verify Link /  │
│  Enters OTP     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Token / OTP    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌───────┐
│Valid │  │Expired│
└──┬───┘  └──┬────┘
   │         │
   │         └──► Resend Verification
   │
   ▼
┌─────────────────┐
│  Activate       │
│  User Account   │
│  (status:       │
│   active)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Welcome   │
│  Notification   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **User Submits Registration Form / ผู้ใช้ส่งแบบฟอร์มสมัครสมาชิก**
   - รับข้อมูลจากแบบฟอร์ม (Email, Password, ชื่อ, เบอร์โทร)
   - รองรับทั้ง Web Form และ Mobile App
   - รับข้อมูล Terms & Conditions acceptance

2. **Validate Input Data / ตรวจสอบข้อมูลนำเข้า**
   - ตรวจสอบรูปแบบ Email ถูกต้อง
   - ตรวจสอบ Password Policy (ความยาวขั้นต่ำ, ตัวพิมพ์ใหญ่-เล็ก, ตัวเลข, อักขระพิเศษ)
   - ตรวจสอบเบอร์โทรศัพท์ถูกต้อง
   - Sanitize input ป้องกัน XSS / SQL Injection

3. **Check Duplicate / ตรวจสอบข้อมูลซ้ำ**
   - ตรวจสอบ Email ไม่ซ้ำกับที่มีในระบบ
   - ตรวจสอบ Phone Number ไม่ซ้ำ (ถ้าใช้เป็น unique identifier)
   - ตรวจสอบ Username ไม่ซ้ำ (ถ้ามี)

4. **Hash Password / เข้ารหัส Password**
   - ใช้ bcrypt หรือ Argon2id ในการ hash
   - กำหนด salt rounds / memory cost ที่เหมาะสม
   - ห้ามเก็บ plain-text password

5. **Create User Record / สร้างบันทึกผู้ใช้**
   - สร้าง User Record ในฐานข้อมูล
   - ตั้ง status = "pending" (ยังไม่ยืนยัน)
   - บันทึก metadata (IP, User-Agent, วันเวลาสมัคร)

6. **Generate Verification Token / สร้าง Token สำหรับยืนยัน**
   - สร้าง Token แบบ random (crypto-secure)
   - กำหนด TTL (เช่น 24 ชั่วโมงสำหรับ Email, 5 นาทีสำหรับ OTP)
   - เก็บ Token ในฐานข้อมูลพร้อมวันหมดอายุ

7. **Send Verification Email / SMS / ส่ง Email หรือ SMS ยืนยัน**
   - ส่ง Verification Link ไปยัง Email
   - ส่ง OTP 6 หลักไปยัง SMS (ถ้าใช้ Phone Verification)
   - จำกัดจำนวนการส่งซ้ำ (Rate Limiting)

8. **User Verifies / ผู้ใช้ยืนยันตัวตน**
   - ผู้ใช้คลิก Link ใน Email หรือกรอก OTP
   - ระบบตรวจสอบ Token / OTP กับฐานข้อมูล
   - ตรวจสอบว่ายังไม่หมดอายุ

9. **Activate User Account / เปิดใช้งานบัญชี**
   - เปลี่ยน status เป็น "active"
   - ลบ Verification Token ออกจากระบบ
   - กำหนด Default Role (เช่น "user")
   - ส่ง Welcome Email / Notification

---

### 2. Authentication Flow / Flow การยืนยันตัวตน (Login)

```
┌─────────────────┐
│  User Submits   │
│  Credentials    │
│  (Email + Pass) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Rate Limit     │
│  Check          │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Allow │  │Blocked   │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Return "Too Many Attempts"
   │
   ▼
┌─────────────────┐
│  Lookup User    │
│  by Email       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Found │  │Not Found │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Return "Invalid Credentials"
   │              (ไม่บอกว่า Email ไม่มี)
   ▼
┌─────────────────┐
│  Verify         │
│  Password Hash  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Match │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Increment Failed Attempts
   │              └──► Lock Account (ถ้าเกินกำหนด)
   ▼
┌─────────────────┐
│  Check Account  │
│  Status         │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Active│  │Inactive/ │
│      │  │Locked    │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Return "Account Disabled"
   │
   ▼
┌─────────────────┐
│  Check MFA      │
│  Enabled?       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Yes   │  │No    │
└──┬───┘  └──┬───┘
   │         │
   │         └──────────────┐
   ▼                        │
┌─────────────────┐         │
│  Send MFA       │         │
│  Challenge      │         │
│  (TOTP/SMS/     │         │
│   Email)        │         │
└────────┬────────┘         │
         │                  │
         ▼                  │
┌─────────────────┐         │
│  User Submits   │         │
│  MFA Code       │         │
└────────┬────────┘         │
         │                  │
         ▼                  │
┌─────────────────┐         │
│  Validate       │         │
│  MFA Code       │         │
└────────┬────────┘         │
         │                  │
    ┌────┴────┐             │
    │         │             │
    ▼         ▼             │
┌──────┐  ┌──────┐         │
│Valid │  │Invalid│         │
└──┬───┘  └──┬───┘         │
   │         │              │
   │         └──► Return    │
   │              "Invalid  │
   │               MFA"     │
   │                        │
   ◄────────────────────────┘
   │
   ▼
┌─────────────────┐
│  Generate       │
│  Access Token   │
│  (JWT)          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Refresh Token  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create         │
│  Session Record │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Reset Failed   │
│  Attempts       │
│  Counter        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Log Login      │
│  Event          │
│  (Audit Trail)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Return Tokens  │
│  to Client      │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **User Submits Credentials / ผู้ใช้ส่งข้อมูล Login**
   - รับ Email/Username และ Password
   - รับข้อมูล Device Fingerprint
   - บันทึก IP Address

2. **Rate Limit Check / ตรวจสอบ Rate Limit**
   - ตรวจสอบจำนวนครั้งที่พยายาม Login จาก IP เดียวกัน
   - ตรวจสอบจำนวนครั้งที่พยายาม Login ไปยัง Account เดียวกัน
   - Block ถ้าเกินกำหนด (เช่น 5 ครั้งใน 15 นาที)

3. **Lookup User / ค้นหาผู้ใช้**
   - ค้นหา User จาก Email/Username
   - ถ้าไม่พบ ให้ return error แบบ generic (ไม่ระบุว่า Email ไม่มีในระบบ เพื่อป้องกัน User Enumeration)

4. **Verify Password Hash / ตรวจสอบ Password**
   - เปรียบเทียบ Password ที่กรอกกับ Hash ในฐานข้อมูล
   - ใช้ constant-time comparison ป้องกัน Timing Attack
   - ถ้าไม่ตรง ให้เพิ่ม Failed Attempts Counter

5. **Check Account Status / ตรวจสอบสถานะบัญชี**
   - ตรวจสอบว่าบัญชี active หรือไม่
   - ตรวจสอบว่าบัญชีถูก lock หรือไม่
   - ตรวจสอบว่าบัญชีถูก suspend หรือไม่

6. **MFA Challenge / ท้าทาย MFA** (ถ้าเปิดใช้งาน)
   - ส่ง TOTP Challenge (Google Authenticator / Authy)
   - ส่ง OTP ผ่าน SMS หรือ Email
   - รองรับ Hardware Key (FIDO2/WebAuthn)

7. **Validate MFA Code / ตรวจสอบรหัส MFA**
   - ตรวจสอบ TOTP Code (รวม time window ± 30 วินาที)
   - ตรวจสอบ OTP Code
   - ตรวจสอบ Backup Code (ใช้ได้ครั้งเดียว)

8. **Generate Access Token / สร้าง Access Token**
   - สร้าง JWT พร้อม claims (userId, roles, permissions)
   - กำหนด expiration สั้น (เช่น 15 นาที)
   - Sign ด้วย RS256 หรือ ES256

9. **Generate Refresh Token / สร้าง Refresh Token**
   - สร้าง opaque token (random string)
   - กำหนด expiration ยาว (เช่น 30 วัน)
   - เก็บ Hash ของ Refresh Token ในฐานข้อมูล

10. **Create Session Record / สร้าง Session Record**
    - บันทึก Session (Device, IP, Location, User-Agent)
    - ผูก Session กับ Refresh Token
    - บันทึกเวลา Login

11. **Log Login Event / บันทึก Event การ Login**
    - บันทึกลง Audit Log (Login สำเร็จ/ล้มเหลว)
    - ตรวจจับ Anomaly (Login จาก Location ใหม่, Device ใหม่)
    - ส่ง Alert ถ้าพบ Suspicious Activity

---

### 3. OAuth2 / Social Login Flow / Flow การ Login ผ่าน Social Provider

```
┌─────────────────┐
│  User Clicks    │
│  "Login with    │
│   Google/FB/    │
│   Apple"        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  State Token    │
│  (CSRF protect) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Redirect to    │
│  Provider       │
│  Authorization  │
│  Endpoint       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  User Logs in   │
│  at Provider    │
│  & Grants       │
│  Consent        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Grant │  │Deny  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Return "Login Cancelled"
   │
   ▼
┌─────────────────┐
│  Provider       │
│  Redirects with │
│  Auth Code      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  State Token    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Return "CSRF Error"
   │
   ▼
┌─────────────────┐
│  Exchange       │
│  Auth Code for  │
│  Tokens         │
│  (Server-side)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Fetch User     │
│  Profile from   │
│  Provider       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check User     │
│  Exists?        │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Exists│  │New User  │
└──┬───┘  └──┬───────┘
   │         │
   │         ▼
   │    ┌─────────────────┐
   │    │  Create User    │
   │    │  Account        │
   │    │  (auto-verify)  │
   │    └────────┬────────┘
   │             │
   │    ┌────────┘
   │    │
   ▼    ▼
┌─────────────────┐
│  Link Social    │
│  Account to     │
│  User Profile   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Access Token   │
│  & Refresh Token│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Session │
│  & Log Event    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Redirect to    │
│  Application    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **User Initiates Social Login / ผู้ใช้เริ่มต้น Social Login**
   - ผู้ใช้คลิกปุ่ม "Login with Google" / "Login with Facebook" / "Sign in with Apple"
   - รองรับ OAuth2 Authorization Code Flow with PKCE

2. **Generate State Token / สร้าง State Token**
   - สร้าง random state parameter สำหรับป้องกัน CSRF
   - สร้าง PKCE code_verifier และ code_challenge
   - เก็บ state ไว้ใน session/cookie

3. **Redirect to Provider / เปลี่ยนเส้นทางไปยัง Provider**
   - สร้าง Authorization URL พร้อม parameters (client_id, redirect_uri, scope, state, code_challenge)
   - Google: scope = openid, email, profile
   - Facebook: scope = email, public_profile
   - Apple: scope = name, email

4. **User Authenticates at Provider / ผู้ใช้ยืนยันตัวตนที่ Provider**
   - ผู้ใช้ Login ด้วยบัญชี Social ของตน
   - ผู้ใช้อนุญาต (consent) ให้แอปเข้าถึงข้อมูล
   - Provider redirect กลับมาพร้อม Authorization Code

5. **Validate State Token / ตรวจสอบ State Token**
   - เปรียบเทียบ state ที่ได้รับกับที่เก็บไว้
   - ถ้าไม่ตรง ปฏิเสธ request (ป้องกัน CSRF Attack)

6. **Exchange Authorization Code / แลกเปลี่ยน Authorization Code**
   - ส่ง Auth Code + code_verifier ไปยัง Provider's Token Endpoint
   - ทำ Server-to-Server (Back-channel) ไม่ผ่าน Client
   - ได้รับ Access Token, ID Token (OIDC), Refresh Token

7. **Fetch User Profile / ดึงข้อมูลผู้ใช้จาก Provider**
   - เรียก Provider's UserInfo Endpoint ด้วย Access Token
   - ดึงข้อมูล Email, Name, Avatar URL
   - Verify ID Token signature (สำหรับ OIDC)

8. **Check User Exists / ตรวจสอบว่าผู้ใช้มีอยู่ในระบบหรือไม่**
   - ค้นหาจาก Provider ID (เช่น google_id)
   - ค้นหาจาก Email (สำหรับ Account Linking)
   - ถ้ามีอยู่แล้ว → Link Social Account
   - ถ้าไม่มี → สร้างบัญชีใหม่ (auto-verified)

9. **Generate Tokens & Create Session / สร้าง Token และ Session**
   - สร้าง Access Token + Refresh Token ของระบบเรา
   - สร้าง Session Record
   - บันทึก Audit Log
   - Redirect กลับไปที่ Application

---

### 4. Password Reset Flow / Flow การรีเซ็ตรหัสผ่าน

```
┌─────────────────┐
│  User Clicks    │
│  "Forgot        │
│   Password"     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  User Enters    │
│  Email Address  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Rate Limit     │
│  Check          │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Allow │  │Blocked   │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Return "Try Again Later"
   │
   ▼
┌─────────────────┐
│  Lookup User    │
│  by Email       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Always Return  │
│  "Email Sent"   │
│  (ป้องกัน User │
│   Enumeration)  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Found │  │Not Found │
└──┬───┘  └──────────┘
   │         (ไม่ส่ง Email
   │          แต่ return เหมือนกัน)
   ▼
┌─────────────────┐
│  Invalidate     │
│  Previous       │
│  Reset Tokens   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Reset Token    │
│  (TTL: 1 hour)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Reset     │
│  Link via Email │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  User Clicks    │
│  Reset Link     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Reset Token    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌───────┐
│Valid │  │Expired│
│      │  │/Used  │
└──┬───┘  └──┬────┘
   │         │
   │         └──► Return "Link Expired"
   │
   ▼
┌─────────────────┐
│  User Enters    │
│  New Password   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Password       │
│  Policy         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Not      │
│  Same as Old    │
│  Password       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Hash & Save    │
│  New Password   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Invalidate     │
│  All Existing   │
│  Sessions       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Send Password  │
│  Changed        │
│  Notification   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Log Audit      │
│  Event          │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **User Requests Password Reset / ผู้ใช้ร้องขอรีเซ็ตรหัสผ่าน**
   - ผู้ใช้คลิก "Forgot Password" ในหน้า Login
   - กรอก Email ที่ลงทะเบียนไว้

2. **Rate Limit Check / ตรวจสอบ Rate Limit**
   - จำกัดจำนวนครั้งในการร้องขอ Reset (เช่น 3 ครั้งต่อชั่วโมง)
   - จำกัดตาม IP และ Email
   - ป้องกัน Email Bombing

3. **Lookup User & Return Generic Response / ค้นหาผู้ใช้และตอบกลับแบบ Generic**
   - ค้นหาผู้ใช้จาก Email
   - **สำคัญ:** Return "Email Sent" เสมอ ไม่ว่าจะพบ Email หรือไม่ (ป้องกัน User Enumeration)
   - ถ้าไม่พบ Email → ไม่ส่งอะไร แต่ Response เหมือนกัน

4. **Invalidate Previous Tokens / ยกเลิก Token เก่า**
   - ยกเลิก Reset Token ที่เคยสร้างก่อนหน้า
   - ป้องกันการใช้ Token เก่าที่ยังไม่หมดอายุ

5. **Generate Reset Token / สร้าง Reset Token**
   - สร้าง crypto-secure random token
   - กำหนด TTL = 1 ชั่วโมง
   - เก็บ Hash ของ Token ในฐานข้อมูล (ไม่เก็บ plain-text)

6. **Send Reset Link / ส่ง Link รีเซ็ต**
   - ส่ง Email พร้อม Reset Link (https://app.com/reset?token=xxx)
   - ระบุว่า Link หมดอายุเมื่อไร
   - ระบุว่าถ้าไม่ได้ร้องขอ ให้ไม่ต้องสนใจ

7. **Validate Reset Token / ตรวจสอบ Reset Token**
   - ตรวจสอบว่า Token ถูกต้อง
   - ตรวจสอบว่ายังไม่หมดอายุ
   - ตรวจสอบว่ายังไม่ถูกใช้งาน

8. **Validate New Password / ตรวจสอบ Password ใหม่**
   - ตรวจสอบ Password Policy
   - ตรวจสอบว่าไม่ซ้ำกับ Password เก่า (เก็บ Password History)
   - ตรวจสอบกับ breached password database (ถ้ามี)

9. **Hash & Save New Password / Hash และบันทึก Password ใหม่**
   - Hash Password ด้วย bcrypt/Argon2id
   - อัปเดตในฐานข้อมูล
   - ทำเครื่องหมาย Reset Token ว่าถูกใช้แล้ว

10. **Invalidate All Sessions / ยกเลิก Session ทั้งหมด**
    - Revoke ทุก Refresh Token ของผู้ใช้
    - ลบทุก Session Record
    - บังคับ Logout จากทุก Device

11. **Send Notification & Log / ส่งแจ้งเตือนและบันทึก**
    - ส่ง Email แจ้งว่า Password ถูกเปลี่ยน
    - บันทึก Audit Log (Password Changed)
    - ส่ง Alert ถ้าเป็น Suspicious Activity

---

### 5. Role-Based Access Control (RBAC) Flow / Flow การควบคุมสิทธิ์ตามบทบาท

```
┌─────────────────┐
│  Admin Creates  │
│  New Role       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define Role    │
│  Name &         │
│  Description    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign         │
│  Permissions    │
│  to Role        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Save Role      │
│  Configuration  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Assign Role    │
│  to User(s)     │
└─────────────────┘


===== Authorization Check =====

┌─────────────────┐
│  User Makes     │
│  API Request    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Extract Token  │
│  from Header    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify Token   │
│  Signature      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Valid │  │Invalid│
└──┬───┘  └──┬───┘
   │         │
   │         └──► Return 401 Unauthorized
   │
   ▼
┌─────────────────┐
│  Extract User   │
│  Roles from     │
│  Token / DB     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Load           │
│  Permissions    │
│  for Role(s)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Required │
│  Permission     │
│  for Resource   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Has   │  │Denied│
│Perm  │  │      │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Return 403 Forbidden
   │
   ▼
┌─────────────────┐
│  Check Resource │
│  Ownership      │
│  (Optional)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Allow Access   │
│  to Resource    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Log Access     │
│  Event          │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

**ส่วนที่ 1: Role Management / การจัดการ Role**

1. **Create Role / สร้าง Role ใหม่**
   - Admin กำหนดชื่อ Role (เช่น "admin", "editor", "viewer")
   - กำหนดคำอธิบาย Role
   - กำหนด Role Hierarchy (ถ้ามี เช่น admin > editor > viewer)

2. **Define Permissions / กำหนด Permissions**
   - กำหนด Permission แบบ Resource:Action (เช่น "users:read", "posts:write", "reports:delete")
   - รองรับ Wildcard (เช่น "users:*" = ทุก action บน users)
   - รองรับ Scope (เช่น "users:read:own" = อ่านเฉพาะของตัวเอง)

3. **Assign Permissions to Role / ผูก Permissions กับ Role**
   - เลือก Permissions ที่ต้องการให้ Role นี้มี
   - บันทึกลง Role-Permission Mapping Table
   - Invalidate Permission Cache

4. **Assign Role to User / ผูก Role กับ User**
   - เลือก User ที่ต้องการ
   - Assign หนึ่งหรือหลาย Role
   - บันทึกลง User-Role Mapping Table
   - Invalidate User Permission Cache

**ส่วนที่ 2: Authorization Check / การตรวจสอบสิทธิ์**

5. **Extract & Verify Token / ดึงและตรวจสอบ Token**
   - ดึง JWT จาก Authorization Header (Bearer token)
   - ตรวจสอบ Signature ของ Token
   - ตรวจสอบ Expiration

6. **Load User Roles & Permissions / โหลด Role และ Permissions**
   - ดึง Roles จาก Token Claims หรือ Database
   - โหลด Permissions สำหรับแต่ละ Role
   - ใช้ Cache (Redis) เพื่อลดการ Query ฐานข้อมูล

7. **Check Required Permission / ตรวจสอบ Permission ที่ต้องการ**
   - กำหนด Required Permission สำหรับแต่ละ Endpoint (ใช้ Middleware/Decorator)
   - เปรียบเทียบ User Permissions กับ Required Permission
   - รองรับ Permission Inheritance จาก Role Hierarchy

8. **Check Resource Ownership / ตรวจสอบความเป็นเจ้าของ** (Optional)
   - สำหรับ Permission แบบ ":own" ตรวจสอบว่า Resource เป็นของ User หรือไม่
   - เช่น "posts:edit:own" → ตรวจสอบว่า post.authorId === userId

9. **Allow Access & Log / อนุญาตเข้าถึงและบันทึก**
   - อนุญาตให้เข้าถึง Resource
   - บันทึก Access Event ลง Audit Log
   - บันทึก Denied Access ด้วย (สำหรับ Security Monitoring)

---

### 6. Session Management Flow / Flow การจัดการ Session

```
┌─────────────────┐
│  User Logs In   │
│  Successfully   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Session │
│  Record         │
│  (Device, IP,   │
│   User-Agent)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Issue Access   │
│  Token          │
│  (short-lived)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Issue Refresh  │
│  Token          │
│  (long-lived)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Store Refresh  │
│  Token Hash     │
│  in DB          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Return Tokens  │
│  to Client      │
└─────────────────┘


===== Token Refresh =====

┌─────────────────┐
│  Access Token   │
│  Expired        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Client Sends   │
│  Refresh Token  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  Refresh Token  │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Valid │  │Invalid/  │
│      │  │Expired   │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Return 401
   │              (Force Re-login)
   ▼
┌─────────────────┐
│  Check Session  │
│  Still Active   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Active│  │Revoked   │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Return 401
   │              (Session Revoked)
   ▼
┌─────────────────┐
│  Rotate         │
│  Refresh Token  │
│  (Issue New,    │
│   Revoke Old)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Issue New      │
│  Access Token   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Update Session │
│  Last Activity  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Return New     │
│  Tokens         │
└─────────────────┘


===== Logout =====

┌─────────────────┐
│  User Clicks    │
│  Logout         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Revoke         │
│  Refresh Token  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Mark Session   │
│  as Ended       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add Access     │
│  Token to       │
│  Blacklist      │
│  (Optional)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Clear Client   │
│  Tokens         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Log Logout     │
│  Event          │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

**ส่วนที่ 1: Session Creation / การสร้าง Session**

1. **Create Session Record / สร้าง Session Record**
   - บันทึก Session ID, User ID, Device Info, IP Address, User-Agent
   - กำหนด Session Expiration (เช่น 30 วัน)
   - บันทึก Login Timestamp

2. **Issue Access Token / ออก Access Token**
   - สร้าง JWT พร้อม Claims (userId, roles, sessionId)
   - กำหนดอายุสั้น (15 นาที)
   - Sign ด้วย Private Key

3. **Issue Refresh Token / ออก Refresh Token**
   - สร้าง opaque random string
   - กำหนดอายุยาว (30 วัน)
   - เก็บ Hash ในฐานข้อมูลพร้อมผูกกับ Session

**ส่วนที่ 2: Token Refresh / การ Refresh Token**

4. **Client Sends Refresh Token / Client ส่ง Refresh Token**
   - เมื่อ Access Token หมดอายุ Client ส่ง Refresh Token
   - ส่งผ่าน HTTP-only Cookie หรือ Request Body

5. **Validate Refresh Token / ตรวจสอบ Refresh Token**
   - ตรวจสอบว่า Token มีอยู่ในฐานข้อมูล
   - ตรวจสอบว่ายังไม่หมดอายุ
   - ตรวจสอบว่ายังไม่ถูก Revoke

6. **Check Session Status / ตรวจสอบสถานะ Session**
   - ตรวจสอบว่า Session ยังไม่ถูก Revoke
   - ตรวจสอบ Idle Timeout (เช่น ไม่มี Activity 7 วัน)
   - ตรวจสอบ Absolute Timeout (ถ้ามี)

7. **Rotate Refresh Token / หมุนเวียน Refresh Token**
   - สร้าง Refresh Token ใหม่
   - Revoke Token เก่า
   - **Reuse Detection:** ถ้า Token เก่าที่ถูก Revoke ถูกใช้อีก → Revoke ทุก Token ของ Session (Possible Token Theft)

8. **Issue New Access Token / ออก Access Token ใหม่**
   - สร้าง JWT ใหม่พร้อม Claims ล่าสุด
   - อัปเดต Last Activity Timestamp ของ Session

**ส่วนที่ 3: Logout / การ Logout**

9. **Revoke Refresh Token / ยกเลิก Refresh Token**
   - ทำเครื่องหมาย Refresh Token ว่าถูก Revoke
   - ลบ Token จากฐานข้อมูล

10. **End Session / สิ้นสุด Session**
    - ทำเครื่องหมาย Session ว่า ended
    - บันทึก Logout Timestamp

11. **Blacklist Access Token / ขึ้นบัญชีดำ Access Token** (Optional)
    - เก็บ JWT ID (jti) ไว้ใน Redis Blacklist
    - กำหนด TTL = เวลาที่เหลือของ Token
    - ใช้สำหรับ Immediate Revocation

12. **Clear Client Tokens & Log / ลบ Token ฝั่ง Client และบันทึก**
    - ลบ Tokens จาก Cookie / Local Storage
    - บันทึก Logout Event ลง Audit Log

---

### 7. API Key Management Flow / Flow การจัดการ API Key

```
┌─────────────────┐
│  User Requests  │
│  New API Key    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Verify User    │
│  Identity       │
│  (Re-auth)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Define Key     │
│  Properties     │
│  - Name/Label   │
│  - Scopes       │
│  - Expiration   │
│  - IP Whitelist │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  API Key        │
│  (Prefix +      │
│   Random)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Store Key Hash │
│  in Database    │
│  (ไม่เก็บ      │
│   plain-text)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Display Key    │
│  to User ONCE   │
│  (แสดงครั้ง     │
│   เดียว)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Log Key        │
│  Creation       │
└─────────────────┘


===== API Key Authentication =====

┌─────────────────┐
│  Client Sends   │
│  API Request    │
│  with Key       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Extract Key    │
│  from Header    │
│  (X-API-Key)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Lookup Key     │
│  by Prefix      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Found │  │Not Found │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Return 401
   │
   ▼
┌─────────────────┐
│  Verify Key     │
│  Hash           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Key      │
│  Status &       │
│  Expiration     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Active│  │Expired/  │
│      │  │Revoked   │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Return 401
   │
   ▼
┌─────────────────┐
│  Check IP       │
│  Whitelist      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Allow │  │Blocked   │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Return 403
   │
   ▼
┌─────────────────┐
│  Rate Limit     │
│  Check          │
│  (Per-Key)      │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Allow │  │Exceeded  │
└──┬───┘  └──┬───────┘
   │         │
   │         └──► Return 429
   │
   ▼
┌─────────────────┐
│  Check Key      │
│  Scopes vs      │
│  Required       │
│  Permission     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Has   │  │Denied│
│Scope │  │      │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Return 403
   │
   ▼
┌─────────────────┐
│  Allow Request  │
│  & Log Usage    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

**ส่วนที่ 1: API Key Generation / การสร้าง API Key**

1. **User Requests API Key / ผู้ใช้ร้องขอ API Key ใหม่**
   - ผู้ใช้ไปที่หน้า API Key Management
   - ต้อง Re-authenticate (กรอก Password / MFA)

2. **Define Key Properties / กำหนดคุณสมบัติ Key**
   - ตั้งชื่อ/Label สำหรับ Key (เช่น "Production Server", "CI/CD Pipeline")
   - เลือก Scopes/Permissions ที่ Key สามารถเข้าถึงได้
   - กำหนด Expiration Date (ถ้ามี)
   - กำหนด IP Whitelist (ถ้าต้องการ)

3. **Generate API Key / สร้าง API Key**
   - สร้าง Key ในรูปแบบ: `prefix_randomstring` (เช่น `sk_live_abc123def456...`)
   - Prefix ใช้สำหรับระบุประเภท (sk_live_, sk_test_, pk_live_)
   - ส่วน random ใช้ crypto-secure random bytes

4. **Store Key Hash / เก็บ Hash ของ Key**
   - Hash API Key ด้วย SHA-256 หรือ bcrypt
   - เก็บ Hash + Prefix ในฐานข้อมูล
   - **ห้ามเก็บ plain-text API Key**

5. **Display Key Once / แสดง Key ครั้งเดียว**
   - แสดง API Key ให้ผู้ใช้เห็นเพียงครั้งเดียว
   - แจ้งเตือนว่าไม่สามารถดูได้อีก
   - แนะนำให้ Copy และเก็บไว้ที่ปลอดภัย

**ส่วนที่ 2: API Key Authentication / การยืนยันตัวตนด้วย API Key**

6. **Extract Key / ดึง Key จาก Request**
   - ดึง API Key จาก Header: `X-API-Key: sk_live_abc123...`
   - หรือจาก Query Parameter (ไม่แนะนำ เพราะอาจติด Log)

7. **Lookup & Verify Key / ค้นหาและตรวจสอบ Key**
   - ค้นหา Key จาก Prefix ในฐานข้อมูล
   - Verify Hash ของ Key ที่ส่งมากับ Hash ที่เก็บไว้
   - ตรวจสอบ Status (active/revoked) และ Expiration

8. **Check IP Whitelist / ตรวจสอบ IP Whitelist**
   - ตรวจสอบว่า IP ของ Client อยู่ใน Whitelist หรือไม่
   - ถ้ากำหนด Whitelist ไว้ ให้ Block IP ที่ไม่อยู่ในรายการ

9. **Rate Limit Check / ตรวจสอบ Rate Limit**
   - ตรวจสอบ Rate Limit ต่อ API Key (เช่น 1000 req/min)
   - ใช้ Sliding Window Algorithm
   - Return 429 พร้อม Retry-After Header ถ้าเกินกำหนด

10. **Check Scopes / ตรวจสอบ Scopes**
    - ตรวจสอบว่า Key มี Scope ที่ต้องการสำหรับ Endpoint นี้หรือไม่
    - เช่น Endpoint ต้องการ "read:users" → ตรวจสอบว่า Key มี Scope นี้

11. **Revoke API Key / ยกเลิก API Key**
    - ผู้ใช้สามารถ Revoke Key ได้ทุกเมื่อ
    - ทำเครื่องหมาย Key ว่า revoked ในฐานข้อมูล
    - Key ที่ถูก Revoke จะใช้งานไม่ได้ทันที

---

### 8. Single Sign-On (SSO) Flow / Flow การ Login ครั้งเดียว

```
===== SAML SSO Flow =====

┌─────────────────┐
│  User Accesses  │
│  Service        │
│  Provider (SP)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  SP Checks      │
│  Authentication │
│  Status         │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌────────────┐
│Auth'd│  │Not Auth'd  │
└──┬───┘  └──┬─────────┘
   │         │
   │         ▼
   │    ┌─────────────────┐
   │    │  Generate       │
   │    │  SAML AuthN     │
   │    │  Request        │
   │    └────────┬────────┘
   │             │
   │             ▼
   │    ┌─────────────────┐
   │    │  Redirect to    │
   │    │  Identity       │
   │    │  Provider (IdP) │
   │    └────────┬────────┘
   │             │
   │             ▼
   │    ┌─────────────────┐
   │    │  IdP Checks     │
   │    │  User Session   │
   │    └────────┬────────┘
   │             │
   │        ┌────┴────┐
   │        │         │
   │        ▼         ▼
   │    ┌──────┐  ┌──────────┐
   │    │Has   │  │No Session│
   │    │Session│  │          │
   │    └──┬───┘  └──┬───────┘
   │       │         │
   │       │         ▼
   │       │    ┌─────────────────┐
   │       │    │  IdP Login      │
   │       │    │  Page           │
   │       │    │  (User Auths)   │
   │       │    └────────┬────────┘
   │       │             │
   │       ◄─────────────┘
   │       │
   │       ▼
   │    ┌─────────────────┐
   │    │  IdP Generates  │
   │    │  SAML Assertion │
   │    │  (Signed)       │
   │    └────────┬────────┘
   │             │
   │             ▼
   │    ┌─────────────────┐
   │    │  POST Assertion │
   │    │  to SP's ACS    │
   │    │  URL            │
   │    └────────┬────────┘
   │             │
   │             ▼
   │    ┌─────────────────┐
   │    │  SP Validates   │
   │    │  Assertion      │
   │    │  Signature      │
   │    └────────┬────────┘
   │             │
   │        ┌────┴────┐
   │        │         │
   │        ▼         ▼
   │    ┌──────┐  ┌──────┐
   │    │Valid │  │Invalid│
   │    └──┬───┘  └──┬───┘
   │       │         │
   │       │         └──► Return Error
   │       │
   │       ▼
   │    ┌─────────────────┐
   │    │  Extract User   │
   │    │  Attributes     │
   │    └────────┬────────┘
   │             │
   │             ▼
   │    ┌─────────────────┐
   │    │  Create/Update  │
   │    │  Local User     │
   │    │  (JIT Provision)│
   │    └────────┬────────┘
   │             │
   ◄─────────────┘
   │
   ▼
┌─────────────────┐
│  Create Local   │
│  Session        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Grant Access   │
│  to Application │
└─────────────────┘


===== OIDC SSO Flow =====

┌─────────────────┐
│  User Accesses  │
│  Application    │
│  (Relying Party)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Redirect to    │
│  OIDC Provider  │
│  /authorize     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  User Auths     │
│  at Provider    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Provider       │
│  Returns Auth   │
│  Code           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Exchange Code  │
│  for Tokens     │
│  (ID Token +    │
│   Access Token) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  ID Token       │
│  (Signature,    │
│   Claims)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Local   │
│  Session &      │
│  Grant Access   │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

**ส่วนที่ 1: SAML SSO Flow**

1. **User Accesses Service Provider / ผู้ใช้เข้าถึง Service Provider**
   - ผู้ใช้เข้าเว็บแอปพลิเคชัน (Service Provider - SP)
   - SP ตรวจสอบว่า User มี Session อยู่หรือไม่

2. **Generate SAML AuthN Request / สร้าง SAML Authentication Request**
   - SP สร้าง AuthN Request (XML format)
   - ใส่ Issuer, AssertionConsumerServiceURL, NameID Policy
   - Encode เป็น Base64 และ Sign (ถ้า SP Signing เปิดอยู่)

3. **Redirect to Identity Provider / เปลี่ยนเส้นทางไปยัง IdP**
   - Redirect ผู้ใช้ไปยัง IdP's SSO URL
   - ส่ง SAMLRequest ผ่าน HTTP Redirect Binding หรือ POST Binding

4. **IdP Authenticates User / IdP ยืนยันตัวตนผู้ใช้**
   - IdP ตรวจสอบว่า User มี Session อยู่หรือไม่
   - ถ้าไม่มี → แสดงหน้า Login ของ IdP
   - ถ้ามี → ข้ามขั้นตอน Login (SSO Experience)

5. **IdP Generates SAML Assertion / IdP สร้าง SAML Assertion**
   - สร้าง SAML Response พร้อม Assertion
   - ใส่ User Attributes (Name, Email, Roles)
   - Sign Assertion ด้วย IdP's Private Key
   - กำหนด Conditions (NotBefore, NotOnOrAfter, AudienceRestriction)

6. **POST Assertion to SP / ส่ง Assertion ไปยัง SP**
   - POST SAMLResponse ไปยัง SP's Assertion Consumer Service (ACS) URL
   - ผ่าน Auto-submitting HTML Form

7. **SP Validates Assertion / SP ตรวจสอบ Assertion**
   - ตรวจสอบ Signature ด้วย IdP's Certificate
   - ตรวจสอบ Conditions (เวลา, Audience)
   - ตรวจสอบ InResponseTo (ป้องกัน Replay Attack)

8. **JIT Provisioning / การสร้างบัญชีอัตโนมัติ**
   - ดึง User Attributes จาก Assertion
   - ถ้า User ไม่มีในระบบ → สร้างบัญชีอัตโนมัติ (Just-In-Time Provisioning)
   - ถ้ามีอยู่แล้ว → อัปเดตข้อมูล (Attributes, Roles)

**ส่วนที่ 2: OIDC SSO Flow**

9. **Redirect to OIDC Provider / เปลี่ยนเส้นทางไปยัง OIDC Provider**
   - Application (Relying Party) redirect ไปยัง Provider's /authorize endpoint
   - ส่ง parameters: client_id, redirect_uri, response_type=code, scope=openid email profile, state, nonce

10. **User Authenticates / ผู้ใช้ยืนยันตัวตน**
    - ผู้ใช้ Login ที่ OIDC Provider
    - Provider ส่ง Authorization Code กลับมาที่ redirect_uri

11. **Exchange Code for Tokens / แลก Code เป็น Tokens**
    - Application ส่ง Auth Code + client_secret ไปยัง Provider's /token endpoint
    - ได้รับ ID Token (JWT), Access Token, Refresh Token

12. **Validate ID Token / ตรวจสอบ ID Token**
    - ตรวจสอบ Signature ด้วย Provider's JWKS
    - ตรวจสอบ Claims: iss, aud, exp, nonce
    - ดึง User Info จาก ID Token Claims

13. **Create Local Session / สร้าง Session ในระบบ**
    - สร้างหรืออัปเดต User Record
    - สร้าง Local Session
    - Grant Access ให้ Application

---

### 9. Audit Log Flow / Flow การบันทึก Audit Log

```
┌─────────────────┐
│  Action Occurs  │
│  in System      │
│  (Login, CRUD,  │
│   Permission    │
│   Change, etc.) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Capture Event  │
│  Context        │
│  - Who (userId) │
│  - What (action)│
│  - When (time)  │
│  - Where (IP)   │
│  - Result       │
│    (success/    │
│     fail)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Classify       │
│  Event          │
│  Severity       │
│  (Info/Warning  │
│  /Critical)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Enqueue Event  │
│  to Message     │
│  Queue          │
│  (Async)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Audit Log      │
│  Consumer       │
│  Processes      │
│  Event          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Write to       │
│  Immutable      │
│  Audit Store    │
│  (Append-only)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Index in       │
│  Search Engine  │
│  (Elasticsearch)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check Alert    │
│  Rules          │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────────┐
│Normal│  │Suspicious│
└──┬───┘  └──┬───────┘
   │         │
   │         ▼
   │    ┌─────────────────┐
   │    │  Trigger Alert  │
   │    │  - Email Admin  │
   │    │  - Slack/Teams  │
   │    │  - PagerDuty    │
   │    └────────┬────────┘
   │             │
   │             ▼
   │    ┌─────────────────┐
   │    │  Auto-Response  │
   │    │  (Lock Account, │
   │    │   Block IP,     │
   │    │   Revoke Token) │
   │    └────────┬────────┘
   │             │
   ◄─────────────┘
   │
   ▼
┌─────────────────┐
│  Retain Log     │
│  per Retention  │
│  Policy         │
└─────────────────┘


===== Audit Query Flow =====

┌─────────────────┐
│  Admin Opens    │
│  Audit Log      │
│  Dashboard      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Apply Filters  │
│  - Date Range   │
│  - User         │
│  - Action Type  │
│  - Severity     │
│  - Resource     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Query Search   │
│  Engine         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Display        │
│  Results with   │
│  Pagination     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Export Report  │
│  (CSV/PDF)      │
│  (Optional)     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

**ส่วนที่ 1: Event Logging / การบันทึก Event**

1. **Action Occurs / เกิด Action ในระบบ**
   - ทุกการกระทำที่สำคัญจะถูกบันทึก:
     - Authentication Events: Login, Logout, Failed Login, MFA
     - Authorization Events: Permission Denied, Role Change
     - Data Events: Create, Read, Update, Delete
     - Admin Events: User Management, Configuration Change
     - Security Events: Password Change, API Key Create/Revoke

2. **Capture Event Context / จับบริบทของ Event**
   - **Who:** User ID, IP Address, User-Agent, Session ID
   - **What:** Action Type, Resource Type, Resource ID
   - **When:** Timestamp (UTC, ISO 8601)
   - **Where:** Service Name, Endpoint, Source IP, Geolocation
   - **Result:** Success / Failure, Error Code (ถ้ามี)
   - **Before/After:** เก็บค่าก่อนและหลังเปลี่ยนแปลง (สำหรับ Update)

3. **Classify Event Severity / จัดระดับความสำคัญ**
   - **INFO:** Login สำเร็จ, อ่านข้อมูล, การใช้งานปกติ
   - **WARNING:** Login ล้มเหลว, Permission Denied, Unusual Activity
   - **CRITICAL:** Multiple Failed Logins, Admin Action, Data Deletion, Security Breach Attempt

4. **Enqueue Event / ส่ง Event เข้า Queue**
   - ส่ง Event เข้า Message Queue (RabbitMQ/Kafka) แบบ Asynchronous
   - ไม่ Block Main Request Flow
   - ใช้ Fire-and-Forget Pattern (ไม่รอ Response)

**ส่วนที่ 2: Event Processing / การประมวลผล Event**

5. **Consumer Processes Event / Consumer ประมวลผล Event**
   - Audit Log Consumer รับ Event จาก Queue
   - Enrich ข้อมูลเพิ่มเติม (Geolocation จาก IP, User Name)
   - Format ข้อมูลให้เป็นมาตรฐาน

6. **Write to Immutable Store / เขียนลง Storage ที่แก้ไขไม่ได้**
   - เก็บลง Append-only Storage (เช่น PostgreSQL with immutable policy, AWS CloudTrail)
   - **ห้ามแก้ไข** หรือ **ลบ** Audit Log (Immutability)
   - ใช้ Hash Chain ป้องกัน Tampering (ถ้าต้องการ)

7. **Index in Search Engine / ทำ Index ใน Search Engine**
   - ส่งเข้า Elasticsearch สำหรับการค้นหาเร็ว
   - ทำ Index ตาม: userId, action, timestamp, severity, resourceType
   - รองรับ Full-text Search

**ส่วนที่ 3: Alert & Response / การแจ้งเตือนและตอบสนอง**

8. **Check Alert Rules / ตรวจสอบกฎแจ้งเตือน**
   - ตรวจสอบ Pattern ที่น่าสงสัย:
     - Failed Login > 5 ครั้งใน 10 นาที
     - Login จาก Country ใหม่
     - Admin Action นอกเวลาทำการ
     - Mass Data Export
     - Permission Escalation

9. **Trigger Alert / ส่งการแจ้งเตือน**
   - ส่ง Email ถึง Security Admin
   - ส่ง Notification ผ่าน Slack/Teams
   - สร้าง Incident ใน PagerDuty (สำหรับ Critical Events)

10. **Auto-Response / ตอบสนองอัตโนมัติ**
    - Lock Account ที่มี Suspicious Activity
    - Block IP ที่ Brute Force
    - Revoke Token ที่ถูก Compromise
    - Force Re-authentication

**ส่วนที่ 4: Audit Query & Reporting / การค้นหาและรายงาน**

11. **Query Audit Logs / ค้นหา Audit Log**
    - Admin เข้า Audit Dashboard
    - Filter ตาม: Date Range, User, Action Type, Severity, Resource
    - แสดงผลพร้อม Pagination

12. **Export Reports / ส่งออกรายงาน**
    - Export เป็น CSV/PDF
    - สร้าง Compliance Report (SOC2, GDPR, HIPAA)
    - กำหนด Retention Policy (เช่น เก็บ 1 ปี, 3 ปี, 7 ปี)

---

## 📝 Notes / หมายเหตุ

### Best Practices / วิธีปฏิบัติที่ดี

- **Principle of Least Privilege:** ให้สิทธิ์น้อยที่สุดเท่าที่จำเป็น
- **Defense in Depth:** ใช้หลายชั้นของการป้องกัน (Rate Limit + MFA + IP Whitelist)
- **Zero Trust:** อย่าเชื่อถือ Request ใดๆ โดยไม่ตรวจสอบ
- **Token Rotation:** หมุนเวียน Token เป็นประจำ ใช้ short-lived Access Token + long-lived Refresh Token
- **Secure Defaults:** ค่าเริ่มต้นต้องปลอดภัย (MFA enabled, strong password policy, account lockout)
- **Audit Everything:** บันทึกทุก Action ที่สำคัญ โดยเฉพาะ Authentication และ Authorization Events
- **Separation of Concerns:** แยก Authentication, Authorization, Session Management เป็น Service ต่างหาก

### Security Considerations / ข้อควรพิจารณาด้านความปลอดภัย

- **Password Storage:** ใช้ bcrypt (cost factor ≥ 12) หรือ Argon2id เท่านั้น ห้ามใช้ MD5/SHA1
- **Token Security:** JWT ต้อง Sign ด้วย RS256/ES256 (Asymmetric), ไม่ใช้ HS256 ใน Production
- **CSRF Protection:** ใช้ State Parameter ใน OAuth2, SameSite Cookie, CSRF Token
- **XSS Prevention:** เก็บ Token ใน HTTP-only, Secure Cookie ไม่ใช่ LocalStorage
- **Rate Limiting:** จำกัด Login Attempts, Password Reset Requests, API Calls
- **Account Lockout:** Lock Account หลัง Failed Login 5 ครั้ง (Temporary Lock 15-30 นาที)
- **Timing Attack Prevention:** ใช้ constant-time comparison สำหรับ Password และ Token verification
- **User Enumeration Prevention:** Return generic error messages ไม่ระบุว่า Email มีหรือไม่มีในระบบ
- **HTTPS Only:** ใช้ TLS 1.2+ สำหรับทุก Communication
- **Key Rotation:** หมุนเวียน JWT Signing Key, API Key, Encryption Key เป็นประจำ
- **Secure Headers:** ใช้ Content-Security-Policy, X-Frame-Options, Strict-Transport-Security

### Performance Considerations / ข้อควรพิจารณาด้านประสิทธิภาพ

- **Token Caching:** Cache JWT Validation Result (ใน Memory), Cache Permission Lookups (ใน Redis)
- **Session Store:** ใช้ Redis สำหรับ Session Storage เพื่อ Low Latency
- **Rate Limiter:** ใช้ Redis-based Sliding Window สำหรับ Rate Limiting
- **Async Audit Logging:** ส่ง Audit Event ผ่าน Message Queue (ไม่ Block Request)
- **Database Indexing:** Index บน userId, email, sessionId, apiKeyPrefix, auditLog timestamp
- **Connection Pooling:** ใช้ Connection Pool สำหรับ Database และ Redis
- **JWKS Caching:** Cache OIDC Provider's JWKS สำหรับ Token Verification (TTL: 1 ชั่วโมง)
- **Permission Pre-computation:** คำนวณ Effective Permissions ล่วงหน้าและ Cache ไว้ ไม่คำนวณทุก Request

### Integration Points / จุดเชื่อมต่อ

- **Identity Providers:** Google, Facebook, Apple, Microsoft Azure AD, Okta, Auth0
- **SAML/OIDC Standards:** รองรับ SAML 2.0 และ OpenID Connect 1.0
- **Email Service:** SendGrid, AWS SES (สำหรับ Verification, Password Reset, Alerts)
- **SMS Service:** Twilio, AWS SNS (สำหรับ OTP, MFA)
- **Monitoring:** Prometheus + Grafana (Metrics), ELK Stack (Logs), Sentry (Errors)
- **Message Queue:** RabbitMQ / Apache Kafka (สำหรับ Async Audit Logging)

---

**Last Updated:** February 24, 2026
