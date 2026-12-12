# AIoT Smart Asset Monitoring
เว็บไซต์ต้นแบบสำหรับนักศึกษา เปิด index.html หรือเผยแพร่ผ่าน GitHub Pages จาก branch main / root

## Live API
ตั้ง HTTPS endpoint ที่คืน JSON เช่น `{"acc_rms":0.35,"state":"Normal","confidence":0.96}` โดย acc_rms เป็นตัวเลขหน่วย g, state เป็นข้อความ, confidence เป็น 0–1 หรือ null. เปิด CORS ให้ origin ของ GitHub Pages และใช้ใบรับรอง TLS ที่เชื่อถือได้ ไม่ฝังรหัสผ่านหรือ token ในเว็บสาธารณะ. API ต้องส่งข้อมูลล่าสุดจาก UNO Q; เว็บไซต์ดึงข้อมูลทุก 2 วินาที. ต้องพัฒนา adapter ให้ตรงกับโค้ดเดิมของ Cucumber/UNO Q และทดสอบจริงภายหลัง. ไม่ควรเปิดเผยข้อมูลสินทรัพย์จริงบน API สาธารณะโดยไม่มีการควบคุมสิทธิ์.

## สถานะ
Simulation ใช้ threshold ไม่ใช่โมเดล AI. ยังไม่ได้ทดสอบฮาร์ดแวร์หรือ API จริง.
