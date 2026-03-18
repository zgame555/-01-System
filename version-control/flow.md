# Version Control/Code Repository System Flow / Flow ระบบ Version Control

## 📋 ภาพรวม (Overview)

เอกสารนี้อธิบาย flow การทำงานหลักของระบบ Version Control / Code Repository ครอบคลุมกระบวนการสำคัญต่างๆ ตั้งแต่การสร้าง Repository, การจัดการ Branch, การ Commit, Pull Request, Code Review, การ Merge, การเชื่อมต่อ CI/CD และการจัดการ Release Tag

---

## 🔄 Core Flows / Flow หลัก

### 1. Repository Creation Flow / Flow การสร้าง Repository

```
┌─────────────────┐
│  Create New      │
│  Repository      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Configure       │
│  Settings        │
│  (Name/Visibility│
│   /License)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Initialize      │
│  (README/        │
│   .gitignore/    │
│   License)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Set Branch      │
│  Protection      │
│  Rules           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add             │
│  Collaborators   │
│  & Teams         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Configure       │
│  Webhooks &      │
│  Integrations    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Clone & Start   │
│  Development     │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create Repository / สร้าง Repository**
   - เลือก Organization / Personal
   - ตั้งชื่อ Repository (kebab-case)
   - เลือก Visibility (Public/Private/Internal)

2. **Configure Settings / ตั้งค่า**
   - เพิ่ม Description
   - ตั้ง Default branch (main)
   - เลือก License (MIT/Apache/GPL)
   - ตั้งค่า Issue templates

3. **Initialize / เริ่มต้น**
   - สร้าง README.md
   - สร้าง .gitignore ตามภาษา
   - สร้าง CONTRIBUTING.md
   - สร้าง CODEOWNERS

4. **Branch Protection / ตั้งค่าป้องกัน Branch**
   - Require pull request reviews
   - Require status checks to pass
   - Restrict push to main
   - Require signed commits

5. **Add Collaborators / เพิ่มผู้ร่วมงาน**
   - เพิ่ม Team members
   - กำหนด Roles (Read/Write/Admin/Maintain)
   - ตั้งค่า Code owners

6. **Configure Webhooks / ตั้งค่า Webhook**
   - เชื่อมต่อ CI/CD (GitHub Actions/Jenkins)
   - เชื่อมต่อ Chat (Slack/Teams)
   - เชื่อมต่อ Project management (Jira/Linear)

7. **Clone & Start / Clone และเริ่มพัฒนา**
   - Clone repository
   - ตั้งค่า Local development environment
   - เริ่ม Coding

---

### 2. Branch Management Flow / Flow การจัดการ Branch

```
┌─────────────────┐
│  Check Current   │
│  Branch          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Feature  │
│  Branch          │
│  (from main)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Naming          │
│  Convention      │
│  (type/desc)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Push Branch     │
│  to Remote       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Keep Branch     │
│  Up-to-date      │
│  (Rebase/Merge   │
│   from main)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Cleanup         │
│  Stale Branches  │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Check Current Branch / ตรวจสอบ Branch ปัจจุบัน**
   - `git status` เพื่อดู Branch ปัจจุบัน
   - `git pull` เพื่ออัปเดต
   - ตรวจสอบ Uncommitted changes

2. **Create Feature Branch / สร้าง Branch ใหม่**
   - สร้างจาก main branch ล่าสุด
   - `git checkout -b feature/branch-name`
   - Branch types: feature/, bugfix/, hotfix/, release/, chore/

3. **Naming Convention / รูปแบบชื่อ**
   - `feature/add-user-authentication`
   - `bugfix/fix-login-redirect`
   - `hotfix/patch-security-vulnerability`
   - `release/v1.2.0`
   - ใส่ Ticket number: `feature/JIRA-123-add-auth`

4. **Push to Remote / Push ไป Remote**
   - `git push -u origin feature/branch-name`
   - ตั้งค่า Upstream tracking
   - สร้าง Draft PR (ถ้าต้องการ)

5. **Keep Up-to-date / อัปเดต Branch**
   - Rebase กับ main เป็นประจำ
   - Resolve conflicts ทันที
   - `git rebase main` หรือ `git merge main`

6. **Cleanup / ทำความสะอาด**
   - ลบ Branch ที่ Merge แล้ว
   - ลบ Stale branches (> 30 วัน)
   - `git branch -d branch-name`

---

### 3. Commit Flow / Flow การ Commit

