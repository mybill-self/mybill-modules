# Payeer for MyBill

<img src="payeer.png" alt="Payeer logo" height="48">

Payeer wallet, card and crypto payments. Every callback is checked against the SHA-256 signature built from your merchant secret key.

**[Download version 1.0.0 (ZIP)](payeer-1.0.0.zip?raw=true)**

- Website: https://payeer.com
- API documentation: https://payeer.com/en/for-business/
- Module page: https://github.com/mybill-self/mybill-payeer

## What it does

- Signed webhook notifications

## Supported currencies

USD, EUR and RUB

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **Payeer** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Payment Gateways** and enter your Payeer details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| Merchant ID (m_shop) | text | Yes |
| Secret Key | password | Yes |

- **Merchant ID (m_shop)**: The shop number from Payeer > Merchant.
- **Secret Key**: The secret key set on your Payeer merchant page. It signs and verifies every payment.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
