# AzuraCast for MyBill

AzuraCast server module for MyBill: create, suspend, unsuspend and terminate accounts, change packages, change passwords, report usage and sign in to the control panel, automatically.

**[Download version 1.0.0 (ZIP)](azuracast-1.0.0.zip?raw=true)**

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
2. Find **AzuraCast** under New Modules and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Servers** and enter your AzuraCast details.

## Product settings

| Setting | Type | Required |
| --- | --- | --- |
| Broadcasting software | select | No |
| AutoDJ | select | No |
| Listeners | number | No |
| Bitrate limit (kbps) | number | No |
| Mount points | number | No |
| HLS streams | number | No |
| Media storage (GB) | number | No |

- **Broadcasting software**: Blank uses Icecast. Shoutcast and RSAS must be installed on the AzuraCast server.
- **AutoDJ**: Blank leaves it on.
- **Listeners**: Blank uses the AzuraCast default.
- **Bitrate limit (kbps)**: 0 or blank = unlimited.
- **Mount points**: 0 or blank = unlimited.
- **HLS streams**: 0 or blank = unlimited.
- **Media storage (GB)**: Blank = unlimited.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