```
┌─────────────────┐
│  Stage Changes   │
│  (git add)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review Staged   │
│  Changes         │
│  (git diff       │
│   --staged)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Write Commit    │
│  Message         │
│  (Conventional   │
│   Commits)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Pre-commit      │
│  Hooks           │
│  (Lint/Format/   │
│   Test)          │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Fix & Re-stage
   │
   ▼
┌─────────────────┐
│  Commit          │
│  (git commit)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Push to         │
│  Remote          │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Stage Changes / เพิ่มไฟล์ที่เปลี่ยน**
   - `git add .` หรือ `git add <file>`
   - เลือก Stage เฉพาะไฟล์ที่เกี่ยวข้อง
   - หลีกเลี่ยง Stage ไฟล์ที่ไม่เกี่ยว

2. **Review Staged Changes / ตรวจสอบ**
   - `git diff --staged` ดูการเปลี่ยนแปลง
   - ตรวจสอบว่าไม่มี Secrets / Credentials
   - ตรวจสอบว่าไม่มีไฟล์ที่ไม่ต้องการ

3. **Write Commit Message / เขียน Commit message**
   - Conventional Commits format:
   - `feat: add user login feature`
   - `fix: resolve null pointer in payment`
   - `docs: update API documentation`
   - `refactor: extract validation logic`
   - `test: add unit tests for auth`

4. **Pre-commit Hooks / ตรวจสอบอัตโนมัติ**
   - Lint check (ESLint/Prettier)
   - Type check (TypeScript)
   - Unit test (affected files)
   - Commit message validation

5. **Commit / บันทึก**
   - `git commit -m "feat: description"`
   - Atomic commits (1 commit = 1 logical change)
   - Sign commits (GPG/SSH)

6. **Push to Remote / Push**
   - `git push`
   - ตรวจสอบ CI status
   - พร้อมสำหรับ Pull request

---

### 4. Pull Request Flow / Flow การสร้าง Pull Request

```
┌─────────────────┐
│  Create Pull     │
│  Request         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Fill PR         │
│  Template        │
│  (Title/Desc/    │
│   Checklist)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Add Labels      │
│  & Reviewers     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Auto Checks     │
│  (CI/CD Run)     │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Fix & Push
   │
   ▼
┌─────────────────┐
│  Request         │
│  Review          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Address         │
│  Feedback        │
│  & Iterate       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Create PR / สร้าง Pull Request**
   - เลือก Source branch → Target branch (main)
   - สร้างจาก Web UI หรือ CLI (`gh pr create`)
   - Draft PR สำหรับ Work in progress

2. **Fill PR Template / กรอกรายละเอียด**
   - Title: สรุปสั้นๆ (Conventional commit format)
   - Description: อธิบายรายละเอียด
   - Checklist: Self-review, Tests, Documentation
   - Screenshots: แนบรูป UI changes (ถ้ามี)

3. **Add Labels & Reviewers / เพิ่ม Label**
   - Labels: feature, bug, documentation, breaking-change
   - กำหนด Reviewers (อย่างน้อย 1-2 คน)
   - Link ไปยัง Issue / Ticket

4. **Auto Checks / ตรวจสอบอัตโนมัติ**
   - CI build & test
   - Code coverage check
   - Linting & formatting
   - Security scan (Dependabot/Snyk)

5. **Request Review / ขอ Review**
   - ส่ง Notification ให้ Reviewers
   - ตั้ง SLA สำหรับ Review (เช่น ภายใน 24 ชม.)
   - CODEOWNERS auto-assign

6. **Address Feedback / แก้ไขตาม Feedback**
   - อ่าน Review comments
   - แก้ไขโค้ดตาม Feedback
   - Push commits ใหม่
   - Reply ทุก Comment

---

### 5. Code Review Flow / Flow การ Review โค้ด

