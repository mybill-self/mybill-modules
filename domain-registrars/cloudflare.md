# Cloudflare Registrar for MyBill

<img src="cloudflare.svg" alt="Cloudflare Registrar logo" height="48">

Register and transfer domains at cost through your Cloudflare account. Availability, register, transfer and sync. Domains always use Cloudflare nameservers. The API cannot renew domains, so renewals are left for staff to place in the Cloudflare dashboard. Orders are charged to the default payment method of the Cloudflare account.

**[Download version 1.0.1 (ZIP)](cloudflare-1.0.1.zip?raw=true)**

- Website: https://www.cloudflare.com/products/registrar/

## What it does

- Check domain availability
- Register domains
- Transfer domains
- Sync expiry and status

## How to install

1. In MyBill, open **App Store**.
2. Find **Cloudflare Registrar** and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Domains** and enter your Cloudflare Registrar details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| Account ID | text | Yes |
| API Token | password | Yes |

- **Account ID**: 32 characters. In the Cloudflare dashboard press Ctrl + K (Cmd + K on a Mac), type Copy account ID and press Enter.
- **API Token**: Cloudflare dashboard → Manage Account → API Tokens → Create Token → Create Custom Token. Under Permissions choose Account, then Registrar Domains, then Admin. No other permission is needed. For Test Mode choose Registrar Sandbox Domains instead. Before the first order, add a payment method and accept the registration agreement in the dashboard.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
