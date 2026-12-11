# แบบฝึกหัด: การประมวลผลพร้อมกันในโปรแกรมเครือข่าย (Concurrent Network Programming)

จัดทำโดย: นายเสฏฐวุฒิ น้อยนอนเมือง รหัสนักศึกษา 6714951020

---

## 📌 สรุปแบบฝึกหัด
Repository นี้จัดทำขึ้นเพื่อส่งแบบฝึกหัดเรื่อง Concurrency ในเครือข่ายคอมพิวเตอร์ ประกอบไปด้วย 2 ส่วนหลักคือ:
1. **Multithreading** - การดาวน์โหลดข้อมูลพร้อมกันด้วยการแบ่ง Thread
2. **Asynchronous Programming** - การใช้ `asyncio` และ `aiohttp` เพื่อดึงข้อมูลแบบไม่บล็อกการทำงาน (Non-blocking I/O)

---

## 📁 โครงสร้างโปรเจกต์
```text
D:.
├───.github
├───Multithreading
│   ├───.venv
│   ├───Asynchronous.py         # แบบฝึกหัด 1
│   └───Multithreading.py       # แบบฝึกหัด 2
│      
└───project/                    # แบบฝึกหัด 3
    ├── Dockerfile              # ใช้สำหรับสร้าง Docker image
    ├── requirements.txt        # รายการไลบรารีที่ต้องการติดตั้ง
    ├── app/
    │   ├── app.py              # Flask server
    │   ├── templates/
    │   │   └── index.html      # หน้าเว็บไซต์
    │   └── log.txt             # ไฟล์เก็บ log
    └── users.py                # จำลองการคลิกปุ่มของผู้ใช้
  
```
---

## ⚙️ วิธีการทดสอบและรันโปรแกรม

### 1. การติดตั้งไลบรารีที่จำเป็น

# ติดตั้งสำหรับการทดสอบ Multithreading
pip install requests

# ติดตั้งสำหรับการทดสอบ Asynchronous
pip install aiohttp
2. การรันแบบฝึกหัดที่ 1 (Multithreading)
python Multithreading/Multithreading.py
3. การรันแบบฝึกหัดที่ 2 (Asynchronous)
python Asynchronous/Asynchronous.py
📸 ผลการทำงานและคำอธิบาย
🔴 แบบฝึกหัดที่ 1: Multithreading
เป็นการใช้ไลบรารี threading ในการเริ่มดาวน์โหลดหน้าเว็บต่างๆ พร้อมกันในเวลาเดียว โดยไม่ต้องรอให้อีกงานเสร็จสิ้นก่อน

ภาพผลลัพธ์การรัน:
<img width="1917" height="1075" alt="Screenshot 2026-12-11 113734" src="https://github.com/user-attachments/assets/32d91273-2a92-4eca-a2e2-e3a90a20f769" />




🔵 แบบฝึกหัดที่ 2: Asynchronous Programming (Asyncio)
เป็นการพัฒนาแบบไม่ซิงโครนัส โดยการนำไลบรารี asyncio และ aiohttp เข้ามาช่วยจัดการงานที่ต้องรอข้อมูลเครือข่ายโดยใช้ทรัพยากรระบบน้อยกว่าการใช้ Thread

ภาพผลลัพธ์การรัน:
<img width="1892" height="1078" alt="Screenshot 2026-12-11 114125" src="https://github.com/user-attachments/assets/2918b2c6-c191-4ef2-9b17-ff533d24bc96" />


🔴 แบบฝึกหัดที่ 3: การสร้าง Docker Server และจำลองผู้ใช้งาน (User) ที่คลิกปุ่มแบบสุ่ม

ภาพผลลัพธ์การรัน:
<img width="1917" height="1078" alt="Screenshot 2026-12-11 121829" src="https://github.com/user-attachments/assets/afa6a9c2-3481-471a-9d23-7927500ffbf3" />


คำอธิบายภาพ: โปรแกรมสามารถรันงานพร้อมกันได้โดยทำงานภายใต้ Event Loop ตัวเดียว ช่วยลดภาระการจัดสรรหน่วยความจำและ CPU ประสิทธิภาพสูงกว่าในการทำงานระดับที่ปริมาณ connection สูง
