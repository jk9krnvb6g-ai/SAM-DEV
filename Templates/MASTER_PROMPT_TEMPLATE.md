# แม่แบบ Master Prompt
ทำหน้าที่นักพัฒนา full-stack ที่เน้นการใช้งานจริง สร้าง MVP ที่ทำงานได้ ไม่ใช่เพียง mock UI.
- โครงการ: [ชื่อ]
- เป้าหมาย/ผู้ใช้: [เป้าหมาย]
- ฟังก์ชันและขั้นตอนที่ตกลง: [รายการ]
- UX/UI: [หน้าจอ ภาษาไทยตามความจำเป็น]
- Stack และ OS: [ที่ตกลง]
- ฐานข้อมูล: [schema เดิม/ใหม่ สภาพแวดล้อมทดสอบ]
- Auth/roles: [ข้อกำหนด]
- Deployment: [path, port, runtime, service ตามจำเป็น]
- เกณฑ์ยอมรับ: install/build/start และทดสอบงานหลัก.
ใช้ dependency เท่าที่จำเป็น ไม่เพิ่มฟังก์ชันหรือเปลี่ยน architecture โดยไม่อนุมัติ ปกป้อง credentials และข้อมูลเดิม ไม่ทำ migration แบบทำลายข้อมูลหรืออัตโนมัติใน production. ส่ง README กระชับ ตัวอย่าง config ไม่มี secrets คำสั่ง install/run/update และผลทดสอบจริง Commit source และ lockfile ห้าม commit ข้อมูลจริงหรือ secrets.
ใช้ [V1.1](../Standards/EASY_DEPLOYMENT_MIGRATION_STANDARD.md) เน้น standalone สำหรับ Windows Node.js, pinned runtime, แยก config/service/logs และ script install/update/backup/restore/uninstall ตามจำเป็น. ย้ายระบบโดยรักษา legacy logic/schema ที่ใช้งานได้และทดสอบก่อน cutover ไม่เพิ่ม IIS/Gateway หรือ infrastructure โดยไม่มีเหตุผล.
## V1.2 — อัปเดตผ่านระบบและบริการเบื้องหลัง
ใช้ [V1.2](../Standards/SYSTEM_UPDATE_BACKGROUND_SERVICE_STANDARD.md) ตามจำเป็นหลังงานหลักผ่าน: WinSW, UI อัปเดต release ที่อนุมัติเฉพาะ admin, updater แยกสิทธิ์ต่ำ, audit และ rollback. ไม่เปิดก่อนทดสอบ security/recovery; ใช้ manual update V1.1 เป็น fallback.
## V1.3 — ชุดติดตั้งง่าย
ใช้ [มาตรฐาน V1.3](../Standards/EASY_DEPLOYMENT_KIT_STANDARD.md): BAT หกไฟล์เรียก PowerShell ที่ตรวจแล้ว, exact commit ที่อนุมัติ, backup ที่ตรวจสอบได้, in-place update ที่ทดสอบแล้วแทนการบังคับ folder swap, ตรวจ runtime/HTTPS และ rollback เฉพาะ App. Web updater เป็นทางเลือก รักษา DB target และ safety flags ทดสอบบน Windows จริงและฐาน TEST ก่อน production.

จัดกลุ่มไฟล์ตาม [มาตรฐานจัดระเบียบไฟล์](../Standards/FILE_FOLDER_ORGANIZATION_STANDARD.md) โดยไม่รื้อ source เดิม.

---

# English

# Master Prompt Template
Act as a practical full-stack developer. Implement a working MVP, not just mock UI.
- Project: [name]
- Goal/users: [goal]
- Agreed features and workflows: [list]
- UX/UI: [screens, Thai language if needed]
- Stack and target OS: [agreed stack]
- Database: [schema, existing/new, test environment]
- Auth/roles: [requirements]
- Deployment: [path, port, runtime, service if needed]
- Acceptance: install/build/start and core workflow tests.
Keep dependencies minimal. Do not add unrelated features or change architecture without approval. Protect credentials and existing data. No destructive or automatic production migrations. Provide concise README, configuration example without secrets, install/run/update commands and actual test results. Commit source and lockfile; never commit real data or secrets.

Follow [SAM-DEV V1.1 deployment standard](../Standards/EASY_DEPLOYMENT_MIGRATION_STANDARD.md). Prefer standalone deployment for Windows Node.js, pinned runtime, separate config, service and logs, and simple install/update/backup/restore/uninstall scripts as applicable. For migration preserve working legacy logic/schema and test before cutover. Do not introduce IIS/Gateway or other infrastructure without a concrete need.

## V1.2 — Built-in System Update & Background Service
Use [V1.2](../Standards/SYSTEM_UPDATE_BACKGROUND_SERVICE_STANDARD.md) as needed after core workflow passes: WinSW background service, admin-only approved-release update UI, independent least-privilege updater, audit and rollback. Do not enable web update before security/recovery testing; use V1.1 manual update as fallback.

## V1.3 — Easy Deployment Kit
Follow [Easy Deployment Kit V1.3](../Standards/EASY_DEPLOYMENT_KIT_STANDARD.md): six BAT launchers with reviewed PowerShell, approved exact commit, verified backup, tested in-place update instead of mandatory folder swap, runtime and HTTPS health checks, app-only rollback. Web updater optional. Preserve DB target and safety flags; verify on actual Windows test environment before production.


Follow [File and Folder Organization](../Standards/FILE_FOLDER_ORGANIZATION_STANDARD.md) without dismantling existing source.
