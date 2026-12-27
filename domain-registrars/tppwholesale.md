# TPP Wholesale for MyBill

<img src="tppwholesale.svg" alt="TPP Wholesale logo" height="48">

Australian wholesale registrar for .au and international extensions. Availability, register, transfer, nameservers, registrar lock, EPP codes and sync. The API has no renew call, so renewals are queued for staff to complete in the TPP Wholesale panel.

**[Download version 1.0.0 (ZIP)](tppwholesale-1.0.0.zip?raw=true)**

- Website: https://www.tppwholesale.com.au

## What it does

- Check domain availability
- Register domains
- Transfer domains
- Sync expiry and status
- Read and save nameservers
- Set the registrar lock
- Retrieve EPP codes

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **TPP Wholesale** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Domains** and enter your TPP Wholesale details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| API Key | password | Yes |
| Secret Key | password | Yes |
| Customer account reference | text | No |
| Billing account ID | text | No |
| TPP Wholesale terms | select | Yes |
| Eligibility answers | text | No |

- **API Key**: Create it in the TPP Wholesale reseller portal. Tokens are tied to this server's IP address. There is no sandbox, so leave Test Mode off.
- **Customer account reference**: Optional greencode of the account that owns the domains. Empty = your reseller account.
- **Billing account ID**: Optional. Empty = your default billing account. Use prepaid credit, because card payments may ask for a CVV that is never stored here.
- **Eligibility answers**: Only for extensions that need them, such as .com.au. Format: .com.au:au_company_name=Example Pty Ltd|au_eligibility_type=Company. The same answers are sent for every order of that extension.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
