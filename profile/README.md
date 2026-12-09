<div align="center">

<img src="https://raw.githubusercontent.com/envoisms/.github/main/profile/logo.png" alt="EnvoiSMS" width="96" height="96" />

# EnvoiSMS.ma

### Communicate differently. — SMS, OTP & WhatsApp Business API built in Morocco for Africa

[![Website](https://img.shields.io/badge/Website-envoisms.ma-c6ff3a?style=flat-square&labelColor=0a0a0a&logoColor=0a0a0a)](https://envoisms.ma)
[![API Docs](https://img.shields.io/badge/API-v1-0a0a0a?style=flat-square&labelColor=0a0a0a)](https://envoisms.ma/en/docs)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-envoisms--ma-0A66C2?style=flat-square)](https://www.linkedin.com/company/envoisms-ma)
[![X](https://img.shields.io/badge/X-@EnvoiSMS__MA-000000?style=flat-square)](https://x.com/EnvoiSMS_MA)
[![Benchmark](https://img.shields.io/badge/Barom%C3%A8tre-Open%20Data-c6ff3a?style=flat-square&labelColor=0a0a0a&logoColor=0a0a0a)](https://envoisms.ma/fr/barometre-sms-maroc/)

**[API Docs (EN)](https://envoisms.ma/en/docs)** • **[Documentation (FR)](https://envoisms.ma/fr/docs)** • **[Developer Console](https://envoisms.ma/dashboard)** • **[SMS Benchmark](https://envoisms.ma/en/morocco-sms-benchmark/)**

</div>

---

## Overview

**EnvoiSMS.ma** is Morocco’s reference communications platform, built in Casablanca for businesses, telecom partners, and developers operating across Morocco and Africa.

- **Direct Local Carrier Routing (+212 & Africa)**: Direct routes across **Maroc Telecom (IAM)**, **Orange Morocco**, and **inwi** with automatic failover and real-time MNP portability resolution.
- **Real-Time Delivery Reports (DLR) & Webhooks**: Live handset delivery tracking, HMAC-SHA256 signed webhooks, and automatic recredit on permanent delivery failures.
- **Official WhatsApp Business API (Meta Cloud API)**: Embedded Signup v4 & Coexistence (keep your existing mobile app number while automating via API), BSUID identity resolution, and virtual +212 eSIM numbers.
- **Automated WhatsApp → SMS Cascade**: Instant fallback to carrier SMS when a WhatsApp message is not delivered within the configured timeout.
- **Real-Time HLR / MNP Lookup**: Live carrier and number portability detection prior to dispatch (`GET /v1/hlr/{number}`).
- **Model Context Protocol (MCP)**: Native 19-tool MCP server (`https://api.envoisms.ma/v1/mcp`) for AI agents (Claude, Cursor, Copilot).
- **Open Telemetry**: Monthly measured delivery rates and median confirmation times published as open data at [envoisms.ma/en/morocco-sms-benchmark](https://envoisms.ma/en/morocco-sms-benchmark/).

---

## Official SDKs & Integrations

| Ecosystem | Package | Repository | Install |
|:---|:---|:---|:---|
| **Node.js / TypeScript** | `envoisms` | [`envoisms/envoisms-node`](https://github.com/envoisms/envoisms-node) | `npm install envoisms` |
| **Python** | `envoisms` | [`envoisms/envoisms-python`](https://github.com/envoisms/envoisms-python) | `pip install envoisms` |
| **PHP** | `envoisms/envoisms-php` | [`envoisms/envoisms-php`](https://github.com/envoisms/envoisms-php) | `composer require envoisms/envoisms-php` |
| **Go** | `envoisms-go` | [`envoisms/envoisms-go`](https://github.com/envoisms/envoisms-go) | `go get github.com/envoisms/envoisms-go` |
| **Laravel** | `envoisms/laravel-otp` | [`envoisms/laravel-otp`](https://github.com/envoisms/laravel-otp) | `composer require envoisms/laravel-otp` |
| **WooCommerce / WP** | WordPress Plugin | [`envoisms/envoisms-woocommerce`](https://github.com/envoisms/envoisms-woocommerce) | Download from repo |
| **Model Context Protocol** | `@envoisms/mcp-server` | [`envoisms/envoisms-mcp-server`](https://github.com/envoisms/envoisms-mcp-server) | `npx @envoisms/mcp-server` |

---

## Quickstart

### 1. Send SMS (cURL)

```bash
curl -X POST https://api.envoisms.ma/v1/messages \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "to": "+212612345678",
    "sender": "MyBrand",
    "message": "Your order #45892 is out for delivery."
  }'
```

### 2. OTP Verification (Node.js)

```typescript
import { EnvoiSMS } from 'envoisms';

const client = new EnvoiSMS({ apiKey: process.env.ENVOISMS_API_KEY });

const verification = await client.verify.send({
  to: '+212612345678',
  sender: 'MyApp'
});

const check = await client.verify.check({
  id: verification.id,
  code: '849201'
});

if (check.status === 'valid') {
  console.log('Phone verified.');
}
```

### 3. MCP Server for AI Agents

```json
{
  "mcpServers": {
    "envoisms": {
      "url": "https://api.envoisms.ma/v1/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```

---

## Contact & Channels

- **Website**: [https://envoisms.ma](https://envoisms.ma)
- **API Docs**: [https://envoisms.ma/en/docs](https://envoisms.ma/en/docs)
- **LinkedIn**: [https://www.linkedin.com/company/envoisms-ma](https://www.linkedin.com/company/envoisms-ma)
- **X**: [@EnvoiSMS_MA](https://x.com/EnvoiSMS_MA)
- **WhatsApp**: [+212 708-789095](https://wa.me/212708789095)
- **Email**: contact@envoisms.ma
- **Location**: Casablanca, Morocco
