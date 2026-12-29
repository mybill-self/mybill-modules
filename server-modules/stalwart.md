# Stalwart for MyBill

Sell email on your Stalwart server, as single mailboxes or as a whole domain for a client. Needs Stalwart 0.16 or newer.

**[Download version 1.0.0 (ZIP)](stalwart-1.0.0.zip?raw=true)**

## What it does

- Create accounts
- Suspend accounts
- Unsuspend accounts
- Terminate accounts
- Change packages
- Change passwords
- Report disk and bandwidth usage

## How to install

1. In MyBill, open **App Store**.
2. Find **Stalwart** and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Servers** and enter your Stalwart details.

## Product settings

| Setting | Type | Required |
| --- | --- | --- |
| What the customer gets | select | No |
| Storage (GB) | number | No |
| Mailboxes | number | No |
| Domains | number | No |
| First mailbox name | text | No |

- **What the customer gets**: The second choice needs a Stalwart Enterprise licence. Without it customers cannot add mailboxes themselves. Blank uses one mailbox.
- **Storage (GB)**: Blank or 0 = unlimited.
- **Mailboxes**: Enterprise only. Blank or 0 = unlimited.
- **Domains**: Enterprise only. Blank uses 1. 0 = unlimited.
- **First mailbox name**: The part before @. Blank uses postmaster.

## Requirements

- MyBill 1.0.67 or newer
- PHP 8.3 or newer

[All modules](../README.md)
