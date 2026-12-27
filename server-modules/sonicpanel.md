# SonicPanel for MyBill

SonicPanel server module for MyBill: create, suspend, unsuspend and terminate accounts, change packages, change passwords and report usage, automatically.

**[Download version 1.0.0 (ZIP)](sonicpanel-1.0.0.zip?raw=true)**

## What it does

- Create accounts
- Suspend accounts
- Unsuspend accounts
- Terminate accounts
- Change packages
- Change passwords
- Report disk and bandwidth usage

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **SonicPanel** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Servers** and enter your SonicPanel details.

## Product settings

| Setting | Type | Required |
| --- | --- | --- |
| Account type | select | No |
| SonicPanel Package | text | Yes |
| SonicPanel welcome email | select | No |

- **Account type**: Blank creates a radio account. Reseller accounts need the root API key.
- **SonicPanel welcome email**: Blank leaves it off, so clients only get the MyBill email.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
