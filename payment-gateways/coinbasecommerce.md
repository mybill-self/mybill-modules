# Coinbase Commerce for MyBill

<img src="coinbasecommerce.png" alt="Coinbase Commerce logo" height="48">

Crypto payments (BTC, ETH, USDC, LTC and more) through Coinbase Commerce, confirmed by signed webhook and a charge status check.

**[Download version 1.0.0 (ZIP)](coinbasecommerce-1.0.0.zip?raw=true)**

- Website: https://commerce.coinbase.com
- API documentation: https://docs.cdp.coinbase.com
- Module page: https://github.com/mybill-self/mybill-coinbasecommerce

## What it does

- Signed webhook notifications

## Supported currencies

USD, EUR, GBP, CAD, AUD, JPY, INR, SGD, ZAR, BRL and NGN

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **Coinbase Commerce** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Payment Gateways** and enter your Coinbase Commerce details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| API Key | password | Yes |
| Webhook Shared Secret | password | Yes |

- **API Key**: Settings > API keys in your Coinbase Commerce dashboard.
- **Webhook Shared Secret**: Settings > Webhook subscriptions. Coinbase Commerce sets the webhook URL in the dashboard, not per payment, so add this site's webhook URL there.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
