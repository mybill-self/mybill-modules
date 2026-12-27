# Profess0rPay for MyBill

<img src="profess0rpay.png" alt="Profess0rPay logo" height="48">

Self-hosted payment automation for bKash, Nagad, Rocket, Upay and more through your own Profess0rPay panel. Webhooks are signed and every payment is verified with your panel before the invoice is marked paid.

**[Download version 1.0.0 (ZIP)](profess0rpay-1.0.0.zip?raw=true)**

- Website: https://github.com/profess0r-null/profess0rpay
- API documentation: https://github.com/profess0r-null/profess0rpay/blob/main/docs/API_DOCUMENTATION.md
- Module page: https://github.com/mybill-self/mybill-profess0rpay

## What it does

- Signed webhook notifications

## Supported currencies

BDT

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **Profess0rPay** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Payment Gateways** and enter your Profess0rPay details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| Panel URL | text | Yes |
| API Key | password | Yes |
| Webhook Signing Secret | password | Yes |
| Charge currency | select | No |

- **Panel URL**: Your Profess0rPay installation, for example https://pay.example.com. Add this site's domain under Domains in Profess0rPay so the return and webhook URLs are accepted.
- **API Key**: From Brand Settings > API Settings. It needs the Create Payment and Verify Payment permissions.
- **Webhook Signing Secret**: Shown in Brand Settings > API Settings. It is not the API Key. Webhooks with a missing or wrong X-PP-Signature are refused.
- **Charge currency**: Must be enabled for your brand in Profess0rPay. Invoices in other currencies are converted using your exchange rates.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
