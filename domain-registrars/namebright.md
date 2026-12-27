# NameBright for MyBill

<img src="namebright.svg" alt="NameBright logo" height="48">

US registrar by TurnCommerce. Availability, register, renew, nameservers, registrar lock, WHOIS privacy, EPP codes, DNS records and sync. The API has no transfer-in call, so transfers are queued for staff to start in the NameBright panel.

**[Download version 1.0.2 (ZIP)](namebright-1.0.2.zip?raw=true)**

- Website: https://www.namebright.com

## What it does

- Check domain availability
- Register domains
- Renew domains
- Sync expiry and status
- Read and save nameservers
- Set the registrar lock
- Toggle WHOIS privacy
- Retrieve EPP codes
- Manage DNS records

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **NameBright** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Domains** and enter your NameBright details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| Client ID | text | Yes |
| Client Secret | password | Yes |

- **Client ID**: Copy the full client ID from API Management in NameBright, including the parts with colons. Add this server's outgoing IPv4 address to the IP whitelist of that API key.
- **Client Secret**: Orders are paid from your NameBright account balance. There is no sandbox, so leave Test Mode off.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
