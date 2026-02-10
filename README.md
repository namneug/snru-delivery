# 🛵 SNRU Delivery — Prototype

> ต้นแบบแอปพลิเคชัน Express Delivery และ Food Delivery สำหรับพื้นที่มหาวิทยาลัยราชภัฏสกลนคร

![SNRU Delivery](https://img.shields.io/badge/SNRU-Delivery-2D8B4E?style=for-the-badge&logo=deliveroo&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react)
![Status](https://img.shields.io/badge/Status-Prototype-orange?style=flat-square)
![License](https://img.shields.io/badge/License-Academic_Research-blue?style=flat-square)

---

## 📖 เกี่ยวกับโปรเจค

SNRU Delivery เป็นต้นแบบ (Prototype) แอปพลิเคชันสำหรับบริการ Food Delivery และ Express Delivery ภายในพื้นที่มหาวิทยาลัยราชภัฏสกลนคร พัฒนาเป็นส่วนหนึ่งของงานวิจัย โดยมีจุดเด่นคือ:

- 🍜 **Food Delivery** — สั่งอาหารจากร้านค้าภายในมหาวิทยาลัย
- 📦 **Express Delivery** — ส่งพัสดุระหว่างอาคารภายในมหาวิทยาลัย
- 🚐 **Passenger Transport** — บริการรับส่งผู้โดยสาร (ส่วนลด 50% สำหรับผู้พิการ)
- 🪙 **Sakon Coins** — ระบบสะสมแต้มเพื่อแลกส่วนลด
- 🗺️ **Live Tracking** — ติดตามสถานะออเดอร์ + แผนที่ มรภ.สกลนคร
- 📊 **Built-in Evaluation** — แบบประเมินความพึงพอใจ + SUS ในตัว

---

## ✨ ฟีเจอร์ทั้งหมด

### 👤 โหมดลูกค้า (Customer)
- สมัครสมาชิก / เข้าสู่ระบบ พร้อม PDPA consent
- ค้นหาร้านค้า เมนู สถานที่
- สั่งอาหาร + เลือกจุดรับ (39 จุดใน มรภ.)
- ติดตามออเดอร์แบบ Real-time พร้อม Timeline แนวนอน
- แผนที่ OpenStreetMap + LIVE badge
- แชทกับร้านค้า / Rider
- รีวิว + ให้คะแนนร้าน
- ระบบแจ้งเตือน + คูปองส่วนลด
- ใบเสร็จออนไลน์
- Dark Mode

### 🏪 โหมดร้านค้า (Merchant) — PIN: 1234
- จัดการออเดอร์ (รับ / ปฏิเสธ / เสร็จสิ้น)
- ดูรายการคำสั่งซื้อ

### 🏍️ โหมด Rider — PIN: 5678
- รับงาน / ดูรายได้
- ติดตามงานส่ง

### 📊 ระบบประเมิน (Built-in)
- แบบประเมินความพึงพอใจ 16 ข้อ (4 ด้าน, Likert 5 ระดับ)
- System Usability Scale (SUS) 10 ข้อ
- สรุปสถิติอัตโนมัติ: Mean, S.D., SUS Score, เกรด A/B/C/D

---

## 🛠️ เทคโนโลยี

| เทคโนโลยี | รายละเอียด |
|-----------|-----------|
| React 18 | UI Framework |
| Babel Standalone | JSX Compilation |
| OpenStreetMap | แผนที่ |
| Netlify | Hosting |
| Single-file HTML | ไม่ต้อง build, deploy ได้ทันที |

---

## 🚀 วิธีใช้งาน

### เปิดทดสอบออนไลน์
👉 **[เปิด Prototype](https://gleaming-manatee-5baab9.netlify.app)**

### รันบนเครื่อง
```bash
# Clone repository
git clone https://github.com/namneung/snru-delivery.git

# เปิดไฟล์ index.html ในเบราว์เซอร์
open index.html
```

ไม่ต้องติดตั้งอะไรเพิ่ม — เปิดไฟล์ `index.html` ในเบราว์เซอร์ได้เลย!

---

## 📁 โครงสร้างไฟล์

```
snru-delivery/
├── index.html              # 🌐 Prototype (standalone HTML + React)
├── SNRUApp.jsx             # ⚛️ React source code
├── คู่มือการทดสอบ.md        # 📘 คู่มือสำหรับกลุ่มตัวอย่าง
└── README.md               # 📖 เอกสารนี้
```

---

## 📋 การเก็บข้อมูลวิจัย

ต้นแบบนี้มีแบบประเมินในตัว สำหรับเก็บข้อมูลจากกลุ่มตัวอย่าง:

1. ทดสอบฟีเจอร์ตามคู่มือ
2. กดปุ่ม **📊 Feedback** ที่หน้าแรก
3. ตอบแบบประเมินความพึงพอใจ (16 ข้อ) → SUS (10 ข้อ)
4. ดูสรุปสถิติ Mean / S.D. / SUS Score
5. ถ่ายภาพหน้าจอส่งผู้วิจัย

### เกณฑ์แปลผล

**ความพึงพอใจ:** 4.51-5.00 มากที่สุด | 3.51-4.50 มาก | 2.51-3.50 ปานกลาง

**SUS Score:** 80.3+ = A (Excellent) | 68-80.3 = B (Good) | 51-68 = C (OK) | <51 = D (Poor)

---

## 🏫 ร้านค้าในระบบ

| ร้าน | หมวด | สถานที่ |
|------|------|---------|
| ร้านพวงแสด | ข้าวราดแกง | อาคาร 2 คณะครุศาสตร์ |
| คำหอม | ก๋วยเตี๋ยว | โรงอาหารทานตะวัน |
| แม่หวาน | ของหวาน | โรงอาหารทานตะวัน |
| Fresh Me | เครื่องดื่ม | โรงอาหารทานตะวัน |
| ป้าแจ่ม ก๋วยเตี๋ยว | ก๋วยเตี๋ยว | อาคาร 2 คณะครุศาสตร์ |
| ลุงดำ ข้าวมันไก่ | ข้าวราดแกง | อาคาร 13 คณะเทคโนโลยีอุตสาหกรรม |

---

## 📜 สิทธิ์และความเป็นส่วนตัว

- โปรเจคนี้พัฒนาเพื่อ **งานวิจัยทางวิชาการ** เท่านั้น
- ข้อมูลการประเมินได้รับการคุ้มครองตาม **PDPA พ.ศ. 2562**
- ไม่มีการเก็บข้อมูลส่วนบุคคลจริงใน Prototype
- ติดต่อผู้วิจัย: **namneung@snru.ac.th**

---

## 🙏 กิตติกรรมประกาศ

พัฒนาโดยนักศึกษา/บุคลากร มหาวิทยาลัยราชภัฏสกลนคร

<p align="center">
  <b>มหาวิทยาลัยราชภัฏสกลนคร</b><br>
  Sakon Nakhon Rajabhat University
</p>
