# เสือภูเขาสเต็ก - ระบบ Pre-Order & Delivery

## ไฟล์ในโฟลเดอร์นี้
- `index.html` - เว็บแอปหลัก (พร้อมใช้งาน)
- `logo.png` - โลโก้ร้าน

## วิธี Deploy บน Cloudflare Pages

### ขั้นตอนที่ 1: สมัคร GitHub (ถ้ายังไม่มี)
1. ไปที่ https://github.com/signup
2. สมัครบัญชีฟรี

### ขั้นตอนที่ 2: สร้าง Repository บน GitHub
1. กดปุ่ม "+" มุมขวาบน → "New repository"
2. ตั้งชื่อ: tiger-steak-preorder
3. เลือก "Public"
4. กด "Create repository"
5. กด "uploading an existing file"
6. ลากไฟล์ index.html เข้าไป
7. กด "Commit changes"

### ขั้นตอนที่ 3: สมัคร Cloudflare (ถ้ายังไม่มี)
1. ไปที่ https://dash.cloudflare.com/sign-up
2. สมัครบัญชีฟรี

### ขั้นตอนที่ 4: Deploy บน Cloudflare Pages
1. Login เข้า Cloudflare Dashboard
2. เมนูซ้าย กด "Compute (Workers)" → "Workers & Pages"
3. กด "Create" → เลือกแท็บ "Pages"
4. กด "Connect to Git"
5. เลือก GitHub แล้ว Authorize
6. เลือก repository "tiger-steak-preorder"
7. ตั้งค่า Build:
   - Project name: tiger-steak-preorder
   - Build command: (เว้นว่าง)
   - Build output directory: /
8. กด "Save and Deploy"
9. รอ 1-2 นาที จะได้ URL เช่น:
   https://tiger-steak-preorder.pages.dev

### ขั้นตอนที่ 5: นำ URL ไปใส่ Rich Menu ของ LINE OA
1. เปิด LINE Official Account Manager
2. ไปที่ Rich Menu
3. สร้างปุ่ม "สั่งอาหารล่วงหน้า" หรือ "Delivery"
4. Action type: URL
5. ใส่ URL: https://tiger-steak-preorder.pages.dev

## การตั้งค่าหลังจาก Deploy
1. เปิดเว็บแอป กดปุ่ม "Admin" มุมขวาบน
2. ไปแท็บ "ตั้งค่า"
3. ตั้งค่าเวลาเปิด-ปิดร้านแต่ละวัน
4. ตั้งค่าเวลา Delivery แต่ละวัน
5. ใส่ลิงก์ QR Order จาก Super POS ทั้ง 20 โต๊ะ
6. กด "บันทึก"
