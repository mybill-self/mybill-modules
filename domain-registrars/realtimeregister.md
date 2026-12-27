# Realtime Register for MyBill

<img src="realtimeregister.svg" alt="Realtime Register logo" height="48">

Dutch wholesale registrar with 1,500+ extensions. Availability checks, register, transfer, renew, nameservers, registrar lock, ID protection, EPP codes and TLD pricing through the Realtime Register REST API.

**[Download version 1.0.0 (ZIP)](realtimeregister-1.0.0.zip?raw=true)**

- Website: https://www.realtimeregister.com
- Module page: https://github.com/mybill-self/mybill-realtimeregister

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
- Import TLD pricing

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **Realtime Register** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Domains** and enter your Realtime Register details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| Customer Handle | text | Yes |
| API Key | password | Yes |
| Price list currency | select | No |

- **Customer Handle**: Your Realtime Register customer handle, shown in the portal under Account details.
- **API Key**: Portal → profile → API keys. Turn on Test Mode to use the OTE environment with an OTE key.
- **Price list currency**: Currency used when importing TLD pricing.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
