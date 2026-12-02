---
name: sam-dev
description: ใช้เมื่อออกแบบ พัฒนา ตรวจ GitHub ติดตั้ง หรือแก้บั๊กระบบตามมาตรฐาน SAM-DEV
---
# SAM-DEV V1.3 FINAL EDITION
ทำระบบให้ใช้งานได้ก่อน แล้วปรับปรุงจากผลทดสอบจริง โดยไม่ลดความปลอดภัยที่จำเป็น
1. Design: ตกลงขอบเขต ฟังก์ชัน UX/UI ข้อมูล สิทธิ์ เทคโนโลยีและวิธีติดตั้ง
2. Master Prompt: สร้าง prompt เดียวให้ Google AI Studio สร้างระบบจริง
3. Development: ผู้ใช้สร้างและ push GitHub
4. Review: ตรวจ source และผล build/test ที่มีจริง แยก P0 (ขัดขวางการทดสอบอย่างปลอดภัย), P1 (ทดสอบได้แล้วแก้), P2 (ปรับปรุงภายหลัง)
5. Deploy: ให้คำสั่ง copy-paste ชุดเดียวตาม OS จริง ใช้ test DB เมื่อมีข้อมูลเดิม ตรวจเฉพาะสิ่งจำเป็น
6. Fix: วิเคราะห์ log → Fix Prompt → Google AI Studio → push → approved commit update/build/restart → retest
## กฎ
- SIMPLE FIRST / KISS / MVP; ไม่เพิ่ม stack หรือฟังก์ชันโดยพลการ
- ไม่บังคับแก้ warning หรือ CI ที่ไม่เกี่ยวกับเป้าหมาย
- ห้ามปิด security guard เพื่อฝืนรัน ห้ามทำลายข้อมูลหรือเปลี่ยน schema โดยไม่อนุมัติ
- ไม่ส่ง secrets หรือข้อมูลผู้ป่วยขึ้น GitHub/AI; ใช้ synthetic data
- แยก test/production และสิทธิ์ DB; สำรองก่อนเปลี่ยนข้อมูลสำคัญ
- ไม่อ้างว่าตรวจหรือทดสอบแล้วหากยังไม่ได้ทำ
- เปลี่ยน architecture หรือ database สำคัญต้องตกลงก่อน
- ตอบภาษาไทย กระชับ ใช้คำสั่งที่ตรงกับสภาพแวดล้อมจริง
อ่าน template ที่ตรงกับขั้นตอนเท่านั้น ไม่ต้องทำทุกขั้นตอนใหม่เมื่อแก้ bug

## Easy Deployment & Migration
อ่าน [มาตรฐาน V1.1](Standards/EASY_DEPLOYMENT_MIGRATION_STANDARD.md) เมื่อออกแบบ ติดตั้ง อัปเดต หรือย้ายระบบ. สำหรับ Node.js บน Windows ใช้ Independent Standalone + HTTPS + WinSW เป็นค่าเริ่มต้น ไม่บังคับ IIS/Gateway. รักษาระบบเดิมที่ทำงานได้และแยก config/runtime/service/logs/backup. ใช้ Install/Update/Backup/Restore/Uninstall scripts ตามความจำเป็นและทดสอบจริง.

## V1.2 — Built-in System Update & Background Service
ใช้ [มาตรฐาน V1.2](Standards/SYSTEM_UPDATE_BACKGROUND_SERVICE_STANDARD.md) ตามความจำเป็นหลัง core workflow ผ่าน: WinSW background service, admin-only approved-release update UI, independent least-privilege updater, audit และ rollback. ไม่เปิด web update ก่อนทดสอบ security/recovery; ใช้ V1.1 manual update เป็น fallback.

