# Payku for MyBill

<img src="payku.png" alt="Payku logo" height="48">

Webpay, cards and bank transfers in Chile through Payku, confirmed by a transaction lookup.

**[Download version 1.0.0 (ZIP)](payku-1.0.0.zip?raw=true)**

- Website: https://www.payku.cl
- API documentation: https://docs.payku.com/cl/api/transaction/
- Module page: https://github.com/mybill-self/mybill-payku

## What it does

- Signed webhook notifications

## Supported currencies

CLP

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **Payku** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Payment Gateways** and enter your Payku details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| Public Token | password | Yes |
| Payment method | select | No |

- **Public Token**: Token público from your Payku account. Use the sandbox token in test mode.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
