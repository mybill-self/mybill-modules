# get.bd for MyBill

<img src="getbd.png" alt="get.bd logo" height="48">

Bangladeshi registrar for .bd, .com.bd and other extensions. Register, renew, transfer, nameservers, DNS, lock, EPP code and privacy, paid from your get.bd wallet.

**[Download version 1.0.0 (ZIP)](getbd-1.0.0.zip?raw=true)**

- Website: https://partner.get.bd
- Module page: https://github.com/mybill-self/mybill-getbd

## What it does

- Check domain availability
- Register domains
- Transfer domains
- Renew domains
- Read and save nameservers
- Set the registrar lock
- Retrieve EPP codes
- Toggle WHOIS privacy
- Manage DNS records
- Import TLD pricing

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **get.bd** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Domains** and enter your get.bd details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| API Key | password | Yes |
| Fallback Phone | text | No |

- **API Key**: get.bd partner dashboard → API Keys. If IP whitelisting is on, add this server's IP there.
- **Fallback Phone**: Used when a client has no Bangladeshi mobile number. Format +8801XXXXXXXXX.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
