# Site.eu for MyBill

<img src="site_eu.svg" alt="Site.eu logo" height="48">

Site.eu, a European registrar with more than 1,200 extensions. Orders are paid from your Site.eu wallet. Every order is priced first and refused if the name is premium or the term does not match. The API cannot change the transfer lock or WHOIS privacy of an existing domain, so do that in the Site.eu dashboard.

**[Download version 1.0.2 (ZIP)](site_eu-1.0.2.zip?raw=true)**

- Website: https://site.eu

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
2. Find **Site.eu** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Domains** and enter your Site.eu details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| API Key | password | Yes |

- **API Key**: Site.eu dashboard → Settings → API keys. Tick domains.view, domains.order.create, domains.dns.control, domains.dns.modify, domains.authorization_key.create, contacts.view and contacts.create. There is no sandbox: in Test Mode orders are only priced, never placed.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
