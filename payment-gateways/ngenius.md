# N-Genius (Network International) for MyBill

<img src="ngenius.png" alt="N-Genius (Network International) logo" height="48">

Card, Apple Pay and Google Pay payments in the UAE, Saudi Arabia and the wider region through the N-Genius hosted payment page.

**[Download version 1.0.0 (ZIP)](ngenius-1.0.0.zip?raw=true)**

- Website: https://www.network.ae
- API documentation: https://docs.ngenius-payments.com
- Module page: https://github.com/mybill-self/mybill-ngenius

## What it does

- Signed webhook notifications

## Supported currencies

AED, USD, SAR, EUR, GBP, QAR and EGP

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **N-Genius (Network International)** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Payment Gateways** and enter your N-Genius (Network International) details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| API Key | password | Yes |
| Outlet Reference | text | Yes |
| Payment action | select | No |
| Live API base URL | text | No |
| Webhook header name | text | No |
| Webhook header value | password | No |

- **API Key**: Service account API key from Settings > Integrations > Service Accounts.
- **Live API base URL**: Default https://api-gateway.ngenius-payments.com. Change it if your N-Genius region uses another API host.
- **Webhook header name**: Optional custom header set on the N-Genius webhook, for example X-Webhook-Key.
- **Webhook header value**: When set, webhooks without this header value are rejected.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
