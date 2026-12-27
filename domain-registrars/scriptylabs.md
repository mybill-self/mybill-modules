# ScriptyLabs for MyBill

<img src="scriptylabs.svg" alt="ScriptyLabs logo" height="48">

Rwandan domain provider (.rw and more). Availability, price import, nameservers, registrar lock, EPP codes, DNS records and sync. Its public API cannot place orders, so registrations, transfers and renewals are queued for staff to complete in the ScriptyLabs dashboard.

**[Download version 1.0.2 (ZIP)](scriptylabs-1.0.2.zip?raw=true)**

- Website: https://scriptylabs.com

## What it does

- Check domain availability
- Sync expiry and status
- Read and save nameservers
- Set the registrar lock
- Retrieve EPP codes
- Manage DNS records
- Import TLD pricing

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **ScriptyLabs** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Domains** and enter your ScriptyLabs details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| API Key | password | Yes |

- **API Key**: ScriptyLabs dashboard → API → Create key. There is no sandbox, so leave Test Mode off.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
