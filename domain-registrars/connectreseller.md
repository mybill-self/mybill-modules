# ConnectReseller for MyBill

<img src="connectreseller.png" alt="ConnectReseller logo" height="48">

ConnectReseller domain reseller API. Register, transfer, renew, nameservers, DNS, lock, EPP code and privacy, paid from your reseller funds.

**[Download version 1.0.0 (ZIP)](connectreseller-1.0.0.zip?raw=true)**

- Website: https://www.connectreseller.com
- Module page: https://github.com/mybill-self/mybill-connectreseller

## What it does

- Check domain availability
- Register domains
- Transfer domains
- Renew domains
- Read and save nameservers
- Set the registrar lock
- Retrieve EPP codes
- Toggle WHOIS privacy
- Manage DNS records
- Import TLD pricing

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **ConnectReseller** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Domains** and enter your ConnectReseller details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| API Key | password | Yes |
| Reseller ID | text | No |

- **API Key**: ConnectReseller panel → Settings → API. Whitelist this server's IP address there too.
- **Reseller ID**: Optional. Used by Test Connection to show your available funds.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
