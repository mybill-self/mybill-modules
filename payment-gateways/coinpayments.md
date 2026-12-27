# CoinPayments for MyBill

<img src="coinpayments.svg" alt="CoinPayments logo" height="48">

Crypto payments in 100+ coins through CoinPayments, confirmed by an HMAC-SHA512 signed IPN and a transaction status check.

**[Download version 1.0.0 (ZIP)](coinpayments-1.0.0.zip?raw=true)**

- Website: https://www.coinpayments.net
- API documentation: https://www.coinpayments.net/apidoc
- Module page: https://github.com/mybill-self/mybill-coinpayments

## What it does

- Signed webhook notifications

## Supported currencies

USD, EUR, GBP, CAD, AUD, INR, ZAR and BRL

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **CoinPayments** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Payment Gateways** and enter your CoinPayments details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| API Public Key | text | Yes |
| API Private Key | password | Yes |
| Merchant ID | text | Yes |
| IPN Secret | password | Yes |
| Receive coin | text | No |

- **Merchant ID**: Account Settings > Merchant ID. Every IPN is checked against it.
- **IPN Secret**: Account Settings > Merchant Settings. Without it the IPN cannot be verified.
- **Receive coin**: Coin ticker you want to be paid in, for example BTC, LTCT or USDT.TRC20. Leave empty to let the customer choose at CoinPayments.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
