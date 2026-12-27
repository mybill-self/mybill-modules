# NOWPayments for MyBill

<img src="nowpayments.svg" alt="NOWPayments logo" height="48">

Crypto payments in 300+ coins through NOWPayments, confirmed by a signed IPN callback and a payment status check.

**[Download version 1.0.0 (ZIP)](nowpayments-1.0.0.zip?raw=true)**

- Website: https://nowpayments.io
- API documentation: https://documenter.getpostman.com/view/7907941/S1a32n38
- Module page: https://github.com/mybill-self/mybill-nowpayments

## What it does

- Signed webhook notifications

## Supported currencies

USD, EUR, GBP, CAD, AUD, JPY, INR, SGD, ZAR, BRL, NGN, TRY and AED

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **NOWPayments** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Payment Gateways** and enter your NOWPayments details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| API Key | password | Yes |
| IPN Secret Key | password | Yes |
| Lock to coin | text | No |

- **API Key**: From the Payment Settings > API keys page in your NOWPayments dashboard.
- **IPN Secret Key**: Generate it under Store Settings in the dashboard. Without it, callbacks cannot be verified.
- **Lock to coin**: Optional coin ticker such as usdttrc20 or btc. Leave empty to let the customer choose.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
