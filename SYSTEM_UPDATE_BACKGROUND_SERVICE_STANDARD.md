# SAM-DEV V1.2 — Built-in System Update & Background Service
ต่อยอด V1.1 โดยไม่เปลี่ยน six-step workflow. ใช้กับระบบที่ต้องดูแลระยะยาวตามความจำเป็น ไม่บังคับเพิ่มใน MVP ก่อน core workflow ผ่าน.
## Background service
Windows Node.js ใช้ WinSW, pinned private runtime, absolute paths, canonical external config, least-privilege service account, restricted ACL, automatic start/recovery, persistent rotated logs. ทดสอบ logout/reboot และ health; ไม่ต้องเปิด CMD/PowerShell ค้าง. ไม่บังคับ IIS.
## Admin UI
เมนูจัดการระบบ: current version/commit, approved available release, changelog, check update, confirm downtime, progress/result, update history, rollback to approved known-good release. Backup/log views ตามสิทธิ์และความจำเป็น. ไม่แสดงข้อมูลสมมติเป็นสถานะจริง.
## Security boundary
Backend ตรวจสิทธิ์ system administrator ทุก endpoint; re-authentication สำหรับ update/rollback, CSRF protection ตาม auth model, audit actor/time/target/result. ไม่ให้ web process เป็น Administrator หรือมีสิทธิ์เขียน updater, runtime, executable, service config หรือ approved release policy. ห้าม arbitrary command, path, repo, branch, URL หรือ script arguments จาก browser.
ใช้ independent updater ผ่าน fixed scheduled task/service ที่ติดตั้งโดย OS administrator; รับเฉพาะ bounded validated request (approved release ID, operation, request ID), ACL จำกัด queue/status และป้องกัน replay/concurrent jobs. Updater ตรวจ allowlist ที่ OS admin ควบคุม, immutable commit และ artifact integrity/provenance ก่อน execute; GitHub latest/main ไม่ถือว่า approved อัตโนมัติ. แยก build ที่ไม่ต้องใช้สิทธิ์สูงออกจาก privileged activation. ไม่ส่ง secrets ไป GitHub หรือ logs.
## Update flow
Check approved release → explicit admin confirmation → stage dependencies/build → verify → backup known-good app and config safely → stop only target service → activate → start → verify health/version/core smoke → rollback app if failure. ไม่ทำ DB migration อัตโนมัติ; migration ต้องอนุมัติแยกและมี recovery plan. ไม่ rollback DB ทับข้อมูลใหม่. เก็บ status นอก app release ให้ติดตามหลัง reconnect; แจ้ง downtime และให้ login ใหม่ถ้าจำเป็น. ไม่มี auto-update โดย default.
## Acceptance
ทดสอบ non-admin denial, tampered/unapproved release rejection, concurrent requests, failed build, failed health/rollback, config preservation, restart/logout, audit history และ manual recovery. หากยังไม่ผ่านให้ใช้ Update.ps1 โดย OS admin ตาม V1.1; ไม่เปิด web update ที่ยังไม่ปลอดภัย.
