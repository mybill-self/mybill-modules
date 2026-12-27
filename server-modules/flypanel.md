# FlyPanel for MyBill

FlyPanel server module for MyBill: create, suspend, unsuspend and terminate accounts, change packages, change passwords, report usage and sign in to the control panel, automatically.

**[Download version 1.0.0 (ZIP)](flypanel-1.0.0.zip?raw=true)**

- Module page: https://github.com/mybill-self/mybill-flypanel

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
2. Find **FlyPanel** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Servers** and enter your FlyPanel details.

## Product settings

| Setting | Type | Required |
| --- | --- | --- |
| FlyPanel package | text | Yes |
| Create as reseller | checkbox | No |
| Reseller ACL template | text | No |

- **Reseller ACL template**: Used only when Create as reseller is on. Defaults to "default".

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
