# Internet.bs for MyBill

<img src="internetbs.svg" alt="Internet.bs logo" height="48">

ICANN registrar with a prepaid reseller balance. Availability, register, transfer, renew, nameservers, registrar lock, private WHOIS, EPP codes, DNS records, sync and price import. Extensions that ask for extra registrant details are refused with Internet.bs's own message.

**[Download version 1.0.0 (ZIP)](internetbs-1.0.0.zip?raw=true)**

- Website: https://internetbs.net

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
2. Find **Internet.bs** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Domains** and enter your Internet.bs details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| API Key | password | Yes |
| API Password | password | Yes |

- **API Key**: Internet.bs issues it for this server's IP address when you ask for API access.
- **API Password**: Test Mode uses testapi.internet.bs, where the shared test key and password from the Internet.bs API guide work. Do not send real customer data there.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
