# iyzico for MyBill

<img src="iyzico.png" alt="iyzico logo" height="48">

Cards and iyzico wallet payments in Turkey through the iyzico Checkout Form, verified with the payment detail API.

**[Download version 1.0.0 (ZIP)](iyzico-1.0.0.zip?raw=true)**

- Website: https://www.iyzico.com
- API documentation: https://docs.iyzico.com
- Module page: https://github.com/mybill-self/mybill-iyzico

## What it does

- Signed webhook notifications

## Supported currencies

TRY, USD, EUR and GBP

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **iyzico** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Payment Gateways** and enter your iyzico details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| API Key | password | Yes |
| Secret Key | password | Yes |
| Payment page language | select | No |
| Default buyer identity number | text | No |

- **Default buyer identity number**: iyzico requires a buyer identity number (TC Kimlik No). MyBill does not store one, so this value is sent for every buyer. Default 11111111111.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
