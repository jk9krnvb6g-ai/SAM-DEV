# Easy Deployment & Migration Standard — V1.1
## เป้าหมาย
ติดตั้งง่าย อัปเดตง่าย ย้ายเครื่องง่าย ดูแลรักษาง่าย โดยไม่ลดความปลอดภัย
## สถาปัตยกรรมเริ่มต้น
สำหรับ React/Node.js บน Windows ให้เลือก Independent Standalone: Node.js + Express ให้บริการ frontend/API ผ่าน HTTPS โดยตรง, WinSW เป็น Windows Service, PowerShell และ GitHub. ไม่บังคับ IIS, ARR, Gateway, Docker หรือ PM2. ระบบเดิมที่ทำงานได้ไม่ต้องรื้อ; stack อื่นใช้แนวทางที่ง่ายที่สุดตามงานจริง. เพิ่ม reverse proxy เมื่อจำเป็น เช่น HTTPS 443 กลาง. ไม่ถอน IIS ที่ระบบอื่นใช้งาน.
## โครงสร้างไฟล์
```
D:\WebApps\<App>\
  App\
  Config\
  Runtime\
  Service\
  Certs\
  Logs\
  Install.ps1
  Update.ps1
  Backup.ps1
  Restore.ps1
  Uninstall.ps1
```
แยก backup ที่ D:\Backups\<App> หรือพื้นที่สำรองที่เหมาะสม. Path เป็นค่าเริ่มต้น ปรับได้. Runtime pin เวอร์ชันที่ทดสอบแล้ว; ไม่เปลี่ยน global runtime ของระบบอื่น. Config/secrets/certs แยกจาก Git และ release; จำกัด ACL ตาม service account. ใช้บัญชีสิทธิ์ต่ำ.
## พอร์ตและบริการ
จอง port และชื่อ service ไม่ซ้ำ; ตัวอย่าง Sam_Att 4101, Procurement 4102, ระบบถัดไป 4103–4198 ตามทะเบียนจริง. ตรวจ port ก่อนติดตั้ง. ไม่ถือว่าตัวอย่างคือทะเบียนที่ยืนยันแล้ว. จำกัด firewall เฉพาะเครือข่ายที่ต้องใช้. HTTPS ต้องมี certificate ที่ client เชื่อถือและ SAN ตรงชื่อ/IP; self-signed ใช้ทดสอบตามนโยบายเท่านั้น.
## ข้อกำหนด Script
- Install.ps1: ตรวจ OS/runtime/port/DB, ติดตั้ง dependency จาก lockfile, build, config, manual smoke test ก่อนลง service/autostart; รันซ้ำอย่างปลอดภัย ไม่ทับ config.
- Update.ps1: ตรวจ exact approved commit และ local changes, ใช้ in-place update ที่ทดสอบแล้วตาม V1.3 หรือ staging ที่ผ่านการทดสอบ, เก็บ known-good release, หยุดเฉพาะ service เป้าหมาย, activate/restart/health check; rollback เมื่อไม่ผ่าน. ไม่ reset หรือ migrate DB อัตโนมัติ.
- Backup.ps1: สำรอง app/version/config และข้อมูลที่ระบบเป็นเจ้าของ; DB ภายนอกใช้วิธี consistent backup ที่ผู้ดูแลอนุมัติ. เข้ารหัส/จำกัดสิทธิ์ backup ที่มี secrets หรือข้อมูลจริง; เก็บนอกเครื่องตามความเสี่ยง.
- Restore.ps1: ตรวจ manifest/version/checksum และ compatibility, restore ไป staging ก่อน, ตั้งค่า IP/port/paths/service account/DB grants/firewall/certificate ใหม่ตามเครื่องปลายทาง; ไม่ restore DB ทับของเดิมโดยอัตโนมัติ.
- Uninstall.ps1: ถอนเฉพาะ service/firewall ของระบบนี้; เก็บ config/data/backup เป็นค่าเริ่มต้น; การลบต้องยืนยันแยก.
ทุก script มี exit code, log ที่ไม่เผย secrets, ตรวจ prerequisite และหยุดเมื่อผิดพลาด. ให้ผู้ใช้ copy-paste หนึ่งชุดต่อ operation. ชื่อ script เป็นมาตรฐาน deliverable ไม่ใช่คำรับรองว่ามี script พร้อมใช้ในทุก repo; ทำเฉพาะที่จำเป็นกับระบบจริง.
## การย้ายระบบ
1. ยืนยัน source/version ที่ใช้งานจริง, dependency, DB/schema และ baseline workflow; รักษา UX/UI, SQL, business logic เดิมถ้าใช้ได้.
2. Backup และทดสอบ restore; เตรียมเครื่องใหม่ด้วย runtime/config ที่ตรงกัน.
3. ทดสอบด้วยฐานทดสอบและบัญชีที่ไม่มีสิทธิ์ production; ตรวจ login/read/write ตามงานจริง.
4. นัด cutover; หยุด writer เดิมก่อนเปิด writer ใหม่; ยืนยัน DB target, URL, TLS, permissions และ core workflow.
5. หากไม่ผ่าน ให้หยุด writer ใหม่ก่อนย้อนกลับ; ประเมินข้อมูลที่เขียนหลัง cutover ก่อน rollback. ไม่ทับข้อมูลโดยพลการ.
## เกณฑ์ยอมรับ
ติดตั้งใหม่และ restart ได้, update ไม่ทำ config/data หาย, backup/restore ทดสอบได้, ย้ายเครื่องแล้ว core workflow ผ่าน, ไม่กระทบระบบอื่น. รายงานสิ่งที่ทดสอบจริงและสิ่งที่ยังไม่ทดสอบ. ไม่บังคับ CI/OS ที่ไม่ได้ใช้งาน.

