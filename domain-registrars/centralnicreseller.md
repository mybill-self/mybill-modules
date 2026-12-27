# CentralNic Reseller for MyBill

<img src="centralnicreseller.svg" alt="CentralNic Reseller logo" height="48">

CentralNic Reseller, formerly RRPproxy. Availability, register, transfer, renew, nameservers, transfer lock, WHOIS privacy, EPP codes, sync and price import. Extensions that ask for extra registrant details are refused with the registry's own message.

**[Download version 1.0.0 (ZIP)](centralnicreseller-1.0.0.zip?raw=true)**

- Website: https://www.centralnicreseller.com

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
- Import TLD pricing

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **CentralNic Reseller** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Domains** and enter your CentralNic Reseller details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| Login | text | Yes |
| Password | password | Yes |

- **Password**: Your CentralNic Reseller API password. If your account limits access by IP, allow this server first. Test Mode uses the OT&E system, which has its own password.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
