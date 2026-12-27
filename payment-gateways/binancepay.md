# Binance Pay for MyBill

<img src="binancepay.png" alt="Binance Pay logo" height="48">

Crypto payments from any Binance account with no network fee. Every payment is confirmed by querying the order with a signed API call, never from the notification alone.

**[Download version 1.0.0 (ZIP)](binancepay-1.0.0.zip?raw=true)**

- Website: https://pay.binance.com
- API documentation: https://developers.binance.com/docs/binance-pay/introduction
- Module page: https://github.com/mybill-self/mybill-binancepay

## What it does

- Signed webhook notifications

## Supported currencies

USD, EUR, GBP, AUD, BRL, TRY, ARS, COP, MXN, ZAR, NGN, UAH, PLN, RON and CZK

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **Binance Pay** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Payment Gateways** and enter your Binance Pay details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| API Key | password | Yes |
| API Secret | password | Yes |

- **API Key**: Binance Merchant dashboard > Developers. Sent as BinancePay-Certificate-SN.
- **API Secret**: Signs every request with HMAC-SHA512.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
