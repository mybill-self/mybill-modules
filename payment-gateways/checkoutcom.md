# Checkout.com for MyBill

<img src="checkoutcom.svg" alt="Checkout.com logo" height="48">

Cards and local methods through a Checkout.com Hosted Payments Page, so no card details reach your server. Every payment is confirmed with a server-side status check.

**[Download version 1.0.0 (ZIP)](checkoutcom-1.0.0.zip?raw=true)**

- Website: https://www.checkout.com
- API documentation: https://www.checkout.com/docs/payments/accept-payments/accept-a-payment-on-a-hosted-page
- Module page: https://github.com/mybill-self/mybill-checkoutcom

## What it does

- Signed webhook notifications

## Supported currencies

USD, EUR, GBP, CAD, AUD, NZD, CHF, SEK, NOK, DKK, PLN, CZK, AED, SAR, QAR, KWD, BHD, EGP, SGD, HKD, JPY, MYR, ZAR, BRL and MXN

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **Checkout.com** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Payment Gateways** and enter your Checkout.com details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| Secret Key | password | Yes |
| Processing Channel ID | text | No |
| Webhook Signature Key | password | No |

- **Secret Key**: Starts with sk_. From Dashboard > Developers > Keys.
- **Processing Channel ID**: Starts with pc_. Required on newer (NAS) Checkout.com accounts.
- **Webhook Signature Key**: Optional. If set, the Cko-Signature header is verified. Payments are re-checked against the API either way.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
