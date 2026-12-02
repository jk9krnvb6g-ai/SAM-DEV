# Development Workflow V1.3
| ขั้น | ผู้รับผิดชอบ | ผลลัพธ์ |
|---|---|---|
| 1 Design | ผู้ใช้ + ChatGPT | ขอบเขต ฟังก์ชัน UX/UI DB stack deployment ที่ตกลง |
| 2 Master Prompt | ChatGPT | prompt เดียวพร้อม acceptance criteria |
| 3 Development | Google AI Studio + ผู้ใช้ | source code และ GitHub commit |
| 4 Review | ChatGPT | ผลตรวจ P0/P1/P2 พร้อมหลักฐาน |
| 5 Deploy & Run | ผู้ใช้ + ChatGPT | ระบบทดสอบที่รันได้ หรือ log สาเหตุที่รันไม่ได้ |
| 6 Fix & Improve | ทุกฝ่าย | fix prompt, push, pull, restart, retest |
วนขั้น 6 จนตรงความต้องการ ไม่ต้องเริ่มใหม่ทุกครั้ง
## Gate
P0 ต้องแก้ก่อนการทดสอบที่ได้รับผลกระทบ เช่น เสี่ยงข้อมูลจริงหรือ build ไม่ผ่าน; อาจทดลองแบบแยกขาดเพื่อวิเคราะห์ได้ถ้าปลอดภัย
P1 ทดสอบได้แล้วแก้ตามผลจริง; P2 เก็บ backlog
ก่อน production ตรวจ workflow สำคัญ สิทธิ์ ข้อมูลสำรอง การกู้คืน และการแยก test/production ตามความเสี่ยงจริง

## Deployment & Migration
ขั้น Design และ Deploy ให้ใช้ [Easy Deployment & Migration Standard](EASY_DEPLOYMENT_MIGRATION_STANDARD.md). เลือกวิธีที่ติดตั้งและย้ายเครื่องง่ายที่สุดตาม stack จริง; รักษา legacy business logic และข้อมูลเดิม. ไม่เพิ่มขั้นตอนที่ไม่จำเป็น.

## V1.2 — Built-in System Update & Background Service
ใช้ [มาตรฐาน V1.2](SYSTEM_UPDATE_BACKGROUND_SERVICE_STANDARD.md) ตามความจำเป็นหลัง core workflow ผ่าน: WinSW background service, admin-only approved-release update UI, independent least-privilege updater, audit และ rollback. ไม่เปิด web update ก่อนทดสอบ security/recovery; ใช้ V1.1 manual update เป็น fallback.

## V1.3 — Easy Deployment Kit
Follow [Easy Deployment Kit V1.3](EASY_DEPLOYMENT_KIT_STANDARD.md): six BAT launchers with reviewed PowerShell, approved exact commit, verified backup, tested in-place update instead of mandatory folder swap, runtime and HTTPS health checks, app-only rollback. Web updater optional. Preserve DB target and safety flags; verify on actual Windows test environment before production.
