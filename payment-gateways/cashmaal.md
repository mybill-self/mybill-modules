# Cashmaal for MyBill

<img src="cashmaal.png" alt="Cashmaal logo" height="48">

Pakistani payments (JazzCash, EasyPaisa, Perfect Money, bank and crypto) through Cashmaal. Every IPN is re-checked against the Cashmaal verify API before an invoice is marked paid.

**[Download version 1.0.0 (ZIP)](cashmaal-1.0.0.zip?raw=true)**

- Website: https://cashmaal.com
- API documentation: https://cashmaal.com/api
- Module page: https://github.com/mybill-self/mybill-cashmaal

## What it does

- Signed webhook notifications

## Supported currencies

PKR and USD

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **Cashmaal** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Payment Gateways** and enter your Cashmaal details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| Website ID | text | Yes |
| IPN Key | password | Yes |
| Payment method | select | No |

- **Website ID**: The Web ID shown for your site in the Cashmaal dashboard.
- **IPN Key**: Set in your Cashmaal website settings. Cashmaal sends it with every IPN and it must match.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
