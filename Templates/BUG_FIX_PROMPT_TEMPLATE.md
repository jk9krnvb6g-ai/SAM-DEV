# แม่แบบคำสั่งแก้ไขข้อผิดพลาด
Repository/ref: [URL/SHA]
ข้อผิดพลาด: [อาการจริง]
ขั้นตอนทำให้เกิดซ้ำ: [ขั้นตอน]
ผลที่คาดหวัง: [ผล]
ผลจริง/Log: [หลักฐานที่ลบข้อมูลลับแล้ว]
สาเหตุที่สงสัย: [ยืนยันแล้วหรือสมมติฐาน]
แก้ไขให้น้อยที่สุดแต่เชื่อถือได้ รักษาฟังก์ชัน UI สถาปัตยกรรม ฐานข้อมูล และความปลอดภัยที่ใช้งานได้ ไม่เพิ่มฟังก์ชันที่ไม่เกี่ยวข้องหรือเขียนระบบใหม่ เพิ่ม regression test เฉพาะจุดเมื่อทำได้ รายงานไฟล์ที่เปลี่ยน ผลทดสอบจริง ข้อจำกัด และการเปลี่ยน deployment/config ที่จำเป็น ห้าม commit ข้อมูลลับหรือข้อมูลจริง
หลัง push: ตรวจ diff → approved commit update/build/restart ตามจำเป็น → ทำให้เกิดซ้ำและยืนยันผล.

สำหรับ Windows ใช้ [Deployment Kit](../Standards/EASY_DEPLOYMENT_KIT_STANDARD.md) ที่ผ่านการทดสอบเพื่ออัปเดต exact approved commit; หากยังไม่ผ่าน ใช้ PowerShell ที่ตรวจแล้ว ไม่ deploy main/latest โดยอัตโนมัติ.

---

# English

# Fix Prompt Template
Repository/ref: [URL/SHA]
Bug: [actual symptom]
Steps to reproduce: [steps]
Expected: [expected]
Actual/log: [sanitized evidence]
Suspected cause: [verified or hypothesis]
Implement the smallest reliable fix. Preserve working functionality, UI, architecture, database and security. Do not add unrelated features or rewrite the project. Add focused regression test where practical. Report changed files, actual test results, remaining limitations and any required deployment/config changes. Do not commit secrets or real records.
After push: inspect diff → approved commit update/build/restart as needed → reproduce and verify.

For Windows use the tested [Deployment Kit](../Standards/EASY_DEPLOYMENT_KIT_STANDARD.md) to deploy the exact approved commit; otherwise use reviewed PowerShell. Never automatically deploy main/latest.
