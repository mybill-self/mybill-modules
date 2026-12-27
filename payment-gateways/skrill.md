# Skrill for MyBill

<img src="skrill.svg" alt="Skrill logo" height="48">

Skrill wallet, cards and local payment methods through Skrill Quick Checkout, confirmed by the signed status report.

**[Download version 1.0.0 (ZIP)](skrill-1.0.0.zip?raw=true)**

- Website: https://www.skrill.com/en/business/
- API documentation: https://docs.paysafe.com/docs/digital-wallets/quick-checkout
- Module page: https://github.com/mybill-self/mybill-skrill

## What it does

- Signed webhook notifications

## Supported currencies

EUR, USD, GBP, AUD, CAD, CHF, CZK, DKK, HKD, HUF, ILS, INR, JPY, MYR, NOK, NZD, PLN, RON, SEK, SGD, THB, TRY, TWD, ZAR, AED, SAR, QAR, BGN, ISK, KRW, MAD, JOD, OMR and TND

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **Skrill** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Payment Gateways** and enter your Skrill details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| Merchant Email | text | Yes |
| Merchant ID | text | Yes |
| Secret Word | password | Yes |
| Checkout language | select | No |

- **Merchant Email**: The email address of your Skrill merchant account. Payments are sent to this account.
- **Merchant ID**: Your numeric Skrill customer ID, shown in your Skrill account under Settings.
- **Secret Word**: Set in Skrill under Settings > Developer Settings. Used to verify the status report signature (md5sig).
- **Checkout language**: Skrill has no separate sandbox address. To test, ask Skrill for a test merchant account and enter its email, ID and secret word here; checkout always runs on pay.skrill.com.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
