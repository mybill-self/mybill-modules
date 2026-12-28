# HostAfrica for MyBill

<img src="hostafrica.svg" alt="HostAfrica logo" height="48">

Manage domains held in a HostAfrica account. Availability, nameservers, DNS records, registrar lock and sync. The API cannot order domains, so registrations, transfers and renewals are left for staff to place in the HostAfrica panel.

**[Download version 1.0.1 (ZIP)](hostafrica-1.0.1.zip?raw=true)**

- Website: https://www.hostafrica.com

## What it does

- Check domain availability
- Sync expiry and status
- Read and save nameservers
- Manage DNS records
- Set the registrar lock

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **HostAfrica** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Domains** and enter your HostAfrica details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| API Token | password | Yes |

- **API Token**: Create it in the HostAfrica client area. There is no sandbox. Lock changes can be refused while two-factor login is on.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
