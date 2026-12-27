# INWX for MyBill

<img src="inwx.svg" alt="INWX logo" height="48">

German registrar with over 2,000 extensions. Availability, register, transfer, renew, nameservers, transfer lock, WHOIS protection, EPP codes, DNS records, sync and price import through the DomRobot API.

**[Download version 1.0.0 (ZIP)](inwx-1.0.0.zip?raw=true)**

- Website: https://www.inwx.com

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
2. Find **INWX** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Domains** and enter your INWX details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| Username | text | Yes |
| Password | password | Yes |
| Technical contact ID | text | No |

- **Username**: Your INWX login. Use a sub-account without two-factor login, because the API signs in on every call. Test Mode uses the INWX OTE system, which has its own separate accounts.
- **Technical contact ID**: Optional INWX contact ID used as technical and billing contact. Empty = use the registrant.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
