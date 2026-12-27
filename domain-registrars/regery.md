# Regery for MyBill

<img src="regery.svg" alt="Regery logo" height="48">

Ukrainian registrar with reseller API. Availability, register, transfer, renew, nameservers, WHOIS proxy and sync. Regery gives API access on request.

**[Download version 1.0.0 (ZIP)](regery-1.0.0.zip?raw=true)**

- Website: https://regery.com

## What it does

- Check domain availability
- Register domains
- Transfer domains
- Renew domains
- Sync expiry and status
- Read and save nameservers
- Toggle WHOIS privacy

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **Regery** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Domains** and enter your Regery details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| API Key | password | Yes |
| API Secret | password | Yes |

- **API Key**: Ask Regery to turn on API access, then create a key and add this server's IP address to its allowlist. For testing, use a key Regery marked as a test key.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
