# Reseller.ba for MyBill

<img src="resellerba.svg" alt="Reseller.ba logo" height="48">

Bosnian reseller platform for .ba and international extensions. Availability, register, transfer, renew, nameservers, sync and price import. EPP codes are emailed to the registrant by Reseller.ba.

**[Download version 1.0.1 (ZIP)](resellerba-1.0.1.zip?raw=true)**

- Website: https://www.reseller.ba

## What it does

- Check domain availability
- Register domains
- Transfer domains
- Renew domains
- Sync expiry and status
- Read and save nameservers
- Retrieve EPP codes
- Import TLD pricing

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **Reseller.ba** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Domains** and enter your Reseller.ba details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| API UUID | text | Yes |
| API Key | password | Yes |
| Extra registration fields | text | No |

- **API UUID**: The UUID of your reseller account, shown in the Reseller.ba panel.
- **API Key**: Your reseller API key. Test Mode uses the Reseller.ba sandbox and its public sandbox credentials. Turn on auto activation and auto renewal in the Reseller.ba panel so orders are paid from your credit.
- **Extra registration fields**: Some extensions such as .ba need extra answers. Format: .ba:1=true|2=Company website; .co.ba:1=true. The number is the field slot shown in the Reseller.ba price list. Writing true for a consent field means you have the registrant's consent.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
