# แม่แบบตรวจสอบโค้ด
Repository/ref: [URL/SHA]
สภาพแวดล้อมเป้าหมาย: [OS/runtime/DB]
ตรวจ entry point, package/lockfile, config, build/start, routes, การเขียนฐานข้อมูล, auth และ deployment ที่เกี่ยวข้อง.
| ระดับ | หลักฐาน (ไฟล์/บรรทัด/log) | ผลกระทบ | วิธีแก้ขั้นต่ำ |
|---|---|---|---|
| P0 | | ขัดขวางการทดสอบอย่างปลอดภัยหรืองานสำคัญ | |
| P1 | | ปัญหาฟังก์ชันที่ยังทดสอบได้อย่างปลอดภัย | |
| P2 | | การปรับปรุงทางเลือก | |
สรุป: พร้อมทดสอบ/ติดขัด แยกโค้ดที่ตรวจจริง ผล CI จริง และสมมติฐานที่ยังไม่ยืนยัน ไม่บังคับ platform ที่ไม่เกี่ยวข้องหรือ refactor จากการคาดเดา ให้คำสั่งถัดไปหรือ Fix Prompt เฉพาะจุด.

ตรวจ BAT/PowerShell ที่เกี่ยวข้อง: path, exit code, สิทธิ์, approved commit, backup/rollback, health และการแยก TEST/PRODUCTION; แยกผลตรวจโค้ดจากผลทดสอบ Windows จริง.

---

# English

# Code Review Template
Repository/ref: [URL/SHA]
Target environment: [OS/runtime/DB]
Inspect entry point, package/lockfile, config, build/start, routes, database writes, auth and deployment relevant to this target.
| Priority | Evidence (file/line/log) | Impact | Minimal fix |
|---|---|---|---|
| P0 | | Blocks safe test or critical operation | |
| P1 | | Functional issue; safe to test | |
| P2 | | Optional improvement | |
Decision: ready for test / blocked. Distinguish inspected code, actual CI results and unverified assumptions. Do not demand unrelated platforms or speculative refactors. Provide next command or focused fix prompt.

Review relevant BAT/PowerShell: paths, exit codes, privileges, approved commit, backup/rollback, health and TEST/PRODUCTION isolation; distinguish code review from actual Windows tests.
