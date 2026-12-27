# Paymob for MyBill

<img src="paymob.png" alt="Paymob logo" height="48">

Cards and mobile wallets such as JazzCash and EasyPaisa through Paymob Unified Checkout, verified by HMAC and a transaction lookup.

**[Download version 1.0.0 (ZIP)](paymob-1.0.0.zip?raw=true)**

- Website: https://paymob.pk
- API documentation: https://developers.paymob.com/pak/checkout-api/integration-guide-and-api-reference/create-intention-payment-api
- Module page: https://github.com/mybill-self/mybill-paymob

## What it does

- Signed webhook notifications

## Supported currencies

PKR

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **Paymob** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Payment Gateways** and enter your Paymob details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| Region | select | No |
| Secret Key | password | Yes |
| Public Key | text | Yes |
| API Key | password | Yes |
| Integration IDs | text | Yes |
| HMAC Secret | password | Yes |

- **Secret Key**: Developers > API Keys in the Paymob dashboard. Test and live keys differ.
- **API Key**: Used to look up transactions after payment.
- **Integration IDs**: Comma separated, for example 12345,67890 for card and wallet. Use the test integration IDs in test mode.
- **HMAC Secret**: Settings > Account Info in the Paymob dashboard. Verifies callbacks.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
