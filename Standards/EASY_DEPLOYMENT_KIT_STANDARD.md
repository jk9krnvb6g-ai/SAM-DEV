# SAM-DEV V1.3 — Easy Deployment Kit
## เป้าหมาย
ผู้ดูแล Windows ติดตั้ง อัปเดต ย้อนกลับ สำรอง ตรวจสอบ และ restart ได้ด้วยการดับเบิลคลิก ไม่ต้องขอคำสั่งใหม่ทุกครั้ง. ใช้กับระบบใหม่และทยอยเพิ่มในระบบเดิมโดยไม่รื้อระบบที่ใช้งานได้. V1.1/V1.2 และ workflow 6 ขั้นยังคงอยู่; web updater เป็นทางเลือกหลังทดสอบจริง.
## สิ่งที่ต้องส่งมอบ
เก็บ source ใน GitHub ของแต่ละระบบ; ติดตั้งชุดคำสั่งที่ผู้ดูแลอนุมัติไว้ภายนอก App เช่น D:\WebApps\<App>\Tools โดยจำกัด ACL ให้ OS administrators แก้ไขได้เท่านั้น. ไม่รัน script ที่เพิ่งดาวน์โหลดโดยอัตโนมัติด้วยสิทธิ์ admin.
| Launcher | PowerShell | หน้าที่ |
|---|---|---|
| Install_<App>.bat | Install.ps1 | ติดตั้งครั้งแรก |
| Update_<App>.bat | Update.ps1 | อัปเดต release ที่อนุมัติ |
| Rollback_<App>.bat | Rollback.ps1 | เลือก known-good backup |
| Backup_<App>.bat | Backup.ps1 | สำรอง app/config/version |
| Check_<App>.bat | Check.ps1 | ตรวจสถานะ read-only |
| Restart_<App>.bat | Restart.ps1 | restart เฉพาะ service |
ใช้ relative path จากตำแหน่ง launcher, quote paths, ส่ง exit code จริง, แสดงผลภาษาไทยหรือข้อความเข้าใจง่ายและ pause ให้เห็นผล. ขอสิทธิ์ admin เฉพาะ operation ที่จำเป็น; ไม่เปลี่ยน execution policy ทั้งเครื่อง. ใช้ script ร่วมที่มีอยู่แล้วเมื่อเหมาะสม ไม่สร้าง logic ซ้ำ. Restore/Uninstall ของ V1.1 ยังคงใช้ตามความจำเป็น.
## ข้อกำหนดความปลอดภัยร่วม
- ระบุ app root, service, pinned runtime, port, canonical config, DB target, backup root และ repo ที่อนุญาต. ตรวจเครื่อง/สิทธิ์/พื้นที่/port ตาม operation; แสดง TEST/PRODUCTION ชัดเจน. ไม่เปลี่ยน DB target, credentials, certificates หรือ security flags โดยอัตโนมัติ.
- ใช้ operation lock ที่ผู้ดูแลควบคุมเพื่อกัน install/update/rollback/restart ซ้อนกัน. ตรวจ input และ path; ไม่รับ arbitrary command หรือ URL. ไม่เผย secrets ใน log, console หรือ GitHub.
- Install/Update/Rollback ต้องแสดงแผนและขอ confirmation ก่อน downtime; exit nonzero เมื่อไม่สำเร็จ. ตรวจ native process exit code (Git/npm stderr อาจเป็น progress/warning ใน Windows PowerShell).
- Runtime/service/config/logs/backup แยกตามระบบ; service ใช้ least privilege. ไม่แก้ service หรือ global runtime ของระบบอื่น.
## ติดตั้ง
ตรวจ prerequisite, repo/approved immutable commit, lockfile, runtime, DB identity/permissions, TLS, port; ไม่ทับ installation เดิม. ตั้ง config โดยผู้ดูแล ไม่เก็บ secrets ใน repo. ใช้ test DB แยกสิทธิ์จาก production. Build, import/runtime smoke, ตรวจ schema แบบ read-only, ลง service/autostart และ health. รันซ้ำอย่างปลอดภัย; ไม่ seed/reset/migrate DB อัตโนมัติ.
## อัปเดต
1. Fetch จาก repo ที่กำหนด, แสดง current/target commit และ changelog. ผู้ดูแลเลือกและอนุมัติ exact commit ที่ตรวจแล้ว; ไม่ auto approve main/latest. ตรวจ working tree และ health เดิม; ไม่ reset local changes.
2. สำรอง app/config/version ก่อนเปลี่ยน; ตรวจ backup Git/manifest/checksum และ runtime import. จำกัด ACL และพื้นที่; เก็บ known-good backup ไม่ลบอัตโนมัติระหว่าง update.
3. ใช้ in-place update เป็นค่าเริ่มต้นสำหรับ Windows Node.js เมื่อผ่านการทดสอบจริง: นัด downtime, stop เฉพาะ service, checkout exact commit, npm ci จาก lockfile ด้วย pinned runtime (รวม dev dependencies หากจำเป็นต่อ runtime/build), lint/build, ตรวจ frontend assets และ runtime import เช่น node --import tsx -e "console.log('PASS')" ตาม stack. ตรวจสิทธิ์ service account ถึงไฟล์จริง ไม่แก้ ACL แบบกว้างเกินจำเป็น. ไม่ย้าย node_modules/.git ข้ามตำแหน่งโดยไม่ทดสอบความสมบูรณ์และสิทธิ์.
4. Staging build เป็นทางเลือกเพื่อลด downtime หากพิสูจน์ว่า activation และ rollback ใช้งานได้จริง; ไม่บังคับ folder swap. ขั้นตอนนี้เป็นข้อยกเว้นต่อ staging default ใน V1.1.
5. รักษา canonical config และแก้เฉพาะ version metadata ให้ตรง actual commit. Start service; ตรวจ HTTPS ด้วย certificate ที่เชื่อถือ, retry แบบมีขอบเขต, health/DB/schema/frontend/actual commit. ไม่ใช้ TLS bypass เป็นเกณฑ์ผ่าน. แสดง UPDATE SUCCESS เมื่อผ่านจริงเท่านั้น.
6. หากล้มเหลวหลังเริ่มเปลี่ยน app ให้กู้ known-good app/config ตามแผนที่ทดสอบแล้ว, ตรวจ health อีกครั้ง; เก็บ failed release/log. หากกู้ไม่ผ่าน หยุดและแจ้งผู้ดูแลอย่างชัดเจน. ห้าม rollback DB หรือทับข้อมูลใหม่อัตโนมัติ.
## ย้อนกลับ
แสดง backup ที่ตรวจสอบได้พร้อมวันที่/commit/DB target; เลือกและยืนยัน. ตรวจ compatibility กับ DB ปัจจุบันและ config ก่อนหยุด service. สำรองสถานะปัจจุบันก่อนย้อนกลับ. Restore เฉพาะ application และ metadata; config เก่าคืนเฉพาะค่าที่ตรวจว่าเหมาะสมและไม่เปลี่ยน DB target/secrets/TLS โดยพลการ. ตรวจ runtime, service, HTTPS health และ actual commit. ไม่ restore DB อัตโนมัติ.
## สำรอง / ตรวจสอบ / เริ่มบริการใหม่
Backup: เก็บ app/config/commit/manifest และตรวจ restore/import ได้; จำกัดสิทธิ์และปกป้อง secrets; DB backup เป็นงานแยกที่อนุมัติและ consistent ตาม V1.1. Check: read-only แสดง service/port/HTTPS/DB target/health/actual commit และ error ล่าสุด ไม่เผย secrets. Restart: ยืนยัน downtime, restart เฉพาะ service เป้าหมายและตรวจ health; ไม่ update หรือแก้ DB.
## เกณฑ์ยอมรับ
ทดสอบบน Windows และฐานทดสอบแยกจริง: clean install, rerun install ไม่ทับ config, update สำเร็จ, update failure แล้ว rollback, manual rollback, backup verification, check read-only, restart, reboot/autostart, concurrent operation rejection, invalid/unapproved commit rejection, config/DB target ไม่เปลี่ยน, ระบบอื่นไม่กระทบ. ทดสอบสิทธิ์ service account และ TLS จริง; แยกผล mocked/CI ออกจากผล server. หากยังไม่ผ่าน ให้ใช้วิธี manual ที่พิสูจน์แล้ว. ไม่อ้างว่าชุด BAT พร้อมใช้งานเพียงเพราะมีเอกสารมาตรฐาน.
## บทเรียน Procurement
2026-12-02: staging folder swap ทำให้ Git/tsx ใช้งานไม่ได้ (สาเหตุระดับไฟล์/ACL ยังไม่ยืนยัน); rollback กลับ 02d4296 สำเร็จ และ in-place update ไป 6014cfb ผ่าน TSX import, build, WinSW, HTTPS readiness, test DB. เป็นหลักฐานเฉพาะ deployment นี้ ไม่ใช่การรับรองทุกระบบ. ไม่จำเป็นต้องแก้ application business logic เพื่อสร้าง kit.


