# SAM-DEV V1.3 — แม่แบบการติดตั้งและดูแลระบบ (Deployment Template)

## 1. ข้อมูลก่อนติดตั้ง
บันทึก OS/เครื่องเป้าหมาย, GitHub repository และ commit ที่อนุมัติ, app root, runtime/version, port, service/account, canonical config, TLS certificate, DB host/name/environment และ backup root ตามสภาพจริง. ตรวจ prerequisite, พื้นที่, port, สิทธิ์ และ DB identity; แยกบัญชี TEST จาก PRODUCTION. ห้ามเปิดเผย secrets ใน GitHub หรือ log.

## 2. ติดตั้งครั้งแรก
- Windows Node.js ใช้ Independent Standalone + HTTPS + WinSW เป็นค่าเริ่มต้น ไม่บังคับ IIS/ARR/Gateway.
- ใช้ commit ที่ผ่านการตรวจและอนุมัติ ตรวจ installation เดิมก่อนเขียนไฟล์; ไม่ทับ config, secrets หรือ certificate ที่ใช้งานได้.
- ใช้ runtime ที่กำหนดเวอร์ชันและ dependencies จาก lockfile; build ด้วยบัญชีสิทธิ์ต่ำ ไม่รัน dependency scripts ด้วยสิทธิ์ Administrator/SYSTEM.
- ตรวจ build, runtime import, DB/schema แบบ read-only และทดสอบ core workflow ด้วยฐาน TEST ก่อนเปิด service/autostart; จำกัด firewall ตามความจำเป็น.
- ไม่ปิด safety guard เพื่อฝืนรัน; ไม่ seed/reset/migrate ฐานข้อมูลจริงอัตโนมัติ.

## 3. ชุดคำสั่งดูแลระบบ Windows
เมื่อผ่านการทดสอบ ให้ใช้ BAT เป็นช่องทางหลัก โดยเรียก PowerShell ที่ผ่านการตรวจและอนุมัติไว้ภายนอก App ตาม [มาตรฐาน V1.3](../Standards/EASY_DEPLOYMENT_KIT_STANDARD.md).
| ไฟล์ BAT | PowerShell | หน้าที่ |
|---|---|---|
| Install_<App>.bat | Install.ps1 | ติดตั้งครั้งแรก |
| Update_<App>.bat | Update.ps1 | อัปเดต commit ที่อนุมัติ |
| Rollback_<App>.bat | Rollback.ps1 | ย้อนกลับ Application |
| Backup_<App>.bat | Backup.ps1 | สำรอง App/Config/Version |
| Check_<App>.bat | Check.ps1 | ตรวจสถานะโดยไม่แก้ข้อมูล |
| Restart_<App>.bat | Restart.ps1 | Restart เฉพาะ service เป้าหมาย |
Restore.ps1 และ Uninstall.ps1 ยังคงใช้ตามความจำเป็น. หาก kit ยังไม่ผ่านการทดสอบ ใช้ PowerShell แบบ copy-paste หนึ่งชุดต่อ operation ที่ตรงกับเครื่องจริง.

