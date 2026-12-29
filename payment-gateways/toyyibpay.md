# toyyibPay for MyBill

<img src="toyyibpay.svg" alt="toyyibPay logo" height="48">

FPX online banking, cards, e-wallets and DuitNow QR in Malaysia through toyyibPay, confirmed with the toyyibPay API.

**[Download version 1.0.0 (ZIP)](toyyibpay-1.0.0.zip?raw=true)**

- Website: https://toyyibpay.com
- API documentation: https://toyyibpay.com/apireference/
- Module page: https://github.com/mybill-self/mybill-toyyibpay

## What it does

- Signed webhook notifications

## Supported currencies

MYR

## How to install

1. In MyBill, open **App Store**.
2. Find **toyyibPay** and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Payment Gateways** and enter your toyyibPay details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| User Secret Key | password | Yes |
| Category Code | text | Yes |
| Payment methods | select | No |
| Who pays the FPX fee | select | No |
| DuitNow QR | select | No |

- **User Secret Key**: From your toyyibPay dashboard. In test mode use the key from your dev.toyyibpay.com sandbox account.
- **Category Code**: Create a category in toyyibPay and paste its code here. Bills are created under it.
- **Payment methods**: Which payment methods the customer can choose on the toyyibPay page.
- **Who pays the FPX fee**: If the customer pays, the FPX fee is added on the toyyibPay page.
- **DuitNow QR**: Only if DuitNow QR is activated on your toyyibPay account.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
