# NameCrane CraneMail for MyBill

NameCrane CraneMail server module for MyBill: create, suspend, unsuspend and terminate accounts, change packages, change passwords, report usage and sign in to the control panel, automatically.

**[Download version 1.0.0 (ZIP)](namecrane_mail-1.0.0.zip?raw=true)**

- Module page: https://github.com/mybill-self/mybill-namecrane-mail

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
2. Find **NameCrane CraneMail** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Servers** and enter your NameCrane CraneMail details.

## Product settings

| Setting | Type | Required |
| --- | --- | --- |
| CraneMail reseller service | text | No |
| Storage (GB) | number | No |
| Mailboxes | number | No |
| Aliases | number | No |
| Domain aliases | number | No |
| MXFilter spam filtering | select | No |
| Email archiving (years, 0-20) | number | No |
| Archive direction | select | No |
| Online file storage | select | No |
| Online document editing | select | No |
| Password-free webmail login | select | No |
| Admin mailbox name | text | No |

- **CraneMail reseller service**: Needed only when the API key covers more than one CraneMail service.
- **Storage (GB)**: Blank uses the CraneMail plan default.
- **Mailboxes**: 0 = unlimited. Blank uses the plan default.
- **Aliases**: 0 = unlimited. Blank uses the plan default.
- **Domain aliases**: 0 = unlimited. Blank uses the plan default.
- **MXFilter spam filtering**: Blank leaves it off.
- **Email archiving (years, 0-20)**: Blank or 0 turns archiving off.
- **Online file storage**: Blank uses the plan default.
- **Online document editing**: Blank uses the plan default.
- **Password-free webmail login**: Needed for the client area login button. Blank leaves it on. Turn off where privacy rules forbid it.
- **Admin mailbox name**: Primary administrator mailbox created on each domain. Blank uses postmaster.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
