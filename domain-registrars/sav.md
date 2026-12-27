# Sav for MyBill

<img src="sav.svg" alt="Sav logo" height="48">

Sav.com domain API. Sync, nameservers, privacy, transfer auth codes and price import. New registrations and renewals are placed at sav.com and confirmed here.

**[Download version 1.0.2 (ZIP)](sav-1.0.2.zip?raw=true)**

- Website: https://www.sav.com
- Module page: https://github.com/mybill-self/mybill-sav

## What it does

- Register domains
- Transfer domains
- Renew domains
- Sync expiry and status
- Read and save nameservers
- Toggle WHOIS privacy
- Import TLD pricing

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **Sav** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Domains** and enter your Sav details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| API Key | password | Yes |

- **API Key**: In Sav, open Settings, then API Access. Generate a key and add this server's outgoing IPv4 address under Allowed IPs. Making a new key at Sav stops the old one at once.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
