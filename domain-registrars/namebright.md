# NameBright for MyBill

<img src="namebright.svg" alt="NameBright logo" height="48">

US registrar by TurnCommerce. Availability, register, renew, nameservers, registrar lock, WHOIS privacy, EPP codes, DNS records and sync. The API has no transfer-in call, so transfers are queued for staff to start in the NameBright panel.

**[Download version 1.0.0 (ZIP)](namebright-1.0.0.zip?raw=true)**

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

- **Client ID**: Your NameBright login and API application name joined with a colon, for example mylogin:MyApp. Create the application under Settings → API in NameBright and allow this server's IP address.
- **Client Secret**: Orders are paid from your NameBright account balance. There is no sandbox, so leave Test Mode off.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
