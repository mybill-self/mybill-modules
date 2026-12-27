# Mercado Pago for MyBill

<img src="mercadopago.png" alt="Mercado Pago logo" height="48">

Cards, Pix, boleto, OXXO and Mercado Pago wallet across Latin America through Checkout Pro, confirmed by the payments API.

**[Download version 1.0.0 (ZIP)](mercadopago-1.0.0.zip?raw=true)**

- Website: https://www.mercadopago.com
- API documentation: https://www.mercadopago.com/developers/en/docs/checkout-pro/overview
- Module page: https://github.com/mybill-self/mybill-mercadopago

## What it does

- Signed webhook notifications

## Supported currencies

ARS, BRL, CLP, COP, MXN, PEN and UYU

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **Mercado Pago** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Payment Gateways** and enter your Mercado Pago details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| Access Token | password | Yes |
| Webhook secret signature | password | No |
| Statement descriptor | text | No |

- **Access Token**: Use the test credentials Access Token in test mode and the production Access Token in live mode. Mercado Pago charges only in the currency of the account country.
- **Webhook secret signature**: From Your integrations > Webhooks. When set, every notification must carry a valid x-signature.
- **Statement descriptor**: Text shown on the card statement. Optional.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
