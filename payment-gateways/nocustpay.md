# NoCustPay for MyBill

<img src="nocustpay.svg" alt="NoCustPay logo" height="48">

Non-custodial crypto payments (USDT, USDC, BTC, ETH) paid straight to your own wallet, confirmed by signed webhook and a status check.

**[Download version 1.0.0 (ZIP)](nocustpay-1.0.0.zip?raw=true)**

- Website: https://nocustpay.com
- API documentation: https://nocustpay.com/docs/api/
- Module page: https://github.com/mybill-self/mybill-nocustpay

## What it does

- Signed webhook notifications

## Supported currencies

USD, EUR, GBP, CAD, AUD, JPY, CNY, KRW, INR, BDT, PKR, LKR, NPR, IDR, MYR, SGD, THB, PHP, VND, AED, SAR, TRY, EGP, NGN, KES, GHS, ZAR, BRL, MXN, ARS and COP

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **NoCustPay** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Payment Gateways** and enter your NoCustPay details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| API Key | password | Yes |
| Webhook Signing Secret | password | Yes |
| Lock to network | select | No |
| Lock to coin | select | No |

- **API Key**: Created on the API Keys page. Needs the payments:read and payments:write permissions.
- **Webhook Signing Secret**: From the Webhooks page in your NoCustPay dashboard.
- **Lock to network**: Optional. Your active wallets must accept it.
- **Lock to coin**: Only used when a network is set above.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
