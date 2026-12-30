# Revolut for MyBill

<img src="revolut.svg" alt="Revolut logo" height="48">

Cards, Revolut Pay, Apple Pay and Google Pay on a payment page hosted by Revolut, with refunds. Every payment is checked with Revolut before an invoice is marked paid.

**[Download version 1.0.0 (ZIP)](revolut-1.0.0.zip?raw=true)**

- Website: https://www.revolut.com/business/online-payments/
- API documentation: https://developer.revolut.com/docs/merchant/merchant-api

## What it does

- Refunds through the API
- Signed webhook notifications

## Supported currencies

EUR, GBP, USD, AUD, CAD, CHF, CZK, DKK, HKD, HUF, ILS, JPY, NOK, NZD, PLN, QAR, RON, SAR, SEK, SGD, THB, TRY, AED and ZAR

## How to install

1. In MyBill, open **App Store**.
2. Find **Revolut** and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Payment Gateways** and enter your Revolut details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| Secret API Key | password | Yes |
| Webhook Signing Secret | password | No |

- **Secret API Key**: Starts with sk_. From Revolut Business > Merchant > API. Sandbox and live accounts have different keys.
- **Webhook Signing Secret**: Starts with wsk_. Add the webhook URL in Revolut with the ORDER_COMPLETED event, then copy its signing secret here. Payments are checked with Revolut either way.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
