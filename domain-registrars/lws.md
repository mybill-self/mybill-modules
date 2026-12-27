# LWS for MyBill

<img src="lws.svg" alt="LWS logo" height="48">

French host and registrar. Availability, price import, nameservers, transfer lock, DNS records and status. EPP codes are emailed to the owner by LWS. The documented API cannot place domain orders, so registrations, transfers and renewals are queued for staff to complete in the LWS panel.

**[Download version 1.0.0 (ZIP)](lws-1.0.0.zip?raw=true)**

- Website: https://www.lws.net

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
2. Find **LWS** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Domains** and enter your LWS details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| LWS ID | text | Yes |
| API Key | password | Yes |

- **LWS ID**: The numeric ID of your LWS account, for example 123456.
- **API Key**: Found in the LWS panel. Test Mode sends every call to the LWS test environment, where nothing real is changed or charged.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
