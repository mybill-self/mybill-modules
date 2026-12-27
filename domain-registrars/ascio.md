# Ascio for MyBill

<img src="ascio.svg" alt="Ascio logo" height="48">

Danish wholesale registrar (CSC group). Register, transfer, renew, nameservers, registrar lock, WHOIS privacy, EPP codes, sync and price import. Orders are processed in the background. The current API version does not document an availability result, so MyBill does not use Ascio for domain search.

**[Download version 1.0.0 (ZIP)](ascio-1.0.0.zip?raw=true)**

- Website: https://www.ascio.com

## What it does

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
2. Find **Ascio** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Domains** and enter your Ascio details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| Account | text | Yes |
| API Password | password | Yes |

- **Account**: Your Ascio partner account name. Allow this server's IP address in the Ascio portal. Test Mode uses the Ascio demo system, which has its own login.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
