# BTCPay Server for MyBill

<img src="btcpay.svg" alt="BTCPay Server logo" height="48">

Self-hosted Bitcoin and Lightning payments through your own BTCPay Server, with no middleman and no fees. Every invoice is confirmed against your server before it is marked paid.

**[Download version 1.0.0 (ZIP)](btcpay-1.0.0.zip?raw=true)**

- Website: https://btcpayserver.org
- API documentation: https://docs.btcpayserver.org/API/Greenfield/v1/
- Module page: https://github.com/mybill-self/mybill-btcpay

## What it does

- Signed webhook notifications

## Supported currencies

USD, EUR, GBP, CAD, AUD, JPY, CHF, INR, SGD, ZAR, BRL and BDT

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **BTCPay Server** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Payment Gateways** and enter your BTCPay Server details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| BTCPay Server URL | text | Yes |
| API Key | password | Yes |
| Store ID | text | Yes |
| Webhook Secret | password | No |
| Confirm after | select | No |

- **BTCPay Server URL**: Your instance, for example https://btcpay.example.com
- **API Key**: Account > API Keys. Needs the btcpay.store.cancreateinvoice and btcpay.store.canviewinvoices permissions.
- **Store ID**: From the store settings page URL in BTCPay.
- **Webhook Secret**: Optional. If set, the BTCPay-Sig header is verified. Invoices are always re-checked against your server either way.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
