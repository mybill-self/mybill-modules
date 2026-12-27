# Positive Mailbox for MyBill

Sell business email hosting on the client's own domain through your Positive Mailbox reseller account. Creates the client and subscription, and handles suspend, resume, terminate, upgrades and one-click login.

**[Download version 1.0.0 (ZIP)](positivemailbox-1.0.0.zip?raw=true)**

- Module page: https://github.com/mybill-self/mybill-positivemailbox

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
2. Find **Positive Mailbox** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Servers** and enter your Positive Mailbox details.

## Product settings

| Setting | Type | Required |
| --- | --- | --- |
| Positive Mailbox plan | text | Yes |
| Mailboxes (seats) | number | No |
| Positive Mailbox billing cycle | select | No |
| Auto-renew from reseller wallet | select | No |
| Send the client price | select | No |

- **Positive Mailbox plan**: The plan code from your reseller panel.
- **Mailboxes (seats)**: Blank uses the plan default.
- **Auto-renew from reseller wallet**: With it off, renew the subscription from your reseller panel.
- **Send the client price**: Shows your selling price in the client's Positive Mailbox panel.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
