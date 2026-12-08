# KiCad MCP Server ยอดนิยม
- https://github.com/oaslananka/kicad-mcp-pro
- https://github.com/mixelpixx/KiCAD-MCP-Server
- https://github.com/Seeed-Studio/kicad-mcp-server
- https://github.com/Ranch-Hand-Robotics/mcp-kicad/blob/main/QUICKSTART.md

# การเชื่อมต่อ KiCad MCP Server เข้ากับ Claude Desktop 

1. เตรียมความพร้อม (Prerequisites)

ก่อนเริ่มติดตั้ง ตรวจสอบว่าในเครื่องมีโปรแกรมเหล่านี้ครบถ้วนแล้ว
- KiCad เวอร์ชัน 9.0 ขึ้นไป (แนะนำเวอร์ชัน 9 หรือ 10 เพื่อให้รองรับ API และไลบรารี pcbnew รุ่นใหม่)
- Node.js เวอร์ชัน 18 ขึ้นไป (ใช้สำหรับรันตัวกลางเชื่อมต่อ MCP)
- Python เวอร์ชัน 3.11 ขึ้นไป (และต้องมีโมดูล Python ที่ติดมากับตัว KiCad)
- แอป Claude Desktop เวอร์ชันล่าสุด

2. ติดตั้ง KiCad MCP Server

เปิด Terminal (macOS/Linux) หรือ PowerShell / Command Prompt (Windows) แล้วทำตามขั้นตอนต่อไปนี้
  - โคลนโค้ด (Clone Repository) ลงในเครื่อง เลือกโฟลเดอร์ที่ต้องการเก็บไฟล์ เช่น C:\Users\YourName\ หรือ ~/Projects/bash
      - git clone --branch stable https://github.com/mixelpixx/KiCAD-MCP-Server.git
      - cd KiCAD-MCP-Server

  - ติดตั้ง Dependencies และ Build โปรเจกต์bash
      - npm install
      - npm run build
3. ตรวจสอบ Path ของ Python ที่ติดมากับ KiCad (สำคัญมาก เพราะ MCP ต้องเรียกใช้ไลบรารี pcbnew ของ KiCad)
	- Windows: มักจะอยู่ที่ C:\Program Files\KiCad\9.0\bin\python.exe (เปลี่ยนเลข 9.0 ตามเวอร์ชันที่ติดตั้ง)
