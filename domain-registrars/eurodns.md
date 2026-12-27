# EuroDNS for MyBill

<img src="eurodns.svg" alt="EuroDNS logo" height="48">

Luxembourg registrar for European and global extensions. Availability, register, renew, nameservers, registrar lock, WHOIS privacy, DNS records and sync. Transfers in are submitted in the EuroDNS panel, because the API has no EPP code field.

**[Download version 1.0.0 (ZIP)](eurodns-1.0.0.zip?raw=true)**

- Website: https://www.eurodns.com

## What it does

- Check domain availability
- Register domains
- Renew domains
- Sync expiry and status
- Read and save nameservers
- Set the registrar lock
- Toggle WHOIS privacy
- Manage DNS records

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **EuroDNS** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Domains** and enter your EuroDNS details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| Application ID | text | Yes |
| API Key | password | Yes |
| Extra registry fields | text | No |

- **Application ID**: EuroDNS → Account → API. Allow this server's IP address there. There is no test system, so leave Test Mode off.
- **Extra registry fields**: Optional, for extensions that need more information. Example: .fr:FIELD_NAME=value;.it:FIELD_NAME=value. EuroDNS support lists the names for each extension.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
