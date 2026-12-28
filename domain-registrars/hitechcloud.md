# HiTechCloud for MyBill

<img src="hitechcloud.svg" alt="HiTechCloud logo" height="48">

Vietnamese provider for .vn and international extensions. Availability, register, transfer, renew, nameservers, DNS records, lock, EPP code, privacy, sync and price import. Orders are paid from your HiTechCloud account credit. Extensions that need extra registrant papers must be registered in the HiTechCloud panel.

**[Download version 1.0.0 (ZIP)](hitechcloud-1.0.0.zip?raw=true)**

- Website: https://hitechcloud.vn

## What it does

- Check domain availability
- Register domains
- Transfer domains
- Renew domains
- Sync expiry and status
- Read and save nameservers
- Manage DNS records
- Set the registrar lock
- Retrieve EPP codes
- Toggle WHOIS privacy
- Import TLD pricing

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **HiTechCloud** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Domains** and enter your HiTechCloud details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| Account Email | text | Yes |
| Account Password | password | Yes |
| Payment Method ID | text | No |

- **Account Email**: The email you use to sign in at HiTechCloud. Keep enough credit in the account, because orders are paid from it.
- **Account Password**: The API signs in with your account password and cannot do this while two-factor sign-in is on. Test Mode uses the separate HiTechCloud OTE system and needs an account there.
- **Payment Method ID**: Leave empty to use the first payment method of your account.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
