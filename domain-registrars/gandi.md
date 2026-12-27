# Gandi for MyBill

<img src="gandi.svg" alt="Gandi logo" height="48">

French registrar with over 700 extensions. Availability, register, transfer, renew, nameservers, EPP codes, LiveDNS records and sync. WHOIS data is hidden by default.

**[Download version 1.0.0 (ZIP)](gandi-1.0.0.zip?raw=true)**

- Website: https://www.gandi.net

## What it does

- Check domain availability
- Register domains
- Transfer domains
- Renew domains
- Sync expiry and status
- Read and save nameservers
- Retrieve EPP codes
- Manage DNS records

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **Gandi** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Domains** and enter your Gandi details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| Personal Access Token | password | Yes |
| Organization ID | text | No |

- **Personal Access Token**: Gandi → Organizations → Personal Access Tokens. Test Mode uses the Gandi sandbox, which needs its own account and token.
- **Organization ID**: Optional. The organization that pays for orders.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
