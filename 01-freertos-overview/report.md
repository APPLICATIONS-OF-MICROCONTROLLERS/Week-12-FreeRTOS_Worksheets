# Lab 1: ESP-IDF Setup และโปรเจกต์แรก
## คำถามทบทวหน

1. ไฟล์ใดบ้างที่จำเป็นสำหรับโปรเจกต์ ESP-IDF ขั้นต่ำ?
- ได้แก่ CMakeLists.txt (ไฟล์หลัก), main/CMakeLists.txt และไฟล์โค้ดหลักใน main/ เช่น hello_esp32.c ซึ่งมีฟังก์ชัน app_main() เป็นจุดเริ่มต้นของโปรแกรม
2. ความแตกต่างระหว่าง `hello_esp32.bin` และ `hello_esp32.elf` คืออะไร?
- ไฟล์ .bin คือโปรแกรมที่พร้อมแฟลชลงบอร์ดจริง ส่วน .elf มีข้อมูลสำหรับ debug ใช้ตรวจสอบและแก้ไขโปรแกรม
3. คำสั่ง `idf.py set-target` ทำอะไร?
- ใช้กำหนดชิปเป้าหมาย เช่น esp32 หรือ esp32s3 เพื่อให้ระบบตั้งค่าการ build ให้ตรงกับฮาร์ดแวร์
4. โฟลเดอร์ `build/` มีไฟล์อะไรบ้าง?
- มีผลลัพธ์จากการ build เช่น hello_esp32.bin, hello_esp32.elf, โฟลเดอร์ bootloader/, partition_table/ และไฟล์ตั้งค่าการแฟลช
5. การใช้ `vTaskDelay()` แทน `delay()` มีความสำคัญอย่างไร?
- vTaskDelay() หน่วงเวลาแบบไม่บล็อก ทำให้ task อื่นยังทำงานได้ ส่วน delay() บล็อก CPU ทำให้ระบบหยุดชั่วคราวทั้งหมด

# Lab 2: Hello World และ Serial Communication
## คำถามทบทวน

1. ความแตกต่างระหว่าง `printf()` และ `ESP_LOGI()` คืออะไร?
- printf() ใช้พิมพ์ข้อความทั่วไปไปยัง serial console โดยไม่มีระบบจัดการ log ส่วน ESP_LOGI() เป็นฟังก์ชันของระบบ log ของ ESP-IDF ที่มีระดับความสำคัญ (log level) และ tag กำกับ ทำให้สามารถกรองและจัดการข้อความ log ได้ง่ายกว่า
2. Log level ไหนที่จะแสดงใน default configuration?
- ค่าเริ่มต้น (default) คือ INFO ซึ่งหมายความว่าข้อความระดับ ERROR, WARNING และ INFO จะแสดง ส่วน DEBUG และ VERBOSE จะไม่แสดง
3. การใช้ `ESP_ERROR_CHECK()` มีประโยชน์อย่างไร?
ใช้ตรวจสอบผลลัพธ์ของฟังก์ชัน หากฟังก์ชันคืนค่า error code ระบบจะพิมพ์ข้อความแสดงข้อผิดพลาดและหยุดการทำงานทันที ช่วยให้ตรวจจับปัญหาได้รวดเร็วและป้องกันโปรแกรมทำงานต่อในสภาวะผิดพลาด
4. คำสั่งใดในการออกจาก Monitor mode?
- กด Ctrl + ] เพื่อออกจากโหมด Monitor ของ idf.py monitor
5. การตั้งค่า Log level สำหรับ tag เฉพาะทำอย่างไร?
- ใช้ฟังก์ชัน esp_log_level_set("TAG_NAME", ESP_LOG_WARN); เพื่อกำหนดระดับ log สำหรับ tag นั้นโดยเฉพาะ เช่นให้แสดงเฉพาะ warning และ error ของ tag ที่กำหนด

# Lab 3: สร้าง Task แรกด้วย FreeRTOS
## คำถามทบทวน

1. เหตุใด Task function ต้องมี infinite loop?
- Task ต้องทำงานต่อเนื่องในระบบ multitasking ดังนั้นฟังก์ชัน task จะอยู่ใน loop ตลอดเวลาเพื่อรันงานซ้ำ ๆ และรอเหตุการณ์หรือ delay ตามกำหนด
2. ความหมายของ stack size ใน xTaskCreate() คืออะไร?
- Stack size คือจำนวนหน่วยความจำ (bytes) ที่จัดสรรให้ task ใช้สำหรับตัวแปรภายในฟังก์ชันและการเรียกซ้อนของฟังก์ชัน ถ้า stack เล็กเกินไป task อาจเกิด stack overflow
3. ความแตกต่างระหว่าง vTaskDelay() และ vTaskDelayUntil()?
- vTaskDelay(ms) หน่วงเวลา relative จากเวลาปัจจุบัน
- vTaskDelayUntil(&previousWakeTime, ms) หน่วงเวลา absolute จากเวลาที่กำหนด ทำให้ task ทำงานเป็น period แม่นยำมากขึ้น
4. การใช้ vTaskDelete(NULL) vs vTaskDelete(handle) ต่างกันอย่างไร?
- vTaskDelete(NULL) ลบ task ปัจจุบันตัวเอง
- vTaskDelete(handle) ลบ task ที่ระบุด้วย handle
5. Priority 0 กับ Priority 24 อันไหนสูงกว่า?
- Priority 24 สูงกว่า 0 ใน FreeRTOS ค่า priority ยิ่งมาก ความสำคัญของ task ยิ่งสูง
