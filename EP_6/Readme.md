
# ตัวอย่างวิธีการออกแบบ PCB ด้วย Claude Code [Step-by-Step]
Ref : https://jlcpcb.com/blog/kicad-mcp-how-to-design-a-pcb-with-claude-code
# ขั้นตอนและตัวอย่าง Prompt สำหรับออกแบบวงจร Buck Converter ผ่าน Claude Desktop เชื่อมต่อ KiCAD-MCP-Server :  mixelpixx 
https://github.com/mixelpixx/KiCAD-MCP-Server
## เฟส 1: ตรวจสอบสเปก เลือกพาร์ท JLCPCB และสรุป Netlist
ฉันต้องการออกแบบแผ่นวงจรพิมพ์ (PCB) วงจร Buck Converter 
สเปกวงจรที่ต้องการ:
- แรงดันไฟเข้า (Input): [ระบุ เช่น 12V - 24V DC]
- แรงดันไฟออก (Output): [ระบุ เช่น 5V DC, กระแสสูงสุด 3A]
- IC หลัก: [ระบุเบอร์ IC เช่น XL4015, LM2596 หรือ TPS5430]
- ขนาดบอร์ดและข้อจำกัด: [เช่น 2 Layers, ขนาดไม่เกิน 50 x 35 mm, รูยึดน็อต M3 4 มุม]

เนื่องจาก mixelpixx/KiCAD-MCP-Server มีสิทธิ์ Write เต็มรูปแบบ ห้ามแก้ไขไฟล์ใน KiCad จนกว่าฉันจะยืนยัน ให้ทำตามนี้ก่อน:
1. คำนวณค่าอุปกรณ์หลักและตรวจสอบค่าพิกัดแรงดัน/กระแสเทียบกับ Datasheet เพื่อป้องกันอุปกรณ์เสียหาย
2. เลือกพาร์ทที่มีสต็อกใน JLCPCB Parts Library (เน้น Basic Parts เพื่อประหยัดค่าประกอบ) พร้อมระบุรหัส LCSC และ Footprint
3. สรุปตาราง Netlist ฉบับสมบูรณ์ (ระบุชื่อ Net และขา Pin ที่เชื่อมต่อกันทั้งหมด) มาให้ฉันตรวจสอบ
## เฟส 2: สร้าง Schematic และตรวจสอบ Netlist แบบ Pin-by-Pin
Netlist ถูกต้องแล้ว อนุญาตให้ใช้เครื่องมือของ KiCAD-MCP-Server สร้าง Schematic ลงในโปรเจกต์ปัจจุบันได้ โดยมีเงื่อนไขดังนี้:
1. วางสัญลักษณ์อุปกรณ์ (Symbols) ให้เป็นระเบียบ แยกสัดส่วนชัดเจน ห้ามวางทับกัน (โดยเฉพาะอุปกรณ์ที่มีหลาย Unit)
2. ใส่ Net Labels ให้ชัดเจน ตรวจสอบระยะห่างไม่ให้ชื่อ Net ซ้อนทับหรือช็อตกัน
3. รัน ERC (Electrical Rules Checker) และแก้ไข Error ทั้งหมดให้เป็น 0
4. Export ไฟล์ Netlist จริงที่สร้างขึ้น มาเปรียบเทียบกับตาราง Netlist ในเฟสที่ 1 แบบทีละขา (Pin-by-Pin) และรายงานผลให้ทราบหากมีจุดคลาดเคลื่อน
## เฟส 3: จัดวางอุปกรณ์ (Placement)
อัปเดตข้อมูลจาก Schematic เข้าสู่หน้า PCB Editor และจัดวางตำแหน่งอุปกรณ์ (Component Placement) ให้พร้อมใช้งานจริง:
1. สร้าง Board Outline ขนาด [เช่น 50 x 35 mm] บนเลเยอร์ Edge.Cuts พร้อมวางรูยึด M3 ทั้ง 4 มุม
2. จัดเรียง Power Flow จากซ้ายไปขวาให้สั้นที่สุด (ขั้วไฟเข้า -> Input Cap -> IC -> Inductor & Diode -> Output Cap -> ขั้วไฟออก)
3. วาง Input Capacitor และ Catch Diode ให้ชิดขาของ IC มากที่สุดเพื่อลดขนาด Switching Loop
4. วาง Feedback Resistors ให้ชิดขา FB และอยู่ห่างจาก Inductor
5. ย้าย Footprint ลงบนบอร์ดจริง ตรวจสอบไม่ให้ Courtyard ซ้อนทับกัน แล้วสรุปตำแหน่งทั้งหมด
## เฟส 4: เดินลายทองแดงและเทกราวด์ (Routing & Copper Pour)
เริ่มเดินลายวงจร (Routing) บนบอร์ด 2 เลเยอร์:
1. สร้าง Copper Pour (Zones) สำหรับเส้นทางกระแสสูง (VIN, Switching Node, VOUT) แทนการลาก Trace เส้นเล็ก
2. เท GND Plane เต็มพื้นที่บนเลเยอร์ล่าง (Bottom Layer) และเท GND Fill บนเลเยอร์บน (Top Layer) พร้อมใส่ Stitching Via เชื่อมกราวด์บน-ล่าง
3. ลากเส้นสัญญาณ Feedback (FB) โดยเว้นระยะ Keepout จาก Switching Node และ Inductor อย่างน้อย 1.2 mm
4. ตั้งค่า Copper-to-Edge Clearance อย่างน้อย 0.5 mm หากเครื่องมือเดินลายใน MCP ไม่เพียงพอ ให้เขียนสคริปต์ Python ช่วยคำนวณและเดินลายให้เสร็จสมบูรณ์
## เฟส 5: เช็ก DRC, จัด Silkscreen และเตรียมไฟล์สั่งผลิต
ตรวจสอบความเรียบร้อยและเตรียมไฟล์สำหรับสั่งผลิต:
1. รัน DRC (Design Rule Checker) และแก้ไข Error รวมถึง Unconnected items ทั้งหมดให้เหลือ 0
2. จัดระเบียบตัวอักษร Silkscreen (Reference Designators) ใหม่ทั้งหมด ห้ามทับ Pad, Via หรือขอบอุปกรณ์
3. เพิ่มข้อความ Silkscreen บอกขั้วไฟเข้า (VIN + / -), ขั้วไฟออก (VOUT + / -) และค่าแรงดัน/กระแสสูงสุดบนบอร์ด
4. ใช้ kicad-cli หรือเครื่องมือที่มี Export ไฟล์ Gerber, Drill, BOM และ CPL (Pick and Place) สำหรับส่งผลิตกับ JLCPCB
