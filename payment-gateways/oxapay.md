# OxaPay for MyBill

<img src="oxapay.png" alt="OxaPay logo" height="48">

Crypto payments (USDT, BTC, ETH and more) through OxaPay, confirmed by signed webhook and a status check.

**[Download version 1.0.0 (ZIP)](oxapay-1.0.0.zip?raw=true)**

- Website: https://oxapay.com
- API documentation: https://docs.oxapay.com
- Module page: https://github.com/mybill-self/mybill-oxapay

## What it does

- Signed webhook notifications

## Supported currencies

USD

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **OxaPay** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Payment Gateways** and enter your OxaPay details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| Merchant API Key | password | Yes |
| Network fee paid by | select | No |
| Accept underpayment up to (%) | text | No |
| Mixed payment | select | No |
| Invoice lifetime (minutes) | text | No |

- **Accept underpayment up to (%)**: From 0 to 60. 0 means the full amount must be paid.
- **Mixed payment**: Lets the customer pay the rest of an underpaid invoice with another coin.
- **Invoice lifetime (minutes)**: From 15 to 2880. Default 60.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