## 4. อัปเดตระบบ
1. ตรวจ health เดิม, working tree, service, DB target, พื้นที่และ operation lock. Fetch จาก repo ที่กำหนด แสดง current/target commit และ changelog; ผู้ดูแลยืนยัน exact commit ที่ตรวจและอนุมัติแล้ว ไม่ถือว่า main/latest ผ่านการอนุมัติอัตโนมัติ.
2. สำรอง App/Config/Version และตรวจความสมบูรณ์รวมถึง runtime import ก่อนเปลี่ยนระบบ. แจ้ง downtime และขอ confirmation.
3. ตัวอย่างคำสั่ง Git (เป็นส่วนหนึ่งของขั้นตอน ไม่ใช่ script อัปเดตครบชุด):
```powershell
git fetch origin
# หลังตรวจและอนุมัติ SHA จริง สำรองข้อมูล และหยุด service ตามแผนแล้ว
git checkout --detach $ApprovedCommit
```
ตรวจว่า SHA เป็น commit ที่อนุมัติจาก repo ที่กำหนด และตรวจ HEAD จริงหลัง checkout; ไม่ reset local changes หรือใช้ git pull เพื่อดึงโค้ดที่ยังไม่อนุมัติ. ตรวจ exit code ของ native command ไม่ถือว่า stderr ทุกข้อความคือ failure.
4. สำหรับ Windows Node.js ใช้ In-place Update เมื่อพิสูจน์แล้วว่าเหมาะกับระบบ: หยุดเฉพาะ service เป้าหมายก่อนแก้ App, checkout, install จาก lockfile/lint/build ด้วยสิทธิ์ต่ำ, ตรวจ runtime import, assets และสิทธิ์ service account. แยกงาน privileged เช่น stop/start และ activation ออกจาก build. Staging ก่อน downtime เป็นทางเลือกเมื่อทดสอบ activation/rollback แล้ว ไม่บังคับ folder swap.
5. รักษา canonical config และ DB target/safety flags; แก้เฉพาะ version metadata ให้ตรง commit จริง. Start service แล้วตรวจ HTTPS ด้วย certificate ที่เชื่อถือ, health, DB/schema, frontend และ running version; ไม่ใช้ TLS bypass เป็นเกณฑ์ผ่าน. แสดง UPDATE SUCCESS เมื่อผ่านจริงเท่านั้น.
6. ถ้าล้มเหลวหลังแก้ App ให้ rollback Application ไป known-good backup ตามแผนที่ทดสอบแล้ว ตรวจ health ซ้ำ เก็บ log และ failed release. หาก rollback ไม่ผ่านให้หยุดและแจ้งผู้ดูแล. ไม่ rollback DB หรือทับข้อมูลใหม่โดยอัตโนมัติ.

## 5. ย้อนกลับ สำรอง และย้ายระบบ
เลือก backup ที่ตรวจสอบได้ แสดงวันที่/commit/DB target ตรวจ compatibility กับฐานปัจจุบัน สำรองสถานะปัจจุบันและยืนยันก่อน rollback. คืนเฉพาะ App/metadata และค่า config ที่ตรวจแล้ว; ไม่เปลี่ยน DB target/secrets/TLS โดยพลการ. จำกัด ACL และปกป้อง backup ที่มี secrets.
DB backup/restore เป็นงานแยกที่ผู้ดูแลอนุมัติและทดสอบกู้คืนแล้ว. การย้ายระบบต้องทดสอบ credential แยกและ core workflow; หยุด writer เดิมก่อน cutover และประเมินข้อมูลใหม่ก่อนย้อนกลับ. ห้าม restore ทับ production อัตโนมัติ. อ่าน [มาตรฐาน V1.1](../Standards/EASY_DEPLOYMENT_MIGRATION_STANDARD.md).

## 6. อัปเดตผ่านหน้าเว็บ (ทางเลือก)
ใช้ [มาตรฐาน V1.2](../Standards/SYSTEM_UPDATE_BACKGROUND_SERVICE_STANDARD.md) เมื่อจำเป็นหลัง core workflow ผ่าน: admin-only approved release, independent least-privilege updater, audit และ rollback. ไม่เปิด web updater ก่อนทดสอบ security/recovery จริง; ใช้ BAT/PowerShell ที่ผ่านการทดสอบเป็น fallback.

## 7. เกณฑ์ส่งมอบ
ตรวจ install/rerun, update, failure/rollback, backup verification, check read-only, restart/reboot/autostart, concurrent operation rejection และ unapproved commit rejection บน Windows และฐาน TEST จริงตามมาตรฐาน V1.3. ยืนยันว่า config/DB target ไม่เปลี่ยนและไม่กระทบระบบอื่น. รายงาน commit, ผลทดสอบจริง, log ที่ไม่เผย secrets, ข้อจำกัดและวิธีกู้คืน. แยกผล CI/mock ออกจากผลเครื่องจริง. ไม่กล่าวว่าพร้อม production เพียงเพราะ build ผ่าน.


---

# English

