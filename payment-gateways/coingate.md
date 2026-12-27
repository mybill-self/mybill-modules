# CoinGate for MyBill

<img src="coingate.svg" alt="CoinGate logo" height="48">

Crypto payments (BTC, ETH, USDT and more) through CoinGate. Every callback is re-checked against the CoinGate API before an invoice is marked paid.

**[Download version 1.0.0 (ZIP)](coingate-1.0.0.zip?raw=true)**

- Website: https://coingate.com
- API documentation: https://developer.coingate.com/docs
- Module page: https://github.com/mybill-self/mybill-coingate

## What it does

- Signed webhook notifications

## Supported currencies

USD, EUR, GBP, CAD, AUD, JPY, CHF, SEK, NOK, DKK, PLN, CZK, RON, INR, SGD, ZAR, BRL and MXN

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **CoinGate** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Payment Gateways** and enter your CoinGate details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| API Token | password | Yes |
| Settle in | select | No |

- **API Token**: From Account Settings > API in your CoinGate dashboard. Sandbox tokens come from sandbox.coingate.com.
- **Settle in**: What CoinGate converts the payment into before paying you out.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
