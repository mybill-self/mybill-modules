# mailcow for MyBill

Sell email hosting on your mailcow server. Each order gets its own domain and a domain admin login, with usage and one-click login.

**[Download version 1.0.0 (ZIP)](mailcow-1.0.0.zip?raw=true)**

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

1. In MyBill, open **App Store**.
2. Find **mailcow** and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Servers** and enter your mailcow details.

## Product settings

| Setting | Type | Required |
| --- | --- | --- |
| Total storage (GB) | number | No |
| Mailboxes | number | No |
| Aliases | number | No |
| Largest mailbox (GB) | number | No |
| Default mailbox size (GB) | number | No |
| Messages per hour | number | No |
| Shared address book | select | No |

- **Total storage (GB)**: Shared by all mailboxes of the domain. Blank uses 10.
- **Mailboxes**: Blank uses 10.
- **Aliases**: Blank uses 100.
- **Largest mailbox (GB)**: Blank allows one mailbox to use the total storage.
- **Default mailbox size (GB)**: Blank uses 1.
- **Messages per hour**: Outgoing limit for the domain. Blank uses the mailcow default.
- **Shared address book**: Blank leaves it on.

## Requirements

- MyBill 1.0.67 or newer
- PHP 8.3 or newer

[All modules](../README.md)
