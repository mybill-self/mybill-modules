# DomainNameAPI for MyBill

<img src="domainnameapi.png" alt="DomainNameAPI logo" height="48">

Reseller registrar by Atak Domain. Register, transfer, renew, nameservers, transfer lock, auth code and WHOIS privacy.

**[Download version 1.0.0 (ZIP)](domainnameapi-1.0.0.zip?raw=true)**

- Website: https://www.domainnameapi.com
- Module page: https://github.com/mybill-self/mybill-domainnameapi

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

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **DomainNameAPI** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Domains** and enter your DomainNameAPI details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| Reseller ID | text | Yes |
| API Key | password | Yes |
| Test (OTE) API Key | password | No |

- **Reseller ID**: The reseller UUID from your DomainNameAPI panel.
- **Test (OTE) API Key**: Used when Test mode is on. Leave empty to use the live key on the test server.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
