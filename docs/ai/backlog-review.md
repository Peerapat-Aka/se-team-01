# ตรวจร่าง Backlog ของทีม (`docs/ai/backlog-draft.md`)

คู่ A (`Panussu`) และ B (`Peerapat-Aka`) ตรวจร่าง backlog เทียบกับ `docs/intent/product.md` และเกณฑ์ SMART พร้อมยืนยันกับ customer proxy แล้ว

| บรรทัดในร่าง | สิ่งที่พบ | ตัดสิน |
|---|---|---|
| Story 1–2 · Search & Borrow request | ตรงตามปัญหาหลักของลูกค้าและคุมกติกายืมไม่เกิน 7 วัน แต่ยังเปิดช่องให้ส่งคำขอซ้ำสำหรับชิ้นเดียวกันได้ถ้าไม่จำกัด | **แก้** ระบุให้ชัดเจนใน Sad path ของ Story 2 ว่าห้ามส่งคำขอซ้ำสำหรับอุปกรณ์ชิ้นเดิมขณะที่คำขอเดิมยังค้างอยู่ (customer proxy ยืนยันแล้ว) |
| Story 3–4 · Approve & Return | ครอบคลุมบทบาท Lab Staff และการคืนอุปกรณ์พร้อมตรวจสภาพครบถ้วนตาม SMART | **เก็บ** Story 3 และ Story 4 โดยคงเกณฑ์ตรวจ stock และสถานะก่อนเปลี่ยนค่า |
| Story 5 · Email notifications | ตรงกับส่วนเชื่อมต่อภายนอก (campus Email/SMTP) แต่ยังไม่ได้กำหนดวันเตือนล่วงหน้าตาม Open question ข้อ 2 | **แก้** ยืนยันกับ customer proxy แล้วให้ส่งอีเมลเตือนล่วงหน้า 1 วันก่อนครบกำหนดคืน |
| Story 6 · Overdue list & reminder | รวมทั้งดูรายการค้างส่งและสั่งส่งแจ้งเตือนไว้ในเรื่องเดียว ทำให้ขนาดใหญ่ (`points:5`) | **เก็บ** เป็น 5 points ใน Icebox ก่อน แล้วค่อยพิจารณาแตกเป็นเรื่องย่อยใน requirements clinic สัปดาห์ที่ 5 |
| Story 7 · Scan QR code mobile app | ลูกค้าไม่ได้ขอแอปมือถือหรือระบบสแกน QR ใน intent | **ตัด** Story 7 ออกจาก backlog |
| Story 8 · Late return fines & payment | ลูกค้าไม่ได้ขอระบบคิดค่าปรับหรือ payment gateway ใน intent | **ตัด** Story 8 ออกจาก backlog |

**สรุปการตัดสิน:** แก้ 2 · ตัด 2 · เก็บ 2 (รวม 6 แถว — เหลือ story ที่ยืนยันเข้า Backlog/Icebox ทั้งหมด 6 เรื่อง)

**Customer proxy ยืนยันแล้ว (2026-12-09):**
1. ไม่อนุญาตให้ส่งคำขอ `Pending` ซ้ำสำหรับอุปกรณ์ชิ้นเดียวกันในเวลาเดียวกัน
2. ส่งอีเมลแจ้งเตือนล่วงหน้า 1 วันก่อนถึงกำหนดคืน
3. ยืนยันลำดับความสำคัญจาก Search → Borrow Request → Staff Approve/Reject → Return → Email Notification → Overdue List
