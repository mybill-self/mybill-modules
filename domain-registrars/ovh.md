# OVHcloud for MyBill

<img src="ovh.svg" alt="OVHcloud logo" height="48">

OVHcloud domains through the OVH API. Register, transfer, renew, nameservers, transfer lock, auth code and WHOIS privacy. Orders are paid from your OVH account’s default payment method.

**[Download version 1.0.0 (ZIP)](ovh-1.0.0.zip?raw=true)**

- Website: https://www.ovhcloud.com/en/domains/
- Module page: https://github.com/mybill-self/mybill-ovh

## What it does

- Check domain availability
- Register domains
- Transfer domains
- Renew domains
- Sync expiry and status
- Read and save nameservers
- Set the registrar lock
- Retrieve EPP codes
- Toggle WHOIS privacy

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **OVHcloud** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Domains** and enter your OVHcloud details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| Application Key | text | Yes |
| Application Secret | password | Yes |
| Consumer Key | password | Yes |
| API Region | text | No |
| OVH Subsidiary | text | No |

- **Application Key**: Create an app at eu.api.ovh.com/createApp (or the ca/us site).
- **Consumer Key**: Give it GET, POST, PUT and DELETE on /domain/*, /me/* and /order/*.
- **API Region**: eu, ca or us. Leave empty for eu.
- **OVH Subsidiary**: Your account country for orders, for example FR, GB, DE, CA or US. Leave empty to match the region.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
