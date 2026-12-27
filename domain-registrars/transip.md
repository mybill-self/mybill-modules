# TransIP for MyBill

<img src="transip.svg" alt="TransIP logo" height="48">

Dutch registrar. Availability, register, transfer, nameservers, registrar lock, EPP codes, DNS records, sync and price import. TransIP renews domains by itself every year.

**[Download version 1.0.0 (ZIP)](transip-1.0.0.zip?raw=true)**

- Website: https://www.transip.eu

## What it does

- Check domain availability
- Register domains
- Transfer domains
- Sync expiry and status
- Read and save nameservers
- Set the registrar lock
- Retrieve EPP codes
- Manage DNS records
- Import TLD pricing

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **TransIP** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Domains** and enter your TransIP details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| Username | text | Yes |
| Private Key | password | Yes |

- **Username**: Your TransIP login. Turn on the API in the TransIP control panel first.
- **Private Key**: Control panel → API → create a key pair, then paste the whole private key, including the BEGIN and END lines. Test Mode sends changes with the TransIP test flag, so they are checked but not carried out.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
