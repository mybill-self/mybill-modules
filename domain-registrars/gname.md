# Gname for MyBill

<img src="gname.png" alt="Gname logo" height="48">

Singapore registrar with reseller prices for many extensions. Availability, register, transfer, renew, nameservers, DNS records, EPP code, sync and price import. Orders are paid from your Gname balance. The API has no registrar lock or WHOIS privacy setting.

**[Download version 1.0.0 (ZIP)](gname-1.0.0.zip?raw=true)**

- Website: https://www.gname.com

## What it does

- Check domain availability
- Register domains
- Transfer domains
- Renew domains
- Sync expiry and status
- Read and save nameservers
- Manage DNS records
- Retrieve EPP codes
- Import TLD pricing

## How to install

1. In MyBill, open **App Store**.
2. Find **Gname** and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Domains** and enter your Gname details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| APPID | text | Yes |
| APPKEY | password | Yes |

- **APPID**: Gname → User Center → Reseller → API Settings.
- **APPKEY**: On the same page as the APPID. It signs every request and is never sent. Gname has no test system.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
