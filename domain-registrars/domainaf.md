# Domain.af for MyBill

<img src="domainaf.svg" alt="Domain.af logo" height="48">

Afghan registrar for .af extensions with reseller API. Availability, register, transfer, renew, nameservers, DNS records, lock, EPP code, WHOIS privacy, sync and price import. Orders are paid from your Domain.af account credit. Turning on WHOIS privacy for a domain that does not have it yet is also charged there.

**[Download version 1.0.0 (ZIP)](domainaf-1.0.0.zip?raw=true)**

- Website: https://www.domain.af

## What it does

- Check domain availability
- Register domains
- Transfer domains
- Renew domains
- Sync expiry and status
- Read and save nameservers
- Manage DNS records
- Set the registrar lock
- Retrieve EPP codes
- Toggle WHOIS privacy
- Import TLD pricing

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **Domain.af** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Domains** and enter your Domain.af details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| API Key ID | text | Yes |
| API Secret | password | Yes |

- **API Key ID**: Domain.af reseller portal → API access → Create credentials. You can restrict the key to this server's IP address.
- **API Secret**: Shown once when you create the key. Test Mode uses the Domain.af sandbox and needs a Sandbox key, which starts with daf_test_.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
