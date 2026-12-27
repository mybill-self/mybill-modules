# MXroute for MyBill

Sell MXroute email hosting from your MXroute reseller account. Creates a user on your package, adds the client's domain, and handles suspend, unsuspend, terminate, package and password changes and usage.

**[Download version 1.0.0 (ZIP)](mxroute-1.0.0.zip?raw=true)**

- Module page: https://github.com/mybill-self/mybill-mxroute

## What it does

- Create accounts
- Suspend accounts
- Unsuspend accounts
- Terminate accounts
- Change packages
- Change passwords
- Report disk and bandwidth usage
- Single sign-on into the control panel

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **MXroute** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Servers** and enter your MXroute details.

## Product settings

| Setting | Type | Required |
| --- | --- | --- |
| MXroute package | text | Yes |
| Add the service domain | select | No |

- **MXroute package**: A package from your MXroute reseller panel (Reseller → Packages).
- **Add the service domain**: MXroute asks for a verification TXT record before it accepts a new domain. Until it is in place the domain stays pending and MyBill retries on each usage sync.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
