# Perfect Money for MyBill

<img src="perfectmoney.png" alt="Perfect Money logo" height="48">

Perfect Money e-currency payments. The status callback is verified with the V2 hash built from your alternate passphrase.

**[Download version 1.0.0 (ZIP)](perfectmoney-1.0.0.zip?raw=true)**

- Website: https://perfectmoney.com
- API documentation: https://perfectmoney.com/sci.html
- Module page: https://github.com/mybill-self/mybill-perfectmoney

## What it does

- Signed webhook notifications

## Supported currencies

USD and EUR

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **Perfect Money** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Payment Gateways** and enter your Perfect Money details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| Perfect Money Account | text | Yes |
| Alternate Passphrase | password | Yes |
| Payee name shown at checkout | text | No |

- **Perfect Money Account**: Your USD (U...) or EUR (E...) account number that receives the money.
- **Alternate Passphrase**: Set it in Settings > Alternate Passphrase in your Perfect Money account. Without it the callback cannot be verified.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
