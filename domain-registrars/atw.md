# ATW Internet for MyBill

<img src="atw.png" alt="ATW Internet logo" height="48">

Hungarian registrar for .hu and many other extensions. Availability, register, transfer, renew, nameservers, sync and price import. Each order creates an ATW invoice that is paid from your ATW credit. Registrations are for 1 year. The API has no EPP code, registrar lock or WHOIS privacy setting.

**[Download version 1.0.0 (ZIP)](atw-1.0.0.zip?raw=true)**

- Website: https://atw.hu

## What it does

- Check domain availability
- Register domains
- Transfer domains
- Renew domains
- Sync expiry and status
- Read and save nameservers
- Import TLD pricing

## How to install

1. In MyBill, open **App Store**.
2. Find **ATW Internet** and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Domains** and enter your ATW Internet details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| Customer ID | text | Yes |
| API Token | password | Yes |
| Order currency | select | No |
| Fixed owner contact ID | text | No |

- **Customer ID**: The number of your customer record at ATW.
- **API Token**: Create it with the ATW API. ATW tokens expire after 7 days unless you set a longer time, and after 365 days at most. ATW has no test system.
- **Order currency**: HUF is used when empty. You need credit at ATW in this currency.
- **Fixed owner contact ID**: Leave empty to create an owner contact from each customer. ATW may ask for the birth date of private owners, which MyBill does not collect. Enter an ATW contact ID here to use that contact as the owner of every order.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
