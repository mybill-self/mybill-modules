# Cosmotown for MyBill

<img src="cosmotown.png" alt="Cosmotown logo" height="48">

Cosmotown reseller API. Register, transfer, renew, sync, nameservers, transfer lock, auth code, privacy and DNS records.

**[Download version 1.0.0 (ZIP)](cosmotown-1.0.0.zip?raw=true)**

- Website: https://cosmotown.com
- Module page: https://github.com/mybill-self/mybill-cosmotown

## What it does

- Register domains
- Transfer domains
- Renew domains
- Sync expiry and status
- Read and save nameservers
- Set the registrar lock
- Retrieve EPP codes
- Toggle WHOIS privacy
- Manage DNS records

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **Cosmotown** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Domains** and enter your Cosmotown details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| API Key | password | Yes |
| Coupon code | text | No |

- **API Key**: Cosmotown → My Account → Reseller API. If your account shows an IP allow list, add this server's public IP there.
- **Coupon code**: Optional Cosmotown coupon applied to registrations and renewals.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