# SAM-DEV V1.3 — Deployment Template
## 1. Pre-deployment information
Record actual OS/target machine, GitHub repo and approved commit, app root, runtime/version, port, service/account, canonical config, TLS certificate, DB host/name/environment and backup root. Check prerequisites, space, port, permissions and DB identity; separate TEST and PRODUCTION accounts. Never expose secrets in GitHub or logs.
## 2. First installation
- Default Windows Node.js to Independent Standalone + HTTPS + WinSW; IIS/ARR/Gateway not mandatory.
- Use reviewed approved commit; inspect existing installation before writing; preserve working config, secrets and certificates.
- Use pinned runtime and lockfile dependencies; build under low privilege, never run dependency scripts as Administrator/SYSTEM.
- Verify build, runtime import, read-only DB/schema checks and core workflow with TEST DB before service/autostart; restrict firewall as needed.
- Never bypass safety guards or automatically seed/reset/migrate production DB.
## 3. Windows maintenance kit
After acceptance, use BAT as the primary interface, invoking reviewed administrator-approved PowerShell outside App per [V1.3](../Standards/EASY_DEPLOYMENT_KIT_STANDARD.md).
| BAT | PowerShell | Purpose |
|---|---|---|
| Install_<App>.bat | Install.ps1 | First installation |
| Update_<App>.bat | Update.ps1 | Update to approved commit |
| Rollback_<App>.bat | Rollback.ps1 | Application rollback |
| Backup_<App>.bat | Backup.ps1 | App/Config/Version backup |
| Check_<App>.bat | Check.ps1 | Read-only status |
| Restart_<App>.bat | Restart.ps1 | Restart only target service |
Restore.ps1 and Uninstall.ps1 remain available as needed. Until kit acceptance, use one tailored copy-paste PowerShell set per operation.
## 4. Update
1. Check existing health, working tree, service, DB target, space and operation lock. Fetch from configured repo, show current/target commit and changelog; administrator confirms reviewed approved exact commit. Main/latest is not automatically approved.
2. Back up App/Config/Version and verify integrity including runtime import before changes. Notify downtime and obtain confirmation.
3. Git example (part of workflow, not a complete update script):
```powershell
git fetch origin
# After reviewing/approving actual SHA, backing up and stopping service as planned
git checkout --detach $ApprovedCommit
```
Verify SHA is approved from configured repo and actual HEAD after checkout. Do not reset local changes or use git pull to deploy unapproved code. Check native exit codes; stderr alone does not imply failure.
4. For Windows Node.js use in-place update when proven suitable: stop only target service before modifying App, checkout, lockfile install/lint/build with low privilege, verify runtime import, assets and service account permissions. Separate privileged stop/start and activation from build. Pre-downtime staging is optional when activation/rollback are tested; folder swap is not mandatory.
5. Preserve canonical config and DB target/safety flags; update only version metadata to actual commit. Start service and verify trusted HTTPS, health, DB/schema, frontend and running version; TLS bypass is not acceptance. Report UPDATE SUCCESS only after actual success.
6. On failure after app changes, restore known-good application backup using tested recovery plan, recheck health and retain logs/failed release. If rollback fails, stop and notify administrator. Never automatically roll back DB or overwrite new data.
## 5. Rollback, backup and migration
Select verified backup, show date/commit/DB target, check current DB compatibility, back up current state and confirm before rollback. Restore only App/metadata and verified appropriate config; never arbitrarily change DB target/secrets/TLS. Restrict ACL and protect backups containing secrets.
DB backup/restore is separately approved and recovery-tested. Migration requires isolated credentials and core workflow testing; stop old writer before cutover and assess new data before rollback. Never automatically restore over production. See [V1.1](../Standards/EASY_DEPLOYMENT_MIGRATION_STANDARD.md).
## 6. Web update (optional)
Use [V1.2](../Standards/SYSTEM_UPDATE_BACKGROUND_SERVICE_STANDARD.md) as needed after core workflow passes: admin-only approved release, independent least-privilege updater, audit and rollback. Do not enable web updater before actual security/recovery testing; use tested BAT/PowerShell fallback.
## 7. Acceptance
Test install/rerun, update, failure/rollback, backup verification, read-only check, restart/reboot/autostart, concurrent operation rejection and unapproved commit rejection on actual Windows and TEST DB per V1.3. Verify config/DB target unchanged and other systems unaffected. Report commit, actual tests, sanitized logs, limitations and recovery method. Distinguish CI/mock results from actual machine tests. Build success alone does not establish production readiness.
