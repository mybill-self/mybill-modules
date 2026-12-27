# GoCardless for MyBill

<img src="gocardless.svg" alt="GoCardless logo" height="48">

Bank payments through GoCardless: Pay by Bank for GBP and EUR, one-off Direct Debit for the other currencies. Bank debits take a few working days to confirm.

**[Download version 1.0.0 (ZIP)](gocardless-1.0.0.zip?raw=true)**

- Website: https://gocardless.com
- API documentation: https://docs.gocardless.com/docs/api-reference/billing-request
- Module page: https://github.com/mybill-self/mybill-gocardless

## What it does

- Signed webhook notifications

## Supported currencies

GBP, EUR, AUD, NZD, CAD, USD, SEK and DKK

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **GoCardless** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Payment Gateways** and enter your GoCardless details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| Access Token | password | Yes |
| Webhook Secret | password | Yes |

- **Access Token**: Create a read-write access token in the GoCardless dashboard under Developers > Create > Access token. Use a sandbox token with test mode on and a live token with test mode off.
- **Webhook Secret**: Create a webhook endpoint in Developers > Create > Webhook endpoint pointing to /webhooks/gocardless on this site, then paste its secret here. Payments are only marked paid once GoCardless confirms them, usually a few working days later.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
