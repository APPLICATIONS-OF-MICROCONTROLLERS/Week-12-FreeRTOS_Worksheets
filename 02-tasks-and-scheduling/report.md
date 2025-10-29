# Lab 1: Task Priority และ Scheduling
## คำถามสำหรับวิเคราะห์
1. Priority ไหนทำงานมากที่สุด? เพราะอะไร?
- Priority สูงสุด เพราะ Scheduler ให้ CPU กับ task ที่ priority สูงก่อนเสมอ
2. เกิด Priority Inversion หรือไม่? จะแก้ไขได้อย่างไร?
- เกิดเมื่อ task สูงต้องรอ task ต่ำที่ถือ resource
- แก้ด้วย Priority Inheritance
3. Tasks ที่มี priority เดียวกันทำงานอย่างไร?
- สลับกันทำงานแบบ Round-Robin
4. การเปลี่ยน Priority แบบ dynamic ส่งผลอย่างไร?
- เปลี่ยนลำดับการทำงานของ CPU ทันที
5. CPU utilization ของแต่ละ priority เป็นอย่างไร?
- สูงสุดใช้ CPU มากสุด
- ต่ำสุดทำงานเมื่อสูงกว่าทั้งหมดว่าง

# Lab 2: Task States Demonstration
## คำถามสำหรับวิเคราะห์
1. Task อยู่ใน Running state เมื่อไหร่บ้าง?
- Task จะอยู่ใน Running state เมื่อ scheduler เลือกให้มันเป็น task ที่กำลังใช้งาน CPU อยู่ในขณะนั้น โดยทั่วไปคือ task ที่มี priority สูงสุดในบรรดา task ที่พร้อมทำงาน (Ready)
2. ความแตกต่างระหว่าง Ready และ Blocked state คืออะไร?
- Ready state: Task พร้อมจะทำงาน แต่ยังไม่ได้ถูกเลือกให้รัน เพราะมี task อื่นที่ priority สูงกว่ากำลังรันอยู่
- Blocked state: Task กำลังรอเหตุการณ์บางอย่าง เช่น การหน่วงเวลา (vTaskDelay()), รอ semaphore, หรือรอ queue
3. การใช้ vTaskDelay() ทำให้ task อยู่ใน state ใด?
- เมื่อเรียก vTaskDelay() task จะถูกย้ายไปอยู่ใน Blocked state เป็นเวลาที่กำหนด และจะกลับมาเป็น Ready เมื่อเวลานั้นครบ
4. การ Suspend task ต่างจาก Block อย่างไร?
- การ Suspend จะหยุด task ไว้อย่างไม่มีกำหนดจนกว่าจะถูก Resume กลับมา ส่วน Block จะหยุดชั่วคราวตามเงื่อนไข เช่น หมดเวลาหรือมีสัญญาณจาก resource ที่รออยู่
5. Task ที่ถูก Delete จะกลับมาได้หรือไม่?
- ไม่ได้ครับ — เมื่อ task ถูกลบด้วย vTaskDelete() หน่วยความจำและ stack ของ task นั้นจะถูกคืนให้ระบบ และจะไม่สามารถกลับมาทำงานได้อีก เว้นแต่จะสร้างใหม่ด้วย xTaskCreate()

# Lab 3: Stack Monitoring และ Debugging
## คำถามสำหรับวิเคราะห์
1. Task ไหนใช้ stack มากที่สุด? เพราะอะไร?
- Task ที่มี การเรียกฟังก์ชันซ้อนหลายชั้น (deep function call) หรือใช้ ตัวแปรขนาดใหญ่ภายในฟังก์ชัน จะใช้ stack มากที่สุด เพราะ stack เก็บข้อมูลของการเรียกฟังก์ชันและตัวแปรภายในแต่ละระดับ
2. การใช้ heap แทน stack มีข้อดีอย่างไร?
- การใช้ heap ช่วยให้จัดสรรหน่วยความจำได้แบบยืดหยุ่นและใช้เฉพาะตอนจำเป็น ลดโอกาสเกิด stack overflow และทำให้ memory ใช้ร่วมกันระหว่าง tasks ได้ดีกว่า
3. Stack overflow เกิดขึ้นเมื่อไหร่และทำอย่างไรป้องกัน?
- Stack overflow เกิดเมื่อ task ใช้ stack เกินขนาดที่กำหนดใน xTaskCreate() มักเกิดจาก recursion หรือใช้ตัวแปรใหญ่เกินไปในฟังก์ชัน
การป้องกันทำได้โดย:
- ตั้งค่า stack size ให้เหมาะสม
- หลีกเลี่ยง recursion หรือใช้ static/global variables แทน
- เปิดใช้ตัวตรวจจับ overflow (CONFIG_FREERTOS_CHECK_STACKOVERFLOW)
4. การตั้งค่า stack size ควรพิจารณาจากอะไร?
- ควรพิจารณาจาก ลักษณะของ task เช่น จำนวนการเรียกฟังก์ชันซ้อน, การใช้ตัวแปรภายใน, และความถี่ในการทำงาน หาก task ทำงานซับซ้อนหรือใช้ฟังก์ชันเยอะ ควรเพิ่ม stack size ให้มากขึ้น
5. Recursion ส่งผลต่อ stack usage อย่างไร?
- Recursion ทำให้มีการเรียกฟังก์ชันซ้ำ ๆ และแต่ละครั้งจะสร้าง stack frame ใหม่ ส่งผลให้ใช้ stack เพิ่มขึ้นอย่างรวดเร็ว จึงควรหลีกเลี่ยงหรือจำกัดระดับ recursion เพื่อป้องกัน stack overflow
