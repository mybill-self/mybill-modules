# FS PBX for MyBill

Sell phone systems on your FS PBX server. Each order gets its own address and SIP extensions, and clients see their phone settings and numbers in the client area.

**[Download version 1.0.0 (ZIP)](fspbx-1.0.0.zip?raw=true)**

## What it does

- Create accounts
- Suspend accounts
- Unsuspend accounts
- Terminate accounts
- Change packages
- Report disk and bandwidth usage

## How to install

1. In MyBill, open **App Store**.
2. Find **FS PBX** and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **Settings > Servers** and enter your FS PBX details.

## Product settings

| Setting | Type | Required |
| --- | --- | --- |
| Customer address ending | text | No |
| Extensions | number | No |
| First extension number | number | No |
| Calls at once per extension | number | No |
| Devices per extension | number | No |
| Voicemail | select | No |

- **Customer address ending**: Each customer gets an own address under it, like karim12.pbx.example.com. Point *.pbx.example.com to your FS PBX server. Blank uses the hostname of the server.
- **Extensions**: How many phones the customer can use, 1 to 200. Blank uses 1.
- **First extension number**: Blank uses 1001.
- **Calls at once per extension**: Blank uses the FS PBX default.
- **Devices per extension**: Blank uses the FS PBX default.
- **Voicemail**: Blank leaves it on. Messages go to the customer's email.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
