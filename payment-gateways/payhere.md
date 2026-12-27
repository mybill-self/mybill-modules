# PayHere for MyBill

<img src="payhere.png" alt="PayHere logo" height="48">

Cards, eZ Cash, mCash, Genie and internet banking in Sri Lanka through PayHere checkout, confirmed by the signed server notification.

**[Download version 1.0.0 (ZIP)](payhere-1.0.0.zip?raw=true)**

- Website: https://www.payhere.lk
- API documentation: https://support.payhere.lk/api-&-mobile-sdk/checkout-api
- Module page: https://github.com/mybill-self/mybill-payhere

## What it does

- Signed webhook notifications

## Supported currencies

LKR, USD, GBP, EUR and AUD

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **PayHere** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Payment Gateways** and enter your PayHere details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| Merchant ID | text | Yes |
| Merchant Secret | password | Yes |
| App ID | text | No |
| App Secret | password | No |

- **Merchant Secret**: From Integrations in your PayHere account. Each secret is tied to the domain of this site.
- **App ID**: Optional. Business App with the Payment Retrieval API permission, used to confirm payments when the customer returns.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
