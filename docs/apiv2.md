# VerifiedSMS API v2 — Developer Documentation

**Base URL:** `https://verifiedsms.com/api/v2`

All endpoints support clean URLs (`/api/v2/send`) or file-based URLs (`/api/v2/send.php`).

---

## Table of Contents

1. [Authentication](#authentication)
2. [IP Whitelisting](#ip-whitelisting)
3. [Rate Limiting](#rate-limiting)
4. [Endpoints](#endpoints)
   - [Send SMS](#send-sms)
   - [Check Delivery Status](#check-delivery-status)
   - [Check Balance](#check-balance)
   - [SMS History](#sms-history)
   - [Validate Numbers](#validate-numbers)
   - [Usage Statistics](#usage-statistics)
   - [Validate API Key](#validate-api-key)
5. [Webhooks](#webhooks)
6. [Error Codes Reference](#error-codes-reference)
7. [Phone Number Formats](#phone-number-formats)
8. [SMS Types](#sms-types)
9. [Sensitive Mode](#sensitive-mode)
10. [Code Examples](#code-examples)

---

## Standard Response Format

Every API response follows exactly one format:

**Success:**
```json
{
  "status": "success",
  "message": "Human-readable description",
  "code": "SUCCESS",
  "data": { ... }
}
```

**Error:**
```json
{
  "status": "error",
  "message": "Human-readable description",
  "code": "ERROR_CODE"
}
```

| Field     | Always present | Description |
|-----------|----------------|-------------|
| `status`  | Yes | `"success"` or `"error"` |
| `message` | Yes | Human-readable text |
| `code`    | Yes | Machine-readable constant (uppercase, underscore) |
| `data`    | Only on success | Response payload |

---

## Authentication

Every request requires your API key passed as the `key` parameter.

| Parameter | Type   | Required | Description          |
|-----------|--------|----------|----------------------|
| `key`     | string | Yes      | Your VerifiedSMS API key |

**API Key Format:** `VERIFIEDSMS` + 32 hex characters  
**Example:** `VERIFIEDSMSa1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4`

Find your key in **Dashboard → API Key**.

> **Security:** Never expose your API key in client-side JavaScript, public repos, or mobile apps. If compromised, regenerate immediately from the dashboard.

---

## IP Whitelisting

Restrict API access by IP address. Configure allowed IPs in **Dashboard → Settings → IP Whitelist**.

### Configuration

Your IP whitelist is a comma-separated list of CIDRs:

| Format | Example | Meaning |
|--------|---------|---------|
| `0.0.0.0/0` | Allow all IPs (default) |
| `/32` | `10.10.10.10/32` | Single IP only |
| `/24` | `10.10.10.0/24` | IP range (256 addresses) |
| `/16` | `192.168.0.0/16` | Large range (65,536 addresses) |
| Multiple | `10.0.0.0/8,192.168.1.0/24` | Comma-separated |

### Behavior

- **Default:** `0.0.0.0/0` — all IPs allowed (backward compatible)
- **After change:** Takes effect immediately on next API request
- **Blocked response:** HTTP `403` with error message including your IP

### Blocked Response

```json
{
  "status": "error",
  "message": "Access denied. Your IP is not in the allowed IP list. Configure allowed IPs in Dashboard → Settings.",
  "code": "IP_NOT_ALLOWED"
}
```

### Security Notes

- Your client IP is detected from `X-Forwarded-For` or `X-Real-IP` headers (for proxied requests)
- All API endpoints are protected: send, status, balance, history, validate, usage, validate_key
- IP changes are logged for security auditing
- Use `0.0.0.0/0` if you don't need IP restriction (default)

---

## Rate Limiting

- **Limit:** 100 requests per hour per API key
- **Scope:** Applies to all endpoints
- **Exceeded:** Returns HTTP `429`

```json
{
  "status": "error",
  "message": "Rate limit exceeded. Please try again later",
  "code": "RATE_LIMITED"
}
```

---

## Endpoints

### Send SMS

```
POST /api/v2/send
```

Send SMS to one or more Nepali mobile numbers. NTC and Ncell numbers are automatically detected and routed as separate gateway calls.

#### Request Parameters

| Parameter   | Type    | Required | Description |
|-------------|---------|----------|-------------|
| `key`       | string  | Yes      | Your API key |
| `destination` | string | Yes     | Phone number(s), comma-separated |
| `message`   | string  | Yes      | SMS content (1–1600 characters) |
| `type`      | integer | No       | `1` = Normal English (default), `2` = Unicode Nepali |
| `sensitive` | string  | No       | `"true"` = Don't store message content. Default: `"false"` |

#### Phone Number Formats Accepted

- `98XXXXXXXX` — local format
- `+97798XXXXXXXX` — international with +
- `97798XXXXXXXX` — international without +
- `0097798XXXXXXXX` — international with 00

Multiple numbers: `98XXXXXXXX,97798YYYYYYYY` (comma-separated, no spaces)

#### Success Response — `200 OK`

```json
{
  "status": "success",
  "message": "SMS sent successfully",
  "code": "SUCCESS",
  "data": {
    "message_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "sms_count": 2,
    "cost": "2.00",
    "new_balance": "98.00"
  }
}
```

| Field         | Type    | Description |
|---------------|---------|-------------|
| `message_id`  | string  | UUID for delivery tracking |
| `sms_count`   | integer | Number of SMS segments charged |
| `cost`        | string  | Total cost in Rs. |
| `new_balance` | string  | Balance after this send |

#### Error Responses

**400 — Missing parameters:**
```json
{
  "status": "error",
  "message": "Missing required parameters (key, destination, message)",
  "code": "MISSING_PARAMS"
}
```

**400 — Invalid phone numbers:**
```json
{
  "status": "error",
  "message": "No valid Nepali phone numbers. Use format: 98XXXXXXXX, +97798XXXXXXXX, 97798XXXXXXXX",
  "code": "INVALID_PHONE"
}
```

**402 — Insufficient balance:**
```json
{
  "status": "error",
  "message": "Insufficient balance. Required: 2.00, Available: 1.50",
  "code": "INSUFFICIENT_BALANCE"
}
```

**502 — Gateway error:**
```json
{
  "status": "error",
  "message": "SMS service temporarily unavailable. Please try again in a few minutes.",
  "code": "SERVICE_UNAVAILABLE",
  "data": {
    "message_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
  }
}
```

> **Note:** A `message_id` is returned even on gateway failure so you can track the attempt in your logs.

---

### Check Delivery Status

```
GET /api/v2/status
```

Check the delivery status of a sent message.

#### Request Parameters

| Parameter    | Type   | Required | Description |
|--------------|--------|----------|-------------|
| `key`        | string | Yes      | Your API key |
| `message_id` | string | Yes      | UUID from send response |

#### Example Request

```
GET /api/v2/status?key=YOUR_API_KEY&message_id=a1b2c3d4-e5f6-7890-abcd-ef1234567890
```

#### Success Response — `200 OK`

```json
{
  "status": "success",
  "message": "Message status retrieved",
  "code": "SUCCESS",
  "data": {
    "message_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "destination": "97798XXXXXXXX",
    "message": "Your OTP is 123456",
    "status": "sent",
    "delivery_status": "delivered",
    "cost": "1.00",
    "created_at": "2026-06-03 12:00:00",
    "accepted_at": "2026-06-03 12:00:01",
    "delivered_at": "2026-06-03 12:02:00"
  }
}
```

> If message was sent with `sensitive=true`, the `message` field is omitted.

#### Delivery Statuses

| Status      | Meaning                                  | Timeline     |
|-------------|------------------------------------------|--------------|
| `pending`   | Queued, waiting to send to gateway       | Immediate    |
| `accepted`  | Gateway confirmed receipt                | ~1 second    |
| `delivered` | Confirmed delivered to handset (estimated) | 2–5 minutes |
| `failed`    | Gateway rejected (invalid number, etc.)  | Immediate    |

> **Note:** Delivery confirmation is best-effort. The Easy gateway accepts messages but does not provide full delivery receipts (DLR). The `delivered` status is set after a 2-minute timeout following `accepted`.

---

### Check Balance

```
GET /api/v2/balance
```

Returns your current account balance.

#### Request Parameters

| Parameter | Type   | Required | Description |
|-----------|--------|----------|-------------|
| `key`     | string | Yes      | Your API key |

#### Example Request

```
GET /api/v2/balance?key=YOUR_API_KEY
```

#### Success Response — `200 OK`

```json
{
  "status": "success",
  "message": "Balance retrieved",
  "code": "SUCCESS",
  "data": {
    "balance": "100.00"
  }
}
```

---

### SMS History

```
GET /api/v2/history
```

Get your SMS sending history with pagination, date range, and status filters.

#### Request Parameters

| Parameter  | Type    | Required | Description |
|------------|---------|----------|-------------|
| `key`      | string  | Yes      | Your API key |
| `page`     | integer | No       | Page number (default: `1`) |
| `limit`    | integer | No       | Results per page (default: `50`, max: `100`) |
| `date_from`| string  | No       | Start date `YYYY-MM-DD` |
| `date_to`  | string  | No       | End date `YYYY-MM-DD` |
| `status`   | string  | No       | Filter: `sent`, `failed`, `pending` |
| `search`   | string  | No       | Search by destination or message content |

#### Example Request

```
GET /api/v2/history?key=YOUR_API_KEY&page=1&limit=25&status=sent&date_from=2026-06-01&date_to=2026-06-30
```

#### Success Response — `200 OK`

```json
{
  "status": "success",
  "message": "SMS history retrieved",
  "code": "SUCCESS",
  "data": {
    "history": [
      {
        "uuid": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
        "destination": "97798XXXXXXXX",
        "message": "Your OTP is 123456",
        "type": 1,
        "status": "sent",
        "delivery_status": "delivered",
        "cost": "1.00",
        "created_at": "2026-06-03 12:00:00"
      },
      {
        "uuid": "b2c3d4e5-f6a7-8901-bcde-f12345678901",
        "destination": "97798YYYYYYYY",
        "status": "sent",
        "delivery_status": "accepted",
        "cost": "1.00",
        "created_at": "2026-06-03 11:30:00"
      }
    ],
    "pagination": {
      "total": 100,
      "page": 1,
      "per_page": 25,
      "total_pages": 4
    }
  }
}
```

> Messages sent with `sensitive=true` have no `message` field.

---

### Validate Numbers

```
POST /api/v2/validate
```

Validate Nepali phone numbers before sending. Returns valid and invalid numbers separately.

#### Request Parameters

| Parameter   | Type   | Required | Description |
|-------------|--------|----------|-------------|
| `key`       | string | Yes      | Your API key |
| `destination` | string | Yes    | Phone number(s), comma-separated |

#### Example Request

```
POST /api/v2/validate
Content-Type: application/x-www-form-urlencoded

key=YOUR_API_KEY&destination=98XXXXXXXX,12345,abc,97798YYYYYYYY
```

#### Success Response — `200 OK`

```json
{
  "status": "success",
  "message": "Number validation complete",
  "code": "SUCCESS",
  "data": {
    "valid": ["97798XXXXXXXX", "97798YYYYYYYY"],
    "invalid": ["12345", "abc"]
  }
}
```

---

### Usage Statistics

```
GET /api/v2/usage
```

Get daily or monthly SMS usage statistics.

#### Request Parameters

| Parameter | Type   | Required | Description |
|-----------|--------|----------|-------------|
| `key`     | string | Yes      | Your API key |
| `period`  | string | No       | `daily` (default) or `monthly` |

#### Success Response — `200 OK`

**Daily:**
```json
{
  "status": "success",
  "message": "Usage stats retrieved",
  "code": "SUCCESS",
  "data": {
    "period": "daily",
    "total_sms": 150,
    "total_cost": "150.00",
    "stats": [
      { "date": "2026-06-03", "sms_count": 25, "total_cost": "25.00" },
      { "date": "2026-06-02", "sms_count": 40, "total_cost": "40.00" }
    ]
  }
}
```

**Monthly:**
```json
{
  "status": "success",
  "message": "Usage stats retrieved",
  "code": "SUCCESS",
  "data": {
    "period": "monthly",
    "total_sms": 1500,
    "total_cost": "1500.00",
    "stats": [
      { "month": "2026-06", "sms_count": 500, "total_cost": "500.00" },
      { "month": "2026-05", "sms_count": 1000, "total_cost": "1000.00" }
    ]
  }
}
```

---

### Validate API Key

```
GET /api/v2/validate_key
```

Check if an API key is valid and active.

#### Request Parameters

| Parameter | Type   | Required | Description |
|-----------|--------|----------|-------------|
| `key`     | string | Yes      | Your API key |

#### Success Response — `200 OK`

```json
{
  "status": "success",
  "message": "API key is valid",
  "code": "SUCCESS",
  "data": {
    "balance": "100.00"
  }
}
```

---

## Webhooks

Receive real-time delivery status updates via HTTP POST callbacks. Configure your webhook URL in **Dashboard → Settings**.

### Webhook Payload

```json
{
  "event": "sms.delivered",
  "message_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "status": "delivered",
  "destination": "97798XXXXXXXX",
  "timestamp": "2026-06-03T12:02:00+05:45"
}
```

| Field        | Type   | Description |
|--------------|--------|-------------|
| `event`      | string | Always `sms.delivered` |
| `message_id` | string | UUID of the message |
| `status`     | string | New delivery status |
| `destination` | string | Recipient number |
| `timestamp`  | string | ISO 8601 timestamp with timezone |

### Verifying Webhook Signatures

Each webhook request includes an `X-VerifiedSMS-Signature` header containing an HMAC-SHA256 signature of the request body.

**To verify:**

```
expected = HMAC-SHA256(request_body, your_webhook_secret)
if expected == X-VerifiedSMS-Signature header:
    process webhook
else:
    reject (401)
```

**PHP:**
```php
$payload = file_get_contents('php://input');
$signature = $_SERVER['HTTP_X_VERIFIEDSMS_SIGNATURE'];
$expected = hash_hmac('sha256', $payload, 'YOUR_WEBHOOK_SECRET');

if (hash_equals($expected, $signature)) {
    $data = json_decode($payload, true);
    // Process delivery update
    echo 'OK';
} else {
    http_response_code(401);
}
```

**Python (Flask):**
```python
import hmac, hashlib

payload = request.get_data()
signature = request.headers.get('X-VerifiedSMS-Signature')
expected = hmac.new(b'YOUR_WEBHOOK_SECRET', payload, hashlib.sha256).hexdigest()

if hmac.compare_digest(expected, signature):
    data = json.loads(payload)
    # Process delivery update
    return 'OK', 200
else:
    return 'Unauthorized', 401
```

**Node.js (Express):**
```javascript
const crypto = require('crypto');

const payload = JSON.stringify(req.body);
const signature = req.headers['x-verifiedsms-signature'];
const expected = crypto
    .createHmac('sha256', 'YOUR_WEBHOOK_SECRET')
    .update(payload)
    .digest('hex');

if (signature === expected) {
    // Process delivery update
    res.sendStatus(200);
} else {
    res.sendStatus(401);
}
```

### Testing Webhooks

Use [webhook.site](https://webhook.site) during development. Copy the temporary URL into your Dashboard Settings.

### Webhook Retry Policy

- Failed webhooks (non-2xx response or timeout) are **not** retried
- Ensure your endpoint responds with `200 OK` within 5 seconds

---

## Error Codes Reference

Every error response includes a `code` field. Use this code to handle errors programmatically.

### Client Errors (4xx)

| Code | HTTP | Message |
|------|------|---------|
| `MISSING_PARAMS` | 400 | Missing required parameters |
| `INVALID_PHONE` | 400 | No valid Nepali phone numbers |
| `INVALID_MESSAGE` | 400 | Message length invalid |
| `INVALID_API_KEY` | 400 | API key format is invalid |
| `UNAUTHORIZED` | 401 | Invalid or inactive API key |
| `INSUFFICIENT_BALANCE` | 402 | Account balance too low |
| `IP_NOT_ALLOWED` | 403 | Client IP not in whitelist |
| `METHOD_NOT_ALLOWED` | 405 | Wrong HTTP method (GET vs POST) |
| `RATE_LIMITED` | 429 | Too many requests (100/hour limit) |

### Server Errors (5xx)

| Code | HTTP | Meaning |
|------|------|---------|
| `SERVER_ERROR` | 500 | Internal server error |
| `SERVICE_UNAVAILABLE` | 502 | SMS provider/gateway issue — retry later |

### Success

| Code | HTTP | Meaning |
|------|------|---------|
| `SUCCESS` | 200 | Request processed successfully |

### Handling Errors in Code

**PHP:**
```php
$response = json_decode($responseBody, true);

if ($response['code'] === 'INSUFFICIENT_BALANCE') {
    // top up balance
} elseif ($response['code'] === 'SERVICE_UNAVAILABLE') {
    // retry after delay
} elseif ($response['code'] !== 'SUCCESS') {
    // other error
}
```

**Python:**
```python
data = response.json()

if data['code'] == 'INSUFFICIENT_BALANCE':
    # top up balance
elif data['code'] == 'SERVICE_UNAVAILABLE':
    # retry after delay
elif data['code'] != 'SUCCESS':
    # other error
```

> **Note:** The `message` field is for humans. Always use the `code` field for programmatic error handling.

---

## Phone Number Formats

### Accepted Input Formats

| Format | Example | Normalized To |
|--------|---------|---------------|
| Local | `98XXXXXXXX` | `97798XXXXXXXX` |
| International + | `+97798XXXXXXXX` | `97798XXXXXXXX` |
| International 977 | `97798XXXXXXXX` | `97798XXXXXXXX` |
| International 00 | `0097798XXXXXXXX` | `97798XXXXXXXX` |

### Operator Detection

| Prefix | Operator |
|--------|----------|
| `980`, `981`, `982`, `983` | Ncell |
| `984`, `985`, `986`, `987`, `988` | NTC (Nepal Telecom) |

- Numbers are automatically detected and sent as separate gateway calls
- NTC and Ncell messages are sent individually with `source=none`
- Only Nepali numbers (starting with `977` prefix after normalization) are accepted

---

## SMS Types

| Type | Name    | Characters per SMS | Cost per Segment | Use Case |
|------|---------|-------------------|------------------|----------|
| `1`  | Normal  | 160                | Rs. 1.00         | English text, OTPs |
| `2`  | Unicode | 70                 | Rs. 1.00         | Nepali/Devanagari text |

### SMS Counting

- **Type 1 (Normal):** 160 characters per SMS segment. Messages >160 chars are split into 160-char parts.
- **Type 2 (Unicode):** 70 characters per SMS segment. Messages >70 chars are split into 70-char parts.
- Each segment is charged separately.

**Example:** A 300-character English message = `ceil(300/160)` = 2 segments = Rs. 2.00

---

## Sensitive Mode

Pass `sensitive=true` (as a string) in your send request to prevent message content from being stored.

### Behavior

| Feature | Normal | Sensitive |
|---------|--------|-----------|
| Message stored in DB | Yes | No (empty) |
| Visible in history API | Yes | No |
| Visible in dashboard logs | Yes | No |
| Resend on failure | Yes | No (blocked) |
| Delivery tracking | Yes | Yes |
| Webhooks | Yes | Yes |

### When to Use

- OTPs and verification codes
- Password reset messages
- Any confidential content

> **Warning:** When using sensitive mode, you **must** store the `message_id` yourself if you need to check delivery status later. The message content cannot be recovered.

---

## Code Examples

### PHP

```php
<?php
// Send SMS
$ch = curl_init('https://verifiedsms.com/api/v2/send');
curl_setopt_array($ch, [
    CURLOPT_POST           => true,
    CURLOPT_RETURNTRANSFER => true,
    CURLOPT_POSTFIELDS     => [
        'key'        => 'YOUR_API_KEY',
        'destination' => '98XXXXXXXX',
        'message'     => 'Your OTP is 123456',
        'type'        => 1,
    ],
]);

$response = json_decode(curl_exec($ch), true);
curl_close($ch);

if ($response['status'] === 'success') {
    $messageId = $response['data']['message_id'];
    echo "Sent! Message ID: $messageId\n";
    echo "Cost: Rs. {$response['data']['cost']}\n";
    echo "Balance: Rs. {$response['data']['new_balance']}\n";
} else {
    echo "Error: {$response['message']}\n";
}

// Check status
$statusCh = curl_init("https://verifiedsms.com/api/v2/status?key=YOUR_API_KEY&message_id=$messageId");
curl_setopt($statusCh, CURLOPT_RETURNTRANSFER, true);
$status = json_decode(curl_exec($statusCh), true);
curl_close($statusCh);

echo "Delivery: {$status['data']['delivery_status']}\n";
```

### Python

```python
import requests

# Send SMS
r = requests.post('https://verifiedsms.com/api/v2/send', data={
    'key':        'YOUR_API_KEY',
    'destination': '98XXXXXXXX',
    'message':     'Your OTP is 123456',
    'type':        1,
})

data = r.json()
if data['status'] == 'success':
    message_id = data['data']['message_id']
    print(f"Sent! Message ID: {message_id}")
    print(f"Cost: Rs. {data['data']['cost']}")
else:
    print(f"Error: {data['message']}")

# Check status
r2 = requests.get('https://verifiedsms.com/api/v2/status', params={
    'key':        'YOUR_API_KEY',
    'message_id': message_id,
})
status = r2.json()
print(f"Delivery: {status['data']['delivery_status']}")
```

### Node.js

```javascript
const axios = require('axios');

const BASE = 'https://verifiedsms.com/api/v2';

async function sendSMS() {
    try {
        const { data } = await axios.post(`${BASE}/send`, {
            key:         'YOUR_API_KEY',
            destination: '98XXXXXXXX',
            message:     'Your OTP is 123456',
            type:        1,
        });

        console.log(`Sent! Message ID: ${data.data.message_id}`);
        console.log(`Cost: Rs. ${data.data.cost}`);

        // Check status
        const { data: status } = await axios.get(`${BASE}/status`, {
            params: { key: 'YOUR_API_KEY', message_id: data.data.message_id }
        });

        console.log(`Delivery: ${status.data.delivery_status}`);
    } catch (err) {
        console.error(err.response?.data?.message || err.message);
    }
}

sendSMS();
```

### cURL

```bash
# Send SMS
curl -X POST "https://verifiedsms.com/api/v2/send" \
  -d "key=YOUR_API_KEY" \
  -d "destination=98XXXXXXXX" \
  -d "message=Your OTP is 123456" \
  -d "type=1"

# Check status
curl "https://verifiedsms.com/api/v2/status?key=YOUR_API_KEY&message_id=MESSAGE_ID"

# Check balance
curl "https://verifiedsms.com/api/v2/balance?key=YOUR_API_KEY"

# History with filters
curl "https://verifiedsms.com/api/v2/history?key=YOUR_API_KEY&page=1&limit=25&status=sent"

# Validate numbers
curl -X POST "https://verifiedsms.com/api/v2/validate" \
  -d "key=YOUR_API_KEY" \
  -d "destination=98XXXXXXXX,12345"

# Usage stats
curl "https://verifiedsms.com/api/v2/usage?key=YOUR_API_KEY&period=daily"
```

### Go

```go
package main

import (
    "fmt"
    "io"
    "net/http"
    "net/url"
)

func main() {
    // Send SMS
    data := url.Values{}
    data.Set("key", "YOUR_API_KEY")
    data.Set("destination", "98XXXXXXXX")
    data.Set("message", "Your OTP is 123456")
    data.Set("type", "1")

    resp, _ := http.PostForm("https://verifiedsms.com/api/v2/send", data)
    body, _ := io.ReadAll(resp.Body)
    fmt.Println(string(body))
}
```

---

## Best Practices

1. **Store `message_id`** — Always save the UUID from send responses for delivery tracking and auditing.

2. **Use webhooks** — Set up webhooks for real-time delivery updates instead of polling `/status`.

3. **Validate first** — Use `/validate` before sending to check phone numbers and avoid wasting balance on invalid numbers.

4. **Check balance** — Call `/balance` before bulk sends to ensure sufficient credit.

5. **Use sensitive mode** — For OTPs, passwords, and confidential messages, always pass `sensitive=true`.

6. **Handle errors gracefully** — Implement retry logic with exponential backoff for `5xx` errors. Don't retry `4xx` errors (fix the request instead).

7. **Respect rate limits** — At 100 requests/hour, batch operations where possible. Monitor your usage with `/usage`.

---

## Endpoints Summary

| Method | Endpoint         | Purpose                   |
|--------|------------------|---------------------------|
| POST   | `/api/v2/send`   | Send SMS                  |
| GET    | `/api/v2/status` | Check delivery status     |
| GET    | `/api/v2/balance`| Check account balance     |
| GET    | `/api/v2/history`| SMS history with filters  |
| POST   | `/api/v2/validate`| Validate phone numbers   |
| GET    | `/api/v2/usage`  | Usage statistics          |
| GET    | `/api/v2/validate_key` | Validate API key   |

---

*VerifiedSMS API v2 — Built for Nepali SMS delivery*
