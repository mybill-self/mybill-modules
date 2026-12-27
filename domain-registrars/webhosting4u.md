# WebHosting|4U for MyBill

<img src="webhosting4u.png" alt="WebHosting|4U logo" height="48">

Greek reseller for .gr, .ελ and international extensions, with no registry accreditation needed. Availability, register, transfer, renew, nameservers, registrar lock, ID protection, EPP codes, sync and price import. Greek extensions are sold in two-year terms.

**[Download version 1.0.0 (ZIP)](webhosting4u-1.0.0.zip?raw=true)**

- Website: https://webhosting4u.gr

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
2. Find **WebHosting|4U** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Domains** and enter your WebHosting|4U details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| API Username | text | Yes |
| API Key | password | Yes |

- **API Username**: The email address of your WebHosting|4U reseller account.
- **API Key**: Issued to your reseller account. This server's clock must be correct, because each request is signed for the current hour. There is no public test system, so Test Mode only allows read requests.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
