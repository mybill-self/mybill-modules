# NameCrane for MyBill

<img src="namecrane.svg" alt="NameCrane logo" height="48">

NameCrane registrar: register, transfer, renew, nameservers, lock, EPP codes, WHOIS privacy, DNS and TLD prices, paid from your NameCrane credit balance.

**[Download version 1.0.0 (ZIP)](namecrane-1.0.0.zip?raw=true)**

- Website: https://namecrane.com
- Module page: https://github.com/mybill-self/mybill-namecrane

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
- Manage DNS records
- Import TLD pricing

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **NameCrane** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Domains** and enter your NameCrane details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| API Key | password | Yes |

- **API Key**: NameCrane portal → My Profile → API Keys. Use a Full Access key; restricted keys cannot register, renew or transfer. Whitelist this server's IP if you limit the key by IP.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
