## 04-semaphores

## คำถาม lab1-binary-semaphores
```
1.เมื่อ give semaphore หลายครั้งติดต่อกัน จะเกิดอะไรขึ้น?
	- Binary semaphore จะมีค่าแค่ 0 หรือ 1 ถ้า give หลายครั้งโดยไม่มี take ค่าจะยังเป็น 1 (ไม่สะสมเกิน 1)

2.ISR สามารถใช้ xSemaphoreGive หรือต้องใช้ xSemaphoreGiveFromISR?
	- ISR ต้องใช้ xSemaphoreGiveFromISR() เท่านั้น เพราะออกแบบมาสำหรับ context ของ interrupt

3.Binary Semaphore แตกต่างจาก Queue อย่างไร?
	- Binary semaphore ใช้สำหรับ signaling (sync) มีค่าแค่ 0/1 ไม่มีข้อมูลแนบ
	- Queue ใช้ส่งข้อมูลระหว่าง task ได้ (FIFO, มี buffer)

```

## คำถาม lab2-mutex-critical-sections
```
1.เมื่อไม่ใช้ Mutex จะเกิด data corruption หรือไม่?
	- มีโอกาสเกิด data corruption ได้ถ้ามีหลาย task เข้าถึงหรือแก้ไข resource พร้อมกัน (race condition)

2.Priority Inheritance ทำงานอย่างไร?
	- ถ้า task priority ต่ำถือ mutex อยู่ แล้ว task priority สูงต้องการ mutex ตัวเดียวกัน ระบบจะยก priority ของ task ต่ำให้เท่ากับ task สูงชั่วคราวจนกว่าจะปล่อย mutex

3.Task priority มีผลต่อการเข้าถึง shared resource อย่างไร?
	- Task priority สูงจะได้สิทธิ์เข้าถึง resource ก่อนถ้ามีการรอ mutex แต่ถ้าไม่มี priority inheritance อาจเกิด priority inversion ได้

```

## คำถาม lab3-counting-semaphores
```
1.เมื่อ Producers มากกว่า Resources จะเกิดอะไรขึ้น?
	- Producers ที่ขอ resource เกินจำนวนที่มีจะต้องรอ (block) จนกว่า resource จะถูกคืน (semaphore ถูก give)

2.Load Generator มีผลต่อ Success Rate อย่างไร?
	- ถ้า load สูง (ขอ resource ถี่) success rate จะลดลง เพราะ resource ไม่พอ ต้องรอหรือเกิด timeout

3.Counting Semaphore จัดการ Resource Pool อย่างไร?
	- Counting semaphore นับจำนวน resource ที่เหลืออยู่ ทุกครั้งที่ take จะลดค่า ทุกครั้งที่ give จะเพิ่มค่า ถ้าหมดจะ block ผู้ขอจนกว่าจะมี resource คืน

```