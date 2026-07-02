# ตาชั่งคาดหวัง — Expected Value Inventory Planner

เว็บแอปคำนวณ **ค่าคาดหวัง (Expected Value)** เพื่อช่วยวางแผนว่าควรเตรียมสินค้าปริมาณเท่าไหร่ต่อวัน
โดยใช้ความน่าจะเป็นจากข้อมูลการขายจริง (บันทึกสินค้า → เก็บข้อมูลการขาย → คำนวณค่าคาดหวัง →
ดูคำแนะนำ/แดชบอร์ด/จำลองสถานการณ์ → ส่งออกรายงาน)

เป็นไฟล์ **static HTML/CSS/JS ไฟล์เดียว** ไม่ต้องมีเซิร์ฟเวอร์หรือฐานข้อมูลก็รันได้
ข้อมูลจะถูกเก็บไว้ในเบราว์เซอร์ของผู้ใช้เอง

## เปิดใช้งาน

### วิธีที่ 1 — เปิดในเครื่อง
ดับเบิลคลิกไฟล์ `index.html` เพื่อเปิดในเบราว์เซอร์ได้เลย ไม่ต้องติดตั้งอะไรเพิ่ม

### วิธีที่ 2 — เผยแพร่ผ่าน GitHub Pages (ฟรี)
1. สร้าง repository ใหม่บน GitHub แล้วอัปโหลดไฟล์ทั้งหมดในโฟลเดอร์นี้ขึ้นไป (หรือใช้คำสั่งด้านล่าง)
2. ไปที่ repository → `Settings` → `Pages`
3. หัวข้อ `Build and deployment` → Source เลือก **Deploy from a branch**
4. Branch เลือก `main` (หรือ `master`) และโฟลเดอร์ `/ (root)` → กด `Save`
5. รอสักครู่ จะได้ลิงก์เว็บรูปแบบ `https://<username>.github.io/<repo-name>/`
   เพราะไฟล์หลักชื่อ `index.html` แล้ว GitHub Pages จะเสิร์ฟเป็นหน้าแรกให้อัตโนมัติ

### คำสั่ง Git สำหรับอัปโหลดขึ้น GitHub ครั้งแรก
```bash
git init
git add .
git commit -m "Initial commit: ตาชั่งคาดหวัง expected value app"
git branch -M main
git remote add origin https://github.com/<username>/<repo-name>.git
git push -u origin main
```
(แทนที่ `<username>` และ `<repo-name>` ด้วยของจริง — ต้องสร้าง repository เปล่าบน GitHub ไว้ก่อน)

## โครงสร้างไฟล์

```
.
├── index.html   → ตัวเว็บแอปทั้งหมด (HTML+CSS+JS ไฟล์เดียว)
└── README.md    → ไฟล์นี้
```

## ฟีเจอร์หลัก

- **Home** — แนะนำระบบและหลักการทำงาน
- **Product** — บันทึกสินค้า ต้นทุน ราคาขาย และปริมาณทางเลือก
- **Sales Data** — บันทึกความต้องการลูกค้า/ยอดขายจริงรายวัน
- **EV Calculator** — สูตร E(x) พร้อมตารางผลตอบแทนและความน่าจะเป็นที่คำนวณอัตโนมัติ
- **Analysis** — ปริมาณที่เหมาะสมที่สุดและคำแนะนำต่อสินค้า
- **Dashboard** — กราฟความต้องการ กำไร เปรียบเทียบปริมาณ และกราฟค่าคาดหวังตามปริมาณต่อสินค้า
- **Simulation** — จำลองยอดขาย 1 วัน หรือเฉลี่ยหลายวันจากความน่าจะเป็นจริง
- **Report** — สรุปทุกอย่างพร้อมปุ่ม Export PDF

## เทคโนโลยีที่ใช้

Vanilla HTML/CSS/JavaScript, [Chart.js](https://www.chartjs.org/) สำหรับกราฟ,
[jsPDF](https://github.com/parallax/jsPDF) + [html2canvas](https://html2canvas.hertzen.com/) สำหรับ Export PDF