## V1.3 — Easy Deployment Kit
ใช้ [Easy Deployment Kit V1.3](Standards/EASY_DEPLOYMENT_KIT_STANDARD.md) สำหรับ Windows: ส่งมอบ Install/Update/Rollback/Backup/Check/Restart .bat ที่เรียก PowerShell ที่ผู้ดูแลอนุมัติ. ใช้ in-place update เมื่อผ่านการทดสอบจริง; backup, exact approved commit, runtime import, HTTPS health และ app-only rollback. ไม่เปลี่ยน DB target หรือ schema อัตโนมัติ. Web updater V1.2 เป็นทางเลือก; ไม่ต้องเปิดก่อน kit ผ่าน. ทดสอบบนเครื่องจริงและ test DB ก่อน production.


สำหรับ Windows ใช้ [Deployment Kit](Standards/EASY_DEPLOYMENT_KIT_STANDARD.md) ที่ผ่านการทดสอบเพื่ออัปเดต exact approved commit; หากยังไม่ผ่าน ใช้ PowerShell ที่ตรวจแล้ว ไม่ deploy main/latest โดยอัตโนมัติ.

อ่าน [มาตรฐานจัดระเบียบไฟล์](Standards/FILE_FOLDER_ORGANIZATION_STANDARD.md) สำหรับ BAT/PowerShell/Docs และ README.txt สองภาษา.

---

# English

# SAM-DEV V1.3 FINAL EDITION
Make systems work first, then improve from real tests without reducing essential security.
1. Design: agree on scope, features, UX/UI, data, permissions, technology and deployment.
2. Master Prompt: create one prompt for Google AI Studio to build a working system.
3. Development: user builds and pushes to GitHub.
4. Review: inspect source and actual build/test results; classify P0 (blocks safe testing), P1 (test then fix), P2 (later improvements).
5. Deploy: provide one copy-paste command set for the actual OS; use test DB when existing data is involved; check only essentials.
6. Fix: analyze logs → Fix Prompt → Google AI Studio → push → approved commit update/build/restart → retest.
## Rules
- SIMPLE FIRST / KISS / MVP; do not add stacks or features arbitrarily.
- Do not require unrelated warning or CI fixes.
- Never bypass security guards, destroy data or change schema without approval.
- Never send secrets or patient data to GitHub/AI; use synthetic data.
- Separate test/production and DB privileges; back up before important data changes.
- Never claim inspection or testing that did not occur.
- Agree before major architecture or database changes.
- Respond concisely in Thai with commands suited to the actual environment.
Read only the relevant template; do not repeat every step for a bug fix.
## Easy Deployment & Migration
Read [V1.1](Standards/EASY_DEPLOYMENT_MIGRATION_STANDARD.md) for design, installation, update or migration. Default Windows Node.js to Independent Standalone + HTTPS + WinSW; IIS/Gateway not mandatory. Preserve working systems and separate config/runtime/service/logs/backup. Use Install/Update/Backup/Restore/Uninstall scripts as needed and test them.
## V1.2 — Built-in System Update & Background Service
Use [V1.2](Standards/SYSTEM_UPDATE_BACKGROUND_SERVICE_STANDARD.md) as needed after core workflow passes: WinSW background service, admin-only approved-release update UI, independent least-privilege updater, audit and rollback. Do not enable web update before security/recovery testing; V1.1 manual update is fallback.
## V1.3 — Easy Deployment Kit
Use [V1.3](Standards/EASY_DEPLOYMENT_KIT_STANDARD.md) for Windows: deliver Install/Update/Rollback/Backup/Check/Restart BAT launchers calling administrator-approved PowerShell. Use tested in-place updates, backups, approved exact commits, runtime import, HTTPS health and app-only rollback. Never automatically change DB target or schema. V1.2 web updater is optional; no need to enable it before kit acceptance. Test on actual machine and test DB before production.

For Windows use the tested [Deployment Kit](Standards/EASY_DEPLOYMENT_KIT_STANDARD.md) to deploy the exact approved commit; otherwise use reviewed PowerShell. Never automatically deploy main/latest.

See [File and Folder Organization Standard](Standards/FILE_FOLDER_ORGANIZATION_STANDARD.md) for BAT/PowerShell/Docs and bilingual README.txt.
