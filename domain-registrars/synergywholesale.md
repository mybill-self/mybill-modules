# Synergy Wholesale for MyBill

<img src="synergywholesale.svg" alt="Synergy Wholesale logo" height="48">

Australian wholesale registrar. Availability, register, transfer, renew, nameservers, domain lock, ID Protection, EPP codes, DNS records, sync and price import. Extensions with eligibility rules, such as .au, are registered in the Synergy Wholesale panel.

**[Download version 1.0.0 (ZIP)](synergywholesale-1.0.0.zip?raw=true)**

- Website: https://synergywholesale.com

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
2. Find **Synergy Wholesale** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Domains** and enter your Synergy Wholesale details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| Reseller ID | text | Yes |
| API Key | password | Yes |

- **API Key**: Create it in the Synergy Wholesale management system and add this server's IP address there. There is no test system, so Test Mode only allows read requests.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
