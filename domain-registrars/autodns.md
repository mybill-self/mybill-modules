# InterNetX AutoDNS for MyBill

<img src="autodns.svg" alt="InterNetX AutoDNS logo" height="48">

InterNetX AutoDNS for resellers. Availability, register, transfer, renew, nameservers, registrar lock, WHOIS privacy, EPP codes, DNS records and sync.

**[Download version 1.0.0 (ZIP)](autodns-1.0.0.zip?raw=true)**

- Website: https://www.internetx.com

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

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **InterNetX AutoDNS** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Domains** and enter your InterNetX AutoDNS details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| Username | text | Yes |
| Password | password | Yes |
| Context | text | Yes |

- **Username**: Use an AutoDNS user without two-factor login. Test Mode uses the AutoDNS demo system, which has its own user.
- **Context**: The context number of your AutoDNS account. InterNetX tells you this number; it is usually 4, and different on the demo system.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
