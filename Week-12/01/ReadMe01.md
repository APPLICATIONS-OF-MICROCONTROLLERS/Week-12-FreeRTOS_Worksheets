## 01-freertos-overview

## คำถาม lab1-setup-first-project
```
1.ไฟล์ใดบ้างที่จำเป็นสำหรับโปรเจกต์ ESP-IDF ขั้นต่ำ?
	- ไฟล์ main.c หรือ main.cpp (ไฟล์โค้ดหลัก)
	- CMakeLists.txt (สำหรับ build system)
	- sdkconfig (ไฟล์ config ที่สร้างโดย idf.py)
	- โฟลเดอร์ main/ (เก็บ source code)
	- ไฟล์ project description เช่น CMakeLists.txt ใน root

2.ความแตกต่างระหว่าง hello_esp32.bin และ hello_esp32.elf คืออะไร?
	- hello_esp32.elf เป็นไฟล์ executable ที่มี symbol และ debug info ใช้สำหรับ debug
	- hello_esp32.bin เป็นไฟล์ binary ที่พร้อมสำหรับ flash ลงบอร์ดจริง ไม่มี symbol

3.คำสั่ง idf.py set-target ทำอะไร?
	- ใช้กำหนด target chip ที่จะ build เช่น esp32, esp32s2, esp32c3 เพื่อให้ build system เลือก library และ config ที่เหมาะสม

4.โฟลเดอร์ build/ มีไฟล์อะไรบ้าง?
	- ไฟล์ output ที่ได้จากการ build เช่น .elf, .bin, .map, และไฟล์ intermediate อื่น ๆ ที่ใช้ระหว่าง build

5.การใช้ vTaskDelay() แทน delay() มีความสำคัญอย่างไร?
	- vTaskDelay() จะปล่อย CPU ให้ task อื่นทำงานได้ (yield)
	- delay() จะ busy wait ทำให้ CPU ไม่ได้สลับไปทำงานอื่น


```

## คำถาม lab2-hello-world
```
1.ความแตกต่างระหว่าง printf() และ ESP_LOGI() คืออะไร?
	- printf() แสดงข้อความออกทาง console โดยตรง ไม่มี log level
	- ESP_LOGI() เป็น logging macro ของ ESP-IDF มี log level และ tag สามารถ filter ได้

2.Log level ไหนที่จะแสดงใน default configuration?
	- โดยปกติจะเป็น INFO (แสดง INFO, WARNING, ERROR, CRITICAL)

3.การใช้ ESP_ERROR_CHECK() มีประโยชน์อย่างไร?
	- ใช้ตรวจสอบ error code ถ้าเกิด error จะ print log และ reset chip อัตโนมัติ ช่วยให้ debug ง่ายขึ้น

4.คำสั่งใดในการออกจาก Monitor mode?
	- กด Ctrl + ] (Control + Right Bracket)

5.การตั้งค่า Log level สำหรับ tag เฉพาะทำอย่างไร?
	- ใช้ฟังก์ชัน esp_log_level_set("tag", level) เพื่อกำหนด log level ของ tag นั้น ๆ

```


## คำถาม lab3-first-task
```
1.เหตุใด Task function ต้องมี infinite loop?
	- เพราะ task จะต้องทำงานซ้ำ ๆ ตลอดอายุของระบบ ถ้าไม่มี loop task จะจบและถูกลบออก

2.ความหมายของ stack size ใน xTaskCreate() คืออะไร?
	- คือขนาดหน่วยความจำ stack ที่จัดสรรให้แต่ละ task สำหรับเก็บตัวแปร local, return address ฯลฯ

3.ความแตกต่างระหว่าง vTaskDelay() และ vTaskDelayUntil()?
	- vTaskDelay() จะ delay จากเวลาปัจจุบัน
	- vTaskDelayUntil() จะ delay แบบ period-fixed (relative to previous wake time) เหมาะกับงานที่ต้องการ period คงที่

4.การใช้ vTaskDelete(NULL) vs vTaskDelete(handle) ต่างกันอย่างไร?
	- vTaskDelete(NULL) จะลบ task ตัวเอง
	- vTaskDelete(handle) จะลบ task ที่ระบุด้วย handle

5.Priority 0 กับ Priority 24 อันไหนสูงกว่า?
	- Priority 24 สูงกว่า (ใน FreeRTOS ค่ายิ่งมากยิ่งสูง)

```