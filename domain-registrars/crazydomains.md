# Crazy Domains for MyBill

<img src="crazydomains.svg" alt="Crazy Domains logo" height="48">

Crazy Domains and other Dreamscape brands, through the Dreamscape Reseller REST API. Availability, register, transfer, renew, nameservers, registrar lock, privacy, EPP codes, DNS records, TLD prices and sync, with a sandbox.

**[Download version 1.0.0 (ZIP)](crazydomains-1.0.0.zip?raw=true)**

- Website: https://www.crazydomains.com.au/resellers

## What it does

- Check domain availability
- Register domains
- Transfer domains
- Renew domains
- Sync expiry and status
- Read and save nameservers
- Set the registrar lock
- Retrieve EPP codes
- Toggle WHOIS privacy
- Manage DNS records
- Import TLD pricing

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **Crazy Domains** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Domains** and enter your Crazy Domains details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| API Key | password | Yes |
| Price Currency | text | No |
| Eligibility Fields | text | No |

- **API Key**: Reseller Console → Account Settings → API & WHMCS → API Setup. The sandbox console gives a separate key for Test Mode.
- **Price Currency**: Three letter code used when you import TLD prices, for example AUD. Empty uses your account currency.
- **Eligibility Fields**: For endings that ask for extra details. Format: .com.au:business_type=Company,business_name=Example;.sg:field=value. The same values go on every order for that ending.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
