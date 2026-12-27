# Instamojo for MyBill

<img src="instamojo.png" alt="Instamojo logo" height="48">

Cards, UPI, netbanking and wallets in India through Instamojo payment requests, confirmed by an API status check.

**[Download version 1.0.0 (ZIP)](instamojo-1.0.0.zip?raw=true)**

- Website: https://www.instamojo.com
- API documentation: https://docs.instamojo.com
- Module page: https://github.com/mybill-self/mybill-instamojo

## What it does

- Signed webhook notifications

## Supported currencies

INR

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **Instamojo** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Payment Gateways** and enter your Instamojo details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| Client ID | text | Yes |
| Client Secret | password | Yes |
| Private Salt | password | No |

- **Client ID**: From API & Plugins in the Instamojo dashboard. Test mode needs keys from test.instamojo.com.
- **Private Salt**: Needed to verify webhooks. Without it the webhook is not sent and payments are confirmed on return only.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
