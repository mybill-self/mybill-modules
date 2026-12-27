# Dashmox for MyBill

Dashmox server module for MyBill: create, suspend, unsuspend and terminate accounts, change packages, report usage and sign in to the control panel, automatically.

**[Download version 1.0.0 (ZIP)](dashmox-1.0.0.zip?raw=true)**

## What it does

- Create accounts
- Suspend accounts
- Unsuspend accounts
- Terminate accounts
- Change packages
- Report disk and bandwidth usage
- Single sign-on into the control panel

## How to install

1. In MyBill, open **App Store > Modules**.
2. Find **Dashmox** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Servers** and enter your Dashmox details.

## Product settings

| Setting | Type | Required |
| --- | --- | --- |
| Dashmox Package | text | Yes |
| Website type | select | No |
| PHP version | text | No |
| Request a certificate | select | No |

- **Website type**: Blank uses PHP.
- **PHP version**: For example 8.3, which is used when blank.
- **Request a certificate**: Blank leaves it on.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
