# Joker.com for MyBill

<img src="joker.svg" alt="Joker.com logo" height="48">

German registrar with a reseller API (DMAPI). Register, transfer, renew, nameservers, registrar lock, WHOIS privacy, DNS records, sync and price import. The API has no availability check, and EPP codes are requested in the Joker.com panel.

**[Download version 1.0.0 (ZIP)](joker-1.0.0.zip?raw=true)**

- Website: https://joker.com

## What it does

- Register domains
- Transfer domains
- Renew domains
- Sync expiry and status
- Read and save nameservers
- Set the registrar lock
- Toggle WHOIS privacy
- Manage DNS records
- Import TLD pricing

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **Joker.com** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Domains** and enter your Joker.com details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| API Key | password | Yes |

- **API Key**: Joker.com → My Profile → Manage Joker.com API access keys. You need a reseller account and a key with full access. There is no test system, so leave Test Mode off.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
