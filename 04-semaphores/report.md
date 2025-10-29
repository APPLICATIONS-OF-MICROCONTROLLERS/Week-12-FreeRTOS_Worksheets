# Lab 1: Binary Semaphores (45 นาที)
### คำถามสำหรับการทดลоง
1. เมื่อ give semaphore หลายครั้งติดต่อกัน จะเกิดอะไรขึ้น?
- Binary Semaphore จะไม่สะสมค่าเกิน 1 ส่วน Counting Semaphore จะสะสมค่าได้
2. ISR สามารถใช้ `xSemaphoreGive` หรือต้องใช้ `xSemaphoreGiveFromISR`?
- ISR ต้องใช้ xSemaphoreGiveFromISR() เพื่อความปลอดภัยและ scheduler ทำงานถูกต้อง
3. Binary Semaphore แตกต่างจาก Queue อย่างไร?
- Binary Semaphore = ใช้สัญญาณแจ้ง event
- Queue = ใช้ส่งข้อมูลพร้อม payload

# Lab 2: Mutex and Critical Sections (45 นาที)
### คำถามสำหรับการทดลอง
1. เมื่อไม่ใช้ Mutex จะเกิด data corruption หรือไม่?
- ถ้ามี หลาย task เข้าถึง shared resource พร้อมกัน เช่นตัวแปรเดียวกันหรือ hardware peripheral
- และไม่มี mechanism ป้องกันการเข้าถึงพร้อมกัน → เกิด data corruption หรือ race condition ได้
- ตัวอย่าง: Task A กำลังเขียนค่าในตัวแปร Task B กำลังอ่านค่าพร้อมกัน → ข้อมูลอาจไม่ถูกต้อง
2. Priority Inheritance ทำงานอย่างไร?
- เกิดขึ้นเมื่อ task priority สูงรอ resource ที่ถูก task priority ต่ำถืออยู่
- ระบบจะ ยก priority ของ task ต่ำขึ้นชั่วคราว ให้เท่ากับ task สูงสุดที่รอ resource
- เมื่อ task ต่ำ ปล่อย resource → priority ของมันจะลดกลับตามเดิม
- ช่วยลดปัญหา Priority Inversion
3. Task priority มีผลต่อการเข้าถึง shared resource อย่างไร?
- Priority สูง → เข้าถึง resource ได้เร็วกว่า แต่ต้องระวัง resource ถูก task ต่ำถืออยู่
- Priority ต่ำ → อาจโดน preempted แต่ Mutex ช่วยป้องกัน corruption

# Lab 3: Counting Semaphores (30 นาที)
### คำถามสำหรับการทดลอง
1. เมื่อ Producers มากกว่า Resources จะเกิดอะไรขึ้น?
- ระบบจะทำงานแบบรอคิว (blocking) จน Resource พร้อม task บางตัวต้องรอ
2. Load Generator มีผลต่อ Success Rate อย่างไร?
- Load มาก Success Rate ลด, Load ต่ำ Success Rate สูง
3. Counting Semaphore จัดการ Resource Pool อย่างไร?
- Counting Semaphore = ตัวนับ resource รับ/คืน resource ได้หลายตัว, ป้องกัน race condition
