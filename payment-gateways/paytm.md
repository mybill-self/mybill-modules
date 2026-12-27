# Paytm for MyBill

<img src="paytm.svg" alt="Paytm logo" height="48">

Paytm wallet, UPI, cards and net banking for Indian customers. Every payment is confirmed with a signed order status call before an invoice is marked paid.

**[Download version 1.0.0 (ZIP)](paytm-1.0.0.zip?raw=true)**

- Website: https://business.paytm.com
- API documentation: https://business.paytm.com/docs/api/
- Module page: https://github.com/mybill-self/mybill-paytm

## What it does

- Signed webhook notifications

## Supported currencies

INR

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **Paytm** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Payment Gateways** and enter your Paytm details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| Merchant ID (MID) | text | Yes |
| Merchant Key | password | Yes |
| Website name | text | Yes |

- **Merchant Key**: The 16 character key from your Paytm dashboard. It signs and verifies every request.
- **Website name**: DEFAULT for production, WEBSTAGING when testing.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
