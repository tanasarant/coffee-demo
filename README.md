# Barista Queue — หน้าจอคิวออเดอร์เครื่องดื่ม

หน้าจอสำหรับบาริสต้าดูคิวออเดอร์ 1 ออเดอร์ต่อหน้าจอ

## เป็นส่วนหนึ่งของระบบ
* **LINE Chatbot:** Backend
* **Google Sheets:** Database
* **หน้าจอนี้:** Frontend UI

## สถาปัตยกรรม
1. ลูกค้า
2. LINE Chatbot (LLM)
3. Google Sheets + GAS
4. หน้าจอนี้ ([Deploy บน Vercel](https://coffee-demo-gilt.vercel.app/))

## ตั้งค่าก่อนใช้

แก้ `GAS_CONFIG` ในไฟล์ `index.html`:

```javascript
const GAS_CONFIG = {
  WEBAPP_URL: '[https://script.google.com/macros/s/DEPLOYMENT_ID/exec](https://script.google.com/macros/s/DEPLOYMENT_ID/exec)',
  SHEET_NAME: 'Orders',
  USE_MOCK: false,        // เปลี่ยนเป็น false เมื่อเชื่อมต่อจริง
  REFRESH_INTERVAL: 15000 // ดึงข้อมูลใหม่ทุก 15 วินาที
};
