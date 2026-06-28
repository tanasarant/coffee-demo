# Barista Queue — หน้าจอคิวออเดอร์เครื่องดื่ม

หน้าจอสำหรับบาริสต้าดูคิวออเดอร์ 1 ออเดอร์ต่อหน้าจอ

## เว็บไซต์
https://coffee-demo-gilt.vercel.app/

## เป็นส่วนหนึ่งของระบบ

* **LINE Chatbot:** Backend

* **Google Sheets:** Database

* **หน้าจอนี้:** Frontend UI

## สถาปัตยกรรม

1. ลูกค้า

2. LINE Chatbot (LLM)

3. Google Sheets + GAS

4. หน้าจอนี้ (Deploy บน Vercel)

## ตั้งค่าก่อนใช้

แก้ `GAS_CONFIG` ในไฟล์ `index.html`:

```javascript
const GAS_CONFIG = {
  WEBAPP_URL: 'https://script.google.com/macros/s/DEPLOYMENT_ID/exec',
  SHEET_NAME: 'Orders',
  USE_MOCK: false,        // เปลี่ยนเป็น false เมื่อเชื่อมต่อจริง
  REFRESH_INTERVAL: 15000 // ดึงข้อมูลใหม่ทุก 15 วินาที
};
```

### สิ่งที่ต้องทำฝั่ง GAS (Google Apps Script)

#### `doGet` — ดึงออเดอร์

* รับพารามิเตอร์ `?action=getOrders&sheet=Orders`

* อ่านข้อมูลจาก Google Sheet และส่งกลับเป็น JSON array

#### `doPost` — อัปเดตฟิลด์

* รับ JSON body ตัวอย่างเช่น:

  ```json
  { 
    "action": "updateOrder", 
    "orderId": 701, 
    "field": "สถานะ", 
    "value": "เสร็จแล้ว", 
    "sheet": "Orders" 
  }
  ```

* ค้นหาแถวตามหมายเลขออเดอร์ และอัปเดตค่าฟิลด์ที่ระบุ

### โครงสร้าง JSON ที่ GAS ต้องส่งมา

```json
[
  {
    "id": 701,
    "customerName": "ชื่อไลน์ลูกค้า",
    "drinks": "อเมริกาโน่เย็นไม่หวาน 1\nชาไทยหวานน้อย 2",
    "total": 120,
    "status": "รับออเดอร์",
    "paidStatus": "รอตรวจสอบ",
    "paymentMethod": "โอนเงิน",
    "slipTime": "2026-06-10 20:30:00",
    "slipUrl": "https://drive.google.com/file/d/xxx/view"
  }
]
```

## ฟิลด์สำคัญ

| ฟิลด์ | ค่าที่เป็นไปได้ | ใครกรอก |
| :--- | :--- | :--- |
| `status` | รับออเดอร์, เสร็จแล้ว, ส่งแล้ว | บาริสต้า (หน้าจอนี้) |
| `paidStatus` | รอตรวจสอบ, Y, N | บาริสต้า (หน้าจอนี้) |
| `paymentMethod` | เงินสด, โอนเงิน, สแกนไทยช่วยไทย | แชทบอท หรือ บาริสต้า |
| `slipUrl` | URL รูปสลิป (Google Drive) | แชทบอท |

## การ Deploy

Push ขึ้น GitHub แล้วเชื่อมต่อกับ Vercel โดยตรง (รองรับ Static site โดยใช้ไฟล์ `index.html`)

## Keyboard Shortcuts

* **← / → :** สลับออเดอร์

* **Enter :** เปิดคิดเงิน

* **1 :** เลื่อนสถานะไปข้างหน้า

* **Esc :** ปิด Modal
