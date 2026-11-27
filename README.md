# TrueMoney Voucher API — Documentation & Examples

ระบบ API สำหรับตรวจสอบข้อมูลและรับเงินจากซองอั่งเปา TrueMoney Wallet (`/tmn/verify` และ `/tmn/redeem`)

> 🌐 **Online Documentation:** https://docs.nearbyshop.xyz  
> 🔗 **Base API URL:** `https://api.nearbyshop.xyz`

---

## 🔐 การยืนยันตัวตน (Authentication)

ส่ง API Key หรือ Bearer Token ใน Header ทุก Request:

```http
Authorization: Bearer YOUR_API_KEY
```

---

## 🚀 Endpoints

### 1. ตรวจสอบข้อมูลซอง (`POST /tmn/verify`)
ใช้ตรวจสอบรายละเอียดซองอั่งเปาโดยยังไม่กดรับเงินจริง

**Request (`application/json` หรือ `multipart/form-data`):**
```json
{
  "voucher": "https://gift.truemoney.com/campaign/?v=xxxxxxxxxxxxxxxxxx",
  "phone": "0812345678"
}
```

### 2. รับเงินจากซอง (`POST /tmn/redeem`)
ใช้กดรับเงินเข้าเบอร์ TrueMoney Wallet ที่ระบุ (รองรับ `dry_run: true` สำหรับทดสอบ)

**Request (`application/json` หรือ `multipart/form-data`):**
```json
{
  "voucher": "https://gift.truemoney.com/campaign/?v=xxxxxxxxxxxxxxxxxx",
  "phone": "0812345678",
  "dry_run": false
}
```

---

## 💻 ตัวอย่างการใช้งาน

### cURL
```bash
curl -X POST "https://api.nearbyshop.xyz/tmn/redeem" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "voucher": "https://gift.truemoney.com/campaign/?v=xxxxxxxxxxxxxxxxxx",
    "phone": "0812345678"
  }'
```

### Node.js (axios)
```javascript
const axios = require('axios');

async function redeemVoucher(voucherUrl, phone) {
  const res = await axios.post(
    'https://api.nearbyshop.xyz/tmn/redeem',
    { voucher: voucherUrl, phone },
    {
      headers: {
        Authorization: `Bearer ${process.env.NEARBY_API_KEY}`,
        'Content-Type': 'application/json'
      },
      timeout: 30000
    }
  );
  return res.data;
}
```

### PHP (cURL)
```php
<?php
$ch = curl_init('https://api.nearbyshop.xyz/tmn/redeem');
curl_setopt_array($ch, [
    CURLOPT_RETURNTRANSFER => true,
    CURLOPT_POST => true,
    CURLOPT_HTTPHEADER => [
        'Authorization: Bearer YOUR_API_KEY',
        'Content-Type: application/json'
    ],
    CURLOPT_POSTFIELDS => json_encode([
        'voucher' => 'https://gift.truemoney.com/campaign/?v=xxxxxxxxxxxxxxxxxx',
        'phone' => '0812345678'
    ])
]);
$response = curl_exec($ch);
curl_close($ch);
echo $response;
```

### Python (requests)
```python
import requests

resp = requests.post(
    "https://api.nearbyshop.xyz/tmn/redeem",
    headers={"Authorization": "Bearer YOUR_API_KEY"},
    json={
        "voucher": "https://gift.truemoney.com/campaign/?v=xxxxxxxxxxxxxxxxxx",
        "phone": "0812345678",
    },
    timeout=30,
)
print(resp.json())
```
