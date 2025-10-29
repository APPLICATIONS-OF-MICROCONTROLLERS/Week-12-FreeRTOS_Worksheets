## 03-queues

## คำถาม lab1-basic-queue
```
1.เมื่อ Queue เต็ม การเรียก xQueueSend จะเกิดอะไรขึ้น?
	- ถ้าใช้แบบ non-blocking จะส่งไม่สำเร็จและคืนค่า fail (pdFALSE)
	- ถ้าใช้แบบ blocking จะรอจนกว่า queue จะมีที่ว่างหรือ timeout

2.เมื่อ Queue ว่าง การเรียก xQueueReceive จะเกิดอะไรขึ้น?
	- ถ้าใช้แบบ non-blocking จะรับไม่สำเร็จและคืนค่า fail (pdFALSE)
	- ถ้าใช้แบบ blocking จะรอจนกว่าจะมีข้อมูลเข้ามาใน queue หรือ timeout

3.ทำไม LED จึงกะพริบตามการส่งและรับข้อความ?
	- LED ถูกสั่งให้ติด/ดับทุกครั้งที่มีการส่งหรือรับข้อมูลจาก queue เพื่อแสดงสถานะการทำงานแบบ real-time

```

## คำถาม lab2-producer-consumer
```
1.ในทดลองที่ 2 เกิดอะไรขึ้นกับ Queue?
	- เมื่อเพิ่ม Producer จำนวนสินค้าที่ผลิตมากขึ้นจน queue เต็มบ่อยขึ้น สินค้าถูก drop มากขึ้น (Queue Overflow)

2.ในทดลองที่ 3 ระบบทำงานเป็นอย่างไร?
	- เมื่อมี Consumer น้อยลง queue จะเต็มเร็วขึ้น สินค้าค้างใน queue มากขึ้น ประสิทธิภาพโดยรวมลดลง

3.Load Balancer แจ้งเตือนเมื่อไหร่?
	- เมื่อจำนวนสินค้าค้างใน queue เกิน threshold ที่กำหนด (เช่น queue size > 8) ระบบจะแจ้งเตือนว่ามีโหลดสูง
```

## คำถาม lab1-task-priority
```
1.Processor Task รู้ได้อย่างไรว่าข้อมูลมาจาก Queue ไหน?
	- เมื่อใช้ Queue Sets ฟังก์ชัน xQueueSelectFromSet() จะคืน handle ของ queue ที่มีข้อมูล ทำให้ processor task ทราบว่า message มาจาก queue ไหน

2.เมื่อหลาย Queue มีข้อมูลพร้อมกัน เลือกประมวลผลอันไหนก่อน?
	- xQueueSelectFromSet() จะเลือก queue แรกที่มีข้อมูลใน set ตามลำดับที่ queue ถูกเพิ่มเข้า set

3.Queue Sets ช่วยประหยัด CPU อย่างไร?
	- Processor task สามารถ block รอข้อมูลจากหลาย queue พร้อมกันได้ ไม่ต้อง polling ทีละ queue ลดการใช้ CPU และประหยัดพลังงาน

```