## V1.3 — Easy Deployment Kit
ใช้ [มาตรฐาน V1.3](EASY_DEPLOYMENT_KIT_STANDARD.md): BAT หกไฟล์เรียก PowerShell ที่ตรวจแล้ว, exact commit ที่อนุมัติ, backup ที่ตรวจสอบได้, in-place update ที่ทดสอบแล้วแทนการบังคับ folder swap, ตรวจ runtime/HTTPS และ rollback เฉพาะ App. Web updater เป็นทางเลือก รักษา DB target และ safety flags ทดสอบบน Windows จริงก่อน production.


---

# English

# Easy Deployment & Migration Standard — V1.1
## Goal
Easy installation, update, migration and maintenance without reducing security.
## Default architecture
For React/Node.js on Windows choose Independent Standalone: Node.js + Express serves frontend/API directly over HTTPS, WinSW Windows Service, PowerShell and GitHub. IIS, ARR, Gateway, Docker and PM2 are not mandatory. Preserve working systems; other stacks use the simplest appropriate approach. Add reverse proxy only when needed, e.g. central HTTPS 443. Do not remove IIS used by other systems.
## Layout
```
D:\WebApps\<App>\
  App\
  Config\
  Runtime\
  Service\
  Certs\
  Logs\
  Install.ps1
  Update.ps1
  Backup.ps1
  Restore.ps1
  Uninstall.ps1
```
Separate backups at D:\Backups\<App> or suitable storage. Paths are adjustable defaults. Pin tested runtime; do not change other systems' global runtime. Keep config/secrets/certs outside Git and releases; restrict ACL by service account. Use low privilege.
## Port and service
Reserve unique ports/service names; examples Sam_Att 4101, Procurement 4102, subsequent systems 4103–4198 according to actual registry. Check port before installation; examples are not a verified registry. Restrict firewall to required networks. HTTPS requires client-trusted certificate with matching name/IP SAN; self-signed for testing only according to policy.
## Script contract
- Install.ps1: check OS/runtime/port/DB, lockfile dependencies, build, config, manual smoke test before service/autostart; safe rerun without overwriting config.
- Update.ps1: check exact approved commit/local changes, use tested in-place update per V1.3 or validated staging, retain known-good release, stop only target service, activate/restart/health check; rollback on failure. No automatic reset or DB migration. See V1.3 exception below.
- Backup.ps1: back up app/version/config and system-owned data; external DB uses administrator-approved consistent backup. Encrypt/restrict backups with secrets or real data; off-machine storage according to risk.
- Restore.ps1: verify manifest/version/checksum and compatibility, restore to staging first, configure IP/port/paths/service account/DB grants/firewall/certificate for destination; never automatically overwrite existing DB.
- Uninstall.ps1: remove only target service/firewall; retain config/data/backup by default; deletion requires separate confirmation.
Every script returns exit code, sanitized logs, prerequisite checks and stops on failure. Provide one copy-paste set per operation. Script names are deliverable standards, not proof that every repo already has working scripts; implement only what the actual system needs.
## Migration
1. Confirm actual source/version, dependencies, DB/schema and baseline workflow; preserve working UX/UI, SQL and business logic.
2. Back up and test restore; prepare new machine with matching runtime/config.
3. Test using test DB and account without production privileges; verify actual login/read/write workflows.
4. Schedule cutover; stop old writer before enabling new writer; confirm DB target, URL, TLS, permissions and core workflow.
5. On failure stop new writer before rollback; assess post-cutover writes before rollback. Never overwrite data arbitrarily.
## Acceptance
Fresh install and restart work; updates preserve config/data; backup/restore tested; migration core workflow passes; other systems unaffected. Report actual tests and untested items. Do not require unused CI/OS.
## V1.3 — Easy Deployment Kit
Follow [V1.3](EASY_DEPLOYMENT_KIT_STANDARD.md): six BAT launchers with reviewed PowerShell, approved exact commit, verified backup, tested in-place update instead of mandatory folder swap, runtime and HTTPS health checks, app-only rollback. Web updater optional. Preserve DB target and safety flags; verify on actual Windows test environment before production.
