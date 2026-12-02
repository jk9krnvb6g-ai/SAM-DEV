# กระบวนการพัฒนา V1.3
| ขั้น | ผู้รับผิดชอบ | ผลลัพธ์ |
|---|---|---|
| 1 Design | ผู้ใช้ + ChatGPT | ขอบเขต ฟังก์ชัน UX/UI DB stack deployment ที่ตกลง |
| 2 Master Prompt | ChatGPT | prompt เดียวพร้อม acceptance criteria |
| 3 Development | Google AI Studio + ผู้ใช้ | source code และ GitHub commit |
| 4 Review | ChatGPT | ผลตรวจ P0/P1/P2 พร้อมหลักฐาน |
| 5 Deploy & Run | ผู้ใช้ + ChatGPT | ระบบทดสอบที่รันได้ หรือ log สาเหตุที่รันไม่ได้ |
| 6 Fix & Improve | ทุกฝ่าย | fix prompt, push, approved commit update, restart, retest |
วนขั้น 6 จนตรงความต้องการ ไม่ต้องเริ่มใหม่ทุกครั้ง
## เกณฑ์ผ่าน
P0 ต้องแก้ก่อนการทดสอบที่ได้รับผลกระทบ เช่น เสี่ยงข้อมูลจริงหรือ build ไม่ผ่าน; อาจทดลองแบบแยกขาดเพื่อวิเคราะห์ได้ถ้าปลอดภัย
P1 ทดสอบได้แล้วแก้ตามผลจริง; P2 เก็บ backlog
ก่อน production ตรวจ workflow สำคัญ สิทธิ์ ข้อมูลสำรอง การกู้คืน และการแยก test/production ตามความเสี่ยงจริง

## ติดตั้งและย้ายระบบ
ขั้น Design และ Deploy ให้ใช้ [Easy Deployment & Migration Standard](../Standards/EASY_DEPLOYMENT_MIGRATION_STANDARD.md). เลือกวิธีที่ติดตั้งและย้ายเครื่องง่ายที่สุดตาม stack จริง; รักษา legacy business logic และข้อมูลเดิม. ไม่เพิ่มขั้นตอนที่ไม่จำเป็น.

## V1.2 — Built-in System Update & Background Service
ใช้ [มาตรฐาน V1.2](../Standards/SYSTEM_UPDATE_BACKGROUND_SERVICE_STANDARD.md) ตามความจำเป็นหลัง core workflow ผ่าน: WinSW background service, admin-only approved-release update UI, independent least-privilege updater, audit และ rollback. ไม่เปิด web update ก่อนทดสอบ security/recovery; ใช้ V1.1 manual update เป็น fallback.

## V1.3 — ชุดติดตั้งง่าย
ใช้ [มาตรฐาน V1.3](../Standards/EASY_DEPLOYMENT_KIT_STANDARD.md): BAT หกไฟล์เรียก PowerShell ที่ตรวจแล้ว, exact commit ที่อนุมัติ, backup ที่ตรวจสอบได้, in-place update ที่ทดสอบแล้วแทนการบังคับ folder swap, ตรวจ runtime/HTTPS และ rollback เฉพาะ App. Web updater เป็นทางเลือก รักษา DB target และ safety flags ทดสอบบน Windows จริงและฐาน TEST ก่อน production.


สำหรับ Windows ใช้ [Deployment Kit](../Standards/EASY_DEPLOYMENT_KIT_STANDARD.md) ที่ผ่านการทดสอบเพื่ออัปเดต exact approved commit; หากยังไม่ผ่าน ใช้ PowerShell ที่ตรวจแล้ว ไม่ deploy main/latest โดยอัตโนมัติ.

---

# English

# Development Workflow V1.3
| Step | Owner | Deliverable |
|---|---|---|
| 1 Design | User + ChatGPT | Agreed scope, features, UX/UI, DB, stack and deployment |
| 2 Master Prompt | ChatGPT | One prompt with acceptance criteria |
| 3 Development | Google AI Studio + user | Source code and GitHub commit |
| 4 Review | ChatGPT | Evidence-based P0/P1/P2 review |
| 5 Deploy & Run | User + ChatGPT | Running test system or logs explaining failure |
| 6 Fix & Improve | All | Fix prompt, push, approved commit update, restart, retest |
Repeat step 6 until requirements are met; do not restart the entire process.
## Gate
Fix P0 before affected tests (e.g. real data risk or failed build); isolated diagnostic tests are allowed if safe.
P1: test and fix based on results; P2: backlog.
Before production, verify critical workflows, permissions, backups, recovery and test/production separation according to actual risk.
## Deployment & Migration
During Design and Deploy follow [Easy Deployment & Migration Standard](../Standards/EASY_DEPLOYMENT_MIGRATION_STANDARD.md). Choose the simplest deployment and migration for the actual stack; preserve legacy business logic and data. Avoid unnecessary steps.
## V1.2 — Built-in System Update & Background Service
Use [V1.2](../Standards/SYSTEM_UPDATE_BACKGROUND_SERVICE_STANDARD.md) as needed after core workflow passes: WinSW background service, admin-only approved-release update UI, independent least-privilege updater, audit and rollback. Do not enable web update before security/recovery testing; use V1.1 manual update as fallback.
## V1.3 — Easy Deployment Kit
Follow [Easy Deployment Kit V1.3](../Standards/EASY_DEPLOYMENT_KIT_STANDARD.md): six BAT launchers backed by reviewed PowerShell, approved exact commit, verified backup, tested in-place update instead of mandatory folder swap, runtime and HTTPS health checks, and app-only rollback. Web updater is optional. Preserve DB target and safety flags; verify on actual Windows test environment before production.

For Windows use the tested [Deployment Kit](../Standards/EASY_DEPLOYMENT_KIT_STANDARD.md) to deploy the exact approved commit; otherwise use reviewed PowerShell. Never automatically deploy main/latest.
