## 02-tasks-and-scheduling

## คำถาม lab1-task-priority
```
1.Priority ไหนทำงานมากที่สุด? เพราะอะไร?
	- Priority ที่สูงสุดจะได้ทำงานมากที่สุด เพราะ scheduler ของ RTOS จะเลือก task ที่ priority สูงสุดที่ ready อยู่เสมอ

2.เกิด Priority Inversion หรือไม่? จะแก้ไขได้อย่างไร?
	- อาจเกิดได้ถ้า task priority ต่ำถือ resource ที่ task priority สูงต้องใช้
	- วิธีแก้ เช่น ใช้ priority inheritance protocol เพื่อยก priority ของ task ที่ถือ resource ให้สูงขึ้นชั่วคราว

3.Tasks ที่มี priority เดียวกันทำงานอย่างไร?
	- Scheduler จะสลับกันทำงานแบบ time-slicing (round robin) ถ้ามีหลาย task ที่ ready และ priority เท่ากัน

4.การเปลี่ยน Priority แบบ dynamic ส่งผลอย่างไร?
	- ทำให้ task สามารถเปลี่ยนลำดับความสำคัญขณะรันได้ ส่งผลต่อการจัดลำดับการทำงานและ response time ของแต่ละ task

5.CPU utilization ของแต่ละ priority เป็นอย่างไร?
	- Task ที่ priority สูงจะใช้ CPU มากกว่า ถ้ามีงาน ready อยู่เสมอ ส่วน task priority ต่ำจะได้ทำงานน้อยลงหรืออาจไม่ได้ทำเลยถ้าโดน preempt ตลอด
```

## คำถาม lab2-task-states
```
1.Task อยู่ใน Running state เมื่อไหร่บ้าง?
	- เมื่อ task นั้นถูก scheduler เลือกให้ใช้ CPU ในขณะนั้น (มี priority สูงสุดใน ready queue)

2.ความแตกต่างระหว่าง Ready และ Blocked state คืออะไร?
	- Ready: พร้อมจะรันทันทีถ้าได้ CPU
	- Blocked: รอ event หรือ resource บางอย่าง เช่น รอเวลา, รอ input, รอ semaphore

3.การใช้ vTaskDelay() ทำให้ task อยู่ใน state ใด?
	- ทำให้ task เข้า Blocked state จนกว่าจะครบเวลาที่กำหนด

4.การ Suspend task ต่างจาก Block อย่างไร?
	- Suspend: ถูกหยุดโดย explicit call (เช่น vTaskSuspend) จะไม่กลับมาเองจนกว่าจะ resume
	- Block: รอ event หรือ resource เมื่อ event เกิดจะกลับมา ready อัตโนมัติ

5.Task ที่ถูก Delete จะกลับมาได้หรือไม่?
	- ไม่ได้ Task ที่ถูก delete จะถูกลบออกจากระบบและคืน resource ทั้งหมด
```


## คำถาม lab3-stack-monitoring
```
1.Task ไหนใช้ stack มากที่สุด? เพราะอะไร?
	- Task ที่มีการเรียกฟังก์ชันซ้อนกันลึก (deep call stack) หรือใช้ตัวแปร local ขนาดใหญ่จะใช้ stack มากที่สุด

2.การใช้ heap แทน stack มีข้อดีอย่างไร?
	- Heap สามารถจัดสรรหน่วยความจำขนาดใหญ่หรือ dynamic ได้ ไม่จำกัดขนาดเหมือน stack
	- ลดโอกาส stack overflow ในกรณีที่ต้องใช้ memory มาก

3.Stack overflow เกิดขึ้นเมื่อไหร่และทำอย่างไรป้องกัน?
	- เกิดเมื่อใช้ stack เกินขนาดที่กำหนดไว้ในขณะสร้าง task
	- ป้องกันโดยกำหนด stack size ให้เหมาะสม, หลีกเลี่ยง recursion ลึก, ใช้ heap สำหรับข้อมูลขนาดใหญ่

4.การตั้งค่า stack size ควรพิจารณาจากอะไร?
	- จำนวนและขนาดของตัวแปร local
	- ความลึกของ call stack
	- ลักษณะการใช้งานของ task (เช่น มี recursion หรือไม่)

5.Recursion ส่งผลต่อ stack usage อย่างไร?
	- Recursion ทำให้ stack ถูกใช้เพิ่มขึ้นตามจำนวนชั้นที่เรียกซ้อนกัน ถ้าลึกมากอาจเกิด stack overflow ได้
```
