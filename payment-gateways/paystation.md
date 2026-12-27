# PayStation for MyBill

<img src="paystation.png" alt="PayStation logo" height="48">

Cards, mobile wallets and internet banking in Bangladesh through PayStation, with IPN for successful payments.

**[Download version 1.0.0 (ZIP)](paystation-1.0.0.zip?raw=true)**

- Website: https://paystation.com.bd
- API documentation: https://paystation.com.bd/documentation
- Module page: https://github.com/mybill-self/mybill-paystation

## What it does

- Signed webhook notifications

## Supported currencies

BDT

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **PayStation** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Payment Gateways** and enter your PayStation details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| Merchant ID | text | Yes |
| Password | password | Yes |
| Gateway charge paid by | select | No |

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
