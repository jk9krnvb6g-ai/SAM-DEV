# SAM-DEV V1.3 — มาตรฐานจัดระเบียบไฟล์
## ภาษาไทย
ระบบ Windows ใหม่ให้จัดกลุ่มตามหน้าที่ โดยไม่บังคับย้าย source ของระบบเดิมที่ทำงานได้:
```
Project/
  BAT/
  PowerShell/
  Docs/
  App/ (หรือโครงสร้าง source เดิม)
  Config/ (ตัวอย่าง config เท่านั้นใน Git)
  README.md
  README.txt
```
BAT: Install, Update, Rollback, Backup, Check, Restart ตามมาตรฐาน kit; PowerShell: script คู่กัน และ Restore/Uninstall ตามจำเป็น. Docs: คู่มือติดตั้ง อัปเดต ย้อนกลับ ผู้ใช้ และ changelog ตามความจำเป็น. ทุกกลุ่มมี README.txt แบบ UTF-8 ภาษาไทยก่อนอังกฤษ อธิบายชื่อไฟล์ หน้าที่ วิธีใช้ สิทธิ์ ผลกระทบ และข้อควรระวังที่เกี่ยวข้อง. ไม่สร้างไฟล์เปล่าหรือคู่มือซ้ำโดยไม่จำเป็น.
บนเครื่องจริงเก็บ BAT/PowerShell ที่อนุมัติไว้ใต้ Tools ภายนอก App เช่น D:\WebApps\<App>\Tools\BAT และ Tools\PowerShell; ACL จำกัดผู้แก้ไขเป็น OS admin. BAT เรียก script ด้วย path จากตำแหน่งตัวเอง เช่น "%~dp0..\PowerShell\Update.ps1" โดย quote path และส่ง exit code จริง. ห้ามรัน script ใหม่จาก Git โดยอัตโนมัติด้วยสิทธิ์สูง. Config จริง/secrets/certs/backup อยู่นอก Git; ไม่เก็บข้อมูลผู้ป่วย.
ก่อนย้ายไฟล์ ตรวจ reference, package scripts, imports, service paths, working directory, links และ installer; ทดสอบบน TEST ก่อน production. ไม่ย้ายไฟล์ที่ใช้งานได้โดยพลการ. README.md และ SKILL.md ของ SAM-DEV อยู่ root; เอกสารจัดเป็น Standards, Templates, Workflow.
อ่าน [Deployment Kit](EASY_DEPLOYMENT_KIT_STANDARD.md) และ [Deployment Template](../Templates/DEPLOYMENT_TEMPLATE.md).

---

# English
## File and Folder Organization Standard
For new Windows projects group files by purpose: BAT/, PowerShell/, Docs/, App/ (or existing source layout), Config/ (examples only in Git), README.md and README.txt. Do not force relocation of working legacy source.
BAT contains Install, Update, Rollback, Backup, Check and Restart launchers per kit standard. PowerShell contains corresponding scripts and Restore/Uninstall as needed. Docs contains installation, update, rollback, user guides and changelog as needed. Each group has a UTF-8 README.txt, Thai first then English, explaining filenames, purpose, usage, privileges, impact and relevant cautions. Avoid empty files and unnecessary duplicate documentation.
On installed machines keep approved BAT/PowerShell under Tools outside App, e.g. D:\WebApps\<App>\Tools\BAT and Tools\PowerShell; restrict modification ACL to OS administrators. Launchers resolve scripts relative to themselves, e.g. "%~dp0..\PowerShell\Update.ps1", quote paths and propagate real exit codes. Never automatically execute new Git scripts with elevated privileges. Keep real config/secrets/certs/backups outside Git; no patient data.
Before moving files check references, package scripts, imports, service paths, working directory, links and installers; test in TEST before production. Do not arbitrarily move working files. SAM-DEV README.md and SKILL.md remain at root; group documents in Standards, Templates and Workflow.
See [Deployment Kit](EASY_DEPLOYMENT_KIT_STANDARD.md) and [Deployment Template](../Templates/DEPLOYMENT_TEMPLATE.md).
