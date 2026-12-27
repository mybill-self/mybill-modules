# OnlineNIC for MyBill

<img src="onlinenic.svg" alt="OnlineNIC logo" height="48">

ICANN registrar in China and the US, API 4. Availability, register, transfer, renew, nameservers, registrar lock, ID Shield privacy, EPP codes and sync, with a public test system.

**[Download version 1.0.0 (ZIP)](onlinenic-1.0.0.zip?raw=true)**

- Website: https://www.onlinenic.com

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
2. Find **OnlineNIC** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Domains** and enter your OnlineNIC details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| Reseller ID | text | Yes |
| Account Password | password | Yes |
| API Key | password | Yes |

- **Reseller ID**: Your numeric OnlineNIC account ID. Add this server's IP address to the API whitelist in the reseller panel.
- **Account Password**: Used to sign each request. It is never sent as plain text.
- **API Key**: From the reseller panel. Test Mode uses ote.onlinenic.com with the test account printed in the OnlineNIC API guide. ID Shield costs extra and is billed by OnlineNIC.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
