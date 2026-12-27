# Subreg / Regtons / Registar-domena for MyBill

<img src="subreg.svg" alt="Subreg / Regtons / Registar-domena logo" height="48">

One module for the three brands of the Subreg platform: subreg.cz, regtons.com and registar-domena.com. Availability, register, transfer, renew, nameservers, registrar lock, WHOIS proxy, EPP codes, DNS records, sync and price import.

**[Download version 1.0.1 (ZIP)](subreg-1.0.1.zip?raw=true)**

- Website: https://subreg.cz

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
2. Find **Subreg / Regtons / Registar-domena** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Domains** and enter your Subreg / Regtons / Registar-domena details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| Provider | select | Yes |
| API login | text | Yes |
| API password | password | Yes |

- **Provider**: Pick the site your reseller account is on.
- **API password**: Orders are paid from your account credit. Test Mode uses the shared test system soap.demoreg.net, which needs its own account.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
