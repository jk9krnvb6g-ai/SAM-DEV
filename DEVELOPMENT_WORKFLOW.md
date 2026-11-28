# Development Workflow V1.0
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