```
┌─────────────────┐
│  Receive Review  │
│  Request         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Read PR         │
│  Description     │
│  & Context       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review          │
│  Code Changes    │
│  (Diff View)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Leave Comments  │
│  & Suggestions   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Submit Review   │
│  Decision        │
└────────┬────────┘
         │
    ┌────┴─────────┐
    │      │       │
    ▼      ▼       ▼
┌──────┐┌──────┐┌──────┐
│Approve││Request││Comment│
│      ││Changes││Only  │
└──┬───┘└──┬───┘└──┬───┘
   │       │       │
   │       │       └──► Author addresses
   │       │
   │       └──► Author fixes & re-requests
   │
   ▼
┌─────────────────┐
│  Ready to        │
│  Merge           │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Receive Review Request / รับคำขอ Review**
   - รับ Notification จากระบบ
   - ตรวจสอบ Priority / Urgency
   - วางแผนเวลา Review

2. **Read PR Description / อ่าน Context**
   - อ่าน PR description
   - ทำความเข้าใจ Purpose ของ PR
   - ตรวจสอบ Related issues / Tickets

3. **Review Code Changes / ตรวจสอบโค้ด**
   - ตรวจ Logic ถูกต้อง
   - ตรวจ Naming conventions
   - ตรวจ Error handling
   - ตรวจ Performance implications
   - ตรวจ Security vulnerabilities
   - ตรวจ Test coverage

4. **Leave Comments / แสดงความเห็น**
   - Inline comments บนโค้ดที่ต้องแก้
   - Suggestions (code block ที่แนะนำ)
   - Questions (ถามเหตุผล)
   - Praise (ชมเมื่อโค้ดดี)

5. **Submit Review / ส่ง Review**
   - Approve: โค้ดพร้อม Merge
   - Request Changes: ต้องแก้ไขก่อน Merge
   - Comment: แค่แสดงความเห็น (ไม่ Block)

6. **Ready to Merge / พร้อม Merge**
   - ได้รับ Approvals ครบตามกำหนด
   - CI checks ผ่านทั้งหมด
   - No unresolved conversations

---

### 6. Merge Flow / Flow การ Merge

```
┌─────────────────┐
│  Pre-merge       │
│  Check           │
│  (Approvals/CI)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Choose Merge    │
│  Strategy        │
│  (Merge/Squash/  │
│   Rebase)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Resolve         │
│  Conflicts       │
│  (if any)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Execute Merge   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Post-merge      │
│  CI/CD           │
│  (Build/Deploy)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Delete Source   │
│  Branch          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Close Related   │
│  Issues          │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Pre-merge Check / ตรวจสอบก่อน Merge**
   - ตรวจสอบ Required approvals ครบ
   - ตรวจสอบ CI checks ผ่านทั้งหมด
   - ตรวจสอบ No merge conflicts
   - ตรวจสอบ Branch up-to-date

2. **Choose Merge Strategy / เลือกวิธี Merge**
   - Merge commit: เก็บ History ทั้งหมด
   - Squash and merge: รวมเป็น 1 commit
   - Rebase and merge: Replay commits บน main

3. **Resolve Conflicts / แก้ไข Conflicts**
   - ระบบ Highlight conflicting files
   - แก้ไขด้วย Web editor หรือ Local
   - ทดสอบหลังแก้ Conflicts

4. **Execute Merge / ดำเนินการ Merge**
   - กด Merge button
   - Edit merge commit message (ถ้าจำเป็น)
   - ยืนยัน Merge

5. **Post-merge CI/CD / CI/CD หลัง Merge**
   - Trigger build pipeline
   - Run full test suite
   - Deploy to staging/production (ถ้าตั้งไว้)

6. **Delete Source Branch / ลบ Branch**
   - Auto-delete source branch หลัง Merge
   - ทำความสะอาด Remote branches

