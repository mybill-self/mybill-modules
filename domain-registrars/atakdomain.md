# Atak Domain for MyBill

<img src="atakdomain.svg" alt="Atak Domain logo" height="48">

Atak Domain reseller API: register, transfer, renew, nameservers, lock, EPP codes, WHOIS privacy, DNS, contacts, child nameservers and TLD prices, paid from your Atak Domain USD or TRY balance.

**[Download version 1.0.0 (ZIP)](atakdomain-1.0.0.zip?raw=true)**

- Website: https://www.atakdomain.com
- Module page: https://github.com/mybill-self/mybill-atakdomain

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
2. Find **Atak Domain** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Domains** and enter your Atak Domain details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| Customer Number | text | Yes |
| API Key | password | Yes |
| Pay From Balance | text | No |
| TLDs For Price Import | text | No |

- **Customer Number**: Your Atak Domain customer number, used as the API username.
- **API Key**: Atak Domain reseller panel → API. Whitelist this server's IP if you limit the key by IP.
- **Pay From Balance**: USD or TRY: the Atak Domain balance that pays for registrations, transfers and renewals. Default USD.
- **TLDs For Price Import**: Comma-separated, e.g. .com, .net, .com.tr. Leave empty to use your existing TLDs.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
