# Netim for MyBill

<img src="netim.svg" alt="Netim logo" height="48">

French registrar with over 1,000 extensions. Availability, register, transfer, renew, nameservers, registrar lock, WHOIS privacy, EPP codes, DNS records, sync and price import.

**[Download version 1.0.0 (ZIP)](netim-1.0.0.zip?raw=true)**

- Website: https://www.netim.com

## What it does

- Check domain availability
- Register domains
- Transfer domains
- Renew domains
- Sync expiry and status
- Read and save nameservers
- Set the registrar lock
- Toggle WHOIS privacy
- Retrieve EPP codes
- Manage DNS records
- Import TLD pricing

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **Netim** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Domains** and enter your Netim details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| API Login | text | Yes |
| API Secret | password | Yes |
| Admin / technical contact ID | text | No |
| Account currency | text | No |

- **API Login**: Netim → API / DAS / OTE → create an API user. Test Mode uses the Netim OT&E system, which has its own login.
- **Admin / technical contact ID**: Optional Netim contact ID used as admin, technical and billing contact. Empty = use the registrant.
- **Account currency**: Currency of your Netim prices, used for price import. Empty = EUR.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
