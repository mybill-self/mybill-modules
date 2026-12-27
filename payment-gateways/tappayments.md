# Tap Payments for MyBill

<img src="tappayments.png" alt="Tap Payments logo" height="48">

Cards, Apple Pay, KNET, mada, Benefit and other Gulf payment methods through Tap Payments hosted checkout, confirmed by signed webhook and a charge lookup.

**[Download version 1.0.0 (ZIP)](tappayments-1.0.0.zip?raw=true)**

- Website: https://www.tap.company
- API documentation: https://developers.tap.company/docs
- Module page: https://github.com/mybill-self/mybill-tappayments

## What it does

- Signed webhook notifications

## Supported currencies

KWD, SAR, AED, BHD, QAR, OMR, EGP and USD

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **Tap Payments** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Payment Gateways** and enter your Tap Payments details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| Secret Key | password | Yes |

- **Secret Key**: Use the sk_test_ key in test mode and the sk_live_ key in live mode.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
