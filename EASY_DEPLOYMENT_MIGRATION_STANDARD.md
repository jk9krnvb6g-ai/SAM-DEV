# Easy Deployment & Migration Standard — V1.1
## เป้าหมาย
ติดตั้งง่าย อัปเดตง่าย ย้ายเครื่องง่าย ดูแลรักษาง่าย โดยไม่ลดความปลอดภัย
## Default architecture
สำหรับ React/Node.js บน Windows ให้เลือก Independent Standalone: Node.js + Express ให้บริการ frontend/API ผ่าน HTTPS โดยตรง, WinSW เป็น Windows Service, PowerShell และ GitHub. ไม่บังคับ IIS, ARR, Gateway, Docker หรือ PM2. ระบบเดิมที่ทำงานได้ไม่ต้องรื้อ; stack อื่นใช้แนวทางที่ง่ายที่สุดตามงานจริง. เพิ่ม reverse proxy เมื่อจำเป็น เช่น HTTPS 443 กลาง. ไม่ถอน IIS ที่ระบบอื่นใช้งาน.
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
แยก backup ที่ D:\Backups\<App> หรือพื้นที่สำรองที่เหมาะสม. Path เป็นค่าเริ่มต้น ปรับได้. Runtime pin เวอร์ชันที่ทดสอบแล้ว; ไม่เปลี่ยน global runtime ของระบบอื่น. Config/secrets/certs แยกจาก Git และ release; จำกัด ACL ตาม service account. ใช้บัญชีสิทธิ์ต่ำ.
## Port and service
จอง port และชื่อ service ไม่ซ้ำ; ตัวอย่าง Sam_Att 4101, Procurement 4102, ระบบถัดไป 4103–4198 ตามทะเบียนจริง. ตรวจ port ก่อนติดตั้ง. ไม่ถือว่าตัวอย่างคือทะเบียนที่ยืนยันแล้ว. จำกัด firewall เฉพาะเครือข่ายที่ต้องใช้. HTTPS ต้องมี certificate ที่ client เชื่อถือและ SAN ตรงชื่อ/IP; self-signed ใช้ทดสอบตามนโยบายเท่านั้น.
## Script contract
- Install.ps1: ตรวจ OS/runtime/port/DB, ติดตั้ง dependency จาก lockfile, build, config, manual smoke test ก่อนลง service/autostart; รันซ้ำอย่างปลอดภัย ไม่ทับ config.
- Update.ps1: ตรวจ branch/ref และ local changes, stage build ก่อนหยุด service, เก็บ known-good release, หยุดเฉพาะ service เป้าหมาย, activate/restart/health check; rollback เมื่อไม่ผ่าน. ไม่ reset หรือ migrate DB อัตโนมัติ.
- Backup.ps1: สำรอง app/version/config และข้อมูลที่ระบบเป็นเจ้าของ; DB ภายนอกใช้วิธี consistent backup ที่ผู้ดูแลอนุมัติ. เข้ารหัส/จำกัดสิทธิ์ backup ที่มี secrets หรือข้อมูลจริง; เก็บนอกเครื่องตามความเสี่ยง.
- Restore.ps1: ตรวจ manifest/version/checksum และ compatibility, restore ไป staging ก่อน, ตั้งค่า IP/port/paths/service account/DB grants/firewall/certificate ใหม่ตามเครื่องปลายทาง; ไม่ restore DB ทับของเดิมโดยอัตโนมัติ.
- Uninstall.ps1: ถอนเฉพาะ service/firewall ของระบบนี้; เก็บ config/data/backup เป็นค่าเริ่มต้น; การลบต้องยืนยันแยก.
ทุก script มี exit code, log ที่ไม่เผย secrets, ตรวจ prerequisite และหยุดเมื่อผิดพลาด. ให้ผู้ใช้ copy-paste หนึ่งชุดต่อ operation. ชื่อ script เป็นมาตรฐาน deliverable ไม่ใช่คำรับรองว่ามี script พร้อมใช้ในทุก repo; ทำเฉพาะที่จำเป็นกับระบบจริง.
## Migration
1. ยืนยัน source/version ที่ใช้งานจริง, dependency, DB/schema และ baseline workflow; รักษา UX/UI, SQL, business logic เดิมถ้าใช้ได้.
2. Backup และทดสอบ restore; เตรียมเครื่องใหม่ด้วย runtime/config ที่ตรงกัน.
3. ทดสอบด้วยฐานทดสอบและบัญชีที่ไม่มีสิทธิ์ production; ตรวจ login/read/write ตามงานจริง.
4. นัด cutover; หยุด writer เดิมก่อนเปิด writer ใหม่; ยืนยัน DB target, URL, TLS, permissions และ core workflow.
5. หากไม่ผ่าน ให้หยุด writer ใหม่ก่อนย้อนกลับ; ประเมินข้อมูลที่เขียนหลัง cutover ก่อน rollback. ไม่ทับข้อมูลโดยพลการ.
## Acceptance
ติดตั้งใหม่และ restart ได้, update ไม่ทำ config/data หาย, backup/restore ทดสอบได้, ย้ายเครื่องแล้ว core workflow ผ่าน, ไม่กระทบระบบอื่น. รายงานสิ่งที่ทดสอบจริงและสิ่งที่ยังไม่ทดสอบ. ไม่บังคับ CI/OS ที่ไม่ได้ใช้งาน.

## V1.3 — Easy Deployment Kit
Follow [Easy Deployment Kit V1.3](EASY_DEPLOYMENT_KIT_STANDARD.md): six BAT launchers with reviewed PowerShell, approved exact commit, verified backup, tested in-place update instead of mandatory folder swap, runtime and HTTPS health checks, app-only rollback. Web updater optional. Preserve DB target and safety flags; verify on actual Windows test environment before production.
