## 05-timers

## คำถาม lab2-timer-applications
```
1.Watchdog Design: เหตุใดต้องใช้ separate timer สำหรับ feeding watchdog?
	- เพื่อให้มั่นใจว่า watchdog ถูก feed อย่างสม่ำเสมอและแยก logic การ feed ออกจาก task อื่น ลดโอกาสพลาดหรือ delay จาก task หลัก

2.Pattern Timing: อธิบายการเลือก Timer Period สำหรับแต่ละ pattern
	- เลือก period ให้เหมาะกับความถี่ที่ต้องการ เช่น pattern ที่ต้องการความแม่นยำสูงใช้ period สั้น, pattern ที่ไม่ critical ใช้ period ยาวเพื่อลด load

3.Sensor Adaptation: ประโยชน์ของ Adaptive Sampling Rate คืออะไร?
	- ช่วยประหยัดพลังงานและ resource โดย sampling rate จะปรับตามสถานการณ์ เช่น ช่วงข้อมูลเปลี่ยนแปลงเร็ว sampling rate จะสูงขึ้น

4.System Health: metrics ใดบ้างที่ควรติดตามในระบบจริง?
	- CPU load, memory usage, timer latency, missed deadlines, error count, uptime, response time

```

## คำถาม lab1-task-priority
```
1.Service Task Priority: ผลกระทบของ Priority ต่อ Timer Accuracy?
	- ถ้า service task priority ต่ำ อาจทำให้ callback ของ timer delay ได้ ควรตั้ง priority ให้เหมาะสมเพื่อความแม่นยำ

2.Callback Performance: วิธีการเพิ่มประสิทธิภาพ Callback Functions?
	- เขียน callback ให้สั้นและเร็ว, หลีกเลี่ยงงานหนักใน callback, ใช้ queue/event notify เพื่อส่งงานไป task อื่น

3.Memory Management: กลยุทธ์การจัดการ Memory สำหรับ Dynamic Timers?
	- ใช้ static allocation ถ้าเป็นไปได้, ตรวจสอบ memory leak, กำหนดขนาด pool ให้พอเหมาะ, ลบ timer ที่ไม่ใช้แล้ว

4.Error Recovery: วิธีการ Handle Timer System Failures?
	- ตรวจสอบ error code ทุกครั้ง, มี watchdog/timeout สำรอง, log error, reset timer หรือ system เมื่อพบปัญหา

5.Production Deployment: การปรับแต่งสำหรับ Production Environment?
	- ปรับ timer period ให้เหมาะกับ load จริง, เปิด log เฉพาะที่จำเป็น, ใช้ static allocation, ทดสอบ stress/load, monitor health

```