แยก build/dependency scripts ด้วยบัญชีสิทธิ์ต่ำจากงาน privileged ตาม Deployment Template; ไม่รัน dependency scripts เป็น Administrator/SYSTEM.

---

# English

# SAM-DEV V1.3 — Easy Deployment Kit
## Goal
Windows administrators can install, update, roll back, back up, check and restart by double-clicking without requesting new commands each time. Apply to new systems and gradually to existing ones without dismantling working systems. V1.1/V1.2 and six-step workflow remain; web updater is optional after actual testing.
## Deliverables
Store source in each system's GitHub repo; install administrator-approved tools outside App, e.g. D:\WebApps\<App>\Tools, with ACL allowing only OS administrators to modify them. Never automatically execute newly downloaded scripts as admin.
| Launcher | PowerShell | Purpose |
|---|---|---|
| Install_<App>.bat | Install.ps1 | First installation |
| Update_<App>.bat | Update.ps1 | Approved release update |
| Rollback_<App>.bat | Rollback.ps1 | Select known-good backup |
| Backup_<App>.bat | Backup.ps1 | App/config/version backup |
| Check_<App>.bat | Check.ps1 | Read-only status |
| Restart_<App>.bat | Restart.ps1 | Restart only target service |
Use paths relative to launcher, quote paths, propagate actual exit code, display Thai or understandable messages and pause to show result. Request admin privileges only where needed; do not change machine-wide execution policy. Reuse existing shared scripts where appropriate; avoid duplicate logic. V1.1 Restore/Uninstall remain as needed.
## Common safeguards
- Specify app root, service, pinned runtime, port, canonical config, DB target, backup root and allowed repo. Check machine/permissions/space/port as relevant; clearly display TEST/PRODUCTION. Never automatically change DB target, credentials, certificates or security flags.
- Use administrator-controlled operation lock against concurrent install/update/rollback/restart. Validate inputs and paths; reject arbitrary commands or URLs. Never expose secrets in logs, console or GitHub.
- Install/Update/Rollback show plan and request confirmation before downtime; nonzero exit on failure. Check native process exit codes (Git/npm stderr may be progress/warnings in Windows PowerShell).
- Isolate runtime/service/config/logs/backup per system; least-privilege service. Do not modify other services or global runtime.
## Install
Check prerequisites, repo/approved immutable commit, lockfile, runtime, DB identity/permissions, TLS and port; do not overwrite existing installation. Administrator configures settings; no secrets in repo. Use test DB with privileges separate from production. Build, import/runtime smoke, read-only schema check, service/autostart and health. Safe rerun; no automatic seed/reset/migrate.
## Update
1. Fetch configured repo, show current/target commit and changelog. Administrator selects and approves reviewed exact commit; never auto-approve main/latest. Check working tree and existing health; never reset local changes.
2. Back up app/config/version before changes; verify backup Git/manifest/checksum and runtime import. Restrict ACL and storage; retain known-good backup without automatic deletion during update.
3. Default to in-place update for Windows Node.js when actually tested: schedule downtime, stop only target service, checkout exact commit, npm ci from lockfile using pinned runtime (include dev dependencies if runtime/build needs them), lint/build, verify frontend assets and runtime import, e.g. node --import tsx -e "console.log('PASS')" as appropriate. Verify service account access to actual files; avoid excessive ACL changes. Do not move node_modules/.git across locations without verifying integrity and permissions.
4. Staging build is optional to reduce downtime when activation and rollback are proven; folder swap is not mandatory. This is an exception to V1.1 staging default.
5. Preserve canonical config and change only version metadata to actual commit. Start service; verify HTTPS with trusted certificate, bounded retries, health/DB/schema/frontend/actual commit. TLS bypass is not acceptance. Report UPDATE SUCCESS only on actual success.
6. On failure after app changes, restore known-good app/config using tested plan, recheck health and retain failed release/logs. If recovery fails, stop and clearly notify administrator. Never automatically roll back DB or overwrite new data.
## Rollback
List verified backups with date/commit/DB target; select and confirm. Check compatibility with current DB and config before stopping service. Back up current state before rollback. Restore only application and metadata; restore old config only where verified appropriate without arbitrarily changing DB target/secrets/TLS. Verify runtime, service, HTTPS health and actual commit. No automatic DB restore.
## Backup / Check / Restart
Backup: retain app/config/commit/manifest and verify restore/import; restrict permissions and protect secrets. DB backup is separately approved and consistent per V1.1. Check: read-only service/port/HTTPS/DB target/health/actual commit and latest errors without secrets. Restart: confirm downtime, restart only target service and verify health; no update or DB changes.
## Acceptance
Test on actual Windows with isolated test DB: clean install, rerun preserving config, successful update, failed update with rollback, manual rollback, backup verification, read-only check, restart, reboot/autostart, concurrent operation rejection, invalid/unapproved commit rejection, unchanged config/DB target and unaffected other systems. Test actual service account permissions and TLS; distinguish mock/CI from server results. If not passed, use proven manual method. Documentation alone does not establish BAT readiness.
## Procurement lessons
2026-12-02: staging folder swap caused Git/tsx failures (file/ACL root cause unconfirmed); rollback to 02d4296 succeeded and in-place update to 6014cfb passed TSX import, build, WinSW, HTTPS readiness and test DB checks. Evidence applies only to this deployment, not all systems. No application business logic changes are needed to create the kit.

Separate low-privilege build/dependency scripts from privileged operations per Deployment Template; never run dependency scripts as Administrator/SYSTEM.
