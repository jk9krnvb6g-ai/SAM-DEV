# ประวัติการเปลี่ยนแปลง
## 1.3.0 — Final Edition
- จัดกลุ่มเอกสาร เพิ่ม README.txt สองภาษา และปรับข้อกำหนดให้สอดคล้องกัน.
- ชุดติดตั้งง่าย: BAT หกไฟล์, PowerShell ที่ตรวจแล้ว, backup ที่ตรวจสอบได้, commit ที่อนุมัติ, in-place update ที่ทดสอบแล้ว และ rollback เฉพาะ App.
- Web updater เป็นทางเลือก ต้องทดสอบการยอมรับบน Windows.
## 1.2.0
- อัปเดต release ที่อนุมัติเฉพาะผู้ดูแลผ่านระบบ และ updater เบื้องหลังแยกอิสระ.
- Windows Service เริ่มอัตโนมัติ/กู้คืน, audit และ rollback ปลอดภัย.
- ใช้ตามความจำเป็นหลังงานหลักผ่าน คง V1.1 และ workflow หกขั้น.
## 1.1.0
- มาตรฐานติดตั้งและย้ายระบบง่าย.
- Independent Standalone เป็นค่าเริ่มต้นสำหรับ Windows Node.js พร้อมโครงสร้างและข้อกำหนด script.
- อัปเดต สำรอง กู้คืน cutover และ rollback ปลอดภัย รักษาระบบและข้อมูลเดิม.
- ปรับ skill และ template คง workflow หกขั้น.
## 1.0.0
- กระบวนการ SAM-DEV หกขั้นฉบับแรก.
- SIMPLE FIRST, MVP, ติดตั้งแบบวนซ้ำและแก้บั๊กเฉพาะจุด.
- ตรวจ P0/P1/P2 และความปลอดภัยข้อมูลโรงพยาบาลที่จำเป็น.

---

# English

# Changelog
## 1.3.0 — Final Edition
- Organize documents, add bilingual README.txt and align requirements.
- Easy Deployment Kit: six BAT launchers, reviewed PowerShell, verified backups, approved commits, tested in-place updates and app-only rollback.
- Web updater optional; Windows acceptance required.

## 1.2.0
- Built-in admin-only approved release updates and independent background updater.
- Windows service autostart/recovery, audit and safe rollback.
- Optional after core workflow passes; V1.1 and six-step workflow retained.

## 1.1.0
- Easy Deployment & Migration Standard.
- Independent Standalone default for Windows Node.js, standardized layout and script contracts.
- Safe update, backup, restore, cutover and rollback; preserve existing systems and data.
- Updated skill and templates; six-step workflow retained.

## 1.0.0
- Initial six-step SAM-DEV workflow.
- SIMPLE FIRST, MVP, iterative deployment and targeted bug fixes.
- P0/P1/P2 review and essential hospital data safety.