7. **Close Related Issues / ปิด Issues**
   - Auto-close linked issues (Closes #123)
   - อัปเดต Project board
   - แจ้ง Stakeholders

---

### 7. CI Integration Flow / Flow การเชื่อมต่อ CI/CD

```
┌─────────────────┐
│  Define CI       │
│  Configuration   │
│  (.yml / Pipeline│
│   file)          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Trigger         │
│  Pipeline        │
│  (Push/PR/       │
│   Schedule)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Build Stage     │
│  (Install deps/  │
│   Compile)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Test Stage      │
│  (Unit/          │
│   Integration/   │
│   E2E)           │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Notify & Block Merge
   │
   ▼
┌─────────────────┐
│  Quality Gates   │
│  (Coverage/      │
│   Security Scan) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Deploy Stage    │
│  (Staging/       │
│   Production)    │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Define CI Configuration / กำหนด CI Config**
   - สร้าง `.github/workflows/ci.yml` หรือ `.gitlab-ci.yml`
   - กำหนด Runner (Ubuntu/macOS/Windows)
   - กำหนด Environment variables / Secrets

2. **Trigger Pipeline / เรียก Pipeline**
   - On push: ทุกครั้งที่ Push
   - On PR: เมื่อสร้างหรืออัปเดต PR
   - On schedule: Cron job (e.g., Nightly build)
   - On tag: เมื่อสร้าง Release tag

3. **Build Stage / ขั้นตอน Build**
   - Install dependencies (`npm install`, `pip install`)
   - Compile / Transpile code
   - Build Docker image (ถ้าใช้)

4. **Test Stage / ขั้นตอน Test**
   - Unit tests
   - Integration tests
   - E2E tests (Playwright/Cypress)
   - Generate test report

5. **Quality Gates / ตรวจสอบคุณภาพ**
   - Code coverage ≥ 80%
   - No critical security vulnerabilities
   - Linting pass
   - Type checking pass

6. **Deploy Stage / ขั้นตอน Deploy**
   - Deploy to staging (auto)
   - Deploy to production (manual approval)
   - Run smoke tests after deploy
   - Rollback if failed

---

### 8. Release Tag Flow / Flow การจัดการ Release

```
┌─────────────────┐
│  Prepare         │
│  Release         │
│  (Changelog)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Version Bump    │
│  (Semantic       │
│   Versioning)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create Release  │
│  Branch          │
│  (release/vX.Y.Z)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Final Testing   │
│  & QA Sign-off   │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────┐  ┌──────┐
│Pass  │  │Fail  │
└──┬───┘  └──┬───┘
   │         │
   │         └──► Fix on Release Branch
   │
   ▼
┌─────────────────┐
│  Create Git Tag  │
│  (vX.Y.Z)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate        │
│  Release Notes   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Publish         │
│  Release &       │
│  Artifacts       │
└─────────────────┘
```

**ขั้นตอนการทำงาน:**

1. **Prepare Release / เตรียม Release**
   - รวบรวม Changes ตั้งแต่ Release ล่าสุด
   - สร้าง Changelog (Auto-generate จาก Commits)
   - ตรวจสอบ Breaking changes

2. **Version Bump / อัปเดต Version**
   - Semantic Versioning: MAJOR.MINOR.PATCH
   - MAJOR: Breaking changes
   - MINOR: New features (backwards compatible)
   - PATCH: Bug fixes

3. **Create Release Branch / สร้าง Release branch**
   - `git checkout -b release/v1.2.0`
   - อัปเดต Version ในไฟล์ (package.json)
   - อัปเดต CHANGELOG.md

4. **Final Testing / ทดสอบสุดท้าย**
   - Run full test suite
   - QA manual testing
   - Performance testing
   - Security testing

5. **Create Git Tag / สร้าง Tag**
   - `git tag -a v1.2.0 -m "Release v1.2.0"`
   - Sign tag (GPG)
   - Push tag to remote

6. **Generate Release Notes / สร้าง Release notes**
   - List new features
   - List bug fixes
   - List breaking changes
   - Contributor acknowledgements

7. **Publish Release / เผยแพร่**
   - สร้าง GitHub/GitLab Release
   - อัปโหลด Build artifacts
   - Deploy to production
   - Announce ให้ทีม / Users

---

## 📝 Notes / หมายเหตุ

### Git Workflow / รูปแบบ Workflow
- **Git Flow**: feature → develop → release → main (สำหรับ Release-based)
- **GitHub Flow**: feature → main (สำหรับ Continuous delivery)
- **Trunk-based**: short-lived branches → main (สำหรับ CI/CD ที่ mature)
- เลือกตามความเหมาะสมของทีมและโปรเจค

### Code Review Best Practices / แนวทาง Review
- PR ขนาดเล็ก (< 400 lines) review ได้เร็วกว่า
- Review ภายใน 24 ชั่วโมงหลังสร้าง PR
- ใช้ Constructive feedback, ไม่ใช่ Criticism
- Focus ที่ Logic, Security, Performance ก่อน Style

### Security / ความปลอดภัย
- ไม่ Commit secrets / credentials
- ใช้ Secret scanning (GitHub Advanced Security)
- ใช้ Dependency scanning (Dependabot/Snyk)
- Enforce signed commits
- ใช้ Branch protection rules

### Automation / ระบบอัตโนมัติ
- Auto-assign reviewers ด้วย CODEOWNERS
- Auto-label PRs ตาม Changed files
- Auto-close stale PRs/Issues
- Auto-generate changelog จาก Conventional commits
- Auto-deploy เมื่อ Merge ไปยัง main
