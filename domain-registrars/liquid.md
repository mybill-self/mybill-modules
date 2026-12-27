# Liquid (ResellerCamp) for MyBill

<img src="liquid.svg" alt="Liquid (ResellerCamp) logo" height="48">

Liquid / ResellerCamp domain reseller API. Register, transfer, renew, nameservers, DNS, lock, EPP code and privacy, paid from your reseller balance.

**[Download version 1.0.0 (ZIP)](liquid-1.0.0.zip?raw=true)**

- Website: https://liqu.id
- Module page: https://github.com/mybill-self/mybill-liquid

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
2. Find **Liquid (ResellerCamp)** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Domains** and enter your Liquid (ResellerCamp) details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| Reseller ID | text | Yes |
| API Key | password | Yes |
| API URL | text | No |
| Invoice Option | text | No |

- **Reseller ID**: Your Liquid / ResellerCamp reseller ID.
- **API Key**: Reseller panel → Settings → API. Whitelist this server's IP address there too.
- **API URL**: Leave blank for https://api.liqu.id/v1. Change only if your provider gave you a different endpoint.
- **Invoice Option**: no_invoice (default, debits your reseller balance), pay_invoice, keep_invoice or only_add.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
