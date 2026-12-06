# สัตตเลขลักษณากาล (Yam7 Web App)

เว็บแอปจับยาม สัตตเลข ยามอัฐกาล และสัตตาภิธรรม (PWA · ใช้งานแบบออฟไลน์ได้)  
พัฒนาโดย ตุนท์ วิชธุว (เจ้าฟ้า)

## การนำไปวางบน GitHub Pages
1. อัปโหลดไฟล์ทั้งหมดในโฟลเดอร์นี้ขึ้น root ของ repository (หรือโฟลเดอร์ `docs/`)
2. เปิด **Settings → Pages** แล้วเลือก branch และโฟลเดอร์ที่วางไฟล์ไว้
3. เปิดลิงก์เว็บที่ได้บน Safari / Chrome แล้วเลือก **Add to Home Screen** เพื่อใช้งานเป็นแอป

## โครงสร้างไฟล์หลัก
- `index.html` — หน้าหลักและโครง PWA
- `yam7.js` — เอนจินคำนวณและตัวสร้างหน้าผลลัพธ์ (Web-only)
- `app.js` — ตัวควบคุมหน้าเว็บ เมนู การตั้งค่าโหมดสี/ขนาดอักษร และการอัปเดต
- `loader.js`, `shim.js` — ตัวโหลดและชั้นเก็บข้อมูลผ่าน `localStorage`
- `sw.js` — Service Worker สำหรับใช้งานออฟไลน์ (`CACHE = "yam7-v3"`)
- `manifest.webmanifest`, `icon-*.png`, `apple-touch-icon.png`, `favicon-32.png` — ข้อมูลและไอคอน PWA
- `version.json` — เลขรุ่นและเวลาที่ build
- `tools/host_test.js` — ชุดทดสอบหน้าเว็บ (`node tools/host_test.js yam7.js`)
