# Amazon Route 53 Domains for MyBill

<img src="route53.svg" alt="Amazon Route 53 Domains logo" height="48">

AWS domain registration. Availability, register, transfer, renew, nameservers, transfer lock, contact privacy, EPP codes, sync and price import. DNS records stay in Route 53 hosted zones.

**[Download version 1.0.0 (ZIP)](route53-1.0.0.zip?raw=true)**

- Website: https://aws.amazon.com/route53

## What it does

- Check domain availability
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
2. Find **Amazon Route 53 Domains** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Domains** and enter your Amazon Route 53 Domains details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| Access Key ID | text | Yes |
| Secret Access Key | password | Yes |

- **Access Key ID**: Create an IAM user that has only the AmazonRoute53DomainsFullAccess policy. Orders are charged to the AWS account. AWS has no test system for domains, so leave Test Mode off.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
