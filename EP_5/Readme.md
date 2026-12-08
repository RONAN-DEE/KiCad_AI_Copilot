# KiCad MCP Server ยอดนิยม
- https://github.com/oaslananka/kicad-mcp-pro
- https://github.com/mixelpixx/KiCAD-MCP-Server
- https://github.com/Seeed-Studio/kicad-mcp-server
- https://github.com/Ranch-Hand-Robotics/mcp-kicad/blob/main/QUICKSTART.md

# การเชื่อมต่อ KiCad MCP Server เข้ากับ Claude Desktop 

## 1. เตรียมความพร้อม (Prerequisites) ก่อนเริ่มติดตั้ง ตรวจสอบว่าในเครื่องมีโปรแกรมเหล่านี้ครบถ้วนแล้ว
- KiCad เวอร์ชัน 9.0 ขึ้นไป (แนะนำเวอร์ชัน 9 หรือ 10 เพื่อให้รองรับ API และไลบรารี pcbnew รุ่นใหม่)
- Node.js เวอร์ชัน 18 ขึ้นไป (ใช้สำหรับรันตัวกลางเชื่อมต่อ MCP)
- Python เวอร์ชัน 3.11 ขึ้นไป (และต้องมีโมดูล Python ที่ติดมากับตัว KiCad)
- แอป Claude Desktop เวอร์ชันล่าสุด

## 2. ติดตั้ง KiCad MCP Server เปิด Terminal (macOS/Linux) หรือ PowerShell / Command Prompt (Windows) แล้วทำตามขั้นตอนต่อไปนี้
1. โคลนโค้ด (Clone Repository) ลงในเครื่อง เลือกโฟลเดอร์ที่ต้องการเก็บไฟล์ เช่น C:\Users\YourName\ หรือ ~/Projects/bash
  - git clone --branch stable https://github.com/mixelpixx/KiCAD-MCP-Server.git
  - cd KiCAD-MCP-Server
2. ติดตั้ง Dependencies และ Build โปรเจกต์bash
  - npm install
  - npm run build
3. ตรวจสอบ Path ของ Python ที่ติดมากับ KiCad (สำคัญมาก เพราะ MCP ต้องเรียกใช้ไลบรารี pcbnew ของ KiCad)
	- Windows: มักจะอยู่ที่ C:\Program Files\KiCad\10.0\bin\python.exe (เปลี่ยนเลข 10.0 ตามเวอร์ชันที่ติดตั้ง)

## 3. ตั้งค่าใน Claude Desktop

นำ Path ของไฟล์ที่ Build เสร็จแล้วไปผูกเข้ากับแอป Claude Desktop
1. เปิดไฟล์ตั้งค่า claude_desktop_config.json
- วิธีลัดผ่านแอป: เปิดแอป Claude Desktop > ไปที่เมนู Settings (การตั้งค่า) > เลือกแถบ Developer > กดปุ่ม Edit Config ระบบจะเปิดโฟลเดอร์ที่เก็บไฟล์ให้ทันที
- ตำแหน่งไฟล์โดยตรง Windows: %APPDATA%\Claude\claude_desktop_config.json
2. เพิ่มโค้ดการตั้งค่าลงในไฟล์ (เปิดด้วย Notepad, VS Code หรือ TextEdit)
- หากในไฟล์ยังว่างเปล่า ให้คัดลอกโค้ดด้านล่างไปวาง (หากมี MCP ตัวอื่นอยู่แล้ว ให้แทรกเฉพาะส่วนของ "kicad" เข้าไปภายใต้ "mcpServers")
https://github.com/RONAN-DEE/KiCad_AI_Copilot/blob/main/EP_5/claude_desktop_config.json
3. บันทึกไฟล์ (Save) และรีสตาร์ท Claude Desktop ต้องกด Quit / Exit ออกจากโปรแกรม Claude Desktop แบบสมบูรณ์ (ดูที่ System Tray มุมขวาล่างบน Windows หรือแถบด้านบนบน macOS) แล้วเปิดขึ้นมาใหม่

## 4. ทดสอบการใช้งาน
- เมื่อเปิด Claude Desktop ขึ้นมาใหม่ ให้สังเกตที่ช่องพิมพ์ข้อความ จะมี ไอคอนรูปปลั๊กไฟหรือเครื่องมือ (MCP Tools) ปรากฏขึ้น และมีเครื่องมือของ kicad แสดงอยู่
- ลองพิมพ์คำสั่งทดสอบ เช่น "ช่วยตรวจสอบโปรเจกต์ KiCad ในโฟลเดอร์ [ระบุ Path โปรเจกต์ของคุณ] ให้หน่อย" หรือ "ช่วยอ่านรายการอุปกรณ์ (BOM) จากไฟล์ Schematic นี้"



