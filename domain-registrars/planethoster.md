# PlanetHoster for MyBill

<img src="planethoster.svg" alt="PlanetHoster logo" height="48">

Canadian and French host with a domain reseller API. Availability, register, transfer, renew, nameservers, registrar lock, EPP codes (emailed to the registrant), sync and price import.

**[Download version 1.0.0 (ZIP)](planethoster-1.0.0.zip?raw=true)**

- Website: https://www.planethoster.com

## What it does

- Check domain availability
- Register domains
- Transfer domains
- Renew domains
- Sync expiry and status
- Read and save nameservers
- Set the registrar lock
- Retrieve EPP codes
- Import TLD pricing

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **PlanetHoster** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Domains** and enter your PlanetHoster details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| API User | text | Yes |
| API Key | password | Yes |
| Price currency | select | No |

- **API User**: PlanetHoster panel → API. Allow this server's IP address there. Test Mode sends the PlanetHoster sandbox header, so nothing is ordered.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
