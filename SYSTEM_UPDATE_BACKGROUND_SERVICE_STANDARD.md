# SAM-DEV V1.2 — Built-in System Update & Background Service
ต่อยอด V1.1 โดยไม่เปลี่ยน six-step workflow. ใช้กับระบบที่ต้องดูแลระยะยาวตามความจำเป็น ไม่บังคับเพิ่มใน MVP ก่อน core workflow ผ่าน.
## บริการเบื้องหลัง
Windows Node.js ใช้ WinSW, pinned private runtime, absolute paths, canonical external config, least-privilege service account, restricted ACL, automatic start/recovery, persistent rotated logs. ทดสอบ logout/reboot และ health; ไม่ต้องเปิด CMD/PowerShell ค้าง. ไม่บังคับ IIS.
## หน้าจอผู้ดูแล
เมนูจัดการระบบ: current version/commit, approved available release, changelog, check update, confirm downtime, progress/result, update history, rollback to approved known-good release. Backup/log views ตามสิทธิ์และความจำเป็น. ไม่แสดงข้อมูลสมมติเป็นสถานะจริง.
## ขอบเขตความปลอดภัย
Backend ตรวจสิทธิ์ system administrator ทุก endpoint; re-authentication สำหรับ update/rollback, CSRF protection ตาม auth model, audit actor/time/target/result. ไม่ให้ web process เป็น Administrator หรือมีสิทธิ์เขียน updater, runtime, executable, service config หรือ approved release policy. ห้าม arbitrary command, path, repo, branch, URL หรือ script arguments จาก browser.
ใช้ independent updater ผ่าน fixed scheduled task/service ที่ติดตั้งโดย OS administrator; รับเฉพาะ bounded validated request (approved release ID, operation, request ID), ACL จำกัด queue/status และป้องกัน replay/concurrent jobs. Updater ตรวจ allowlist ที่ OS admin ควบคุม, immutable commit และ artifact integrity/provenance ก่อน execute; GitHub latest/main ไม่ถือว่า approved อัตโนมัติ. แยก build ที่ไม่ต้องใช้สิทธิ์สูงออกจาก privileged activation. ไม่ส่ง secrets ไป GitHub หรือ logs.
## ขั้นตอนอัปเดต
Check approved release → explicit admin confirmation → stage dependencies/build → verify → backup known-good app and config safely → stop only target service → activate → start → verify health/version/core smoke → rollback app if failure. ไม่ทำ DB migration อัตโนมัติ; migration ต้องอนุมัติแยกและมี recovery plan. ไม่ rollback DB ทับข้อมูลใหม่. เก็บ status นอก app release ให้ติดตามหลัง reconnect; แจ้ง downtime และให้ login ใหม่ถ้าจำเป็น. ไม่มี auto-update โดย default.
## เกณฑ์ยอมรับ
ทดสอบ non-admin denial, tampered/unapproved release rejection, concurrent requests, failed build, failed health/rollback, config preservation, restart/logout, audit history และ manual recovery. หากยังไม่ผ่านให้ใช้ Update.ps1 โดย OS admin ตาม V1.1; ไม่เปิด web update ที่ยังไม่ปลอดภัย.


---

# English

# SAM-DEV V1.2 — Built-in System Update & Background Service
Extend V1.1 without changing the six-step workflow. Use for long-term maintenance as needed; do not require it in the MVP before core workflow passes.
## Background service
Windows Node.js uses WinSW, pinned private runtime, absolute paths, canonical external config, least-privilege service account, restricted ACL, automatic start/recovery and persistent rotated logs. Test logout/reboot and health; no open CMD/PowerShell required. IIS is optional.
## Admin UI
System administration menu: current version/commit, approved available release, changelog, check update, confirm downtime, progress/result, update history and rollback to approved known-good release. Backup/log views as needed and authorized. Never present mock data as actual status.
## Security boundary
Backend verifies system administrator rights on every endpoint; re-authentication for update/rollback, CSRF protection according to auth model, audit actor/time/target/result. Web process must not be Administrator or have write access to updater, runtime, executable, service config or approved release policy. Reject arbitrary commands, paths, repos, branches, URLs or script arguments from browser.
Use an independent updater through a fixed scheduled task/service installed by OS administrator; accept only bounded validated requests (approved release ID, operation, request ID), restrict queue/status ACL and prevent replay/concurrent jobs. Verify OS-admin-controlled allowlist, immutable commit and artifact integrity/provenance before execution; GitHub latest/main is not automatically approved. Separate unprivileged build from privileged activation. Never send secrets to GitHub or logs.
## Update flow
Check approved release → explicit admin confirmation → stage dependencies/build → verify → safely back up known-good app/config → stop only target service → activate → start → verify health/version/core smoke → rollback app on failure. No automatic DB migration; migrations require separate approval and recovery plan. Never roll back DB over new data. Store status outside app release for reconnect; notify downtime and require login again if necessary. No auto-update by default.
## Acceptance
Test non-admin denial, tampered/unapproved release rejection, concurrent requests, failed build, failed health/rollback, config preservation, restart/logout, audit history and manual recovery. If not passed, use Update.ps1 by OS admin per V1.1; do not enable unsafe web update.
