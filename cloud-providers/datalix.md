# Datalix for MyBill

<img src="datalix.png" alt="Datalix logo" height="48">

Sell and manage Datalix KVM servers and S3 object storage in Frankfurt. Dedicated servers you already have can be linked and managed too.

**[Download version 1.0.0 (ZIP)](datalix-1.0.0.zip?raw=true)**

- Website: https://datalix.eu

## How to install

1. In MyBill, open **App Store**.
2. Find **Datalix** and press **Install**, or press **Upload Module** and choose the ZIP.
3. Open **App Store > Providers** and enter your Datalix details.

## Settings

| Setting | Type | Required |
| --- | --- | --- |
| API Key | password | Yes |
| Object storage address | text | No |

- **API Key**: Created in the Datalix panel, not read-only. Stored encrypted.
- **Object storage address**: Only for object storage. The S3 address shown in your Datalix panel. Clients see it with their storage.

## Requirements

- MyBill 1.0.64 or newer
- PHP 8.3 or newer

[All modules](../README.md)
