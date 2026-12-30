# VDSina for MyBill

<img src="vdsina.png" alt="VDSina logo" height="48">

Sell and manage VDSina servers: automatic orders, reboot, reinstall, password reset, reverse DNS and delete through the VDSina API.

**[Download version 1.0.0 (ZIP)](vdsina-1.0.0.zip?raw=true)**

- Website: https://www.vdsina.com

## How to install

1. In MyBill, open **App Store**.
2. Find **VDSina** and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **App Store > Providers** and enter your VDSina details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| VDSina account | select | Yes |
| API Token | password | Yes |
| When a service is suspended | select | No |

- **VDSina account**: The site where you registered.
- **API Token**: VDSina control panel → My Account → your user. Stored encrypted.
- **When a service is suspended**: VDSina has no power off. "Keep" only blocks the actions in the client area. "Stop paying" turns off automatic renewal, so VDSina stops the server when the paid day ends. VDSina may delete an unpaid server after some time.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
